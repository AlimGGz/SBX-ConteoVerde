# ConteoVerde V36.0.3 · Rubí

Aplicación completa de inventario para GitHub Pages. Mantiene las funciones de V35 · Zafiro y agrega **lectura continua de códigos QR con SAP** desde el buscador.

## Qué cambió

- Se retiraron **Actualizar pesos (KG)** y el estado de actualización del menú de herramientas. Esto **no desactiva Por peso KG**: la aplicación sigue leyendo `item_pesos.xlsx` automáticamente al entrar, y mantiene la regla fija de **1.42 KG** para todos los jarabes. Las bases sin medida continúan bloqueadas para pesaje.
- Hay un **botón de cámara** al lado del buscador del inventario general y del buscador de los Conteos diarios (Alimentos, Leches y Vasos).
- **Primera pulsación:** solicita permiso y mantiene la cámara encendida. **Segunda pulsación:** apaga la cámara y libera el dispositivo. En la vista flotante también hay un botón «Apagar».
- **Ahorro de batería:** si cambias de pestaña, sales a otra aplicación, minimizas el navegador, cierras la página o Android suspende la pestaña, el video se detiene y se libera la cámara. Al regresar **no se activa automáticamente**; tendrás que pulsar de nuevo el icono.
- El video se muestra en una ventana **movible**: arrastra su cabecera si tapa los botones del Paso 3.
- Cada QR que contenga un **SAP** selecciona el producto del Excel inicial, lleva al **Paso 3 · Contabilizar** y **enfoca el campo para introducir la cantidad**. La cámara **permanece encendida** mientras ConteoVerde esté visible.
- Cuando el teclado de Android permita la apertura automática, se mostrará tras escanear. Por las restricciones del propio navegador, algunos equipos no abren el teclado por un evento de cámara: en ese caso, toca **«⌨ Escribir cantidad»** en la ventana flotante. No es necesario apagar el lector.
- Si el SAP está solo en el Catálogo GitHub, aparece en la búsqueda con **+ Agregar** para incorporarlo explícitamente; no se agrega sin confirmación.
- Si estás en un Conteo diario iniciado, el QR selecciona su producto en esa lista. Si no pertenece a la categoría, no inventa ni agrega un producto automáticamente.
- Un QR **no suma ni resta cantidades**; siempre hay que ingresar la cantidad y pulsar «Sumar».
- Se evita repetir continuamente el mismo QR que sigue frente a la cámara; para volver a leerlo, aléjalo un instante y vuelve a apuntar.

## Publicación en GitHub Pages

Coloca estos archivos en la **misma carpeta** desde la que publicas GitHub Pages:

- `index.html` — aplicación V36.0.3 · Rubí.
- `Catalogo Micros_WOE.xlsx` — catálogo maestro, hoja `SAP`.
- `OPS Directorio.xlsm` — directorio de almacenes, columnas A, B y AP.
- `item_pesos.xlsx` — equivalencias para «Por peso KG».

**Para actualizar una instalación que ya tiene los tres archivos de datos, solo es necesario reemplazar `index.html`.** Actualiza la página con `Ctrl + Shift + R` o borra la caché si sigue mostrando una versión anterior. Comprueba la insignia **V36.0.3 · RUBÍ**.

**Aviso de datos:** GitHub Pages suele ser público. Comprueba la autorización de tu empresa para alojar el catálogo y directorio OPS antes de publicarlos.

## Operación recomendada en teléfono

1. Antes de cada inventario nuevo, usa **Menú → Actualizar Excel** y carga el reporte de inventario vigente. **Actualizar lista Merch** no sustituye este paso. Si continúas un inventario anterior, exporta un respaldo antes de reemplazar el Excel.
2. Abre el inventario y pulsa el **icono de cámara** junto a «Buscar por nombre, SAP, DIA o SKU POS…».
3. Concede acceso a la cámara cuando el navegador lo solicite. La vista de cámara permanecerá encendida.
4. Apunta al QR de la etiqueta; debe codificar el SAP, por ejemplo `162528`. También se aceptan textos como `SAP: 162528`.
5. Comprueba el producto seleccionado en **Paso 3 · Contabilizar**. El campo **Cantidad** quedará enfocado. Si tu Android no despliega el teclado automáticamente, pulsa **«⌨ Escribir cantidad»** en el recuadro de cámara. Captura la cantidad y pulsa **+ Sumar**. El QR no la suma por sí solo.
6. Apunta a otro QR: el lector continúa activo y buscará el siguiente producto.
7. Al finalizar, pulsa de nuevo el icono de cámara o **✕ Apagar** en la ventana flotante. Si abandonas Chrome o cambias a otra aplicación, la cámara se apagará automáticamente; al regresar tendrás que activarla si deseas seguir escaneando.

## Compatibilidad y solución de problemas

- **Se requiere HTTPS** o `localhost` para utilizar la cámara; GitHub Pages proporciona HTTPS.
- **Android:** se recomienda Chrome actualizado. Primero se intenta el lector QR nativo del navegador (`BarcodeDetector`). Si no está disponible, la aplicación intenta cargar un lector de respaldo `jsQR` desde el servicio CDN `cdn.jsdelivr.net`; eso requiere conexión y puede estar bloqueado en redes corporativas. En tal caso, la búsqueda manual sigue disponible.
- **«Permiso denegado»**: permite la cámara en los ajustes de privacidad del sitio, cierra aplicaciones que usen la cámara y vuelve a pulsar el icono.
- **Cámara negra o congelada**: comprueba que otra aplicación no esté usando la cámara, cierra y vuelve a abrir el escáner, y reinicia Chrome si hace falta.
- **QR sin SAP válido**: debe contener un SAP de 5 a 8 dígitos; los QR de enlaces u otros datos no se interpretan automáticamente como SAP.
- **SAP no encontrado**: confirma que el producto esté en el Excel principal o en el Catálogo GitHub publicado. Si está solo en el catálogo, usa **+ Agregar**.
- **La ventana tapa un botón**: mueve la ventana flotante arrastrando su cabecera.
- **Cuenta cero tras escanear**: es correcto hasta que el usuario registre una cantidad con **+ Sumar**.
- **Conteo diario**: inicia primero una sesión y luego escanea; un QR que no corresponda a la lista no crea movimientos.
- **El artículo aparece, pero no sale el teclado**: el campo cantidad está enfocado, pero Android puede exigir un toque real; usa el botón **⌨ Escribir cantidad** que aparece al reconocer el SAP.
- **La cámara se apaga al cambiar de aplicación**: es intencional para ahorrar batería. Regresa a ConteoVerde y toca el icono de cámara para volver a escanear.

## Seguridad y privacidad

El video se procesa dentro del navegador del usuario y no se carga a un servidor de ConteoVerde. Si el navegador no dispone de un lector QR nativo, puede descargarse el código del lector de respaldo a través del CDN indicado. Al apagar la cámara, ConteoVerde detiene las pistas de video (`MediaStreamTrack.stop()`). El uso continuado de la cámara aumenta el consumo de batería.

## Compatibilidad funcional

Se conservan la búsqueda por SAP/SKU POS, conteos diarios con caducidad, conteo físico PDF/Excel, dictado con y sin voz, temporizador, referencia de inventario anterior, opción Por peso KG, pre-ensambles, sumar conteos, directorio de almacenes, modo oscuro e historiales.
