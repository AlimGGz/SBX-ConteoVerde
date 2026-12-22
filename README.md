# ConteoVerde V33 · Esmeralda

Esta versión incorpora dos cambios visuales y estadísticos; conserva todas las funciones de V32.

## 1. Referencia del último inventario en cero

En el **Paso 3**, el recuadro grande **Total contado por unidad** cambia a un naranja muy suave solamente cuando el `previousStock.amount` leído del Excel inicial es numéricamente igual a **0**. No cambia por que el conteo actual sea cero. Sin dato previo, o cuando la referencia es positiva, permanece el verde. El texto pequeño de referencia continúa indicando si se usó **Inv. Inicial** o **Inv. Final** y la fecha del corte. Funciona también con modo oscuro.

## 2. Estadísticas de visitas en el pie de la aplicación

La parte inferior muestra dos métricas:

- **Visitas**: número de sesiones del navegador reportadas al servicio. Cada sesión de pestaña cuenta una vez, por lo que recargar repetidamente no la incrementa.
- **Dispositivos aproximados**: el navegador anota localmente que ese dispositivo/perfil ya se contabilizó. Una persona puede usar varios dispositivos y varios usuarios pueden compartir uno; **no representa personas únicas verificadas**.

Las dos métricas son globales para la **misma URL publicada** y comienzan desde V33. No incluyen retrospectivamente visitas anteriores. Se usa [Count API (mileshilliard.com)](https://countapi.mileshilliard.com/), un servicio de terceros sin cuentas ni claves; sus valores públicos pueden ser consultados o manipulados por terceros, por lo que son **orientativos, no una auditoría**. Al consultar ese servicio el navegador le hace una petición HTTPS estándar (el proveedor podría ver metadatos de conexión como dirección IP). No se transmiten nombres, datos de inventario, SAP, CC ni credenciales. Si la red, una política corporativa o un bloqueador impiden llegar al servicio, aparece **No disp.** sin interrumpir el conteo. El contador global no se activa al probar en localhost o HTTP.

El uso de `Borrar información` **no borra** las estadísticas globales ni la marca que impide duplicar los dispositivos. Al borrar el almacenamiento del navegador o abrir en modo incógnito, puede contarse como un nuevo dispositivo.

## 3. Nombre de la versión

**V33 · Esmeralda**. A partir de esta versión cada actualización recibirá un nombre de mineral o piedra preciosa.

## Publicación en GitHub Pages

Sube a la misma carpeta publicada:

1. `index.html` (obligatorio)
2. `Catalogo Micros_WOE.xlsx` (catálogo maestro)
3. `OPS Directorio.xlsm` (opcional, para el buscador de almacenes)

Recarga tu página con **Ctrl + Shift + R**. El contador iniciará en **0** en una página sin visitas registradas y comenzará a aumentar con nuevas sesiones y dispositivos. La disponibilidad del servicio externo no puede garantizarse desde un dispositivo particular.

**Aviso corporativo:** estos archivos pueden ser públicos si tu repositorio y tu GitHub Pages lo son. Verifica que la publicación del directorio y catálogo esté autorizada.
