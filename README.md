# Plataforma Multicapa CI/CD y Despliegue en AWS

Arquitectura distribuida contenerizada con **Docker**, **Kubernetes**, **CI/CD en GitHub Actions** y despliegue en **AWS**, compuesta por un **Frontend (Nginx)**, un **Backend REST API (Node.js/Express)** y una **Base de Datos PostgreSQL 16**.

---

## Arquitectura del Sistema

```
                    +------------------------------------+
                    |          Usuario / Cliente         |
                    +-----------------+------------------+
                                      |
                                 Port | 80 (HTTP)
                                      v
                    +------------------------------------+
                    |    Frontend (Nginx + HTML/JS)      |
                    +-----------------+------------------+
                                      |
                                      | Reverse Proxy /api/
                                      v
                    +------------------------------------+
                    |   Backend (Node.js Express API)    |
                    +-----------------+------------------+
                                      |
                                 Port | 5432 (TCP)
                                      v
                    +------------------------------------+
                    |   Database (PostgreSQL 16 Alpine)  |
                    +------------------------------------+
```

---

## Estructura del Repositorio

```
devops_eft_project/
├── .github/workflows/ci-cd.yml   # Pipeline CI/CD (GitHub Actions)
├── backend/
│   ├── src/
│   │   ├── app.js                # Express API y endpoints
│   │   ├── db.js                 # Pool de conexión PostgreSQL
│   │   └── server.js             # Punto de entrada
│   ├── tests/app.test.js         # Pruebas unitarias (Jest & Supertest)
│   ├── Dockerfile                # Imagen multietapa (node:20-alpine)
│   └── package.json
├── database/init.sql             # Esquema y datos semilla
├── frontend/
│   ├── public/index.html         # Dashboard UI de observabilidad y tareas
│   ├── Dockerfile                # Imagen multietapa (Nginx Alpine)
│   └── nginx.conf                # Reverse proxy /api/
├── k8s/                          # Manifiestos de Kubernetes
├── docker-compose.yml            # Orquestación local multicapa
├── userdata.sh                   # Bootstrap de instancia en AWS
└── README.md
```

---

## Ejecución Local

Requisitos: Docker Desktop y Docker Compose v2+.

```bash
git clone https://github.com/ignSf/devops_eft_project.git
cd devops_eft_project
docker compose up -d --build
docker compose ps
```

Accesos:
* **Frontend:** http://localhost
* **Health Check:** http://localhost:5000/api/health
* **Metrics:** http://localhost:5000/api/metrics
* **Tasks API:** http://localhost:5000/api/tasks

---

## Pruebas Unitarias

```bash
cd backend
npm install
npm test
```

Valida `/api/health` (con mock de BD), `/api/metrics` y el flujo de lectura/creación en `/api/tasks`.

---

## Pipeline CI/CD (GitHub Actions)

`.github/workflows/ci-cd.yml` automatiza en cada `push` / `pull_request`:
1. **Testing:** ejecución de pruebas unitarias con Jest en Node.js 20.
2. **Build & Push:** construcción de imágenes optimizadas de Frontend y Backend y publicación con tag `latest` y `v<build_number>`.
3. **Deploy en AWS:** actualización automatizada del entorno en AWS ECS / EKS.

Secrets requeridos: `DOCKER_HUB_USERNAME`, `DOCKER_HUB_TOKEN`, `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_REGION`.