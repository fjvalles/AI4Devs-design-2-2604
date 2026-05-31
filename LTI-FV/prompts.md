# Prompts utilizados — Backlog de Producto (FV)


## 1. Experimentación: 4 estrategias para generar el backlog

El objetivo fue idéntico en los cuatro casos (*"generar el backlog priorizado de LTI desde el PRD"*); lo único que varió fue la **estrategia de prompting**. Mismo modelo y misma sesión, para que la comparación sea limpia.

### 1.A — Zero-shot ingenuo (línea base / control)

```text
Genera un backlog de producto para un ATS llamado LTI con sus user stories
priorizadas.
```

**Para qué:** establecer una línea base. **Resultado:** genérico, intercambiable con cualquier ATS, sin trazabilidad al PRD, sin AC, prioridad afirmada sin justificar. (Rúbrica: 14/40.)

### 1.B — Rol + contexto (PRD) + esquema de salida + MoSCoW

```text
Actúa como un Product Owner senior con experiencia en ATS y metodologías ágiles.
Te adjunto el PRD del producto LTI [adjuntar LTI-FV.md].

Genera el backlog de user stories del MVP. Para cada una:
- Formato estándar: "Como [rol], quiero [acción] para [beneficio]".
- Criterios de aceptación en Given/When/Then (incluye happy path, error y edge case).
- Clasificación MoSCoW (Must/Should/Could/Won't) con una frase de justificación.
- Trazabilidad: indica de qué función o caso de uso del PRD proviene.

Devuélvelo como una tabla resumen + una ficha por historia.
```

**Para qué:** el salto de calidad real. **Resultado:** stories ancladas al PRD y bien formateadas, pero MoSCoW no ordena dentro de un bucket y olvida compliance si no se pide. (Rúbrica: 27/40.)

### 1.C — Multi-paso / Chain-of-Thought (descomposición en 4 turnos)

```text
# Turno 1
A partir del PRD adjunto de LTI, extrae las ÉPICAS que agrupan sus funciones
principales. Para cada épica: nombre, descripción y qué funciones/casos de uso
del PRD cubre.

# Turno 2
Por cada épica, deriva las user stories en formato estándar. En cada una, cita
explícitamente la función (Func. N) o el caso de uso (UC-0X) del PRD del que
proviene. No dejes ninguna función principal sin cubrir.

# Turno 3
Prioriza TODO el conjunto con el framework RICE. Muestra una tabla con
Reach (1-10), Impact (0.25/0.5/1/2/3), Confidence (0-1), Effort (en story points)
y el cálculo RICE = (R x I x C) / E por historia. Asume fase "design partners".

# Turno 4
Ensambla el backlog ordenado por prioridad de ejecución (ajustando RICE por
dependencias). Para las historias del top, genera la ficha completa con
criterios de aceptación en Given/When/Then (happy + error + edge).
```

**Para qué:** forzar cobertura y una priorización auditable. **Resultado:** la mejor trazabilidad y cobertura; RICE defendible paso a paso; más caro en turnos/tokens y con leve deriva de formato entre lotes. (Rúbrica: 32/40.)

### 1.D — Few-shot + framework + autocrítica (critique-and-revise)

```text
Te doy UNA user story de ejemplo perfectamente formateada para LTI [pegar la
ficha completa de US-08 como plantilla de oro].

1) Genera el resto de user stories del MVP siguiendo EXACTAMENTE ese formato
   (mismos campos, mismo orden, mismo nivel de detalle).
2) Puntúa cada una con RICE.
3) Ahora actúa como un Principal Product Manager revisando este backlog en
   refinement: señala qué historias violan algún criterio INVEST (especialmente
   la S de "Small") y corrígelas. Si alguna es demasiado grande para un sprint,
   propón cómo dividirla.
```

**Para qué:** máxima consistencia + que el modelo cace sus propios errores. **Resultado:** el más "listo para sprint"; la autocrítica detectó que US-08 (13 SP) viola *Small* y debe dividirse. (Rúbrica: 34/40 — el mejor prompt individual.)

## 2. Prompt para los tickets de trabajo (US-08)

```text
Toma la user story US-08 (Scoring IA explicable) y aterrízala técnicamente como
en una reunión de planificación de sprint, usando el diseño de arquitectura del
PRD (AI Service, Core API, Realtime, Postgres+pgvector, guardrails, eval harness).

Genera los tickets de trabajo necesarios. Cada ticket DEBE incluir los 10
componentes: título, descripción (propósito + detalles), criterios de aceptación
(con pruebas de validación), prioridad, estimación, asignación (equipo),
etiquetas, comentarios, enlaces/referencias e historial de cambios.

Cubre tipos distintos: al menos un spike de investigación, tareas de backend,
de AI service, de datos, de frontend, de compliance (EU AI Act) y de QA.
Asegura que entre todos los tickets se satisfacen los 4 escenarios de la US.
```

## 3. Prompt para la estimación

```text
Con los tickets de US-08 y las user stories del backlog, estima el esfuerzo:
- Usa story points con escala Fibonacci y explica la técnica (Planning Poker).
- Fija 2 anclas de calibración (una historia simple y una compleja).
- Mapea SP a tallas de camiseta (XS..XL).
- Suma los SP de los tickets de US-08 y compáralos con el 13 estimado a alto
  nivel; comenta la diferencia.
- Añade una nota sobre recalibración por velocidad asistida por IA y cómo usarías
  Monte Carlo para proyectar fechas cuando haya velocidad real.
```

## 4. Conclusión sobre los prompts (qué funcionó mejor y por qué)

El mejor resultado fue el **pipeline híbrido C → D**: descomponer primero en épicas y RICE (C) para garantizar **cobertura y priorización auditable**, y rematar con plantilla *few-shot* + **autocrítica** (D) para **consistencia de formato y cumplimiento de INVEST**. Las cuatro palancas que explican por qué fue efectivo:

1. **Contexto > todo** — adjuntar el PRD fue la mejora individual más grande (A→B, 14→27).
2. **Descomposición = cobertura** — pedir épicas antes que historias evita dejarse funciones fuera.
3. **Framework explícito (RICE) = priorización defendible** — convierte "prioridad: alta" en un número discutible.
4. **Autocrítica = calidad sin humano** — pedir al modelo que revise su backlog contra INVEST eleva la accionabilidad antes del refinement humano.

Esto extiende las técnicas de la Parte 1 (§7): *role prompting*, *few-shot estructural*, *critique-and-revise*, *output constraints* y *trade-off forcing*. El hallazgo específico para **backlogs** es que la **descomposición previa en épicas** es lo que más sube la cobertura, y el **par framework + autocrítica** lo que más sube la accionabilidad. En todos los casos, el *refinement* humano siguió siendo imprescindible (ajustar RICE al contexto, resolver la tensión RICE↔MoSCoW, validar AC de compliance).

