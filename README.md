# Travel AI Infrastructure

Repositorio destinado a centralizar la infraestructura, configuración de servicios y herramientas necesarias para ejecutar el ecosistema Travel AI.

Este repositorio complementa los proyectos `travel-ai-backend` y `travel-ai-frontend`.

## Objetivo

Mantener una infraestructura reproducible y organizada para el entorno de desarrollo del asistente de inteligencia artificial especializado en coberturas y condiciones de planes de asistencia al viajero.

## Componentes previstos

- **Docker:** ejecución y administración de servicios.
- **Docker Compose:** orquestación del entorno local.
- **PostgreSQL:** base de datos principal.
- **pgvector:** extensión para búsqueda vectorial.
- **AI Orchestration:** configuración y workflows del orquestador visual.
- **Environment Configuration:** ejemplos de configuración mediante variables de entorno.

## Estructura prevista

```text
travel-ai-infrastructure/
├── docker/
│   └── Dockerfiles
├── database/
│   ├── init/
│   └── migrations/
├── orchestration/
│   └── workflows/
├── config/
├── docker-compose.yml
├── .env.example
└── README.md
```

La estructura podrá modificarse a medida que evolucione el proyecto.

## Servicios

### PostgreSQL

Almacenamiento de información estructurada:

- Compañías de asistencia al viajero.
- Planes.
- Coberturas.
- Importes y límites.
- Relaciones entre planes y documentación.

### pgvector

Extensión de PostgreSQL para almacenar embeddings y realizar búsquedas semánticas sobre las condiciones generales y documentación contractual.

### Orquestador de IA

Configuración de workflows para experimentar y administrar la interacción entre el modelo de lenguaje, las herramientas del backend y las fuentes de información.

## Configuración

Las configuraciones sensibles se gestionarán mediante variables de entorno.

Se mantendrá un archivo `.env.example` con las variables necesarias para levantar los servicios.

**Nunca se deben versionar credenciales, tokens, claves API ni archivos `.env` reales.**

## Entornos

Inicialmente, el proyecto estará orientado al entorno de desarrollo local.

La configuración podrá extenderse posteriormente a staging y producción.

## Principios

1. Infraestructura reproducible.
2. Configuración centralizada.
3. Separación de responsabilidades entre frontend, backend e infraestructura.
4. Persistencia de datos.
5. Seguridad en el manejo de credenciales.
6. Facilidad de mantenimiento y escalabilidad.

## Estado del proyecto

**Etapa:** Preparación inicial del MVP.
