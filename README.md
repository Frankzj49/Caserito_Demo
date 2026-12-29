# Caserito · Demo

Sistema web de punto de venta y gestión para minimarkets y negocios de barrio en Chile.

> Esta demo usa **datos ficticios**. El código fuente es privado; este repositorio solo presenta el proyecto.

## Demo en línea

**https://caserito-demo.web.app**

En la pantalla de acceso hay dos botones: **Entrar como administrador** y **Entrar a la caja**. El PIN de la caja es `1111` o `2222`.

Las cuentas son compartidas: lo que hagas lo pueden ver otras personas y los datos se restauran cada cierto tiempo.

## Capturas

![Pantalla de caja con una venta en curso de tres productos y su total](capturas/caja.jpg)

![Pantalla de acceso de la demo, con los botones para entrar como administrador o a la caja](capturas/acceso.png)

![Lista de productos del panel de administración, con categoría, proveedor, precio y stock](capturas/productos.jpg)

## Qué hace

**Caja**
- El empleado se identifica con un PIN y abre su turno con el efectivo inicial.
- Venta por nombre o con lector de códigos de barras, por unidad o por peso.
- Cobro en efectivo (con vuelto) o tarjeta, y comprobante interno imprimible.
- Retiros, ingresos y cierre de turno con conteo de efectivo.

**Administrador**
- Productos, categorías, proveedores y ajuste de stock.
- Cajas y empleados.
- Notificaciones de actividad y stock.
- Aprobación en tiempo real de descuentos, cambios de precio, productos quitados y anulaciones.

## Tecnologías

- Vue 3, Vite, Pinia y Vue Router (JavaScript)
- Firebase Authentication, Cloud Firestore y Hosting
- Reglas de seguridad de Firestore con pruebas automáticas

## Estado

En desarrollo. Todavía no incluye historial completo de ventas en el panel, importación desde CSV ni modo sin conexión. El comprobante no es una boleta tributaria.

## Derechos

Todos los derechos reservados.
