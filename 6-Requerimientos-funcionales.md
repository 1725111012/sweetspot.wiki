# Requerimientos Funcionales

Sistema de reservación y cotización de mesas de dulces.

## Fórmula utilizada

```
[Condición / Disparador] → [Sujeto / Módulo] → [DEBE] → [Acción técnica] → [Objeto / Entidad] → [Criterio cuantitativo / Restricción]
```

## Índice

| Módulo | Requerimientos |
|---|---|
| [Usuarios](#módulo-de-usuarios) | RF-01 a RF-05 |
| [Reservación](#módulo-de-reservación) | RF-06 a RF-08 |
| [Catálogo (Público)](#módulo-de-catálogo-público) | RF-09 a RF-12 |
| [Catálogo (Administración)](#módulo-de-catálogo-administración) | RF-13 a RF-16 |
| [Carrito / Resumen](#módulo-de-carrito--resumen) | RF-17 a RF-20 |


---

## Módulo de Usuarios

### RF-01: Listar usuarios

- **Condición:** El administrador ingresa a la sección de usuarios.
- **Sujeto:** El módulo de usuarios.
- **Verbo normativo:** debe
- **Acción:** Mostrar la lista de usuarios registrados.
- **Objeto:** en la base de datos de usuarios.
- **Criterio:** Se despliega una lista con el nombre, correo y estado de cada usuario registrado.

### RF-02: Agregar usuarios

- **Condición:** El administrador llena el formulario de registro y presiona el botón "Agregar usuario".
- **Sujeto:** El módulo de usuarios.
- **Verbo normativo:** debe
- **Acción:** Registrar el nuevo usuario.
- **Objeto:** en la base de datos de usuarios.
- **Criterio:** Se verifica que el correo no esté repetido y que los campos obligatorios estén completos antes de guardar.

### RF-03: Consultar detalles de usuarios

- **Condición:** El administrador selecciona un usuario de la lista.
- **Sujeto:** El módulo de usuarios.
- **Verbo normativo:** debe
- **Acción:** Mostrar la información completa del usuario.
- **Objeto:** de la base de datos de usuarios.
- **Criterio:** Se despliega una pantalla con los datos registrados del usuario seleccionado.

### RF-04: Actualizar usuarios

- **Condición:** El administrador modifica los datos de un usuario y presiona el botón "Guardar cambios".
- **Sujeto:** El módulo de usuarios.
- **Verbo normativo:** debe
- **Acción:** Actualizar la información del usuario.
- **Objeto:** en la base de datos de usuarios.
- **Criterio:** Se validan los datos modificados y se confirma que el cambio quedó guardado.

### RF-05: Borrar usuarios

- **Condición:** El administrador selecciona un usuario y presiona el botón "Eliminar".
- **Sujeto:** El módulo de usuarios.
- **Verbo normativo:** debe
- **Acción:** Eliminar el registro del usuario.
- **Objeto:** de la base de datos de usuarios.
- **Criterio:** Se solicita una confirmación antes de eliminar y el usuario deja de aparecer en la lista.

---

## Módulo de Reservación

### RF-06: Registrar motivo de agendado

- **Condición:** El usuario inicia una reservación y escribe o selecciona el motivo del evento.
- **Sujeto:** El módulo de reservación.
- **Verbo normativo:** debe
- **Acción:** Registrar el motivo del agendado.
- **Objeto:** en los detalles de la reservación.
- **Criterio:** El campo es obligatorio; no se permite continuar si está vacío.

### RF-07: Verificar fecha y hora de agendado

- **Condición:** El usuario ve las fechas y horarios disponibles y selecciona uno de ellos.
- **Sujeto:** El módulo de reservación.
- **Verbo normativo:** debe
- **Acción:** Comparar la fecha y hora elegidas con las fechas ya agendadas.
- **Objeto:** en la base de datos de citas.
- **Criterio:** Se verifica si la fecha y hora están disponibles o no; si no lo están, se pide elegir otra.

### RF-08: Registrar lugar del evento

- **Condición:** El usuario ingresa la dirección del evento y presiona el botón "Continuar".
- **Sujeto:** El módulo de reservación.
- **Verbo normativo:** debe
- **Acción:** Guardar el lugar del evento.
- **Objeto:** en la reservación del usuario.
- **Criterio:** La dirección es obligatoria y queda asociada a la reservación del usuario.

---

## Módulo de Catálogo (Público)

### RF-09: Visualizar catálogo de productos

- **Condición:** El usuario ingresa a la sección de catálogo.
- **Sujeto:** El módulo de catálogo.
- **Verbo normativo:** debe
- **Acción:** Mostrar los productos disponibles.
- **Objeto:** de la base de datos de productos/dulces.
- **Criterio:** Cada producto muestra su imagen, tipo/marca de dulce, medida/cantidad y precio.

### RF-10: Filtrar por tipo de dulce

- **Condición:** El usuario va a la pestaña de filtro en el panel de la página y elige un tipo de dulce.
- **Sujeto:** El módulo de catálogo.
- **Verbo normativo:** debe
- **Acción:** Filtrar los productos por tipo de dulce.
- **Objeto:** en la base de datos de productos/dulces.
- **Criterio:** Se despliega la pantalla solo con los productos que coinciden con la categoría seleccionada.

### RF-11: Seleccionar presentación de decoración

- **Condición:** El usuario consulta un producto y elige una opción de presentación de decoración.
- **Sujeto:** El módulo de catálogo.
- **Verbo normativo:** debe
- **Acción:** Asociar la decoración elegida al producto.
- **Objeto:** en la selección del usuario.
- **Criterio:** Solo se puede elegir una de las presentaciones disponibles para ese producto.

### RF-12: Elegir producto

- **Condición:** El usuario selecciona un producto, indica la cantidad y presiona el botón "Agregar".
- **Sujeto:** El módulo de catálogo.
- **Verbo normativo:** debe
- **Acción:** Agregar el producto elegido al carrito.
- **Objeto:** en el carrito de la reservación.
- **Criterio:** La cantidad debe ser mayor a cero y no puede exceder la cantidad disponible.

---

## Módulo de Catálogo (Administración)

### RF-13: Agregar producto nuevo

- **Condición:** El administrador llena el formulario de producto (imagen, cantidad, tipo/marca) y presiona "Agregar producto".
- **Sujeto:** El módulo de administración del catálogo.
- **Verbo normativo:** debe
- **Acción:** Registrar el producto nuevo.
- **Objeto:** en la base de datos de productos/dulces.
- **Criterio:** Todos los campos son obligatorios y el producto aparece en el catálogo público al guardarse.

### RF-14: Actualizar precios

- **Condición:** El administrador selecciona un producto, modifica su precio y presiona "Guardar".
- **Sujeto:** El módulo de administración del catálogo.
- **Verbo normativo:** debe
- **Acción:** Actualizar el precio del producto.
- **Objeto:** en la base de datos de productos/dulces.
- **Criterio:** El precio debe ser un valor numérico mayor a cero y se refleja de inmediato en el catálogo.

### RF-15: Borrar producto

- **Condición:** El administrador selecciona un producto y presiona el botón "Eliminar".
- **Sujeto:** El módulo de administración del catálogo.
- **Verbo normativo:** debe
- **Acción:** Eliminar el producto.
- **Objeto:** de la base de datos de productos/dulces.
- **Criterio:** Se pide confirmación antes de eliminar y el producto deja de mostrarse en el catálogo.

### RF-16: Filtrar productos por tipo de dulce (administración)

- **Condición:** El administrador selecciona un tipo de dulce en el filtro del panel de administración.
- **Sujeto:** El módulo de administración del catálogo.
- **Verbo normativo:** debe
- **Acción:** Filtrar los productos por tipo de dulce.
- **Objeto:** en la base de datos de productos/dulces.
- **Criterio:** Se muestra solo la lista de productos del tipo seleccionado, con opciones de editar o borrar.

---

## Módulo de Carrito / Resumen

### RF-17: Mostrar productos seleccionados y su cantidad

- **Condición:** El usuario ingresa a la sección de carrito.
- **Sujeto:** El módulo de carrito.
- **Verbo normativo:** debe
- **Acción:** Mostrar los productos escogidos con su cantidad.
- **Objeto:** en el carrito de la reservación.
- **Criterio:** Se lista cada producto con su nombre, cantidad y la opción de modificar o quitar.

### RF-18: Mostrar detalles de reservación

- **Condición:** El usuario revisa el resumen antes de confirmar.
- **Sujeto:** El módulo de carrito.
- **Verbo normativo:** debe
- **Acción:** Mostrar los detalles de la reservación.
- **Objeto:** del evento registrado (motivo y fecha/hora).
- **Criterio:** Se muestran los dos datos de la reservación; si falta alguno, no se permite confirmar.

### RF-19: Mostrar precios individuales

- **Condición:** El usuario consulta el resumen de su pedido.
- **Sujeto:** El módulo de carrito.
- **Verbo normativo:** debe
- **Acción:** Mostrar el precio individual de cada producto y de la reservación.
- **Objeto:** en el resumen del pedido.
- **Criterio:** Cada precio se muestra por separado, según la cantidad elegida.

### RF-20: Calcular cotización final

- **Condición:** El usuario ya agregó productos y registró la reservación.
- **Sujeto:** El módulo de carrito.
- **Verbo normativo:** debe
- **Acción:** Calcular la suma total de productos y reservación.
- **Objeto:** en la cotización final del pedido.
- **Criterio:** El total se actualiza automáticamente cuando cambia la cantidad o se elimina un producto.