# GitPulse: Open-Source Repository Health and Analytics Dashboard

GitPulse es una plataforma web de analítica avanzada diseñada para evaluar el estado de salud, la actividad y la mantenibilidad de cualquier repositorio público de GitHub. A través de la ingesta de datos asíncronos y algoritmos de puntuación propios, GitPulse transforma datos brutos en métricas de ingeniería accionables. Esto permite a desarrolladores, líderes técnicos y reclutadores auditar la viabilidad, el soporte real y el nivel de riesgo de un proyecto de código abierto antes de integrarlo en sus desarrollos o equipos.

## El Problema

El ecosistema de desarrollo actual carece de herramientas rápidas para auditar el estado real de un repositorio. El número de estrellas o bifurcaciones (forks) suelen ser métricas de vanidad que reflejan la popularidad pasada, pero no el mantenimiento presente. Proyectos con miles de estrellas pueden estar completamente abandonados, con fallos de seguridad críticos sin resolver o dependientes de un único desarrollador, lo que supone un riesgo operativo alto para las empresas que dependen de ellos.

## La Solución

GitPulse resuelve este problema abstrayendo la complejidad de la API de GitHub y procesando la información para calcular un índice de salud cuantitativo (Health Score) en una escala de 0 a 100. El sistema evalúa el repositorio en base a tres pilares fundamentales:

### Mantenibilidad y Soporte

* **Mean Time to Resolution (MTTR):** Medición del tiempo promedio transcurrido desde la apertura de un reporte de error (Issue) hasta su resolución definitiva.
* **Ratio de Eficiencia:** Proporción entre incidencias abiertas y cerradas en los últimos 90 días para determinar la velocidad de respuesta del equipo contenedor.
* **Detección de Incidencias Obsoletas (Stale Issues):** Identificación automatizada de reportes críticos que no han recibido actividad o comentarios en los últimos 30 días.

### Dinámica de Comunidad y Colaboración

* **Factor de Autobús (Bus Factor):** Cálculo estadístico que determina cuántos miembros clave del equipo pueden abandonar el proyecto antes de que este quede inoperativo, evaluando la distribución real del conocimiento del código.
* **Velocidad de Pull Requests:** Tiempo medio requerido para que una propuesta de cambio sea revisada, aprobada y fusionada (merged) en la rama principal.
* **Retención de Colaboradores:** Análisis de cohorte diseñado para verificar si los nuevos desarrolladores continúan realizando aportes tras su primera contribución.

### Cumplimiento de Estándares de Gobernanza

* Auditoría automatizada de los archivos de estructura requeridos para la colaboración saludable: README.md, CONTRIBUTING.md, LICENSE, y políticas de seguridad (SECURITY.md).

---

## Arquitectura y Decisiones Tecnológicas

Para garantizar la escalabilidad, el rendimiento y el cumplimiento de las restricciones de cuota (Rate Limiting) de las plataformas externas, GitPulse se ha diseñado bajo una arquitectura desacoplada:

* **Capa de Cliente (Frontend):** Desarrollada como una aplicación de página única (SPA) reactiva y optimizada. Se encarga de la gestión de estados asíncronos complejos y de la representación visual de datos mediante paneles de control (dashboards) interactivos de alta fidelidad.
* **Capa de Aplicación (Backend API):** Gateway intermedio que centraliza la lógica de negocio, gestiona de forma segura la autenticación con la API de GitHub mediante tokens de aplicación, procesa los algoritmos de puntuación y unifica las respuestas.
* **Capa de Persistencia y Caché:** Mecanismo de almacenamiento en memoria para cachear consultas de repositorios de alta demanda. Esto minimiza las llamadas redundantes a servicios externos, reduce la latencia de respuesta a menos de 100ms en consultas recurrentes y protege la cuota de peticiones asignada.

---

## Stack Tecnológico

* **Frontend:** React.js, Next.js (App Router), TypeScript, TailwindCSS, Radix UI.
* **Backend:** Node.js, NestJS (Arquitectura modular), TypeScript.
* **Almacenamiento:** Redis (Caché con tiempo de vida limitado/TTL), PostgreSQL (Historial de consultas).
* **Protocolo de Integración:** GitHub API v4 (GraphQL) para la optimización de la transferencia de datos en una sola petición.

---

## Guía de Instalación y Ejecución en Local

La aplicación requiere Node.js (versión LTS) y una instancia de Redis en ejecución.

### Requisitos Previos

Clonar el repositorio en su máquina local:

```bash
git clone https://github.com/tu-usuario/gitpulse.git
cd gitpulse

```

### Configuración del Backend

1. Acceder al directorio del servidor.
2. Copiar el archivo de variables de entorno de ejemplo y configurar las credenciales de GitHub (GitHub Personal Access Token o GitHub App Credentials).
3. Instalar dependencias e iniciar el servicio.

```bash
cd backend
cp .env.example .env
npm install
npm run start:dev

```

### Configuración del Frontend

1. Acceder al directorio del cliente.
2. Instalar las dependencias del proyecto.
3. Iniciar el servidor de desarrollo local.

```bash
cd frontend
npm install
npm run dev

```

La aplicación estará disponible en su navegador en el puerto local especificado por el entorno de desarrollo.

---

## Licencia

Este proyecto está bajo la Licencia MIT. Para más detalles, consulte el archivo LICENSE adjunto en este repositorio.

---
