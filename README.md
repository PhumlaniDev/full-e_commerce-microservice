# Infinity Tech E-Commerce Backend

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Java](https://img.shields.io/badge/Java-21-orange)](https://openjdk.java.net/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.5.3-brightgreen)](https://spring.io/projects/spring-boot)
[![Docker](https://img.shields.io/badge/Docker-Ready-blue)](https://www.docker.com/)

A production-ready microservices-based e-commerce backend built with Spring Boot, Spring Cloud, and containerized using
Docker. This project implements a scalable architecture with service discovery, API gateway, authentication, and various
e-commerce functionalities.

## Architecture

The system is composed of the following microservices:

- **API Gateway**: Centralized entry point for all client requests, handling routing, authentication, and rate limiting.
- **Eureka Server**: Service discovery and registration for microservices.
- **Config Server**: Centralized configuration management using Git.
- **Auth Service**: User authentication and authorization using Keycloak.
- **Product Service**: Product catalog management.
- **Cart Service**: Shopping cart functionality.
- **Order Service**: Order processing and management.
- **Payment Service**: Payment processing integration (Stripe).
- **Inventory Service**: Inventory management and stock tracking.
- **Notification Service**: Email and push notifications.

### Technology Stack

- **Framework**: Spring Boot 3.5.3
- **Language**: Java 21
- **Microservices**: Spring Cloud (Gateway, Config, Eureka)
- **Database**: PostgreSQL
- **Cache**: Redis
- **Message Queue**: Apache Kafka
- **Authentication**: Keycloak (OAuth2/OIDC)
- **Payment**: Stripe API
- **Containerization**: Docker & Docker Compose
- **Build Tool**: Maven
- **Monitoring**: Spring Boot Actuator, Health Checks

### Architecture Diagram

```
[Client] -> [API Gateway] -> [Eureka Server]
                        |-> [Auth Service] (Keycloak)
                        |-> [Product Service] -> [Kafka] -> [Inventory Service] (Cache)
                        |-> [Cart Service] -> [Fiegn Client] -> [Product Service]
                        |-> [Order Service] -> [Kafka] -> [Notification Service]
                        |-> [Payment Service] (Stripe) -> [Kafka] -> [Order Service]
                        |-> [Inventory Service] <- [Kafka] <- [Order Service][Product Service]
                        |-> [Config Server] (Git)
                        
[Databases]: PostgreSQL instances for each service
[Cache]: Redis for session and data caching
```

## Prerequisites

- Docker & Docker Compose
- Java 21 (for local development)
- Maven 3.8+ (for local development)
- Git

## Quick Start

### 1. Clone the Repository

```bash
git clone https://github.com/PhumlaniDev/infinity-tech-ecommerce.git
cd infinity-tech-ecommerce
```

### 2. Environment Setup

The project uses environment variables defined in `full-ecommerce/.env`. For production, ensure you update the
following:

- Database credentials
- Keycloak configuration
- Stripe API keys
- Kafka broker URLs
- Redis configuration

**Important**: Never commit sensitive data. Use secure secret management in production.

### 3. Start the System

Navigate to the `full-ecommerce` directory and run:

```bash
cd full-ecommerce
docker-compose up -d
```

This will start all services, databases, Redis, and networking.

### 4. Verify Deployment

Check service health:

```bash
# API Gateway
curl http://localhost:8085/actuator/health

# Eureka Server
curl http://localhost:8761

# Individual services (after registration)
curl http://localhost:9100/actuator/health  # Auth Service
curl http://localhost:9400/actuator/health  # Product Service
# ... etc
```

## Development Setup

### Local Development

1. **Start Infrastructure** (Databases, Redis, Kafka, Keycloak):

   ```bash
   cd full-ecommerce
   docker-compose up -d postgres redis kafka keycloak
   ```

2. **Build and Run Services**:

   ```bash
   # Build all services
   mvn clean install -DskipTests

   # Run individual service (example: product-service)
   cd infinity-tech-product-service
   mvn spring-boot:run
   ```

3. **Run Tests**:

   ```bash
   mvn test
   ```

### IDE Setup

- Import as Maven project
- Use Java 21
- Enable annotation processing
- Configure Spring Boot run configurations

## Configuration

### Config Server

Configuration is managed centrally via Spring Cloud Config Server, pulling from:
`https://github.com/PhumlaniDev/infinity-tech-config.git`

Profiles:

- `dev`: Development environment
- `docker`: Docker container environment
- `prod`: Production environment

### Environment Variables

Key environment variables (see `full-ecommerce/.env`):

- `CONFIG_SERVER_URI`: Config server URL
- `EUREKA_SERVER`: Eureka server URL
- `POSTGRES_*`: Database credentials
- `KEYCLOAK_*`: Authentication configuration
- `STRIPE_*`: Payment processing
- `REDIS_*`: Cache configuration
- `KAFKA_*`: Message queue configuration

## API Documentation

Once running, access API documentation at:

- **API Gateway**: `http://localhost:8085/swagger-ui.html`
- **Individual Services**: Check service-specific ports (e.g., Product Service: `http://localhost:9400/swagger-ui.html`)

### Main Endpoints

- **Auth**: `/auth/**` - User registration, login, token management
- **Products**: `/products/**` - Product catalog, search, details
- **Cart**: `/cart/**` - Add/remove items, view cart
- **Orders**: `/orders/**` - Place orders, order history
- **Payment**: `/payment/**` - Process payments
- **Inventory**: `/inventory/**` - Stock management

## Monitoring & Observability

- **Health Checks**: All services expose `/actuator/health`
- **Metrics**: `/actuator/metrics`
- **Info**: `/actuator/info`
- **Logs**: Centralized logging (configure ELK stack for production)

## Security

- OAuth2/OIDC authentication via Keycloak
- JWT token validation
- Role-based access control
- API gateway security filters
- HTTPS enforcement in production

## Database Schema

Each service maintains its own database:

- `gateway_db`: API Gateway data
- `auth_db`: User authentication data
- `product_db`: Product catalog
- `cart_db`: Shopping cart data
- `order_db`: Order information
- `payment_db`: Payment transactions
- `inventory_db`: Stock levels
- `notification_db`: Notification logs

## Deployment

### Docker Deployment

```bash
# Build and push images (CI/CD)
docker build -t your-registry/api-gateway:latest infinity-tech-api-gateway/
# ... repeat for all services

# Deploy with docker-compose
docker-compose -f docker-compose.prod.yml up -d
```

### Kubernetes Deployment

Use the provided Kubernetes manifests in `k8s/` directory for production deployment.

### CI/CD

GitHub Actions workflows include:

- Code quality checks (Checkstyle, SonarCloud)
- Security scanning (SAST, SCA)
- Automated testing
- Docker image building and pushing
- Deployment to staging/production

## Troubleshooting

### Common Issues

1. **Service Registration Failures**:
    - Ensure Eureka server is running
    - Check network connectivity between containers

2. **Database Connection Issues**:
    - Verify PostgreSQL containers are healthy
    - Check database credentials in `.env`

3. **Authentication Problems**:
    - Ensure Keycloak is configured and running
    - Verify client secrets and realm settings

4. **Kafka Connection**:
    - Confirm Kafka broker is accessible
    - Check topic configurations

### Logs

View service logs:

```bash
docker-compose logs -f [service-name]
```

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Code Standards

- Follow Spring Boot best practices
- Use Checkstyle for code formatting
- Write unit and integration tests
- Update documentation

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Support

For support and questions:

- Create an issue in this repository
- Contact the development team

---

**Note**: This is a production-ready template. For actual deployment, ensure proper security configurations, monitoring,
and scaling strategies are implemented.
