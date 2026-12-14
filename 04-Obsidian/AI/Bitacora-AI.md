# Bitácora AI — Proyecto A Tomar x Mundo

> [!note] Propósito
> Esta nota registra de forma resumida las acciones, configuraciones y cambios relevantes realizados con asistencia de IA en el repositorio.

## Flujo de documentación en `04-Obsidian`

```mermaid
flowchart LR
    T[Tarea o cambio en el repo] --> R{¿Es relevante?}
    R -->|Sí| A[Actualizar 04-Obsidian/AI/]
    R -->|No| F[Fin]
    A --> C[Callouts + Mermaid / Wikilinks]
    C --> V[Respetar Alumno/ y Tutor/ sin editar]
```

---

## Registro de sesiones

### 2026-12-11 — Configuración inicial de `AGENTS.md`
> [!summary] Resumen de acción
> Se analizó la estructura del repositorio y el vault de Obsidian, y se creó el archivo `AGENTS.md` en la raíz del proyecto para personalizar el comportamiento del agente.

- **Archivos creados**:
  - `AGENTS.md` (raíz del repositorio)
  - `04-Obsidian/AI/Bitacora-AI.md` (esta bitácora)
- **Reglas clave configuradas**:
  - Uso exclusivo de `04-Obsidian/AI/` para documentación generada por la IA, respetando `[[Alumno/Descripcion]]`, `[[Alumno/Instrucciones]]` y `Tutor/` sin modificarlos.
  - Documentación automática tras cada tarea o cambio relevante.
  - Uso de **Callouts** de Obsidian, **diagramas Mermaid** y compatibilidad con **Excalidraw** (`obsidian-excalidraw-plugin`).
  - Comunicación y documentación íntegramente en español, con reglas base de desarrollo para DAM (app y web).

> [!todo] Próximos pasos
> - Definir el stack tecnológico y la estructura de código en `02-A tomar x mundo programacion/` según `00-Tareas/08-StackTecnologico.pdf` y `09-Fase de Diseño General.pdf`.
