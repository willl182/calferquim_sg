# 05 · Pendientes

## Tareas, en orden

### Fase 0 · Antes de subir documentos

- [ ] **Pasar `willl182/calferquim_sg` a privado.** Al 2026-12-01 el repo responde sin iniciar sesión. No subir documentos del SGC mientras sea público.
- [ ] Renombrar la rama `master` a `main` (el plan asume `main`).

### Fase 1 · Esqueleto del repo

- [ ] `.gitattributes`: `* text=auto eol=lf`; `docx xlsx xlsm doc xls pptx pdf png jpg jpeg zip 7z` por LFS.
- [ ] `.gitignore`: `.cache/`, `node_modules/`, `.vercel/`, `.env*.local`, `__pycache__/`, `~$*`, `.~lock.*`, `desktop.ini`, `Thumbs.db`.
- [ ] Carpetas `sgc/`, `formulador/`, `sitio/`, `herramientas/sg/`, `herramientas/hooks/`, `sync/`.
- [ ] `sync/mapa.toml`.
- [ ] `AGENTS.md` nuevo: reglas del SGC heredadas más el flujo `sg sync`.
- [ ] `README.md`.

### Fase 2 · Herramienta `sg` (ver `03_herramienta_sg.md`)

- [ ] `sg doctor`, `sg instalar`, `sg verificar` y el hook pre-commit.
- [ ] `sg sync` completo.
- [ ] Batería de pruebas contra una carpeta local como remoto: primera carga, edición solo en la nube, edición solo en el repo, conflicto, borrado masivo, corte a media subida, segundo clon simulando otro PC.
- [ ] `sg publicar`.
- [ ] Probar `sg publicar` con 3 o 4 documentos reales (uno con tablas complejas, uno con encabezado y logo, uno largo) y comparar contra el PDF de Word. Si no es aceptable, publicar solo desde los Windows con Word.
- [ ] `sg estado` y `sg diff`.

### Fase 3 · Migración (ver `02_migracion.md`)

- [ ] `SGC_CALFERQUIM_Drive` → `sgc/`.
- [ ] `formulador/web` → `formulador/`; que pasen `pnpm test` y `pnpm build`.
- [ ] `Mapa_SGC.html` y páginas de apoyo → `sitio/`, con los enlaces corregidos.
- [ ] Scripts útiles → `herramientas/`, sin rutas absolutas.
- [ ] Commit inicial y push. Verificar cuota de LFS.

### Fase 4 · Conexión con la nube

- [ ] Elegir la nube (decisión 1).
- [ ] Crear la carpeta o biblioteca `SG_Calferquim` con sus 4 subcarpetas y los permisos del equipo.
- [ ] Configurar el remoto `sgc` de rclone en el primer PC.
- [ ] Primera carga (`sg sync --inicial`) o enganche a la carpeta que el equipo ya usa (decisión 2).
- [ ] Repetir `04_preparar_pc.md` en los otros 3 PCs.
- [ ] Reapuntar el proyecto de Vercel del formulador al repo nuevo.

### Fase 5 · Cierre

- [ ] Marcar `cfq_sgc` como archivado en GitHub (solo lectura).
- [ ] Borrar el temporal que dejó el inventario: `C:\Users\USUARIO\AppData\Local\Temp\x`.

## Decisiones abiertas

Cada una con la recomendación actual.

1. **¿Qué nube usa el equipo?**
   Recomendación: OneDrive/SharePoint institucional. Es de la organización y no de una cuenta personal, y edita Office de forma nativa. Por confirmar: que todo el equipo tenga cuenta en ese tenant, y si el administrador debe autorizar a rclone.

2. **¿`01_Documentos` es una carpeta nueva o la que el equipo ya usa hoy en Google Drive?**
   Recomendación: carpeta nueva en la nube elegida, cargada desde el repo, y avisar al equipo del cambio de sitio. Si se elige seguir en la carpeta actual de Drive, la primera corrida baja su estado real como un commit, y hay que revisarlo antes de aceptar.

3. **¿Los PDF generados van en `02_Publicado` o al lado de su editable?**
   Recomendación: `02_Publicado` separado, porque nunca sobrescribe un archivo puesto por una persona. Si el equipo prefiere verlos junto al docx, primero hay que clasificar los ~420 PDF que hoy tienen editable gemelo: cuáles son generados y cuáles son firmados o escaneados.

4. **¿Los registros que diligencia el equipo (`03_Registros`) entran a git?**
   Recomendación: no. Solo un índice (ruta, fecha, tamaño) para que los agentes sepan qué hay. Crecen sin límite y nadie los edita desde código.

5. **¿Sincronización automática?**
   Recomendación: como mucho una bajada programada (`sg sync --solo-bajar`) en un solo PC. La subida siempre explícita.

6. **¿`Mapa_SGC.html` enlaza a rutas del repo o a URLs de la nube?**
   Recomendación: a la nube, porque quien lo consulta es el equipo. Requiere que `sg` genere el mapa de ruta → URL.

7. **¿Los CSV sueltos del formulador viejo siguen vivos?** (`listas_siesa*`, `mp_g.csv`, `mp_p.csv`, `mf.csv`, `FORMULADOR - PROD.*`)
   El código actual no los lee. Recomendación: no traerlos salvo que el usuario diga que son fuente de algo.

8. **¿Convex y Vercel del formulador están a nombre de la misma cuenta que se va a seguir usando?**
   Hay que saberlo antes de reapuntar el despliegue.
