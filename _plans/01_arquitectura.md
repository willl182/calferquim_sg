# 01 · Arquitectura

## El problema

- El usuario trabaja desde código y con agentes: necesita git y GitHub sanos.
- El equipo (no técnico) necesita ver y editar los documentos en Google Drive u OneDrive.
- No pueden desligarse: los agentes editan docx/xlsx/md y regeneran PDF, y eso tiene que aparecer en la nube; lo que el equipo edita en la nube tiene que volver a los agentes.
- Un `.git` dentro de una carpeta sincronizada por un cliente de escritorio se corrompe (bloqueos en checkout, archivos de conflicto, ramas publicadas a medias).

## Solución

**El repo vive en disco local, fuera de toda carpeta sincronizada. La nube es la cara del equipo. Los une un solo comando, `sg sync`, que habla con la nube por API usando rclone.** No se usa el cliente de escritorio de Drive ni de OneDrive para esto.

```
 PC 1..4 (clon local)  <── git push/pull ──>  GitHub (privado)
        │
        │  sg sync  (rclone, por API)
        ▼
 Nube del equipo (carpeta compartida)
```

Opciones descartadas:

| Opción | Por qué no |
|---|---|
| Working tree dentro de la carpeta sincronizada (`--separate-git-dir`) | El cliente bloquea archivos durante el checkout y cada cambio de rama se publica al equipo a medias. |
| Junction o symlink del repo a la carpeta sincronizada | Es lo mismo disfrazado; además `git clean` borra a través del enlace. |
| Documentos solo en la nube y un índice en git | Los agentes pierden historial, diff y commits atómicos de documento más código. |
| Espejo con robocopy sobre la unidad del cliente | No hay base común para detectar conflictos, y no existe en Linux. |

## Qué vive dónde

| Tipo | En git | En la nube | Fuente de verdad | Sentido |
|---|---|---|---|---|
| Código (formulador, `sg`, scripts) | sí | no | git | — |
| Documentos del SGC (docx, xlsx, xlsm, doc, md y PDF originales) | sí, con Git LFS | `01_Documentos` | git `main`, que incorpora cada edición de la nube como commit | ida y vuelta |
| PDF generados desde un editable | no | `02_Publicado` | derivado del editable | repo → nube |
| Registros que diligencia el equipo | por definir (ver pendientes) | `03_Registros` | nube | nube → repo |
| Datos semilla del formulador (CSV) | sí | no | git | — |

Los PDF originales (certificados de laboratorio, resoluciones, RVF, hojas de seguridad de proveedores) **sí van en git**: no son generados, son documentos fuente.

## Cómo no se pisan humanos y agentes

Los binarios no se fusionan, así que el conflicto se detecta, no se resuelve solo.

**Sin ramas: todo ocurre directo en `main`.** No hay rama auxiliar, ni worktrees, ni merges.

1. El archivo `sync/estado_nube.json`, versionado en `main`, guarda el hash de cada documento tal como quedó en la nube al terminar el último sync. Es la base común, y llega a los 4 PCs con un `git pull` normal.
2. `sg sync` baja la nube a una carpeta de caché (`.cache/nube`, fuera de git) y compara, archivo por archivo, tres versiones: la base, la del repo y la de la nube.
   - Solo cambió la nube: se copia a `sgc/` y se hace commit en `main`.
   - Solo cambió el repo: se sube a la nube.
   - Cambiaron los dos y quedaron distintos: conflicto. `sg sync` aborta **sin tocar nada** y lista los archivos.
3. Política de conflicto: gana el humano. `sg sync --gana-nube <archivo>` trae la versión de la nube; la del agente no se pierde (queda en el historial de git) y el agente reaplica su cambio encima.
4. Antes de subir a la nube se hace `git pull --ff-only` y `git push`. Así un PC desactualizado no pisa lo que otro publicó.
5. Lo que la subida sobrescribe o borra en la nube se mueve a `_Papelera_sync/<fecha>/`, nunca se elimina.

## Estructura del repo

```
calferquim_sg/
  AGENTS.md  README.md  .gitattributes  .gitignore
  sg  sg.cmd                 lanzadores (Linux / Windows)
  sgc/                       documentos del SGC  <->  nube 01_Documentos
    01_Requisitos_Generales/ 02_Control_Calidad/ 03_Procedimientos/
    04_Instalaciones/ 05_Dossiers/ 06_Documentacion_Legal/ 09_SST/
  formulador/                app web (React + Convex + Vercel)
  sitio/                     Mapa_SGC.html y páginas de apoyo
  herramientas/
    sg/                      CLI en Python, solo librería estándar
    hooks/                   pre-commit
  sync/mapa.toml             configuración de zonas y límites
  sync/estado_nube.json      hash de cada documento en la nube tras el último sync
  _plans/                    este plan
  .cache/                    (ignorado) nube/  publicado/
```

## Estructura en la nube

```
SG_Calferquim/
  01_Documentos/     espejo de sgc/ ; el equipo edita aquí
  02_Publicado/      PDF generados ; el equipo solo lee
  03_Registros/      lo que el equipo diligencia
  _Papelera_sync/    lo sobrescrito o borrado por sg sync, por fecha
```

## Compatibilidad entre Windows y Linux

- `.gitattributes`: texto con fin de línea LF; Office, PDF e imágenes como binarios en LFS.
- `git config core.longpaths true` en Windows.
- Un hook rechaza nombres que rompen en Windows: `< > : " | ? *`, espacio o punto al final, rutas largas, y nombres que solo difieren en mayúsculas.
- `sg` en Python 3.11+ con `pathlib`, sin dependencias externas.
- Credenciales (rclone, `.env.local` del formulador) por máquina, nunca en git.

## Qué nube usar

Abierto, ver `05_pendientes.md`. El diseño no depende de la respuesta: `sync/mapa.toml` solo nombra un remoto de rclone llamado `sgc`, y cada PC lo configura contra la nube elegida.

Recomendación actual: **OneDrive/SharePoint institucional**, dado que es Microsoft 365 y el equipo edita Office.

| | Google Drive sin Workspace | OneDrive/SharePoint institucional |
|---|---|---|
| Dueño de los archivos | Una cuenta Gmail personal | La organización |
| Unidades compartidas | No hay | Biblioteca de SharePoint o de Teams |
| Edición de docx/xlsx | Modo compatibilidad en navegador | Office nativo, con coautoría |
| `.xlsm` | Solo descargando | Excel de escritorio directo |
| Acceso por API | OAuth personal; con cliente en modo prueba el token caduca cada 7 días | Puede requerir consentimiento del administrador del tenant |
| Particularidad | Puede convertir a formato nativo de Google si alguien lo activa | SharePoint modifica los Office al subirlos (les inyecta metadatos), así que el archivo vuelve distinto |

La particularidad de SharePoint ya está contemplada: el archivo modificado baja en el siguiente `sg sync` como un cambio de la nube y entra a `main` como un commit más.
