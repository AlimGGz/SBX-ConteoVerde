# ConteoVerde V32 — Pre-ensambles

La opción **Pre-ensambles** aparece en el menú lateral.

## Recetas utilizadas (g por unidad preparada)

| Pre-ensamble | Queso | Jamón/pechuga ahumada | Chorizo | Lomo |
|---|---:|---:|---:|---:|
| Croissant de jamón y queso | 20 | 55 | — | — |
| Baguette española | 25 | — | 40 | — |
| Baguette clásica | 25 | 75 | — | — |
| Baguette suprema | 25 | 55 | 17 | 25 |

## Funcionamiento

1. Primero importa el Excel general de stock.
2. En Menú → Pre-ensambles, ingresa la cantidad de cada tipo de pre-ensamble.
3. Revisa los kilogramos calculados y los SAP propuestos (queso 149469, jamón 149463, chorizo 149438, lomo 149623); puedes corregirlos.
4. Confirma la operación para sumar los insumos en KG al inventario general. Si un SAP no está en el stock inicial, se incorporará del catálogo GitHub solo después de confirmarlo.
5. Puedes deshacer la última operación mientras no se registren movimientos adicionales.

En productos con unidad del Excel distinta de KG, la aplicación bloquea la incorporación para evitar conversiones erróneas.

**Importante:** 1 g corresponde a 0.001 KG. Los productos terminados no se añaden como existencia; se suman solamente los insumos de las recetas.

## Publicar en GitHub Pages

Sube `index.html`, `Catalogo Micros_WOE.xlsx` y, si usas el buscador de almacenes, `OPS Directorio.xlsm` en la misma carpeta. Actualiza tu página con Ctrl + Shift + R. Antes de publicar un directorio corporativo en un repositorio público, verifica los permisos internos.
