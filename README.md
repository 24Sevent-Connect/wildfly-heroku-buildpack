# Heroku WildFly Buildpack for myWMS / LOS

A classic [Heroku buildpack](https://devcenter.heroku.com/articles/buildpacks) that runs the myWMS / LOS EAR on [WildFly](https://www.wildfly.org) 16.0.0.Final. Forked from [jkutner/heroku-buildpack-wildfly](https://github.com/jkutner/heroku-buildpack-wildfly).

## Usage

`heroku/java` must run first: it installs the JDK and builds the EAR.

```sh-session
$ heroku buildpacks:clear
$ heroku buildpacks:add heroku/java
$ heroku buildpacks:add https://github.com/24Sevent-Connect/wildfly-heroku-buildpack
```

The app needs:

- `system.properties` next to its `pom.xml` with `java.runtime.version=1.8`
- a Maven build that writes the EAR to `05_myWMS-ear/target/`
- a Postgres database (`DATABASE_URL`)

The build stops with an explanation if the JDK or the EAR is missing, or if the Java version does not fit.

See [CLAUDE.md](CLAUDE.md) for how the build works.
