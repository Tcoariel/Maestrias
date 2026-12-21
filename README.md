# Plataforma Institucional de Cursos Preparatorios de Maestría

Aplicación web para gestionar el ciclo completo de los cursos preparatorios: registro e inscripción de postulantes, cursos y actividades ponderadas, evidencias privadas, seguimiento de tutores, alertas de vencimiento, clasificación automática de riesgo, reportes PDF/Excel y auditoría.

**Stack:** Next.js 15 (App Router) · React 19 · TypeScript · Tailwind CSS · componentes estilo shadcn/ui (Radix) · Lucide · Recharts · Zod · Supabase (PostgreSQL, Auth, Storage, RLS) · PDFKit · ExcelJS · Nodemailer/Resend.

| Documento | Contenido |
|---|---|
| [docs/ARQUITECTURA.md](docs/ARQUITECTURA.md) | Capas, decisiones técnicas, modelo de seguridad, automatizaciones |
| [docs/MODELO-DATOS.md](docs/MODELO-DATOS.md) | Tablas, diagrama entidad-relación, cálculo de avance y riesgo |
| [docs/ROLES.md](docs/ROLES.md) | Matriz de permisos por rol |
| [docs/API.md](docs/API.md) | Endpoints REST |
| [docs/PRUEBAS.md](docs/PRUEBAS.md) | Pruebas ejecutadas y resultados |

---

## 1. Puesta en marcha (≈ 15 minutos)

### Requisitos
- Node.js 20 o superior
- Una cuenta gratuita de [Supabase](https://supabase.com) (plan Free es suficiente)

### Paso 1 · Crear el proyecto en Supabase
1. Crea un proyecto nuevo en Supabase.
2. Ve a **SQL Editor → New query**, pega el contenido completo de `supabase/setup.sql` y ejecútalo.
   (Alternativa con CLI: `supabase link --project-ref <ref>` y `supabase db push`, que aplica `supabase/migrations/`.)
3. En **Authentication → Providers → Email** puedes desactivar *Confirm email* para pruebas locales (si lo dejas activo, los postulantes que se registren deben confirmar su correo).
4. En **Project Settings → API** copia la URL, la `anon key` y la `service_role key`.

### Paso 2 · Configurar variables de entorno
```bash
cp .env.example .env.local
# Edita .env.local con los valores de tu proyecto
```

### Paso 3 · Instalar y cargar datos de demostración
```bash
npm install
npm run seed:users        # crea 27 usuarios de prueba en Supabase Auth
# Supabase → SQL Editor: pega y ejecuta supabase/seed.sql   (programas, cursos, inscripciones, evidencias…)
npm run seed:files        # sube PDFs de muestra para que las evidencias de demo se puedan descargar
```

### Paso 4 · Ejecutar
```bash
npm run dev               # http://localhost:3000
# o en modo producción
npm run build && npm start
```

---

## 2. Usuarios de prueba

Contraseña de todos: **`Demo2026!`** (configurable con `SEED_PASSWORD`). Son credenciales ficticias solo para demostración.

| Rol | Correo |
|---|---|
| Administrador | `admin@demo.edu.ec` |
| Coordinador (MBA y Educación) | `coordinacion.adm@demo.edu.ec` |
| Coordinador (Ciencia de Datos) | `coordinacion.tec@demo.edu.ec` |
| Tutor | `tutor.ramirez@demo.edu.ec`, `tutor.cevallos@demo.edu.ec`, `tutor.mena@demo.edu.ec`, `tutor.salazar@demo.edu.ec` |
| Postulante | `postulante01@demo.edu.ec` … `postulante20@demo.edu.ec` |

Datos incluidos: 3 programas, 3 convocatorias abiertas, 6 cursos, 24 actividades (con proyectos integradores), 20 inscripciones, ~80 evidencias en los 4 estados, ~39 seguimientos, notificaciones y los tres niveles de riesgo. Las fechas son relativas al día de carga, así que las alertas y riesgos siempre tienen sentido en la demo.

Sugerencias para la demostración:
- `postulante01` → riesgo bajo · `postulante02` → riesgo medio (evidencia rechazada) · `postulante04` → riesgo alto (actividades vencidas y sin respuesta).
- `tutor.ramirez` solo ve a sus 4 postulantes asignados (RLS).

---

## 3. Variables de entorno

| Variable | Obligatoria | Uso |
|---|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | Sí | URL del proyecto Supabase |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Sí | Clave pública (todas las consultas de usuario pasan por RLS) |
| `SUPABASE_SERVICE_ROLE_KEY` | Recomendada | Solo servidor: alta de usuarios desde el panel admin, cron y envío de correos. **Nunca** exponerla al navegador |
| `NEXT_PUBLIC_APP_URL` | Sí | URL pública (enlaces en correos) |
| `CRON_SECRET` | Para alertas | Protege `/api/cron/*` (`Authorization: Bearer <CRON_SECRET>`) |
| `RESEND_API_KEY` | Opcional | Envío de correo vía Resend |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS` | Opcional | Envío vía SMTP (alternativa a Resend) |
| `EMAIL_FROM` | Opcional | Remitente de los correos |
| `SEED_PASSWORD` | Opcional | Contraseña de los usuarios de demo |

---

## 4. Funcionalidades que requieren configuración externa

| Funcionalidad | Qué hace sin configurar | Cómo activarla |
|---|---|---|
| **Correo electrónico** | Las notificaciones internas funcionan; cada correo queda registrado en `notification_logs` como `skipped` | Define `RESEND_API_KEY` **o** las variables `SMTP_*`. Se ve el estado en *Configuración → Integraciones* |
| **Alertas programadas (cron)** | Se pueden ejecutar manualmente desde *Dashboard → Recalcular riesgos y alertas* | En Vercel, `vercel.json` ya programa `/api/cron/alerts` a diario (12:00 UTC = 07:00 Ecuador). En otro servidor: `curl -H "Authorization: Bearer $CRON_SECRET" https://tu-app/api/cron/alerts` desde cron |
| **Alta de usuarios desde el panel** | Responde 503 con mensaje claro | Define `SUPABASE_SERVICE_ROLE_KEY` |

---

## 5. Rutas de la aplicación

**Personal (admin, coordinador, tutor):** `/dashboard`, `/programas`, `/convocatorias`, `/cursos`, `/cursos/[id]`, `/postulantes`, `/postulantes/[id]`, `/evidencias`, `/seguimientos`, `/seguimientos/[id]`, `/alertas`, `/reportes`, `/usuarios`, `/auditoria`, `/configuracion`

**Postulante:** `/portal` (mi progreso), `/portal/cursos`, `/portal/actividades`, `/portal/evidencias`, `/portal/inscripcion`

**Comunes:** `/login`, `/register`, `/mi-perfil`, `/notificaciones`

La navegación lateral se adapta al rol y cada página verifica el rol en el servidor; además la base de datos aplica RLS.

---

## 6. Scripts

| Comando | Descripción |
|---|---|
| `npm run dev` / `build` / `start` | Desarrollo, compilación y producción |
| `npm run typecheck` | Verificación de tipos TypeScript |
| `npm test` | Pruebas unitarias (Vitest) y generación de reportes de prueba |
| `npm run db:test` | Aplica migraciones + seed en un PostgreSQL local y ejecuta 31 pruebas de seguridad y lógica |
| `npm run db:bundle` | Regenera `supabase/setup.sql` a partir de las migraciones |
| `npm run seed:users` / `seed:files` | Datos de demostración en Supabase |

Para `db:test` necesitas PostgreSQL 15+ local: `PGHOST=localhost PGUSER=postgres npm run db:test` (simula `auth` y `storage` de Supabase con `tests/sql/00_supabase_stub.sql`).

## 7. Estructura

```
src/
  app/(auth)/            login, registro
  app/(app)/             páginas autenticadas (personal y portal del postulante)
  app/api/               Route Handlers (backend)
  components/ui|layout|forms|charts|evidences|followups|portal
  lib/                   auth, validación (Zod), servicios, reportes, utilidades
  middleware.ts          sesión y protección de rutas
supabase/
  migrations/            esquema, lógica (funciones/triggers), RLS, storage
  setup.sql              migraciones unidas (para el SQL Editor)
  seed.sql, seed-users.json
scripts/                 carga de datos y pruebas de BD
tests/                   pruebas SQL y unitarias
docs/                    documentación técnica
```
