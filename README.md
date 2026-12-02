# PA-API 5 Java SDK

[![License](https://img.shields.io/github/license/osslabz/paapi5-java-sdk)](LICENSE)
[![Build](https://img.shields.io/github/actions/workflow/status/osslabz/paapi5-java-sdk/build-on-push.yml?branch=dev&label=build&logo=git)](https://github.com/osslabz/paapi5-java-sdk/actions/workflows/build-on-push.yml)
[![Maven Central](https://img.shields.io/maven-central/v/net.osslabz/paapi5-java-sdk?label=Maven%20Central)](https://central.sonatype.com/artifact/net.osslabz/paapi5-java-sdk)

Unofficial repackaging of Amazon's Product Advertising API 5.0 Java SDK for Maven Central. Amazon distributes the SDK
only as a binary download, which is awkward to use in a Maven or Gradle project; see
[Amazon's SDK page](https://webservices.amazon.com/paapi5/documentation/with-sdk.html).

The jar carries Amazon's SDK 1.2.4 classes unmodified and adds no code of its own, so it has no tests. It keeps the
original, severely outdated dependency versions, because such upgrades can't be tested properly.

## Installation

Requires Java 17 or later.

```xml
<dependency>
    <groupId>net.osslabz</groupId>
    <artifactId>paapi5-java-sdk</artifactId>
    <version>1.2.5</version>
</dependency>
```

## Status

Amazon deprecated PA-API 5 on 2026-04-30 and retired it on 2026-05-15. SDK 1.2.4 is the last upstream release. This
repo is frozen and takes no dependency updates.

## License

Apache License 2.0, see [LICENSE](LICENSE).
