# GitPulse: Open-Source Repository Health & Analytics Dashboard

GitPulse es una plataforma web de analítica avanzada diseñada para evaluar el estado de salud, la actividad y la mantenibilidad de cualquier repositorio público de GitHub. A través de la ingesta de datos asíncronos y algoritmos de puntuación propios, GitPulse transforma datos brutos de la API de GitHub en métricas accionables, ayudando a desarrolladores y reclutadores a tomar decisiones informadas sobre la viabilidad de un proyecto.

## Propósito del Proyecto
El ecosistema de código abierto carece de herramientas rápidas y visuales para auditar el "estado real" de un repositorio. El número de estrellas o bifurcaciones (*forks*) suele ser una métrica de vanidad. GitPulse resuelve esto analizando la velocidad de respuesta a errores, la distribución del trabajo entre contribuidores (Factor de Autobús) y la constancia del mantenimiento.

Este proyecto ha sido concebido bajo estándares de arquitectura empresarial, aplicando buenas prácticas de desarrollo de software, tipado estricto y optimización de peticiones en red.

---

## Arquitectura del Sistema

El sistema está diseñado siguiendo el patrón de arquitectura desacoplada (Frontend/Backend) con una capa de persistencia intermedia para mitigar las limitaciones de cuota (*Rate Limiting*) de la API externa.



1. **Client Layer (Frontend):** SPA (Single Page Application) reactiva encargada de la renderización de datos complejos mediante gráficos interactivos y gestión de estados asíncronos.
2. **Application Layer (Backend API):** Gateway intermedio que centraliza la autenticación con GitHub mediante App Tokens, realiza la agregación de datos y ejecuta los algoritmos de scoring.
3. **Persistence/Cache Layer:** Capa de almacenamiento en memoria para cachear las consultas de repositorios de alta demanda y reducir el consumo de la cuota de la API externa.

---

## Especificaciones Funcionales (Métricas e Indicadores)

El sistema procesará los datos obtenidos para calcular un **Score de Salud (0-100)** basado en tres pilares:

### 1. Mantenibilidad y Soporte (Peso: 40%)
* **MTTR (Mean Time to Resolution):** Tiempo promedio transcurrido desde la apertura de un *Issue* hasta su cierre.
* **Ratio de Apertura:** Proporción entre *issues* abiertas y resueltas en los últimos 90 días.
* **Stale Issues Detector:** Identificación de reportes sin actividad o comentarios en los últimos 30 días.

### 2. Dinámica de Comunidad y Colaboración (Peso: 40%)
* **Bus Factor (Factor de Autobús):** Cálculo del porcentaje de código que depende de un número mínimo de desarrolladores. Identifica si el proyecto morirá si el creador principal lo abandona.
* **PR Velocity:** Tiempo medio que tarda un *Pull Request* en ser revisado y fusionado (*merged*).
* **Retención de Contribuidores:** Gráfico de cohorte que analiza si los nuevos contribuidores siguen activos tras su primer aporte.

### 3. Cumplimiento de Estándares (Peso: 20%)
* Auditoría automatizada de la presencia de archivos clave de gobernanza: `README.md`, `CONTRIBUTING.md`, `LICENSE`, y políticas de seguridad (`SECURITY.md`).

---

## Stack Tecnológico Propuesto

* **Frontend:** React.js / Next.js (App Router), TypeScript, TailwindCSS, Radix UI (Shadcn/ui), Tremor (Librería especializada en dashboards).
* **Backend:** Node.js con NestJS (para arquitectura modularizada) o Express estructurado, TypeScript.
* **Base de Datos / Caché:** Redis (para almacenamiento en caché con TTL de 1 hora) y PostgreSQL (opcional para persistencia de búsquedas históricas).
* **Integración:** GitHub API v4 (GraphQL) para optimizar la transferencia de datos en un solo *round-trip*.

---

## Hoja de Ruta del Desarrollo (Roadmap de Ingeniería)

### Fase 1: Cimientos y Configuración del Entorno (Semanas 1-2)
- [ ] Inicialización del monorepo / repositorios independientes.
- [ ] Configuración de Linters, Formatters (ESLint, Prettier) y TypeScript estricto en ambos lados.
- [ ] Creación de una GitHub App / Token de acceso y validación de conectividad con Postman/Bruno.
- [ ] Maquetación de la Landing Page principal (Barra de búsqueda reactiva).

### Fase 2: Backend Core & Integración con API (Semanas 3-4)
- [ ] Diseño del módulo de conexión con la API de GitHub (Client Service).
- [ ] Implementación de queries de GraphQL para extraer Issues, PRs y Commits en una sola llamada.
- [ ] Desarrollo del algoritmo de cálculo del *Health Score*.
- [ ] Implementación de la capa de caché con Redis para control de Rate Limit.

### Fase 3: Frontend Dashboard & Visualización (Semanas 5-6)
- [ ] Creación del sistema de rutas y guards para las pantallas de análisis.
- [ ] Integración de gráficos interactivos (líneas, barras, áreas, radares) para desglosar las métricas de salud.
- [ ] Manejo de estados de carga globales (*Skeleton Screens*) y control de errores del servidor (e.g., Repositorio no encontrado o privado).

### Fase 4: Optimización, Testeo y Despliegue (Semana 7+)
- [ ] Implementación de Pruebas Unitarias (Jest) para el algoritmo de scoring.
- [ ] Optimización de rendimiento web (Core Web Vitals) logrando >95% en Lighthouse.
- [ ] Despliegue automatizado (CI/CD): Frontend en Vercel, Backend en Railway/Render.

---

## Cómo Contribuir / Ejecutar en Local
*(Esta sección se actualizará con los comandos `npm install`, `docker-compose up` y variables de entorno `.env.example` a medida que avance la Fase 1).*