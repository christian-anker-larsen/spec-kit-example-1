# Quickstart Guide: Sponsor Image Carousel

**Feature**: 001-sponsor-carousel  
**Date**: 2025-11-06  
**Purpose**: Local development setup, Azure configuration, and deployment instructions

## Prerequisites

### Required Software

- **Java Development Kit (JDK)**: Version 17 or higher (LTS recommended)
  - Verify: `java -version` (should show 17+)
  - Download: https://adoptium.net/temurin/releases/
  
- **Maven**: Version 3.8+ (or use included Maven Wrapper `./mvnw`)
  - Verify: `mvn -version`
  - Download: https://maven.apache.org/download.cgi
  
- **Docker**: For running Azurite (Azure Storage Emulator) and PostgreSQL locally
  - Verify: `docker --version`
  - Download: https://www.docker.com/get-started
  
- **Git**: For version control
  - Verify: `git --version`

### Optional Tools

- **IntelliJ IDEA** or **Visual Studio Code** (recommended IDEs)
- **Azure CLI**: For production deployment (`az` command)
- **Postman** or **curl**: For API testing

---

## Local Development Setup

### Step 1: Clone Repository

```bash
git clone <repository-url>
cd sponsor-carousel
git checkout 001-sponsor-carousel
```

### Step 2: Start Local Dependencies

**Option A: Docker Compose (Recommended)**

Create `docker-compose.yml` in project root:

```yaml
version: '3.8'
services:
  azurite:
    image: mcr.microsoft.com/azure-storage/azurite
    container_name: azurite
    command: "azurite-blob --blobHost 0.0.0.0 --blobPort 10000"
    ports:
      - "10000:10000"
    volumes:
      - azurite_data:/data

  postgres:
    image: postgres:15-alpine
    container_name: postgres_dev
    environment:
      POSTGRES_DB: carousel_db
      POSTGRES_USER: carousel_user
      POSTGRES_PASSWORD: carousel_pass
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  azurite_data:
  postgres_data:
```

Start services:
```bash
docker-compose up -d
```

Verify:
```bash
docker ps  # Should show azurite and postgres running
```

**Option B: Manual Start**

Azurite:
```bash
docker run -p 10000:10000 mcr.microsoft.com/azure-storage/azurite azurite-blob --blobHost 0.0.0.0
```

PostgreSQL:
```bash
docker run -p 5432:5432 -e POSTGRES_DB=carousel_db -e POSTGRES_USER=carousel_user -e POSTGRES_PASSWORD=carousel_pass postgres:15-alpine
```

### Step 3: Configure Application

Create/edit `src/main/resources/application-dev.yml`:

```yaml
spring:
  application:
    name: sponsor-carousel
  
  # Database configuration (PostgreSQL)
  datasource:
    url: jdbc:postgresql://localhost:5432/carousel_db
    username: carousel_user
    password: carousel_pass
    driver-class-name: org.postgresql.Driver
  
  jpa:
    hibernate:
      ddl-auto: validate  # Use Flyway for schema management
    show-sql: true
    properties:
      hibernate:
        format_sql: true
        dialect: org.hibernate.dialect.PostgreSQLDialect
  
  # Flyway migrations
  flyway:
    enabled: true
    locations: classpath:db/migration
    baseline-on-migrate: true
  
  # File upload settings
  servlet:
    multipart:
      max-file-size: 4MB
      max-request-size: 4MB
  
  # Session timeout (30 minutes)
  session:
    timeout: 30m

# Azure Blob Storage configuration (Azurite for local dev)
azure:
  storage:
    connection-string: DefaultEndpointsProtocol=http;AccountName=devstoreaccount1;AccountKey=Eby8vdM02xNOcqFlqUwJPLlmEtlCDXJ1OUzFT50uSRZ6IFsuFq2UVErCz4I6tq/K1SZFPTOtr/KBHBeksoGMGw==;BlobEndpoint=http://127.0.0.1:10000/devstoreaccount1;
    container-name: sponsor-images
    sas-token-expiry-hours: 1

# Logging
logging:
  level:
    com.communityapp.carousel: DEBUG
    org.springframework.web: DEBUG
    org.springframework.security: DEBUG

# Server settings
server:
  port: 8080
  servlet:
    session:
      cookie:
        http-only: true
        secure: false  # Set to true in production with HTTPS
        same-site: lax
```

### Step 4: Create Azure Blob Container (Azurite)

Using Azure Storage Explorer or `az` CLI:

```bash
# Install Azure CLI Storage extension
az extension add --name storage-preview

# Create container in Azurite
az storage container create \
  --name sponsor-images \
  --connection-string "DefaultEndpointsProtocol=http;AccountName=devstoreaccount1;AccountKey=Eby8vdM02xNOcqFlqUwJPLlmEtlCDXJ1OUzFT50uSRZ6IFsuFq2UVErCz4I6tq/K1SZFPTOtr/KBHBeksoGMGw==;BlobEndpoint=http://127.0.0.1:10000/devstoreaccount1;"
```

**Alternative: Use code to auto-create container**

Add to `AzureStorageConfig.java`:
```java
@PostConstruct
public void createContainerIfNotExists() {
    blobContainerClient.createIfNotExists();
}
```

### Step 5: Build and Run Application

```bash
# Clean and build
mvn clean install

# Run with dev profile
mvn spring-boot:run -Dspring-boot.run.profiles=dev

# Or use Maven Wrapper
./mvnw spring-boot:run -Dspring-boot.run.profiles=dev
```

Application should start on http://localhost:8080

### Step 6: Verify Setup

**Check Health Endpoint**:
```bash
curl http://localhost:8080/actuator/health
# Expected: {"status":"UP"}
```

**Access Display Page**:
```
Open browser: http://localhost:8080/display
# Should show placeholder (no images yet)
```

**Login to Admin**:
```
Open browser: http://localhost:8080/login
Username: admin
Password: admin123  # CHANGE THIS IN PRODUCTION
```

**Upload Test Image**:
1. Go to http://localhost:8080/admin
2. Click "Choose File", select an image (JPG/PNG/GIF/WebP, <4MB)
3. Click "Upload"
4. Verify image appears in list

**View Carousel**:
```
Open browser: http://localhost:8080/display
# Should show uploaded image, rotating if multiple images
```

---

## Running Tests

### Unit Tests
```bash
mvn test
```

### Integration Tests (with TestContainers)
```bash
mvn verify
```

**Note**: Integration tests will automatically start Docker containers for PostgreSQL and Azurite. Ensure Docker is running.

### Test Coverage Report
```bash
mvn clean test jacoco:report
# View report: target/site/jacoco/index.html
```

---

## Azure Production Setup

### Step 1: Create Azure Resources

**Azure Storage Account**:
```bash
# Variables
RESOURCE_GROUP="rg-sponsor-carousel"
LOCATION="eastus"
STORAGE_ACCOUNT="stcarouselprod"  # Must be globally unique, lowercase
CONTAINER_NAME="sponsor-images"

# Create resource group
az group create --name $RESOURCE_GROUP --location $LOCATION

# Create storage account
az storage account create \
  --name $STORAGE_ACCOUNT \
  --resource-group $RESOURCE_GROUP \
  --location $LOCATION \
  --sku Standard_LRS \
  --kind StorageV2 \
  --access-tier Hot

# Get connection string
az storage account show-connection-string \
  --name $STORAGE_ACCOUNT \
  --resource-group $RESOURCE_GROUP \
  --output tsv

# Create blob container
az storage container create \
  --name $CONTAINER_NAME \
  --account-name $STORAGE_ACCOUNT \
  --public-access off
```

**Azure Database for PostgreSQL** (Optional - or use managed PostgreSQL):
```bash
DB_SERVER="carousel-db-server"
DB_NAME="carousel_db"
ADMIN_USER="carouseladmin"
ADMIN_PASSWORD="<secure-password>"  # Use strong password

az postgres flexible-server create \
  --resource-group $RESOURCE_GROUP \
  --name $DB_SERVER \
  --location $LOCATION \
  --admin-user $ADMIN_USER \
  --admin-password $ADMIN_PASSWORD \
  --sku-name Standard_B1ms \
  --tier Burstable \
  --storage-size 32 \
  --version 15

az postgres flexible-server db create \
  --resource-group $RESOURCE_GROUP \
  --server-name $DB_SERVER \
  --database-name $DB_NAME
```

### Step 2: Configure Production Application

Create `src/main/resources/application-prod.yml`:

```yaml
spring:
  datasource:
    url: jdbc:postgresql://${DB_HOST}:5432/${DB_NAME}?sslmode=require
    username: ${DB_USERNAME}
    password: ${DB_PASSWORD}
  
  jpa:
    hibernate:
      ddl-auto: validate
    show-sql: false
  
  flyway:
    enabled: true

azure:
  storage:
    connection-string: ${AZURE_STORAGE_CONNECTION_STRING}
    container-name: sponsor-images
    sas-token-expiry-hours: 1

logging:
  level:
    com.communityapp.carousel: INFO
    root: WARN

server:
  servlet:
    session:
      cookie:
        secure: true  # HTTPS only
```

**Set Environment Variables** (on deployment platform):
```bash
export DB_HOST=carousel-db-server.postgres.database.azure.com
export DB_NAME=carousel_db
export DB_USERNAME=carouseladmin
export DB_PASSWORD=<secure-password>
export AZURE_STORAGE_CONNECTION_STRING=<connection-string-from-step-1>
export SPRING_PROFILES_ACTIVE=prod
```

### Step 3: Build Production JAR

```bash
mvn clean package -DskipTests
# Output: target/sponsor-carousel-1.0.0.jar
```

### Step 4: Deploy to Azure App Service (Example)

```bash
APP_NAME="carousel-app"

# Create App Service Plan
az appservice plan create \
  --name "${APP_NAME}-plan" \
  --resource-group $RESOURCE_GROUP \
  --sku B1 \
  --is-linux

# Create Web App
az webapp create \
  --name $APP_NAME \
  --resource-group $RESOURCE_GROUP \
  --plan "${APP_NAME}-plan" \
  --runtime "JAVA:17-java17"

# Configure environment variables
az webapp config appsettings set \
  --name $APP_NAME \
  --resource-group $RESOURCE_GROUP \
  --settings \
    DB_HOST="<db-host>" \
    DB_NAME="carousel_db" \
    DB_USERNAME="<username>" \
    DB_PASSWORD="<password>" \
    AZURE_STORAGE_CONNECTION_STRING="<connection-string>" \
    SPRING_PROFILES_ACTIVE="prod"

# Deploy JAR
az webapp deploy \
  --name $APP_NAME \
  --resource-group $RESOURCE_GROUP \
  --src-path target/sponsor-carousel-1.0.0.jar \
  --type jar

# Get app URL
az webapp show \
  --name $APP_NAME \
  --resource-group $RESOURCE_GROUP \
  --query defaultHostName \
  --output tsv
```

### Step 5: Create Production Admin User

**Option A: Via SQL (before app starts)**:
```sql
-- Connect to production database
INSERT INTO admin_user (username, password_hash, enabled) 
VALUES ('admin', '$2a$12$LQv3c1yqBWVHxkd0LHAkCOYz6TtxMQJqhN8/LewY5GyYPq7b4XQKS', TRUE);
-- Password above is "admin123" - CHANGE IMMEDIATELY
```

**Option B: Via application endpoint** (if exposed):
```bash
# Create admin user creation endpoint (development only)
curl -X POST https://carousel-app.azurewebsites.net/admin/create-user \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"<secure-password>"}'
```

---

## Deployment Checklist

### Security
- [ ] Change default admin password from `admin123`
- [ ] Enable HTTPS (TLS/SSL) on production server
- [ ] Set `server.servlet.session.cookie.secure=true`
- [ ] Rotate Azure Storage connection string periodically
- [ ] Enable Azure Storage firewall (whitelist app IP)
- [ ] Set strong PostgreSQL admin password

### Performance
- [ ] Enable Azure CDN for blob storage (optional, for faster image delivery)
- [ ] Configure database connection pool size (HikariCP)
- [ ] Set appropriate `max-file-size` and `max-request-size`
- [ ] Enable Gzip compression for HTTP responses

### Monitoring
- [ ] Enable Application Insights (Azure) or similar APM
- [ ] Set up health check monitoring (`/actuator/health`)
- [ ] Configure log aggregation (Azure Log Analytics, ELK stack)
- [ ] Set alerts for failed uploads, authentication failures

### Backup
- [ ] Enable Azure Storage soft delete (recover deleted blobs)
- [ ] Configure PostgreSQL automated backups
- [ ] Test restore procedure

---

## Common Issues & Troubleshooting

### Issue: "Connection refused" to Azurite
**Solution**: Ensure Azurite container is running:
```bash
docker ps | grep azurite
docker logs azurite  # Check for errors
```

### Issue: "File size exceeds maximum" on upload
**Solution**: Verify `spring.servlet.multipart.max-file-size=4MB` in config

### Issue: "Access denied" to Azure Blob Storage
**Solution**: Check connection string and ensure container exists:
```bash
az storage container exists \
  --name sponsor-images \
  --connection-string "<connection-string>"
```

### Issue: Images not displaying in carousel
**Solution**: 
1. Check browser console for JavaScript errors
2. Verify blob URLs include SAS token (check network tab)
3. Ensure CORS is configured on Azure Storage if serving from different domain

### Issue: "Unauthorized" when accessing /admin
**Solution**: Clear browser cookies and login again. Check session timeout settings.

---

## Development Workflow

### 1. Make Code Changes
Edit files in `src/main/java/com/communityapp/carousel/`

### 2. Run Tests
```bash
mvn test  # Unit tests
mvn verify  # Integration tests
```

### 3. Check Code Coverage
```bash
mvn jacoco:report
# View: target/site/jacoco/index.html
# Target: >80% coverage on service layer
```

### 4. Verify SOLID Compliance
- Review controller dependencies (should only inject service interfaces)
- Check service layer (no direct Azure SDK usage, use StorageService abstraction)
- Ensure validators follow Strategy pattern (OCP compliance)

### 5. Commit and Push
```bash
git add .
git commit -m "feat: implement image upload validation"
git push origin 001-sponsor-carousel
```

---

## API Testing Examples

### Upload Image (curl)
```bash
curl -X POST http://localhost:8080/admin/upload \
  -H "Cookie: JSESSIONID=<session-id>" \
  -F "file=@/path/to/image.jpg"
```

### List Images (curl)
```bash
curl http://localhost:8080/api/carousel/images
```

### Delete Image (curl)
```bash
curl -X DELETE http://localhost:8080/admin/images/1 \
  -H "Cookie: JSESSIONID=<session-id>"
```

---

## Performance Benchmarks

### Target Metrics (from Success Criteria)
- Image upload: <3 seconds for 4MB file
- Carousel page load: <500ms first image display
- Admin page load: <1 second
- Carousel transitions: <100ms between images
- Continuous operation: 8+ hours without restart

### Monitoring Commands
```bash
# Check JVM memory
curl http://localhost:8080/actuator/metrics/jvm.memory.used

# Check request metrics
curl http://localhost:8080/actuator/metrics/http.server.requests
```

---

## Next Steps

1. **Implement feature**: Follow tasks in `tasks.md` (generated by `/speckit.tasks`)
2. **Run tests**: Ensure >80% coverage per constitution
3. **Code review**: Verify SOLID principles compliance
4. **Deploy to staging**: Test with real Azure resources
5. **User acceptance testing**: Validate against feature spec acceptance scenarios
6. **Production deployment**: Follow deployment checklist above

---

## Resources

- **Spring Boot Documentation**: https://spring.io/projects/spring-boot
- **Azure Blob Storage Java SDK**: https://learn.microsoft.com/en-us/java/api/overview/azure/storage-blob-readme
- **Spring Security**: https://spring.io/projects/spring-security
- **Thymeleaf**: https://www.thymeleaf.org/
- **TestContainers**: https://www.testcontainers.org/

---

**Ready to implement!** Proceed to `/speckit.tasks` to generate implementation tasks organized by user story.
