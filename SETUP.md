# Quick Setup Guide

## 🚀 One-Command Setup

```bash
docker-compose up --build -d
```

## ✅ Verification Steps

1. **Check Services**
   ```bash
   docker ps
   ```

2. **Test API**
   ```bash
   curl http://localhost:8000/api/users
   ```

3. **Expected Response**
   ```json
   [
     {"id":1,"name":"John Doe","email":"john.doe@example.com","phone":"1234567890"},
     {"id":2,"name":"Jane Smith","email":"jane.smith@example.com","phone":"0987654321"}
   ]
   ```

## 🔧 If Something Goes Wrong

1. **Check Logs**
   ```bash
   docker-compose logs
   ```

2. **Restart Services**
   ```bash
   docker-compose restart
   ```

3. **Clean Rebuild**
   ```bash
   docker-compose down
   docker-compose up --build -d
   ```

## 📡 Service URLs

- **Kong Gateway**: http://localhost:8000
- **Kong Admin**: http://localhost:8001
- **Spring Boot**: http://localhost:8080
- **Health Check**: http://localhost:8080/actuator/health

## 🧪 Quick Tests

```bash
# GET users
curl http://localhost:8000/api/users

# POST new user
curl -X POST http://localhost:8000/api/users \
  -H "Content-Type: application/json" \
  -d '{"name":"Test User","email":"test@example.com","phone":"1111111111"}'

# Test CORS
curl -H "Origin: http://localhost:3000" http://localhost:8000/api/users -v
```

That's it! 🎉