# Plan de arranque de `calferquim_sg`

Repositorio nuevo del sistema de gestión de Calferquim (SGC, SST, dossiers) y del formulador.
Reemplaza a `cfq_sgc`, que queda como archivo frío.

Estos archivos son el plan de trabajo. Un agente que llegue en frío a cualquier PC debe leerlos en orden.

| Archivo | Contenido |
|---|---|
| [01_arquitectura.md](01_arquitectura.md) | Cómo conviven git/GitHub y la nube del equipo. Qué vive dónde. |
| [02_migracion.md](02_migracion.md) | Qué se trae de `cfq_sgc`, a dónde, y qué se deja. |
| [03_herramienta_sg.md](03_herramienta_sg.md) | Especificación de `sg sync`, `sg publicar` y demás comandos. |
| [04_preparar_pc.md](04_preparar_pc.md) | Qué instalar y configurar en cada uno de los 4 PCs. |
| [05_pendientes.md](05_pendientes.md) | Lista de tareas en orden y decisiones abiertas. |

## Estado al 2026-12-01

Hecho:

- `cfq_sgc` inventariado (resumen en `02_migracion.md`).
- `cfq_sgc` pasado a **privado** en GitHub.
- Repo `calferquim_sg` creado y publicado en GitHub (`willl182/calferquim_sg`), todavía sin contenido.
- En el PC Windows "Laboratorio" se instalaron rclone 1.76 y LibreOffice (vía winget).

No hecho todavía (nada de esto existe aún en el repo):

- Estructura de carpetas, `.gitattributes`, `.gitignore`, `AGENTS.md`.
- Herramienta `sg`.
- Migración de documentos y del formulador.
- Remoto de rclone hacia la nube del equipo.

## Decisiones ya tomadas por el usuario

1. Se trabaja desde 4 PCs (2 Windows, 2 Linux). Todo debe funcionar en los cuatro.
2. Los PCs se sincronizan entre sí por GitHub, nunca por la nube de documentos.
3. Se empieza limpio: no se migra el historial de `cfq_sgc`.
4. Los `.xlsm` con macros solo se editan en los PCs Windows (aceptado).
5. Diferencias de render LibreOffice vs Word: aceptadas como manejables, sujeto a prueba con documentos reales.
6. Cuentas disponibles: Google Drive **sin** Workspace (Gmail personal) y OneDrive **institucional** sobre Microsoft 365.

## Convenciones

- Responder y documentar en español.
- No borrar nada sin confirmación del usuario; lo que sobra se mueve a un archivo.
- Rutas siempre relativas al repo. Nada de `Z:\...` ni `/home/...` escrito a mano.
