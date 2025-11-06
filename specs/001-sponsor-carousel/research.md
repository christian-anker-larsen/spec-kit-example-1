# Research: Sponsor Image Carousel

**Feature**: 001-sponsor-carousel  
**Date**: 2025-11-06  
**Purpose**: Technology stack research, best practices, and architecture decisions

## 1. Spring Boot Architecture for Image Carousel

### Decision: Monolithic Spring Boot with Server-Side Rendering (Thymeleaf)

**Rationale**:
- **Simplicity**: Single deployable artifact simplifies deployment to community hall infrastructure
- **Performance**: Server-side rendering eliminates API round-trips for carousel display
- **Scale appropriateness**: 2-5 admin users + 1 display screen doesn't justify microservices complexity
- **Developer experience**: Unified codebase, single technology stack (Java/Spring), easier maintenance

**Alternatives Considered**:
1. **Spring Boot REST API + Separate React/Vue Frontend**
   - **Rejected**: Adds complexity (CORS, API versioning, two deployment processes) without benefit at this scale
   - **Rejected**: User specified vanilla CSS (not React/Vue component frameworks)
   - **Rejected**: Overkill for server-side carousel that doesn't need SPA interactivity

2. **Spring Boot + Thymeleaf + HTMX for Dynamic Updates**
   - **Partially adopted**: Can use for admin image list refresh without full page reload
   - **Keep simple first**: Start with traditional MVC, add HTMX if needed

**Implementation Approach**:
- **Controllers**: Separate concerns (DisplayController, AdminController, AuthController) per SRP
- **Services**: Interface-based design (ImageService, CarouselService, StorageService) per DIP
- **Repositories**: Spring Data JPA for metadata, custom StorageRepository for Azure Blob
- **Views**: Thymeleaf templates for server-rendered HTML with vanilla CSS styling

**Best Practices**:
- Use `@RestController` for potential API endpoints (e.g., AJAX image list refresh)
- Use `@Controller` for page-rendering endpoints (carousel display, admin pages)
- Leverage Spring Boot auto-configuration (Web, Security, Data JPA, Azure)
- Enable actuator endpoints for health checks (`/actuator/health`)

**References**:
- Spring Boot 3.2 Documentation: https://docs.spring.io/spring-boot/docs/3.2.x/reference/html/
- Spring MVC + Thymeleaf: https://www.thymeleaf.org/doc/tutorials/3.1/thymeleafspring.html

---

## 2. Azure Blob Storage Integration

### Decision: Azure Blob Storage SDK for Java with Repository Abstraction

**Rationale**:
- **User requirement**: Images stored in Azure Blob Storage (specified)
- **Cost-effective**: Blob storage cheaper than database BLOB fields for large files
- **Scalability**: CDN-ready URLs, geographically distributed access
- **Separation of concerns**: Metadata in database, binary data in blob storage (SOLID: SRP)

**Alternatives Considered**:
1. **Store images in database BLOB fields**
   - **Rejected**: Poor performance for 4MB files, expensive database scaling
   - **Rejected**: Couples storage mechanism to database, violates DIP

2. **Local filesystem storage**
   - **Rejected**: Not cloud-ready, no redundancy, user specified Azure

3. **AWS S3 or Google Cloud Storage**
   - **Rejected**: User explicitly specified Azure

**Implementation Approach**:
- **Dependency**: `com.azure:azure-storage-blob:12.25.0` (latest stable)
- **Abstraction**: Define `StorageService` interface, implement `AzureBlobStorageService` (DIP)
- **Configuration**: Connection string in `application.yml`, injected via `@ConfigurationProperties`
- **Container naming**: Single container `sponsor-images`, blob names using UUID + original extension
- **URL generation**: Generate SAS (Shared Access Signature) URLs with 1-hour expiry for display
- **Error handling**: Wrap Azure SDK exceptions in custom `StorageException`

**Storage Pattern**:
```
Azure Storage Account: communitycarousel
  └── Container: sponsor-images
      ├── 123e4567-e89b-12d3-a456-426614174000.jpg
      ├── 987fcdeb-51a2-43f1-b2c3-556677889900.png
      └── ...
```

**Local Development**:
- Use **Azurite** (Azure Storage Emulator) for local testing
- Docker: `docker run -p 10000:10000 mcr.microsoft.com/azure-storage/azurite azurite-blob --blobHost 0.0.0.0`
- Connection string: `DefaultEndpointsProtocol=http;AccountName=devstoreaccount1;...`

**Best Practices**:
- **Idempotent uploads**: Use blob `If-None-Match: *` to prevent overwriting
- **Transactional delete**: Delete blob after database record deletion succeeds (eventually consistent)
- **Content-Type metadata**: Store MIME type in blob metadata for proper browser rendering
- **Retry policy**: Enable exponential backoff for transient Azure failures
- **Access tier**: Use "Hot" tier (frequently accessed images)

**References**:
- Azure Blob Storage SDK: https://learn.microsoft.com/en-us/java/api/overview/azure/storage-blob-readme
- Spring Boot Azure Starter: https://learn.microsoft.com/en-us/azure/developer/java/spring-framework/

---

## 3. Authentication & Security

### Decision: Spring Security with In-Memory/Database Users (Form-Based Login)

**Rationale**:
- **Requirement**: Admin interface requires authentication, username/password specified
- **Simplicity**: Form-based login suitable for admin-only access (not public user registration)
- **SOLID compliance**: Spring Security abstractions (DIP) allow future OAuth2 extension (OCP)

**Alternatives Considered**:
1. **OAuth2/OpenID Connect (e.g., Azure AD, Google)**
   - **Deferred**: Not in initial requirements, can add via OCP without changing controllers
   - **Future extension**: If community wants single sign-on

2. **JWT-based API authentication**
   - **Rejected**: Server-side rendering doesn't need stateless tokens
   - **Session-based simpler**: Spring Security session management built-in

3. **No authentication (development only)**
   - **Rejected**: Security requirement is P3 (must implement)

**Implementation Approach**:
- **User storage**: 
  - Development: In-memory users defined in `SecurityConfig`
  - Production: Database-backed users via `AdminUserRepository`
- **Password encoding**: BCrypt via `BCryptPasswordEncoder`
- **Session management**: 30-minute timeout (requirement), concurrent session control
- **CSRF protection**: Enabled for form submissions (Spring Security default)
- **Authorization**:
  - Public access: `/display` (carousel view)
  - Authenticated: `/admin/**` (upload, delete, list)
  - Login page: `/login` (custom Thymeleaf template)

**Security Configuration**:
```java
http
  .authorizeHttpRequests(auth -> auth
    .requestMatchers("/display", "/css/**", "/js/**", "/images/**").permitAll()
    .requestMatchers("/admin/**").authenticated()
  )
  .formLogin(form -> form
    .loginPage("/login").permitAll()
    .defaultSuccessUrl("/admin", true)
  )
  .logout(logout -> logout
    .logoutSuccessUrl("/login?logout").permitAll()
  )
  .sessionManagement(session -> session
    .maximumSessions(1)
    .maxSessionsPreventsLogin(false)
  );
```

**Best Practices**:
- **Role-based access**: Define `ROLE_ADMIN`, extendable to `ROLE_VIEWER` (OCP)
- **Method security**: Use `@PreAuthorize("hasRole('ADMIN')")` on service methods
- **Audit logging**: Log authentication events (login, logout, failed attempts)
- **Password policy**: Minimum length 8 characters, enforce during user creation

**References**:
- Spring Security Documentation: https://docs.spring.io/spring-security/reference/index.html
- Form Login: https://docs.spring.io/spring-security/reference/servlet/authentication/passwords/form.html

---

## 4. Image Carousel Frontend Implementation

### Decision: Vanilla JavaScript with CSS Transitions (No Frameworks)

**Rationale**:
- **User requirement**: Vanilla CSS specified (no CSS frameworks)
- **Simplicity**: Image rotation is simple state machine, doesn't need React/Vue
- **Performance**: Zero framework overhead, crucial for 8+ hour continuous operation
- **Browser compatibility**: Modern CSS transitions widely supported

**Alternatives Considered**:
1. **CSS-only carousel (no JavaScript)**
   - **Rejected**: Can't implement 5-second auto-rotation without JS
   - **Rejected**: Can't loop back to first image programmatically

2. **jQuery carousel plugin**
   - **Rejected**: jQuery adds unnecessary dependency (100KB+)
   - **Rejected**: Modern vanilla JS equally simple

3. **Canvas/WebGL animation**
   - **Rejected**: Overkill for simple fade transitions
   - **Rejected**: Higher CPU usage for 8+ hour operation

**Implementation Approach**:

**HTML Structure** (Thymeleaf):
```html
<div class="carousel-container">
  <div class="carousel-images">
    <img th:each="image : ${images}" 
         th:src="${image.url}" 
         th:alt="'Sponsor ' + ${image.filename}"
         class="carousel-image"
         th:classappend="${imageStat.first} ? 'active' : ''" />
  </div>
</div>
```

**CSS** (vanilla):
```css
.carousel-container {
  width: 100vw;
  height: 100vh;
  overflow: hidden;
  background: black;
}

.carousel-image {
  position: absolute;
  width: 100%;
  height: 100%;
  object-fit: contain; /* preserve aspect ratio */
  opacity: 0;
  transition: opacity 0.5s ease-in-out;
}

.carousel-image.active {
  opacity: 1;
}
```

**JavaScript** (vanilla):
```javascript
class SponsorCarousel {
  constructor(images, intervalMs = 5000) {
    this.images = Array.from(images);
    this.currentIndex = 0;
    this.intervalMs = intervalMs;
  }

  start() {
    setInterval(() => this.next(), this.intervalMs);
  }

  next() {
    this.images[this.currentIndex].classList.remove('active');
    this.currentIndex = (this.currentIndex + 1) % this.images.length; // loop
    this.images[this.currentIndex].classList.add('active');
  }
}

// Initialize on page load
document.addEventListener('DOMContentLoaded', () => {
  const images = document.querySelectorAll('.carousel-image');
  if (images.length > 0) {
    new SponsorCarousel(images, 5000).start();
  }
});
```

**Best Practices**:
- **Preload images**: Use `<link rel="preload" as="image" href="...">` for first 3 images
- **Lazy loading**: Don't lazy-load carousel images (defeats preloading)
- **Memory management**: Use CSS transitions (GPU-accelerated), avoid DOM manipulation
- **Fullscreen API**: Optionally enable F11 fullscreen via JavaScript
- **Error handling**: Hide broken images, show placeholder if no images available

**Performance Optimizations**:
- **Image size**: Serve images at display resolution (no 4MB originals), resize on upload
- **Caching**: Set far-future `Cache-Control` headers on blob URLs
- **Connection keep-alive**: HTTP/2 for multiplexed image requests

**References**:
- CSS Transitions: https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Transitions
- Fullscreen API: https://developer.mozilla.org/en-US/docs/Web/API/Fullscreen_API

---

## 5. Image Upload & Validation

### Decision: Multipart Form Upload with Server-Side Validation (Spring MVC)

**Rationale**:
- **Standard approach**: Spring MVC `MultipartFile` handles file uploads natively
- **Security**: Server-side validation prevents malicious files (client-side is bypassable)
- **SOLID compliance**: Separate validators (FileSizeValidator, FileTypeValidator) per OCP

**Alternatives Considered**:
1. **Client-side-only validation (JavaScript)**
   - **Rejected**: Security risk, easily bypassed
   - **Partial use**: Can add for UX (immediate feedback) but must validate server-side

2. **Base64 encoding in JSON**
   - **Rejected**: 33% size overhead, inefficient for 4MB files
   - **Rejected**: Multipart upload standard for binary files

**Implementation Approach**:

**Controller**:
```java
@PostMapping("/admin/upload")
public String uploadImage(
    @RequestParam("file") MultipartFile file,
    RedirectAttributes redirectAttributes
) {
    imageService.uploadImage(file); // throws ImageUploadException on validation failure
    redirectAttributes.addFlashAttribute("message", "Image uploaded successfully");
    return "redirect:/admin";
}
```

**Validation Strategy Pattern** (OCP-compliant):
```java
interface ImageValidator {
    void validate(MultipartFile file) throws ValidationException;
}

class FileSizeValidator implements ImageValidator {
    private static final long MAX_SIZE = 4 * 1024 * 1024; // 4MB
    
    public void validate(MultipartFile file) {
        if (file.getSize() > MAX_SIZE) {
            throw new ValidationException("File exceeds 4MB limit");
        }
    }
}

class FileTypeValidator implements ImageValidator {
    private static final Set<String> ALLOWED_TYPES = Set.of(
        "image/jpeg", "image/png", "image/gif", "image/webp"
    );
    
    public void validate(MultipartFile file) {
        if (!ALLOWED_TYPES.contains(file.getContentType())) {
            throw new ValidationException("Invalid file type");
        }
    }
}
```

**Service Layer**:
```java
@Service
public class ImageServiceImpl implements ImageService {
    private final List<ImageValidator> validators;
    private final StorageService storageService;
    private final SponsorImageRepository repository;
    
    public void uploadImage(MultipartFile file) {
        // SOLID: Validate with composable validators (OCP)
        validators.forEach(v -> v.validate(file));
        
        // SOLID: Delegate storage to abstraction (DIP)
        String blobUrl = storageService.upload(file);
        
        // SOLID: Persist metadata only (SRP)
        SponsorImage image = new SponsorImage(
            file.getOriginalFilename(),
            file.getSize(),
            blobUrl
        );
        repository.save(image);
    }
}
```

**Best Practices**:
- **Magic number detection**: Verify file signature (JPEG: FF D8 FF, PNG: 89 50 4E 47), not just extension
- **Filename sanitization**: Remove special characters, limit length
- **Unique blob names**: Use UUID to prevent name collisions
- **Atomic operations**: Use `@Transactional` - rollback DB if Azure upload fails
- **Progress indication**: For UX, show upload progress (frontend JavaScript)

**References**:
- Spring Multipart Uploads: https://spring.io/guides/gs/uploading-files/
- File Type Detection: Apache Tika or Java NIO `Files.probeContentType()`

---

## 6. Data Persistence Strategy

### Decision: Dual Storage - Metadata in PostgreSQL, Binaries in Azure Blob

**Rationale**:
- **Separation of concerns** (SRP): Structured data vs unstructured binary data
- **Performance**: Database optimized for queries, blob storage optimized for large files
- **Cost**: PostgreSQL storage expensive compared to blob storage
- **Scalability**: Blob storage scales independently from database

**Alternatives Considered**:
1. **All data in PostgreSQL (BLOB columns)**
   - **Rejected**: Database backups slow with 400MB of images
   - **Rejected**: Query performance degraded by large row sizes

2. **All data in Azure Blob (metadata in blob properties)**
   - **Rejected**: No ACID transactions for metadata updates
   - **Rejected**: Difficult to query/sort by upload date

**Schema Design**:

**SponsorImage Table**:
```sql
CREATE TABLE sponsor_image (
    id BIGSERIAL PRIMARY KEY,
    filename VARCHAR(255) NOT NULL,
    file_size BIGINT NOT NULL,
    content_type VARCHAR(100) NOT NULL,
    blob_url VARCHAR(500) NOT NULL UNIQUE,
    uploaded_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    uploaded_by BIGINT REFERENCES admin_user(id)
);

CREATE INDEX idx_uploaded_at ON sponsor_image(uploaded_at);
```

**AdminUser Table**:
```sql
CREATE TABLE admin_user (
    id BIGSERIAL PRIMARY KEY,
    username VARCHAR(50) NOT NULL UNIQUE,
    password_hash VARCHAR(100) NOT NULL,
    enabled BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

**Best Practices**:
- **H2 for development**: In-memory database for quick local testing
- **PostgreSQL for production**: Robust, ACID-compliant, good JSON support
- **Flyway migrations**: Version-controlled schema changes
- **JPA auditing**: Use `@CreatedDate`, `@LastModifiedDate` (Spring Data JPA)
- **Connection pooling**: HikariCP (Spring Boot default) with appropriate pool size

**References**:
- Spring Data JPA: https://spring.io/projects/spring-data-jpa
- Flyway: https://flywaydb.org/documentation/

---

## 7. Error Handling & Resilience

### Decision: Centralized Exception Handling with User-Friendly Messages

**Rationale**:
- **User experience**: Display helpful error messages (not stack traces)
- **SOLID compliance**: Single exception handler (SRP), extendable per exception type (OCP)

**Implementation Approach**:

**Global Exception Handler**:
```java
@ControllerAdvice
public class GlobalExceptionHandler {
    
    @ExceptionHandler(ImageUploadException.class)
    public String handleUploadError(ImageUploadException ex, Model model) {
        model.addAttribute("error", ex.getMessage());
        return "admin"; // return to admin page with error
    }
    
    @ExceptionHandler(StorageException.class)
    public String handleStorageError(StorageException ex, Model model) {
        model.addAttribute("error", "Failed to store image. Please try again.");
        // Log technical details server-side
        log.error("Storage failure", ex);
        return "admin";
    }
}
```

**Retry Logic for Azure**:
```java
@Retryable(
    value = {StorageException.class},
    maxAttempts = 3,
    backoff = @Backoff(delay = 1000, multiplier = 2)
)
public String uploadToBlob(MultipartFile file) {
    // Azure upload logic
}
```

**Best Practices**:
- **Fail fast**: Validate early (file size before upload to Azure)
- **Circuit breaker**: Use Resilience4j for Azure calls (prevent cascading failures)
- **Graceful degradation**: If Azure down, show cached image list (stale data > no data)

---

## 8. Testing Strategy

### Decision: Layered Testing - Unit, Integration, E2E

**Test Levels**:

1. **Unit Tests** (>80% coverage target):
   - Service layer: Mock repositories and storage
   - Validators: Test each validator in isolation
   - Controllers: MockMvc for HTTP request/response

2. **Integration Tests**:
   - Repository layer: TestContainers for real PostgreSQL
   - Azure Blob: Azurite emulator for blob operations
   - Security: Test authentication flows end-to-end

3. **Contract Tests** (optional):
   - OpenAPI spec validation (if exposing APIs later)

**Tools**:
- **JUnit 5**: Test framework
- **Mockito**: Mocking dependencies
- **Spring Boot Test**: `@SpringBootTest`, `@WebMvcTest`
- **TestContainers**: `PostgreSQLContainer`, `GenericContainer` (Azurite)
- **AssertJ**: Fluent assertions

**Example Integration Test**:
```java
@SpringBootTest
@Testcontainers
class ImageUploadIntegrationTest {
    
    @Container
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:15");
    
    @Container
    static GenericContainer<?> azurite = new GenericContainer<>("mcr.microsoft.com/azure-storage/azurite")
        .withExposedPorts(10000);
    
    @Test
    void uploadImage_ValidFile_StoresInBlobAndDatabase() {
        // Test full upload flow
    }
}
```

**Best Practices**:
- **Test data builders**: Create reusable test fixture builders
- **Parameterized tests**: Test multiple file types/sizes
- **Test naming**: `methodName_scenario_expectedOutcome`

---

## Summary of Technology Decisions

| Aspect | Decision | Key Rationale |
|--------|----------|---------------|
| **Framework** | Spring Boot 3.2 + Spring MVC | Monolithic simplicity, server-side rendering |
| **Frontend** | Thymeleaf + Vanilla CSS/JS | User requirement, no framework overhead |
| **Storage** | Azure Blob Storage | User requirement, cost-effective binary storage |
| **Database** | PostgreSQL (prod), H2 (dev) | Metadata persistence, ACID transactions |
| **Authentication** | Spring Security (form-based) | Standard admin login, extendable to OAuth2 |
| **Image Validation** | Strategy pattern validators | OCP-compliant, extensible file checks |
| **Testing** | JUnit 5 + TestContainers + Azurite | Full integration testing locally |
| **Architecture** | Layered (Controller → Service → Repository) | SOLID compliance, clean separation |

**All technical unknowns resolved. Ready for Phase 1 (data model and contracts).**
