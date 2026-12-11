# ConteoVerde V31 — Directorio de almacenes y referencia de stock previo

## Publicación en GitHub Pages

Coloca **en la misma carpeta publicada** los archivos:

- `index.html` (aplicación completa).
- `Catalogo Micros_WOE.xlsx` (catálogo de artículos, hoja SAP).
- `OPS Directorio.xlsm` (directorio de operaciones, hoja Directorio).

En el menú **Herramientas → Buscar almacén** puedes buscar por **CC (columna A)** o **CC Nombre (columna B)**. Se muestra **Almacén WOE (columna AP)**. El archivo se descarga directamente de GitHub Pages al abrir el buscador; requiere conexión. No se ejecutan las macros del XLSM. Se leen solo los datos de la hoja Directorio.

## Dato de referencia del stock anterior

Para actualizar la referencia **vuelve a cargar el Excel de stock** mediante *Actualizar Excel*. La referencia se obtiene de las columnas `Inv. Final` o, cuando esta está vacía o en cero y hay existencias en `Inv. Inicial`, de `Inv. Inicial`, con la fecha de `Fecha`. Se indica la columna que originó el dato y se mantiene separada del conteo nuevo. En el archivo `ReporteInventario_NP2893(2).xls` el campo `Inv. Final` es cero en todas las filas; se toma `Inv. Inicial` cuando tiene existencias. **Importante:** sustituir el Excel de stock puede reiniciar el conteo activo: exporta el inventario antes de hacerlo.

## Precaución de confidencialidad

Si GitHub Pages publica desde un repositorio público, los archivos XLSM y XLSX serán accesibles públicamente. Revisa los permisos corporativos antes de publicar un directorio de operaciones que puede contener datos internos. Si no está autorizado, no subas el archivo a un sitio público.

## Verificación rápida

1. Actualiza GitHub Pages, recarga con Ctrl+Shift+R y verifica V31.
2. Menú → Buscar almacén → `38101`: debe mostrar **Angel — B001**.
3. Busca `Aguilas`: debe mostrar **38103 — B002**.
4. Carga `ReporteInventario_NP2893(2).xls`, busca SAP `149213`: la referencia anterior debe mostrar **20.771 KG — Inv. Inicial — 06/12/2026**.

El buscador no modifica inventarios ni almacena el directorio en el conteo; solo muestra resultados.
