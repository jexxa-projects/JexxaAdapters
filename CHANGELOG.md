# Change Log
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/)
and this project adheres to [Semantic Versioning](http://semver.org/).

## \[5.0.1] - 2026-12-28
### Fixed
- Updated dependencies
- 
- *(deps-dev)* Bump org.codehaus.mojo:versions-maven-plugin ([#348](https://github.com/jexxa-projects/JexxaAdapters/issues/348)) - ([96a41f3](https://github.com/jexxa-projects/JexxaAdapters/commit/96a41f316e596bc0b7f1c64311fc7e22b01e7e97))
- *(deps-dev)* Bump org.xerial:sqlite-jdbc from 3.54.1.0 to 3.55.0.0 ([#360](https://github.com/jexxa-projects/JexxaAdapters/issues/360)) - ([222230f](https://github.com/jexxa-projects/JexxaAdapters/commit/222230f371b3fa0f1f64154b2d7b42f076d5632d))
- *(deps-dev)* Bump org.apache.maven.plugins:maven-source-plugin ([#372](https://github.com/jexxa-projects/JexxaAdapters/issues/372)) - ([5f80d5f](https://github.com/jexxa-projects/JexxaAdapters/commit/5f80d5f1dc4c176d98af53aca1a30b8115b3a087))
- *(deps-dev)* Bump com.h2database:h2 from 2.5.252 to 2.6.260 ([#373](https://github.com/jexxa-projects/JexxaAdapters/issues/373)) - ([4fd4660](https://github.com/jexxa-projects/JexxaAdapters/commit/4fd4660ab99b7a01c917bd8564315031bde513f4))

## \[5.0.0] - 2026-11-28

### 5.0.0 – Modularization of JexxaAdapters

**Changed**
- Refactored JexxaAdapters into independently usable Maven modules:
  - `adapter-core` – shared adapter abstractions and interfaces.
  - `adapter-jdbc` – JDBC integration.
  - `adapter-jms` – JMS integration.
  - `adapter-micrometer` – Micrometer integration
  - `adapter-rest` – REST integration.
  - `adapter-s3` – S3 integration.
  - `adapter-esp`– Event Stream Processing integration
  - `adapter-esp-test`– Test environment for Event Stream Processing integration
- Replaced the previous `adapter-api` and `common-adapters` module structure.
- Separated technology-specific dependencies to reduce unnecessary transitive dependencies.
- Introduced `jexxa-adapters-bom` for centralized dependency version management.

**Migration**
- Replace dependencies on `adapter-api` and `common-adapters` with the required individual adapter modules.
- Update affected imports to the new package structure.
- Optionally import `jexxa-adapters-bom` to manage adapter versions centrally.

**Breaking Change:** Existing Maven dependencies and affected Java package imports must be updated.

### Changed
* refactor(s3): replace minio-client with lightweight AWS SDK v2
  - Switched dependency from `io.minio:minio` to `software.amazon.awssdk:s3` combined with `url-connection-client` to drastically reduce transitive dependencies (no Netty/Jackson) and eliminate AGPLv3-related licensing friction.
  - Renamed `S3Client` to `S3Facade` to resolve naming conflicts with the official AWS `S3Client` interface and clean up fully qualified class names.
  - Encapsulated configuration parsing into a typsafe internal `S3Config` record within `S3Facade` for fail-fast validation during construction.
  - Introduced `io.jexxa.s3.force-path-style` property in `S3Properties` to allow toggleable URL routing, defaulted to `true` to ensure full out-of-the-box compatibility with local MinIO instances and test containers.
  - Configured modern `S3Configuration` checksum calculations (`WHEN_REQUIRED`) together with `LegacyMd5Plugin` to prevent MD5 verification errors when using the native Java URL connection client or older S3 storage systems.
* Added – Service Provider Discovery
  - Introduced Java `ServiceLoader` support for automatic discovery of Driven Adapter implementations.
  - Added `RepositoryProvider` and `MessageSenderProvider` interfaces.
  - Adapter modules register their implementations via `META-INF/services` and select suitable strategies based on application properties.
  - Preserved explicit strategy registration and default strategies, with existing in-memory and logging fallbacks.
  - Removed the need for Jexxa Core to reference concrete JDBC, JMS, or S3 implementations.


## \[5.0.0-RC4] - 2026-11-26
**fixed**
- updated dependencies
- removed unrequired dependencies

## \[5.0.0-RC3] - 2026-11-20
**Changed**
- added adapter-micrometer

## \[5.0.0-RC2] - 2026-11-12
**Changed**
- Refactored JexxaAdapters into independently usable Maven modules:
  - `adapter-esp-test` – added test dependency for adapter-esp

### Fixed
- Updated dependencies 
- Code cleanup 

## \[5.0.0-RC1] - 2026-11-08

### 5.0.0 – Modularization of JexxaAdapters

**Changed**
- Refactored JexxaAdapters into independently usable Maven modules:
  - `adapter-core` – shared adapter abstractions and interfaces.
  - `adapter-jdbc` – JDBC integration.
  - `adapter-jms` – JMS integration.
  - `adapter-rest` – REST integration.
  - `adapter-s3` – S3 integration.
  - `adapter-esp`– Event Stream Processing integration
- Replaced the previous `adapter-api` and `common-adapters` module structure.
- Separated technology-specific dependencies to reduce unnecessary transitive dependencies.
- Introduced `jexxa-adapters-bom` for centralized dependency version management.

**Migration**
- Replace dependencies on `adapter-api` and `common-adapters` with the required individual adapter modules.
- Update affected imports to the new package structure.
- Optionally import `jexxa-adapters-bom` to manage adapter versions centrally.

**Breaking Change:** Existing Maven dependencies and affected Java package imports must be updated.

### Changed
* refactor(s3): replace minio-client with lightweight AWS SDK v2
  - Switched dependency from `io.minio:minio` to `software.amazon.awssdk:s3` combined with `url-connection-client` to drastically reduce transitive dependencies (no Netty/Jackson) and eliminate AGPLv3-related licensing friction.
  - Renamed `S3Client` to `S3Facade` to resolve naming conflicts with the official AWS `S3Client` interface and clean up fully qualified class names.
  - Encapsulated configuration parsing into a typsafe internal `S3Config` record within `S3Facade` for fail-fast validation during construction.
  - Introduced `io.jexxa.s3.force-path-style` property in `S3Properties` to allow toggleable URL routing, defaulted to `true` to ensure full out-of-the-box compatibility with local MinIO instances and test containers.
  - Configured modern `S3Configuration` checksum calculations (`WHEN_REQUIRED`) together with `LegacyMd5Plugin` to prevent MD5 verification errors when using the native Java URL connection client or older S3 storage systems.
* Added – Service Provider Discovery
  - Introduced Java `ServiceLoader` support for automatic discovery of Driven Adapter implementations.
  - Added `RepositoryProvider` and `MessageSenderProvider` interfaces.
  - Adapter modules register their implementations via `META-INF/services` and select suitable strategies based on application properties.
  - Preserved explicit strategy registration and default strategies, with existing in-memory and logging fallbacks.
  - Removed the need for Jexxa Core to reference concrete JDBC, JMS, or S3 implementations.
## \[4.2.0] - 2026-10-28 
### Added
- **InProcessPubSub:** Added a lightweight, thread-safe, in-process publish/subscribe mechanism for loosely coupled communication within an application.
  - Supports type-based subscriptions, including inheritance and interfaces.
  - Supports multiple subscribers per message type and subscriptions to all messages.
  - Delivers messages synchronously in the publisher's thread, without holding internal locks during subscriber execution.
  - Can be reused across Jexxa and JLegMed without introducing framework-specific dependencies.

### Fix
- Updated dependencies
- *(deps-dev)* Bump org.codehaus.mojo:versions-maven-plugin ([#293](https://github.com/jexxa-projects/JexxaAdapters/issues/293)) - ([2e8cb3b](https://github.com/jexxa-projects/JexxaAdapters/commit/2e8cb3b625c89897cd97b2422f05d83b6b6fec51))
- *(deps-dev)* Bump org.sonatype.central:central-publishing-maven-plugin ([#294](https://github.com/jexxa-projects/JexxaAdapters/issues/294)) - ([f56eabd](https://github.com/jexxa-projects/JexxaAdapters/commit/f56eabd9408fbb2d96480d4137687d5fdc202208))


## \[4.1.10] - 2026-10-14
### Fix
- Updated dependencies
- *(deps-dev)* Bump com.h2database:h2 from 2.4.240 to 2.5.250 - ([8058bad](https://github.com/jexxa-projects/JexxaAdapters/commit/8058bad390829b42f73d62031a40c7d5cbbbed7a))


## \[4.1.9] - 2026-09-26
### Fix
- Updated dependencies
- *(deps-dev)* Bump org.codehaus.mojo:versions-maven-plugin - ([6ac22d2](https://github.com/jexxa-projects/JexxaAdapters/commit/6ac22d2fc3abb58b7429d80b6a5263a9913168c3))
- *(deps-dev)* Bump org.apache.maven.plugins:maven-install-plugin - ([532fbf5](https://github.com/jexxa-projects/JexxaAdapters/commit/532fbf5e03111fc23d674cfd757c422ec6d0ede9))

## \[4.1.7] - 2026-09-06
### Fix
- Updated dependencies
- *(deps-dev)* Bump org.xerial:sqlite-jdbc from 3.53.2.1 to 3.53.4.0 - ([bd644f0](https://github.com/jexxa-projects/JexxaAdapters/commit/bd644f07846777d288ba2bc98b3e6c48c30ae70e))

## \[4.1.6] - 2026-08-22
### Fix
- Updated dependencies


## \[4.1.5] - 2026-08-08
### Fix
- Updated dependencies

- *(build)* Updated command for sonar:sonar so that namespace is explicitly set - ([2d51d23](https://github.com/jexxa-projects/JexxaAdapters/commit/2d51d238a474e294f2dd1589a6b5a3b9764996f3))
- *(build)* Added explizit commit hash for actions - ([5349809](https://github.com/jexxa-projects/JexxaAdapters/commit/5349809137dab80b52d4c43c3986b4d60ec3b226))

- *(deps-dev)* Bump org.xerial:sqlite-jdbc from 3.53.2.0 to 3.53.2.1 - ([46902f6](https://github.com/jexxa-projects/JexxaAdapters/commit/46902f6beedfc7decac97dcaccd67d134ead29f3))
- *(deps-dev)* Bump org.apache.maven.plugins:maven-jar-plugin - ([fde1d9b](https://github.com/jexxa-projects/JexxaAdapters/commit/fde1d9be3f65759e67e2ee5fefaf38e1ef09a304))

## \[4.1.4] - 2026-07-12
### Fix
- *(deps-dev)* Bump org.postgresql:postgresql from 42.7.12 to 42.7.13 - ([bad7a95](https://github.com/jexxa-projects/JexxaAdapters/commit/bad7a951c985c557dd8d9b308ed425dc2530e0a1))
- *chore(deps):* bump com.fasterxml.jackson.core:jackson-databind
- *chore(deps):* bump com.fasterxml.jackson.core:jackson-core

## \[4.1.3] - 2026-07-01
### Fix
- Updated dependencies

### 🐛 Bug Fixes

- *(jdbc)* Improved validation of db name by adding regex pattern and using enquoteIdentifier to use dbName as identifier - ([5849220](https://github.com/jexxa-projects/JexxaAdapters/commit/5849220299ccbf60b0c9b7f4d5b7bee4aa984665))
- *(jdbc)* Suppress warning java:S2077 after improving validation of db name by adding regex pattern and using enquoteIdentifier to use dbName as identifier - ([e466b60](https://github.com/jexxa-projects/JexxaAdapters/commit/e466b600e5901b19bc0f734b271f2453a633124b))

## \[4.1.2] - 2026-06-11
### Fix
- Updated dependencies

## \[4.1.1] - 2026-05-22
### Fix

- Removed withoutPadding in encodeFilename to be compatible with S3KeyValueRepository - ([81e75bf](https://github.com/jexxa-projects/JexxaAdapters/commit/81e75bf23447730418a807854fea3606d47f135b))
- Added Suppression annotation to avoid unused warning - ([2670ee8](https://github.com/jexxa-projects/JexxaAdapters/commit/2670ee8d6ab53c39a0056125cd8066b79f73ff25))

## \[4.1.0] - 2026-05-14

### Added

- S3CachedKeyValueRepository to replace S3Repository in future versions - ([f22e46c](https://github.com/jexxa-projects/JexxaAdapters/commit/f22e46c287834f0a0ece89ec9c373e418be2512f))

### Docu

- Corrected link to version in README.md - ([45295c0](https://github.com/jexxa-projects/JexxaAdapters/commit/45295c05bfa8378ae57673928ed660b1668c32c9))
- Corrected dependency scope for common-adapters dependency - ([a4f25a9](https://github.com/jexxa-projects/JexxaAdapters/commit/a4f25a962a9bc9d2f6f13d67c11bc45f3c600e96))

### Fixed
- Updated dependencies

## \[4.0.0] - 2026-04-29
### Changed
- **Breaking Change (Coordinates)**: Unified Maven GroupIDs and ArtifactIDs to improve SBOM data quality and supply chain clarity.
  - Parent: `io.jexxa:jexxa-adapters` -> `io.jexxa:adapters`
  - Modules now inherit the base GroupID `io.jexxa`.
- **Compliance**: Updated SBOM generation to **CycloneDX Schema 1.6** for BSI TR-03183-2 compliance.

- **Breaking Change (API)**:
  - `IRepository` and `IObjectStore` now requires explicit initialization via `init()` method.

### Fixed
* dependabot[bot]* Today 01:57 Bump org.postgresql:postgresql from 42.7.10 to 42.7.11
* dependabot[bot]* Today 01:56 Bump com.fasterxml.jackson.core:jackson-core from 2.21.2 to 2.21.3

## \[3.1.0] - 2026-04-28
### Added
* When creating a repository, the desired table or directory name can now be specified.  
* Explicit SBOM creation
* java-doc for the parent project

### Fixed
* Updated dependencies
- **Security**: Updated `org.bouncycastle:bcprov-jdk18on` from 1.82 to 1.84.
  - Fixes [CVE-2026-0636](https://nist.gov) (CVSS 5.3 - Medium).
  - Addresses an LDAP injection vulnerability in `LDAPStoreHelper`.
  - *Impact*: Projects using LDAP-based certificate stores are no longer vulnerable to improper neutralization of special elements.

## \[3.0.5] - 2026-04-23
### Fixed
* Updated dependencies

## \[3.0.4] - 2026-04-03
### Fixed
* Updated dependencies

## \[3.0.3] - 2026-03-07
### Fixed
* Updated dependencies

## \[3.0.2] - 2026-02-07
### Fixed
* Fixed S3 warn message: If a file does not exist, we just show a debug message
* Updated dependencies

## \[3.0.1] - 2025-12-18
### Fixed
* Access and secret information for S3 storage are now correctly read from a specified file 
* Updated dependencies


## \[3.0.0] - 2025-11-07
### Changed
* Library will only be offered Java version >= 25 
* Removed deprecated classes from 2.x 

### Fixed
* Updated dependencies 

## \[2.6.0] - 2025-10-07
### Fix
* S3 implementation for `ObjectStore` and `Repository` now uses a prefix of <aggregate-name> in lower cases to avoid conflicts with aggregates using the same key.

### Added 
* Property `S3_APPLICATION_PREFIX` to define an application-specific prefix to simplify reusing a bucket with multiple applications 

## \[2.5.0] - 2025-10-06
### Added
* S3 Facade and Implementation for `ObjectStore` and `Repository`

## \[2.4.0] - 2025-09-06
### Added
* JexxaContext: Method to validate used technology stacks

## \[2.3.0] - 2025-07-24
### Added
* Method to get the class of a serializedLambda

### Changed
* Method `methodNameFromLambda` only returns the method name 

## \[2.2.0] - 2025-07-23
### Added
* Methods to enable/disable JDBC connection sharing
* Added utility method to validate a JDBC connection

### Fixed
* Updated dependencies
* Disabled JDBC connection sharing by default → This feature can only be used in single-threaded applications

## \[2.1.7] - 2025-06-25
### Fixed
* Updated dependencies

## \[2.1.6] - 2025-05-26
### Fixed
* Updated dependencies
* Moved the deployment process from the legacy OSS deploy server to the new central sonatype

## \[2.1.5] - 2025-04-15
### Fixed
* Updated dependencies

## \[2.1.4] - 2025-03-18
### Fixed
* Updated dependencies

## \[2.1.3] - 2025-02-04
### Fixed
* Updated dependencies

## \[2.1.2] - 2024-12-17
### Fixed
* Updated dependencies

## \[2.1.1] - 2024-11-01
### Fixed
* Updated dependencies

## \[2.1.0] - 2024-10-12
### Added
Added:
* `SharedInvocationHandler` that does not init a transaction
* `TransactionalInvocationHandler` that replaces `DefaultInvocationHandler`
* Possibility to define a new default `InvocationHandler`
* Possibility to define a `InvocationHandler` for a specific object

### Changed
* `DefaultInvocationHandler` is declared deprecated and is replaced by `TransactionalInvocationHandler`

### Fixed
* `PreparedStatement` now uses '?' as placeholder instead of '?::<type>' expect as for type JSON. This fixes a compatibility issue with databases such as oracle db that did not support type conversion as part of placeholder.

* Updated dependencies

## \[2.0.6] - 2024-10-05
### Fixed
* Updated dependencies

## \[2.0.5] - 2024-08-31
### Fixed
* Updated dependencies

## \[2.0.4] - 2024-08-01
### Fixed
* Updated dependencies
* Validate JMS properties before creating a JMSConnection. At least Driver and URL must be specified.

## \[2.0.3] - 2024-05-29
### Fixed
* Updated dependencies

## \[2.0.2] - 2024-05-13
### Fixed
* Updated dependencies

## \[2.0.1] - 2024-04-12
### Fixed
* Updated dependencies

## \[2.0.0] - 2024-03-16
### Removed
* Deprecated classes `RepositoryManager`, `ObjectStoreManager`, and `MessageSenderManager`. Instead, `RepositoryFactory`, `ObjectStoreFactory`, and `MessageSenderFactory` must be used.

### Fixed
* Updated dependencies


## \[1.3.0] - 2024-02-25
### Added
* `TransactionalOutboxSender`: Properties `outbox.table` to define the used table name. See [here](adapter-core/src/test/resources/application.properties) for an example.

* Added: `RepositoryFactory`, `ObjectStoreFactory`, and `MessageSenderFactory` as replacement for `RepositoryManager`, `ObjectStoreManager`, and `MessageSenderManager`

### Deprecated
* Declared `RepositoryManager`, `ObjectStoreManager`, and `MessageSenderManager` as deprecated because they are factories that is not obvious due to their names and APIs

### Fixed
* `TransactionalOutputSender`: The transactional outbox sender can now be used without a running transaction.  
* Updated dependencies

## \[1.2.0] - 2024-02-17
### Added
* Functional interfaces `SerializableBiConsumer` and `SerializableBiFunction`
* Method to query method name from lambda

## \[1.1.0] - 2024-02-14
### Added
* JDBC-Adapters:
  * `JDBCConnection`: added methods to create SQL builder without prefix `create`
  * `JDBCConnection`: declared methods with `create` prefix as deprecated
* JMS-Adapters:
  * `TextMessageListener`: Added listener class that converts content of byte and text messages into a string  

## \[1.0.1] - 2024-01-04
### Fixed
-  Updated dependencies
-  Code cleanup reported from static code analysis (documentation, corrected exception handling, ...)

## \[1.0.0] - 2023-12-15
- First public release

## \[0.5.0] - 2023-12-10 (RC-2 for release 1.0.0)
### Added 
### Changed
- adapter-api:
  - This release is now part of this multi-maven project JexxaAdapters. The reason for this is that the number of changes should be small because we belong to standard APIs   
  - The current version is based on jexxa-adapter-api, which becomes now obsolete
  - The artifactID changed from jexxa-adapter-api to adapter-api 
  - To indicate this change, adapter-api starts with the same version number as Jexxa Adapters 

### Added
- Health checks   

## \[0.4.0] - 2023-12-09 (RC-1 for release 1.0.0)
### Added
- Added ApplicationBanner to show application-specific information at startup 

### Changed
- JDBC properties are now accessed via methods so that an application can add a specific prefix 

## \[0.3.0] - 2023-12-05 (RC for release 1.0.0)
### Added
- Scheduler now supports a fixed number of iterations. 
- Listener for Scheduler that can be configured via their API 

## \[0.2.1] - 2023-11-29
### Fix
- Fixed missing parent pom   

## \[0.2.0] - 2023-11-28
### Changed 
- Renamed packages into driving and driven adapters 
- Moved repository

### Added 
- Scheduler

## \[0.1.1] - 2023-11-26

### Fixed
- POM.xml so that it includes all required information to be uploaded to maven central 

## \[0.1.0] - 2023-11-26

### Added
- Initial version that is tracked in ChangeLog