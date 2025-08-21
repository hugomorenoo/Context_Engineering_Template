# Crear PRP

## Archivo de feature: $ARGUMENTS

Genera un PRP completo para la implementación de una funcionalidad con investigación exhaustiva. Asegúrate de que el contexto se incluya en el PRP para habilitar la auto-validación y la mejora iterativa. Lee primero el archivo de feature para entender qué se debe crear, cómo ayudan los ejemplos proporcionados y cualquier otra consideración.

El asistente de IA solo recibe el contexto que agregues al PRP y los datos de entrenamiento. Asume que el asistente de IA tiene acceso al repositorio y el mismo límite de conocimiento que tú, por lo que es importante que tus hallazgos de investigación se incluyan o referencien en el PRP. El agente tiene capacidades de búsqueda web, así que incluye URLs a documentación y ejemplos.

## Proceso de investigación

1. **Análisis del código**
   - Busca características/patrones similares en el repositorio.
   - Identifica archivos a referenciar en el PRP.
   - Anota convenciones existentes a seguir.
   - Revisa patrones de tests para la estrategia de validación.

2. **Investigación externa**
   - Busca características/patrones similares en línea.
   - Documentación de librerías (incluye URLs específicas).
   - Ejemplos de implementación (GitHub/StackOverflow/blogs).
   - Mejores prácticas y trampas comunes.

3. **Aclaraciones al usuario** (si es necesario)
   - ¿Patrones específicos a imitar y dónde encontrarlos?
   - ¿Requisitos de integración y dónde encontrarlos?

## Generación del PRP

Usando `PRPs/templates/prp_base.md` como plantilla:

### Contexto crítico a incluir y pasar al asistente de IA como parte del PRP
- **Documentación**: URLs con secciones específicas.
- **Ejemplos de código**: fragmentos reales del repositorio.
- **Gotchas**: peculiaridades de librerías, problemas de versión.
- **Patrones**: enfoques existentes que se deben seguir.

### Plano de implementación
- Empieza con pseudocódigo que muestre el enfoque.
- Referencia archivos reales para patrones.
- Incluye estrategia de manejo de errores.
- Lista las tareas necesarias para cumplir el PRP en el orden en que deben completarse.

### Validation gates (deben ser ejecutables), p. ej. para Python
```bash
# Sintaxis/estilo
ruff check --fix && mypy .

# Tests unitarios
uv run pytest tests/ -v
```

*** CRÍTICO: DESPUÉS DE INVESTIGAR Y EXPLORAR EL REPOSITORIO, ANTES DE EMPEZAR A ESCRIBIR EL PRP ***

*** PIENSA A FONDO (ULTRATHINK) SOBRE EL PRP Y PLANIFICA TU ENFOQUE; LUEGO ESCRIBE EL PRP ***

## Salida
Guarda como: `PRPs/{feature-name}.md`

## Lista de calidad
- [ ] Todo el contexto necesario incluido.
- [ ] Validation gates ejecutables por la IA.
- [ ] Referencia patrones existentes.
- [ ] Camino de implementación claro.
- [ ] Manejo de errores documentado.

Puntúa el PRP de 1–10 (nivel de confianza para lograr una implementación a una pasada con Claude Code).

**Recuerda:** el objetivo es lograr una implementación a una pasada mediante un contexto exhaustivo.
