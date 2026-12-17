# Heroku WildFly Buildpack for myWMS / LOS

A classic [Heroku buildpack](https://devcenter.heroku.com/articles/buildpacks) that runs the myWMS / LOS EAR on [WildFly](https://www.wildfly.org) 16 or 42. Forked from [jkutner/heroku-buildpack-wildfly](https://github.com/jkutner/heroku-buildpack-wildfly).

## Usage

`heroku/java` must run first: it installs the JDK and builds the EAR.

```sh-session
$ heroku buildpacks:clear
$ heroku buildpacks:add heroku/java
$ heroku buildpacks:add https://github.com/24Sevent-Connect/wildfly-heroku-buildpack
```

The config variable `WILDFLY_VERSION` decides which server is built:

| `WILDFLY_VERSION` | Server | `java.runtime.version` | Configuration |
|---|---|---|---|
| not set or `16` | WildFly 16.0.0.Final | `1.8` | `standalone.xml` |
| `42` | WildFly 42.0.1.Final | `25` | `standalone-42.xml` |

It only takes effect with the next build.

WildFly 42 also requires `DB_POOL_MIN` and `DB_POOL_MAX`, the size of the database connection pool. There are no defaults; the build stops without them. Keep `DB_POOL_MAX` below the connection limit of the database.

The app needs:

- `system.properties` next to its `pom.xml` with the `java.runtime.version` from the table
- a Maven build that writes the EAR to `05_myWMS-ear/target/`
- a Postgres database (`DATABASE_URL`)

The build stops with an explanation if `WILDFLY_VERSION` has another value, if WildFly 42 has no pool size, if the JDK or the EAR is missing, or if the Java version does not fit.

See [CLAUDE.md](CLAUDE.md) for how the build works.
