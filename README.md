# ConteoVerde V20 · Catálogo maestro y controles de inventario

Sitio estático listo para GitHub Pages. Publica `index.html` en la raíz del repositorio (reemplazando el anterior). Los datos del inventario general y los conteos diarios anteriores se conservan en el almacenamiento del mismo navegador siempre que no se borren sus datos de sitio.

## Catálogo maestro de SharePoint

La parte superior incluye **⌕ Catálogo**. Puedes buscar por nombre, SAP, SKU, SKU POS, código DIA y otros campos que existan en el Excel. Al agregar un artículo desde el catálogo maestro se guarda su origen **Catálogo nube**, se distingue en **morado** y conserva código SAP, familia, unidad, SKU, SKU POS, código DIA y los campos del Excel en los datos del navegador. En el reporte Excel se incluye Origen, SKU y SKU POS, y en PDF una marca de catálogo nube.

El vínculo SharePoint proporcionado por el usuario se abrió sin éxito desde el entorno de desarrollo. Al presionar **Actualizar desde SharePoint**, la aplicación intenta una descarga directa desde el enlace; **no puede superar los controles de acceso Microsoft 365 ni las restricciones CORS**. Si la descarga falla: presiona *Abrir Excel en SharePoint*, inicia sesión si es necesario, descarga el archivo Excel original y cárgalo con *Cargar Excel del catálogo*. Se conserva en IndexedDB del mismo dispositivo. **No hay sincronización automática garantizada con un SharePoint privado**. Para sincronizar de forma corporativa y sin subir cada archivo manualmente será necesario implementar Microsoft Graph con inicio de sesión de Microsoft Entra ID y los permisos adecuados, o un servicio corporativo de lectura aprobado.

En el inventario general, buscar un artículo ausente del Excel inicial intenta consultar SharePoint una sola vez si todavía no hay catálogo local, y muestra coincidencias del catálogo maestro almacenado, siempre que esté actualizado; puedes seleccionar *Agregar*. Los nombres originales y los totales del inventario inicial no se sobrescriben. La búsqueda automática utiliza la última copia descargada o cacheada; no inventa datos.

## Validación de fecha

Al exportar el inventario general (Excel, PDF o Dictado), se compara la **fecha local del primer movimiento** (o la de importación cuando aún no hay movimientos) contra la **fecha actual del dispositivo**. En conteos diarios se compara la fecha de inicio de la sesión. Si no coincide, aparece advertencia y puedes decidir si continuar o cancelar. Esta comprobación no verifica contra servidores horarios externos y no detecta relojes de dispositivo manipulados.

## Historial

* Inventario general: últimos **30 movimientos** en el panel de actividad.
* Cada artículo del inventario general: últimos **15 movimientos**.
* Los registros históricos se conservan completos, no se recortan en el almacenamiento.

## Pruebas recomendadas

1. Carga tu inventario inicial `.xls` o `.xlsx`.
2. Abre Catálogo y carga una copia real del Excel SharePoint. Busca por nombre y SAP y agrega un artículo ausente. Confirma que aparece morado y en PDF/Excel con origen.
3. Registra 31 movimientos en productos y comprueba que solo aparecen los 30 más recientes del inventario; registra 16 movimientos en uno y comprueba que muestra 15.
4. Cambia temporalmente la fecha de inicio de una sesión de pruebas en el almacenamiento local para verificar la advertencia de exportación. Restaura el reloj real del dispositivo antes de usar el sistema en producción.
5. Verifica en tu teléfono la compatibilidad de fechas, descargas y permisos de SharePoint. Nunca compartas una copia del catálogo corporativo con personas sin autorización.
