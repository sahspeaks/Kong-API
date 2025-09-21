# Spring Boot + Kong API Gateway Integration

This project demonstrates the integration of a Spring Boot REST API with Kong API Gateway using Docker Compose. The setup includes CORS handling, rate limiting, and proper service routing.

## 🏗️ Architecture

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Client        │───▶│  Kong Gateway   │───▶│ Spring Boot App │
│                 │    │  (Port 8000)    │    │  (Port 8080)    │
│                 │    │                 │    │                 │
│                 │    │ • CORS          │    │ • REST API      │
│                 │    │ • Rate Limiting │    │ • User CRUD     │
│                 │    │ • Routing       │    │ • Health Check  │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

## 🚀 Features

- **Spring Boot REST API** with User CRUD operations
- **Kong API Gateway** with declarative configuration
- **CORS Plugin** for cross-origin requests
- **Rate Limiting Plugin** (100 requests/minute, 1000 requests/hour)
- **Docker Compose** setup for easy deployment
- **Health Checks** for both services
- **Maven Wrapper** for consistent builds

## 📋 Prerequisites

- Docker and Docker Compose
- Java 17+ (for local development)
- Maven 3.6+ (for local development)

## 🛠️ Quick Start

### 1. Clone and Build

```bash
# Clone the repository
git clone <repository-url>
cd spring-boot-kong-demo

# Build and start services
docker-compose up --build -d
```

### 2. Verify Services

```bash
# Check container status
docker ps

# Test Spring Boot directly
curl http://localhost:8080/api/users

# Test through Kong Gateway
curl http://localhost:8000/api/users
```

## 📡 API Endpoints

### Through Kong Gateway (Port 8000)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET    | `/api/users` | Get all users |
| POST   | `/api/users` | Create a new user |
| GET    | `/api/users/{id}` | Get user by ID |
| PUT    | `/api/users/{id}` | Update user |
| DELETE | `/api/users/{id}` | Delete user |

### Direct Spring Boot Access (Port 8080)

Same endpoints available directly on port 8080 for testing.

## 🧪 Testing Examples

### Basic API Test
```bash
# Get all users
curl -X GET http://localhost:8000/api/users

# Create a new user
curl -X POST http://localhost:8000/api/users \
  -H "Content-Type: application/json" \
  -d '{"name":"John Doe","email":"john@example.com","phone":"1234567890"}'
```

### CORS Test
```bash
# Test CORS with Origin header
curl -X GET http://localhost:8000/api/users \
  -H "Origin: http://localhost:3000" \
  -v
```

### Rate Limiting Test
```bash
# Make multiple requests to see rate limiting headers
for i in {1..5}; do
  echo "Request $i:"
  curl -X GET http://localhost:8000/api/users \
    -H "Origin: http://localhost:3000" \
    -I | grep -E "(X-RateLimit|RateLimit)"
done
```

## ⚙️ Configuration

### Kong Configuration (`kong/declarative/kong.yml`)

- **Service**: Routes traffic to Spring Boot app
- **Routes**: Handles `/api/*` paths
- **CORS Plugin**: Allows cross-origin requests
- **Rate Limiting Plugin**: 100 req/min, 1000 req/hour

### Docker Compose (`docker-compose.yml`)

- **Spring Boot Service**: Builds from Dockerfile, exposes port 8080
- **Kong Service**: Uses Kong Gateway 3.11.0.3, exposes ports 8000-8001
- **Health Checks**: Ensures services are ready
- **Networks**: Custom bridge network for service communication

## 🔧 Development

### Local Development

```bash
# Run Spring Boot locally
./mvnw spring-boot:run

# Run only Kong with Docker
docker-compose up kong-gateway
```

### Rebuilding Services

```bash
# Rebuild and restart
docker-compose down
docker-compose up --build -d

# Rebuild specific service
docker-compose up --build springboot-app
```

## 📊 Monitoring

### Health Checks

```bash
# Spring Boot health
curl http://localhost:8080/actuator/health

# Kong health
curl http://localhost:8001/status
```

### Kong Admin API

```bash
# Kong configuration
curl http://localhost:8001/

# Services and routes
curl http://localhost:8001/services
curl http://localhost:8001/routes
```

## 🐛 Troubleshooting

### Common Issues

1. **Port Conflicts**: Ensure ports 8000, 8001, and 8080 are available
2. **Container Health**: Check logs with `docker logs <container-name>`
3. **Kong Configuration**: Verify `kong.yml` syntax if Kong fails to start

### Useful Commands

```bash
# View logs
docker-compose logs springboot-app
docker-compose logs kong-gateway

# Restart services
docker-compose restart

# Clean rebuild
docker-compose down -v
docker-compose up --build -d
```

## 📁 Project Structure

```
├── src/main/java/com/example/springbootkongdemo/
│   ├── SpringBootKongDemoApplication.java
│   ├── controller/
│   │   └── UserController.java
│   └── model/
│       └── User.java
├── src/main/resources/
│   └── application.yml
├── kong/declarative/
│   └── kong.yml
├── Dockerfile
├── docker-compose.yml
├── pom.xml
└── README.md
```

## 🔒 Security Features

- **CORS**: Configured for specific origins
- **Rate Limiting**: Prevents API abuse
- **Request ID**: Unique request tracking (via Kong)
- **Health Checks**: Service availability monitoring

## 📈 Performance

- **Kong Proxy Latency**: ~1-3ms overhead
- **Rate Limiting**: 100 requests/minute per client
- **Connection Pooling**: Enabled between Kong and Spring Boot
- **Health Checks**: 30-second intervals

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.