# ConteoVerde V21 · Catálogo GitHub (hoja SAP)

## Publicación
1. En tu repositorio GitHub, abre la **carpeta desde la que se publica GitHub Pages** (normalmente raíz `/` o `/docs`).
2. Sube exactamente **dos archivos a la misma carpeta**: `index.html` y `Catalogo Micros_WOE.xlsx`. **Conserva el nombre, los espacios y las mayúsculas**.
3. Haz *Commit changes* y abre la URL pública de GitHub Pages (no el enlace de visualización de GitHub).
4. Recarga con Ctrl+Shift+R y abre **Catálogo**. Deben aparecer **1,904 artículos de la hoja SAP**.
5. También puedes usar **↻ Actualizar desde GitHub**. Se lee una copia actualizada; la última copia válida se conserva en el navegador para uso sin conexión.

El catálogo debe ser legible como `https://TU-USUARIO.github.io/TU-REPOSITORIO/Catalogo%20Micros_WOE.xlsx` si GitHub Pages está publicado en la raíz del repositorio. La URL exacta varía si usas dominio personalizado o publicas desde `/docs`.

**Si la página está en `/docs`**, sube ambos archivos a `/docs`. No pongas el Excel en otra carpeta sin cambiar la ruta interna del código.

**No es necesario SharePoint.** La app lee el archivo desde su propio sitio GitHub Pages sin claves ni autenticación. Si todavía no está publicado, puedes cargarlo manualmente en el panel Catálogo.

## Datos reconocidos
- Hoja obligatoria: **SAP**, con columnas **ID WOE** (SAP), **Codigo DIA**, **Descripcion SAP** y **Fuente**. El archivo adjunto tiene **1,904 artículos SAP únicos**.
- La hoja `Catalogo Micros` sirve únicamente para agregar metadatos (familia, nombre Micros, SKU referencia) cuando coincide exactamente el SAP. Los productos que existan solo en esta hoja **no se incorporan**.
- La hoja SAP no contiene un campo llamado **SKU POS**. Si no aparece explícitamente en datos complementarios, el sistema no inventa su valor.
- La unidad `PZA` es predeterminada cuando no existe una unidad explícita en la descripción. Verifica físicamente unidades especiales antes de contar.

## Conteo
Si buscas un artículo que no aparezca en el Excel inicial, la app lo busca en el catálogo publicado y te ofrece **Agregar**. Una vez confirmado aparece marcado en morado y participa en los reportes. La aplicación no sustituye tu inventario inicial.

## Seguridad y mantenimiento
Cuando subas una nueva versión del Excel **con el mismo nombre**, haz commit y pulsa **Actualizar desde GitHub** en la app. GitHub Pages puede tardar unos instantes en publicar los cambios.

**Atención**: GitHub Pages sirve esos archivos a quien tenga acceso a la página. Si el catálogo corporativo es confidencial, asegúrate de contar con autorización para publicarlo; una app estática sin autenticación no puede proteger el Excel.
