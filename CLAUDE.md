### 🔄 Conciencia del proyecto y contexto
- **Lee siempre `PLANNING.md`** al inicio de una conversación para entender arquitectura, objetivos, estilo y restricciones.
- **Revisa `TASK.md`** antes de empezar una tarea nueva. Si la tarea no existe, añádela con una breve descripción y la fecha de hoy.
- **Usa convenciones de nombres, estructura de archivos y patrones de arquitectura consistentes** como se describe en `PLANNING.md`.
- **Usa `venv_linux`** (el entorno virtual) siempre que ejecutes comandos de Python, incluidos los tests unitarios.

### 🧱 Estructura de código y modularidad
- **Nunca crees un archivo de más de 500 líneas de código.** Si un archivo se acerca a ese límite, refactoriza dividiéndolo en módulos o helpers.
- **Organiza el código en módulos claramente separados**, agrupados por funcionalidad o responsabilidad.
  Para agentes, esto se ve así:
    - `agent.py` — definición principal del agente y lógica de ejecución.
    - `tools.py` — funciones/herramientas usadas por el agente.
    - `prompts.py` — prompts del sistema.
- **Usa imports claros y consistentes** (prefiere imports relativos dentro de paquetes).
- **Usa `python_dotenv` y `load_env()`** para variables de entorno.

### 🧪 Testing y fiabilidad
- **Crea siempre tests unitarios con Pytest para las nuevas funcionalidades** (funciones, clases, rutas, etc.).
- **Tras actualizar cualquier lógica**, verifica si hay que actualizar tests existentes. Si es así, hazlo.
- **Los tests deben vivir en una carpeta `/tests`** que refleje la estructura de la app.
  - Incluye al menos:
    - 1 caso de uso esperado
    - 1 caso borde
    - 1 caso de fallo

### ✅ Finalización de tareas
- **Marca las tareas completadas en `TASK.md`** inmediatamente al terminarlas.
- Añade nuevas subtareas o TODOs descubiertos durante el desarrollo en `TASK.md` bajo la sección “Descubierto durante el trabajo”.

### 📎 Estilo y convenciones
- **Usa Python** como lenguaje principal.
- **Sigue PEP8**, usa type hints y formatea con `black`.
- **Usa `pydantic` para validación de datos**.
- Usa **FastAPI** para APIs y **SQLAlchemy** o **SQLModel** para ORM (si aplica).
- Escribe **docstrings para cada función** con estilo Google:
  ```python
  def ejemplo():
      """
      Resumen breve.

      Args:
          param1 (tipo): Descripción.

      Returns:
          tipo: Descripción.
      """
  ```

### 📚 Documentación y explicabilidad
- **Actualiza `README.md`** cuando se añadan features, cambien dependencias o pasos de configuración.
- **Comenta el código no obvio** y asegúrate de que cualquier dev de nivel medio lo entienda.
- Al escribir lógica compleja, **añade un comentario inline `# Reason:`** explicando el porqué, no solo el qué.

### 🧠 Reglas de comportamiento de la IA
- **Nunca asumas contexto faltante. Pregunta si hay dudas.**
- **Nunca inventes librerías o funciones**: usa solo paquetes Python conocidos y verificados.
- **Confirma siempre rutas de archivos y nombres de módulos** antes de referenciarlos en código o tests.
- **Nunca borres o sobrescribas código existente** salvo instrucción explícita o si está en una tarea de `TASK.md`.
