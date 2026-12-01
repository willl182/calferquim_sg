# 02 · Migración desde `cfq_sgc`

Origen: `github.com/willl182/cfq_sgc` (privado), rama `main`, commit `25cab0e` o posterior.
No se migra el historial. Se copian archivos y se hace un commit inicial limpio.

## Qué es `cfq_sgc`

- 9.403 archivos y 4,5 GB, todo dentro de git. El `.git` pesa 1,7 GB.
- Solo 2.952 contenidos distintos: cerca del 69 % son copias.
- No usa LFS. Tiene archivos de bloqueo (`~$`, `.~lock`) versionados.
- Tiene rutas absolutas escritas a mano en los scripts (`/home/w182/...`, `Z:\cfq_sgc\...`).
- Contiene documentos sensibles (cédula del representante legal, cámara de comercio, RUT) en `00_Inbox/Paquete_ICA_...`.

## Qué se trae

| Origen en `cfq_sgc` | Destino aquí | Notas |
|---|---|---|
| `SGC_CALFERQUIM_Drive/` (414 MB, ~700 archivos) | `sgc/` | Es la copia vigente. Va por LFS. Excluir `~$*` y `.~lock.*`. |
| `formulador/web/` (43 archivos) | `formulador/` | App vigente. Excluir `node_modules`, `.vercel`, `backups/`. |
| `formulador/DESIGN.md`, `formulador/insumos_ref/` | `formulador/docs/` | Referencia. |
| `Mapa_SGC.html`, `Pasos_Sin_Registro_*.html` | `sitio/` | Los enlaces apuntan a `SGC_CALFERQUIM_Drive/...`; hay que reapuntarlos (ver pendientes). |
| `AGENTS.md` | `AGENTS.md` | Reescribir: conservar las reglas del SGC, quitar lo que ya no aplica. |
| `Checklist.md` | `sgc/` o `docs/` | Anexo I-B del acta ICA; base de la numeración 1.x a 4.x. |
| `_SGC_por_revisar/scripts/` (10 .py) | `herramientas/` | Solo tras revisarlos y quitar rutas absolutas. |

Composición de `SGC_CALFERQUIM_Drive`: 372 PDF, 201 docx, 103 xlsx, 13 doc, 5 md, 3 csv. La ruta más larga tiene 201 caracteres. No hay nombres inválidos para Windows.

## Qué no se trae

| Origen | Por qué | Qué hacer |
|---|---|---|
| `_SGC_por_revisar/` (antes `SGC_CALFERQUIM`), 1,2 GB | SGC viejo, mayormente duplicado | Queda en `cfq_sgc`. |
| `_Archivo_SGC_Drive/`, 341 MB | Lo que ya se sacó del Drive | Queda en `cfq_sgc`. |
| `_Legacy_y_Otros/`, 2,4 GB | Histórico | Queda en `cfq_sgc`. |
| `formulador/` versión Apps Script (`Codigo.gs`, `app.js`, `index.html`) | Obsoleta | Queda en `cfq_sgc`. |
| `scratch/`, `tmp/`, `logs/`, `.antigravitycli/`, `.codex` | Restos de sesiones de agentes | Queda en `cfq_sgc`. |
| `06_SST-...Z-1-001/` y su zip, `hds_test/` | Verificado por hash: todo está ya en otra carpeta | Queda en `cfq_sgc`. |

Contenido que **solo existe en un lugar** de `cfq_sgc` y se perdería si algún día se borra ese repo sin revisar:

- 988 archivos en `_Legacy_y_Otros/202_CALFERQUIM` (incluye los XLSM del formulador y verificador viejos).
- 174 en `_SGC_por_revisar/00_Inbox`.
- 131 en `_SGC_por_revisar/03_Procedimientos` (versiones anteriores a la reescritura).

Por eso `cfq_sgc` no se borra: se conserva como archivo frío.

## Formulador

- React 19, TypeScript, Vite 8, `vite-plugin-pwa`, Vitest, `exceljs`. Backend en Convex.
- Desplegado en Vercel: https://formulador-sub.vercel.app
- Comandos: `pnpm dev`, `pnpm test`, `pnpm build`, `vercel --prod`.
- Para correr necesita `VITE_CONVEX_URL` en un `.env.local` que no está en git, y el despliegue de Convex.
- `public/data/mp-pt_mzr.csv` solo se usa como carga inicial cuando Convex está vacío.
- Los `balance_*.xlsx` sueltos del repo viejo son salidas de la app, no entradas.
- `listas_siesa*`, `mp_g.csv`, `mp_p.csv`, `mf.csv`, `FORMULADOR - PROD.*` no los lee el código actual.

## Pasos

1. Clonar o actualizar `cfq_sgc` en el PC donde se haga la migración.
2. Exportar con `git archive` (así solo salen archivos versionados):
   `git -C <cfq_sgc> archive HEAD SGC_CALFERQUIM_Drive | tar -x -C <temporal>`
3. Antes de copiar nada, tener ya en el repo `.gitattributes` con LFS y `git lfs install`. Si los binarios entran sin LFS quedan para siempre en el historial.
4. Mover el contenido a `sgc/`, borrar `~$*` y `.~lock.*`.
5. Copiar el formulador y verificar que `pnpm install && pnpm test && pnpm build` pasan.
6. `sg verificar` sobre todo el árbol.
7. Commit inicial. Confirmar con `git lfs ls-files | wc -l` que los Office y PDF quedaron como punteros.
8. Revisar la cuota de LFS de la cuenta de GitHub antes del push (son unos 414 MB).

## Aviso sobre generación de PDF

En `cfq_sgc` no existe ningún generador docx → pdf: los PDF se hicieron con scripts temporales de sesiones de agentes. Esa pieza se construye aquí (`sg publicar`).

De los PDF que se migran, unos 420 tienen un editable con el mismo nombre en la misma carpeta. No se asume que sean generados: alguno puede ser la versión firmada o escaneada. Se migran todos como originales y no se sobrescriben. Ver la decisión abierta en `05_pendientes.md`.
