# 03 · Herramienta `sg`

CLI en Python 3.11+, solo librería estándar (`tomllib`, `subprocess`, `pathlib`, `json`).
Código en `herramientas/sg/sg.py`. Lanzadores en la raíz: `sg` (sh, con bit ejecutable) y `sg.cmd`.

Principios: pocos pasos, idempotente, falla ruidosamente, nunca borra en la nube (mueve a papelera).

## Configuración: `sync/mapa.toml`

```toml
remoto = "sgc"                  # nombre del remoto rclone; cada PC lo configura
raiz_remota = "SG_Calferquim"   # carpeta dentro del remoto

[zonas]
documentos = "01_Documentos"    # <-> sgc/
publicado  = "02_Publicado"     # <-  PDF generados
papelera   = "_Papelera_sync"

[limites]
max_borrados   = 25             # tope de borrados por corrida, en cada sentido
max_mb_archivo = 95             # GitHub rechaza archivos de 100 MB

[publicar]
extensiones = [".docx", ".doc"]

[ignorar]
patrones = ["~$*", ".~lock.*", "desktop.ini", "Thumbs.db", "*.tmp", ".DS_Store"]
```

Variables de entorno para pruebas y casos raros: `SG_REMOTO_BASE` (reemplaza `remoto:raiz_remota`, sirve una carpeta local), `SG_RCLONE`, `SG_SOFFICE`.

## Comandos

| Comando | Qué hace |
|---|---|
| `sg doctor` | Revisa git, git-lfs, rclone, remoto `sgc`, Python, LibreOffice, pnpm, `core.longpaths`, hooks y `origin`. Dice qué falta. |
| `sg instalar` | Configura el clon: `git lfs install --local`, `core.hooksPath`, `core.longpaths`, `core.autocrlf false`, crea el worktree `drive`. |
| `sg estado` | Ensayo sin efectos: qué bajaría, qué subiría, qué PDF están pendientes. |
| `sg sync` | Baja de la nube, fusiona, sube, publica PDF. |
| `sg sync --solo-bajar` | Solo baja y fusiona. |
| `sg sync --inicial` | Primera carga: exige que `01_Documentos` esté vacío y sube todo. |
| `sg publicar` | Regenera y sube los PDF cuyo editable cambió. |
| `sg verificar [--staged]` | Valida nombres, tamaños y que los binarios estén en LFS. Lo usa el pre-commit. |
| `sg diff <archivo>` | Diferencia legible de un docx entre dos versiones (pandoc a markdown). |

## Flujo del agente

```
sg sync          # antes de tocar documentos
(editar en sgc/)
git commit
sg sync          # sube a la nube y regenera PDF
```

## Algoritmo de `sg sync`

1. **Bloqueo.** Local (`.git/sg-sync.lock`) y remoto (`_sg.lock` en la raíz remota, con host y hora; se ignora si tiene más de 30 minutos).
2. **Precondiciones.**
   - `git status --porcelain -- sgc` vacío.
   - `git fetch origin`. Si la rama local va detrás de `origin`, avanzar con `--ff-only`; si divergió, abortar.
   - Actualizar la rama `drive` desde `origin/drive` con `--ff-only`.
3. **Worktree.** `.cache/drive-wt` en la rama `drive`. Si la rama no existe, se crea desde `main`.
4. **Listado 1.** `rclone lsjson -R --files-only` de `01_Documentos`. Aborta con código 4 si hay:
   - archivos nativos de Google (`MimeType` que empieza por `application/vnd.google-apps.`);
   - rutas duplicadas (Drive las permite) o que solo difieren en mayúsculas;
   - nombres inválidos en Windows.
5. **Bajada.** `rclone copy` con `--files-from-raw` hacia `drive-wt/sgc`, y se borran del worktree los archivos que ya no están en el listado. `git add -A sgc`. Si los borrados superan `max_borrados`, se deshace y aborta con código 5 (salvo `--permitir-borrados`). Commit en `drive` si hubo cambios.
6. **Fusión.** `git merge --no-edit drive` en la rama actual. Si hay conflicto: listar archivos, `git merge --abort`, código 2.
7. **Push.** Si hay `origin`: push de `drive`; y si se está en `main`, push de `main`. Si falla, abortar antes de subir a la nube.
8. Si no se está en `main`, o es `--solo-bajar`: terminar aquí.
9. **Qué subir.** `git diff --no-renames --name-status drive HEAD -- sgc`. Altas y modificaciones se copian; borrados se mueven a papelera. Si los borrados superan `max_borrados`, código 5.
10. **Listado 2.** Repetir el listado y compararlo con el primero (ruta, tamaño, fecha). Si algo cambió en la nube durante la corrida, abortar con código 3 y pedir que se vuelva a correr.
11. **Subida.** `rclone copy sgc/ → 01_Documentos` con `--files-from-raw` y `--backup-dir _Papelera_sync/<fecha>`. Borrados con `rclone move` hacia la misma papelera.
12. **Cierre.** En el worktree, `git merge --ff-only <sha de main>`; push de `drive`.
13. **Publicar** (ver abajo), salvo `--sin-publicar`.
14. Soltar los bloqueos.

Por qué es idempotente: si la subida se corta a medias, la rama `drive` no avanzó. En la siguiente corrida los archivos ya subidos bajan como cambios idénticos a los de `main`, se fusionan limpio, y el `diff` muestra solo lo que faltaba.

Códigos de salida: 0 bien · 1 precondición · 2 conflicto · 3 la nube cambió durante el sync · 4 contenido no admitido en la nube · 5 demasiados borrados · 6 falta LibreOffice · 7 otro sync en curso.

## `sg publicar`

1. Buscar LibreOffice: `SG_SOFFICE`, luego `soffice`/`libreoffice` en el PATH, luego `C:\Program Files\LibreOffice\program\soffice.exe`.
2. Fuentes: `git ls-files sgc` con extensión en `[publicar].extensiones`.
3. Estado de lo ya publicado: `_sg_publicado.json` dentro de `02_Publicado` en la nube (ruta → hash del blob de git). Va en la nube y no en git para que los 4 PCs lo compartan sin ensuciar el repo.
4. Para cada fuente cuyo hash cambió: `soffice --headless --convert-to pdf --outdir .cache/publicado/<carpeta>`, con `-env:UserInstallation` apuntando a `.cache/lo-perfil` para no chocar con un LibreOffice abierto.
5. Subir con `rclone copy` a `02_Publicado`, respetando la misma estructura de carpetas que `sgc/`.
6. Fuentes eliminadas: su PDF se mueve a papelera.
7. Actualizar `_sg_publicado.json` solo si la subida terminó bien.

## `sg verificar`

- Nombres con `< > : " | ? *`, espacio o punto final, o nombres reservados (`CON`, `NUL`, …).
- Ruta relativa de más de 200 caracteres.
- Colisiones por mayúsculas dentro de `git ls-files`.
- Archivos `~$*` o `.~lock.*`.
- Archivos de más de `max_mb_archivo`.
- Office, PDF e imágenes que no estén pasando por LFS (`git check-attr filter`).

## Riesgos residuales

- Alguien edita un archivo en el navegador justo mientras se sube: la comparación de listados cierra la ventana a segundos, no a cero. Respaldo: historial de versiones de la nube y `_Papelera_sync`.
- Renombrados masivos en la nube: git los ve como borrado más alta; el tope de borrados los frena y hay que pasar `--permitir-borrados`.
- El worktree `drive` duplica en disco los documentos (unos 400 MB más).

## Cómo probarlo sin tocar la nube

rclone acepta una carpeta local como remoto. Con `SG_REMOTO_BASE=<carpeta temporal>` se prueban todos los casos: primera carga, edición de un lado, edición del otro, conflicto, borrado masivo, corte a media subida.
