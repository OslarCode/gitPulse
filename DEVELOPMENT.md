# GitPulse: Guía de Desarrollo Interno y Arquitectura de Carpetas

Este documento contiene las directrices técnicas, la estructura del proyecto y las reglas de contribución para el desarrollo de GitPulse. Está diseñado para mantener la consistencia del código a medida que el sistema escala.

## Estructura del Workspace (Monorepo)

El proyecto utiliza una arquitectura de monorepo simplificada basada en directorios para separar las responsabilidades de cliente y servidor, manteniendo un único punto de control en la raíz.

```text
gitpulse/
├── docs/                 # Documentación técnica, diagramas y especificaciones de diseño.
├── frontend/             # Aplicación de cliente (Next.js, TypeScript, TailwindCSS).
├── backend/              # Servidor de aplicación (NestJS/Express, TypeScript).
└── DEVELOPMENT.md        # Esta guía de desarrollo.
```

## Reglas de los Directorios

    Aislamiento de Dependencias: Las carpetas frontend/ y backend/ son completamente independientes. Cada una tiene su propio archivo package.json, sus propias dependencias de node_modules y sus propios scripts de ejecución. Nunca se deben mezclar dependencias del servidor en el cliente ni viceversa.

    Raíz limpia: La raíz del proyecto solo debe contener archivos de configuración global (.gitignore, configuraciones de entorno de edición si aplica) y documentación general.

## Estándares de Código y Calidad

Para garantizar que el código sea legible y mantenible por cualquier desarrollador, se aplican de forma estricta las siguientes reglas:

1. Tipado Estricto (TypeScript)

    a. Queda estrictamente prohibido el uso del tipo any. Todo dato proveniente de la API de GitHub o de las solicitudes internas debe estar debidamente tipado mediante interface o type.

    b. Se debe activar el modo strict: true en los archivos tsconfig.json de ambos proyectos.

2. Convención de Conmits (Conventional Commits)

Todos los mensajes de commit en Git deben seguir el estándar industrial para facilitar la generación automática de changelogs y la lectura del historial. El formato es: tipo(ámbito): descripción en minúsculas.

Tipos permitidos:

    a. feat: Una nueva característica para el usuario.

    b. fix: Resolución de un bug o error.

    c. docs: Cambios exclusivos en la documentación (como este archivo).

    d. style: Cambios que no afectan el significado del código (espacios en blanco, formateo, punto y coma ausentes).

    e. refactor: Un cambio de código que no corrige un error ni añade una característica (optimización).

    f. test: Añadir pruebas unitarias o corregir pruebas existentes.

Ejemplo de commit correcto: feat(backend): implement github graphql client service

## Flujo de Trabajo con Git (Git Flow Simplificado)

    La rama main representa el código que está en producción y siempre debe ser estable.

    No se debe programar directamente en main. Cada nueva funcionalidad o corrección debe realizarse en una rama independiente:

        a. Para características: feature/nombre-de-la-mejora

        b. Para errores: bugfix/nombre-del-error

    Una vez terminada la tarea, se abrirá un Pull Request hacia main para revisar los cambios antes de fusionarlos.


