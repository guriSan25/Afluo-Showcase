<p align="center">
  <img src="./assets/alvuo-hero-banner.svg" alt="Alvuo" width="100%" />
</p>

# Alvuo · Showcase de Producto y Arquitectura

Repositorio público de presentación de **Alvuo**, plataforma Full Stack de gestión, captura inteligente y análisis de gastos personales y colaborativos.

> **Código fuente privado:** El monorepo con el código fuente completo (`apps/api`, `apps/web`, `apps/admin`, `apps/mobile` y `packages/*`) se mantiene en un repositorio privado para proteger la propiedad intelectual del proyecto. El acceso está disponible bajo solicitud para revisiones técnicas, evaluaciones académicas o procesos de reclutamiento.

<p align="center">
  <a href="https://grimaldi-portfolio-v2-production.up.railway.app/es/projects/alvuo">
    <img src="https://img.shields.io/badge/CASO_DE_ESTUDIO_EN_PORTAFOLIO-1C2B5A?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Caso de estudio" />
  </a>
  <a href="https://invideo.io/@grimaldi-df3a4c3f/afluo-video-de-lanzamiento/notebook/seq-11.1">
    <img src="https://img.shields.io/badge/VER_VIDEO_DEMO_1080P-2D68E3?style=for-the-badge&logo=youtube&logoColor=white" alt="Video Demo 1080p" />
  </a>
  <a href="https://www.linkedin.com/in/grimaldisolanot/">
    <img src="https://img.shields.io/badge/LINKEDIN-03203D?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="mailto:solanogrimaldi09@gmail.com">
    <img src="https://img.shields.io/badge/SOLICITAR_ACCESO_AL_CODIGO-66A7F4?style=for-the-badge&logo=gmail&logoColor=0B1430" alt="Solicitar acceso" />
  </a>
</p>

---

## Tabla de Contenidos

1. [Video Demostrativo (1080p)](#video-demostrativo-1080p)
2. [Resumen del Ecosistema](#resumen-del-ecosistema)
3. [Galería Real del Producto](#galería-real-del-producto)
4. [Arquitectura General](#arquitectura-general)
5. [Flujos Técnicos Clave](#flujos-técnicos-clave)
6. [Stack Tecnológico](#stack-tecnológico)
7. [Seguridad, Privacidad y Calidad](#seguridad-privacidad-y-calidad)
8. [Autora y Contacto](#autora-y-contacto)

---

## Video Demostrativo (1080p)

Recorrido animado de **50 segundos (1920x1080, 30 fps)** por la Landing Web en Next.js, la aplicación Android real, el escáner de facturas con Gemini IA, los tableros compartidos en 4 etapas, los reportes contables con gráficas, el Backoffice Administrativo y el checkout de suscripciones con ONVO Pay.

<p align="center">
  <a href="./assets/alvuo-launch-demo-1080p.mp4" title="Ver o descargar video demo de Alvuo (1080p MP4)">
    <img src="./assets/alvuo-video-poster.png" alt="Video demostrativo de Alvuo 1080p" width="100%" />
  </a>
</p>

- **Ver online en invideo (16:9 · LinkedIn y Web):** [Abrir video de lanzamiento (1080p)](https://invideo.io/@grimaldi-df3a4c3f/afluo-video-de-lanzamiento/notebook/seq-11.1)
- **Ver online en invideo (9:16 · TikTok y Reels):** [Abrir versión vertical (1080x1920)](https://invideo.io/@grimaldi-df3a4c3f/afluo-video-de-lanzamiento/notebook/seq-12.1)
- **Descargar MP4 16:9 (1080p):** [`assets/alvuo-launch-demo-1080p.mp4`](./assets/alvuo-launch-demo-1080p.mp4)
- **Descargar MP4 9:16 (TikTok/Reels):** [`assets/alvuo-tiktok-reels-9x16.mp4`](./assets/alvuo-tiktok-reels-9x16.mp4)

### Acceso rápido por código QR

Escanea desde cualquier teléfono para abrir directamente el caso de estudio interactivo en el portafolio:

<p align="center">
  <a href="https://grimaldi-portfolio-v2-production.up.railway.app/es/projects/alvuo" title="Abrir caso de estudio de Alvuo">
    <img src="./assets/alvuo-qr-portfolio.svg" alt="Código QR hacia el caso de estudio de Alvuo" width="210" />
  </a>
</p>

---

## Resumen del Ecosistema

Alvuo está estructurado internamente como un **monorepo en TypeScript** compuesto por **4 aplicaciones desacopladas** y **5 paquetes compartidos** (`contracts`, `database`, `designTokens`, `uiWeb` y `config`):

| Superficie | Tecnología | Responsabilidad principal |
| :--- | :--- | :--- |
| **App Móvil Android** | React Native + Expo Router | Inicio y resumen en CRC/USD, Google Sign-In, escáner IA de recibos/PDFs, bóveda de facturas (Lista y Galería), metas de ahorro con comprobantes y retiros, tableros compartidos y exportación contable. |
| **Web Pública** | Next.js 15 + Tailwind CSS v4 | Sitio de producto con modo claro/oscuro, mockups sincronizados con la app real, descarga verificada de APK (SHA-256), catálogo de planes con checkout ONVO Pay, reseñas moderadas y soporte. |
| **Backoffice Admin** | Next.js 15 + Tailwind CSS v4 | Panel operativo con acceso 2FA, dashboard ejecutivo, mapa de calor horario de gasto, monitor de consumo y latencia de IA, gestión de usuarios con RBAC, soporte, reseñas y auditoría inmutable. |
| **API Backend** | Fastify v5 + Prisma + PostgreSQL 16 | API REST v1 modular (12 dominios), validación estricta con Zod, OCR con Google Gemini API, deduplicación SHA-256, enlaces firmados HMAC, reportes Excel/PDF/SVG y webhooks ONVO Pay. |

---

## Galería Real del Producto

### 1. Web Pública (Next.js 15 · Modo Claro y Oscuro)

| Hero y Mockup Vivo | Flujo en 3 Pasos | Planes y ONVO Pay |
| :---: | :---: | :---: |
| <img src="./assets/alvuo-hero.png" alt="Landing Hero Alvuo" width="100%" /> | <img src="./assets/alvuo-how-it-works.png" alt="Cómo funciona Alvuo" width="100%" /> | <img src="./assets/alvuo-plans.png" alt="Planes Alvuo ONVO Pay" width="100%" /> |

### 2. Aplicación Móvil Android (React Native + Expo)

| Inicio y Metas | Captura IA y Auto Pay | Tableros Compartidos | Reportes Contables |
| :---: | :---: | :---: | :---: |
| <img src="./assets/alvuo-mobile-home.jpg" alt="Inicio y Metas" width="210" /> | <img src="./assets/alvuo-mobile-capture.jpg" alt="Captura Inteligente" width="210" /> | <img src="./assets/alvuo-mobile-boards.jpg" alt="Tableros Compartidos" width="210" /> | <img src="./assets/alvuo-mobile-reports.jpg" alt="Reportes y Anillos" width="210" /> |

### 3. Backoffice Administrativo y Pagos en Costa Rica

| Monitor IA, Latencia y Mapa de Calor | Checkout de Suscripciones ONVO Pay |
| :---: | :---: |
| <img src="./assets/alvuo-admin-monitor.jpg" alt="Backoffice Admin Alvuo" width="100%" /> | <img src="./assets/alvuo-onvo-checkout.png" alt="Checkout ONVO Pay" width="100%" /> |

---

## Arquitectura General

<p align="center">
  <img src="./assets/alvuo-ecosystem-overview.svg" alt="Arquitectura del Ecosistema Alvuo" width="100%" />
</p>

```mermaid
flowchart LR
    M["App Móvil (Expo / Android)"] --> API["Fastify API v5 (:4000)"]
    W["Web Pública (Next.js 15)"] --> API
    A["Backoffice Admin (Next.js 15)"] --> API

    API --> PG[("PostgreSQL 16")]
    API --> RD[("Redis 7")]
    API --> ST[("Storage Privado / S3")]
    API --> MP["SMTP Transaccional"]
    API --> GM["Google Gemini API"]
    API --> ON["ONVO Pay API (CR)"]
```

---

## Flujos Técnicos Clave

### Captura Inteligente de Facturas y Deduplicación SHA-256

```mermaid
sequenceDiagram
    participant U as Usuario (Android)
    participant API as Fastify API
    participant ST as Storage Privado
    participant AI as Gemini API
    participant DB as PostgreSQL 16

    U->>API: Envía foto o PDF de factura
    API->>API: Valida magic bytes y calcula huella SHA-256
    API->>DB: Verifica deduplicación por hash
    API->>ST: Guarda comprobante fuera de rutas públicas
    API->>AI: Extrae comercio, ítems, fecha y total estructurado
    AI-->>API: JSON validado + métricas de tokens y latencia
    API-->>U: Borrador editable para confirmación en 1 toque
```

### Liquidación de Tableros Compartidos en 4 Etapas

```mermaid
stateDiagram-v2
    [*] --> PorRevisar: Gasto registrado en tablero
    PorRevisar --> Aprobado: Miembros aprueban división
    Aprobado --> PorLiquidar: Cálculo de deuda neta simplificada
    PorLiquidar --> Liquidado: Pago confirmado con comprobante
    Liquidado --> [*]
```

---

## Stack Tecnológico

- **Lenguaje:** TypeScript estricto de extremo a extremo.
- **Móvil:** React Native, Expo Router, React Native SVG, Expo Image Picker, Expo Document Picker y Google Sign-In.
- **Web y Admin:** Next.js 15 (App Router), React 19, Tailwind CSS v4 y Framer Motion.
- **Backend y Datos:** Fastify v5, Prisma ORM, PostgreSQL 16, Redis 7, Zod y almacenamiento privado con enlaces firmados HMAC.
- **Inteligencia Artificial:** Google Gemini API para extracción estructurada de facturas (impresas, PDF y notas a mano) y asistente financiero contextual.
- **Pagos Locales:** ONVO Pay (Costa Rica) con sesiones de checkout, webhooks firmados y reconciliación automática de suscripciones.
- **Reportes:** Exportación contable a Excel (`.xlsx`), PDF corporativo con gráficas vectoriales (dona, barras semanales y franjas horarias) e imagen ejecutiva SVG.
- **Calidad y Contenedores:** Vitest (pruebas de integración en backend), verificación de tipos en monorepo y Docker Compose.

---

## Seguridad, Privacidad y Calidad

- **Cumplimiento legal:** Diseñado conforme a la **Ley N.º 8968 de Costa Rica** y principios **GDPR**, incluyendo consentimientos granulares y derechos **ARCO** (exportación y eliminación/anonimización de cuenta).
- **Seguridad administrativa:** Acceso 2FA en Backoffice, control de acceso basado en roles (**RBAC**) y bitácora inmutable de auditoría (`audit_logs`).
- **Archivos privados:** Comprobantes y reportes almacenados fuera de acceso público, entregados únicamente mediante enlaces temporales firmados.
- **Verificación técnica:** 0 errores de TypeScript en las 4 aplicaciones y pruebas de integración automatizadas en API.

---

## Autora y Contacto

**Grimaldi Lucia Solano Tijerino**  
Estudiante de último año de Informática Empresarial, Universidad de Costa Rica (Heredia, Costa Rica).

- **Portafolio (Caso de Estudio):** [grimaldi-portfolio-v2-production.up.railway.app/es/projects/alvuo](https://grimaldi-portfolio-v2-production.up.railway.app/es/projects/alvuo)
- **LinkedIn:** [linkedin.com/in/grimaldisolanot](https://www.linkedin.com/in/grimaldisolanot/)
- **GitHub:** [@guriSan25](https://github.com/guriSan25)
- **Correo:** solanogrimaldi09@gmail.com

---

*© 2026 Grimaldi Lucia Solano Tijerino. Todos los derechos reservados. Consulta el archivo [`LICENSE`](./LICENSE).*
