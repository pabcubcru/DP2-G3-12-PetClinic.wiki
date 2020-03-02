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


