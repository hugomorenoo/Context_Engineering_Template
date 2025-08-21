# Plantilla de Context Engineering

Una plantilla completa para empezar con **Context Engineering**: la disciplina de diseñar el contexto para que los asistentes de código con IA tengan la información necesaria y puedan completar el trabajo de extremo a extremo.

> **Context Engineering es 10× mejor que prompt engineering y 100× mejor que “vibe coding”.**

## 🚀 Inicio rápido

```bash
# 1. Clona esta plantilla
git clone https://github.com/coleam00/Context-Engineering-Intro.git
cd Context-Engineering-Intro

# 2. Configura las reglas del proyecto (opcional; se incluye plantilla)
# Edita CLAUDE.md para añadir tus pautas específicas

# 3. Añade ejemplos (muy recomendado)
# Coloca ejemplos relevantes en la carpeta examples/

# 4. Crea tu petición inicial de funcionalidad
# Edita INITIAL.md con los requisitos de tu feature

# 5. Genera un PRP (Product Requirements Prompt) completo
# En Claude Code, ejecuta:
/generate-prp INITIAL.md

# 6. Ejecuta el PRP para implementar tu feature
# En Claude Code, ejecuta:
/execute-prp PRPs/tu-nombre-de-feature.md
```

## 📚 Índice

- [¿Qué es Context Engineering?](#qué-es-context-engineering)
- [Estructura de la plantilla](#estructura-de-la-plantilla)
- [Guía paso a paso](#guía-paso-a-paso)
- [Cómo escribir INITIAL.md efectivos](#cómo-escribir-initialmd-efectivos)
- [Flujo de trabajo del PRP](#flujo-de-trabajo-del-prp)
- [Uso eficaz de ejemplos](#uso-eficaz-de-ejemplos)
- [Buenas prácticas](#buenas-prácticas)

## ¿Qué es Context Engineering?

Context Engineering representa un cambio de paradigma frente al prompt engineering:

### Prompt Engineering vs Context Engineering

**Prompt Engineering:**
- Se centra en redacción ingeniosa y formulaciones específicas.
- Limitado a cómo formulas la tarea.
- Es como dar una **nota adhesiva**.

**Context Engineering:**
- Un sistema completo para proporcionar **contexto exhaustivo**.
- Incluye documentación, ejemplos, reglas, patrones y validación.
- Es como escribir un **guion completo** con todos los detalles.

### Por qué importa

1. **Reduce fallos de IA**: la mayoría de fallos no son del modelo, sino de **contexto insuficiente**.
2. **Asegura consistencia**: la IA sigue tus patrones y convenciones.
3. **Permite features complejos**: con buen contexto, maneja implementaciones multi-paso.
4. **Auto-corrección**: bucles de validación permiten que la IA arregle sus propios errores.

## Estructura de la plantilla

```
context-engineering-intro/
├── .claude/
│   ├── commands/
│   │   ├── generate-prp.md    # Genera PRPs completos
│   │   └── execute-prp.md     # Ejecuta PRPs para implementar features
│   └── settings.local.json    # Permisos de Claude Code
├── PRPs/
│   ├── templates/
│   │   └── prp_base.md        # Plantilla base de PRPs
│   └── EXAMPLE_multi_agent_prp.md  # Ejemplo completo de PRP
├── examples/                  # Ejemplos de código (crítico)
├── CLAUDE.md                  # Reglas globales del asistente
├── INITIAL.md                 # Plantilla de requisitos de feature
├── INITIAL_EXAMPLE.md         # Ejemplo de feature
└── README.md                  # Este archivo
```

Esta plantilla no se centra en RAG y herramientas aún, porque hay más material planeado para eso.

## Guía paso a paso

### 1. Configura reglas globales (CLAUDE.md)

`CLAUDE.md` contiene reglas de proyecto que la IA seguirá en cada conversación. La plantilla incluye:

- **Conciencia de proyecto**: leer docs de planificación, revisar tareas.
- **Estructura de código**: límites de tamaño de archivo, organización de módulos.
- **Requisitos de testing**: patrones de unit tests, expectativas de cobertura.
- **Convenciones de estilo**: preferencias de lenguaje, formateo.
- **Estándares de documentación**: formatos de docstring, prácticas de comentarios.

**Puedes usar la plantilla tal cual o personalizarla.**

### 2. Crea tu petición inicial (INITIAL.md)

Edita `INITIAL.md` para describir lo que quieres construir:

```markdown
## FEATURE:
[Describe qué quieres construir — sé específico con funcionalidad y requisitos]

## EXAMPLES:
[Lista archivos de ejemplo en la carpeta examples/ y explica cómo usarlos]

## DOCUMENTATION:
[Incluye enlaces a documentación, APIs o recursos MCP]

## OTHER CONSIDERATIONS:
[Menciona gotchas, requisitos específicos o cosas que la IA suele pasar por alto]
```

**Consulta `INITIAL_EXAMPLE.md` como ejemplo completo.**

### 3. Genera el PRP

Los PRPs (Product Requirements Prompts) son **planos de implementación** que incluyen:

- Contexto y documentación completa.
- Pasos de implementación con validación.
- Estrategias de manejo de errores.
- Requisitos de tests.

Ejecuta en Claude Code:
```bash
/generate-prp INITIAL.md
```

**Nota:** Los comandos se definen en `.claude/commands/`. Puedes ver su contenido:
- `.claude/commands/generate-prp.md` — cómo investiga y crea PRPs.
- `.claude/commands/execute-prp.md` — cómo implementa features desde PRPs.

La variable `$ARGUMENTS` recibe lo que pases tras el nombre del comando (p. ej., `INITIAL.md` o `PRPs/tu-feature.md`).

Este comando:
1. Lee tu petición de feature.
2. Investiga patrones en tu repo.
3. Busca documentación relevante.
4. Crea un PRP en `PRPs/tu-nombre-de-feature.md`.

### 4. Ejecuta el PRP

Cuando esté generado, ejecútalo:

```bash
/execute-prp PRPs/tu-nombre-de-feature.md
```

El asistente de código:
1. Lee todo el contexto del PRP.
2. Crea un plan de implementación detallado.
3. Ejecuta cada paso con validación.
4. Corre tests y corrige problemas.
5. Verifica que se cumplan todos los criterios de éxito.

## Cómo escribir INITIAL.md efectivos

### Secciones clave

**FEATURE**: Sé específico y completo
- ❌ “Haz un scraper”
- ✅ “Haz un scraper asíncrono con BeautifulSoup que extraiga datos de e-commerce, gestione rate limiting y almacene en PostgreSQL”.

**EXAMPLES**: Aprovecha `examples/`
- Incluye patrones a seguir.
- Indica exactamente qué imitar.

**DOCUMENTATION**: Incluye recursos relevantes
- URLs de APIs oficiales
- Guías de librerías
- Documentación de servidores MCP
- Esquemas de BD

**OTHER CONSIDERATIONS**: Detalles importantes
- Requisitos de autenticación
- Límites de cuota
- Pitfalls comunes
- Requisitos de rendimiento

## Flujo de trabajo del PRP

### Cómo funciona /generate-prp

1. **Fase de investigación**
   - Analiza tu código para extraer patrones.
   - Busca implementaciones similares.
   - Identifica convenciones a seguir.

2. **Recopilación de documentación**
   - Añade documentación relevante.
   - Incluye librerías y secciones concretas.
   - Agrega gotchas.

3. **Creación del blueprint**
   - Plan paso a paso.
   - Validation gates.
   - Requisitos de test.

4. **Control de calidad**
   - Puntúa la confianza (1–10).
   - Verifica que no falta contexto.

### Cómo funciona /execute-prp

1. **Cargar contexto** (PRP completo).
2. **Plan**: lista de tareas (TodoWrite).
3. **Ejecutar**: implementar cada componente.
4. **Validar**: tests y linting.
5. **Iterar**: arreglar issues encontrados.
6. **Completar**: cumplir todos los requisitos.

Consulta `PRPs/EXAMPLE_multi_agent_prp.md` para un ejemplo completo.

## Uso eficaz de ejemplos

La carpeta `examples/` es **crítica**. La IA rinde mejor con **patrones reales**.

### Qué incluir

1. **Patrones de estructura de código**
2. **Patrones de testing**
3. **Patrones de integración** (APIs, BD, auth)
4. **Patrones de CLI**

### Estructura sugerida

```
examples/
├── README.md
├── cli.py
├── agent/
│   ├── agent.py
│   ├── tools.py
│   └── providers.py
└── tests/
    ├── test_agent.py
    └── conftest.py
```

## Buenas prácticas

### 1. Sé explícito en INITIAL.md
- No asumas preferencias.
- Incluye requisitos y restricciones.
- Referencia ejemplos generosamente.

### 2. Proporciona ejemplos completos
- Más ejemplos ⇒ mejores implementaciones.
- Muestra qué hacer y qué NO hacer.
- Incluye manejo de errores.

### 3. Usa validation gates
- El PRP debe incluir comandos de test que **deban pasar**.
- La IA iterará hasta que pasen.
- Aumenta la probabilidad de “funciona a la primera”.

### 4. Apóyate en documentación oficial
- APIs, servidores MCP, secciones concretas.

### 5. Personaliza CLAUDE.md
- Añade convenciones propias.
- Define estándares de código.

## Recursos

- Documentación de Claude Code
- Context Engineering Best Practices (Phil Schmid)
