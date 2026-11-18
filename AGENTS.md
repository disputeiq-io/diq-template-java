# diq-template-java

Reference Java 21 / Spring Boot 3.4 service template for `disputeiq-platform`.

- Inherits `io.disputeiq:diq-parent` for Spotless, Checkstyle, Surefire, and JaCoCo gates.
- Uses `diq-common-starter` (`TenantContext` via `ScopedValue`, zero `ThreadLocal`).
- Enforces hexagonal package boundaries via `ArchitectureTest` (ArchUnit).
