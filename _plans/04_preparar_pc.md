# 04 · Preparar cada PC

Aplica a los 4 PCs (2 Windows, 2 Linux). El repo se clona en disco local, **fuera** de cualquier carpeta de OneDrive, Google Drive o Dropbox.

## Programas

| Programa | Para qué | Windows | Linux (Debian/Ubuntu) |
|---|---|---|---|
| git | todo | `winget install Git.Git` | `sudo apt install git` |
| git-lfs | documentos binarios | viene con Git para Windows | `sudo apt install git-lfs` |
| Python 3.11+ | herramienta `sg` | `winget install Python.Python.3.12` | suele venir instalado |
| rclone 1.6x+ | hablar con la nube | `winget install Rclone.Rclone` | `sudo apt install rclone` o el instalador oficial si la versión es vieja |
| LibreOffice | generar PDF | `winget install TheDocumentFoundation.LibreOffice` | `sudo apt install libreoffice-writer libreoffice-calc` |
| Node 20+ y pnpm | formulador | `winget install OpenJS.NodeJS.LTS` y `npm i -g pnpm` | nvm y `npm i -g pnpm` |
| pandoc | `sg diff` (opcional) | `winget install JohnMacFarlane.Pandoc` | `sudo apt install pandoc` |

Usar la misma versión mayor de LibreOffice en los 4 PCs para que los PDF salgan iguales. También las mismas fuentes: en Linux instalar las fuentes que usen los documentos (por ejemplo `ttf-mscorefonts-installer` y las de la plantilla corporativa), o el PDF cambia de paginación.

## Pasos por PC

1. Clonar:
   `git clone https://github.com/willl182/calferquim_sg.git`
2. Dentro del repo: `./sg instalar` (en Windows `.\sg instalar`).
3. Configurar el remoto de rclone con el nombre exacto `sgc`:
   `rclone config` → nuevo remoto → `sgc` → tipo `onedrive` (o `drive`) → iniciar sesión.
   - En un Linux sin navegador: `rclone authorize "onedrive"` en un PC con navegador y pegar el resultado.
   - Para SharePoint: elegir la biblioteca de documentos del sitio cuando rclone lo pregunte.
4. Formulador: crear `formulador/.env.local` con `VITE_CONVEX_URL=...` (copiarlo de un PC que ya lo tenga, por un canal privado).
5. `./sg doctor` hasta que todo salga en verde.
6. `./sg sync --solo-bajar` como primera corrida.

## Qué nunca va en git

- La configuración de rclone (`rclone.conf`): tiene el token de la nube.
- `.env.local` del formulador.
- `.cache/`.

## Estado de este PC (Windows "Laboratorio", 2026-12-01)

- Instalado: git, git-lfs 3.6.1, Python 3.11.9, Node, pandoc, rclone 1.76.0, LibreOffice.
- Falta: pnpm en el PATH, y configurar el remoto `sgc` de rclone.
- El OneDrive que hay iniciado en este PC es el personal (`C:\Users\USUARIO\OneDrive`), no el institucional.
