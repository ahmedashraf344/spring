<div align="center">

# ☕ Spring Projects

### Enterprise-grade backends built with Java Spring Boot

[![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=spring-boot&logoColor=white)](https://spring.io/projects/spring-boot)
[![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](https://dev.java)

</div>

---

## 📂 Projects

| Project | Description | Status |
|---------|-------------|--------|
| **gosi-system** | Government enterprise solution for social insurance | 🏛️ Production |
| **taskflow** | Task management with RBAC & real-time updates | ✅ Active |

---

## 🏛️ GOSI System

Enterprise solution for the **General Organization for Social Insurance** (Saudi Arabia).

### Features
- 👥 Employee management & benefits calculation
- 📊 Real-time reporting & analytics
- 🔐 Role-based access control (RBAC)
- 📱 REST API for mobile apps
- 🔄 Batch processing for large datasets

### Tech Stack
```
Java 17 | Spring Boot 3 | Spring Security | JWT
PostgreSQL | Redis | Docker | Kubernetes
REST APIs | Swagger | MapStruct
```

---

## 📋 TaskFlow

Modern task management system with team collaboration features.

### Features
- ✅ CRUD operations with real-time updates
- 👥 Team workspaces & role-based access
- 📊 Analytics dashboard
- 🔔 Push notifications
- 📱 Mobile-responsive API

### Tech Stack
```
Java 17 | Spring Boot 3 | Spring Data JPA
PostgreSQL | WebSocket | Redis
Docker | GitHub Actions
```

---

## 🚀 Quick Start

```bash
# Clone the repository
git clone https://github.com/ahmedashraf344/spring.git

# Navigate to a project
cd spring/gosi-system

# Run with Maven
./mvnw spring-boot:run

# Or build JAR
./mvnw clean package
java -jar target/*.jar
```

## 🏗️ Architecture

```
spring/
├── gosi-system/
│   ├── src/main/java/
│   │   ├── controller/     # REST controllers
│   │   ├── service/        # Business logic
│   │   ├── repository/     # Data access
│   │   ├── model/          # Entity classes
│   │   └── config/         # Security & config
│   └── src/main/resources/
│       └── application.yml
├── taskflow/
│   └── ...
└── README.md
```

## 📦 Dependencies

| Dependency | Purpose |
|------------|---------|
| Spring Boot Starter Web | REST APIs |
| Spring Security | Authentication & Authorization |
| Spring Data JPA | Database access |
| PostgreSQL | Primary database |
| Redis | Caching |
| MapStruct | Object mapping |
| Lombok | Reduce boilerplate |

## 📫 Contact

- **Email:** ahmedashrafdev34@gmail.com
- **LinkedIn:** [linkedin.com/in/ashhraf](https://www.linkedin.com/in/ashhraf)

---

<div align="center">

Built with ☕ by Ahmed Ashraf

</div>
