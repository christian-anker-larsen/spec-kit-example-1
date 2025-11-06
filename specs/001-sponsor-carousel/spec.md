# Feature Specification: Sponsor Image Carousel

**Feature Branch**: `001-sponsor-carousel`  
**Created**: 2025-11-06  
**Status**: Draft  
**Input**: User description: "At my village community hall, there is a large screen TV that is supposed to show images of the community hall sponsors in an image caroussel. Build me an app that rotates the sponsor images at a fixed interval of five seconds. When the last image is shown, the caroussel starts over. The app also needs a web based capability for managing images to display in the image carroussel. This administrative feature requires authentication, so only authorised users can perform this activity. The admin feature should contain a form with an input field for file upload (supported files should be standard image formats, max file size 4MB). It should allow the admin to view uploaded images, and to delete sponsor images from the carroussel."

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Public Display Carousel (Priority: P1)

Community hall visitors view sponsor images rotating automatically on the large screen TV. The carousel displays one sponsor image at a time, switching to the next image every 5 seconds, and loops back to the first image after showing the last one.

**Why this priority**: This is the core value proposition - displaying sponsor recognition to the community. Without this, the feature serves no purpose.

**Independent Test**: Can be fully tested by uploading sample sponsor images and verifying they rotate automatically on the display screen every 5 seconds in a continuous loop. Delivers immediate value to sponsors and community hall visitors.

**Acceptance Scenarios**:

1. **Given** the carousel has 3 sponsor images, **When** the display starts, **Then** the first image is shown
2. **Given** an image is currently displayed, **When** 5 seconds elapse, **Then** the next image is shown
3. **Given** the last image is currently displayed, **When** 5 seconds elapse, **Then** the carousel loops back to the first image
4. **Given** the carousel has only 1 image, **When** the display is running, **Then** the same image remains visible continuously
5. **Given** the carousel has no images, **When** the display is accessed, **Then** a placeholder or blank screen is shown

---

### User Story 2 - Upload Sponsor Images (Priority: P2)

Authorized administrators upload new sponsor images through a web-based admin interface. They can select image files from their device and submit them to be included in the carousel rotation.

**Why this priority**: Enables content management capability. Without this, the carousel would have no images to display (though sample images could be pre-loaded for P1 testing).

**Independent Test**: Can be fully tested by logging into the admin interface, uploading a new sponsor image, and verifying it appears in the carousel and the image list. Delivers the ability to add new sponsors.

**Acceptance Scenarios**:

1. **Given** an admin is logged in, **When** they access the admin interface, **Then** they see an upload form with a file input field
2. **Given** the upload form is displayed, **When** an admin selects a valid image file (JPG, PNG, GIF, WebP) under 4MB, **Then** the upload succeeds and the image appears in the carousel
3. **Given** an admin attempts to upload a file, **When** the file exceeds 4MB, **Then** an error message is displayed and the upload is rejected
4. **Given** an admin attempts to upload a file, **When** the file is not a standard image format, **Then** an error message is displayed and the upload is rejected
5. **Given** an admin successfully uploads an image, **When** they return to the display view, **Then** the new image appears in the carousel rotation

---

### User Story 3 - View and Delete Sponsor Images (Priority: P2)

Authorized administrators view all currently uploaded sponsor images and can remove outdated or incorrect images from the carousel.

**Why this priority**: Equal priority with upload because content management requires both adding and removing images. Sponsors may end their support or images may need updating.

**Independent Test**: Can be fully tested by logging into the admin interface, viewing the list of uploaded images, deleting one, and verifying it no longer appears in the carousel. Delivers complete content control.

**Acceptance Scenarios**:

1. **Given** an admin is logged in, **When** they access the admin interface, **Then** they see a list/grid of all uploaded sponsor images
2. **Given** the image list is displayed, **When** an admin clicks delete on an image, **Then** a confirmation prompt appears
3. **Given** a delete confirmation prompt is shown, **When** the admin confirms deletion, **Then** the image is removed from storage and no longer appears in the carousel
4. **Given** a delete confirmation prompt is shown, **When** the admin cancels, **Then** the image remains in the carousel
5. **Given** an admin deletes the last remaining image, **When** they view the display, **Then** the carousel shows a placeholder or blank screen

---

### User Story 4 - Admin Authentication (Priority: P3)

Only authorized users can access the admin interface to manage sponsor images. Unauthorized users are prevented from uploading or deleting images.

**Why this priority**: Security is important but can be implemented after core functionality. The app can initially work with basic authentication or even no authentication during development/testing.

**Independent Test**: Can be fully tested by attempting to access the admin interface without credentials (access denied), logging in with valid credentials (access granted), and verifying unauthorized users cannot manage images. Delivers access control security.

**Acceptance Scenarios**:

1. **Given** a user is not authenticated, **When** they attempt to access the admin interface, **Then** they are redirected to a login page
2. **Given** a user is on the login page, **When** they enter valid credentials, **Then** they are granted access to the admin interface
3. **Given** a user is on the login page, **When** they enter invalid credentials, **Then** an error message is displayed and access is denied
4. **Given** an admin is logged in, **When** their session expires, **Then** they are logged out and must re-authenticate to continue
5. **Given** a user attempts to access admin endpoints directly, **When** they are not authenticated, **Then** the request is rejected

---

### Edge Cases

- What happens when the carousel has no images uploaded? (Display placeholder/blank screen)
- What happens if an image file is corrupted? (Display error during upload, reject the file)
- What happens when an admin deletes an image while it's currently being displayed? (Carousel skips to next image immediately or on next rotation)
- What happens if multiple admins delete/upload images simultaneously? (Last action wins, or implement optimistic locking)
- What happens if the display screen loses internet connection? (Carousel continues with cached images, or shows connection error)
- What happens when uploading very large images that meet size limit but have huge dimensions? (Accept upload, potentially resize for display optimization)

## Requirements *(mandatory)*

### Functional Requirements

#### Display Functionality
- **FR-001**: System MUST display sponsor images in full-screen mode on the community hall TV
- **FR-002**: System MUST rotate to the next image automatically every 5 seconds
- **FR-003**: System MUST loop back to the first image after displaying the last image
- **FR-004**: System MUST display images in the order they were uploaded (oldest to newest)
- **FR-005**: System MUST handle empty carousel state by displaying a placeholder or blank screen

#### Image Upload
- **FR-006**: System MUST provide a file upload form in the admin interface
- **FR-007**: System MUST accept standard image formats: JPEG, PNG, GIF, and WebP
- **FR-008**: System MUST reject files larger than 4MB with a clear error message
- **FR-009**: System MUST reject non-image file types with a clear error message
- **FR-010**: System MUST store uploaded images persistently
- **FR-011**: System MUST add newly uploaded images to the carousel rotation immediately

#### Image Management
- **FR-012**: Admin interface MUST display all currently uploaded sponsor images
- **FR-013**: Admin interface MUST provide a delete action for each image
- **FR-014**: System MUST show a confirmation prompt before deleting an image
- **FR-015**: System MUST remove deleted images from storage and carousel rotation immediately
- **FR-016**: System MUST display image metadata (upload date, file size, dimensions) in the admin interface

#### Authentication & Authorization
- **FR-017**: System MUST require authentication to access the admin interface
- **FR-018**: System MUST prevent unauthenticated users from uploading or deleting images
- **FR-019**: System MUST support credential-based login (username and password)
- **FR-020**: System MUST maintain authenticated sessions with automatic timeout after 30 minutes of inactivity

### Key Entities

- **SponsorImage**: Represents an uploaded sponsor image with attributes including filename, file size, upload timestamp, image dimensions, and storage location reference. Related to AdminUser who uploaded it.
- **AdminUser**: Represents an authorized user who can manage sponsor images, with attributes including username, encrypted credentials, and authentication status.
- **CarouselState**: Represents the current display state including current image index, rotation timer, and list of active images to display.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Community hall visitors continuously see sponsor images rotating every 5 seconds without manual intervention
- **SC-002**: Authorized admins can upload a new sponsor image and see it appear in the carousel within 10 seconds
- **SC-003**: Authorized admins can delete an outdated sponsor image in under 30 seconds (including confirmation)
- **SC-004**: The carousel runs continuously for 8+ hours without requiring restart or manual intervention
- **SC-005**: 100% of uploaded images meeting the size and format requirements are successfully added to the carousel
- **SC-006**: Zero unauthorized users can access or modify sponsor images
- **SC-007**: The display maintains smooth transitions between images with no visible lag or loading delays

## Assumptions

- The community hall TV has a web browser or can run the carousel application
- Internet connectivity is available at the community hall (or images can be cached locally)
- A standard aspect ratio (16:9) is acceptable for all sponsor images, or the system will maintain original aspect ratios
- The display screen resolution is sufficient for uploaded images (no minimum resolution specified)
- Admin users will be created manually during initial setup (no self-registration)
- A maximum of 100 sponsor images is a reasonable upper limit for the carousel
- Images will be displayed in upload order (chronological), not randomized
- The 5-second interval is fixed and does not require admin configuration
