# LTI - Applicant Tracking System (MVP)

## 1. Descripción del Producto

### El Problema

Los equipos de RRHH y hiring managers enfrentan tres problemas principales con los ATS actuales:

1. **Complejidad innecesaria**: Sistemas legacy con interfaces de los años 2000 que requieren días de capacitación
2. **Colaboración fragmentada**: El feedback sobre candidatos se pierde entre emails, Slack y hojas de cálculo
3. **Setup eterno**: Semanas de configuración antes de poder publicar la primera oferta

### Nuestra Solución

**LTI** es un ATS moderno que prioriza simplicidad y colaboración:

- **Interfaz limpia** estilo Notion/Linear - sin curva de aprendizaje
- **Colaboración integrada** - comentarios y feedback sin salir de la app
- **Setup en 10 minutos** - de registro a primera oferta publicada

### Propuesta de Valor Única

> "El ATS que tu equipo realmente va a usar"

No competimos en features. Competimos en adopción. Un ATS que nadie usa no sirve.

### Ventajas Competitivas MVP

| Nosotros | Competencia (Greenhouse, Lever) |
|----------|--------------------------------|
| Gratis hasta 5 jobs activos | $6,000+/año mínimo |
| Setup en 10 minutos | Setup en 2-4 semanas |
| UX moderna (2024) | UX legacy (2015) |
| Colaboración nativa | Add-ons o integraciones |

## 2. Funciones Principales (MVP)

### Alcance del MVP

Solo 5 funciones core. Si no es crítico para conseguir el primer cliente pagando, no entra.

| Función | Qué Incluye | Qué NO Incluye |
|---------|-------------|----------------|
| **Gestión de Jobs** | Crear, editar, publicar en career page | Multi-channel posting, IA |
| **Career Page** | Página pública con jobs activos | Personalización avanzada |
| **Pipeline Kanban** | Drag & drop, etapas configurables | Automatizaciones, bulk actions |
| **Calendario** | Agendar con Google Calendar | Scheduling automático |
| **Colaboración** | Comentarios, @menciones, notificaciones | Real-time sync, votación |

### 2.1 Gestión de Jobs

**Crear oferta de trabajo:**
- Título del puesto
- Descripción (editor markdown simple)
- Requisitos
- Ubicación (remoto/presencial/híbrido)
- Tipo de contrato (full-time, part-time, contract)
- Rango salarial (opcional, visible o no)

**Estados de un job:**
- Borrador → Publicado → Cerrado

**Acciones:**
- Duplicar job existente
- Archivar jobs cerrados

### 2.2 Career Page

Página pública automática en `empresa.lti-ats.com/jobs`:
- Lista de jobs activos
- Filtro por ubicación y tipo
- Formulario de aplicación integrado
- Branding básico (logo, colores primarios)

### 2.3 Recepción de Candidatos

**Formulario de aplicación:**
- Nombre, email, teléfono
- CV (upload PDF/Word)
- Carta de presentación (opcional)
- Campos custom (máximo 3)

**Al recibir aplicación:**
- Se crea candidato en el sistema
- Se parsea CV básico (nombre, email, teléfono)
- Aparece en columna "Nuevos" del pipeline
- Notificación al recruiter asignado

### 2.4 Pipeline Kanban

**Etapas por defecto:**
1. Nuevos
2. En Revisión
3. Entrevista Telefónica
4. Entrevista Presencial
5. Oferta
6. Contratado
7. Rechazado

**Funcionalidades:**
- Drag & drop entre columnas
- Personalizar etapas por job
- Ver candidato en modal sin salir del board
- Filtrar por fecha, fuente, etapa

### 2.5 Gestión de Entrevistas

**Agendar entrevista:**
1. Seleccionar candidato
2. Elegir entrevistador(es) del equipo
3. Proponer fecha/hora
4. Enviar invitación por email al candidato

**Integración Google Calendar:**
- Crear evento automáticamente
- Ver disponibilidad del entrevistador
- Link de videollamada (Google Meet)

### 2.6 Colaboración

**Comentarios en candidato:**
- Cualquier usuario puede comentar
- Mencionar a otros con @usuario
- Notificaciones por email y en-app

**Notas de entrevista:**
- Campo de texto libre post-entrevista
- Visible para todo el equipo de hiring

**Actividad:**
- Timeline de acciones (quién movió, quién comentó)
- Histórico completo del candidato

## 3. Lean Canvas

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           LEAN CANVAS - LTI MVP                             │
├─────────────────┬─────────────────┬─────────────────┬───────────────────────┤
│    PROBLEMA     │    SOLUCIÓN     │  PROPUESTA DE   │  VENTAJA COMPETITIVA  │
│                 │                 │  VALOR ÚNICA    │                       │
│ 1. ATS legacy   │ 1. Career page  │                 │ - UX moderna          │
│    complicados  │    + formulario │ "El ATS que tu  │   (difícil copiar)    │
│                 │                 │  equipo         │                       │
│ 2. Colaboración │ 2. Pipeline     │  realmente va   │ - Freemium real       │
│    fragmentada  │    kanban       │  a usar"        │   (red de usuarios)   │
│                 │                 │                 │                       │
│ 3. Setup largo  │ 3. Comentarios  │                 │ - Enfoque en SMB      │
│                 │    integrados   │                 │   (ignorado por       │
│                 │                 │                 │    incumbentes)       │
├─────────────────┼─────────────────┴─────────────────┼───────────────────────┤
│    MÉTRICAS     │         CANALES                   │  SEGMENTO CLIENTES    │
│                 │                                   │                       │
│ - 10 empresas   │ - Product Hunt launch             │ PRIMARIO:             │
│   en beta       │ - Content SEO (blog recruiting)   │ Startups y SMBs       │
│                 │ - LinkedIn orgánico               │ (10-200 empleados)    │
│ - 1 empresa     │ - Comunidades HR en Slack         │ con 2-20 hires/año    │
│   pagando       │                                   │                       │
│                 │                                   │ SECUNDARIO:           │
│ - NPS > 40      │                                   │ Equipos de hiring     │
│                 │                                   │ en empresas medianas  │
├─────────────────┼───────────────────────────────────┴───────────────────────┤
│ ESTRUCTURA DE   │                  FUENTES DE INGRESOS                      │
│ COSTOS          │                                                           │
│                 │  FREEMIUM:                                                │
│ - Infra cloud   │  - Gratis: hasta 5 jobs activos, 2 usuarios               │
│   ~$200/mes     │  - Pro: $49/mes - jobs ilimitados, 10 usuarios            │
│                 │  - Team: $149/mes - usuarios ilimitados, integraciones    │
│ - 3-4 devs      │                                                           │
│   (founders)    │  Meta: $10K MRR en 6 meses post-launch                    │
│                 │                                                           │
└─────────────────┴───────────────────────────────────────────────────────────┘
```

### Explicación del Canvas

**Problema validado:** Entrevistas con 15+ recruiters de startups confirmaron que los ATS actuales son "overkill" para sus necesidades y terminan usando hojas de cálculo.

**Segmento inicial:** Startups y SMBs que contratan 2-20 personas al año. Demasiado pequeños para Greenhouse, demasiado grandes para hojas de cálculo.

**Modelo freemium:** El free tier genera adopción y word-of-mouth. Conversión esperada del 5-10% a planes de pago.

**Métricas MVP:** No buscamos revenue masivo. Buscamos validar product-market fit con 10 empresas activas y 1 pagando.

## 4. Casos de Uso Principales

### 4.1 Caso de Uso: Publicar Oferta de Trabajo

**Actor principal:** Hiring Manager o Recruiter

**Flujo principal:**

```mermaid
sequenceDiagram
    actor HM as Hiring Manager
    participant LTI as LTI App
    participant CP as Career Page
    participant Email as Email Service

    HM->>LTI: Clic en "Nueva Oferta"
    LTI->>HM: Muestra formulario
    HM->>LTI: Completa título, descripción, requisitos
    HM->>LTI: Clic en "Publicar"
    LTI->>LTI: Guarda job como "Publicado"
    LTI->>CP: Actualiza career page
    LTI->>HM: Muestra confirmación + link público
    HM->>HM: Comparte link en LinkedIn/redes
```

**Postcondiciones:**
- Job visible en career page
- Link compartible disponible
- Job aparece en dashboard

---

### 4.2 Caso de Uso: Revisar y Mover Candidato en Pipeline

**Actor principal:** Recruiter

**Flujo principal:**

```mermaid
sequenceDiagram
    actor REC as Recruiter
    actor HM as Hiring Manager
    participant LTI as LTI App
    participant Email as Email Service

    REC->>LTI: Abre pipeline del job
    LTI->>REC: Muestra kanban con candidatos
    REC->>LTI: Clic en candidato "María García"
    LTI->>REC: Muestra modal con CV y datos
    REC->>LTI: Lee CV, escribe comentario
    Note over REC,LTI: "@carlos ¿qué opinas de<br/>su experiencia en Python?"
    LTI->>Email: Notifica a Carlos
    REC->>LTI: Arrastra candidato a "Entrevista"
    LTI->>LTI: Actualiza estado
    LTI->>REC: Muestra candidato en nueva columna
```

**Flujo alternativo - Rechazo:**

```mermaid
sequenceDiagram
    actor REC as Recruiter
    participant LTI as LTI App
    participant Email as Email Service

    REC->>LTI: Arrastra candidato a "Rechazado"
    LTI->>REC: Pregunta "¿Enviar email de rechazo?"
    REC->>LTI: Confirma
    LTI->>Email: Envía email plantilla al candidato
    LTI->>LTI: Mueve a columna "Rechazado"
```

---

### 4.3 Caso de Uso: Agendar Entrevista

**Actor principal:** Recruiter

**Flujo principal:**

```mermaid
sequenceDiagram
    actor REC as Recruiter
    actor CAND as Candidato
    participant LTI as LTI App
    participant GCal as Google Calendar
    participant Email as Email Service

    REC->>LTI: Clic "Agendar entrevista" en candidato
    LTI->>REC: Muestra formulario de entrevista
    REC->>LTI: Selecciona entrevistador: Carlos
    REC->>LTI: Selecciona fecha: Lunes 10am
    REC->>LTI: Agrega nota: "Entrevista técnica Python"
    REC->>LTI: Clic "Enviar invitación"
    LTI->>GCal: Crea evento en calendario de Carlos
    LTI->>Email: Envía invitación al candidato
    Email->>CAND: Recibe email con fecha y link Meet
    CAND->>Email: Confirma asistencia
    LTI->>LTI: Marca entrevista como confirmada
```

**Postcondiciones:**
- Evento en Google Calendar del entrevistador
- Candidato notificado con detalles
- Entrevista visible en timeline del candidato

---

### Diagrama de Casos de Uso (Resumen)

```mermaid
graph TB
    subgraph Actores
        HM[Hiring Manager]
        REC[Recruiter]
        CAND[Candidato]
    end

    subgraph "LTI MVP - Casos de Uso"
        UC1[Crear y Publicar Job]
        UC2[Aplicar a Job]
        UC3[Revisar Candidatos]
        UC4[Mover en Pipeline]
        UC5[Comentar en Candidato]
        UC6[Agendar Entrevista]
        UC7[Registrar Feedback]
    end

    HM --> UC1
    HM --> UC3
    HM --> UC5
    HM --> UC7

    REC --> UC1
    REC --> UC3
    REC --> UC4
    REC --> UC5
    REC --> UC6

    CAND --> UC2
```

## 5. Modelo de Datos

### Diagrama Entidad-Relación

```mermaid
erDiagram
    COMPANY ||--o{ USER : has
    COMPANY ||--o{ JOB : creates
    COMPANY {
        uuid id PK
        string name
        string subdomain UK
        string logo_url
        json settings
        timestamp created_at
    }

    USER ||--o{ COMMENT : writes
    USER ||--o{ INTERVIEW : conducts
    USER {
        uuid id PK
        uuid company_id FK
        string email UK
        string name
        string role
        string avatar_url
        timestamp created_at
    }

    JOB ||--o{ APPLICATION : receives
    JOB ||--o{ STAGE : has
    JOB {
        uuid id PK
        uuid company_id FK
        uuid created_by FK
        string title
        text description
        text requirements
        string location
        string employment_type
        integer salary_min
        integer salary_max
        boolean salary_visible
        string status
        timestamp published_at
        timestamp created_at
    }

    STAGE {
        uuid id PK
        uuid job_id FK
        string name
        integer order
        string color
    }

    CANDIDATE ||--o{ APPLICATION : submits
    CANDIDATE {
        uuid id PK
        string email UK
        string name
        string phone
        string resume_url
        json parsed_data
        timestamp created_at
    }

    APPLICATION ||--o{ COMMENT : has
    APPLICATION ||--o{ INTERVIEW : schedules
    APPLICATION ||--o{ ACTIVITY : logs
    APPLICATION {
        uuid id PK
        uuid job_id FK
        uuid candidate_id FK
        uuid current_stage_id FK
        string source
        timestamp applied_at
        timestamp updated_at
    }

    COMMENT {
        uuid id PK
        uuid application_id FK
        uuid user_id FK
        text content
        timestamp created_at
    }

    INTERVIEW {
        uuid id PK
        uuid application_id FK
        uuid interviewer_id FK
        timestamp scheduled_at
        integer duration_minutes
        string meeting_link
        string status
        text notes
        timestamp created_at
    }

    ACTIVITY {
        uuid id PK
        uuid application_id FK
        uuid user_id FK
        string action
        json metadata
        timestamp created_at
    }
```

### Descripción de Entidades

#### COMPANY
Empresa/organización que usa LTI.

| Atributo | Tipo | Descripción |
|----------|------|-------------|
| id | uuid | Identificador único |
| name | string | Nombre de la empresa |
| subdomain | string | Subdominio para career page (único) |
| logo_url | string | URL del logo |
| settings | json | Configuraciones (colores, timezone) |
| created_at | timestamp | Fecha de registro |

#### USER
Usuarios del sistema (recruiters, hiring managers).

| Atributo | Tipo | Descripción |
|----------|------|-------------|
| id | uuid | Identificador único |
| company_id | uuid | FK a Company |
| email | string | Email único |
| name | string | Nombre completo |
| role | string | admin, recruiter, hiring_manager |
| avatar_url | string | URL de foto de perfil |
| created_at | timestamp | Fecha de creación |

#### JOB
Ofertas de trabajo.

| Atributo | Tipo | Descripción |
|----------|------|-------------|
| id | uuid | Identificador único |
| company_id | uuid | FK a Company |
| created_by | uuid | FK a User que lo creó |
| title | string | Título del puesto |
| description | text | Descripción completa |
| requirements | text | Requisitos |
| location | string | Ubicación o "Remote" |
| employment_type | string | full-time, part-time, contract |
| salary_min | integer | Salario mínimo (opcional) |
| salary_max | integer | Salario máximo (opcional) |
| salary_visible | boolean | Mostrar salario públicamente |
| status | string | draft, published, closed |
| published_at | timestamp | Fecha de publicación |
| created_at | timestamp | Fecha de creación |

#### STAGE
Etapas del pipeline (configurables por job).

| Atributo | Tipo | Descripción |
|----------|------|-------------|
| id | uuid | Identificador único |
| job_id | uuid | FK a Job |
| name | string | Nombre de la etapa |
| order | integer | Orden en el pipeline |
| color | string | Color para UI (hex) |

#### CANDIDATE
Personas que aplican.

| Atributo | Tipo | Descripción |
|----------|------|-------------|
| id | uuid | Identificador único |
| email | string | Email único |
| name | string | Nombre completo |
| phone | string | Teléfono |
| resume_url | string | URL del CV en storage |
| parsed_data | json | Datos extraídos del CV |
| created_at | timestamp | Primera aplicación |

#### APPLICATION
Relación entre candidato y job.

| Atributo | Tipo | Descripción |
|----------|------|-------------|
| id | uuid | Identificador único |
| job_id | uuid | FK a Job |
| candidate_id | uuid | FK a Candidate |
| current_stage_id | uuid | FK a Stage actual |
| source | string | Origen (career_page, linkedin, referral) |
| applied_at | timestamp | Fecha de aplicación |
| updated_at | timestamp | Última actualización |

#### COMMENT
Comentarios en aplicaciones.

| Atributo | Tipo | Descripción |
|----------|------|-------------|
| id | uuid | Identificador único |
| application_id | uuid | FK a Application |
| user_id | uuid | FK a User que comenta |
| content | text | Contenido (soporta @menciones) |
| created_at | timestamp | Fecha de creación |

#### INTERVIEW
Entrevistas agendadas.

| Atributo | Tipo | Descripción |
|----------|------|-------------|
| id | uuid | Identificador único |
| application_id | uuid | FK a Application |
| interviewer_id | uuid | FK a User entrevistador |
| scheduled_at | timestamp | Fecha y hora |
| duration_minutes | integer | Duración (default 60) |
| meeting_link | string | Link de Google Meet |
| status | string | scheduled, completed, cancelled |
| notes | text | Notas post-entrevista |
| created_at | timestamp | Fecha de creación |

#### ACTIVITY
Log de actividades para timeline.

| Atributo | Tipo | Descripción |
|----------|------|-------------|
| id | uuid | Identificador único |
| application_id | uuid | FK a Application |
| user_id | uuid | FK a User (nullable si es sistema) |
| action | string | Tipo de acción |
| metadata | json | Datos adicionales |
| created_at | timestamp | Fecha de acción |

**Acciones posibles:**
- `application_received`
- `stage_changed` (metadata: from_stage, to_stage)
- `comment_added`
- `interview_scheduled`
- `interview_completed`
- `email_sent`

## 6. Diseño del Sistema

### Arquitectura: Monolito Modular

Para un MVP, un monolito bien estructurado es la decisión correcta:
- Un solo deployment
- Un solo equipo puede manejar todo
- Fácil de debuggear
- Puede evolucionar a microservicios si es necesario

### Diagrama de Arquitectura

```mermaid
graph TB
    subgraph "Clientes"
        WEB[Web App<br/>Next.js]
        CAREER[Career Page<br/>Pública]
    end

    subgraph "Infraestructura"
        VERCEL[Vercel<br/>Hosting]
    end

    subgraph "Aplicación LTI"
        API[API Routes<br/>Next.js]

        subgraph "Módulos"
            AUTH[Auth Module]
            JOBS[Jobs Module]
            CANDIDATES[Candidates Module]
            PIPELINE[Pipeline Module]
            CALENDAR[Calendar Module]
            NOTIFICATIONS[Notifications Module]
        end
    end

    subgraph "Servicios Externos"
        SUPABASE[(Supabase<br/>PostgreSQL + Auth)]
        R2[Cloudflare R2<br/>Storage CVs]
        RESEND[Resend<br/>Emails]
        GCAL[Google Calendar<br/>API]
    end

    WEB --> VERCEL
    CAREER --> VERCEL
    VERCEL --> API

    API --> AUTH
    API --> JOBS
    API --> CANDIDATES
    API --> PIPELINE
    API --> CALENDAR
    API --> NOTIFICATIONS

    AUTH --> SUPABASE
    JOBS --> SUPABASE
    CANDIDATES --> SUPABASE
    CANDIDATES --> R2
    PIPELINE --> SUPABASE
    CALENDAR --> GCAL
    CALENDAR --> SUPABASE
    NOTIFICATIONS --> RESEND
    NOTIFICATIONS --> SUPABASE
```

### Stack Tecnológico

| Capa | Tecnología | Justificación |
|------|------------|---------------|
| **Frontend** | Next.js 14 (App Router) | SSR, API routes integradas, ecosistema React |
| **UI** | Tailwind + shadcn/ui | Rápido de desarrollar, consistente |
| **Base de datos** | Supabase (PostgreSQL) | Auth incluido, real-time, tier gratis generoso |
| **ORM** | Prisma | Type-safe, migraciones fáciles |
| **Auth** | Supabase Auth | SSO Google incluido, sin config extra |
| **Storage** | Cloudflare R2 | Compatible S3, más barato |
| **Email** | Resend | API moderna, buen tier gratis |
| **Calendar** | Google Calendar API | El más usado en startups |
| **Hosting** | Vercel | Deploy automático, preview branches |

### Estructura del Proyecto

```
lti-app/
├── app/
│   ├── (auth)/
│   │   ├── login/
│   │   └── signup/
│   ├── (dashboard)/
│   │   ├── jobs/
│   │   │   ├── [id]/
│   │   │   └── new/
│   │   ├── candidates/
│   │   ├── pipeline/
│   │   └── settings/
│   ├── (public)/
│   │   └── [company]/
│   │       └── jobs/
│   └── api/
│       ├── jobs/
│       ├── applications/
│       ├── comments/
│       └── interviews/
├── components/
├── lib/
│   ├── db/
│   ├── auth/
│   └── services/
├── prisma/
│   └── schema.prisma
└── package.json
```

### Flujo de Datos: Nueva Aplicación

```mermaid
sequenceDiagram
    participant C as Candidato
    participant CP as Career Page
    participant API as API Routes
    participant DB as Supabase
    participant S3 as Cloudflare R2
    participant Email as Resend

    C->>CP: Completa formulario y sube CV
    CP->>API: POST /api/applications
    API->>S3: Upload CV
    S3-->>API: URL del archivo
    API->>DB: Crear Candidate (si no existe)
    API->>DB: Crear Application
    API->>DB: Crear Activity log
    API->>Email: Enviar confirmación al candidato
    API->>Email: Notificar al recruiter
    API-->>CP: 201 Created
    CP-->>C: Muestra confirmación
```

### Consideraciones de Seguridad MVP

| Aspecto | Implementación |
|---------|----------------|
| **Autenticación** | Supabase Auth (JWT) |
| **Autorización** | Row Level Security en Supabase |
| **Datos sensibles** | CVs en bucket privado con signed URLs |
| **Validación** | Zod para validación de inputs |
| **Rate limiting** | Middleware de Vercel |
| **HTTPS** | Automático en Vercel |

### Escalabilidad Futura

El monolito está preparado para evolucionar:

```
MVP (ahora)           →    Fase 2              →    Fase 3
─────────────────────────────────────────────────────────────
Monolito Next.js      →    + Redis cache       →    Microservicios
1 DB Supabase         →    + Read replicas     →    DB por servicio
Sin background jobs   →    + Inngest/Trigger   →    Kafka events
```

## 7. Roadmap Post-MVP

### Si el MVP funciona (10 empresas activas, 1 pagando):

**Fase 2 (Meses 4-6):**
- [ ] Integración LinkedIn Jobs (publicar ofertas)
- [ ] Templates de email personalizables
- [ ] Scorecards estructurados para entrevistas
- [ ] Reportes básicos (time-to-hire, source effectiveness)

**Fase 3 (Meses 7-9):**
- [ ] API pública para integraciones
- [ ] Múltiples pipelines por job
- [ ] Permisos granulares por usuario
- [ ] Mobile app (React Native)

**Fase 4 (Meses 10-12):**
- [ ] IA para screening básico (match de keywords)
- [ ] Scheduling automático
- [ ] Integraciones HRIS (BambooHR, Factorial)

---

## Conclusión

Este MVP se enfoca en resolver el problema core: **colaboración simple para equipos pequeños de hiring**.

Con este alcance:
- **Tiempo de desarrollo**: 2-3 meses (equipo de 3-4)
- **Costo de infraestructura**: ~$200/mes
- **Meta**: 10 empresas en beta, 1 pagando

No necesitamos IA, ni microservicios, ni 50 integraciones para validar si el mercado quiere un ATS más simple. Necesitamos un producto que funcione bien y que los usuarios quieran usar.

> "Make something people want" - Y Combinator
