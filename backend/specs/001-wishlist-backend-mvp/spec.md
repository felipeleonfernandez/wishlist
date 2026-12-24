# Spec 001: MVP del backend de la lista de deseos

## 1. Contexto y objetivo
El propietario quiere reunir en un solo sitio los productos que desea y que cualquiera pueda consultarlos, por ejemplo para saber qué regalarle. Solo él debe poder cambiar la lista.

El objetivo es ofrecer una API con cuatro operaciones (listar, añadir, editar y eliminar productos) que sirva de base a la aplicación de la lista de deseos.

## 2. Usuarios
- **Visitante:** cualquier persona. Consulta la lista sin identificarse.
- **Propietario:** la única persona que añade, edita y elimina productos. Lo demuestra con una credencial secreta; no tiene cuenta de usuario.

## 3. Historias de usuario
- **HU-1:** Como visitante, quiero ver todos los productos de la lista para saber qué desea el propietario.
- **HU-2:** Como propietario, quiero añadir un producto para no olvidarlo.
- **HU-3:** Como propietario, quiero editar un producto para corregirlo o completarlo.
- **HU-4:** Como propietario, quiero eliminar un producto que ya no deseo para mantener la lista al día.
- **HU-5:** Como propietario, quiero ser el único que puede cambiar la lista para que nadie la altere.

## 4. Datos de un producto

| Dato | Obligatorio | Reglas |
|---|---|---|
| Identificador | Lo asigna el sistema | Único; no cambia |
| Nombre | Sí | No vacío; puede repetirse; máximo 200 caracteres |
| Enlace | Sí | Dirección web válida; único en la lista; máximo 2048 caracteres |
| Nota | No | Texto libre, visible para cualquier persona; máximo 1000 caracteres |
| Imagen | No | Dirección web válida de una imagen ya publicada; máximo 2048 caracteres |

**Dirección web válida:** dirección completa que empieza por `http://` o `https://`, sin distinguir mayúsculas, seguida de un servidor, y sin espacios intermedios. Se admite cualquier servidor, incluidos `localhost` y direcciones IP, con o sin puerto, y también direcciones con usuario y contraseña.
**Vacío:** enviado expresamente sin valor (nulo), sin contenido o formado solo por espacios. Los tres casos se tratan igual. El sistema quita los espacios de los extremos de todos los datos antes de validarlos, compararlos y guardarlos.
**Mismo enlace:** dos enlaces son el mismo solo si coinciden exactamente después de quitar los espacios de los extremos.
**Longitud máxima:** se cuenta después de quitar los espacios de los extremos.

## 5. Requisitos funcionales

### RF-1: Listar productos (HU-1)
- **CA-1.1:** CUANDO cualquier persona solicite la lista, el sistema DEBE devolver todos los productos con su identificador, nombre, enlace, nota e imagen, sin pedir credencial.
- **CA-1.2:** SI la lista no tiene productos, ENTONCES el sistema DEBE devolver una lista vacía y no un error.
- **CA-1.3:** SI un producto no tiene nota o imagen, ENTONCES el sistema DEBE devolverlo indicando que ese dato no tiene valor.
- **CA-1.4:** CUANDO cualquier persona solicite la lista, el sistema DEBE devolver primero los productos añadidos más recientemente.
- **CA-1.5:** CUANDO el propietario edite un producto, el sistema DEBE mantener su posición en la lista.

### RF-2: Añadir un producto (HU-2)
- **CA-2.1:** CUANDO el propietario envíe un nombre y un enlace válidos, el sistema DEBE guardar el producto, asignarle un identificador único y devolverlo completo.
- **CA-2.2:** CUANDO el propietario incluya una nota o una imagen válida, el sistema DEBE guardarlas con el producto.
- **CA-2.3:** SI el nombre o el enlace faltan o están vacíos, ENTONCES el sistema DEBE rechazar la operación e indicar qué dato falta.
- **CA-2.4:** SI el enlace o la imagen no están vacíos y no son una dirección web válida, ENTONCES el sistema DEBE rechazar la operación e indicar qué dato es incorrecto.
- **CA-2.5:** SI ya existe un producto con el mismo enlace, ENTONCES el sistema DEBE rechazar la operación e informar de que ese enlace ya está en la lista.
- **CA-2.6:** CUANDO el propietario añada un producto con un nombre ya usado y un enlace distinto, el sistema DEBE aceptarlo.
- **CA-2.7:** SI la nota o la imagen se envían vacías, ENTONCES el sistema DEBE guardar el producto sin ese dato.
- **CA-2.8:** SI algún dato supera su longitud máxima, ENTONCES el sistema DEBE rechazar la operación e indicar qué dato la supera y cuál es el máximo.

### RF-3: Editar un producto (HU-3)
- **CA-3.1:** CUANDO el propietario envíe uno o más datos válidos de un producto existente, el sistema DEBE cambiar solo esos datos, conservar los demás y devolver el producto completo.
- **CA-3.2:** CUANDO el propietario envíe vacía la nota o la imagen, el sistema DEBE borrar ese dato del producto.
- **CA-3.3:** SI el nombre o el enlace se envían vacíos, ENTONCES el sistema DEBE rechazar la operación e indicar qué dato es obligatorio.
- **CA-3.4:** SI el enlace o la imagen enviados no están vacíos y no son una dirección web válida, ENTONCES el sistema DEBE rechazar la operación e indicar qué dato es incorrecto.
- **CA-3.5:** SI el enlace enviado pertenece a otro producto, ENTONCES el sistema DEBE rechazar la operación e informar de que ese enlace ya está en la lista.
- **CA-3.6:** CUANDO el enlace enviado sea el que ya tenía el propio producto, el sistema DEBE aceptarlo.
- **CA-3.7:** SI una edición no incluye ningún dato, ENTONCES el sistema DEBE rechazar la operación e informar de ello.
- **CA-3.8:** SI el producto no existe, ENTONCES el sistema DEBE informar de que no se ha encontrado.
- **CA-3.9:** SI algún dato supera su longitud máxima, ENTONCES el sistema DEBE rechazar la operación e indicar qué dato la supera y cuál es el máximo.
- **CA-3.10:** CUANDO el propietario envíe datos válidos idénticos a los que ya tenía el producto, el sistema DEBE aceptar la operación y devolver el producto sin cambios.

### RF-4: Eliminar un producto (HU-4)
- **CA-4.1:** CUANDO el propietario elimine un producto existente, el sistema DEBE borrarlo de forma definitiva y confirmar la operación.
- **CA-4.2:** CUANDO se solicite la lista después de eliminar un producto, el sistema DEBE devolverla sin él.
- **CA-4.3:** SI el producto no existe o ya se eliminó, ENTONCES el sistema DEBE informar de que no se ha encontrado.
- **CA-4.4:** CUANDO el propietario añada un producto con el enlace de otro ya eliminado, el sistema DEBE aceptarlo.

### RF-5: Limitar los cambios al propietario (HU-5)
- **CA-5.1:** CUANDO una petición de añadir, editar o eliminar incluya la credencial correcta, el sistema DEBE tramitarla.
- **CA-5.2:** SI una petición de añadir, editar o eliminar no incluye credencial o esta es incorrecta, ENTONCES el sistema DEBE rechazarla por falta de autorización.
- **CA-5.3:** SI una petición sin autorización contiene además otros errores, ENTONCES el sistema DEBE informar solo de la falta de autorización.
- **CA-5.4:** MIENTRAS no haya una credencial de propietario configurada, el sistema DEBE rechazar toda petición de añadir, editar o eliminar, y seguir permitiendo consultar la lista.

### RF-6: Tratar los errores y proteger la lista
- **CA-6.1:** SI una operación se rechaza, ENTONCES el sistema DEBE dejar la lista exactamente como estaba.
- **CA-6.2:** SI una operación se rechaza, ENTONCES el sistema DEBE devolver un mensaje en español que explique el motivo.
- **CA-6.3:** SI una operación se rechaza, ENTONCES el sistema DEBE permitir distinguir si se debe a datos no válidos, enlace duplicado, producto no encontrado o falta de autorización.
- **CA-6.4:** SI se produce un fallo inesperado, ENTONCES el sistema DEBE devolver un mensaje genérico en español sin detalles internos.
- **CA-6.5:** SI una petición contiene varios datos no válidos, ENTONCES el sistema DEBE informar de todos ellos en la misma respuesta.
- **CA-6.6:** SI una petición autorizada contiene errores de distinto tipo, ENTONCES el sistema DEBE informar solo del primero que corresponda en este orden: datos no válidos, producto no encontrado, enlace duplicado.
- **CA-6.7:** SI el contenido de una petición de añadir o editar es ilegible o no existe, ENTONCES el sistema DEBE rechazarla como datos no válidos.
- **CA-6.8:** SI el nombre, el enlace, la nota o la imagen tienen un valor que no es texto ni nulo, ENTONCES el sistema DEBE rechazar la operación como datos no válidos e indicar qué dato es incorrecto, sin convertirlo.
- **CA-6.9:** SI una petición de añadir o editar incluye un dato no previsto o el identificador entre los datos del producto, ENTONCES el sistema DEBE rechazarla como datos no válidos e indicar qué dato no se admite.
- **CA-6.10:** CUANDO se reciban varias operaciones simultáneas, el sistema DEBE producir el mismo resultado que si se hubieran tramitado una tras otra.
- **CA-6.11:** SI un fallo inesperado impide completar una operación, ENTONCES el sistema DEBE dejar la lista exactamente como estaba antes de ella.

## 6. Requisitos no funcionales
- **RNF-1 Persistencia:** los productos se conservan al reiniciar el sistema.
- **RNF-2 Idioma:** todos los mensajes dirigidos a personas están en español.
- **RNF-3 Confidencialidad:** la credencial no aparece en respuestas, mensajes de error, registros ni en el repositorio.
- **RNF-4 Mantenibilidad:** un desarrollador junior puede entender y modificar el sistema.

## 7. Casos límite

| Caso | Resultado | Criterio |
|---|---|---|
| Lista sin productos | Lista vacía | CA-1.2 |
| Nombre formado solo por espacios | Rechazo | CA-2.3, CA-3.3 |
| Mismo enlace con espacios en los extremos | Rechazo por duplicado | CA-2.5 |
| Enlaces que solo difieren en la barra final, un parámetro o las mayúsculas | Se aceptan como distintos | CA-2.5, CA-3.5 |
| Dato con la longitud máxima exacta | Se acepta; con un carácter más, se rechaza | CA-2.8, CA-3.9 |
| Dos productos con el mismo nombre y distinto enlace | Se aceptan | CA-2.6 |
| Editar un producto enviando su propio enlace | Se acepta | CA-3.6 |
| Edición sin datos | Rechazo | CA-3.7 |
| Eliminar dos veces el mismo producto | La segunda vez, no encontrado | CA-4.3 |
| Volver a añadir un producto eliminado | Se acepta | CA-4.4 |
| Datos incorrectos y sin credencial | Solo falta de autorización | CA-5.3 |
| Nota o imagen enviadas como nulo | Igual que vacías | CA-2.7, CA-3.2 |
| Nombre o enlace enviados como nulo | Rechazo | CA-2.3, CA-3.3 |
| Enlace a `localhost` o a una IP | Se acepta | CA-2.1, CA-3.1 |
| Edición con los mismos valores | Se acepta sin cambios | CA-3.10 |
| Editar un producto inexistente con datos no válidos | Solo datos no válidos | CA-6.6 |
| Un número como nombre | Rechazo | CA-6.8 |
| Edición que solo contiene datos no previstos | Rechazo por dato no admitido | CA-6.9 |
| Dos altas simultáneas con el mismo enlace | Se acepta una; la otra, enlace duplicado | CA-6.10 |
| Edición y eliminación simultáneas del mismo producto | El producto queda eliminado | CA-6.10 |
| Dos ediciones simultáneas del mismo dato | Queda la última tramitada | CA-6.10 |
| La página o la imagen enlazada deja de existir | El producto no cambia; el sistema no comprueba direcciones externas | Fuera de alcance |

## 8. Fuera de alcance
- Cuentas de usuario, registro e inicio de sesión.
- Varias listas o varios propietarios.
- Consultar un solo producto, buscar, filtrar, paginar o elegir el orden.
- Subir archivos de imagen.
- Comprobar que los enlaces e imágenes existen, u obtener datos de ellos.
- Precio, prioridad, categorías y marcar productos como comprados o reservados.
- Recuperar productos eliminados e historial de cambios.
- La interfaz visual de la aplicación.

## 9. Criterios de finalización
- Se cumplen todos los criterios de aceptación, y cada uno tiene al menos un test que pasa.
- Se ha comprobado que los productos se conservan tras un reinicio (RNF-1).
- Se han revisado los demás requisitos no funcionales.
- Las comprobaciones de calidad del proyecto pasan sin errores.

## 10. Dudas abiertas
No hay dudas abiertas.
