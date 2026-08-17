# FWD Marketplace

Marketplace de doble cara que conecta empresas con equipos de estudiantes para el desarrollo de proyectos reales. Las empresas publican una necesidad, los estudiantes postulan con su portafolio, y la plataforma acompaña el ciclo completo: negociación por chat, entregables, evaluación mutua y bolsa de empleo derivada de la relación.

El reto de producto es el propio de un marketplace: dos audiencias con incentivos distintos, cada una inútil sin la otra. La arquitectura se organiza alrededor de esa dualidad — perfiles, permisos, vistas y flujos se bifurcan según el lado del mercado, sobre un modelo de datos de **40 entidades** que sostiene proyectos, vacantes, currículums, evaluaciones, mensajería, moderación y auditoría.

---

## Stack Tecnológico

Aplicación full-stack en un único repositorio Next.js: el mismo proyecto sirve la interfaz y expone la capa REST, sin backend separado.

| Capa | Tecnología |
|---|---|
| Framework | Next.js 15 (App Router) + React 19 |
| Lenguaje | TypeScript 5 |
| Estilos | Tailwind CSS 4 + shadcn/ui + Radix UI |
| Animación | Framer Motion, GSAP, Lenis (scroll suave) |
| Internacionalización | next-intl (español / inglés) |
| Base de datos | PostgreSQL 17 (Supabase) |
| ORM | Prisma 6 |
| Autenticación | Supabase Auth con `@supabase/ssr` (cookies) + NextAuth v5 |
| Almacenamiento | Cloudinary |
| Correo | Nodemailer (SMTP) |
| Gráficos | Recharts |
| IA | Google Gemini (`@google/genai`) |
| Validación | Zod |
| Calidad | ESLint + Husky + lint-staged + commitlint |
| Despliegue | Vercel |

---

## Arquitectura

### Separación estricta de capas

El acceso a datos está confinado al servidor. El navegador nunca consulta PostgreSQL: llama a `/api/...`, y de ahí en adelante el flujo atraviesa tres capas con responsabilidades acotadas.

```
Cliente (React)
   │  fetch /api/...
   ▼
Route Handler ── valida entrada (Zod) y resuelve la respuesta HTTP
   ▼
Service ─────── lógica de negocio, orquestación, reglas de dominio
   ▼
Repository ──── única capa que habla con Prisma
   ▼
PostgreSQL (Supabase)
```

El beneficio concreto: una regla de negocio se cambia en un solo lugar, y ninguna consulta se dispersa por los componentes de UI.

### División de responsabilidades entre Supabase y Prisma

Ambas herramientas pueden leer la misma base de datos, y usarlas indistintamente produce dos fuentes de verdad que se desincronizan. Aquí el reparto es explícito y no se cruza:

- **Supabase → únicamente autenticación.** Sesión, registro, OAuth y refresco de cookies.
- **Prisma → únicamente datos.** Todas las consultas de dominio, con tipado generado desde el esquema.

### Sesión en cookies refrescadas por middleware

`src/middleware.ts` intercepta cada petición y refresca la cookie de sesión de Supabase. En el servidor la identidad se obtiene con `getUser()`, sin manejar *bearer tokens* manualmente. El resultado es que un Server Component conoce al usuario sin ningún trabajo adicional del desarrollador.

---

## Funcionalidades Principales

### Para empresas

- **Publicación de proyectos** con categoría de negocio, tecnologías requeridas y documentación adjunta.
- **Revisión de postulaciones** con acceso al portafolio y al currículum del estudiante.
- **Cotizaciones** y negociación directa por chat.
- **Seguimiento de entregables** y evaluación del equipo al cierre.
- **Vacantes de empleo** dirigidas a la comunidad estudiantil.

### Para estudiantes

- **Perfil profesional** con habilidades tipificadas y portafolio de proyectos.
- **Currículum** con control de accesos: registro de qué empresa lo consultó y cuándo.
- **Postulación a proyectos y vacantes** con seguimiento de estado.
- **Evaluaciones recibidas** que consolidan reputación verificable dentro de la plataforma.

### Transversales

- **Mensajería** con solicitudes de contacto previas, para que el chat no sea un canal abierto de spam.
- **Notificaciones** de eventos relevantes del ciclo.
- **Asistente de IA** (Gemini) para redacción y estructuración de briefs de proyecto.
- **Noticias de la comunidad** con votos y comentarios.
- **Interfaz bilingüe** (español / inglés) mediante enrutamiento por *locale*.
- **Panel administrativo**: moderación, reportes, suspensiones, invitaciones de personal, métricas de marketing y registro de auditoría.

---

## Desafíos Técnicos Resueltos

### Elección del pooler de conexiones correcto

Supabase expone tres modos de conexión y elegir mal produce errores cuyo mensaje no señala la causa real. El host directo (`db.<ref>.supabase.co`) resuelve solo por IPv6 en el plan gratuito, de modo que en una red IPv4 falla con un genérico *Can't reach database server*.

La configuración distingue dos cadenas con propósitos distintos:

| Variable | Modo | Puerto | Uso |
|---|---|---|---|
| `DATABASE_URL` | Pooler Transaction | 6543 | Tiempo de ejecución de la aplicación |
| `DIRECT_URL` | Pooler Session | 5432 | `prisma migrate` y `prisma db pull` |

Las migraciones necesitan sentencias preparadas y conexiones persistentes que el modo Transaction no conserva entre consultas; el runtime *serverless*, en cambio, necesita exactamente lo contrario para no agotar el límite de conexiones.

**Detalle que cuesta horas de depuración:** el prefijo `aws-N` del host del pooler varía por proyecto (`aws-0`, `aws-1`, `aws-2`...), pero la documentación oficial siempre ejemplifica con `aws-0`. Copiarla literalmente produce `FATAL: tenant or user not found`, un mensaje que sugiere credenciales incorrectas cuando el problema es el host. La cadena debe copiarse del panel de Supabase.

### Bloqueo de scroll en modales bajo Next.js

El patrón habitual de fijar `overflow: hidden` en `<body>` no funciona aquí: en Next.js el elemento con scroll es `<html>`, no `<body>`, de modo que el fondo sigue desplazándose detrás del modal. La solución aplicada combina `overflow: hidden` en ambos elementos con `position: fixed` y un desplazamiento negativo equivalente al scroll actual, restaurando la posición al cerrar. Es la misma técnica que emplean Radix UI y react-modal.

Complementariamente, el contenedor interno necesita `min-h-0` —sin él un contenedor flex no encoge y el scroll interno nunca se activa— y `overscroll-contain`, que impide que el desplazamiento se propague al fondo al alcanzar el límite.

### Diagnóstico de errores de caché en desarrollo

Modificar un componente compartido —el navbar global, un layout raíz, un provider— hace que webpack regenere los *hashes* de los chunks mientras el navegador conserva el HTML anterior, que apunta a los antiguos. El síntoma es un `ChunkLoadError` que aparenta un fallo de código y desvía la investigación hacia el lugar equivocado. Documentado el patrón, la corrección es mecánica: limpiar `.next` y forzar recarga sin caché.

### Calidad automatizada en el flujo de commits

Husky y commitlint validan cada commit: `pre-commit` ejecuta ESLint con corrección automática sobre los archivos preparados vía lint-staged, y `commit-msg` verifica el mensaje contra Conventional Commits. Un mensaje mal formado se rechaza en el momento, no en la revisión. Es un ejemplo de trasladar la disciplina del acuerdo verbal a la herramienta.

### Control de acceso al currículum

El currículum es información sensible del estudiante. En lugar de exponerlo como recurso público, cada consulta queda registrada en `cv_accesos`, de modo que el estudiante puede saber qué empresa vio su información y en qué momento.

---

## Instalación y Ejecución Local

<details>
<summary>Haz clic aquí para ver la guía paso a paso</summary>

### 1. Prerrequisitos

- Node.js 20 o superior
- Un proyecto en [Supabase](https://supabase.com) (PostgreSQL + Auth)
- Cuenta de [Cloudinary](https://cloudinary.com) para el almacenamiento de imágenes
- Credenciales SMTP para el correo transaccional

### 2. Clonar e instalar

```bash
git clone https://github.com/<tu-usuario>/fwd-marketplace.git
cd fwd-marketplace
npm install     # ejecuta `prisma generate` automáticamente vía postinstall
```

### 3. Variables de entorno

Crear un archivo `.env` en la raíz. Los nombres están en [`.env.example`](.env.example):

```env
# Supabase
NEXT_PUBLIC_SUPABASE_URL=https://<project-ref>.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SECRET_KEY=                 # service_role: solo servidor, NUNCA al cliente

# Prisma (PostgreSQL en Supabase)
DATABASE_URL=postgresql://postgres.<ref>:<password>@aws-N-<region>.pooler.supabase.com:6543/postgres?pgbouncer=true
DIRECT_URL=postgresql://postgres.<ref>:<password>@aws-N-<region>.pooler.supabase.com:5432/postgres

# Correo
EMAIL_USER=
EMAIL_PASS=
EMAIL_FROM=

# Cloudinary
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=

# IA
GOOGLE_GENERATIVE_AI_API_KEY=

# OAuth
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
GITHUB_CLIENT_ID=
GITHUB_CLIENT_SECRET=
```

> Copiar las cadenas de conexión desde el botón **Connect** del panel de Supabase, no desde la documentación: el prefijo `aws-N` del host varía por proyecto.

### 4. Sincronizar Prisma

```bash
npx prisma db pull      # trae el esquema actual de la base a prisma/schema.prisma
npx prisma generate     # genera el cliente tipado
```

Guía detallada: [docs/configuracion-backend.md](docs/configuracion-backend.md).

### 5. Arrancar

```bash
npm run dev     # http://localhost:3000 (redirige a /es por i18n)
```

</details>

---

## Scripts Disponibles

| Comando | Descripción |
|---|---|
| `npm run dev` | Servidor de desarrollo en `:3000` |
| `npm run build` | Build de producción |
| `npm run start` | Sirve el build de producción |
| `npm run lint` | ESLint sobre todo el repositorio |
| `npm run prisma:generate` | Regenera el cliente Prisma |
| `npm run prisma:migrate` | Crea y aplica una migración (desarrollo) |
| `npm run prisma:deploy` | Aplica migraciones pendientes (producción / CI) |
| `npm run prisma:studio` | Abre Prisma Studio en `:5555` |

---

## Estructura del Proyecto

<details>
<summary>Haz clic aquí para desplegar la arquitectura de carpetas</summary>

```text
fwd-marketplace/
├── prisma/
│   ├── schema.prisma           # 40 modelos de dominio
│   └── sql/                    # Migraciones SQL complementarias
├── src/
│   ├── app/
│   │   ├── [locale]/           # Rutas internacionalizadas (es / en)
│   │   │   └── (public)/       # Rutas públicas: landing, login, registro
│   │   └── api/                # Route Handlers (capa REST)
│   ├── components/             # UI compartida (estilo shadcn)
│   ├── server/                 # Lógica de servidor
│   │   ├── auth/               # Sesión y control de acceso
│   │   ├── http/               # Utilidades de respuesta HTTP
│   │   ├── ia/                 # Integración con Gemini
│   │   ├── repositories/       # Única capa que consulta Prisma
│   │   ├── services/           # Reglas de negocio
│   │   ├── storage/            # Cloudinary
│   │   └── validation/         # Esquemas Zod
│   ├── lib/
│   │   ├── db.ts               # Singleton de PrismaClient
│   │   └── supabase/           # Clientes de Supabase (browser, server, middleware)
│   ├── i18n/                   # Configuración de next-intl
│   ├── middleware.ts           # Refresca la cookie de sesión en cada petición
│   └── types/                  # Tipos compartidos
├── messages/                   # Textos por idioma
├── docs/                       # Documentación técnica
└── DESIGN-SYSTEM.md            # Sistema de diseño
```

</details>

---

## Convenciones del Proyecto

| Regla | Motivo |
|---|---|
| La base de datos solo se toca desde `src/server/` o `src/app/api/` | Evita filtrar credenciales y consultas al navegador |
| Supabase para autenticación, Prisma para datos | Una única fuente de verdad por responsabilidad |
| Patrón `repository → service → route handler` | Cambios de negocio localizados en una sola capa |
| Sin `alert()` / `confirm()` nativos | Se usa un helper de SweetAlert2 tematizado y accesible |
| Iconografía con `lucide-react`, sin emojis en la interfaz | Coherencia visual y aspecto profesional |
| `npm run build` debe pasar antes de integrar | Impide que un fallo de tipos llegue a la rama principal |

---

## Estado del Proyecto

### Implementado

- Esquema de 40 modelos sincronizado con PostgreSQL
- Autenticación con Supabase (correo y OAuth) y refresco de sesión por middleware
- Interfaz bilingüe con next-intl
- Capa de servicios y repositorios sobre Prisma
- Panel administrativo con moderación y auditoría

### Pendiente

- **Políticas RLS** en las tablas de `public.*`: hoy tienen *Row Level Security* habilitado sin políticas definidas, por lo que cualquier consulta desde el cliente con la `anon key` devuelve vacío. Como todo el acceso a datos pasa hoy por el servidor con credenciales privilegiadas, el funcionamiento no se ve afectado; escribirlas requiere definir previamente la lógica de acceso por entidad.
