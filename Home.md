# Wiki de Persistual API

Bienvenido al Wiki oficial de Persistual, la API open-source para gestión de hábitos y rachas. Aquí encontrarás toda la documentación y guías necesarias para empezar, contribuir y mantenerte al día con el proyecto.

---

## 📑 Índice de contenidos

1. [[Introducción](https://github.com/JoelBuenrostro/persistual-api/wiki/_new#introducci%C3%B3n)](#introducción)
2. [[Instalación y arranque](https://github.com/JoelBuenrostro/persistual-api/wiki/_new#instalaci%C3%B3n-y-arranque)](#instalación-y-arranque)
3. [[Arquitectura del proyecto](https://github.com/JoelBuenrostro/persistual-api/wiki/_new#arquitectura-del-proyecto)](#arquitectura-del-proyecto)
4. [[Autenticación](https://github.com/JoelBuenrostro/persistual-api/wiki/_new#autenticaci%C3%B3n)](#autenticación)
5. [[Endpoints disponibles](https://github.com/JoelBuenrostro/persistual-api/wiki/_new#endpoints-disponibles)](#endpoints-disponibles)

   * Salud (`GET /healthz`)
6. [[Contribuir](https://github.com/JoelBuenrostro/persistual-api/wiki/_new#contribuir)](#contribuir)
7. [[Roadmap](https://github.com/JoelBuenrostro/persistual-api/wiki/_new#roadmap)](#roadmap)
8. [[Preguntas frecuentes (FAQ)](https://github.com/JoelBuenrostro/persistual-api/wiki/_new#preguntas-frecuentes-faq)](#preguntas-frecuentes-faq)

---

### Introducción

Persistual es una API construida en Node.js y TypeScript para permitir el seguimiento de hábitos y cálculo de rachas de forma sencilla y extensible. Se distribuye bajo licencia MIT y está diseñada para integrarse en cualquier frontend o herramienta de monitorización.

---

### Instalación y arranque

1. Clona el repositorio:

   ```bash
   git clone https://github.com/JoelBuenrostro/persistual-api.git
   cd persistual-api
   ```
2. Instala dependencias:

   ```bash
   npm install
   ```
3. Arranca en modo desarrollo:

   ```bash
   npm run dev
   ```
4. Verifica endpoint de salud:

   ```bash
   curl -i http://localhost:3000/healthz
   ```

---

### Arquitectura del proyecto

* **`src/`**: Código fuente organizado en capas

  * `controllers/`, `services/`, `repositories/`, `models/`, `middlewares/`, `utils/`
* **`tests/`**: Pruebas unitarias e integración con Jest + Supertest
* **`.github/`**: Plantillas de Issues, PRs y workflows de Actions
* Configuración: `tsconfig.json`, `.eslintrc.js`, `jest.config.js`

---

### Autenticación

En progreso: en los próximos sprints se implementarán los endpoints de registro (`POST /api/auth/register`), login (`POST /api/auth/login`) y refresh token (`POST /api/auth/refresh`).

---

### Endpoints disponibles

* **`GET /healthz`**: Comprueba que la API está en funcionamiento. Responde `200 OK`.

> *Próximos endpoints*: `/api/auth/*`, `/api/habits/*`

---

### Contribuir

Sigue los pasos en [[CONTRIBUTING.md](https://github.com/JoelBuenrostro/persistual-api/blob/main/CONTRIBUTING.md)](https://github.com/JoelBuenrostro/persistual-api/blob/main/CONTRIBUTING.md) para:

* Reportar bugs
* Proponer mejoras
* Enviar pull requests

No olvides revisar el [[Code of Conduct](https://github.com/JoelBuenrostro/persistual-api/blob/main/CODE_OF_CONDUCT.md)](https://github.com/JoelBuenrostro/persistual-api/blob/main/CODE_OF_CONDUCT.md).

---

### Roadmap

* **Sprint 1 (0.1.0)**: Scaffold, health endpoint, CI/CD, tests básicos
* **Sprint 2 (0.2.0)**: Endpoints de autenticación y gestión de usuarios
* **Sprint 3 (0.3.0)**: CRUD de hábitos y marcado de rachas
* **Sprint 4 (1.0.0)**: Estadísticas, documentación OpenAPI y release estable

---

### Preguntas frecuentes (FAQ)

**Q1: ¿Cómo reporto un error?**
R: Abre un *bug report* usando la plantilla en `.github/ISSUE_TEMPLATE/bug_report.md`.

**Q2: ¿Dónde está la documentación de la API?**
R: Próximamente disponible en GitHub Pages y Swagger UI.

**Q3: ¿Puedo usar Persistual en producción?**
R: Actualmente está en fase inicial (v0.1.0), úsalo bajo tu propio riesgo y revisa el roadmap para la v1.0.0 estable.

---

> Si necesitas más ayuda, únete a la discusión abriendo un issue o contacta a los mantenedores.