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

1. Existe una rama `drive` que representa "lo último que se vio en la nube". Vive en un worktree aparte (`.cache/drive-wt`) y se sube a GitHub para que los 4 PCs compartan la misma base.
2. `sg sync` baja la nube a ese worktree y hace commit en `drive`.
3. Luego hace `git merge drive` sobre la rama actual.
   - Si solo cambió un lado, se fusiona limpio.
   - Si un humano y un agente tocaron el mismo archivo, git lo marca como conflicto. `sg sync` aborta **sin subir nada** y lista los archivos.
4. Política de conflicto: gana el humano (`git checkout --theirs <archivo>`) y el agente reaplica su cambio encima.
5. Solo se sube a la nube desde `main`, y solo si `main` ya está en GitHub. Así un PC desactualizado no pisa lo que otro publicó.
6. Lo que la subida sobrescribe o borra en la nube se mueve a `_Papelera_sync/<fecha>/`, nunca se elimina.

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
  _plans/                    este plan
  .cache/                    (ignorado) drive-wt/  publicado/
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

La particularidad de SharePoint ya está contemplada: el archivo modificado baja en el siguiente `sg sync` como un commit más en `drive` y se fusiona limpio.
