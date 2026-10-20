# 7.1.1 Administrador

RF-ADM-01 El sistema deberá mostrar al administrador una lista de todos los usuarios registrados, con su nombre, correo y estado.

RF-ADM-02 El sistema deberá permitir al administrador agregar nuevos usuarios, solicitando como mínimo nombre, correo electrónico, contraseña y rol.

RF-ADM-03 El sistema deberá validar que el correo electrónico de un nuevo usuario no esté registrado previamente.

RF-ADM-04 El sistema deberá permitir al administrador consultar los detalles de un usuario, incluyendo sus datos de contacto, rol, estado y reservaciones asociadas.

RF-ADM-05 El sistema deberá permitir al administrador actualizar el estado de un usuario (por ejemplo, activo o inactivo).

RF-ADM-06 El sistema deberá impedir el inicio de sesión de los usuarios con estado inactivo.

RF-ADM-07 El sistema deberá permitir al administrador borrar un usuario, solicitando confirmación antes de ejecutar la acción.

RF-ADM-08 El sistema deberá impedir que el administrador borre su propia cuenta.

7.1.2 Reservación

RF-RES-01 El sistema deberá permitir al cliente registrar el motivo del agendado (cumpleaños, boda, bautizo, graduación, baby shower, evento corporativo u otro).

RF-RES-02 El sistema deberá permitir al cliente seleccionar la fecha y la hora del evento.

RF-RES-03 El sistema deberá impedir seleccionar fechas y horas pasadas.

RF-RES-04 El sistema deberá impedir agendar un evento en una fecha y hora que ya estén ocupadas por otra reservación confirmada.

RF-RES-05 El sistema deberá permitir al cliente indicar el lugar del evento mediante su dirección.

RF-RES-06 El sistema deberá exigir que los campos de motivo, fecha, hora y lugar estén completos antes de continuar con la reservación.

RF-RES-07 El sistema deberá permitir al cliente modificar o cancelar su reservación antes de confirmarla.

7.1.3 Catálogo / Público

RF-CAT-01 El sistema deberá mostrar a cualquier visitante el catálogo de productos disponibles.

RF-CAT-02 El sistema deberá mostrar, por cada producto, su tipo y marca.

RF-CAT-03 El sistema deberá mostrar, por cada producto, su medida y cantidad.

RF-CAT-04 El sistema deberá mostrar el precio de cada producto.

RF-CAT-05 El sistema deberá mostrar una imagen de cada producto.

RF-CAT-06 El sistema deberá mostrar las presentaciones de decoración disponibles para la mesa de dulces.

RF-CAT-07 El sistema deberá permitir al cliente elegir uno o varios productos del catálogo.

RF-CAT-08 El sistema deberá permitir al cliente filtrar el catálogo por tipo de dulce.

RF-CAT-09 El sistema deberá mostrar el precio de la reservación, de forma separada del precio de los productos.

7.1.4 Catálogo / Administración

RF-CAD-01 El sistema deberá permitir al administrador agregar un producto nuevo, registrando su imagen, cantidad y tipo o marca.

RF-CAD-02 El sistema deberá validar que la imagen del producto tenga un formato y un tamaño permitidos.

RF-CAD-03 El sistema deberá permitir al administrador actualizar el precio de un producto existente.

RF-CAD-04 El sistema deberá validar que los precios sean valores numéricos mayores o iguales a cero.

RF-CAD-05 El sistema deberá permitir al administrador borrar un producto, solicitando confirmación antes de ejecutar la acción.

RF-CAD-06 El sistema deberá permitir al administrador filtrar los productos por tipo de dulce.

7.1.5 Carrito / Resumen

RF-CAR-01 El sistema deberá mostrar el producto o los productos elegidos por el cliente.

RF-CAR-02 El sistema deberá permitir al cliente indicar y modificar la cantidad de cada producto elegido.

RF-CAR-03 El sistema deberá permitir al cliente eliminar productos del carrito.

RF-CAR-04 El sistema deberá mostrar los detalles de la reservación (motivo, fecha, hora y lugar).

RF-CAR-05 El sistema deberá mostrar el precio individual de cada producto y el precio de la reservación.

RF-CAR-06 El sistema deberá calcular y mostrar la cotización final como la suma de los productos, según sus cantidades, más el precio de la reservación.

RF-CAR-07 El sistema deberá recalcular la cotización final cada vez que cambie el contenido del carrito.

Supuestos
Sin pago en línea. El carrito termina en una cotización, porque la lista no incluye pagos. Si después se requiere pago, se agregaría una sección nueva.
Dos roles. Se supone un administrador (dueño del negocio) y un cliente. Los requisitos de la 7.1.2 y 7.1.5 asumen que el cliente puede o no tener cuenta, así que conviene definirlo con el futuro interesado.
Decoración. La lista la menciona solo como “presentación de decoración” en el catálogo público, así que la traté como parte del catálogo. No incluí su gestión en la 7.1.4.
Ampliación opcional. Cuando tengas el modelo de datos puedes agregar la gestión de decoración en el catálogo de administración y el estado de la reservación (pendiente, confirmada, cancelada).