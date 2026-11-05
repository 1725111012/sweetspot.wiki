# Requerimientos Funcionales

## Módulo de Usuarios

### RF-01: Listar usuarios
- **Condición:** El administrador ingresa a la sección de usuarios.
- **Sujeto:** El módulo de usuarios.
- **Verbo normativo:** debe
- **Acción:** Mostrar la lista de usuarios registrados.
- **Objeto:** de la base de datos de usuarios.
- **Criterio:** Se despliega una lista con el correo (`email`), rol y fecha de registro (`created_at`) de cada usuario.

### RF-02: Agregar usuarios
- **Condición:** El administrador llena el formulario de registro y presiona el botón "Agregar usuario".
- **Sujeto:** El módulo de usuarios.
- **Verbo normativo:** debe
- **Acción:** Registrar el nuevo usuario.
- **Objeto:** en la base de datos de usuarios.
- **Criterio:** El correo y la contraseña son obligatorios, el correo no puede estar repetido y el rol es "admin" por defecto.

### RF-03: Actualizar usuarios
- **Condición:** El administrador modifica los datos de un usuario y presiona el botón "Guardar cambios".
- **Sujeto:** El módulo de usuarios.
- **Verbo normativo:** debe
- **Acción:** Actualizar la información del usuario.
- **Objeto:** en la base de datos de usuarios.
- **Criterio:** El correo sigue siendo obligatorio y único, y se confirma que el cambio quedó guardado.

### RF-04: Borrar usuarios
- **Condición:** El administrador selecciona un usuario y presiona el botón "Eliminar".
- **Sujeto:** El módulo de usuarios.
- **Verbo normativo:** debe
- **Acción:** Eliminar el registro del usuario.
- **Objeto:** de la base de datos de usuarios.
- **Criterio:** Se solicita una confirmación antes de eliminar y el usuario deja de aparecer en la lista.

---

## Módulo de Productos (Catálogo)

### RF-05: Listar productos
- **Condición:** El usuario ingresa a la sección de catálogo.
- **Sujeto:** El módulo de productos.
- **Verbo normativo:** debe
- **Acción:** Mostrar los productos registrados.
- **Objeto:** de la base de datos de productos.
- **Criterio:** Se despliega fotografía, nombre, categoría, medidas/cantidad y precio; el público solo ve los productos con `disponible = TRUE`.

### RF-06: Agregar productos
- **Condición:** El administrador llena el formulario de producto y presiona el botón "Agregar producto".
- **Sujeto:** El módulo de productos.
- **Verbo normativo:** debe
- **Acción:** Registrar el nuevo producto.
- **Objeto:** en la base de datos de productos.
- **Criterio:** Nombre, categoría y precio son obligatorios, el precio debe ser mayor o igual a cero y la disponibilidad es "verdadero" por defecto.

### RF-07: Actualizar productos
- **Condición:** El administrador modifica los datos de un producto (incluida su disponibilidad) y presiona el botón "Guardar cambios".
- **Sujeto:** El módulo de productos.
- **Verbo normativo:** debe
- **Acción:** Actualizar la información del producto.
- **Objeto:** en la base de datos de productos.
- **Criterio:** Se validan los campos obligatorios y que el precio sea mayor o igual a cero, y el cambio se refleja en el catálogo.

### RF-08: Borrar productos
- **Condición:** El administrador selecciona un producto y presiona el botón "Eliminar".
- **Sujeto:** El módulo de productos.
- **Verbo normativo:** debe
- **Acción:** Eliminar el producto.
- **Objeto:** de la base de datos de productos.
- **Criterio:** Se solicita una confirmación antes de eliminar y el producto deja de mostrarse en el catálogo.

---

## Módulo de Paquetes

### RF-09: Listar paquetes
- **Condición:** El usuario ingresa a la sección de paquetes.
- **Sujeto:** El módulo de paquetes.
- **Verbo normativo:** debe
- **Acción:** Mostrar los paquetes registrados.
- **Objeto:** de la base de datos de paquetes.
- **Criterio:** Se despliega fotografía, nombre, precio e invitados recomendados; el público solo ve los paquetes con `disponible = TRUE`.

### RF-10: Agregar paquetes
- **Condición:** El administrador llena el formulario de paquete y presiona el botón "Agregar paquete".
- **Sujeto:** El módulo de paquetes.
- **Verbo normativo:** debe
- **Acción:** Registrar el nuevo paquete.
- **Objeto:** en la base de datos de paquetes.
- **Criterio:** Nombre y precio son obligatorios, el precio debe ser mayor o igual a cero y la disponibilidad es "verdadero" por defecto.

### RF-11: Actualizar paquetes
- **Condición:** El administrador modifica los datos de un paquete (incluida su disponibilidad) y presiona el botón "Guardar cambios".
- **Sujeto:** El módulo de paquetes.
- **Verbo normativo:** debe
- **Acción:** Actualizar la información del paquete.
- **Objeto:** en la base de datos de paquetes.
- **Criterio:** Se validan nombre y precio (mayor o igual a cero) y el cambio se refleja en la lista de paquetes.

### RF-12: Borrar paquetes
- **Condición:** El administrador selecciona un paquete y presiona el botón "Eliminar".
- **Sujeto:** El módulo de paquetes.
- **Verbo normativo:** debe
- **Acción:** Eliminar el paquete.
- **Objeto:** de la base de datos de paquetes.
- **Criterio:** Se solicita una confirmación antes de eliminar y las reservaciones que lo usaban se conservan con `paquete_id` en NULL.

---

## Módulo de Horarios

### RF-13: Listar horarios disponibles
- **Condición:** El usuario o el administrador ingresa a la sección de horarios.
- **Sujeto:** El módulo de horarios.
- **Verbo normativo:** debe
- **Acción:** Mostrar los horarios registrados.
- **Objeto:** de la base de datos de horarios disponibles.
- **Criterio:** Se despliega fecha, hora de inicio, hora de fin, capacidad máxima, pedidos actuales y estado de cada horario.

### RF-14: Agregar horarios
- **Condición:** El administrador llena el formulario de horario y presiona el botón "Agregar horario".
- **Sujeto:** El módulo de horarios.
- **Verbo normativo:** debe
- **Acción:** Registrar el nuevo horario.
- **Objeto:** en la base de datos de horarios disponibles.
- **Criterio:** Fecha, hora de inicio y hora de fin son obligatorias; la capacidad máxima es 1, los pedidos actuales 0 y el estado "disponible" por defecto.

### RF-15: Actualizar horarios
- **Condición:** El administrador modifica los datos de un horario y presiona el botón "Guardar cambios".
- **Sujeto:** El módulo de horarios.
- **Verbo normativo:** debe
- **Acción:** Actualizar la información del horario.
- **Objeto:** en la base de datos de horarios disponibles.
- **Criterio:** Se validan los campos obligatorios y se confirma que el cambio quedó guardado.

### RF-16: Borrar horarios
- **Condición:** El administrador selecciona un horario y presiona el botón "Eliminar".
- **Sujeto:** El módulo de horarios.
- **Verbo normativo:** debe
- **Acción:** Eliminar el horario.
- **Objeto:** de la base de datos de horarios disponibles.
- **Criterio:** Se solicita una confirmación antes de eliminar y el horario deja de aparecer en la lista.

---

## Módulo de Reservaciones

### RF-17: Listar reservaciones
- **Condición:** El administrador ingresa a la sección de reservaciones.
- **Sujeto:** El módulo de reservaciones.
- **Verbo normativo:** debe
- **Acción:** Mostrar la lista de reservaciones registradas.
- **Objeto:** de la base de datos de reservaciones.
- **Criterio:** Se despliega cliente, tipo de evento, fecha, hora, número de invitados, ubicación, paquete y estado de cada reservación.

### RF-18: Registrar reservaciones
- **Condición:** El cliente llena el formulario de reservación y presiona el botón "Confirmar reservación".
- **Sujeto:** El módulo de reservaciones.
- **Verbo normativo:** debe
- **Acción:** Registrar la nueva reservación.
- **Objeto:** en la base de datos de reservaciones.
- **Criterio:** Nombre, teléfono, tipo de evento, fecha, hora y ubicación son obligatorios, el número de invitados debe ser mayor a cero y el estado es "pendiente" por defecto.

### RF-19: Actualizar reservaciones
- **Condición:** El administrador modifica los datos de una reservación (incluido su estado) y presiona el botón "Guardar cambios".
- **Sujeto:** El módulo de reservaciones.
- **Verbo normativo:** debe
- **Acción:** Actualizar la información de la reservación.
- **Objeto:** en la base de datos de reservaciones.
- **Criterio:** Se validan los campos obligatorios y el número de invitados, y se confirma que el cambio quedó guardado.

### RF-20: Borrar reservaciones
- **Condición:** El administrador selecciona una reservación y presiona el botón "Eliminar".
- **Sujeto:** El módulo de reservaciones.
- **Verbo normativo:** debe
- **Acción:** Eliminar la reservación.
- **Objeto:** de la base de datos de reservaciones.
- **Criterio:** Se solicita una confirmación antes de eliminar y la reservación deja de aparecer en la lista.