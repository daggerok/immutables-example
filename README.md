# immutables-example [![Build Status](https://travis-ci.org/daggerok/immutables-example.svg?branch=master)](https://travis-ci.org/daggerok/immutables-example)

## Build and run

Requires JDK 8 (also builds on 11); the Maven wrapper is included, no local Maven needed.

```bash
export JAVA_HOME=$(/usr/libexec/java_home -v 1.8)   # macOS; on Linux point it to any JDK 8
./mvnw -B package                                   # build and run the tests
```

CI: GitHub Actions, [ci.yml](.github/workflows/ci.yml), builds with JDK 8.
Immutables library examples

_links_

* [Immutables library home page](https://immutables.github.io/)
* [@Value.Immutable usage](https://immutables.github.io/generated.html)
* [replace all underscores with spaces in JUnit Jupiter 5](https://junit.org/junit5/docs/current/user-guide/#writing-tests-display-name-generator)

NOTE: _This project has been based on [GitHub: daggerok/main-starter](https://github.com/daggerok/main-starter/tree/maven)_
