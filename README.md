# ConteoVerde V35 · Zafiro

Aplicación de inventario para GitHub Pages. Conserva las funcionalidades de V34 Amatista y corrige el reconocimiento de jarabes y bases para **Por peso KG**.

## Publicación

Sube **en la misma carpeta** de tu repositorio GitHub Pages:

- `index.html` — aplicación completa.
- `item_pesos.xlsx` — tabla de medida en kilogramos; hoja `Normalizados`, columnas `SAP`, `ITEM`, `Medida`.
- `Catalogo Micros_WOE.xlsx` — catálogo maestro de productos.
- `OPS Directorio.xlsm` — directorio para búsqueda de almacenes.

Luego actualiza la página (Ctrl + Shift + R). El listado de pesos se lee automáticamente de GitHub; en **Menú → Actualizar pesos (KG)** se puede actualizar si reemplazas el archivo en el repositorio. Se guarda una copia en el navegador para seguir consultando los pesos sin conexión. Al actualizar el archivo, no se borran los conteos previos.

## Cómo contar por peso

1. Antes de un inventario nuevo, actualiza el Excel principal del reporte de inventario. Si estás continuando uno empezado, primero respalda tu trabajo.
2. Selecciona un producto con medida disponible del Excel de pesos.
3. En **UNIDAD PARA ESTE CONTEO**, elige **⚖ Por peso KG**.
4. Pesa el total del producto e introduce el peso **en kilogramos**. Ejemplo: `0.0368`.
5. Pulsa **+ Sumar**. La aplicación divide los KG pesados entre la medida de `item_pesos.xlsx`. Para artículos ordinarios, redondea hacia arriba a la unidad completa siguiente. Para jarabes y bases con medida válida, suma con hasta 3 decimales.
6. El resultado se añade a la cantidad habitual del producto (PZA / BOL / PQT / REB), no a la segunda columna KG del reporte. El historial indica que el movimiento proviene de un pesaje y conserva el peso medido.

**Ejemplo**: Vaso 4OZ SAP 149449 (medida 0.00368 KG). Pesaje 0.0368 KG ÷ 0.00368 = 10 vasos. Un pesaje 0.037 KG produce 11 vasos (redondeo hacia arriba).

**Jarabes — regla fija**: Cualquier producto cuyo nombre contenga **JARABE** tiene la opción «Por peso KG», con un peso fijo de **1.42 KG por unidad**, sin importar si indica 1 L, 1.28 KG, BTE, CJ6, CJ12 u otra presentación. El usuario NO puede editar esa referencia en la aplicación. Ejemplo: 0.71 KG ÷ 1.42 KG = 0.5 unidades. Este valor es una regla operativa general solicitada, no una medición individual de cada presentación; valida su conveniencia antes de implementarla en conteos oficiales.

**Bases**: Solo SAP **149789** y **149790** son elegibles para «Por peso KG». Como el archivo `item_pesos.xlsx` no contiene un peso válido para esas dos bases, la opción se muestra pero no permite convertir ni sumar por peso. No se ofrece ninguna captura manual de peso de referencia. Para habilitarlas, es necesario actualizar su peso en `item_pesos.xlsx` y publicar ese archivo en GitHub.

**Seguridad**: Confirma la etiqueta SAP y la presentación del artículo antes de usar pesajes. La función no altera las otras formas de sumar ni las unidades de otros productos. Para deshacer una suma por peso usa **Deshacer último** del artículo.

## Diagnóstico

- Si no aparece «Por peso KG», verifica el SAP del producto, la celda Medida y que `item_pesos.xlsx` esté en GitHub Pages.
- Si el aviso de pesos indica error, confirma que el archivo se llame exactamente `item_pesos.xlsx` y exista en la misma carpeta de `index.html`.
- Recarga la página con Ctrl + Shift + R y usa **Actualizar pesos (KG)**.
- El redondeo hacia arriba solo se aplica a los artículos no identificados como jarabes o bases; los jarabes y bases se contabilizan en decimales cuando hay medida válida.


## Actualización V35 · Zafiro — regla fija para todos los jarabes

- **Todo artículo que contenga «JARABE»** permite contar por peso y utiliza **1.42 KG por unidad**, siempre, independientemente de la presentación o de medidas locales anteriores.
- **Solo dos bases** tienen la opción habilitada: SAP **149789** y **149790**. Si no hay un peso positivo en `item_pesos.xlsx`, no se puede sumar por peso; se debe usar el conteo normal.
- No hay ninguna casilla para editar ni guardar una medida de referencia desde ConteoVerde.
- Jarabes y bases con medida válida admiten hasta tres decimales; el resto de artículos medidos en KG siguen redondeando hacia arriba.
- Si se quiere habilitar el pesaje de las bases, se debe incorporar el peso de cada unidad al Excel publicado en GitHub y pulsar **Actualizar pesos (KG)**.
- Para esta actualización basta reemplazar `index.html`. `item_pesos.xlsx`, el catálogo y el directorio se mantienen sin cambios.
