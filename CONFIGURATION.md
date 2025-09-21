# Configuration Reference

## 🐋 Docker Compose Configuration

### Services Overview

| Service | Image | Ports | Health Check |
|---------|-------|-------|--------------|
| springboot-app | Custom (built from Dockerfile) | 8080:8080 | wget on /actuator/health |
| kong-gateway | kong/kong-gateway:3.11.0.3 | 8000-8001:8000-8001 | kong health |

### Environment Variables

#### Spring Boot Service
- `SPRING_PROFILES_ACTIVE`: Not set (uses default)
- Health check: `wget --no-verbose --tries=1 --spider http://localhost:8080/actuator/health`

#### Kong Service
- `KONG_DATABASE`: off (declarative mode)
- `KONG_DECLARATIVE_CONFIG`: /kong/declarative/kong.yml
- `KONG_PROXY_ACCESS_LOG`: /dev/stdout
- `KONG_ADMIN_ACCESS_LOG`: /dev/stdout
- `KONG_PROXY_ERROR_LOG`: /dev/stderr
- `KONG_ADMIN_ERROR_LOG`: /dev/stderr
- `KONG_ADMIN_LISTEN`: 0.0.0.0:8001

## 🔧 Kong Configuration (`kong.yml`)

### Service Definition
```yaml
services:
- name: springboot-service
  url: http://springboot-app:8080
  protocol: http
  host: springboot-app
  port: 8080
```

### Route Configuration
```yaml
routes:
- name: springboot-route
  service: springboot-service
  protocols: [http, https]
  methods: [GET, POST, PUT, DELETE, PATCH]
  paths: ["/api"]
  strip_path: false
```

### Plugin Configurations

#### CORS Plugin
```yaml
plugins:
- name: cors
  service: springboot-service
  config:
    origins: ["http://localhost:3000", "http://localhost:8080"]
    methods: ["GET", "POST", "PUT", "DELETE", "PATCH", "OPTIONS"]
    headers: ["Accept", "Accept-Version", "Content-Length", "Content-MD5", "Content-Type", "Date", "X-Auth-Token"]
    exposed_headers: ["X-Auth-Token"]
    credentials: true
    max_age: 3600
```

#### Rate Limiting Plugin
```yaml
- name: rate-limiting
  service: springboot-service
  config:
    minute: 100
    hour: 1000
    policy: local
    hide_client_headers: false
```

## 🍃 Spring Boot Configuration (`application.yml`)

### Server Configuration
```yaml
server:
  port: 8080

spring:
  application:
    name: springboot-kong-demo

management:
  endpoints:
    web:
      exposure:
        include: health,info
  endpoint:
    health:
      show-details: always
```

### Logging Configuration
- Default Spring Boot logging
- Console output for Docker logs
- Health endpoint exposed for monitoring

## 🐳 Dockerfile Configuration

### Base Image
- `openjdk:17-jdk-slim`: Lightweight Java 17 runtime

### Build Process
1. Copy Maven wrapper and pom.xml
2. Download dependencies offline
3. Copy source code
4. Build application
5. Expose port 8080
6. Run with `java -jar`

### Optimization Features
- Multi-stage build (if needed)
- Dependency caching
- .dockerignore for faster builds

## 🌐 Network Configuration

### Docker Network
- **Name**: Custom bridge network (auto-created)
- **Communication**: Services communicate via service names
- **DNS**: Docker's built-in DNS resolution

### Port Mapping
- **8000**: Kong Proxy (public API access)
- **8001**: Kong Admin API (management)
- **8080**: Spring Boot (direct access, optional)

## 🔒 Security Configuration

### CORS Settings
- **Allowed Origins**: localhost:3000, localhost:8080
- **Allowed Methods**: All HTTP methods
- **Credentials**: Enabled
- **Max Age**: 1 hour

### Rate Limiting
- **Per Minute**: 100 requests
- **Per Hour**: 1000 requests
- **Policy**: Local (in-memory)
- **Headers**: Exposed to client

## 📊 Health Check Configuration

### Spring Boot Health Check
- **Endpoint**: `/actuator/health`
- **Method**: wget (lightweight)
- **Interval**: 30 seconds
- **Timeout**: 10 seconds
- **Retries**: 3

### Kong Health Check
- **Command**: `kong health`
- **Interval**: 30 seconds
- **Timeout**: 10 seconds
- **Retries**: 3

## 🔧 Customization Options

### Adding New Routes
```yaml
routes:
- name: new-route
  service: springboot-service
  paths: ["/api/v2"]
  methods: [GET, POST]
```

### Adding New Plugins
```yaml
plugins:
- name: key-auth
  service: springboot-service
  config:
    key_names: ["apikey"]
```

### Environment-Specific Configs
- Use Docker Compose override files
- Environment variable substitution
- Separate Kong configurations per environment

## 📝 Configuration Best Practices

1. **Use declarative configuration** for Kong (easier version control)
2. **Keep secrets in environment variables** (not in config files)
3. **Use health checks** for all services
4. **Configure appropriate timeouts** for your use case
5. **Use specific image tags** (avoid 'latest' in production)
6. **Document all custom configurations**

## 🔄 Configuration Updates

### Updating Kong Configuration
1. Modify `kong/declarative/kong.yml`
2. Restart Kong: `docker-compose restart kong-gateway`

### Updating Spring Boot Configuration
1. Modify `src/main/resources/application.yml`
2. Rebuild: `docker-compose up --build springboot-app`

### Updating Docker Configuration
1. Modify `docker-compose.yml` or `Dockerfile`
2. Rebuild: `docker-compose up --build -d`