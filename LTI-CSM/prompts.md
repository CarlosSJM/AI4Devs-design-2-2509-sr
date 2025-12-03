# Prompts para Ejercicio LTI - Product Management

## 1. Prompts para Generar User Stories

### Prompt 1.1 - Enfoque Directo
```
Basándote en el documento LTI-CSM-MVP.md, genera 5 user stories para el MVP del ATS LTI siguiendo este formato:

**Como** [tipo de usuario]
**Quiero** [funcionalidad]
**Para** [beneficio/valor]

**Criterios de Aceptación:**
- [Criterio 1]
- [Criterio 2]
- [...]

**Definición de Done:**
- [ ] Código implementado y revisado
- [ ] Tests unitarios escritos y pasando
- [ ] Documentación actualizada
- [ ] Funcionalidad probada en staging
- [ ] Aprobado por Product Owner

Enfócate en las funcionalidades core del MVP: gestión de jobs, pipeline kanban, y colaboración.
```

### Prompt 1.2 - Enfoque Contextual
```
Actúa como un Product Manager experimentado. Has recibido el PRD del proyecto LTI (un ATS moderno para startups) y necesitas crear user stories para el equipo de desarrollo.

Contexto del proyecto:
- Es un MVP enfocado en simplicidad
- Target: Startups de 10-200 empleados
- Debe competir por facilidad de uso, no por features

Lee el documento LTI-CSM-MVP.md y genera user stories que:
1. Cubran las 5 funciones principales del MVP
2. Sigan el formato estándar con criterios de aceptación claros
3. Sean lo suficientemente pequeñas para completarse en un sprint
4. Incluyan consideraciones de UX dado nuestro diferenciador

Prioriza historias que aporten valor inmediato al usuario final.
```

### Prompt 1.3 - Enfoque Colaborativo
```
Imagina que estás en una sesión de refinamiento con el equipo de LTI. El CEO te ha compartido el documento LTI-CSM-MVP.md y necesitas transformar esas funcionalidades en user stories trabajables.

Para cada historia:
- Piensa en el journey completo del usuario
- Considera edge cases básicos
- Incluye criterios de aceptación medibles
- Asegúrate de que la historia entregue valor independiente

Genera las historias más críticas para lanzar el MVP, considerando que tenemos 3 meses de desarrollo y queremos algo usable en producción lo antes posible.

Usa el formato estándar de user story e incluye notas sobre dependencias técnicas si las hay.
```

## 2. Prompts para Generar Product Backlog

### Prompt 2.1 - Backlog con Value vs Effort
```
Toma las user stories generadas anteriormente y organízalas en un Product Backlog usando la matriz Value vs Effort.

Para cada historia:
1. Asigna un valor de negocio (Alto/Medio/Bajo) considerando:
   - Impacto en la adquisición de usuarios
   - Diferenciación vs competencia
   - Criticidad para el MVP

2. Asigna un esfuerzo estimado (Alto/Medio/Bajo) considerando:
   - Complejidad técnica
   - Dependencias
   - Incertidumbre

3. Organiza el backlog en:
   - **Quick Wins** (Alto valor, Bajo esfuerzo) → Sprint 1
   - **Major Projects** (Alto valor, Alto esfuerzo) → Sprint 2-3
   - **Fill Ins** (Bajo valor, Bajo esfuerzo) → Sprint 3-4
   - **Nice to Have** (Bajo valor, Alto esfuerzo) → Futuro

Agrupa las historias en épicas y define un objetivo para cada sprint.
```

### Prompt 2.2 - Backlog Orientado a Releases
```
Crea un Product Backlog para LTI organizando las user stories en releases/sprints de 2 semanas.

Estructura:
- **Release 1.0 - MVP Básico** (Sprints 1-3)
  - Épica: [Nombre]
    - US: [Historia]
    - Prioridad: [1-5]
    - Valor: [puntos]
    - Esfuerzo: [puntos]

Para priorizar usa estos criterios:
- Dependencias técnicas (qué debe construirse primero)
- Valor para early adopters
- Complejidad incremental
- Riesgo técnico

Incluye al menos 3 épicas principales y distribuye las historias de manera que cada sprint entregue valor funcional.
```

### Prompt 2.3 - Backlog con Método Híbrido
```
Genera un Product Backlog para LTI combinando diferentes técnicas de priorización:

1. Primero, identifica las épicas principales del MVP
2. Para cada épica, lista las user stories asociadas
3. Aplica esta evaluación a cada historia:
   - **Valor de Negocio** (1-5): ¿Qué tan crítico es para cerrar la primera venta?
   - **Urgencia** (1-5): ¿Qué tan pronto lo necesitan los usuarios?
   - **Esfuerzo** (S/M/L): Complejidad de implementación
   - **Riesgo** (1-5): Incertidumbre técnica o de producto

4. Calcula un score: (Valor × Urgencia) / (Esfuerzo × Riesgo)
5. Organiza en sprints de 2 semanas basándote en:
   - Score calculado
   - Dependencias lógicas
   - Balance de carga del equipo

Presenta el backlog en formato tabla y luego en vista de sprints.
```

## 3. Prompts para Descomponer en Tickets Técnicos

### Prompt 3.1 - Descomposición Simple
```
Toma la siguiente user story del backlog de LTI: [INSERTAR USER STORY SELECCIONADA]

Descomponla en tickets técnicos de desarrollo con:
- Título descriptivo
- Descripción breve de la tarea
- Criterios de aceptación técnicos
- Consideraciones de implementación
- Definición de Done

Mantén el nivel de detalle técnico bajo, enfocándote en QUÉ hacer más que en CÓMO hacerlo. Los tickets deben ser lo suficientemente claros para que un desarrollador entienda el alcance.

Considera la arquitectura propuesta: Next.js + Supabase + Tailwind.
```

### Prompt 3.2 - Descomposición por Capas
```
Para la user story seleccionada de LTI, genera tickets técnicos organizados por capas:

**Frontend Tasks:**
- Componentes UI necesarios
- Páginas/rutas a crear
- Integraciones con el backend

**Backend Tasks:**
- Endpoints API a desarrollar
- Modelos de datos/migraciones
- Lógica de negocio

**Infraestructura/DevOps:**
- Configuraciones necesarias
- Integraciones con servicios externos

Para cada ticket incluye:
- Descripción clara
- Entregables esperados
- Criterios de aceptación
- Notas sobre mejores prácticas

Asume que usamos el stack: Next.js, Supabase, Prisma, Tailwind.
```

### Prompt 3.3 - Descomposición Ágil
```
Actúa como un Tech Lead en una sesión de planning. Necesitas descomponer esta user story de LTI en tareas técnicas manejables.

User Story: [INSERTAR HISTORIA]

Genera tickets que:
1. Puedan completarse en 1-3 días
2. Sean independientes o tengan dependencias claras
3. Incluyan criterios de aceptación verificables
4. Consideren tanto happy path como casos edge básicos

Formato para cada ticket:
**[TIPO] Título**
- **Descripción**: Qué se necesita hacer
- **Criterios de Aceptación**:
  - [ ] Criterio 1
  - [ ] Criterio 2
- **Consideraciones**: Notas técnicas relevantes
- **Dependencias**: Si aplica

Tipos: [Frontend], [Backend], [Database], [Integration], [Testing]
```

## 4. Prompts para Estimación de Esfuerzo

### Prompt 4.1 - Estimación con T-Shirt Sizes
```
Revisa los tickets técnicos generados para la user story de LTI y asigna estimaciones usando tallas de camiseta.

Para cada ticket evalúa:
- **Complejidad técnica**: ¿Qué tan difícil es la implementación?
- **Esfuerzo**: ¿Cuánto tiempo de desarrollo requiere?
- **Riesgo**: ¿Hay incertidumbre o dependencias externas?
- **Scope**: ¿Qué tan grande es el cambio?

Asigna tallas:
- **XS** (Extra Small): < 4 horas, tarea trivial
- **S** (Small): 4-8 horas, tarea simple
- **M** (Medium): 1-2 días, complejidad moderada
- **L** (Large): 3-5 días, tarea compleja
- **XL** (Extra Large): > 5 días, considerar dividir

Convierte las tallas a story points (XS=1, S=2, M=3, L=5, XL=8) y proporciona un resumen del esfuerzo total de la historia.
```

### Prompt 4.2 - Planning Poker Simulado
```
Imagina una sesión de Planning Poker para los tickets de LTI. Para cada ticket:

1. **Primera ronda**: Estima basándote solo en la descripción
2. **Discusión**: Identifica aspectos que podrían cambiar la estimación
3. **Segunda ronda**: Ajusta la estimación considerando:
   - Complejidad del código
   - Necesidad de investigación
   - Testing requerido
   - Riesgo de cambios

Usa la escala Fibonacci para story points: 1, 2, 3, 5, 8, 13

Para tickets > 8 puntos, sugiere cómo dividirlos.

Proporciona:
- Estimación inicial
- Consideraciones discutidas
- Estimación final
- Justificación del cambio (si aplica)
```

### Prompt 4.3 - Estimación Holística
```
Analiza los tickets técnicos de la user story de LTI y proporciona estimaciones considerando múltiples dimensiones:

Para cada ticket evalúa (1-5):
- **Complejidad Técnica**: Dificultad de implementación
- **Esfuerzo de Desarrollo**: Tiempo de codificación
- **Riesgo/Incertidumbre**: Factores desconocidos
- **Impacto en el Sistema**: Qué tanto afecta otras partes

Formula: Story Points = (Complejidad + Esfuerzo + Riesgo) × (Impacto / 3)

Redondea al número Fibonacci más cercano: 1, 2, 3, 5, 8, 13

Incluye:
- Desglose de puntuación por dimensión
- Story points finales
- Sugerencias para mitigar riesgos identificados
- Tiempo estimado total para la historia completa
```

## 5. Prompt Maestro - Todo en Uno

### Prompt Integral para Todo el Ejercicio
```
Actúa como un Product Manager Senior trabajando en el proyecto LTI, un ATS moderno para startups. Basándote en el documento LTI-CSM-MVP.md, necesito que realices las siguientes tareas:

## 1. GENERACIÓN DE USER STORIES
Crea 5 user stories clave para el MVP siguiendo el formato:
- Como [usuario], quiero [funcionalidad], para [beneficio]
- Criterios de aceptación claros y medibles
- Definición de Done estándar

## 2. PRODUCT BACKLOG
Organiza las historias en un backlog para 3 sprints de 2 semanas:
- Usa la matriz Value vs Effort para priorizar
- Agrupa en épicas coherentes
- Define un objetivo claro por sprint
- Asegura que cada sprint entregue valor funcional

## 3. DESCOMPOSICIÓN TÉCNICA
Selecciona la historia más prioritaria y descomponla en tickets:
- Mantén detalle técnico bajo
- Incluye criterios de aceptación técnicos
- Considera el stack: Next.js, Supabase, Tailwind
- Asegura que los tickets sean independientes

## 4. ESTIMACIÓN
Estima cada ticket usando T-shirt sizes:
- Evalúa complejidad, esfuerzo, riesgo y alcance
- Convierte a story points (XS=1, S=2, M=3, L=5, XL=8)
- Proporciona el total de puntos para la historia

Entrega todo en formato markdown, listo para documentar.
```

## Notas de Uso

1. **Para mejores resultados con Claude**:
   - Proporciona el contenido completo de LTI-CSM-MVP.md
   - Sé específico sobre qué user story seleccionar para descomponer
   - Pide clarificaciones si las estimaciones parecen muy altas o bajas

2. **Experimentación recomendada**:
   - Prueba primero los prompts individuales (1.1, 2.1, 3.1, 4.1)
   - Luego prueba las variaciones más complejas
   - Finalmente usa el prompt maestro para comparar

3. **Criterios para evaluar qué prompt funcionó mejor**:
   - Claridad y completitud de las respuestas
   - Coherencia con el PRD original
   - Realismo de las estimaciones
   - Utilidad práctica del backlog generado