## 5.1 Catálogo de productos

Función: registrar y mostrar productos

Entradas
- Nombre del producto.
- Descripción.
- Categoría.
- Precio.
- Fotografía.
- Características o sabor, cuando corresponda.
- Estado de disponibilidad.

Salidas
- Tarjetas de productos en el catálogo.
- Detalle del producto seleccionado.
- Mensaje de éxito o error al guardar cambios.

Reglas a programar
- El nombre del producto será obligatorio.
- El precio deberá ser un número válido igual o mayor que cero.
- La categoría deberá existir en el sistema.
- Los campos obligatorios deberán validarse antes de guardar.
- Las imágenes deberán ser de formatos permitidos.
- Los productos no disponibles no aparecerán en el catálogo público.
- Solo el administrador podrá crear, editar o eliminar productos.

## 5.2 Búsqueda y filtrado

Función: buscar productos

Entradas
- Texto que escriba el cliente.
- Categoría seleccionada.

Salidas
- Lista de productos que coincidan con la búsqueda.
- Mensaje indicando que no se encontraron resultados, cuando corresponda.

Reglas a programar
- La búsqueda se realizará por nombre.
- Se deberán mostrar solo productos disponibles.
- Si no se selecciona una categoría, se mostrarán productos de todas las categorías.
- Si no hay coincidencias, la página deberá mostrar un mensaje claro.

## 5.3 Paquetes de mesas de dulces

Función: administrar y consultar paquetes

Entradas
- Nombre del paquete.
- Descripción.
- Precio.
- Número recomendado de invitados, si aplica.
- Productos incluidos.
- Cantidad de cada producto.
- Fotografía ilustrativa.
- Estado de disponibilidad.

Salidas
- Lista de paquetes.
- Detalle de los productos incluidos.
- Precio del paquete.
- Mensajes de confirmación o error al guardar.

Reglas a programar
- El nombre y el precio del paquete serán obligatorios.
- El precio no podrá ser negativo.
- Las cantidades de productos deberán ser mayores que cero.
- Un paquete publicado deberá tener la información mínima necesaria para que el cliente lo entienda.
- Solo el administrador podrá modificar los paquetes.
- El sistema no deberá inventar ni calcular cantidades que el administrador no haya registrado.

## 5.4 Consulta de disponibilidad

Función: consultar fechas

Entradas
- Mes y año consultados.
- Fecha seleccionada por el cliente.
- Registro de eventos y bloqueos guardados en la base de datos.

Salidas
- Calendario con fechas disponibles.
- Calendario con fechas ocupadas o bloqueadas.
- Aviso si la fecha seleccionada ya no está disponible.

Reglas a programar
- No se permitirán solicitudes para fechas anteriores a la fecha actual.
- Las fechas con eventos confirmados deberán aparecer como ocupadas cuando el negocio solo pueda atender un evento por día.
- Las fechas bloqueadas por el administrador tampoco podrán seleccionarse.
- Una solicitud pendiente no deberá considerarse automáticamente un evento confirmado, salvo que el negocio defina una regla

## 5.5 Solicitud de contratación

Función: registrar solicitud de evento

Entradas
- Nombre completo del cliente.
- Teléfono de contacto.
- Correo electrónico, si se solicita.
- Fecha del evento.
- Tipo de evento.
- Número aproximado de invitados.
- Ubicación del evento.
- Paquete de interés, si aplica.
- Comentarios adicionales.

Salidas
- Registro de la solicitud en la base de datos.
- Número o identificador de solicitud, si se implementa.
- Mensaje indicando que la solicitud fue recibida.
- Mensajes de validación si falta información o existe un problema.

Reglas a programar

- El nombre, el teléfono y la fecha serán obligatorios.
- El correo deberá tener un formato válido cuando se proporcione o sea obligatorio según el diseño acordado.
- El número de invitados deberá ser un entero positivo cuando se solicite.
- La fecha deberá ser válida y no estar en el pasado.
- La fecha deberá verificarse nuevamente antes de guardar.
- Las solicitudes nuevas se registrarán con estado Pendiente.
- El sistema deberá informar que enviar una solicitud no garantiza la contratación del servicio.
- Los datos deberán guardarse de forma segura y no mostrarse públicamente.

## 5.6 Inicio de sesión administrativo

Función: acceder al panel administrativo

Entradas

- Nombre de usuario o correo de acceso.
- Contraseña.

Salidas

- Acceso al panel si las credenciales son correctas.
- Mensaje de error si las credenciales son incorrectas.
- Cierre de la sesión cuando el administrador lo solicite.

Reglas a programar

- Las contraseñas deberán almacenarse protegidas mediante un método seguro de hash.
- El sistema no deberá permitir el acceso al panel sin una sesión válida.
- Las funciones administrativas deberán comprobar los permisos del usuario en el servidor.
- Los formularios deberán protegerse contra envíos maliciosos.
- Al cerrar sesión, se deberá invalidar la sesión activa.
- Los mensajes de error no deberán revelar la contraseña ni información sensible.