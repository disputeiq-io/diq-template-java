# diq-template-java

Reference Java 21 / Spring Boot 3.4 service template built with Gradle for `disputeiq-platform`.

- Applies `gradle/java-conventions.gradle` for Spotless, Checkstyle, JUnit 5, and JaCoCo gates.
- Uses `diq-common-starter` (`TenantContext` via `ScopedValue`, zero `ThreadLocal`).
- Enforces hexagonal package boundaries via `ArchitectureTest` (ArchUnit).
