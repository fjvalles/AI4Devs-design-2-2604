# LTI — Backlog de Producto, User Stories y Tickets de trabajo

> Autor: **FV** — Ejercicio AI4Devs 2026/04 · "Creación del Backlog de Producto LTI"

---

## Índice

1. [Resumen ejecutivo](#1-resumen-ejecutivo)
2. [Metodología y trazabilidad PRD → backlog](#2-metodología-y-trazabilidad-prd--backlog)
3. [Épicas](#3-épicas)
4. [User Stories (plantilla común)](#4-user-stories-plantilla-común)
5. [Backlog de Producto priorizado](#5-backlog-de-producto-priorizado)
6. [⭐ Experimentación de prompts: 4 enfoques comparados](#6--experimentación-de-prompts-4-enfoques-comparados)
7. [Tickets de trabajo (US-08 · Scoring IA explicable)](#7-tickets-de-trabajo-us-08--scoring-ia-explicable)
8. [Estimación de esfuerzo](#8-estimación-de-esfuerzo)
9. [Conclusiones](#9-conclusiones)

---

## 1. Resumen ejecutivo

Este documento convierte el PRD de **LTI** (un ATS *AI-native* multi-tenant) en artefactos accionables de planificación:

- **13 User Stories** agrupadas en **5 épicas**, todas con la misma plantilla (narrativa `Como… quiero… para…`, descripción, criterios de aceptación en Gherkin `Given/When/Then`, checklist INVEST, prioridad y estimación).
- Un **Backlog priorizado** con doble lente: **RICE** (puntuación numérica defendible) + **MoSCoW** (compromiso de release), reconciliados con dependencias y apuestas estratégicas.
- Una sección de **experimentación con 4 estrategias de prompting** distintas para generar el backlog, con su salida real, una rúbrica de evaluación y la conclusión de cuál funcionó mejor y por qué (núcleo del ejercicio).
- El desglose técnico de una US elegida (**US-08 — Scoring IA explicable**) en **8 tickets de trabajo** (TCK-08.0 a TCK-08.7) con el formato de 10 componentes de la lección.
- La **estimación de esfuerzo** con Fibonacci + Planning Poker, mapeo a tallas de camiseta, y una nota sobre recalibración por velocidad asistida por IA y proyección Monte Carlo.

---

## 2. Metodología y trazabilidad PRD → backlog

Sigo la cadena de abstracción de la lección 6 (*Roadmap → Épica → User Story → Ticket*) y la priorización de la lección 7:

```mermaid
flowchart LR
  PRD["PRD / Diseño\n(LTI-FV.md)"] --> EP["Épicas\n(agrupan funciones)"]
  EP --> US["User Stories\n(formato + INVEST + AC)"]
  US --> BL["Backlog priorizado\n(RICE + MoSCoW)"]
  BL --> TK["Tickets de trabajo\n(refinamiento técnico)"]
  TK --> EST["Estimación\n(Fibonacci / Poker)"]
```

**Principio rector:** cada User Story es **trazable** a un elemento concreto del PRD (una función principal, un caso de uso UC-01/02/03, o una entidad del modelo de datos). Si una historia no se puede anclar al PRD, no entra al backlog. Esto evita el *scope creep* y garantiza que el backlog implementa exactamente el producto diseñado.

| Fuente en el PRD | Épica destino |
|---|---|
| Func. 1 (Gestión de Vacantes) · UC-01 | E1 — Vacantes |
| Func. 2 (Sourcing y Captura) | E2 — Sourcing & Candidatos |
| Func. 3, 4 (Pipeline, Screening IA) · UC-02 | E3 — Pipeline & Screening IA |
| Func. 5, 6 (Scheduling, Scorecards) · UC-03 | E4 — Entrevistas |
| Func. 11 (Admin & Compliance) · entidades `Organization`/`User` | E5 — Plataforma & Compliance (enabler) |

---

## 3. Épicas

```mermaid
flowchart TB
  classDef ep fill:#eef,stroke:#334,color:#111

  E5["<b>E5 · Plataforma & Compliance</b><br/>Auth, multi-tenant, RBAC, audit"]:::ep
  E1["<b>E1 · Gestión de Vacantes</b><br/>Crear, copy IA, aprobación, multicanal"]:::ep
  E2["<b>E2 · Sourcing & Candidatos</b><br/>Career site, aplicar, parseo CV"]:::ep
  E3["<b>E3 · Pipeline & Screening IA</b><br/>Kanban, scoring, colaboración real-time"]:::ep
  E4["<b>E4 · Entrevistas</b><br/>Scheduling agéntico, scorecards"]:::ep

  E5 --> E1 --> E2 --> E3 --> E4
```

| Épica | Descripción | Valor de negocio | US incluidas |
|---|---|---|---|
| **E5 · Plataforma & Compliance** | Cimientos: autenticación, aislamiento multi-tenant (RLS), roles y permisos, audit log. *Enabler* de todo lo demás. | Sin esto no hay producto vendible ni cumplimiento GDPR/EU AI Act. | US-00 |
| **E1 · Gestión de Vacantes** | Crear, enriquecer con IA, aprobar y publicar vacantes en múltiples canales. | Punto de entrada del workflow del recruiter; habilita la captación. | US-01, US-02, US-03, US-04 |
| **E2 · Sourcing & Candidatos** | Career site público, aplicación de candidatos, parseo automático de CV. | Llena el pipeline; sin candidatos no hay nada que gestionar. | US-05, US-06 |
| **E3 · Pipeline & Screening IA** | Kanban colaborativo en tiempo real + scoring IA explicable + workflows. **El diferencial.** | Es la razón por la que un cliente cambia de Greenhouse a LTI. | US-07, US-08, US-09, US-10 |
| **E4 · Entrevistas** | Scheduling agéntico de paneles y scorecards estructuradas con feedback IA. | Elimina la coordinación manual; acelera el time-to-hire. | US-11, US-12 |

---

## 4. User Stories (plantilla común)

> **Plantilla** (idéntica para las 13): `ID — Título` · Épica · Trazabilidad PRD · Narrativa · Descripción · Criterios de Aceptación (Gherkin) · INVEST · Prioridad (MoSCoW + RICE) · Estimación (SP) · Dependencias · Notas no funcionales.
> Convención de escala: ver §5 (RICE) y §8 (estimación). AC limitados a 3–5 por historia (lección 7: si necesitas más, divide la historia).

---

### US-00 — Autenticación y workspace multi-tenant con roles

- **Épica:** E5 · Plataforma & Compliance
- **Trazabilidad PRD:** Func. 11 (Admin & Compliance); entidades `ORGANIZATION`, `USER (role)`; RNF seguridad/multi-tenant.
- **Narrativa:** Como **administrador de una organización**, quiero **registrar mi empresa, invitar a mi equipo y asignarles roles**, para **que cada persona vea y haga sólo lo que le corresponde y nuestros datos queden aislados de otras organizaciones**.
- **Descripción:** Alta de organización (tenant), login (email+OAuth Google/Microsoft), invitaciones por email, y RBAC con los roles `admin | recruiter | hiring_manager | interviewer`. Aislamiento por `organization_id` con Row-Level Security en Postgres.

**Criterios de aceptación:**
```gherkin
Escenario 1 (happy): Alta de organización y primer admin
  Given un visitante sin cuenta
  When completa el registro de su organización con email corporativo y verifica el correo
  Then se crea la ORGANIZATION, el usuario queda como `admin` y accede a un workspace vacío

Escenario 2 (RBAC): Un interviewer no puede publicar vacantes
  Given un usuario con rol `interviewer`
  When intenta acceder a "Publicar vacante"
  Then el sistema oculta la acción en UI y devuelve 403 si se invoca la API directamente

Escenario 3 (aislamiento, edge): Fuga cross-tenant
  Given dos organizaciones A y B con datos propios
  When un usuario de A solicita por API un recurso cuyo id pertenece a B
  Then el sistema responde 404 (no 403) para no revelar la existencia del recurso
```

- **INVEST:** *I* enabler independiente · *N* el set de roles es negociable · *V* habilita venta y compliance · *E* estimable · *S* al límite de tamaño (se podría dividir login/RBAC) · *T* testeable (incluye test de fuga RLS).
- **Prioridad:** **MoSCoW = Must** · **RICE = 3.75**
- **Estimación:** **8 SP** (L)
- **Dependencias:** ninguna (raíz del grafo).
- **No funcionales:** RLS activado por defecto y test de aislamiento obligatorio en CI (mitiga el riesgo #6 del PRD).

---

### US-01 — Crear borrador de vacante

- **Épica:** E1 · Gestión de Vacantes
- **Trazabilidad PRD:** Func. 1; UC-01 paso 1–2; entidad `JOB`.
- **Narrativa:** Como **recruiter**, quiero **crear el borrador de una vacante desde una plantilla o desde cero**, para **arrancar un proceso de selección con los datos clave estructurados**.
- **Descripción:** Formulario con título, equipo/departamento, ubicación, modalidad (`onsite|hybrid|remote`), tipo (`full_time|part_time|contract`), rango salarial, moneda y descripción en Markdown. Guarda en estado `draft`.

**Criterios de aceptación:**
```gherkin
Escenario 1 (happy): Crear borrador válido
  Given un recruiter autenticado
  When rellena título, departamento, ubicación y descripción y pulsa "Guardar borrador"
  Then se crea un JOB en estado `draft` asociado a su organización y aparece en "Mis vacantes"

Escenario 2 (validación): Rango salarial incoherente
  Given el recruiter introduce salary_min > salary_max
  When intenta guardar
  Then el sistema bloquea el guardado y muestra el error en el campo de rango

Escenario 3 (edge): Autoguardado ante navegación accidental
  Given un borrador con cambios sin guardar
  When el usuario navega fuera de la página
  Then el sistema autoguarda el borrador y permite recuperarlo al volver
```

- **INVEST:** cumple los 6; historia pequeña y autocontenida.
- **Prioridad:** **MoSCoW = Must** · **RICE = 5.33**
- **Estimación:** **3 SP** (S)
- **Dependencias:** US-00.
- **No funcionales:** descripción en Markdown con sanitización (evitar XSS al renderizar).

---

### US-02 — Asistente IA de copy y detección de lenguaje sesgado

- **Épica:** E1 · Gestión de Vacantes
- **Trazabilidad PRD:** Func. 1 ("Plantillas con IA y detector de lenguaje sesgado"); UC-01 paso 3; AI Service → *Bias Detector*, *JD Generation*.
- **Narrativa:** Como **recruiter**, quiero **que la IA mejore mi descripción de puesto y me avise de lenguaje potencialmente sesgado o excluyente**, para **publicar ofertas más inclusivas y atractivas sin ser experto en *copywriting***.
- **Descripción:** Sobre el borrador, la IA sugiere reescrituras, detecta requisitos faltantes y marca términos con sesgo (de género, edad, etc.) con alternativa propuesta. El recruiter acepta/rechaza por sugerencia.

**Criterios de aceptación:**
```gherkin
Escenario 1 (happy): Sugerencias aceptables
  Given un borrador con descripción redactada
  When el recruiter pulsa "Mejorar con IA"
  Then recibe un resumen del puesto y ≥1 sugerencia de mejora, cada una aceptable o descartable individualmente

Escenario 2 (sesgo): Detección de término excluyente
  Given una descripción que contiene "buscamos un chico joven y enérgico"
  When se ejecuta el análisis
  Then el sistema resalta "chico joven" como sesgo de género/edad y propone una alternativa neutra

Escenario 3 (error): Proveedor LLM no disponible
  Given el servicio de IA no responde en 8s
  When el recruiter solicita sugerencias
  Then el sistema degrada con gracia ("IA no disponible, reintenta") y el borrador permanece editable
```

- **INVEST:** *V* alto (inclusión + marca); *S* ok; *T* testeable con set de frases sesgadas.
- **Prioridad:** **MoSCoW = Should** · **RICE = 1.92**
- **Estimación:** **5 SP** (M)
- **Dependencias:** US-01.
- **No funcionales:** *guardrails* de PII en logs; el análisis no debe persistir el texto fuera de la organización.

---

### US-03 — Flujo de aprobación de vacante por Hiring Manager

- **Épica:** E1 · Gestión de Vacantes
- **Trazabilidad PRD:** UC-01 pasos 4–5 + flujo alternativo A; entidad `JOB.status`, `JOB.hiring_manager_id`.
- **Narrativa:** Como **recruiter**, quiero **enviar la vacante al Hiring Manager para su aprobación**, para **publicar sólo lo que el responsable de la contratación ha validado**.
- **Descripción:** Transición `draft → pending_approval`. El HM recibe notificación, revisa, aprueba (`published`-ready) o rechaza con comentarios (vuelve a `draft`).

**Criterios de aceptación:**
```gherkin
Escenario 1 (happy): Aprobación
  Given una vacante en `pending_approval` asignada a un HM
  When el HM pulsa "Aprobar"
  Then la vacante queda lista para publicar y el recruiter es notificado

Escenario 2 (alternativo A): Rechazo con feedback
  Given una vacante en `pending_approval`
  When el HM la rechaza añadiendo comentarios
  Then vuelve a `draft`, conserva los comentarios y notifica al recruiter
```

- **INVEST:** cumple; *N* el número de aprobadores es negociable (MVP: 1).
- **Prioridad:** **MoSCoW = Should** · **RICE = 2.10**
- **Estimación:** **3 SP** (S)
- **Dependencias:** US-01, US-00.
- **No funcionales:** toda transición de estado se registra en audit log.

---

### US-04 — Publicación multicanal en job boards

- **Épica:** E1 · Gestión de Vacantes
- **Trazabilidad PRD:** Func. 1; UC-01 pasos 6–8 + flujo alternativo B; entidad `JOB_BOARD_POSTING`.
- **Narrativa:** Como **recruiter**, quiero **publicar la vacante en varios job boards desde un único formulario**, para **maximizar el alcance sin reescribir la oferta en cada portal**.
- **Descripción:** Selección de destinos (`linkedin|indeed|infojobs|career_site`), publicación vía API de cada board, registro de `external_url` y `status`. Publicación parcial tolerante a fallos.

**Criterios de aceptación:**
```gherkin
Escenario 1 (happy): Publicación en N canales
  Given una vacante aprobada y boards conectados
  When el recruiter selecciona LinkedIn + Indeed y pulsa "Publicar"
  Then la vacante pasa a `published`, se crea el pipeline kanban y se guardan las URLs externas

Escenario 2 (alternativo B): Fallo parcial de sincronización
  Given se publica en LinkedIn + Indeed
  When Indeed devuelve error de API
  Then LinkedIn queda `live`, Indeed queda `error` con reintento, y se notifica al recruiter del fallo parcial

Escenario 3 (edge): Reintento idempotente
  Given un posting en `error`
  When el sistema reintenta
  Then no se crea un duplicado en el board (idempotencia por external_id)
```

- **INVEST:** *S* al límite (cada board es un adaptador); *I* depende de US-01/03.
- **Prioridad:** **MoSCoW = Must** · **RICE = 2.40**
- **Estimación:** **8 SP** (L)
- **Dependencias:** US-03 (o US-01 si se omite aprobación), US-00.
- **No funcionales:** patrón *adapter* por board (mitiga riesgo "LinkedIn cierra API"); circuit breaker por integración.

---

### US-05 — Career site y aplicación del candidato

- **Épica:** E2 · Sourcing & Candidatos
- **Trazabilidad PRD:** Func. 2; entidades `CANDIDATE`, `APPLICATION`, `RESUME`.
- **Narrativa:** Como **candidato**, quiero **ver la oferta y aplicar adjuntando mi CV desde el career site**, para **postularme en pocos minutos sin crear una cuenta pesada**.
- **Descripción:** Página pública SSR por vacante; formulario de aplicación (datos + CV PDF/DOCX); creación de `CANDIDATE` (unicidad blanda por email+organización) y `APPLICATION` en etapa `Applied`.

**Criterios de aceptación:**
```gherkin
Escenario 1 (happy): Aplicación exitosa
  Given una vacante `published` y un candidato en el career site
  When completa el formulario y sube un CV en PDF
  Then se crea la APPLICATION en etapa "Applied" y recibe email de confirmación

Escenario 2 (validación): Fichero no soportado / demasiado grande
  Given el candidato intenta subir un .exe o un PDF de 50MB
  When envía el formulario
  Then el sistema rechaza el fichero indicando formatos válidos (PDF/DOCX) y el límite de tamaño

Escenario 3 (edge): Candidato recurrente
  Given un candidato que ya existe (mismo email en la organización)
  When aplica a una segunda vacante
  Then se reutiliza el CANDIDATE existente y se crea una nueva APPLICATION (no se duplica el candidato)
```

- **INVEST:** *V* alto (sin candidatos no hay funnel); cumple resto.
- **Prioridad:** **MoSCoW = Must** · **RICE = 6.00**
- **Estimación:** **5 SP** (M)
- **Dependencias:** US-04 (vacante publicada).
- **No funcionales:** consentimiento GDPR explícito en el formulario; CV cifrado at-rest en S3.

---

### US-06 — Parseo automático de CV

- **Épica:** E2 · Sourcing & Candidatos
- **Trazabilidad PRD:** Func. 2 ("parseo automático de CVs"); AI Service → *Resume Parser*; entidad `RESUME (parsed_text, parsed_structure)`.
- **Narrativa:** Como **recruiter**, quiero **que el CV se procese automáticamente a campos estructurados**, para **no transcribir datos a mano y poder buscar/filtrar candidatos**.
- **Descripción:** Al subir un CV, un worker extrae texto y estructura (nombre, contacto, experiencia, skills) y genera el `embedding` del candidato para búsqueda semántica.

**Criterios de aceptación:**
```gherkin
Escenario 1 (happy): Extracción estructurada
  Given un CV en PDF con secciones estándar
  When se procesa
  Then se rellenan parsed_text y parsed_structure (skills, experiencia) y se genera el embedding

Escenario 2 (edge): CV escaneado (imagen)
  Given un PDF que es una imagen escaneada sin capa de texto
  When se procesa
  Then el sistema aplica OCR y, si la confianza es baja, marca el candidato como "revisión manual recomendada"
```

- **INVEST:** *T* testeable con corpus de CVs; *S* ok como job asíncrono.
- **Prioridad:** **MoSCoW = Should** · **RICE = 3.24**
- **Estimación:** **5 SP** (M)
- **Dependencias:** US-05.
- **No funcionales:** procesamiento asíncrono (BullMQ); redacción de PII en trazas.

---

### US-07 — Pipeline kanban de la vacante

- **Épica:** E3 · Pipeline & Screening IA
- **Trazabilidad PRD:** Func. 3; UC-02 paso 1; entidades `JOB_STAGE`, `APPLICATION.current_stage_id`.
- **Narrativa:** Como **recruiter**, quiero **ver a los candidatos de una vacante en un tablero kanban por etapas**, para **entender de un vistazo en qué punto está cada uno y moverlos**.
- **Descripción:** Tablero con columnas configurables (`Applied → Screen → Interview → Offer → Hired/Rejected`), tarjetas de candidato, drag & drop entre etapas.

**Criterios de aceptación:**
```gherkin
Escenario 1 (happy): Visualización del pipeline
  Given una vacante con candidatos en varias etapas
  When el recruiter abre el pipeline
  Then ve las columnas por etapa y cada candidato en su columna actual

Escenario 2 (happy): Mover candidato
  Given un candidato en "Applied"
  When el recruiter lo arrastra a "Screen"
  Then la APPLICATION actualiza current_stage_id y last_activity_at, y el cambio es inmediato en UI
```

- **INVEST:** cumple; base para US-08/09/10.
- **Prioridad:** **MoSCoW = Must** · **RICE = 5.40**
- **Estimación:** **5 SP** (M)
- **Dependencias:** US-05, US-00.
- **No funcionales:** P95 de carga del pipeline < 300ms (caché Redis por vacante, RNF del PRD).

---

### US-08 — Scoring IA explicable de candidatos ⭐

- **Épica:** E3 · Pipeline & Screening IA
- **Trazabilidad PRD:** Func. 4; **UC-02** (flujo principal 2–3, reglas de negocio); AI Service → *Candidate Scoring Skill*, *Guardrails*, *Eval Harness*; entidad `AI_SCORE`.
- **Narrativa:** Como **recruiter**, quiero **puntuar automáticamente a los candidatos contra los requisitos del puesto con una explicación de cada puntuación**, para **priorizar a quién revisar primero sin leer 200 CVs a ciegas, y poder justificar la decisión**.
- **Descripción:** Acción "Score all applicants" que puntúa cada candidato (0–100) contra el `JOB`, devolviendo `signals` (pros/cons, skill_match) y una explicación en lenguaje natural. El recruiter **siempre** puede hacer override; la decisión queda etiquetada como humana o IA-asistida (auditoría).

**Criterios de aceptación:**
```gherkin
Escenario 1 (happy): Scoring con explicación
  Given una vacante con 20 candidatos en "Applied"
  When el recruiter pulsa "Score all applicants"
  Then cada candidato recibe un score 0-100, señales (pros/cons, skill_match) y una explicación, y la lista se ordena por score

Escenario 2 (regla de negocio): Override humano auditado
  Given un candidato con score IA = 35
  When el recruiter lo promueve manualmente a "Screen"
  Then el sistema registra la decisión como "humana (override de IA)" con autor y timestamp

Escenario 3 (compliance, edge): Alerta de posible sesgo
  Given los rechazos sugeridos por IA superan un umbral de disparidad por género
  When finaliza el scoring del lote
  Then el sistema muestra una alerta de posible sesgo y exige confirmación humana antes de aplicar acciones masivas

Escenario 4 (error): Explicación obligatoria
  Given el LLM devuelve un score sin explicación válida (schema inválido)
  When se procesa la respuesta
  Then el resultado se descarta, se reintenta y, si persiste, ese candidato queda "sin puntuar" (nunca un score sin justificación)
```

- **INVEST:** *V* máximo (diferencial del producto); *S* **grande → es la candidata natural a descomponer en tickets** (§7); *T* testeable con golden set + métricas de fairness.
- **Prioridad:** **MoSCoW = Must** (apuesta estratégica) · **RICE = 1.29** *(ver §5: RICE la penaliza por esfuerzo/confianza; se mantiene Must por estrategia)*.
- **Estimación:** **13 SP** (XL)
- **Dependencias:** US-06 (CV parseado), US-07 (pipeline), US-00.
- **No funcionales:** EU AI Act → sistema de alto riesgo: *human-in-the-loop* obligatorio, logging extendido, `model_version` persistido, evals de fairness desde el día 1 (riesgos #2 y #3 del PRD).

---

### US-09 — Colaboración en tiempo real en el perfil del candidato

- **Épica:** E3 · Pipeline & Screening IA
- **Trazabilidad PRD:** Func. 3; UC-02 pasos 4–5 (presencia, menciones); entidad `APPLICATION_NOTE (mentions)`; Realtime Service.
- **Narrativa:** Como **recruiter**, quiero **comentar y mencionar a mi Hiring Manager en el perfil de un candidato y ver quién más lo está viendo**, para **decidir en equipo sin salir de la herramienta ni perder el contexto en Slack/email**.
- **Descripción:** Comentarios con menciones `@usuario`, notificación al mencionado, e indicadores de presencia en vivo ("María está viendo este candidato").

**Criterios de aceptación:**
```gherkin
Escenario 1 (happy): Mención notificada
  Given un recruiter en el perfil de un candidato
  When escribe un comentario mencionando "@maria"
  Then María recibe una notificación con enlace directo al comentario

Escenario 2 (real-time): Presencia
  Given dos usuarios abren el mismo perfil de candidato
  When ambos están presentes
  Then cada uno ve el indicador de presencia del otro en < 2s

Escenario 3 (edge): Reconexión
  Given un usuario pierde la conexión WebSocket
  When se reconecta
  Then recupera los comentarios añadidos durante la desconexión sin recargar la página
```

- **INVEST:** *V* alto (colaboración = diferencial); *I* depende de Realtime.
- **Prioridad:** **MoSCoW = Should** · **RICE = 1.40**
- **Estimación:** **8 SP** (L)
- **Dependencias:** US-07, US-00.
- **No funcionales:** WebSockets propios (Soketi); entrega de presencia < 2s.

---

### US-10 — Mover candidato de etapa con disparo de workflow

- **Épica:** E3 · Pipeline & Screening IA
- **Trazabilidad PRD:** Func. 9 (Workflow Builder, versión MVP); UC-02 pasos 6–7; entidades `WORKFLOW`, `WORKFLOW_RULE`, `COMMUNICATION`.
- **Narrativa:** Como **recruiter**, quiero **que al mover un candidato de etapa se disparen acciones automáticas (emails, invitaciones)**, para **no ejecutar tareas repetitivas manualmente en cada transición**.
- **Descripción:** MVP del motor de workflows: al cambiar `stage`, se evalúan reglas (`trigger → condición → acción`) y se ejecutan acciones (enviar email de plantilla, invitar a auto-scheduling, mover a `Rejected` con email personalizado por IA).

**Criterios de aceptación:**
```gherkin
Escenario 1 (happy): Email automático al avanzar
  Given una regla "al pasar a Screen → enviar email 'estás en proceso'"
  When el recruiter mueve a un candidato a "Screen"
  Then se envía el email al candidato y se registra en COMMUNICATION

Escenario 2 (happy): Rechazo con email personalizado
  Given un candidato movido a "Rejected" con motivo
  When se aplica la transición
  Then la IA redacta un email de rechazo acorde al motivo y se envía tras confirmación del recruiter
```

- **INVEST:** *N* el alcance del motor es negociable (MVP = reglas simples); cumple resto.
- **Prioridad:** **MoSCoW = Should** · **RICE = 2.88**
- **Estimación:** **5 SP** (M)
- **Dependencias:** US-07.
- **No funcionales:** acciones idempotentes; no reenviar email si la transición se repite.

---

### US-11 — Scheduling agéntico de panel de entrevistas

- **Épica:** E4 · Entrevistas
- **Trazabilidad PRD:** Func. 5; **UC-03** completo; AI Service → *Agent Orchestrator (scheduling)*; entidad `INTERVIEW`.
- **Narrativa:** Como **candidato**, quiero **elegir un hueco para mi entrevista entre opciones que ya cuadran con todos los entrevistadores**, para **agendar en segundos sin cadenas de emails**.
- **Descripción:** Agente IA que consulta disponibilidad (Google/Outlook), aplica reglas (slots de 60min, no viernes tarde, panel contiguo), propone 3 opciones al candidato (expiran en 48h), reserva en todos los calendarios y crea la videollamada + briefing.

**Criterios de aceptación:**
```gherkin
Escenario 1 (happy): Auto-schedule de panel
  Given un candidato en "Interview" con panel de 3 entrevistadores
  When el recruiter pulsa "Auto-schedule panel"
  Then el candidato recibe 3 huecos válidos; al elegir uno, se reserva en los calendarios de todos y se crea el evento con videollamada

Escenario 2 (alternativo A): Sin slots compatibles
  Given no existen huecos comunes en los próximos 10 días laborables
  When el agente calcula
  Then avisa al recruiter y propone relajar restricciones o reducir el panel

Escenario 3 (alternativo B): Candidato no elige en 48h
  Given se enviaron 3 opciones
  When pasan 48h sin elección
  Then el agente recuerda al candidato y escala al recruiter
```

- **INVEST:** *V* alto; *S* grande (agente multi-paso); *T* testeable con calendarios mock.
- **Prioridad:** **MoSCoW = Could** (MVP puede arrancar con scheduling manual) · **RICE = 0.83**
- **Estimación:** **13 SP** (XL)
- **Dependencias:** US-07; integración Calendar.
- **No funcionales:** el agente nunca double-booking; toda reserva es transaccional/reversible.

---

### US-12 — Scorecards estructuradas con feedback asistido por IA

- **Épica:** E4 · Entrevistas
- **Trazabilidad PRD:** Func. 6; UC-03 paso 7; AI Service → *Feedback Drafting*; entidades `SCORECARD`, `SCORECARD_TEMPLATE`.
- **Narrativa:** Como **entrevistador**, quiero **rellenar una scorecard por competencias y que la IA me ayude a redactar el feedback a partir de mis notas**, para **dejar evaluaciones consistentes y de calidad en menos tiempo**.
- **Descripción:** Plantilla por competencia/nivel, scoring numérico (1–5) + recomendación (`strong_hire…strong_no_hire`), y un asistente que convierte notas sueltas en feedback estructurado.

**Criterios de aceptación:**
```gherkin
Escenario 1 (happy): Completar scorecard
  Given un entrevistador tras una entrevista
  When puntúa cada competencia y añade notas
  Then la SCORECARD se guarda con ratings y recomendación, y agrega al consolidado de la candidatura

Escenario 2 (IA): Redacción de feedback
  Given notas en bullets del entrevistador
  When pulsa "Redactar feedback con IA"
  Then recibe un texto estructurado editable que respeta sus puntuaciones (no inventa valoraciones)
```

- **INVEST:** cumple; *N* la plantilla de competencias es configurable.
- **Prioridad:** **MoSCoW = Should** · **RICE = 1.92**
- **Estimación:** **5 SP** (M)
- **Dependencias:** US-11 (o entrevista creada manualmente).
- **No funcionales:** la IA no debe alterar los ratings numéricos del humano; sólo redacta prosa.

---

## 5. Backlog de Producto priorizado

### 5.1 Metodología de priorización

Uso **dos marcos combinados**, como recomienda la lección 7 (valor, urgencia, dependencias, coste, riesgo):

1. **RICE** — puntuación numérica y comparable:
   `RICE = (Reach × Impact × Confidence) / Effort`
   - **Reach** (1–10): nº relativo de usuarios/eventos impactados por trimestre en fase *design-partner* (10 = todos los usuarios/candidatos).
   - **Impact** (0.25 / 0.5 / 1 / 2 / 3): impacto por interacción (mínimo → masivo).
   - **Confidence** (0–1): confianza en las estimaciones (1 = datos sólidos; 0.6 = apuesta).
   - **Effort**: story points de la propia historia (proxy de persona-semanas).
2. **MoSCoW** — compromiso para esta release: **M**ust / **S**hould / **C**ould / **W**on't.

> **Por qué dos marcos:** RICE ordena objetivamente, pero **castiga las apuestas estratégicas caras y aún inciertas** (p.ej. US-08 Scoring y US-11 Scheduling tienen RICE bajo por *Effort* alto + *Confidence* media). MoSCoW corrige eso: el *Scoring IA explicable* es la **razón de existir** de LTI, así que es **Must** aunque su RICE sea bajo. Hacer explícita esta tensión es, precisamente, la decisión de producto.

### 5.2 Tabla del backlog (ordenado por prioridad de ejecución)

El orden final no es el RICE puro: se ajusta por **dependencias** (no puedes puntuar candidatos sin pipeline ni CVs) y por **apuesta estratégica** (los diferenciales suben pese a su RICE).

| # | ID | User Story | Épica | Reach | Impact | Conf | Effort (SP) | **RICE** | MoSCoW | Sprint sugerido |
|---|----|-----------|-------|------|--------|------|-------------|----------|--------|-----------------|
| 1 | US-00 | Auth + multi-tenant + RBAC | E5 | 10 | 3 | 1.0 | 8 | **3.75** | Must | S1 |
| 2 | US-01 | Crear borrador de vacante | E1 | 8 | 2 | 1.0 | 3 | **5.33** | Must | S1 |
| 3 | US-04 | Publicación multicanal | E1 | 8 | 3 | 0.8 | 8 | **2.40** | Must | S1–S2 |
| 4 | US-05 | Career site + aplicar | E2 | 10 | 3 | 1.0 | 5 | **6.00** | Must | S2 |
| 5 | US-07 | Pipeline kanban | E3 | 9 | 3 | 1.0 | 5 | **5.40** | Must | S2 |
| 6 | US-06 | Parseo de CV | E2 | 9 | 2 | 0.9 | 5 | **3.24** | Should | S3 |
| 7 | **US-08** | **Scoring IA explicable** ⭐ | E3 | 8 | 3 | 0.7 | 13 | **1.29** | **Must** | S3–S4 |
| 8 | US-10 | Mover etapa + workflow | E3 | 8 | 2 | 0.9 | 5 | **2.88** | Should | S4 |
| 9 | US-03 | Aprobación por HM | E1 | 7 | 2 | 1.0 | 3 | **2.10** | Should | S4 |
| 10 | US-02 | Copy IA + sesgo | E1 | 6 | 2 | 0.8 | 5 | **1.92** | Should | S5 |
| 11 | US-09 | Colaboración real-time | E3 | 7 | 2 | 0.8 | 8 | **1.40** | Should | S5 |
| 12 | US-12 | Scorecards + feedback IA | E4 | 6 | 2 | 0.8 | 5 | **1.92** | Should | S6 |
| 13 | US-11 | Scheduling agéntico | E4 | 6 | 3 | 0.6 | 13 | **0.83** | Could | S6–S7 |

**Total estimado:** 86 SP · **Lectura del orden:** los sprints S1–S2 levantan el *camino feliz* mínimo (organización → vacante → publicar → aplicar → ver pipeline). S3–S4 introducen el diferencial de IA (parseo + scoring). S5–S7 añaden colaboración, automatización y el agente de scheduling (la apuesta más cara, deliberadamente al final).

### 5.3 Mapa de dependencias

```mermaid
flowchart TD
  US00["US-00 Auth/RBAC"] --> US01["US-01 Crear vacante"]
  US01 --> US03["US-03 Aprobación"]
  US01 --> US04["US-04 Multicanal"]
  US03 --> US04
  US04 --> US05["US-05 Career site"]
  US05 --> US06["US-06 Parseo CV"]
  US05 --> US07["US-07 Pipeline"]
  US07 --> US08["US-08 Scoring IA ⭐"]
  US06 --> US08
  US07 --> US09["US-09 Real-time"]
  US07 --> US10["US-10 Workflow"]
  US07 --> US11["US-11 Scheduling"]
  US11 --> US12["US-12 Scorecards"]
  US01 --> US02["US-02 Copy IA"]
```

---

## 6. ⭐ Experimentación de prompts: 4 enfoques comparados

> Esto responde al núcleo del enunciado: *"experimenta con diferentes formas de generar un prompt que te genere tu backlog… entrega los diferentes prompts, indica cuál dio mejores resultados y por qué."* Los prompts literales y reproducibles están en [`prompts.md`](./prompts.md) §8. Aquí muestro **qué genera realmente cada uno** (extracto) y los comparo con una rúbrica.

El experimento: partir del **mismo objetivo** (generar el backlog priorizado de LTI) y variar **sólo la estrategia de prompting**. Mismo modelo (Claude Opus 4.8), misma sesión.

### Enfoque A — Zero-shot ingenuo (sin contexto)

**Prompt:** `"Genera un backlog de producto para un ATS llamado LTI con sus user stories priorizadas."`

**Salida real (extracto):**
> 1. Como usuario, quiero registrarme e iniciar sesión…
> 2. Como recruiter, quiero crear ofertas de empleo…
> 3. Como recruiter, quiero ver una lista de candidatos…
> 4. Como candidato, quiero aplicar a una oferta…
> 5. Como admin, quiero gestionar usuarios…
> *(Prioridad: "Alta/Media/Baja" sin justificación; sin AC; sin trazabilidad.)*

**Diagnóstico:** genérico e intercambiable con cualquier ATS. **No conoce LTI**: ignora *AI-native*, scoring explicable, colaboración real-time, scheduling agéntico, multi-tenant, EU AI Act. Es el "ATS de catálogo", no *nuestro* producto. Sin AC ni metodología de priorización.

### Enfoque B — Rol + contexto (PRD) + esquema de salida + MoSCoW

**Prompt (resumen):** *"Actúa como Product Owner senior. Te paso el PRD de LTI [adjunto LTI-FV.md]. Genera las user stories en formato `Como… quiero… para…`, con criterios de aceptación en Given/When/Then. Clasifícalas en MoSCoW. Devuélvelo como tabla + una ficha por historia."*

**Salida real (extracto):**
> **US — Scoring de candidatos** · Must
> *Como recruiter, quiero puntuar candidatos con IA para priorizar a quién revisar.*
> AC: Given candidatos en Applied / When pulso "Score" / Then se ordenan por puntuación.
> *(Stories ancladas al PRD, buen formato, MoSCoW presente.)*

**Diagnóstico:** salto enorme respecto a A. Stories **trazables** al PRD y bien formateadas. Pero: (1) MoSCoW es **grueso** —no ordena dentro de un mismo bucket—; (2) sin forzar razonamiento, las prioridades se **afirman** sin justificar; (3) tiende a **olvidar** la dimensión de compliance (alerta de sesgo, override auditado) si no se le pide expresamente.

### Enfoque C — Multi-paso / Chain-of-Thought (descomposición)

**Prompt (secuencia de 4 pasos):**
1. *"Del PRD, extrae las épicas que agrupan las funciones principales."*
2. *"Por cada épica, deriva las user stories en formato estándar, citando la función/UC del PRD del que provienen."*
3. *"Prioriza el conjunto con RICE; muestra Reach/Impact/Confidence/Effort por historia y el cálculo."*
4. *"Ensambla el backlog ordenado y, para el top, genera la ficha completa con AC Gherkin (happy + error + edge)."*

**Salida real (extracto):**
> **Épicas:** E1 Vacantes, E2 Sourcing, E3 Pipeline & IA, E4 Entrevistas, E5 Plataforma.
> **E3 → US-08 Scoring** | Reach 8 · Impact 3 · Conf 0.7 · Effort 13 → **RICE 1.29**
> *(Cobertura completa por épica; RICE explícito y por tanto auditable.)*

**Diagnóstico:** la **descomposición fuerza cobertura** (no se deja épicas fuera) y **trazabilidad explícita**. El RICE razonado paso a paso es **defendible** ante stakeholders. Coste: más turnos/tokens. Riesgo: ligera inconsistencia de formato entre lotes de stories generados en pasos distintos.

### Enfoque D — Few-shot + framework + autocrítica (critique-and-revise)

**Prompt (resumen):** *"Te doy UNA historia de ejemplo perfectamente formateada [ficha US-08 completa]. Genera el resto siguiendo EXACTAMENTE ese formato. Puntúa cada una con RICE. Después, actúa como Principal PM revisando el backlog: señala qué historias violan algún criterio INVEST y corrígelas (divídelas si son demasiado grandes)."*

**Salida real (extracto):**
> *(Genera 13 fichas con formato idéntico al ejemplo.)*
> **Autocrítica:** "US-08 viola **S** (Small): 13 SP no caben en un sprint. Recomendación: dividir en scoring backend, explicación/UI y eval de fairness." → *aplica nota de división.*

**Diagnóstico:** el *few-shot* **ancla el formato** (máxima consistencia) y la **autocrítica caza errores propios del modelo** (INVEST, tamaño) que B y C dejan pasar. Es el más cercano a "listo para sprint". Coste: depende de un buen ejemplo inicial y de un segundo pase.

### 6.1 Rúbrica de evaluación

Escala 1–5 (5 = mejor).

| Criterio | A · Zero-shot | B · Rol+PRD+MoSCoW | C · Multi-paso/CoT | D · Few-shot+autocrítica |
|---|:---:|:---:|:---:|:---:|
| Trazabilidad al PRD | 1 | 4 | **5** | 4 |
| Cobertura (épicas/US) | 2 | 3 | **5** | 4 |
| Calidad INVEST | 1 | 3 | 4 | **5** |
| Calidad/justificación de priorización | 1 | 3 | **5** | 4 |
| Consistencia de formato | 2 | 4 | 3 | **5** |
| Accionabilidad (¿lista para sprint?) | 1 | 3 | 4 | **5** |
| Eficiencia (turnos/tokens) | **5** | 4 | 2 | 3 |
| Retoque humano necesario | 1 | 3 | 4 | **4** |
| **TOTAL** | **14** | **27** | **32** | **34** |

### 6.2 🏆 Veredicto y conclusiones

**El mejor resultado no fue un único prompt, sino el híbrido C → D**: descomponer primero (C) para garantizar cobertura por épica, trazabilidad y un RICE auditable; y rematar con la plantilla *few-shot* + autocrítica (D) para uniformar el formato y cazar las violaciones de INVEST (especialmente el *Small*: dividir US-08). **D ganó como prompt individual** (34) por su accionabilidad, pero **alcanza su techo apoyado en el esqueleto que produce C.** El backlog de §4–§5 de este documento es la salida de ese pipeline C→D, revisada a mano.

**Por qué ese enfoque fue efectivo (las 4 palancas):**
1. **Contexto > todo.** El salto A→B (14→27) demuestra que adjuntar el PRD es la mejora individual más grande. La calidad de la salida está dominada por la calidad del contexto (lección 7: *"la calidad del contexto introducido es clave"*).
2. **Descomposición = cobertura.** Pedir épicas antes que historias (C) impide que el modelo se deje funcionalidades enteras del PRD.
3. **Framework explícito = priorización defendible.** Forzar RICE con sus componentes convierte "prioridad: alta" (no auditable) en un número justificable y discutible en refinement.
4. **Autocrítica = calidad sin humano.** Pedir al modelo que revise su propio backlog contra INVEST (D) replica el *critique-and-revise* y eleva la accionabilidad antes de que intervenga una persona.

> **Continuidad con el ejercicio anterior:** estas conclusiones extienden las técnicas que ya documenté en [`prompts.md`](./prompts.md) §7 (role prompting, few-shot estructural, *critique-and-revise*, *output constraints*, *trade-off forcing*). El hallazgo nuevo de este ejercicio es que, para **backlogs**, la **descomposición previa en épicas** (C) es lo que más sube la cobertura, y el **par framework+autocrítica** es lo que más sube la accionabilidad.

**Límite honesto:** ningún enfoque produjo un backlog *final*. Todos requirieron retoque humano: ajustar números RICE a nuestro contexto *design-partner*, decidir la tensión RICE↔MoSCoW de US-08/US-11, y validar que los AC de compliance reflejan el EU AI Act. La IA da una **excelente semilla**; la decisión de producto sigue siendo humana (lección 7 y 8: *"el refinement humano sigue siendo esencial"*).

---

## 7. Tickets de trabajo (US-08 · Scoring IA explicable)

**US elegida:** **US-08 — Scoring IA explicable de candidatos.** Es la más diferencial y técnicamente rica (toca AI Service, Core API, Realtime, datos con `pgvector`, *guardrails* y compliance), y además su tamaño (13 SP) **exige** descomponerla — justo lo que detectó la autocrítica del enfoque D.

Cada ticket sigue los **10 componentes** de la lección 8 (título, descripción, AC, prioridad, estimación, asignación, etiquetas, comentarios, enlaces, historial). Tipos: *feature*, *tarea técnica*, *spike*.

```mermaid
flowchart LR
  T1["TCK-08.1\nAPI orquestación"] --> T2["TCK-08.2\nScoring Skill (LLM)"]
  T0["TCK-08.0\nSpike: prompt+eval"] --> T2
  T2 --> T3["TCK-08.3\nGuardrails + caché"]
  T1 --> T4["TCK-08.4\nMigración ai_scores"]
  T2 --> T5["TCK-08.5\nUI ranking + explicación"]
  T2 --> T6["TCK-08.6\nFairness + override (EU AI Act)"]
  T5 --> T7["TCK-08.7\nQA E2E + carga"]
  T6 --> T7
```

---

### TCK-08.0 — [SPIKE] Diseño y evaluación del prompt de scoring

- **Tipo:** Investigación (spike) · **Descripción / propósito:** reducir la incertidumbre (Confidence 0.7) antes de construir. Definir el prompt de scoring, el JSON schema de salida (`score`, `signals`, `explanation`) y un *golden set* de ~30 pares candidato/puesto etiquetados por un recruiter humano para medir calidad y *fairness*.
- **Detalles específicos:** comparar 2–3 modelos vía *Model Router*; medir correlación score↔decisión humana; medir disparidad por grupo demográfico.
- **Criterios de aceptación:**
  - Documento con el prompt v1, el schema y el golden set commiteado en el *Prompt Registry*.
  - Línea base de métricas: correlación ≥ 0.6 con el juicio humano en el golden set; disparidad por grupo medida y reportada.
- **Prioridad:** Crítica (bloquea TCK-08.2). · **Estimación:** 3 SP (~2 días). · **Asignado a:** AI/ML Eng + 1 Recruiter (etiquetado).
- **Etiquetas:** `ai-service` `spike` `eval` `US-08` `Sprint 3`
- **Comentarios:** si la correlación base < 0.5, replantear alcance (quizá ranking semántico antes que score 0–100).
- **Enlaces:** [PRD §7 AI Service](./LTI-FV.md#7-diagrama-c4--componente-ai-service) · US-08.
- **Historial:** `30/05/2026` Creado por FV.

---

### TCK-08.1 — [Backend] Endpoint de scoring y orquestación a AI Service

- **Tipo:** Feature (backend) · **Propósito:** exponer la acción "Score all applicants" desde la Core API y orquestar las llamadas (gRPC) al AI Service por candidato del lote.
- **Detalles específicos:** `POST /jobs/:jobId/score-applicants` (lote) y `POST /applications/:id/score` (individual); encolado en Worker (BullMQ) para lotes grandes; control de concurrencia y rate-limit hacia el AI Service.
- **Criterios de aceptación:**
  - El endpoint valida permisos (recruiter+), encola el lote y responde `202 Accepted` con un job id de seguimiento.
  - Cada candidato puntuado persiste vía TCK-08.4; los fallos individuales no abortan el lote.
  - Pruebas de validación: test de integración con AI Service *mock* (éxito, timeout, schema inválido).
- **Prioridad:** Alta. · **Estimación:** 3 SP. · **Asignado a:** Equipo Backend.
- **Etiquetas:** `backend` `api` `worker` `US-08` `Sprint 3`
- **Comentarios:** definir el comportamiento si la vacante tiene > 500 candidatos (paginar el lote).
- **Enlaces:** PRD §6.2 (Core API, Worker). · Depende de: TCK-08.4.
- **Historial:** `30/05/2026` Creado por FV.

---

### TCK-08.2 — [AI Service] Candidate Scoring Skill

- **Tipo:** Feature (AI) · **Propósito:** implementar el *skill* que, dado `job + candidate + resume`, devuelve `{score 0–100, signals{pros,cons,skill_match}, explanation}` validado contra schema.
- **Detalles específicos:** integra *Prompt Registry* (versión `prod`), *Model Router* (marca `pii=true` → modelo conforme), y *Semantic Cache*. Salida estructurada con *function calling* / JSON schema.
- **Criterios de aceptación:**
  - Dado un par válido, devuelve un score con explicación y `skill_match ∈ [0,1]`.
  - El `model_version` usado se incluye siempre en la respuesta.
  - Si el LLM devuelve JSON inválido, reintenta 1 vez y, si falla, lanza error tipado (no devuelve score sin explicación) → soporta el Escenario 4 de US-08.
- **Prioridad:** Crítica. · **Estimación:** 5 SP. · **Asignado a:** AI/ML Eng.
- **Etiquetas:** `ai-service` `llm` `prompt-registry` `US-08` `Sprint 3`
- **Comentarios:** usar la salida del spike TCK-08.0 como prompt base.
- **Enlaces:** PRD §7.3/§7.5 (Scoring Skill, flujo de secuencia). · Depende de: TCK-08.0.
- **Historial:** `30/05/2026` Creado por FV.

---

### TCK-08.3 — [AI Service] Guardrails y caché semántica

- **Tipo:** Tarea técnica · **Propósito:** garantizar fiabilidad y privacidad: redacción de PII en logs, validación de output, detección de *prompt injection*, y caché por similitud de embedding para ahorrar coste/latencia.
- **Detalles específicos:** los CV contienen PII (GDPR); las trazas no deben almacenar datos personales en claro. Caché con *hit* por similitud del embedding (prompt+contexto).
- **Criterios de aceptación:**
  - Ningún log del AI Service contiene email/teléfono/nombre en claro (test automatizado de redacción).
  - Una segunda solicitud equivalente se resuelve desde caché (verificable por métrica de *cache hit*).
  - Un intento de *prompt injection* en el texto del CV no altera el formato de salida.
- **Prioridad:** Alta. · **Estimación:** 3 SP. · **Asignado a:** AI/ML Eng.
- **Etiquetas:** `ai-service` `security` `privacy` `cache` `US-08` `Sprint 3`
- **Comentarios:** la caché debe invalidarse si cambia el `model_version` o el prompt de `prod`.
- **Enlaces:** PRD §7.4 (Guardrails, Semantic Cache). · Depende de: TCK-08.2.
- **Historial:** `30/05/2026` Creado por FV.

---

### TCK-08.4 — [Datos] Migración y persistencia de `AI_SCORE`

- **Tipo:** Tarea técnica · **Propósito:** crear la tabla `ai_scores` y persistir score, señales (JSON), explicación y `model_version` por aplicación.
- **Detalles específicos:** migración idempotente; índice por `application_id`; relación 1—N (histórico de scores por re-ejecución, no sobrescribir).
- **Criterios de aceptación:**
  - La migración crea la tabla según el modelo del PRD y corre en CI sin romper el esquema multi-tenant (RLS por `organization_id`).
  - Re-puntuar a un candidato crea un nuevo registro y conserva el anterior (auditoría).
- **Prioridad:** Alta. · **Estimación:** 2 SP. · **Asignado a:** Equipo Backend.
- **Etiquetas:** `database` `migration` `multi-tenant` `US-08` `Sprint 3`
- **Comentarios:** confirmar retención: ¿cuánto tiempo guardamos scores de candidatos rechazados? (input de Legal/GDPR).
- **Enlaces:** PRD §5 (entidad `AI_SCORE`).
- **Historial:** `30/05/2026` Creado por FV.

---

### TCK-08.5 — [Frontend] Ranking de candidatos y panel de explicación

- **Tipo:** Feature (UI) · **Propósito:** mostrar la lista ordenada por score y, al abrir un candidato, el panel de explicación (señales pros/cons, `skill_match`, texto).
- **Detalles específicos:** estado de carga durante el scoring del lote (puede tardar); *empty state* "sin puntuar"; badge visual del score con color por tramo.
- **Criterios de aceptación:**
  - Tras lanzar el scoring, la lista se reordena por score y cada tarjeta muestra el valor.
  - El panel de detalle muestra pros, cons y `skill_match` de forma legible (Escenario 1 de US-08).
  - Un candidato "sin puntuar" se muestra como tal, nunca con score 0 engañoso.
- **Prioridad:** Alta. · **Estimación:** 3 SP. · **Asignado a:** Equipo Frontend.
- **Etiquetas:** `frontend` `ux` `US-08` `Sprint 4`
- **Comentarios:** coordinar con Diseño el código de color de los tramos de score (evitar rojo/verde puro por accesibilidad).
- **Enlaces:** US-08 AC 1. · Depende de: TCK-08.2.
- **Historial:** `30/05/2026` Creado por FV.

---

### TCK-08.6 — [Compliance/IA] Override auditado, alerta de sesgo y eval de fairness

- **Tipo:** Feature (compliance) · **Propósito:** cumplir EU AI Act (sistema de alto riesgo): *human-in-the-loop*, trazabilidad de decisiones y monitorización de *fairness*.
- **Detalles específicos:** registrar cada decisión como humana / IA-asistida / override; calcular disparidad por grupo en el lote y alertar sobre umbral; integrar el *Eval Harness* con el golden set del spike.
- **Criterios de aceptación:**
  - Un override humano queda registrado con autor, timestamp y score IA original (Escenario 2 de US-08).
  - Si la disparidad por género supera el umbral, se muestra alerta y se bloquean acciones masivas hasta confirmación (Escenario 3).
  - El *Eval Harness* corre sobre el golden set y reporta métricas de fairness en cada cambio de prompt/modelo.
- **Prioridad:** Crítica (requisito regulatorio). · **Estimación:** 5 SP. · **Asignado a:** AI/ML Eng + Backend.
- **Etiquetas:** `compliance` `eu-ai-act` `fairness` `audit` `US-08` `Sprint 4`
- **Comentarios:** validar el umbral de disparidad con Legal; documentar para auditoría externa (SOC2/EU AI Act).
- **Enlaces:** PRD §6.4 (Compliance), §7.4 (Eval Harness), §9 (riesgos #2/#3). · Depende de: TCK-08.2, TCK-08.4.
- **Historial:** `30/05/2026` Creado por FV.

---

### TCK-08.7 — [QA] Pruebas E2E, golden set y carga

- **Tipo:** Tarea técnica (QA) · **Propósito:** validar el flujo extremo a extremo y los RNF.
- **Detalles específicos:** E2E SPA→API→AI→DB; regresión contra el golden set; prueba de carga (lote de 200 candidatos) midiendo P95.
- **Criterios de aceptación:**
  - Suite E2E cubre happy path + override + alerta de sesgo + error de schema (los 4 escenarios de US-08).
  - El scoring de 200 candidatos cumple el SLA acordado y no degrada el P95 de lectura del pipeline (< 300ms) para otros usuarios.
  - El golden set se ejecuta en CI y falla el build si la calidad cae por debajo de la línea base del spike.
- **Prioridad:** Alta. · **Estimación:** 3 SP. · **Asignado a:** QA + Backend.
- **Etiquetas:** `qa` `e2e` `performance` `US-08` `Sprint 4`
- **Comentarios:** datos de prueba sintéticos (no usar CVs reales con PII en entornos de test).
- **Enlaces:** US-08 AC 1–4. · Depende de: TCK-08.5, TCK-08.6.
- **Historial:** `30/05/2026` Creado por FV.

---

## 8. Estimación de esfuerzo

### 8.1 Metodología

- **Unidad:** *story points* (SP), escala **Fibonacci** (1, 2, 3, 5, 8, 13, 21). Mide complejidad/esfuerzo/incertidumbre **relativos**, no horas absolutas (lección 8).
- **Técnica:** **Planning Poker** — cada miembro estima a ciegas; las divergencias (p.ej. 5 vs 13) se debaten y reconvergen. Capturo aquí el **resultado de consenso**.
- **Anclas de calibración:** US-01 (CRUD simple con validación) = **3 SP** (ancla baja); US-00 (auth + RLS + RBAC) = **8 SP** (ancla alta de complejidad de plataforma).
- **Mapeo a tallas de camiseta:** XS=1 · S=2–3 · M=5 · L=8 · XL=13.

### 8.2 Estimación de las User Stories

| ID | User Story | SP | Talla | Racional de la estimación |
|----|-----------|:--:|:-----:|---------------------------|
| US-01 | Crear borrador de vacante | 3 | S | CRUD + validaciones; sin integraciones. **(ancla)** |
| US-03 | Aprobación por HM | 3 | S | Máquina de estados simple + notificación. |
| US-02 | Copy IA + sesgo | 5 | M | 1 llamada LLM + UI de aceptación + degradación. |
| US-05 | Career site + aplicar | 5 | M | Página pública SSR + subida de fichero + dedupe. |
| US-06 | Parseo de CV | 5 | M | Worker + parsing + OCR fallback + embedding. |
| US-07 | Pipeline kanban | 5 | M | Drag&drop + caché de lectura; UI con estado. |
| US-10 | Mover etapa + workflow | 5 | M | Motor de reglas MVP + envío idempotente. |
| US-12 | Scorecards + feedback IA | 5 | M | Formulario por competencias + 1 skill de redacción. |
| US-00 | Auth + multi-tenant + RBAC | 8 | L | OAuth + RLS + RBAC + test de fuga. **(ancla)** |
| US-04 | Publicación multicanal | 8 | L | N adaptadores + fallos parciales + idempotencia. |
| US-09 | Colaboración real-time | 8 | L | WebSockets, presencia, reconexión, menciones. |
| US-08 | **Scoring IA explicable** ⭐ | 13 | XL | LLM estructurado + guardrails + compliance + evals. **→ se divide en tickets.** |
| US-11 | Scheduling agéntico | 13 | XL | Agente multi-paso + calendars + transaccionalidad. |
| | **TOTAL** | **86** | | |

> **Por qué US-08 y US-11 = 13 (no más):** un 13 es la señal de "demasiado grande para un sprint, **divídela**" (la *S* de INVEST). US-08 se desglosa en §7 y la suma de sus tickets (ver 8.3) lo confirma.

### 8.3 Estimación de los tickets de US-08 (validación del 13)

| Ticket | Tipo | SP | Horas aprox. |
|--------|------|:--:|:------------:|
| TCK-08.0 | Spike (prompt + eval) | 3 | ~16h |
| TCK-08.1 | Backend (API/orquestación) | 3 | ~16h |
| TCK-08.2 | AI (Scoring Skill) | 5 | ~24h |
| TCK-08.3 | AI (Guardrails + caché) | 3 | ~16h |
| TCK-08.4 | Datos (migración) | 2 | ~10h |
| TCK-08.5 | Frontend (ranking + explicación) | 3 | ~16h |
| TCK-08.6 | Compliance (fairness + override) | 5 | ~24h |
| TCK-08.7 | QA (E2E + carga) | 3 | ~16h |
| | **TOTAL** | **27** | **~138h** |

> **Lectura del desglose:** al descomponer, la US "explota" de 13 a **27 SP**. Es normal y **sano**: el detalle revela trabajo (spike, guardrails, compliance, QA) que la estimación de alto nivel comprime. La conclusión de planificación es clara: **US-08 no es un sprint, es un mini-épico** que ocupa S3–S4. La conversión a horas es orientativa (1 SP ≈ 5–6h para este equipo); en la práctica se sigue planificando por SP.

### 8.4 Nota — recalibración por IA y proyección de fechas

- **Velocidad asistida por IA (lección 8):** equipos con *coding* asistido (Cursor/Copilot/Claude Code) reportan 3×–5× en ciertas tareas. **No** se debe inflar la escala (un 5 sigue siendo un 5 relativo); lo que cambia es la **velocidad** (SP/sprint), que se mide empíricamente tras 2–3 sprints. Conviene complementar SP con *throughput* y *cycle time*.
- **Monte Carlo (cuando haya velocidad real):** con 86 SP de backlog, una vez tengamos las velocidades de los primeros sprints, se simula (10.000 iteraciones, muestreando velocidades pasadas) la distribución de sprints hasta completar y se da un intervalo de confianza al 95% — en lugar de una fecha única falsamente precisa. Hoy, **pre-velocidad**, cualquier fecha sería ficción; la estimación honesta es "≈ 6–7 sprints" derivada del reparto por sprint de §5.2, a revisar con datos reales.

---

## 9. Conclusiones

1. **Trazabilidad de punta a punta:** las 13 User Stories y sus tickets se anclan a funciones, casos de uso y entidades concretas del PRD. No hay nada en el backlog que no estuviera en el diseño.
2. **El método de prompting importa tanto como el modelo:** la diferencia entre un backlog inservible (enfoque A, 14/40) y uno casi listo para sprint (D, 34/40) fue **sólo** la estrategia de prompting. La mayor palanca individual fue **inyectar el PRD como contexto**; la combinación ganadora fue **descomponer (C) y luego pulir con few-shot + autocrítica (D)**.
3. **RICE + MoSCoW se complementan:** RICE ordena objetivamente pero penaliza las apuestas estratégicas caras; MoSCoW las rescata. La decisión de mantener US-08 como **Must** pese a su RICE bajo **es** la decisión de producto, y queda explícita.
4. **La IA acelera, el criterio decide:** todos los enfoques produjeron una excelente semilla, pero ninguno entregó un backlog final sin revisión humana (números RICE de nuestro contexto, tensiones de prioridad, AC de compliance EU AI Act). El valor del PM/BA no desaparece: se desplaza del *mecanografiado* al *criterio*.

---

