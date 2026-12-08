# Library Management System

A web-based Library Management System developed using **Java, Spring Boot, Maven, and Thymeleaf**, with automated build integration using **Jenkins**, containerization using **Docker and Docker Compose**, and deployment using **Kubernetes**.

## 1. Project Overview

The Library Management System provides a web-based platform for managing library book information. This project demonstrates Spring Boot application development, Maven build automation, Jenkins CI integration, Docker containerization, and Kubernetes deployment.

## 2. Technologies Used

| Technology | Purpose |
|---|---|
| Java 17 | Backend development |
| Spring Boot 3.5.6 | Application framework |
| Maven | Build management |
| Spring Web | Web application |
| Thymeleaf | Frontend templates |
| HTML and CSS | User interface |
| Jenkins | CI/CD build automation |
| Docker | Application containerization |
| Docker Compose | Container management |
| Kubernetes | Container orchestration |
| Git and GitHub | Version control |

## 3. Key Features

- Library book management
- Book title and author information
- Book category management
- Spring Boot web application
- Maven build automation
- Jenkins CI pipeline
- Docker image creation
- Docker container execution
- Docker Compose deployment
- Kubernetes deployment with two replicas
- Kubernetes Service for application access

## 4. Project Structure

```text
LibraryManagementSystem/
|
|-- src/
|   |-- main/
|   |   |-- java/
|   |   |   |-- com/library/
|   |   |       |-- controller/
|   |   |       |-- model/
|   |   |       |-- service/
|   |   |
|   |   |-- resources/
|   |       |-- templates/
|   |       |-- static/
|   |           |-- css/
|   |
|   |-- test/
|
|-- k8s/
|   |-- deployment.yaml
|   |-- service.yaml
|
|-- Dockerfile
|-- docker-compose.yml
|-- Jenkinsfile
|-- pom.xml
|-- README.md
```

## 5. Prerequisites

Install the following software:

- JDK 17
- Apache Maven
- Docker Desktop
- Jenkins
- Git
- Kubernetes enabled in Docker Desktop
- kubectl
- Visual Studio Code (optional)

## 6. Run Locally

**Step 1: Clone the repository**

```bash
git clone https://github.com/pujarivamshikrishna14-pvk/LibraryManagementSystem.git
```

**Step 2: Navigate to the project**

```bash
cd LibraryManagementSystem
```

**Step 3: Build the project**

```bash
mvn clean package
```

**Step 4: Run the application**

```bash
mvn spring-boot:run
```

**Step 5: Access the application**

http://localhost:8081

## 7. Docker Implementation

This project supports Docker containerization.

**Step 1: Build the Maven JAR**

```bash
mvn clean package
```

**Step 2: Build the Docker image**

```bash
docker build -t library-management-system:1.0 .
```

**Step 3: Run the Docker container**

```bash
docker run -d --name library-management-container -p 8082:8080 library-management-system:1.0
```

**Step 4: Verify the container**

```bash
docker ps
```

**Step 5: Access the Docker application**

http://localhost:8082

## 8. Docker Compose Deployment

Docker Compose is used to manage and deploy the Library Management System container.

**Step 1: Start Docker Desktop**

Make sure Docker Desktop is running.

**Step 2: Start the application**

```bash
docker compose up -d
```

**Step 3: Verify container status**

```bash
docker compose ps
```

**Step 4: Access the application**

http://localhost:8082

**Step 5: View application logs**

```bash
docker compose logs
```

**Step 6: Stop the application**

```bash
docker compose down
```

## 9. Jenkins CI Integration

Jenkins is used to automate the project build and testing process.

Pipeline workflow:

1. GitHub Repository Checkout
2. Maven Compile
3. Run JUnit Tests
4. Maven Package
5. Build Verification

Jenkins Dashboard:

http://localhost:8080

## 10. Kubernetes Deployment

Kubernetes is used to deploy and manage the containerized Library Management System.

The Kubernetes configuration files are available in the `k8s` directory.

- `deployment.yaml` - Defines the application Deployment with two replicas.
- `service.yaml` - Defines a NodePort Service to expose the application.

### 10.1 Kubernetes Configuration

| Component | Configuration |
|---|---|
| Deployment name | library-management |
| Number of replicas | 2 |
| Docker image | library-management-system:1.0 |
| Container port | 8080 |
| Service name | library-management-service |
| Service type | NodePort |
| NodePort | 30080 |

### 10.2 Deploy the Application

**Step 1: Enable Kubernetes**

Start Docker Desktop and make sure Kubernetes is enabled and running.

**Step 2: Build the Docker image**

```bash
docker build -t library-management-system:1.0 .
```

**Step 3: Apply the Deployment configuration**

```bash
kubectl apply -f k8s/deployment.yaml
```

**Step 4: Apply the Service configuration**

```bash
kubectl apply -f k8s/service.yaml
```

**Step 5: Verify the Deployment**

```bash
kubectl get deployments
```

**Step 6: Verify the Pods**

```bash
kubectl get pods
```

The expected deployment status is two ready replicas, with both application Pods running.

**Step 7: Verify the Service**

```bash
kubectl get services
```

The application Service is configured with NodePort `30080`.

### 10.3 Access the Kubernetes Application

To access the application using port forwarding, execute:

```bash
kubectl port-forward service/library-management-service 8085:8080
```

Keep this terminal running and open the following URL in your browser:

http://localhost:8085

**Note:** Port forwarding remains active only while the command is running. The NodePort Service is configured on port 30080; direct localhost access to that port was not verified in this setup.

### 10.4 Useful Kubernetes Commands

Check Kubernetes nodes:

```bash
kubectl get nodes
```

Check Pods:

```bash
kubectl get pods
```

Check Deployments:

```bash
kubectl get deployments
```

Check Services:

```bash
kubectl get services
```

View application logs:

```bash
kubectl logs -l app=library-management
```

Delete the Kubernetes resources:

```bash
kubectl delete -f k8s/
```

## 11. Author

Developed as a Java Full Stack and DevOps academic project.

## 12. License

This project is developed for educational and academic purposes.