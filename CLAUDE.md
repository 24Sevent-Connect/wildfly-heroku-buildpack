# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A fork of jkutner's Heroku WildFly buildpack, customised to run the **myWMS / LOS warehouse-management EAR** on Heroku. It is a classic (v2) Heroku buildpack: three bash scripts under `bin/` plus a WildFly `standalone.xml` template and a PostgreSQL JDBC driver that get copied into the WildFly install at build time. There is no build system, no tests, and no linter; "testing" means pushing to a Heroku app that uses this buildpack and reading the build log.

## Runtime flow (`bin/compile`)

`bin/detect` always matches (prints "Wildfly"), `bin/release` emits an empty config. All real work happens in `bin/compile`, which runs with `set -e`:

1. Does **not** read any DB config at build time. Database credentials are resolved on dyno start (see step 5).
2. Checks what `heroku/java`, the buildpack before this one, left in the build dir, and stops with an explanation if something is wrong:
   - `.jdk/release` must exist and name Java 8. The JDK is installed by `heroku/java`, never by this buildpack. Its version comes from `system.properties` (`java.runtime.version=1.8`) in the **application** repo (myWMS, next to its `pom.xml`).
   - `05_myWMS-ear/target/*.ear` must exist.
3. Fetches **WildFly 16.0.0.Final** and extracts it to `$BUILD_DIR/.jboss/wildfly-16.0.0.Final` (`JBOSS_HOME`). The tarball is stored in Heroku's build cache (`$CACHE_DIR/wildfly-<version>.tar.gz`) and only downloaded on the first build or after `heroku builds:cache:purge`. Its SHA-256 (`WILDFLY_SHA256`) is checked after the download and on every use of the cached file; a damaged cached file is downloaded again.
4. Deploys `05_myWMS-ear/target/*.ear` from the app's build dir and the PostgreSQL JDBC jar from this repo into `standalone/deployments/`, the jar renamed to the version-less `postgresql.jar`.
5. Copies this repo's `standalone.xml` unchanged into `standalone/configuration/`. The datasource uses WildFly expressions `${env.JDBC_DATABASE_URL}`, `${env.JDBC_DATABASE_USERNAME}`, `${env.JDBC_DATABASE_PASSWORD}`. Those are exported at dyno start by `.profile.d/jdbc.sh`, which `heroku/java` installs; it parses Heroku's `DATABASE_URL` (adding `sslmode=require` to the JDBC URL). Rotating the Postgres credentials therefore only needs a dyno restart, not a rebuild, and the password never reaches the build log or the slug.
6. Writes a `Procfile` (unless the app has one) that starts `standalone.sh -b=0.0.0.0 -Djboss.http.port=$PORT`, and a `.profile.d/jboss.sh` that exports `JBOSS_HOME`.

Config variables reach `bin/compile` only as files in its third argument (`ENV_DIR`), not as environment variables. The script currently reads none.

`standalone.conf` is **not** used by `bin/compile`; it is kept for reference / future use.

## Files and their relationships

- `standalone.xml` — the live WildFly 16 (`urn:jboss:domain:10.0`) config template. Key customisations relative to a stock profile:
  - Datasource `java:/losDS` (pool `PostgreSQLPool`) using the deployment-style driver name `postgresql.jar` (the name the jar gets in `standalone/deployments/`, independent of the versioned file in this repo); it is also the EE `default-bindings` datasource. Connection URL and credentials are `${env.JDBC_DATABASE_*}` expressions, resolved by WildFly at boot (see runtime flow step 5).
  - Legacy PicketBox `security` subsystem with the `los-login` domain: `DatabaseServerLoginModule` against `mywms_user` / `mywms_group…` tables via `java:/losDS`, MD5-hex hashes. `los-login` is the EJB3 default security domain; `los-system-realm` wraps it as a JAAS realm.
  - Messaging (ActiveMQ) subsystem and MDB resource adapter are enabled (the EAR uses JMS).
  - Logging: root level `INFO`, `TRACE` for `io.undertow.request`, `.request.io` and `.request.error-response`, `DEBUG` for `org.mywms`, `de.linogistix`, `de.melt`. Console/file pattern includes MDC keys `sessionUUID`, `userThreadID`, `userPrincipalName` (`%-4X{sessionUUID} … %C{1}.%M`).
- `postgresql-<version>.jar` — committed binary, deployed as a WildFly deployment (not a module). `bin/compile` copies it to `standalone/deployments/postgresql.jar`, so bumping it only means swapping the file and updating the source name in `bin/compile`; the `<driver>` element in `standalone.xml` stays `postgresql.jar`.

## Conventions / gotchas

- **JDK version is pinned in the app, not here.** If the Heroku build log shows `Warning: No OpenJDK version specified`, the myWMS repo lacks `system.properties`; add `java.runtime.version = 1.8` there. Without the pin, `heroku/java` follows Heroku's default, which depends on the stack (Java 8 on heroku-22, Java 25 on heroku-26). `bin/compile` stops the build if the installed JDK is not Java 8. `wms-live` is still on heroku-22, which reaches end of life in spring 2027; `wms-test` and `wms-texas` already run on heroku-26, where Java 8 is available.
- Changing the WildFly version means updating `WILDFLY_VERSION` (the cache file name derives from it), `WILDFLY_URL`, `WILDFLY_SHA256` and the required Java version at the top of `bin/compile`, and supplying a `standalone.xml` whose subsystem namespace versions match that release. A jump to WildFly 25+ also requires migrating the `los-login` domain from PicketBox to Elytron; an earlier attempt at that (`standalone-25_0_1_Final.xml`, removed in git history) stalled on exactly this.
- The build log is the only debugging tool, which is why `bin/compile` is full of `echo`/`ls`/`cat` statements. Keep that in mind before "cleaning them up".
- The working branch is `main` (renamed from `master` on 2026-10-29; the term `master` is not used in this project). There is no feature-branch workflow; commits go straight to `main`.
- Two remotes:
  - `247` = `24Sevent-Connect/wildfly-heroku-buildpack` is the **deploy source**. All three Heroku apps, `wms-live` (production), `wms-test` and `wms-texas` (new, not in use yet), list this URL without a `#branch` suffix, so they fetch its default branch `main` (verified 2026-12-16 via `heroku buildpacks -a <app>`). A push to `247 main` is live on the next deploy of any of them.
  - `origin` = `ehrlich/heroku-buildpack-wildfly` is a personal development copy; no app deploys from it. Keep it in sync anyway (`git push origin main && git push 247 main`).
  `247` also carries `environment-staging`, `environment-production` and `release-*` branches, all stale at the pre-2026-10-29 state; no app deploys from them.
- The `.idea/` directory and `.DS_Store` are untracked and there is no `.gitignore`.

## Local sanity checks

There is no local runner, but the pieces can be checked without Heroku:

```sh
xmllint --noout standalone.xml
bash -n bin/compile   # syntax check only
```
