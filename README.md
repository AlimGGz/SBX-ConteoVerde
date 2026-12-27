# ConteoVerde V34 · Amatista

Aplicación de inventario para GitHub Pages. Conserva las funcionalidades de V33 Esmeralda y agrega la modalidad de conteo **Por peso KG**.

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

**Jarabes**: La fila sin SAP «Todos los jarabes en presentación de 1 litro» se utiliza únicamente en artículos cuyo nombre contiene «jarabe» o «syrup» **y** la presentación indica `1 L`, `1 LT`, `1 litro` o `1000 ML`. Su medida es 1.42 KG. Se admiten fracciones hasta tres decimales.

**Medidas ausentes**: Algunas filas de `item_pesos.xlsx` tienen `Medida` vacía, incluida la fila de bases Frappuccino SAP 149789 / 149790. No se inventa el peso: la tercera opción no aparece para esos artículos mientras no tengan una medida válida. Una vez actualices el Excel en GitHub con el peso, también podrán usar el cómputo decimal.

**Seguridad**: Confirma la etiqueta SAP y la presentación del artículo antes de usar pesajes. La función no altera las otras formas de sumar ni las unidades de otros productos. Para deshacer una suma por peso usa **Deshacer último** del artículo.

## Diagnóstico

- Si no aparece «Por peso KG», verifica el SAP del producto, la celda Medida y que `item_pesos.xlsx` esté en GitHub Pages.
- Si el aviso de pesos indica error, confirma que el archivo se llame exactamente `item_pesos.xlsx` y exista en la misma carpeta de `index.html`.
- Recarga la página con Ctrl + Shift + R y usa **Actualizar pesos (KG)**.
- El redondeo hacia arriba solo se aplica a los artículos no identificados como jarabes o bases; los jarabes y bases se contabilizan en decimales cuando hay medida válida.
