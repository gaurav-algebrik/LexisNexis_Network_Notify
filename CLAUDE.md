# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Build Commands

```bash
# Build all modules
cd cibil-data-service && mvn clean install

# Build without tests
cd cibil-data-service && mvn clean install -DskipTests

# Run tests
cd cibil-data-service && mvn test

# Run single module tests
cd cibil-data-service && mvn test -pl <module-name>

# Run the application
cd cibil-data-service && mvn spring-boot:run -pl cibil-data-core

# Build Docker image
cd cibil-data-service && mvn clean package -DskipTests
docker build -t cibil-data-service .
```

## Architecture

### Multi-Module Maven Project

The `cibil-data-service` is a Spring Boot 3.3.4 multi-module project (Java 17) that provides a unified API for fetching credit bureau data from multiple providers.

**Modules:**
- **cibil-data-core**: Main application entry point (`CibilDataApplication`), controllers, and mock services. Exposes REST APIs on port 8080.
- **cibil-data-common**: Shared models (`BureauPullRequest`, `BureauPullResponse`), interfaces (`CommonBureauService`), exceptions, and utilities used across all integration modules.
- **transunion-integration**: TransUnion SOAP client integration with XML payload handling. Contains generated JAXB models in `models/generated/`.
- **equifax-integration**: Equifax REST client integration via OpenFeign. Includes request/response converters.
- **lexis-nexis-integration**: LexisNexis integration for fraud detection (Fraud Intelligence Score 2.0) and identity verification (InstantID).
- **spring-enum-validation**: Custom enum validation utilities.

### Request Flow Pattern

1. Requests hit `BureauController` at `/v1/bureau` with `x-platform-id` header (TU, EQ, EX)
2. `BureauServiceFactory` routes to the appropriate `CommonBureauService` implementation based on platform
3. Each integration module implements `CommonBureauService.fetchCustomerBureau()`
4. Bureau credentials are fetched dynamically per-request via `ConfigInterceptor` → `DynamicConfigProvider` (no hardcoded credentials)

### LexisNexis-Specific Endpoints

`LexisNexisController` at `/v1/lexis-nexis`:
- `POST /fraud-intel` - Fraud Intelligence Score 2.0 (Bankcard, Retail, Synthetic identity fraud)
- `POST /instant-id` - InstantID identity verification with CVI scoring

### Key Patterns

- **Factory Pattern**: `BureauServiceFactory` selects bureau service by platform enum
- **OpenFeign Clients**: HTTP clients with fallback factories for resilience
- **Dynamic Configuration**: Bureau credentials loaded per-request via interceptor, not from environment variables
- **Converters**: Request/response mapping between Algebrik models and vendor-specific formats (e.g., `EquifaxToBureauResponseConverter`)

### Environment Variables (Docker)

LexisNexis integration requires:
- `LEXIS_NEXIS_BASE_URL`, `LEXIS_NEXIS_USERNAME`, `LEXIS_NEXIS_PASSWORD`
- `LEXIS_NEXIS_INSTANT_ID_USERNAME`, `LEXIS_NEXIS_INSTANT_ID_PASSWORD`
- `CONFIG_API_URL` - External config API for dynamic bureau credentials

Note: TransUnion and Equifax credentials are loaded dynamically from CONFIG_API_URL, not from environment variables.
