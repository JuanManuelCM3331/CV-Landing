# Juan M. Cardona · Desarrollador Full Stack & Mobile (Android Nativo)

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Space+Grotesk&weight=700&size=26&duration=3000&pause=1000&color=6D28D9&center=true&vCenter=true&width=700&lines=Android+Nativo%3A+Kotlin+%2B+Compose+%2B+Hilt+%2B+Room;Full+Stack+Cliente-Servidor%3A+Node.js+%2B+Socket.IO;Backend+%26+APIs%3A+FastAPI%2C+Laravel+12%2C+PHP+8.2;Datos+%26+DevOps%3A+MySQL%2C+MongoDB%2C+Docker%2C+CI%2FCD" alt="Typing SVG" />
</p>

<p align="center">
  <a href="mailto:juanma3331@gmail.com"><img src="https://img.shields.io/badge/Email-juanma3331%40gmail.com-6d28d9?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://github.com/JuanManuelCM3331"><img src="https://img.shields.io/badge/GitHub-JuanManuelCM3331-16161a?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>
  <a href="https://www.linkedin.com/in/juan-manuel-cardona-molina-b0958a311/"><img src="https://img.shields.io/badge/LinkedIn-Juan_Manuel_Cardona-0891b2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <img src="https://img.shields.io/badge/Ubicaci%C3%B3n-Itag%C3%BC%C3%AD%2C_Antioquia-success?style=for-the-badge&logo=googlemaps&logoColor=white" alt="Ubicación" />
</p>

---

## 👨‍💻 Perfil Profesional

**Desarrollador Full Stack y Móvil (Android Nativo)** orientado a la ingeniería de plataformas cliente-servidor seguras, escalables y listas para producción:

- **Especialidad Móvil (Android Nativo):** Aplicaciones completas con **Kotlin 2, Jetpack Compose (Material 3), Clean Architecture, MVVM (UDF / StateFlow), Dagger Hilt, Room Offline-First, DataStore, Retrofit 2, OkHttp 4, Socket.IO Client y CameraX**, aplicando cifrado en hardware (**AndroidKeyStore AES-256-GCM**), subida streaming (8 KB), `LruCache`, grabación de voz `.m4a` y exportación nativa (`.xlsx` / `.png`).
- **Backend, Tiempo Real & APIs REST:** Servicios modulares y seguros con **Node.js (Express, Socket.IO, Multer, Helmet)**, **Python (FastAPI, SQLAlchemy 2, Alembic, Django)** y **PHP 8.2 (Laravel 12 MVC + Services/Repositories y arquitectura monolítica modular PSR-4)**.
- **Frontend, UI & SDKs:** Interfaces accesibles con **Tailwind CSS, JavaScript ES6+ / ES Modules, React, Angular, Jinja2, Blade**, notificaciones **PWA Web Push (`Service Worker`)** y decodificación óptica **PDF417 / MRZ OCR**.
- **Bases de Datos & Analítica:** Modelado relacional ACID y concurrencia atómica (`SELECT ... FOR UPDATE`, `LONGBLOB`) en **MySQL 8 / SQLite / SQL Server**, modelado NoSQL en **MongoDB** (`$jsonSchema`, Aggregation Pipelines, `explain()`) y analítica KPI con **Python (Pandas, NumPy, Matplotlib, Seaborn, Plotly)**.
- **DevOps, Seguridad & QA:** **Docker & Docker Compose**, **GitHub Actions CI/CD**, pruebas automatizadas multi-stack (**JUnit 4, Compose UI, Pytest, PHPUnit 11, Node E2E y concurrencia**) y controles de seguridad aplicados (JWT `HttpOnly`/revocación `jti`, OTP, Rate Limiting, Magic Bytes/`finfo`, auditoría inmutable SHA-256 y cabeceras CSP/HSTS).

---

## 📱 Proyectos Estrella — Móvil Android Full-Stack

### 1. [CTMA Cursos — Gestor de Actividades y Aula Virtual (LMS v2.3)](https://github.com/JuanManuelCM3331/Gestor-de-Aprendices)
- **Arquitectura:** App Android nativa (**44 archivos Kotlin**: Clean Architecture + MVVM + Dagger Hilt + Jetpack Compose Material 3 + Room v6 Offline-First + Retrofit/OkHttp) + API REST en **Node.js, Express y MySQL (10 tablas normalizadas)**.
- **Funcionalidades clave:** Roles Instructor y Aprendiz, cursos por código de 6 caracteres, actividades con escalas `0–5` / `0–100` y estado `EXENTO`, **foro grupal y chat privado 1 a 1** con notas de voz (`.m4a`), visor de imágenes con *pinch-to-zoom* (`1x`–`5x`), notificaciones locales y **exportación nativa a Excel (`.xlsx`)**.
- **Seguridad y rendimiento:** JWT cifrado con `AES-256-GCM` en `AndroidKeyStore`, revocación `jti`, recuperación OTP, eliminación de cuenta conforme a Google Play, Rate Limiting, inspección de **Magic Bytes**, subida por streaming (`8 KB`), `LruCache` (`20 MB`), eliminación de consultas N+1, paginación y R8.
- **Pruebas:** JUnit 4 + Coroutines Test (dominio y ViewModels), Compose UI Test (`androidTest`) y suite Node.js (`node --test`).

### 2. [PréstamoLab CTMA — Control Atómico de Préstamos en Tiempo Real (v2.0)](https://github.com/JuanManuelCM3331/Gestion-Prestamos-de-Materiales)
- **Arquitectura:** App Android nativa (**36 archivos Kotlin**: Kotlin 2.1, Jetpack Compose BOM 2025, MVVM + Dagger Hilt + Room v2 con `MIGRATION_1_2`, CameraX, Coil, Socket.IO Client) + Backend **Node.js, Express, Socket.IO 4.8 y MySQL InnoDB** (con fallback automático SQLite).
- **Concurrencia atómica:** Transacciones SQL con bloqueo pesimista `SELECT ... FOR UPDATE` para evitar stock negativo bajo peticiones simultáneas (verificado con prueba automatizada `[201, 409 Conflict]`).
- **Funcionalidades clave:** Salas **Socket.IO** en vivo para catálogo, stock y **chat multimedia por préstamo** (texto, fotos, documentos y audio con cierre automático a solo lectura), **certificado PNG descargable** (`CertificadoGenerator`), eliminación lógica/restauración, RBAC y auditoría (`auditoria_logs`).
- **Pruebas:** Suite E2E completa de backend, prueba de concurrencia atómica (`npm run test:concurrency`) y pruebas unitarias Android (`UserStoriesValidationTest`).

---

## 🌐 Proyectos Destacados — Web Full Stack, APIs, SDK y Datos

### 3. [MediTrack — Plataforma Clínica de Medicamentos y Adherencia](https://github.com/JuanManuelCM3331/NewMediTrack)
- **Stack:** Python, FastAPI, SQLAlchemy 2.0, Alembic, MySQL (`PyMySQL`), Jinja2, Tailwind CSS, Docker Compose, Pytest (`httpx`).
- **Puntos clave:** Arquitectura modular en capas (`core`, `models`, `schemas`, `services`, `routers`), modo asistido de alto contraste para adulto mayor, rol gestor de pacientes con esquemas aplicables en 1 clic, ventana estricta de dosis (±15 min), JWT en cookies `HttpOnly`, `slowapi` rate limiting y 5 suites de pruebas Pytest.

### 4. [SGA 2.0 — Sistema Inteligente de Gestión y Permanencia de Aprendices](https://github.com/JuanManuelCM3331/New-Gestion-Aprendices)
- **Stack:** Laravel 12, PHP 8.2, Tailwind CSS, MySQL, Docker plug-and-play, GitHub Actions (5 workflows CI/CD), PHPUnit 11.
- **Puntos clave:** Refactorización a MVC + Arquitectura en Capas (7 Services + 7 Repositories Eloquent + 14 tablas), motor predictivo multifactorial de riesgo con pesos dinámicos, RBAC para 4 perfiles y **auditoría estrictamente inmutable encadenada con SHA-256**.

### 5. [Youth Employment Bridge (YEB) — Portal de Empleabilidad Juvenil](https://github.com/JuanManuelCM3331/Youth-Employment-Bridge)
- **Stack:** PHP 8.2+ (Monolítico Modular PSR-4, 11 módulos), MySQL 8 (PDO + `LONGBLOB`), PWA Web Push (`Service Worker`), Docker, MongoDB (`$jsonSchema`, Aggregation Pipelines, `explain()`), Python Analytics (Pandas, NumPy, Matplotlib, Seaborn, Plotly).
- **Puntos clave:** Verificación asistida PDF417/MRZ, protección legal y bloqueo preventivo de menores (16–17 años), máquina de estados en postulaciones, chat en entrevista, seguridad CSP/HSTS/CSRF/`finfo` y módulo de analítica de KPIs.

### 6. [Cédula Colombiana API & SDK Universal (v2.0)](https://github.com/JuanManuelCM3331/Transmutador-Cedula)
- **Stack:** JavaScript ES Module SDK, PHP 8+ API REST, PDF417, MRZ TD1 (ICAO 9303) OCR, SQLite / JSON, Webhooks, Widget Embebible (`iframe` + `postMessage`).
- **Puntos clave:** 4 modos de integración multi-proyecto para Cédula Amarilla, Cédula Digital Policarbonato y Tarjeta de Identidad, captura por imagen/portapapeles, cámara en vivo y pistola lectora 2D USB (HID).

---

## 🛠️ Stack Tecnológico

<p align="center">
  <img src="https://skillicons.dev/icons?i=kotlin,androidstudio,gradle,nodejs,express,py,fastapi,django,php,laravel,java,react,angular,tailwind,js,html,css,mysql,mongodb,sqlite,docker,githubactions,git,github,postman,vscode&perline=13" alt="Stack Tecnológico Completo" />
</p>

| Dominio | Tecnologías Principales |
| :--- | :--- |
| **Android Nativo** | Kotlin 2, Jetpack Compose (Material 3), Navigation Compose, Clean Architecture, MVVM, Dagger Hilt, KSP, Room Offline-First, DataStore, Retrofit 2, OkHttp 4, Socket.IO Client, CameraX, Coil, AndroidKeyStore (AES-256-GCM), R8 |
| **Backend & APIs** | Node.js, Express, Socket.IO, Multer, Helmet, Python, FastAPI, SQLAlchemy 2, Alembic, Django, PHP 8.2 (PSR-4), Laravel 12, Java, JWT, RBAC, Rate Limiting, Webhooks |
| **Frontend & SDKs** | Tailwind CSS, JavaScript ES6+ / ES Modules, React.js, Angular, Jinja2, Blade, HTML5, CSS3, PWA Service Workers (Web Push), ZXing PDF417, OCR MRZ |
| **Bases de Datos & Datos** | MySQL 8 (ACID, `FOR UPDATE`, `LONGBLOB`), SQLite / Room, MongoDB (`$jsonSchema`, Aggregation Pipelines), SQL Server, Pandas, NumPy, Matplotlib, Seaborn, Plotly |
| **DevOps, Seguridad & QA** | Docker & Docker Compose, GitHub Actions CI/CD, JUnit 4, Compose UI Tests, Pytest, PHPUnit 11, Node E2E & Concurrencia, Magic Bytes/`finfo`, SHA-256 Audit, OpenAPI/Swagger |

---

## 🎓 Formación y Certificaciones

- **Servicio Nacional de Aprendizaje (SENA):** Tecnología en Análisis y Desarrollo de Software (ADSO) *(Cursando)*.
- **Cursos Complementarios:**
  - *Variables y Estructuras de Control en la Programación Orientada a Objetos: Java* (SENA).
  - *Conceptualización del Lenguaje de Programación C++* (SENA).
- **Institución Educativa Esteban Ochoa:** Bachiller Técnico en Operación de Eventos (2024).
- **SENA:** Técnico en Operación de Eventos (2024).

---

## 💻 Funcionalidades del CV Web (`index.html` + `proyectos/*.html`)

- **Tarjetas limpias en la portada (`index.html`)** con cuadrícula uniforme de 3×2; cada tarjeta dirige al panel dedicado de ese proyecto.
- **Un panel independiente por proyecto (`proyectos/`)**: `ctma-cursos.html`, `prestamolab.html`, `meditrack.html`, `sga.html`, `yeb.html` y `cedula.html`.
- **Galerías con capturas reales (`assets/screenshots/`)** en marcos de smartphone (Android) y ventana de navegador (Web), con visor ampliable (*lightbox*) y navegación por teclado.
- **Generador de CV en PDF (`jsPDF`)** sincronizado con los 6 proyectos y enlaces clicables a GitHub.
- **Terminal interactiva** (`help`, `mobile`, `proyectos`, `skills`, `seguridad`, `devops`, `contacto`).
- **Tema Claro / Oscuro** automático, conmutable y sincronizado entre la portada y todos los paneles de proyectos + **métricas en tiempo real** desde la API de GitHub.

Para abrirlo localmente:
```bash
# Abrir directamente en el navegador:
start index.html

# O servir con un servidor local ligero:
npx serve .
```

---

<p align="center">
  <sub>© 2026 Juan M. Cardona · Desarrollador Full Stack & Mobile (Android)</sub>
</p>
