<div align="center">

# 🔐 ERP Core — Módulo de Seguridad

**Microservicio central de Autenticación, Autorización y Auditoría para el Sistema ERP Distribuido**  
*Universidad Técnica del Norte (UTN) · Carrera de Software · CSOFT*

[![Repo GraphQL](https://img.shields.io/badge/📦_seguridad--graphql-Go_1.27_%2B_GraphQL_%2B_MongoDB-00ADD8?style=for-the-badge)](https://github.com/erp-core-seguridad/seguridad-graphql)
[![Repo Frontend](https://img.shields.io/badge/🖥️_seguridad--frontend-React_%2B_Vite-61DAFB?style=for-the-badge)](https://github.com/erp-core-seguridad/seguridad-frontend)

![Go](https://img.shields.io/badge/Backend-Go_1.27-00ADD8?style=flat-square&logo=go&logoColor=white)
![GraphQL](https://img.shields.io/badge/API-GraphQL_%2B_JWT-E10098?style=flat-square&logo=graphql&logoColor=white)
![gRPC](https://img.shields.io/badge/Audit-gRPC_%2B_API--Key-244C5A?style=flat-square&logo=google&logoColor=white)
![React](https://img.shields.io/badge/Frontend-React_%2B_Vite-61DAFB?style=flat-square&logo=react&logoColor=black)
![MongoDB](https://img.shields.io/badge/Database-MongoDB_7-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Docker](https://img.shields.io/badge/Deploy-Docker_%2B_AWS_Ready-2496ED?style=flat-square&logo=docker&logoColor=white)

</div>

---

## 📦 Repositorios de la Organización

| Repositorio | Descripción | Stack Principal | Puertos Locales |
| :--- | :--- | :--- | :--- |
| [**`seguridad-graphql`**](https://github.com/erp-core-seguridad/seguridad-graphql) | API GraphQL (`HU1`–`HU8`), JWT, Microsoft Auth, MongoDB, Docker Compose y Contrato de Integración | Go 1.27 · GraphQL · MongoDB 7 | `:8080` (HTTP/GraphQL) · `:27017` (Mongo) |
| **`seguridad-grpc`** *(Sprint 2)* | Microservicio gRPC de Registro de Auditoría (`HU9`) con `API-Key` + `JWT` | Go · gRPC · MongoDB 7 | `:50051` (gRPC) |
| [**`seguridad-frontend`**](https://github.com/erp-core-seguridad/seguridad-frontend) | Portal administrativo de Usuarios, Roles, Módulos, Funciones, Asignaciones, Login y Reportes | React 18 · Vite 5 · React Router | `:5173` (Dev) · `:80` (Prod/Nginx) |

---

## 🧩 Arquitectura e Integración con el ERP

El **Módulo de Seguridad** centraliza la gestión de usuarios, roles, módulos, funciones, emisión de tokens **JWT**, validación con **Microsoft Auth** y registro de **Pistas de Auditoría** para los 4 módulos externos del ERP:

```mermaid
flowchart LR
    Front["seguridad-frontend\n(React + Vite :5173)"] -->|"GraphQL + JWT"| Back["seguridad-graphql\n(Go :8080)"]
    Inv["Módulo Inventario\n(.NET / Angular)"] -->|"GraphQL + JWT\n(Login y Permisos)"| Back
    Comp["Módulo Compras\n(.NET / Angular)"] -->|"GraphQL + JWT\n(Login y Permisos)"| Back
    Fact["Módulo Facturación\n(NestJS / React)"] -->|"GraphQL + JWT\n(Login y Permisos)"| Back
    CXC["Módulo CXC\n(NodeJS / Angular)"] -->|"GraphQL + JWT\n(Login y Permisos)"| Back

    Inv -.->|"gRPC + API-Key\n(Auditoría)"| Grpc["seguridad-grpc\n(Go :50051 - Sprint 2)"]
    Comp -.->|"gRPC + API-Key\n(Auditoría)"| Grpc
    Fact -.->|"gRPC + API-Key\n(Auditoría)"| Grpc
    CXC -.->|"gRPC + API-Key\n(Auditoría)"| Grpc

    Back --> Mongo[("MongoDB 7\nseguridad_db")]
    Grpc -.-> Mongo
    Back --> MS["Microsoft Auth\n(@utn.edu.ec)"]
```

---

## 🚀 Arranque Rápido en Local

```bash
# 1. Crear carpeta de trabajo y clonar ambos repositorios
mkdir erp-seguridad && cd erp-seguridad
git clone https://github.com/erp-core-seguridad/seguridad-graphql.git
git clone https://github.com/erp-core-seguridad/seguridad-frontend.git

# 2. Configurar variables de entorno en backend GraphQL
cd seguridad-graphql
cp .env.example .env

# 3. Levantar MongoDB + Backend Go
docker compose up -d --build
```

Para levantar el Frontend en local:

```bash
cd ../seguridad-frontend
npm install
npm run dev
```

---

## 🌿 Flujo de Ramas (Git Flow Ligero)

- **`main`**: Código estable listo para revisión/despliegue. Solo recibe cambios mediante **Pull Request** desde `develop`.
- **`develop`**: Rama de integración del equipo donde se prueban todas las funcionalidades del Sprint.
- **`feature/<hu>-<nombre>`**: Ramas individuales de trabajo creadas **desde `develop`** (ej. `feature/hu7-login-api-victor`, `feature/hu5-asignacion-john`).

---

## 👥 Equipo de Trabajo (Sprint 1)

| Rol | Integrante | GitHub | Responsabilidad Principal |
| :--- | :--- | :--- | :--- |
| **Product Owner** | Ing. Antonio Quiña | — | Definición de requerimientos y validación en Sprint Review |
| **Scrum Master / Dev** | Alex Espinoza | `@AlexEspinoza2005` | Infraestructura Git/Docker, Contrato GraphQL, `HU6` (Back), `HU8` (Front), Despliegue AWS |
| **Backend Principal** | Víctor Imbaquingo | `@alexander-dev284` | Middleware JWT, validadores Go, `HU1`–`HU2` (Back), `HU7` & `HU8` (Back + Microsoft Auth) |
| **Base de Datos / Back** | Diego Aguilar | `@DiegoAguilarxxf` | Modelo físico MongoDB, índices, `HU3`–`HU5` (Back), auditoría, seed y backups |
| **Frontend Principal** | Estefany Salgado | `@Estefy123G` | Mockups Figma, base React + GraphQL, componentes globales, `HU1`–`HU4` (Front) |
| **Tester QA / Front** | John Ramos | `@JohnRamos10` | Matrices de prueba, `HU5`–`HU6` (Front), pruebas integrales y regresión (`HU1`–`HU8`) |
