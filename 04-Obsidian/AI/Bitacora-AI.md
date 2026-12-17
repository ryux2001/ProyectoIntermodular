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

---

### 2026-12-15 — Actualización de estructura y flujo de trabajo `.docx`
> [!summary] Resumen de acción
> Se actualizaron las instrucciones en `AGENTS.md` para reflejar la estructura actual del repositorio (incluyendo `05-EjemplosHTML/` y `06-Varios/`) y el flujo de trabajo de documentación en doble formato `.docx` (documento completo + entregables separados por punto).

- **Archivos afectados**:
  - `AGENTS.md`
  - `04-Obsidian/AI/Bitacora-AI.md`
- **Decisiones y contexto registrado**:
  - **Carpeta `06-Varios/`**: Destinada a archivos varios de referencia sin ubicación específica, junto a `05-EjemplosHTML/` para referencias visuales HTML.
  - **Doble formato `.docx`**: Se mantiene un `.docx` completo con todo el contenido acumulado y un `.docx` separado por cada punto en `03-Entregables por puntos/`.
  - **Estado de documentación**: En curso el punto **09** (`Fase de Diseño General`), pendiente corregir el **08** (`StackTecnologico`) y revisar el **07** (`Análisis y definición de la aplicación`).

> [!todo] Próximos pasos
> - Revisar si el punto **07** requiere correcciones.
> - Corregir el punto **08** y sincronizar el `.docx` completo y el `.docx` individual del punto.
> - Continuar la redacción del punto **09**.

---

### 2026-12-15 — Cierre y sincronización del Punto 7 definitivo
> [!summary] Resumen de acción
> Se unificó y generó la versión final del **Punto 7 (Análisis y definición de la aplicación)** adoptando las reglas de negocio y casos de uso de `06-Varios/ATomarXMundo_Programacion (4).docx` (sin cliente invitado, franjas de 10 min / 25 pedidos, cancelación hasta 60 min antes, menús propios, Tarjeta Claustro 10 %, pasaporte de 5/10 sellos con Diploma de viajero y caducidad el 30 de junio, votaciones de comunidad, Too Good To Go, pedido en camión e informes de ventas del Dueño), y se completaron los requisitos del enunciado oficial.

- **Archivos afectados**:
  - `03-Entregables por puntos/07-Analisis y definicion de la aplicacion/ATomarXMundo_Punto_7_final.docx` (creado)
  - `02-A tomar x mundo programacion/ATomarXMundo_Programacion_completo_corregido.docx` (actualizado y sincronizado conservando el Punto 8)
  - `04-Obsidian/AI/Bitacora-AI.md`
- **Mejoras aplicadas al Punto 7 final**:
  - Añadida la columna **`Prioridad`** (`Alta`, `Media`, `Baja`) a todas las tablas de `Requisitos funcionales` (`Aplicación`, `Web corporativa` y `Panel administrativo`).
  - Generados e incrustados **3 diagramas UML de casos de uso** actualizados (`Aplicación móvil CU1–CU30`, `Página web corporativa CU1–CU4` y `Panel administrativo CU1–CU14`).
  - Corregidas incoherencias en introducción, descripción técnica (alineada a **Flutter y Dart** del Punto 8 y sistema de sellos sin puntos) y **PMV** (diferenciando funcionalidades imprescindibles vs. opcionales/V2, eliminando la mención residual a pedir sin cuenta y actualizando criterios de validación).

> [!todo] Próximos pasos
> - Corregir el punto **08** (`08-StackTecnologico.pdf`) cuando corresponda.
> - Avanzar en el punto **09** (`Fase de Diseño General`): cerrar el inventario de pantallas `UI-XX` alineado con el Punto 7 definitivo y redactar la documentación individual de cada pantalla.

---

### 2026-12-15 — Avance del Punto 9 (Identidad, Design System, Inventario `UI-01`–`UI-22` y Documentación de pantallas)
> [!summary] Resumen de acción
> Se actualizaron y ampliaron los apartados base del **Punto 9 (Fase de Diseño General)** para alinearlos al 100 % con el Punto 7 definitivo, se cerró el inventario completo de **22 pantallas (`UI-01` a `UI-22`)** y se redactaron sus **22 fichas individuales** (11 campos oficiales por pantalla), dejando reservados los bloques finales para Wireframes/Mockups en HTML y las secciones del compañero.

- **Archivos afectados**:
  - `03-Entregables por puntos/09-Fase de Diseño General/ATomarXMundo_Punto_9.docx` (creado)
  - `02-A tomar x mundo programacion/ATomarXMundo_Programacion_completo_corregido.docx` (sincronizado con la sección `9. Fase de Diseño General`)
  - `04-Obsidian/AI/Bitacora-AI.md`
- **Detalle del avance**:
  - **Identidad, Paleta y Tipografía:** Público objetivo alineado al alumnado de FP de L'Hospitalet (14+ años), personal/profesorado y empresas/centros colaboradores en la web.
  - **Sistema de diseño:** Catálogo `COMP-01` a `COMP-20` de `05-EjemplosHTML/sistema_diseno_atomarxmundo.html` más `COMP-21` (iconografía vectorial uniforme), ajustando pasaporte (5/10 sellos, diploma, 30 de junio) y filtros.
  - **Inventario y Documentación de pantallas:**
    - **App móvil (`UI-01`–`UI-14`):** Sin cliente invitado, calendario de centros, carta/menús/personalización, cesta (Claustro/recompensas), checkout franjas 10 min, estado/código/cancelación, pasaporte/diploma, comunidad (propuestas/votaciones), modal y perfil.
    - **Web corporativa (`UI-15`–`UI-17`):** Landing pública, formularios de contacto/colaboración y acceso de personal.
    - **Panel administrativo (`UI-18`–`UI-22`):** Cola en servicio y entrega, pedido presencial en camión, productos/cartas/rutas, pagos/devoluciones/informes y cuentas/clientes/fidelización/solicitudes.

> [!todo] Próximos pasos
> - Corregir el punto **08** (`08-StackTecnologico.pdf`) cuando corresponda.
> - Al final del Punto 9, generar los **Wireframes** y **Mockups de alta fidelidad en HTML** (e integrar sus capturas en ambos `.docx`) e incorporar las secciones de **Diseño adaptable** y **UX** del compañero.

---

### 2026-12-15 — Generación completa de Wireframes en HTML (`UI-01`–`UI-22`)
> [!summary] Resumen de acción
> Se creó el catálogo maestro de wireframes de baja fidelidad en HTML con las 22 pantallas del inventario (`UI-01` a `UI-22`) organizadas en 8 láminas (Aplicación móvil, Web corporativa y Panel administrativo), siguiendo el formato minimalista validado en `wireframe_ui04_inicio.html`.

- **Archivos afectados**:
  - `05-EjemplosHTML/wireframes_atomarxmundo.html` (creado)
  - `04-Obsidian/AI/Bitacora-AI.md`
- **Estado**: Pendiente de revisión visual por parte del usuario para capturar las 8 láminas e incrustarlas en los `.docx` del Punto 9, y continuar después con los mockups de alta fidelidad en HTML.
