**DESCRIPCIÓN DEL PROYECTO**

Nuestra aplicación web seguirá la misma temática que Pet Clinic, a la que añadiremos nuevas funcionalidades, que dependiendo del rol del usuario, tendrá diferentes privilegios.
Estas funcionalidades son; hospitalización, en la que como veterinario podrás dar de alta a una mascota para que el dueño la recoja, y como administrador podrás realizar un informe entre otras cosas; estancia, en la que una mascota quedará a cargo de la clínica, y como administrador podrás saber el estado de la mascota, tendrás acceso a los datos del dueño; tienda, en la que el administrador podrá llevar a cabo la gestión de los productos, ya sea el stock, el precio o ponerlos a la venta; descuento, que serán aplicados a dichos productos que estén a la venta; y por último, pedidos, que los llevará a cabo el administrador.

**ENTIDADES**

1. TIENDA
	- Nombre
	- Productos*
	- Pedidos*

2. PEDIDO
	- Proveedor
	- Tienda*
	- Producto*
	- Nº de productos
	- FechaPedido
	- Estado: ENPROCESO, RECIBIDO

3. PRODUCTO
	- Nombre
	- Precio
	- Descuento*
	- Tienda*
	- Stock

4. DESCUENTO
	- Porcentaje
	- Nombre
	- FechaInicio
	- FechaFin

5. HOSPITALIZACIÓN
	- Pet**
	- FechaInicio
	- FechaFin
	- Diagnostico
	- Tratamiento
	- Vet**
	- PrecioTotal
	- Estado: HOSPITALIZADO, ALTA

6. ESTANCIA
	- Pet**
	- FechaInicio
	- FechaFin
	- Precio
	- Cuidados especiales

*: Entidades creadas por estudiantes.
**: Entidades ya creadas para el proyecto.

**HISTORIAS DE USUARIO**

1. Como administrador quiero poder hacer un pedido a un proveedor.
- Positivo: DADO un administrador que quiere hacer un pedido con id = 1 
CUANDO rellena los campos de proveedor y número de productos, selecciona el producto y la tienda y pulsa el botón de confirmación 
ENTONCES le tiene que aparecer la página de vista del pedido.
- Negativo: DADO un administrador que quiere hacer un pedido con id = 1 
CUANDO rellena los campos de proveedor, pero deja en blanco el número de productos, selecciona el producto y la tienda y pulsa el botón de confirmación 
ENTONCES salta un mensaje de error indicando que no puede dejar en blanco el número de productos.
2. Como administrador quiero poder modificar el estado de un pedido a RECEIVED.
- Positivo: DADO un administrador que quiere modificar el estado del pedido con id = 1,
CUANDO pulsa el botón de Order Received
ENTONCES se le muestra los detalles del pedido con id = 1 con el estado a RECEIVED.
- Negativo: DADO un administrador que quiere modificar el estado del pedido con id = 1,
CUANDO el estado del pedido ya está en RECEIVED y realiza la llamada para cambiarlo
ENTONCES se redirige a la vista de error.
3. Como administrador quiero añadir un producto nuevo a la tienda.
- Positivo: DADO un administrador que quiere añadir un producto nuevo
CUANDO rellena los campos de nombre, precio y stock correctamente, y pulsa el botón de confirmación
ENTONCES se le muestra la vista de detalles del producto.
- Negativo: DADO un administrador que quiere añadir un producto nuevo
CUANDO rellena los campos de nombre y precio correctamente pero deja el campo stock vacío y pulsa el botón de confirmación
ENTONCES se le muestra la vista del formulario de ese producto con un error en el campo stock diciendo que no lo puede dejar vacío.
4. Como administrador quiero poder aplicar un descuento a un producto.
- Positivo: DADO un administrador que quiere aplicar un descuento a un producto con id=1,
CUANDO entra en la vista del producto, pulsa el botón de crear descuento, rellena correctamente los campos de porcentaje, nombre, fecha inicio y fecha fin, y pulsa el botón de confirmación
ENTONCES se le muestra la vista del producto con id=1 con el descuento creado y el precio con el descuento aplicado.
- Negativo: DADO un administrador que quiere aplicar un descuento a un producto con id=1,
CUANDO entra en la vista del producto, pulsa el botón de crear descuento, rellena correctamente los campos de porcentaje, nombre y fecha inicio pero deja en blanco fecha fin, y pulsa el botón de confirmación
ENTONCES se le muestra la vista de creación del descuento con el error de que no puede dejar en blanco el campo de fecha fin.
5. Como administrador quiero poder modificar el descuento de un producto.
- Positivo: DADO un administrador que quiere modificar un descuento con id=1 de un producto con id=1
CUANDO en la vista de detalle del producto pulsa el botón de actualizar descuento, rellena correctamente los campos de porcentaje, fecha inicio y fecha fin y pulsa el botón de confirmación,
ENTONCES se le redirige a la vista de detalle del producto con id=1.
- Negativo:  DADO un administrador que quiere modificar un descuento con id=1 de un producto con id=1
CUANDO en la vista de detalle del producto pulsa el botón de actualizar descuento, rellena correctamente los campos de porcentaje, fecha inicio pero deja en blanco el campo fecha fin y pulsa el botón de confirmación,
ENTONCES se le redirige a la vista de modificación del descuento con id=1 mostrando el error de que no puede dejar en blanco el campo de fecha fin.
6. Como administrador quiero poder modificar un producto.
- Positivo: DADO un administrador que quiere modificar un producto con id=1
CUANDO entra en la vista del producto pulsa el botón editar, rellena correctamente los campos de nombre, precio y stock y pulsa el botón de confirmación ENTONCES se le redirige a la vista del producto con id = 1.
- Negativo: DADO un administrador que quiere modificar un producto con id=1
CUANDO entra en la vista del producto pulsa el botón editar, rellena correctamente los campos de nombre y stock pero no  el campo precio y pulsa el botón de confirmación,
ENTONCES se le muestra la vista de modificación del producto con el error de que no puede dejar en blanco el campo de precio.
7. Como administrador quiero poder borrar un producto.
- Positivo: DADO un administrador que quiere borrar un producto con id=1
CUANDO el producto con id=1 no tiene ningún pedido “EN PROGRESO” y pulsa el botón de "Eliminar producto" desde la vista de detalles ENTONCES se le muestra la vista detalles de la tienda sin el producto eliminado.
- Negativo: DADO un administrador que quiere borrar un producto con id=1
CUANDO el producto con id=1 tiene al menos un pedido “EN PROGRESO” y pulsa el botón de "Eliminar producto" desde la vista de detalles ENTONCES se le redirige a la vista de error.
8. Como administrador quiero que se actualice el stock de un producto.
- Positivo: DADO un administrador que quiere actualizar el stock a un producto con id=1
CUANDO rellena el campo del stock  correctamente y pulsa el botón de confirmación
ENTONCES avanza a la siguiente página.
- Negativo: DADO un administrador que quiere actualizar el stock a un producto con id=1.
CUANDO no rellena correctamente o deja en blanco el campo del stock y pulsa el botón de confirmación
ENTONCES se envía un mensaje de error al campo de stock.
9. Como veterinario quiero modificar el estado de hospitalización de una mascota para actualizar la información.
- Positivo: DADO un veterinario que quiere dar de alta a una mascota
CUANDO actualiza el estado a ALTA y pulsa el botón de confirmación
ENTONCES avanza a la siguiente página.
- Negativo: DADO un veterinario que quiere dar de alta a una mascota
CUANDO actualiza el estado a ALTA y no guarda los cambios
ENTONCES no se actualiza la información.
10. Como usuario quiero disponer de un diagnóstico de mi mascota para conocer el estado de su salud.
- Positivo: DADO un usuario que quiere conocer el diagnóstico de su mascota
CUANDO accede a la aplicación
ENTONCES puede ver el estado del diagnóstico
- Negativo: DADO un usuario que quiere conocer el diagnóstico de su mascota
CUANDO accede a la aplicación no se ha actualizado la información
ENTONCES no puede ver el estado del diagnóstico
11. Como usuario quiero un informe diario de mi mascota para conocer su estado de salud.
- Positivo: DADO un usuario que quiere conocer el estado de salud de su mascota
CUANDO accede a la aplicación
ENTONCES puede ver el informe diario
- Negativo: DADO un usuario que quiere conocer el estado de salud de su mascota
CUANDO accede a la aplicación, no se ha actualizado el informe diario
ENTONCES no puede ver el informe diario
12. Como administrador quiero un informe de salud de todas las mascotas hospitalizadas para gestionar mejor la hospitalización.
- Positivo: DADO un administrador que quiere conocer el estado de salud de todas las mascotas
CUANDO accede a la aplicación
ENTONCES puede ver el informe diario
- Negativo:DADO un administrador que quiere conocer el estado de salud de todas las mascotas
CUANDO accede a la aplicación, no se han actualizado los informes
ENTONCES no puede ver un informe de salud de todas las mascotas hospitalizadas.
13. Como administrador quiero registrar a una mascota en una estancia.
- Positivo: DADO un administrador que quiere registrar a una mascota en una estancia
CUANDO rellena los campos de fecha inicial, fecha final, cuidados especiales y precio y pulsa el botón de confirmación
ENTONCES se registra correctamente la estancia y queda reflejada en el historial de la mascota.
- Negativo: DADO un administrador que quiere registrar a su mascota en una estancia con 
CUANDO rellena todos los campos pero la fecha de inicio es posterior a la fecha final y pulsa el botón de confirmación
ENTONCES le salta un error que la fecha de inicio no puede ser posterior a la fecha final.
14. Como usuario quiero saber el estado de mi mascota para estar informado.
- Positivo: DADO un usuario que quiere conocer el estado de su mascota
CUANDO accede a la aplicación
ENTONCES puede ver el estado de su mascota
- Negativo: DADO un usuario que quiere conocer el estado de su mascota
CUANDO accede a la aplicación no está actualizado el estado
ENTONCES no puede ver el estado de su mascota
15. Como administrador quiero conocer los datos del dueño que deja a cargo la mascota para tener información de contacto.
- Positivo: DADO un administrador que quiere conocer los datos del dueño que deja a cargo la mascota
CUANDO comprueba que los datos están introducidos correctamente
ENTONCES accede a la información del contacto.
- Negativo: DADO un administrador que quiere conocer los datos del dueño que deja a cargo la mascota
CUANDO comprueba que hay datos erróneos o incoherentes
ENTONCES no puede acceder a la información de contacto.
16. Como administrador quiero cambiar el estado de la mascota.
- Positivo: DADO un administrador con id= 1 que quiere cambiar el estado de la mascota con id = 1
CUANDO pulsa el botón de actualizar mascota y lo modifica  
ENTONCES se le redirige a la vista de la mascota con id=1.
- Negativo: DADO un administrador con id=1 que quiere cambiar el estado de la mascota con id=1
CUANDO modifica el estado de la mascota pero sigue en estado de hospitalización
ENTONCES salta un error que no se puede cambiar el estado de la mascota hasta que no se actualice el estado de hospitalización.
17. Como administrador quiero poder crear descuentos para aplicarlo a un producto.
- Positivo: DADO un administrador que quiere crear descuentos
CUANDO rellena todos los campos correctamente
ENTONCES se aplica el descuento al producto.
- Negativo: DADO un administrador que quiere crear descuentos
CUANDO rellena incorrectamente el campo de descuento a aplicar o lo quiere aplicar a un producto que no está en stock
ENTONCES salta un mensaje de error al campo de descuento.
18. Como administrador quiero poder modificar el porcentaje de descuento para mi beneficio.
- Positivo: DADO un administrador que quiere modificar el porcentaje de descuento de un producto con id=1
CUANDO rellena todos los campos obligatorios y pulsa el botón de confirmación ENTONCES se actualiza el porcentaje de descuento.
- Negativo: DADO un administrador que quiere modificar el porcentaje de descuento de un proucto con id=1
CUANDO modifica incorrectamente el campo de porcentaje de descuento y pulsa el botón de confirmación, ENTONCES salta un mensaje de error indicando que no puede dejarlo en blanco.
19. Como administrador quiero poder modificar las fechas de inicio o finalización para ampliar o reducir el plazo.
- Positivo: DADO un administrador que quiere modificar las fechas de inicio o finalización
CUANDO rellena todos los campos obligatorios correctamente y pulsa el botón de confirmación ENTONCES se actualizan las fechas.
- Negativo: DADO un administrador que quiere modificar las fechas de inicio o finalización
CUANDO introduce fechas erróneas o deja en blanco el campo de fecha de inicio y finalización y pulsa el botón de confirmación, ENTONCES salta un mensaje de error en el campo correspondiente.
20. Como administrador quiero conocer el número de mascotas de un cliente para poder ofrecerle descuentos.	
- Positivo: DADO un administrador que quiere crear descuentos
CUANDO un cliente tiene más de una mascota
ENTONCES se aplica el descuento según el número de animales.
- Negativo: DADO un administrador que quiere crear descuentos
CUANDO un cliente no tiene ninguna mascota
ENTONCES salta un mensaje de error indicando que no se pueden aplicar descuentos.

**PLANIFICACIÓN SIGUIENTES SPRINTS**

1. **Pareja 1**: Concepción Márquez Redondo y Pablo Cubero Cruz.

2. **Pareja 2**: Pablo García Cerrejón y Alejandro Manzano Dorado.

- Pareja 1 se le asignan de la 1 a la 10 historia de usuario.
- Pareja 2 se le asignan de la 11 a la 20 historia de usuario.
- Conforme la pareja 1 implemente alguna historia, la pareja 2 le implementa las pruebas necesarias. Y viceversa. 

**INDICACIONES**

- Nivel 2.
- Cada pareja ha añadido unas cuantas entidades con sus atributos, y unas historias de usuario de dichas entidades. Cuando cada pareja tenia terminado su trabajo, se puso en común y nos quedamos con las mejores entidades y las historias de usuarios más completas, siempre teniendo en cuenta los requisitos.
- Este Sprint ha sido cómodo y relativamente rápido, ya que no tenía mucha complejidad. El esfuerzo de cada pareja ha sido poco, debido a lo dicho antes.