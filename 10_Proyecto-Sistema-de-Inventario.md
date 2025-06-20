# 📦 Sistema de Inventario MVH S.R.L

Proyecto educativo desarrollado como parte del curso de Ingeniería de Software.

## 📁 Estructura del Proyecto

- `backend/`: API RESTful construida con FastAPI (Python).
- `frontend/`: Aplicación SPA en Angular.
- `docs/`: Diagramas, especificaciones y documentación.
- `docker-compose.yml`: Configuración para entorno de desarrollo completo.

### 🧱 Estructura profesional del proyecto:

| Carpeta / Archivo        | Descripción                                                                 |
|--------------------------|-----------------------------------------------------------------------------|
| 📁 inventario-2025       | Carpeta contenedora de todo el proyecto|
| `backend/`               | Contiene todo el código fuente del backend desarrollado con **FastAPI**.    |
| ├── `alembic/`           | Migraciones de base de datos utilizando Alembic.                            |
| ├── `app/api/`           | Rutas (endpoints) organizadas por entidad: productos, depósitos, etc.       |
| ├── `app/console/`       | Comandos o utilidades ejecutables desde consola.                           |
| ├── `app/core/`          | Configuración general: entorno, logging, seguridad y utilidades globales.  |
| ├── `app/db/`            | Conexión, modelos, esquemas y sesión de base de datos.                      |
| │   ├── `models/`        | Modelos ORM (SQLAlchemy).                                                   |
| ├── `app/dependencies/`  | Dependencias inyectables (por ejemplo, para autenticación o DB).           |
| ├── `app/domain/`        | Lógica de dominio: modelos puros y mapeadores.                              |
| │   ├── `models/`        | Entidades del dominio (no dependen de frameworks externos).                |
| │   ├── `mappers/`       | Conversión entre entidades del dominio y modelos ORM o schemas.            |
| ├── `app/repositories/`  | Acceso a datos (repositorios específicos por entidad).                     |
| ├── `app/routers/`       | Agrupación modular de rutas (puede superponerse con `api`).                |
| ├── `app/schemas/`       | Schemas Pydantic: validación de entrada/salida de datos.                   |
| ├── `app/scripts/`       | Scripts auxiliares para carga de datos, setup inicial, etc.                |
| ├── `app/security/`      | Manejo de autenticación, permisos y tokens JWT.                            |
| ├── `app/services/`      | Lógica de negocio: stock, reglas de negocio, alertas, etc.                 |
| ├── `app/static/`        | Archivos estáticos (CSS, JS, imágenes).                                    |
| ├── `app/templates/`     | Plantillas HTML (Jinja2) para vistas web.                                  |
| ├── `app/utils/`         | Utilidades generales y funciones de ayuda.                                 |
| └── `app/main.py`        | Punto de entrada principal de la aplicación FastAPI.                       |

## 🧪 Pruebas

| Carpeta / Archivo        | Descripción                                                                 |
|--------------------------|-----------------------------------------------------------------------------|
| `test/`                  | Contiene pruebas unitarias e integración con `pytest`.                     |
| ├── `api/`               | Tests sobre los endpoints de la API.                                       |
| ├── `db/`                | Tests relacionados con la capa de datos.                                   |
| ├── `domain/`            | Tests sobre lógica del dominio.                                            |
| ├── `integration/`       | Pruebas de integración entre componentes.                                  |
| ├── `repositories/`      | Validación de acceso a datos.                                              |
| ├── `schemas/`           | Validación de estructuras Pydantic.                                        |
| ├── `security/`          | Validación de autenticación y seguridad.                                   |
| ├── `services/`          | Pruebas de lógica de negocio.                                              |
| └── `conftest.py`        | Configuraciones globales de `pytest`.                                      |

## 📄 Documentación

| Carpeta / Archivo        | Descripción                                                                 |
|--------------------------|-----------------------------------------------------------------------------|
| `docs/`                  | Documentación general y entregables docentes.                              |
| └── `semana-XX/`         | Entregas organizadas por semana para trazabilidad docente.                 |



## ⚙️ Configuración y Contenedores

| Archivo                  | Descripción                                                                 |
|--------------------------|-----------------------------------------------------------------------------|
| `docker-compose.yml`    | Orquestación de contenedores backend y base de datos.                       |
| `Dockerfile`            | Imagen del backend (FastAPI).                                               |
| `.env`                  | Variables de entorno sensibles y de configuración.                          |
| `.gitignore`            | Exclusión de archivos temporales, entornos, logs, etc.                      |


## 📚 Otros

| Archivo                  | Descripción                                                                 |
|--------------------------|-----------------------------------------------------------------------------|
| `README.md`             | Guía general del proyecto: ejecución, estructura y objetivos.               |
| `changelog.md`          | Historial de cambios por semana o versión.                                  |

-----

  
## 🚀 Tecnologías Utilizadas

- **Backend:** Python, FastAPI, SQLAlchemy
- **Frontend:** Angular, TypeScript
- **Base de Datos:** MySQL (puede cambiarse fácilmente)
- **Otros:** GitHub, Docker, GitHub Actions (CI/CD)

## 📦 Requisitos Iniciales

- Python 3.10+
- Flask + Jinja2
- Docker + Docker Compose
- VS Code

## 📜 Objetivos del Proyecto

- Aprender buenas prácticas de ingeniería de software.
- Aplicar conceptos como:
  - Pruebas unitarias e integración.
  - Patrones de arquitectura.
  - Versionado y despliegue continuo.

## 📘 Documentación

Ver carpeta [`/docs`](./docs) por semana.

## 🛠️ Instalación rápida (desarrollo)

```bash
# Backend
cd backend
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt

# Frontend
cd frontend
npm install
