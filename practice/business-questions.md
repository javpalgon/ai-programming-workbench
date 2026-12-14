# Peticiones de negocio — extractos de clientes, pedidos y productos

Datos: clientes, pedidos y catálogo de productos.

---

**1.** Necesito una lista corta, de diez personas, con el nombre completo de cada cliente y su correo. Es para una prueba de mailing.

**2.** ¿En qué países tenemos clientes que se registraron con un correo acabado en `.com`? Quiero cada país una sola vez.

**3.** Sacad los pedidos que siguen en `pending` o `processing` y cuyo importe total está entre 1.000 y 4.000. Para cada uno quiero el identificador, el estado, cómo pagaron y el importe.

**4.** ¿Cuáles son los cinco pedidos de más importe? Si dos empatan, quedémonos con el que tuvo el envío más barato.

**5.** Por forma de pago: cuántos pedidos hay, cuánto hemos facturado en total y cuál es el coste medio de envío.

**6.** ¿En qué países tenemos una base de clientes grande? Entiendo “grande” como más de 30 clientes. Ordenad de más a menos.

**7.** En el catálogo quiero ver el surtido por rango de precio: barato (menos de 300), medio (menos de 700) y caro (el resto). De cada rango, cuántos productos hay y cuántos de esos están descatalogados.

**8.** De China e Indonesia, ¿qué clientes han hecho algún pedido por encima de la media de importe de todos los pedidos de la empresa?

**9.**
- a) Por cliente: nombre, país, cuántos pedidos tiene y cuánto ha gastado en total. Solo quienes sí han comprado.
- b) Y la lista de clientes que todavía no han hecho ningún pedido.

**10.**
- a) Una única lista de países: los de residencia de los clientes y los de destino de los envíos, sin repetir.
- b) Dentro de cada estado de pedido, los tres de mayor importe.
