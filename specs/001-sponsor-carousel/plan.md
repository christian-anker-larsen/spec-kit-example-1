# Implementation Plan: Sponsor Image Carousel

**Branch**: `001-sponsor-carousel` | **Date**: 2025-11-06 | **Spec**: [spec.md](./spec.md)
**Input**: Feature specification from `/specs/001-sponsor-carousel/spec.md`

**Note**: This template is filled in by the `/speckit.plan` command. See `.specify/templates/commands/plan.md` for the execution workflow.

## Summary

Build a web-based sponsor image carousel application that displays rotating sponsor images on a community hall TV (5-second intervals) with admin capabilities for managing images (upload, view, delete). The solution uses Spring Boot for backend services, Spring MVC with Thymeleaf for server-rendered frontend, Azure Blob Storage for image persistence, and vanilla CSS for styling. Authentication protects admin functions, ensuring only authorized users can manage sponsor images.

## Technical Context

**Language/Version**: Java 17 (LTS)  
**Primary Dependencies**: 
- Spring Boot 3.2.x (backend framework)
- Spring MVC + Thymeleaf (server-side rendering for frontend)
- Spring Security (authentication and authorization)
- Azure Storage Blob SDK (image storage)
- Spring Data JPA + H2/PostgreSQL (metadata persistence)
- Vanilla CSS (styling, no frameworks)

**Storage**: 
- Azure Blob Storage (image files: JPG, PNG, GIF, WebP up to 4MB)
- Relational database (image metadata: filename, upload date, size, blob URL)
  - H2 for development
  - PostgreSQL for production

**Testing**: 
- JUnit 5 (unit tests)
- Spring Boot Test (integration tests)
- Mockito (mocking dependencies)
- TestContainers (database integration tests)
- Azurite (Azure Storage emulator for local testing)

**Target Platform**: Web browsers (modern browsers supporting HTML5, CSS3, ES6+)
- Display view: Full-screen carousel on community hall TV browser
- Admin view: Responsive admin interface for desktop/tablet

**Project Type**: Web application (monolithic Spring Boot with server-side rendering)

**Performance Goals**: 
- Image transitions: Smooth 5-second intervals with <100ms transition time
- Upload response: <3 seconds for 4MB file upload to Azure
- Page load: Admin interface <1 second initial load
- Carousel load: <500ms to display first image

**Constraints**: 
- Maximum image size: 4MB per file
- Supported formats: JPEG, PNG, GIF, WebP only
- Browser compatibility: Modern browsers (Chrome 90+, Firefox 88+, Safari 14+)
- Session timeout: 30 minutes inactivity
- Maximum concurrent uploads: 1 per admin session

**Scale/Scope**: 
- Expected users: 2-5 concurrent admins, 1 display screen
- Image capacity: Up to 100 sponsor images
- Storage: ~400MB maximum (100 images × 4MB)
- Uptime: 8+ hours continuous operation for display

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

### I. Single Responsibility Principle (SRP)
- ✅ **Controllers**: Each controller handles ONE concern (DisplayController for carousel view, AdminController for admin operations, AuthController for authentication)
- ✅ **Services**: ImageService (upload/delete), CarouselService (display logic), StorageService (Azure Blob operations), AuthenticationService (security)
- ✅ **Models**: SponsorImage (image metadata), AdminUser (user data), separate from infrastructure concerns
- ✅ **Separation**: Business logic (services) separated from data access (repositories) and external I/O (Azure SDK adapters)

### II. Open/Closed Principle (OCP)
- ✅ **Storage abstraction**: Define StorageRepository interface, implement AzureBlobStorageRepository (can extend to AWS S3, local filesystem without modifying consumers)
- ✅ **Authentication**: Use Spring Security abstractions, can extend with OAuth2/LDAP providers without changing controllers
- ✅ **Image validation**: Strategy pattern for format validators (JpegValidator, PngValidator, etc.) - add new formats without modifying existing code
- ✅ **Future extensions**: Carousel rotation strategy (fixed 5s now, can add user-configurable intervals via new implementations)

### III. Liskov Substitution Principle (LSP)
- ✅ **Repository contracts**: All StorageRepository implementations honor same upload/delete/retrieve contracts
- ✅ **Spring interfaces**: Proper use of JpaRepository<T, ID>, no contract violations in custom repositories
- ✅ **Service interfaces**: ImageService interface ensures any implementation provides consistent behavior
- ✅ **Testing**: Mock implementations in tests behave identically to production implementations

### IV. Interface Segregation Principle (ISP)
- ✅ **Focused interfaces**: StorageRepository (upload, delete, getUrl), ImageMetadataRepository (CRUD), CarouselDisplayService (getImages)
- ✅ **No fat interfaces**: Avoid single "ImageManagementService" doing everything; split by client needs
- ✅ **Controller dependencies**: DisplayController only depends on CarouselDisplayService (not upload/delete operations)
- ✅ **Admin dependencies**: AdminController depends on ImageService (not authentication concerns)

### V. Dependency Inversion Principle (DIP)
- ✅ **Service layer abstractions**: Controllers depend on service interfaces (ImageService, StorageService), not concrete implementations
- ✅ **Repository abstractions**: Services depend on repository interfaces, not concrete JPA/Azure SDK classes
- ✅ **Dependency injection**: All dependencies injected via Spring @Autowired or constructor injection
- ✅ **External services**: Azure Blob Storage accessed through adapter implementing StorageRepository interface

### Code Quality Gates
- ✅ **Unit test coverage**: Target >80% on service layer, 100% on critical paths (upload validation, authentication)
- ✅ **Integration tests**: Test Azure Blob integration with Azurite emulator, database with TestContainers
- ✅ **Method complexity**: Keep controller methods <20 lines, service methods <30 lines, cyclomatic complexity <10
- ✅ **Immutability**: Use immutable DTOs for data transfer, @Transactional for atomic operations
- ✅ **Documentation**: JavaDoc on all public service methods, OpenAPI spec for REST endpoints

### Development Workflow Gates
- ✅ **Test-first**: Write controller tests before implementation, service unit tests before service code
- ✅ **Red-Green-Refactor**: Failing tests → implementation → refactor while tests pass
- ✅ **Code review**: All PRs reviewed for SOLID compliance before merge

**Initial Assessment**: ✅ ALL GATES PASS - Architecture designed with SOLID principles, clean separation of concerns, proper abstraction layers.

## Project Structure

### Documentation (this feature)

```text
specs/001-sponsor-carousel/
├── plan.md              # This file (/speckit.plan command output)
├── research.md          # Phase 0 output (/speckit.plan command)
├── data-model.md        # Phase 1 output (/speckit.plan command)
├── quickstart.md        # Phase 1 output (/speckit.plan command)
├── contracts/           # Phase 1 output (/speckit.plan command)
│   └── openapi.yaml     # REST API specification
└── tasks.md             # Phase 2 output (/speckit.tasks command - NOT created by /speckit.plan)
```

### Source Code (repository root)

```text
sponsor-carousel/
├── src/
│   ├── main/
│   │   ├── java/com/communityapp/carousel/
│   │   │   ├── controller/          # Spring MVC controllers
│   │   │   │   ├── DisplayController.java       (carousel view)
│   │   │   │   ├── AdminController.java         (upload, delete, list)
│   │   │   │   └── AuthController.java          (login, logout)
│   │   │   ├── service/             # Business logic (SOLID: SRP)
│   │   │   │   ├── ImageService.java            (interface)
│   │   │   │   ├── ImageServiceImpl.java        (upload, delete, validation)
│   │   │   │   ├── CarouselService.java         (interface)
│   │   │   │   ├── CarouselServiceImpl.java     (display logic)
│   │   │   │   ├── StorageService.java          (interface - SOLID: DIP)
│   │   │   │   └── AzureBlobStorageService.java (Azure SDK adapter)
│   │   │   ├── repository/          # Data access layer
│   │   │   │   ├── SponsorImageRepository.java  (JPA repository)
│   │   │   │   └── AdminUserRepository.java     (JPA repository)
│   │   │   ├── model/               # Domain entities
│   │   │   │   ├── SponsorImage.java            (JPA entity)
│   │   │   │   └── AdminUser.java               (JPA entity)
│   │   │   ├── dto/                 # Data transfer objects (immutable)
│   │   │   │   ├── ImageUploadRequest.java
│   │   │   │   ├── ImageResponse.java
│   │   │   │   └── CarouselImageDto.java
│   │   │   ├── config/              # Configuration classes
│   │   │   │   ├── SecurityConfig.java          (Spring Security)
│   │   │   │   ├── AzureStorageConfig.java      (Blob client setup)
│   │   │   │   └── WebMvcConfig.java            (MVC settings)
│   │   │   ├── validation/          # SOLID: OCP - extensible validators
│   │   │   │   ├── ImageValidator.java          (interface)
│   │   │   │   ├── FileSizeValidator.java
│   │   │   │   └── FileTypeValidator.java
│   │   │   └── exception/           # Exception handling
│   │   │       ├── ImageUploadException.java
│   │   │       ├── StorageException.java
│   │   │       └── GlobalExceptionHandler.java
│   │   └── resources/
│   │       ├── templates/           # Thymeleaf templates
│   │       │   ├── display.html     (carousel full-screen view)
│   │       │   ├── admin.html       (image management)
│   │       │   └── login.html       (authentication)
│   │       ├── static/
│   │       │   ├── css/
│   │       │   │   ├── carousel.css (vanilla CSS for display)
│   │       │   │   └── admin.css    (vanilla CSS for admin)
│   │       │   └── js/
│   │       │       └── carousel.js  (5-second rotation logic)
│   │       ├── application.yml      (Spring Boot configuration)
│   │       └── application-dev.yml  (development profile)
│   └── test/
│       ├── java/com/communityapp/carousel/
│       │   ├── controller/          # Controller integration tests
│       │   │   ├── DisplayControllerTest.java
│       │   │   └── AdminControllerTest.java
│       │   ├── service/             # Service unit tests
│       │   │   ├── ImageServiceImplTest.java
│       │   │   └── CarouselServiceImplTest.java
│       │   ├── integration/         # Full integration tests
│       │   │   ├── AzureBlobStorageIntegrationTest.java (Azurite)
│       │   │   └── ImageUploadIntegrationTest.java
│       │   └── repository/          # Repository tests (TestContainers)
│       │       └── SponsorImageRepositoryTest.java
│       └── resources/
│           ├── application-test.yml  (test configuration)
│           └── test-images/          (sample images for testing)
├── pom.xml                           # Maven dependencies
└── README.md                         # Project overview
```

**Structure Decision**: Web application with monolithic Spring Boot architecture. Server-side rendering via Thymeleaf eliminates need for separate frontend/backend directories. Clean layering: Controller → Service → Repository → External (Azure), following SOLID principles with clear separation of concerns.

## Complexity Tracking

**No violations found** - All constitution gates pass. Design follows SOLID principles throughout.

---

## Phase 0: Research (COMPLETED)

**Output**: `research.md` - All technical unknowns resolved

### Key Decisions Made:
1. **Architecture**: Monolithic Spring Boot with Thymeleaf (simplicity over microservices)
2. **Storage**: Azure Blob Storage with repository abstraction (DIP compliance)
3. **Authentication**: Spring Security form-based login (extensible to OAuth2 via OCP)
4. **Frontend**: Vanilla JavaScript carousel (no framework overhead, 8+ hour stability)
5. **Validation**: Strategy pattern validators (OCP-compliant, extensible)
6. **Testing**: JUnit 5 + TestContainers + Azurite (full integration testing)

---

## Phase 1: Design & Contracts (COMPLETED)

### Artifacts Generated:

1. **data-model.md**: Entity definitions with JPA mappings
   - `SponsorImage`: Image metadata with Azure Blob URL reference
   - `AdminUser`: User credentials with Spring Security integration
   - `CarouselState`: Runtime-only (JavaScript, not persisted)
   - DTOs: Immutable records for data transfer (ImageResponse, CarouselImageDto)

2. **contracts/openapi.yaml**: REST API specification
   - Display endpoints: `/display`, `/api/carousel/images` (public)
   - Admin endpoints: `/admin`, `/admin/upload`, `/admin/images/{id}` (authenticated)
   - Authentication: `/login`, `/logout` (session-based)
   - Full request/response schemas with validation rules

3. **quickstart.md**: Development setup guide
   - Local development with Docker (Azurite + PostgreSQL)
   - Azure production deployment steps
   - Testing commands and performance benchmarks
   - Troubleshooting guide

---

## Final Constitution Check (Post-Design)

### SOLID Principles Validation

✅ **Single Responsibility Principle (SRP)**
- **Data Model**: Each entity has one purpose (SponsorImage = metadata, AdminUser = credentials)
- **Services**: ImageService (upload/delete), CarouselService (display), StorageService (Azure I/O)
- **DTOs**: Separate DTOs for admin view (ImageResponse) vs public view (CarouselImageDto)
- **Validation**: Confirmed in data-model.md - no mixed concerns

✅ **Open/Closed Principle (OCP)**
- **Storage abstraction**: StorageService interface allows switching from Azure to AWS/local without code changes
- **Validators**: Strategy pattern documented in research.md - add new file types by creating new validator classes
- **Authentication**: Spring Security abstractions enable OAuth2 extension (research.md Section 3)
- **Carousel rotation**: Fixed 5s interval, but architecture allows future configurability via strategy pattern

✅ **Liskov Substitution Principle (LSP)**
- **AdminUser implements UserDetails**: Honors Spring Security contract (data-model.md)
- **Repository implementations**: All JpaRepository implementations follow contract (no postcondition violations)
- **Mock testing**: Test doubles can substitute production implementations (research.md Section 8)

✅ **Interface Segregation Principle (ISP)**
- **Focused repositories**: SponsorImageRepository (image queries), AdminUserRepository (user queries) - no fat interfaces
- **Service interfaces**: Each service interface focused (ImageService, CarouselService, StorageService)
- **API contracts**: Separate endpoints for display vs admin concerns (openapi.yaml)
- **DTOs**: Different DTOs for different clients (CarouselImageDto for display, ImageResponse for admin)

✅ **Dependency Inversion Principle (DIP)**
- **Service abstractions**: Controllers depend on service interfaces (data-model.md DTOs decouple layers)
- **Storage abstraction**: Services depend on StorageService interface, not Azure SDK directly (research.md Section 2)
- **Entity independence**: SponsorImage stores blob URL as string, no Azure SDK dependency
- **Dependency injection**: All dependencies injected via Spring (documented in quickstart.md)

### Code Quality Standards Validation

✅ **Testability**
- **Unit testing**: Services use injected dependencies, easily mockable (research.md Section 8)
- **Integration testing**: TestContainers for PostgreSQL, Azurite for Azure Storage (quickstart.md)
- **Coverage targets**: >80% service layer, 100% critical paths (documented in Constitution Check)

✅ **Readability**
- **Self-documenting code**: DTOs as immutable records, clear entity names (data-model.md)
- **Method complexity**: Guidelines set (controller <20 lines, services <30 lines, cyclomatic <10)
- **Documentation**: OpenAPI spec for API, JavaDoc for services, quickstart for setup

✅ **Immutability**
- **DTOs**: All DTOs are Java records (immutable by default) - ImageResponse, CarouselImageDto (data-model.md)
- **Side effects isolated**: Azure Blob operations in StorageService, database writes in @Transactional services

### Development Workflow Validation

✅ **Code Review Requirements**
- All changes require peer review (constitution requirement)
- SOLID principle verification mandatory
- OpenAPI contract acts as review reference

✅ **Test-First Discipline**
- Red-Green-Refactor cycle documented in research.md Section 8
- Test examples provided (unit, integration, contract tests)

✅ **Documentation**
- Public APIs documented (OpenAPI spec)
- Setup procedures (quickstart.md)
- Architecture decisions (research.md)
- No ADRs needed yet (no principle trade-offs)

---

## Implementation Readiness

### ✅ All Prerequisites Met

1. **Technical decisions made**: Java 17, Spring Boot 3.2, Azure Blob Storage, PostgreSQL
2. **Architecture defined**: Monolithic with clean layers (Controller → Service → Repository → External)
3. **Data model complete**: Entities, relationships, validation rules, DTOs
4. **API contracts defined**: OpenAPI specification with all endpoints
5. **Development environment documented**: Docker setup, local testing, Azure deployment
6. **SOLID compliance verified**: All five principles validated post-design
7. **Agent context updated**: GitHub Copilot now aware of Java 17 + Spring stack

### 📋 Next Steps

**Command**: `/speckit.tasks`

This will generate `tasks.md` with implementation tasks organized by user story:
- **P1: Public Display Carousel** - Core functionality (independently deliverable)
- **P2: Upload Sponsor Images** - Admin content management
- **P2: View and Delete Images** - Admin content control
- **P3: Admin Authentication** - Security layer

Each task will include:
- Exact file paths from project structure
- Test requirements (unit + integration)
- SOLID principle verification steps
- Acceptance criteria from spec.md

---

## Summary

**Branch**: `001-sponsor-carousel`  
**Status**: ✅ Planning Complete - Ready for Implementation

**Generated Artifacts**:
- ✅ `plan.md` (this file) - Technical context, architecture, SOLID validation
- ✅ `research.md` - Technology decisions, best practices, implementation patterns
- ✅ `data-model.md` - Entities, relationships, DTOs, database schema
- ✅ `contracts/openapi.yaml` - REST API specification
- ✅ `quickstart.md` - Development setup, deployment guide

**Constitution Compliance**: ✅ ALL GATES PASS
- Single Responsibility: Clear separation of concerns
- Open/Closed: Extensible via interfaces and strategies
- Liskov Substitution: Proper contract honoring
- Interface Segregation: Focused, client-specific interfaces
- Dependency Inversion: Abstractions throughout

**Performance Targets**:
- Upload: <3s for 4MB files
- Carousel load: <500ms first image
- Transitions: <100ms between images
- Uptime: 8+ hours continuous

**Ready to implement!** 🚀
