# diq-template-java

Reference Spring Boot 3.4 + Java 21 Virtual Threads microservice template for **DisputeIQ** (Gradle 8.10.2, Checkstyle, multi-tenant `diq-common-starter` integration).

## Usage

Create new DisputeIQ backend services from this template so they inherit:
- Java 21 toolchain + Virtual Threads enabled.
- Standardized Checkstyle, EditorConfig, Commitlint, and Lefthook configuration.
- `diq-platform-libs` multi-tenant & observability defaults.

## Build & Verify

```powershell
Set-Location D:\Projects\disputeiq\diq-template-java
.\gradlew.bat check --no-daemon
```
