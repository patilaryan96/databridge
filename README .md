# 🔗 DataBridge Lite

### A Containerized Three-Tier Web Application using Docker, Node.js and MySQL

DataBridge Lite is a lightweight web application built to demonstrate containerization and communication between multiple services using Docker and Docker Compose.

The application allows users to submit data through a web interface, store it in a MySQL database, and retrieve previously stored records through a Node.js REST API.

---

## 🏗️ Architecture

![DataBridge Lite Architecture](docs/architecture.png)

### Architecture Components

| Component | Technology | Responsibility |
|---|---|---|
| Frontend | HTML, CSS, JavaScript, Nginx | User interface |
| Backend | Node.js, Express.js | REST API and application logic |
| Database | MySQL 8.0 | Persistent data storage |
| Containerization | Docker | Container management |
| Orchestration | Docker Compose | Multi-container deployment |
| Networking | Docker Bridge Network | Inter-container communication |
| Storage | Docker Named Volume | Persistent database storage |

### Application Flow

1. Users interact with the frontend through their browser.
2. The frontend sends HTTP requests to the Node.js backend.
3. The backend processes requests and communicates with MySQL.
4. MySQL stores and retrieves application data.
5. The backend returns JSON responses to the frontend.

---

## 🛠️ Tech Stack

- **Frontend:** HTML5, CSS3, JavaScript
- **Web Server:** Nginx
- **Backend:** Node.js, Express.js
- **Database:** MySQL 8.0
- **Containerization:** Docker
- **Orchestration:** Docker Compose
- **Networking:** Docker Bridge Network
- **Persistent Storage:** Docker Volumes

---

## 📁 Project Structure

```text
databridge-main/
│
├── frontend/
│   ├── Dockerfile
│   ├── index.html
│   ├── style.css
│   ├── script.js
│   └── .dockerignore
│
├── backend/
│   ├── Dockerfile
│   ├── server.js
│   ├── package.json
│   ├── package-lock.json
│   └── .dockerignore
│
├── db/
│   ├── Dockerfile
│   └── init.sql
│
├── docs/
│   └── architecture.png
│
├── docker-compose.yaml
└── .gitignore
```

---

## ⚙️ Features

- Three-tier application architecture.
- Separate Docker containers for frontend, backend and database.
- REST API built using Express.js.
- MySQL database integration.
- Submit and retrieve data through the web interface.
- Custom Docker bridge network for service communication.
- Named Docker volume for database persistence.
- MySQL health check for database readiness.
- Docker Compose for managing the complete application stack.
- SQLite fallback support in the backend when MySQL connection fails.

---

## 🚀 Getting Started

### Prerequisites

Make sure the following tools are installed:

- Docker
- Docker Compose (Docker Compose V2)

Verify installation:

```bash
docker --version
docker compose version
```

### 1. Clone the Repository

```bash
git clone <YOUR_REPOSITORY_URL>
```

Navigate into the project directory:

```bash
cd databridge-main
```

### 2. Build and Start Containers

Run the following command:

```bash
docker compose up -d --build
```

This will:

- Build the frontend image.
- Build the backend image.
- Pull the MySQL 8.0 image.
- Create the Docker network.
- Create the persistent database volume.
- Start all three containers.

### 3. Verify Running Containers

```bash
docker compose ps
```

View running containers:

```bash
docker ps
```

### 4. Access the Application

Open your browser:

**Frontend:**

```text
http://localhost:8000
```

**Backend API:**

```text
http://localhost:3000
```

**Health Check:**

```text
http://localhost:3000/health
```

---

## 🔌 API Endpoints

The backend exposes the following REST API endpoints:

| Method | Endpoint | Description |
|---|---|---|
| GET | `/health` | Check backend status |
| GET | `/data` | Retrieve all stored records |
| POST | `/data` | Insert a new record |

### Submit Data

**POST /data**

Request body:

```json
{
  "content": "Hello DataBridge!"
}
```

Example using cURL:

```bash
curl -X POST http://localhost:3000/data \
-H "Content-Type: application/json" \
-d '{"content":"Hello DataBridge!"}'
```

### Retrieve Data

**GET /data**

```bash
curl http://localhost:3000/data
```

Example response:

```json
[
  {
    "id": 1,
    "content": "Hello DataBridge!"
  }
]
```

---

## 🐳 Docker Configuration

### Containers

| Container | Image / Build | Port |
|---|---|---|
| web-ui | Custom Nginx image | 8000:80 |
| api-container | Custom Node.js image | 3000:3000 |
| mysql-db | MySQL 8.0 | Internal: 3306 |

### Docker Network

All three services communicate through a custom bridge network:

```text
databridge-net
```

The backend connects to MySQL using the container hostname:

```text
mysql-db
```

This allows containers to communicate without relying on their IP addresses.

### Persistent Storage

A named Docker volume is used to persist MySQL database files.

```text
databridge-vol
```

Mounted inside the MySQL container at:

```text
/var/lib/mysql
```

Database records remain available even when the containers are stopped or recreated.

---

## 🧰 Useful Docker Commands

**Start the application**

```bash
docker compose up -d
```

**Rebuild images**

```bash
docker compose up -d --build
```

**Stop containers**

```bash
docker compose down
```

**View running containers**

```bash
docker compose ps
```

**View all service logs**

```bash
docker compose logs
```

**Follow backend logs**

```bash
docker compose logs -f backend
```

**Follow database logs**

```bash
docker compose logs -f db
```

**Access backend container**

```bash
docker exec -it api-container sh
```

**Access MySQL**

```bash
docker exec -it mysql-db mysql -u root -p
```

**Remove containers and network**

```bash
docker compose down
```

**Remove containers, network and database volume**

```bash
docker compose down -v
```

> ⚠️ Warning: Removing the volume permanently deletes the persisted MySQL data.

---

## 🔐 Environment Configuration

The backend uses environment variables for database configuration.

| Variable | Description |
|---|---|
| `DB_HOST` | MySQL container hostname |
| `DB_USER` | Database username |
| `DB_PASSWORD` | Database password |
| `DB_NAME` | Database name |
| `DB_TYPE` | Optional database selection (`sqlite` or MySQL) |

The default database used by the application is:

```text
appdb
```

**Note:** The backend reads `DB_NAME`, so use that variable in Docker Compose rather than `DB_DATABASE`.

For production deployments, use Docker secrets or a secure environment configuration instead of hardcoded credentials.

---

## 📚 Learning Objectives

This project demonstrates practical knowledge of:

- Writing Dockerfiles for multiple services.
- Building and managing custom Docker images.
- Running multi-container applications using Docker Compose.
- Creating and using custom Docker networks.
- Implementing container-to-container communication.
- Configuring persistent storage using Docker volumes.
- Implementing service health checks.
- Connecting a Node.js application to MySQL.
- Monitoring application and container logs.

---

## 👨‍💻 Author

**Aryan Patil**

- GitHub: [patilaryan96](https://github.com/patilaryan96)
- LinkedIn: [Aryan Patil](https://www.linkedin.com/in/aryan-patil-57712a405/)

---

⭐ If you find this project useful, consider giving it a star!