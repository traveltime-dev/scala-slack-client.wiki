# Development
## Versioning

Project versioning is done by the [sbt-dynver](https://github.com/dwijnand/sbt-dynver) SBT plugin, meaning that there's no project version set in `build.sbt`. Version is determined by the GIT tag in the format `vx.y.z`, e.g `v1.0.0`.

## Publishing

Publishing to [Bintray](https://bintray.com/igeolise/maven/scala-slack-client) is done by [Travis-CI](https://travis-ci.org/igeolise/scala-slack-client) on new GIT tag created. So adding new GIT tag will change the project version and get it published.