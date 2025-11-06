# Data Model: Sponsor Image Carousel

**Feature**: 001-sponsor-carousel  
**Date**: 2025-11-06  
**Purpose**: Define domain entities, relationships, validation rules, and JPA mappings

## Entity Overview

The application manages three core entities:

1. **SponsorImage**: Metadata for uploaded sponsor images
2. **AdminUser**: Authorized users who can manage images
3. **CarouselState** (runtime-only): Current display state (not persisted)

## Entity Definitions

### 1. SponsorImage

**Purpose**: Represents a sponsor image with metadata stored in the database and binary data in Azure Blob Storage.

**Attributes**:

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| `id` | Long | Primary Key, Auto-generated | Unique identifier |
| `filename` | String(255) | Not null, Original filename | User-provided filename (e.g., "acme-corp-logo.png") |
| `fileSize` | Long | Not null, Min: 1, Max: 4MB | File size in bytes (1 to 4,194,304) |
| `contentType` | String(100) | Not null, Enum | MIME type: "image/jpeg", "image/png", "image/gif", "image/webp" |
| `blobUrl` | String(500) | Not null, Unique | Azure Blob Storage URL (SAS token appended at runtime) |
| `uploadedAt` | Instant | Not null, Auto-set | Timestamp when image was uploaded (UTC) |
| `uploadedBy` | AdminUser | Foreign Key, Nullable | Reference to admin who uploaded (null if system-uploaded) |

**Relationships**:
- **Many-to-One** with `AdminUser` (uploadedBy): Multiple images can be uploaded by one admin
- Cascade: None (deleting admin does not delete images, sets uploadedBy to null)

**Validation Rules**:
- `fileSize`: Must be between 1 byte and 4,194,304 bytes (4MB)
- `contentType`: Must be one of: `image/jpeg`, `image/png`, `image/gif`, `image/webp`
- `filename`: Must not contain path separators (`/`, `\`), max 255 characters
- `blobUrl`: Must be valid Azure Blob URL format, must be unique (prevents duplicates)

**Business Rules**:
- Images are ordered by `uploadedAt` (oldest first) for carousel display
- Deleting a `SponsorImage` MUST also delete the corresponding blob from Azure Storage
- Uploading a duplicate filename is allowed (generates new UUID-based blob name)

**JPA Entity** (example):
```java
@Entity
@Table(name = "sponsor_image")
public class SponsorImage {
    
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @Column(nullable = false, length = 255)
    private String filename;
    
    @Column(nullable = false)
    @Min(1)
    @Max(4_194_304)
    private Long fileSize;
    
    @Column(nullable = false, length = 100)
    @Enumerated(EnumType.STRING)
    private ContentType contentType;
    
    @Column(nullable = false, unique = true, length = 500)
    private String blobUrl;
    
    @Column(nullable = false, updatable = false)
    @CreatedDate
    private Instant uploadedAt;
    
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "uploaded_by_id")
    private AdminUser uploadedBy;
    
    // Constructors, getters, setters, equals, hashCode
}

enum ContentType {
    IMAGE_JPEG("image/jpeg"),
    IMAGE_PNG("image/png"),
    IMAGE_GIF("image/gif"),
    IMAGE_WEBP("image/webp");
    
    private final String mimeType;
}
```

**Indexes**:
```sql
CREATE INDEX idx_sponsor_image_uploaded_at ON sponsor_image(uploaded_at);
CREATE UNIQUE INDEX idx_sponsor_image_blob_url ON sponsor_image(blob_url);
```

---

### 2. AdminUser

**Purpose**: Represents an authorized user who can access the admin interface to upload/delete sponsor images.

**Attributes**:

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| `id` | Long | Primary Key, Auto-generated | Unique identifier |
| `username` | String(50) | Not null, Unique | Login username (e.g., "admin", "hallmanager") |
| `passwordHash` | String(100) | Not null | BCrypt-hashed password (never store plaintext) |
| `enabled` | Boolean | Not null, Default: true | Account enabled status (for disabling without deletion) |
| `createdAt` | Instant | Not null, Auto-set | Timestamp when user was created (UTC) |

**Relationships**:
- **One-to-Many** with `SponsorImage` (uploadedImages): One admin can upload multiple images
- Cascade: None (deleting admin sets SponsorImage.uploadedBy to null)

**Validation Rules**:
- `username`: Must be 3-50 characters, alphanumeric + underscore only, case-insensitive unique
- `passwordHash`: Must be valid BCrypt hash (starts with `$2a$`, `$2b$`, or `$2y$`)
- `enabled`: Boolean flag (true = can login, false = account disabled)

**Business Rules**:
- Passwords MUST be hashed with BCrypt strength 12 before storage
- Username is case-insensitive for login (store lowercase, compare lowercase)
- Disabled users (`enabled = false`) cannot login but data is retained
- At least one enabled admin MUST exist (prevent lockout)

**JPA Entity** (example):
```java
@Entity
@Table(name = "admin_user")
public class AdminUser implements UserDetails {
    
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @Column(nullable = false, unique = true, length = 50)
    private String username;
    
    @Column(nullable = false, length = 100)
    private String passwordHash;
    
    @Column(nullable = false)
    private Boolean enabled = true;
    
    @Column(nullable = false, updatable = false)
    @CreatedDate
    private Instant createdAt;
    
    @OneToMany(mappedBy = "uploadedBy", fetch = FetchType.LAZY)
    private List<SponsorImage> uploadedImages = new ArrayList<>();
    
    // Spring Security UserDetails methods
    @Override
    public Collection<? extends GrantedAuthority> getAuthorities() {
        return List.of(new SimpleGrantedAuthority("ROLE_ADMIN"));
    }
    
    @Override
    public String getPassword() {
        return passwordHash;
    }
    
    @Override
    public boolean isEnabled() {
        return enabled;
    }
    
    // Other UserDetails methods, constructors, getters, setters
}
```

**Indexes**:
```sql
CREATE UNIQUE INDEX idx_admin_user_username ON admin_user(LOWER(username));
```

---

### 3. CarouselState (Runtime-Only, Not Persisted)

**Purpose**: Represents the current state of the carousel display (which image is showing, rotation timer). This is a transient object managed by the frontend JavaScript, not stored in the database.

**Attributes** (JavaScript object):

| Field | Type | Description |
|-------|------|-------------|
| `images` | Array<ImageDTO> | List of sponsor images to display |
| `currentIndex` | Integer | Index of currently displayed image (0-based) |
| `intervalMs` | Integer | Rotation interval in milliseconds (fixed at 5000) |
| `timerId` | Integer | JavaScript setInterval timer ID |

**State Transitions**:
```
Initial State: currentIndex = 0, images loaded from server
  ↓
Display images[0]
  ↓ (after 5000ms)
Display images[1]
  ↓ (after 5000ms)
Display images[2]
  ↓ (after 5000ms)
Display images[0] (loop back)
```

**Business Rules**:
- If `images.length === 0`: Display placeholder message "No sponsor images available"
- If `images.length === 1`: Display single image continuously (no rotation)
- If `images.length > 1`: Rotate with 5-second intervals, loop infinitely
- On image delete (admin action): Reload image list, restart carousel from index 0

**Not Persisted**: This state lives only in browser memory (JavaScript variables). Server has no carousel state.

---

## Entity Relationships Diagram

```
┌─────────────────────┐
│    AdminUser        │
├─────────────────────┤
│ id (PK)             │
│ username (UNIQUE)   │
│ passwordHash        │
│ enabled             │
│ createdAt           │
└──────────┬──────────┘
           │
           │ 1:N uploadedBy
           │
           ▼
┌─────────────────────┐
│   SponsorImage      │
├─────────────────────┤
│ id (PK)             │
│ filename            │
│ fileSize            │
│ contentType         │
│ blobUrl (UNIQUE)    │
│ uploadedAt          │
│ uploadedBy (FK)     │◄───── References AdminUser.id
└─────────────────────┘
           │
           │ References (not FK)
           ▼
    Azure Blob Storage
    (Binary image data)
```

---

## Data Transfer Objects (DTOs)

### ImageUploadRequest
**Purpose**: Transfer data from multipart form to service layer.

```java
public record ImageUploadRequest(
    MultipartFile file,
    String adminUsername // injected from SecurityContext
) {
    // Validation in service layer
}
```

### ImageResponse
**Purpose**: Transfer image metadata to frontend (admin list view).

```java
public record ImageResponse(
    Long id,
    String filename,
    Long fileSize,
    String contentType,
    Instant uploadedAt,
    String uploadedByUsername
) {
    public static ImageResponse from(SponsorImage entity) {
        return new ImageResponse(
            entity.getId(),
            entity.getFilename(),
            entity.getFileSize(),
            entity.getContentType().getMimeType(),
            entity.getUploadedAt(),
            entity.getUploadedBy() != null ? entity.getUploadedBy().getUsername() : "System"
        );
    }
}
```

### CarouselImageDto
**Purpose**: Transfer image display data to carousel view (public display).

```java
public record CarouselImageDto(
    String url,      // Azure Blob URL with SAS token
    String filename, // For alt text
    String contentType
) {
    public static CarouselImageDto from(SponsorImage entity, String sasToken) {
        return new CarouselImageDto(
            entity.getBlobUrl() + sasToken,
            entity.getFilename(),
            entity.getContentType().getMimeType()
        );
    }
}
```

**Immutability**: All DTOs are Java records (immutable by default), satisfying constitution code quality standards.

---

## Database Schema (SQL)

### PostgreSQL (Production)

```sql
-- AdminUser table
CREATE TABLE admin_user (
    id BIGSERIAL PRIMARY KEY,
    username VARCHAR(50) NOT NULL,
    password_hash VARCHAR(100) NOT NULL,
    enabled BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT uk_admin_user_username UNIQUE (username)
);

CREATE UNIQUE INDEX idx_admin_user_username_lower ON admin_user(LOWER(username));

-- SponsorImage table
CREATE TABLE sponsor_image (
    id BIGSERIAL PRIMARY KEY,
    filename VARCHAR(255) NOT NULL,
    file_size BIGINT NOT NULL CHECK (file_size BETWEEN 1 AND 4194304),
    content_type VARCHAR(100) NOT NULL CHECK (content_type IN ('image/jpeg', 'image/png', 'image/gif', 'image/webp')),
    blob_url VARCHAR(500) NOT NULL,
    uploaded_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP,
    uploaded_by_id BIGINT,
    CONSTRAINT uk_sponsor_image_blob_url UNIQUE (blob_url),
    CONSTRAINT fk_sponsor_image_uploaded_by FOREIGN KEY (uploaded_by_id) REFERENCES admin_user(id) ON DELETE SET NULL
);

CREATE INDEX idx_sponsor_image_uploaded_at ON sponsor_image(uploaded_at);
CREATE INDEX idx_sponsor_image_uploaded_by ON sponsor_image(uploaded_by_id);

-- Initial admin user (password: "admin123" - CHANGE IN PRODUCTION)
-- BCrypt hash generated with strength 12
INSERT INTO admin_user (username, password_hash, enabled) 
VALUES ('admin', '$2a$12$LQv3c1yqBWVHxkd0LHAkCOYz6TtxMQJqhN8/LewY5GyYPq7b4XQKS', TRUE);
```

### H2 (Development)

```sql
-- Same schema, H2-compatible syntax
-- Use in src/main/resources/schema.sql for development profile
```

---

## Migration Strategy (Flyway)

**Migration Files**:

1. **V1__create_admin_user_table.sql**: Create admin_user table
2. **V2__create_sponsor_image_table.sql**: Create sponsor_image table with FK
3. **V3__insert_default_admin.sql**: Insert default admin user (dev only)

**Production Deployment**:
- Flyway runs migrations automatically on application startup
- Track schema version in `flyway_schema_history` table
- Rollback strategy: Manual SQL scripts for critical changes

---

## SOLID Compliance Review

### Single Responsibility Principle (SRP)
✅ **Entity concerns separated**:
- `SponsorImage`: Image metadata only (no Azure SDK code)
- `AdminUser`: User credentials only (no business logic)
- DTOs: Data transfer only (no validation or business rules)

### Open/Closed Principle (OCP)
✅ **Extensibility**:
- Can add new `ContentType` enum values without modifying entities
- Can add new DTO fields without changing entities
- Can extend `AdminUser` with roles (`ROLE_VIEWER`) without schema changes

### Liskov Substitution Principle (LSP)
✅ **Proper inheritance**:
- `AdminUser implements UserDetails`: Honors Spring Security contract
- No problematic inheritance hierarchies

### Interface Segregation Principle (ISP)
✅ **Focused interfaces**:
- `SponsorImageRepository` only exposes image-specific queries
- `AdminUserRepository` only exposes user-specific queries
- No fat repository with mixed concerns

### Dependency Inversion Principle (DIP)
✅ **Abstractions**:
- Entities don't depend on Azure SDK (blob URL is just a string)
- Services depend on repository interfaces, not concrete JPA implementations
- DTOs provide abstraction layer between entities and views

---

## Summary

- **3 entities**: SponsorImage (persisted), AdminUser (persisted), CarouselState (transient)
- **Dual storage**: Metadata in PostgreSQL, binaries in Azure Blob Storage
- **SOLID-compliant**: Clear separation of concerns, extensible design, abstraction layers
- **Validation**: Database constraints + JPA annotations + service-layer validation
- **Ready for implementation**: Schema defined, migrations planned, DTOs designed
