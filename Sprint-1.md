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
	- Estado: ENPROCESO, RECIBIDO, CANCELADO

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

1. Como administrador quiero poder registrar un pedido. ✔
- Positivo: DADO un administrador con id=1 que quiere hacer un pedido 
CUANDO rellena los campos de proveedor y número de productos, selecciona el producto y pulsa el botón de confirmación 
ENTONCES se le redirige a la vista de detalles de la tienda con el pedido añadido.
- Negativo: DADO un administrador que quiere hacer un pedido con id = 1 
CUANDO rellena los campos de proveedor, pero el número de productos es 0, selecciona el producto y pulsa el botón de confirmación 
ENTONCES salta un mensaje de error indicando que el número de productos tiene que ser como mínimo 1.

2. Como administrador quiero poder modificar el estado de un pedido a RECEIVED. ✔
- Positivo: DADO un administrador que quiere modificar el estado del pedido con id = 1,
CUANDO pulsa el botón de Order Received desde la vista de detalles del pedido
ENTONCES se le muestra los detalles del pedido con id = 1 con el estado a RECEIVED.
- Negativo: DADO un administrador que quiere modificar el estado del pedido con id = 1,
CUANDO el estado del pedido ya está en RECEIVED y realiza la llamada para cambiarlo
ENTONCES se redirige a la vista de error.

3. Como administrador quiero añadir un producto nuevo a la tienda. ✔
- Positivo: DADO un administrador con id=1 que quiere añadir un producto nuevo
CUANDO rellena los campos de nombre, precio y stock correctamente, y pulsa el botón de confirmación
ENTONCES se le muestra la vista de detalles de la tienda con el producto añadido.
- Negativo: DADO un administrador con id=1 que quiere añadir un producto nuevo
CUANDO rellena los campos de stock y precio correctamente pero el nombre es duplicado y pulsa el botón de confirmación
ENTONCES se le muestra la vista del formulario de ese producto con un error en el campo nombre diciendo que ese nombre ya existe.

4. Como administrador quiero poder aplicar un descuento a un producto. ✔
- Positivo: DADO un administrador que quiere aplicar un descuento a un producto con id=1,
CUANDO entra en la vista del producto, pulsa el botón de crear descuento, rellena correctamente los campos de porcentaje, fecha inicio y fecha fin, y pulsa el botón de confirmación
ENTONCES se le muestra la vista del producto con id=1 con el descuento creado y el precio con el descuento aplicado si el descuento está activo.
- Negativo: DADO un administrador que quiere aplicar un descuento a un producto con id=1,
CUANDO entra en la vista del producto, pulsa el botón de crear descuento, rellena correctamente los campos de porcentaje y fecha inicio pero deja en blanco fecha fin, y pulsa el botón de confirmación
ENTONCES se le muestra la vista de creación del descuento con el error de que no puede ser nulo el campo de fecha fin.

5. Como administrador quiero poder modificar el descuento de un producto. ✔ 
- Positivo: DADO un administrador que quiere modificar un descuento con id=1 de un producto con id=1
CUANDO en la vista de detalle del producto pulsa el botón de actualizar descuento, rellena correctamente los campos de porcentaje, fecha inicio y fecha fin y pulsa el botón de confirmación,
ENTONCES se le redirige a la vista de detalle del producto con id=1.
- Negativo:  DADO un administrador que quiere modificar un descuento con id=1 de un producto con id=1
CUANDO en la vista de detalle del producto pulsa el botón de actualizar descuento, rellena correctamente los campos de porcentaje, fecha inicio pero deja en blanco el campo fecha fin y pulsa el botón de confirmación,
ENTONCES se le redirige a la vista de modificación del descuento con id=1 mostrando el error de que no puede dejar en blanco el campo de fecha fin.

6. Como administrador quiero poder modificar un producto. ✔
- Positivo: DADO un administrador que quiere modificar un producto con id=1
CUANDO entra en la vista del producto pulsa el botón editar, rellena correctamente los campos de nombre, precio y stock y pulsa el botón de confirmación ENTONCES se le redirige a la vista del producto con id = 1.
- Negativo: DADO un administrador que quiere modificar un producto con id=1
CUANDO entra en la vista del producto pulsa el botón editar, rellena correctamente los campos de nombre y stock pero no  el campo precio y pulsa el botón de confirmación,
ENTONCES se le muestra la vista de modificación del producto con el error de que no puede dejar en blanco el campo de precio.

7. Como administrador quiero poder borrar un producto. ✔
- Positivo: DADO un administrador que quiere borrar un producto con id=1
CUANDO el producto con id=1 no tiene ningún pedido “EN PROGRESO” y pulsa el botón de "Eliminar producto" desde la vista de detalles ENTONCES se le muestra la vista detalles de la tienda sin el producto eliminado.
- Negativo: DADO un administrador que quiere borrar un producto con id=1
CUANDO el producto con id=1 tiene al menos un pedido “EN PROGRESO” y pulsa el botón de "Eliminar producto" desde la vista de detalles ENTONCES se le redirige a la vista de error.

8. Como administrador quiero modificar una tienda. ✔
- Positivo: DADO un administrador que quiere modificar una tienda con id=1
CUANDO pulsa el botón de modificar tienda en la vista de detalle y rellena el campo nombre correctamente ENTONCES se le muestra la vista detalles de la tienda con id=1.
- Negativo: DADO un administrador que quiere modificar una tienda con id=1
CUANDO pulsa el botón de modificar tienda en la vista de detalle y deja en blanco el campo nombre ENTONCES se le muestra la vista de modificación de la tienda mostrando el error de que no puede dejar en blanco el campo nombre.

9. Como administrador quiero cambiar el estado de un pedido a CANCELADO. ✔
- Positivo: DADO un administrador que quiere cambiar el estado de un pedido con id=1 a CANCELADO
CUANDO en la vista de detalles del producto pulsa el botón de "Eliminar pedido" y dicho pedido se hizo hace menos de 2 días ENTONCES se le muestra la vista detalles de la tienda sin el pedido eliminado.
- Negativo: DADO un administrador que quiere cambiar el estado de un pedido con id=1 a CANCELADO
CUANDO en la vista de detalles del producto pulsa el botón de "Eliminar pedido" y dicho pedido se hizo hace más de 2 días ENTONCES se le redirige a la vista de error.

10. Como administrador quiero borrar un pedido. ✔
- Positivo: DADO un administrador que quiere borrar un pedido con id=1
CUANDO en la vista de detalles del producto pulsa el botón de "Eliminar pedido" y dicho pedido tiene el estado CANCELADO d ENTONCES se le muestra la vista detalles de la tienda sin el pedido eliminado.
- Negativo: DADO un administrador que quiere borrar un pedido con id=1
CUANDO en la vista de detalles del producto pulsa el botón de "Eliminar pedido" y dicho pedido no tiene el estado CANCELADO ENTONCES se le redirige a la vista de error.

11. Como administrador quiero registrar a una mascota en una hospitalización. ✔
- Positivo: DADO un administrador con id=1 que quiere registrar a una mascota con id=1 en una hospitalización
CUANDO rellena los campos de diagnóstico, tratamiento y precio total y pulsa el botón de confirmación
ENTONCES se registra correctamente la hospitalización, queda reflejada en el historial de la mascota y el estado de la mascota cambia a 'SICK'.
- Negativo: DADO un administrador con id=1 que quiere registrar a una mascota con id=1 en una hospitalización
CUANDO rellena los campos de tratamiento y diagnóstico pero no el precio total y pulsa el botón de confirmación
ENTONCES salta un error que indica que no puede dejar el campo precio total vacío.

12. Como administrador quiero editar una hospitalización. ✔
- Positivo: DADO un administrador con id=1 que quiere modificar los datos de hospitalización de una mascota con id=1
CUANDO actualiza la información sin dejar ningún campo en blanco y pulsa el botón de confirmación
ENTONCES se le redirige a la vista de detalles del dueño de la mascota con id=1.
- Negativo:  DADO un administrador con id=1 que quiere modificar los datos de hospitalización de una mascota con id=1
CUANDO actualiza el informe e introduce el campo precio en negativo lanza un error y pulsa el botón de confirmación
ENTONCES le salta un error que indica que el precio no puede ser negativo.

13. Como administrador quiero eliminar una hospitalización.  ✔ 
- Positivo: DADO un administrador con id=1 que quiere eliminar una hospitalización con id=1
CUANDO el estado de la hospitalización es "DISCHARGED" y pulsa el botón de eliminar 
ENTONCES se elimina correctamente la hospitalización y se le redirige a la vista de detalle del dueño.
- Negativo: DADO un administrador con id=1 que quiere eliminar una hospitalización con id=1
CUANDO el estado de la hospitalización es "HOSPITALISED" y hace un get a la URL de eliminar la hospitalización
ENTONCES se le redirige a la vista de error.

14. Como administrador quiero registrar a una mascota en una estancia. ✔
- Positivo: DADO un administrador que quiere registrar a una mascota con id=1 en una estancia
CUANDO pulsa el botón de añadir estancia, rellena los campos de fecha inicial, fecha final, cuidados especiales y precio y pulsa el botón de confirmación
ENTONCES se registra correctamente la estancia y se redirige a la vista de detalles del dueño de la mascota con id=1, dónde se muestra la estancia.
- Negativo: DADO un administrador que quiere registrar a una mascota con id=1 en una estancia
CUANDO pulsa el botón de añadir estancia, rellena los campos de fecha inicial, cuidados especiales y precio pero no fecha final y pulsa el botón de confirmación
ENTONCES le salta un error que la fecha final no puede ser nula.

15. Como administrador quiero editar una estancia. ✔
- Positivo: DADO un administrador que quiere editar una estancia con id=1
CUANDO pulsa el botón de actualizar estancia, modifica el campo deseado sin dejar ninguno en blanco y correctamente las fechas y pulsa el botón de confirmación
ENTONCES se actualiza correctamente la estancia con id=1 y se redirige a la vista de detalles del dueño de la mascota con id=1, dónde se muestra la estancia actualizada.
- Negativo: DADO un administrador que quiere editar una estancia con id=1
CUANDO pulsa el botón de actualizar estancia, modifica el campo deseado sin dejar ninguno en blanco pero la fecha final es anterior a la fecha inicio y pulsa el botón de confirmación
ENTONCES le salta un error que la fecha final no puede ser anterior a la fecha inicio.

16. Como administrador quiero poder borrar a una mascota.  ✔
- Positivo: DADO un administrador con id= 1  que quiere borrar una mascota con id=1
CUANDO la mascota tiene el estado a "HEALTHY" y pulsa el botón de eliminar
ENTONCES se elimina correctamente la mascota y se le redirige a la vista de detalles del dueño.
- Negativo: DADO un administrador con id= 1  que quiere borrar una mascota con id=1
CUANDO la mascota tiene el estado a "SICK" y hace un get a la URL de eliminar la mascota
ENTONCES se le redirige a la vista de error.

17. Como administrador quiero dar por finalizada una estancia. ✔
- Positivo: DADO un administrador con id=1 que quiere dar por finalizada una estancia con id=1
CUANDO pulsa el botón de finalizar estancia en la vista de detalles de la estancia
ENTONCES la fecha de finalización se cambia a la fecha actual y se redirige a la vista de detalles del dueño.
- Negativo: DADO un administrador con id=1 que quiere dar por finalizada una estancia con id=1
CUANDO hace un get a la URL de dar por finalizada la estancia
ENTONCES se redirige a la vista de error.

18. Como administrador quiero borrar un descuento aplicado a un producto. ✔
- Positivo: DADO un administrador con id=1 que quiere borrar un descuento con id =1 aplicado a un producto con id=1 
CUANDO en la vista de detalles del producto pulsa el botón de eliminar descuento ENTONCES se le redirige a la vista de detalles del producto sin el descuento.
- Negativo: DADO un administrador con id=1 que quiere borrar un descuento con id =1 aplicado a un producto con id=1 
CUANDO se hace la llamada para borrar un descuento con id=2, pero ese descuento no existe ENTONCES se le redirige a la vista de error.

19. Como administrador quiero eliminar una estancia. 
- Positivo: DADO un administrador con id=1 que quiere eliminar una estancia con id=1 
CUANDO la estancia no está activa y se  pulsa el botón de eliminar 
ENTONCES se elimina correctamente la estancia y se le redirige a la vista de detalle del dueño.
- Negativo: DADO un administrador con id=1 que quiere eliminar una estancia con id=1
CUANDO esa estancia está activa y se hace un get a la URL de eliminar dicha estancia 
ENTONCES se le redirige a la vista de error.

20. Como administrador quiero crear un nuevo veterinario.
- Positivo: DADO un administrador con id=1 que quiere crear un veterinario 
CUANDO pulsa el botón de añadir veterinario y rellena los campos correctamente
ENTONCES se crea correctamente el veterinario.
- Negativo: DADO un administrador con id=1 que quiere crear un veterinario 
CUANDO pulsa el botón de añadir veterinario y deja campos vacíos en el formulario
ENTONCES salta el error y se le redirige al formulario.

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