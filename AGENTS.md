# AGENTS.md — Proyecto Intermodular "A Tomar x Mundo"

## 1. Contexto del proyecto
Este repositorio corresponde al **Proyecto Intermodular** sobre la foodtruck **"A Tomar x Mundo"**.
- Participan varios grupos: **Marketing**, **Administración** y **DAM**.
- Nuestro foco principal (DAM) es el desarrollo de la **aplicación y la web**, además de mantener la documentación y entregables alineados.

### Estructura del repositorio
- `00-Tareas/` — Enunciados de tareas y carpeta `Correcciones/`.
- `01-A tomar por mundo org/` — Documentación organizativa del proyecto.
- `02-A tomar x mundo programacion/` — Código fuente y recursos de la aplicación y web.
- `03-Entregables por puntos/` — Entregables organizados por hitos/puntos.
- `04-Obsidian/` — Vault de Obsidian para documentación, seguimiento y conocimiento del proyecto.

---

## 2. Idioma y comunicación
- **Todo en español**: respuestas, documentación, notas de Obsidian, explicaciones técnicas y mensajes de registro.
- Mantener un tono claro, conciso y práctico.

---

## 3. Reglas para Obsidian (`04-Obsidian/`) — Énfasis principal

### Uso de carpetas del vault
- **`04-Obsidian/AI/`**: Espacio reservado para el agente. Aquí se deben crear y actualizar las bitácoras, resúmenes de acciones, esquemas técnicos y notas generadas por la IA.
- **`04-Obsidian/Alumno/`**: Espacio del alumno (`Descripcion.md`, `Instrucciones.md`, etc.). **Solo lectura por defecto**; no modificar ni sobrescribir archivos aquí salvo petición explícita.
- **`04-Obsidian/Tutor/`**: Espacio para material o feedback del tutor. **Solo lectura por defecto**; no modificar salvo petición explícita.
- **`04-Obsidian/.obsidian/`**: Configuración del vault y plugins. No alterar archivos de configuración salvo petición explícita.

### Registro automático de acciones
- Al finalizar **cada tarea o cambio relevante**, documentar un resumen breve en `04-Obsidian/AI/` (actualizando `04-Obsidian/AI/Bitacora-AI.md` o la nota temática correspondiente).
- Cada entrada de bitácora debe indicar brevemente:
  1. Qué tarea o cambio se realizó.
  2. Archivos o carpetas afectados.
  3. Estado o siguientes pasos (si aplica).

### Convenciones de formato en Obsidian
- **Callouts**: Utilizar callouts nativos de Obsidian para destacar contexto, resúmenes, tareas y alertas:
  - `> [!summary]` para resúmenes de sesión o cambio.
  - `> [!note]` para contexto técnico o aclaraciones.
  - `> [!todo]` para pendientes o próximos pasos.
  - `> [!warning]` o `> [!important]` para riesgos, bloqueos o decisiones clave.
- **Diagramas Mermaid**: Priorizar bloques ` ```mermaid ` para representar arquitecturas, flujos de usuario, modelos de datos o estados de forma clara y mantenible en texto.
- **Soporte Excalidraw**: El vault cuenta con el plugin `obsidian-excalidraw-plugin` (y `fontsource`). Respetar cualquier archivo `.excalidraw.md` existente sin romper su estructura JSON/compressed-json; cuando convenga un diagrama visual libre o wireframe, sugerir o enlazar un lienzo Excalidraw.
- **Enlaces internos**: Usar wikilinks (`[[Nombre de nota]]`) al referenciar otras notas dentro de `04-Obsidian/`.

---

## 4. Organización y buenas prácticas de desarrollo (DAM)
- Respetar la organización por carpetas del repositorio; no dejar archivos sueltos en la raíz si pertenecen a tareas, programación, entregables u Obsidian.
- No modificar carpetas `Backups/` salvo instrucción expresa.
- En el desarrollo de la aplicación y web (`02-A tomar x mundo programacion/`):
  - Escribir código limpio, modular y sin lógica duplicada.
  - Preservar comentarios existentes no relacionados con el cambio actual.
  - Verificar compilación, linters o tests tras realizar cambios en código siempre que existan herramientas configuradas.
