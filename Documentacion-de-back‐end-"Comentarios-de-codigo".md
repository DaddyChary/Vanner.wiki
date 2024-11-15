## Breve Explicación Pantalla crearusuarioadministrador

* Este código configura una pantalla en una aplicación de Android donde se puede crear un perfil de usuario administrador. Se conecta a Firebase, una plataforma en la nube, para almacenar los datos de los usuarios. También vincula los elementos de la interfaz, como los botones y campos de texto, con el código para poder usar y procesar la información ingresada por el usuario.

## Explicación Paso a Paso

## Autenticación con Firebase:

* mAuth se usa para configurar la autenticación de usuarios en Firebase. Aunque en este código solo se inicializa, más adelante permite autenticar a los usuarios cuando ingresan al sistema.
Referencia a la Base de Datos:

* databaseReference es como una "puerta" a la base de datos de Firebase, específicamente a la sección llamada "users". Aquí es donde se guardarán los datos de cada usuario.
Conexión con la Interfaz de Usuario:

* findViewById() se usa para enlazar los elementos visuales (botones, campos de texto, etc.) con las variables en el código. Esto permite que, cuando el usuario complete el formulario, puedas leer los datos desde el código y luego guardarlos o procesarlos.
Función onCreate():

* Este método se ejecuta cuando la pantalla de "Crear Usuario" se abre. Primero, muestra el diseño de la interfaz (setContentView(...)). Después, inicializa Firebase para que esté listo y enlaza los elementos de la pantalla para poder utilizarlos en el código.
En resumen, este código configura la pantalla y prepara todo lo necesario para que luego puedas tomar los datos que el usuario ingrese y enviarlos a Firebase.

![image](https://github.com/user-attachments/assets/54490bb6-25a1-4017-99d1-9770f867b117)

## Breve Explicación

* Este código es la lógica que se ejecuta cuando el usuario presiona el botón "Crear". Extrae la información ingresada en cada campo de texto y verifica que se haya seleccionado un tipo de usuario (administrador o usuario normal). Si falta el tipo de usuario, muestra un mensaje de advertencia. Finalmente, llama a una función para guardar los datos del usuario en Firebase.

## Explicación Paso a Paso
## Captura de Datos:

* Cada String captura la información ingresada en los campos de texto de la pantalla (nombre, apellido, dirección, etc.). Esto permite que el código luego pueda procesar y guardar estos datos.
Verificación del Tipo de Usuario:

* Con rgGrupoTipo.getCheckedRadioButtonId(), se verifica si el usuario seleccionó un tipo de usuario. Si no seleccionó ninguno (idTipoUsuario == -1), aparece un mensaje ("Por favor, selecciona el tipo de usuario").
Obtención del Tipo de Usuario:

* Si se seleccionó un tipo, rbChecked guarda el botón seleccionado y tipoUsuario almacena el texto de esa opción (administrador o usuario).
Llamada a la Función guardarUsuario:

* Finalmente, se llama a guardarUsuario() pasando todos los datos recopilados, para que se guarden en Firebase o se procesen como sea necesario.
Este código asegura que todos los datos estén completos y que el tipo de usuario esté seleccionado antes de intentar guardarlos.

![image](https://github.com/user-attachments/assets/f5ece3f3-b7c9-4a11-9684-0b2549be4127)


## Breve Explicación
* Este fragmento de código define la función guardarUsuario, que realiza una serie de validaciones antes de registrar a un nuevo usuario en Firebase Authentication. Verifica que los campos requeridos no estén vacíos, que el RUT sea válido, que el correo termine en “@gmail.com” y que la contraseña cumpla con ciertos criterios de longitud y coincidencia. Si alguna validación falla, muestra un mensaje de error al usuario. Si todas las verificaciones son exitosas, llama a la función registerUser para completar el registro.

## Explicación Paso a Paso

## Botón de Volver:

* Este botón (btn_volver) simplemente llama a una función volver() cuando se hace clic, lo que probablemente regresa a la pantalla anterior.
Función guardarUsuario:

* Verificación de Campos Vacíos: Revisa que los campos esenciales (nombre, correo, contraseña, y confirmación de contraseña) no estén vacíos usando TextUtils.isEmpty. Si alguno está vacío, muestra un mensaje para que el usuario complete todos los campos.
Validación del RUT: Llama a validarRut(rut) para asegurarse de que el RUT ingresado es válido. Si no lo es, simplemente retorna sin continuar.
Validación del Formato de Correo: Verifica que el correo electrónico termine con “@gmail.com” para asegurar que el usuario esté usando una dirección de Gmail.

* Validación de Contraseña: Comprueba que la contraseña tenga al menos 6 caracteres y que coincida con la confirmación de contraseña. Si no cumple con estos criterios, muestra un mensaje indicando el problema.
Registro en Firebase:

* Si todas las validaciones son exitosas, llama a registerUser(email, password, tipoUsuario) para registrar al usuario en Firebase Authentication.
Este código ayuda a prevenir errores comunes al momento de crear una cuenta y asegura que los datos ingresados cumplan con ciertos requisitos antes de enviarlos a la base de datos.

![image](https://github.com/user-attachments/assets/9b258ee7-fd17-4b08-8713-a3337079128f)

## Explicación del Código
* Este código configura una pantalla en una aplicación de Android para crear un perfil de usuario administrador, conectándose a Firebase para registrar y almacenar los datos del usuario. También incluye una función para validar el RUT chileno y asegura que los datos ingresados tengan el formato correcto.

* Primero, la función registerUser utiliza Firebase Authentication para crear un nuevo usuario con correo y contraseña. Usa mAuth.createUserWithEmailAndPassword(email, password) para registrar al usuario, y addOnCompleteListener para ejecutar un bloque de código una vez que el proceso termine. Si el registro es exitoso, el código obtiene el usuario recién creado con mAuth.getCurrentUser() y llama a la función guardarDatosAdicionales, que guarda datos adicionales como el tipo de usuario. Si ocurre algún error, se muestra un mensaje en pantalla utilizando Toast.makeText con el mensaje específico del error.

* La función validarRut verifica que el RUT (identificador chileno) sea válido antes de registrarlo en la base de datos. Primero, limpia el RUT de caracteres innecesarios eliminando puntos y guiones mediante rut.replace(".", "").replace("-", ""). Luego, comprueba que el RUT tenga al menos dos caracteres; de lo contrario, muestra un mensaje de error con Toast.makeText.

* El código separa el RUT en el rutCuerpo, que contiene el número base, y dv, el dígito verificador. Intenta convertir el rutCuerpo en un número entero usando Integer.parseInt(rutCuerpo). Si esto falla (por ejemplo, si hay letras u otros caracteres inválidos), lanza una excepción NumberFormatException, y muestra un mensaje indicando que el RUT contiene caracteres no válidos.

* Finalmente, el código calcula el dígito verificador correcto usando el algoritmo de módulo 11, con un ciclo while que reduce el rutNumero y calcula un valor s. Luego, calcula el dígito verificador esperado (dvCalculado) y lo compara con el dígito verificador ingresado (dv). Si coinciden, el RUT es válido y la función retorna true; si no, muestra un mensaje indicando que el dígito verificador es incorrecto y retorna false.

* Este código permite registrar usuarios y validar que el RUT ingresado sea correcto antes de guardar los datos en Firebase, asegurando la autenticidad y el formato adecuado de los datos.

![image](https://github.com/user-attachments/assets/fb4e239b-1e9b-4e06-b773-69c78dc286e8)

## Explicación del Código
* Este fragmento define la función guardarDatosAdicionales, que guarda en Firebase los datos adicionales de un usuario después de que se autentica.

* Verificación de autenticación: Primero, se comprueba que el usuario esté autenticado. Si no lo está, muestra un mensaje indicando que el usuario no está autenticado.

* Extracción de datos de la interfaz: Luego, el código obtiene los datos ingresados por el usuario en los campos de texto, como nombre, apellido, RUT, dirección, teléfono, y tipo de usuario. Si el usuario no selecciona un tipo (verificado por rgGrupoTipo.getCheckedRadioButtonId()), muestra un mensaje para que lo seleccione.

* Creación y almacenamiento del usuario: Se crea un objeto User con los datos obtenidos y se guarda en Firebase en una referencia de la base de datos llamada "usuarios". Si el almacenamiento es exitoso, muestra un mensaje de "Registro exitoso" y redirige al usuario a la pantalla de inicio de sesión. Si ocurre un error, muestra un mensaje con el detalle del problema.

## En resumen:
* Este código toma los datos de la interfaz de usuario, los organiza en un objeto User y los guarda en la base de datos de Firebase. Si algo sale mal, se informa al usuario; si todo va bien, se confirma el registro exitoso y se redirige a la pantalla de inicio de sesión.

![image](https://github.com/user-attachments/assets/6c12f6e7-b0a7-4918-99f8-f1fbc5b17ce1)

## Descripción Breve Pantalla editaradministrador
* Este código pertenece a una aplicación Android que permite editar la información de un usuario. La pantalla incluye varios campos para llenar datos como nombre, dirección, teléfono, y cuenta con opciones para elegir el tipo de usuario (administrador, usuario, empresa, o entrenador). También hay botones para buscar usuarios, guardar cambios, y regresar a la pantalla anterior. Además, el código se conecta a una base de datos en Firebase para gestionar la información de los usuarios y muestra una lista en una tabla.

## Paso a Paso
## Declaración de Variables

* Aquí se crean "contenedores" para cada elemento visual de la pantalla, como los campos de texto para ingresar información del usuario, botones para realizar acciones y opciones para seleccionar el tipo de usuario. Estas variables permiten al código interactuar con lo que se ve en la interfaz.
Método onCreate

* Este es el primer método que se ejecuta cuando la pantalla se abre. Configura la interfaz visual y establece la conexión con la base de datos. Básicamente, es la puesta en marcha de todo lo que la pantalla necesita para funcionar.
Inicialización de Vistas (inicializarVistas)

* Aquí se "mapean" todos los elementos visuales en la pantalla con las variables creadas. Por ejemplo, se conecta el campo de texto para el nombre del usuario con la variable et_nombre para poder manipularlo desde el código.
Conexión a la Base de Datos (inicializarBaseDeDatos)

* En este paso, el código se asegura de que puede comunicarse con la base de datos en Firebase, donde se guarda la información de los usuarios. Piensa en esto como conectar la aplicación a su "almacén de datos".
Carga de Usuarios en la Tabla (cargarUsuariosEnTabla)

* Aquí es donde la aplicación carga y muestra la lista de usuarios almacenados en la base de datos dentro de una tabla en la pantalla. Aunque los detalles de cómo se hace esto no están en el fragmento del código, la función está preparada para manejar esta tarea.

![image](https://github.com/user-attachments/assets/d85d6459-4a0d-4a3c-a114-a55018125389)

## Descripción Breve

* Este fragmento de código pertenece a una aplicación Android y se encarga de mostrar una lista de usuarios guardados en una base de datos de Firebase. Los usuarios se presentan en una tabla dentro de la aplicación, y el código permite buscar, seleccionar y editar la información de cada usuario. Además, incluye mensajes para manejar errores si algo sale mal al cargar los datos.

## Paso a Paso
## Carga de la Lista de Usuarios

* La función cargarUsuariosEnTabla() se activa cuando se abre la pantalla. Su propósito es traer todos los usuarios almacenados en la base de datos Firebase y mostrarlos de forma ordenada en una tabla visible en la aplicación.
Botones de Búsqueda y Edición

* Hay botones que permiten buscar un usuario por su correo electrónico y otro para guardar los cambios después de editar la información. El botón de "volver" te lleva a la pantalla anterior, manteniendo la navegación intuitiva.
Carga y Visualización de Usuarios en la Tabla

* El código se conecta a Firebase para obtener la lista de usuarios. Antes de añadir nuevos datos a la tabla, la limpia para evitar que se repita la información.
* Luego, recorre cada usuario en la base de datos, creando una fila para cada uno. En esa fila, se muestra el correo electrónico del usuario como una vista de texto.
* Al hacer clic en una fila, la aplicación permite cargar la información específica de ese usuario para su edición, haciendo la interacción más práctica y directa.

* Manejo de Errores

* En caso de que ocurra algún problema al cargar los usuarios desde la base de datos, la aplicación muestra un mensaje de error en pantalla, permitiendo al usuario saber que algo salió mal.
Este código facilita que la lista de usuarios esté siempre actualizada en la aplicación y que se pueda interactuar fácilmente con cada usuario para ver o editar su información.

![image](https://github.com/user-attachments/assets/a2995d1c-479e-4e7a-b42f-d33f9f2cb322)

## Descripción Breve
* Este fragmento de código permite mostrar en la pantalla la información completa de un usuario específico cuando se selecciona. Los datos del usuario, como nombre, dirección, teléfono, entre otros, se cargan automáticamente en los campos de texto para facilitar la edición. Además, selecciona la opción adecuada en el grupo de tipo de usuario, para reflejar si es un usuario, técnico, empresa o administrador.

## Paso a Paso
## Carga de la Información del Usuario

* El método cargarDatosUsuarioEnCampos recibe dos cosas: el id del usuario y un objeto User con todos los datos de esa persona.
Usa esos datos para rellenar automáticamente los campos de texto en la pantalla. Esto incluye el nombre, apellido, RUT, dirección, teléfono y correo electrónico del usuario. Cada uno de estos datos se carga en su campo correspondiente para que puedas ver y editar la información sin tener que ingresarla manualmente.
Selección del Tipo de Usuario en el Grupo de Opciones

* Dependiendo del tipo de usuario que sea (usuario, técnico, empresa o administrador), el código selecciona la opción correcta en el grupo de botones. Esto asegura que cuando ves la información del usuario, también se muestra qué tipo es.
Utiliza un conjunto de condiciones (if-else) para verificar el tipo de usuario y marcar la opción correspondiente en la pantalla.
Este método hace que editar la información de un usuario sea mucho más fácil, ya que muestra toda la información necesaria en un solo paso y deja claro el tipo de usuario con solo mirar la pantalla.

![image](https://github.com/user-attachments/assets/f2ce1466-b516-4fdb-bb5d-51950f820832)

## Descripción breve
* Este método, llamado cargarUsuarioPorCorreo, se utiliza para buscar en una base de datos a un usuario específico a través de su correo electrónico. Si se encuentra un usuario con el correo dado, carga los datos de este usuario en la interfaz (llamando a otro método llamado cargarDatosUsuarioEnCampos). Si no se encuentra el correo, o si ocurre un error al acceder a la base de datos, se muestra un mensaje en pantalla.

Paso a Paso
Verificación del Correo:

* La función comienza verificando si el parámetro correo (el correo del usuario) está vacío.
* Si correo está vacío, se muestra un mensaje de error al usuario, indicando que debe introducir un correo electrónico.
Consulta en la Base de Datos:

* Si el correo no está vacío, se crea una consulta (query) que busca en la base de datos un nodo cuyo valor del campo mail sea igual al correo dado.
databaseReference.orderByChild("mail").equalTo(correo) crea la consulta específica para buscar el correo en la base de datos.
Escucha de Evento:

* Se agrega un "escuchador" (addListenerForSingleValueEvent) que ejecutará acciones cuando la consulta termine, independientemente de si encuentra o no resultados.
Manejo del Evento onDataChange:

* Este método se ejecuta cuando se reciben los datos de la base de datos.
Verifica si el dataSnapshot tiene algún valor (dataSnapshot.exists()), lo que significa que encontró al usuario con el correo dado.
Si se encontró el usuario:
Recorre cada nodo hijo (aunque en este caso solo debería haber un usuario con ese correo) y obtiene su información convirtiéndola en un objeto User.
Llama al método cargarDatosUsuarioEnCampos pasando la clave del usuario y su objeto usuario para mostrar sus datos en la interfaz.
Si no se encontró ningún usuario, se muestra un mensaje diciendo "Usuario no encontrado".
Manejo del Evento onCancelled:

* Este método se ejecuta si ocurre un error al realizar la consulta en la base de datos (por ejemplo, problemas de conexión).
Muestra un mensaje de error con la descripción específica del problema.

![image](https://github.com/user-attachments/assets/b1b9d282-ae7e-4295-808e-cc11b311a0d0)

## Explicación breve
* El método editarUsuario toma los datos de entrada de un usuario (como nombre, apellido, dirección, etc.) y los prepara para actualizar la información en la base de datos, organizándolos en un HashMap. Este método también verifica el tipo de usuario seleccionado (por ejemplo, usuario, técnico, empresa, o administrador) y lo incluye en la actualización.

## Paso a Paso
## Verificación del usuarioId:

* La función comienza comprobando que el usuarioId no sea nulo. Esto asegura que la función solo procede si tiene un identificador válido del usuario que se quiere editar.
Si usuarioId es nulo, el método no continúa.
Extracción de Datos:

* Luego, el código extrae la información desde varios campos de entrada en la interfaz, como nombre (et_nombre), apellido (et_apellido), RUT, calle, número de casa, comuna, región, teléfono, y correo.
Para cada campo de entrada, obtiene el texto, lo convierte a String, y elimina cualquier espacio adicional con .trim().
Definición del Tipo de Usuario:

* El tipo de usuario (como "usuario", "técnico", "empresa", o "administrador") se define en base al radio button seleccionado en el grupo rgGrupoTipo.
Según el botón seleccionado, asigna el valor correspondiente a la variable tipoUsuario. Este tipo de usuario indica la categoría a la que pertenece la persona.
Creación del Mapa para Actualización:

* Se crea un HashMap llamado usuarioUpdates, que es una estructura de datos para almacenar los pares clave-valor que representan cada campo de la base de datos y su valor actualizado.
Cada entrada en el HashMap contiene un nombre de campo como "name" o "phone" y su valor respectivo que se extrajo en los pasos anteriores.
Al final, usuarioUpdates queda listo para ser enviado a la base de datos y actualizar la información del usuario.
Este método organiza los datos del usuario y los envía a Firebase, permitiendo actualizar su perfil con la información más reciente proporcionada.

![image](https://github.com/user-attachments/assets/c537f8a9-72e5-4b35-bcbb-d70b37bd0d06)

## Explicación breve
* Este fragmento de código utiliza el método updateChildren para actualizar la información de un usuario en Firebase usando el usuarioId. Además, maneja el resultado de la operación mostrando mensajes que indican si la actualización fue exitosa o si hubo un error. También incluye un método volver para regresar a la actividad anterior.

## Paso a Paso
## Actualización en la Base de Datos:

* databaseReference.child(usuarioId).updateChildren(usuarioUpdates) toma el usuarioId y el HashMap usuarioUpdates (que contiene la información actualizada del usuario).
Esta línea envía los datos a Firebase para reemplazar los valores existentes con los nuevos datos de usuarioUpdates.
Listener para el Resultado de la Actualización:

* Se agrega un addOnCompleteListener, que se activa al completar la operación de actualización.
Dentro del listener, el código verifica si la actualización fue exitosa usando task.isSuccessful():
Si es exitosa: Muestra un mensaje en pantalla ("Usuario actualizado exitosamente").
Si falla: Muestra un mensaje de error indicando que ocurrió un problema al actualizar.
Manejo de usuarioId nulo:

* Si usuarioId es nulo (es decir, no se seleccionó un usuario para editar), muestra un mensaje solicitando al usuario que primero busque un usuario antes de intentar editar.
Método volver:

* El método volver() llama a finish(), lo que finaliza la actividad actual y regresa a la pantalla anterior. Esto es útil después de una actualización para que el usuario vuelva automáticamente a la lista o a la pantalla principal.
Este bloque de código asegura que la actualización de los datos del usuario sea eficiente y que el usuario reciba retroalimentación inmediata sobre el éxito o error de la operación.

![image](https://github.com/user-attachments/assets/6a6a6f65-069c-4aa3-b924-694783be698d)

## Pantalla eliminar usuario.

## Descripción General:
* La clase EliminarAdmin es una pantalla en una app de Android que permite al usuario eliminar a un administrador en el sistema. En esta pantalla, el usuario puede escribir el correo del administrador que quiere eliminar y tiene dos botones principales: uno para confirmar la eliminación y otro para regresar a la pantalla anterior.

## Paso a Paso:

* Configuración Inicial: Cuando el usuario abre esta pantalla, se carga el diseño de la misma, que contiene un espacio para ingresar un correo electrónico y botones para eliminar o volver.
* Identificación de los Elementos Visuales:
La app “conecta” visualmente cada botón y campo de texto con su correspondiente variable en el código.
El campo donde se ingresará el correo del administrador, la tabla que muestra administradores, y el botón de "eliminar" son referenciados aquí.
Además, se conecta la app a Firebase, tanto a la base de datos como al sistema de autenticación de usuarios.
* Mostrar Administradores en la Pantalla: Antes de proceder a eliminar a un administrador, la app carga en la pantalla la lista de correos de todos los administradores actuales, probablemente en una tabla. Así, el usuario puede ver claramente cuáles son los administradores registrados.
* Botón para Eliminar un Administrador:
Cuando el usuario presiona el botón de eliminar, la app lee el correo que se escribió en el campo de texto.
La app revisa que el campo no esté vacío; si está vacío, muestra un mensaje de advertencia que pide ingresar un correo.
Si el campo tiene un correo, la app procede a eliminar al usuario correspondiente en Firebase.
* Botón para Volver a la Pantalla Anterior: Si el usuario no desea continuar, puede presionar el botón de “Volver”, lo que cierra esta pantalla y lo lleva de regreso a la actividad anterior.

* Este proceso asegura que el usuario tenga claridad sobre los administradores actuales y elimina a uno de ellos solo cuando está seguro de que el correo es correcto y la acción es intencional.

![image](https://github.com/user-attachments/assets/8f260dc1-dc0a-42a1-b53e-e90de80cc70d)

## Descripción General:

* El método cargarCorreos() es una función que se encarga de mostrar en la pantalla todos los correos de los administradores registrados en la base de datos de Firebase. Este método borra cualquier dato anterior en la tabla y la llena nuevamente con la información actualizada de Firebase. Si ocurre un error al acceder a los datos, muestra un mensaje informativo al usuario.

## Paso a Paso de lo que hace el método:

## Limpia la Tabla:

* Antes de cargar los correos, el método elimina todas las filas de la tabla tbl_eliminar_administradores, asegurando que no haya datos duplicados de llamadas previas.
* Consulta la Base de Datos:
Se conecta a la base de datos en Firebase y obtiene una lista de los administradores registrados.
Este proceso se realiza con un Listener de un solo uso, lo que significa que lee los datos actuales una sola vez, sin mantener la conexión abierta.
* Recorrido de los Datos:
Una vez que Firebase envía la información, el método recorre cada usuario (administrador) en la lista de resultados.
Por cada usuario, verifica si existe un campo de correo electrónico registrado. Si está presente, lo extrae y guarda en una variable.
* Agregar el Correo a la Tabla:
Para cada correo extraído, el método llama a otra función llamada agregarFilaCorreo, que se encarga de crear una fila nueva en la tabla y colocar en ella el correo electrónico del administrador.
* Manejo de Errores:
Si ocurre algún problema al intentar acceder a la base de datos (por ejemplo, pérdida de conexión o problema en la estructura de los datos), el sistema cancela la carga de correos y muestra un mensaje al usuario indicando que hubo un error y detallando el problema.

* Este método ayuda a mostrar en pantalla una lista actualizada de los administradores, ofreciendo un flujo de información claro y consistente.

![image](https://github.com/user-attachments/assets/148f133c-bc09-40cf-ab8b-5b2933b49051)

## Método agregarFilaCorreo
* Descripción General: Este método se encarga de agregar una fila nueva en la tabla de la interfaz para mostrar el correo de cada administrador. Además, permite que el usuario seleccione un correo específico con un solo toque en la pantalla.

## Paso a Paso:

* Creación de la Fila y el Campo de Texto:
Crea una nueva fila (TableRow) y un campo de texto (TextView) donde se mostrará el correo.
* Asignación del Texto y Estilo:
Asigna el correo al campo de texto y le da un margen para que se vea más espacioso.
* Configuración de la Interacción:
Configura el campo de texto para que, al hacer clic en el correo, se copie automáticamente en el cuadro de texto de la pantalla (et_correo). Esto facilita la selección del correo cuando se desea eliminar a ese administrador.
* Agregar la Fila a la Tabla:
Agrega la fila completa (con el correo) a la tabla de administradores para que aparezca visualmente en la pantalla.

## Método eliminarUsuarioPorCorreo
* Descripción General: Este método busca un usuario en la base de datos de Firebase por su correo electrónico y lo elimina tanto de la base de datos como de la autenticación. Además, muestra un mensaje de éxito o error según el resultado de la operación.

## Paso a Paso:

* Buscar el Usuario por Correo:
La función busca en la base de datos registros que coincidan con el correo dado.
Utiliza una consulta que revisa los usuarios en función del campo mail, buscando una coincidencia exacta.
* Verificación de la Existencia del Usuario:
Cuando se encuentra el usuario, el método procede a eliminar el registro.
Si no se encuentra ningún usuario con ese correo, muestra un mensaje al usuario indicando que no fue hallado.
* Eliminación del Usuario:
Si el usuario es encontrado, la función elimina el registro de la base de datos.
Si la eliminación es exitosa, muestra un mensaje indicando que el usuario fue eliminado correctamente.
Limpia el campo de texto del correo (et_correo) y vuelve a cargar la lista actualizada de administradores en la pantalla.
* Eliminación del Usuario en la Autenticación:
Tras eliminar el usuario de la base de datos, se llama al método eliminarAuthPorCorreo para borrar también la autenticación del usuario en Firebase, asegurando que quede completamente removido del sistema.
* Manejo de Errores:
Si ocurre un error durante la eliminación, muestra un mensaje explicativo con detalles del problema.

* Este proceso asegura que los administradores puedan ser eliminados de la base de datos y del sistema de autenticación de forma fácil y completa, permitiendo que los datos en la interfaz y en Firebase estén siempre sincronizados.

![image](https://github.com/user-attachments/assets/394913c7-9903-41ca-9c0c-05a9a155eb73)

## Método onCancelled
* Descripción General: Este es un método de manejo de errores que se activa cuando ocurre un problema al acceder a la base de datos de Firebase. Su función principal es asegurarse de que el usuario esté informado de cualquier error que impida completar una acción en la base de datos.

## Paso a Paso:

* Recepción del Error:
Cuando ocurre un problema al realizar alguna operación en Firebase (por ejemplo, problemas de red o permisos), Firebase envía un mensaje de error.
* Mostrar el Mensaje de Error:
El método onCancelled recibe este mensaje y lo muestra en pantalla como una notificación emergente (Toast).
Esto permite que el usuario esté al tanto de la situación y comprenda que hubo un problema al intentar completar la acción solicitada.

## Método eliminarAuthPorCorreo
* Descripción General: Este método utiliza una función en la nube (Firebase Cloud Functions) para eliminar al usuario de la autenticación de Firebase a partir de su correo electrónico. Es una capa adicional para asegurarse de que el usuario ha sido eliminado tanto de la base de datos como del sistema de autenticación de Firebase.

## Paso a Paso:

* Preparación y Registro del Correo:
Se registra en el log de depuración el correo que se va a eliminar, lo que ayuda a hacer seguimiento en el caso de que se necesite ver esta información en el log de la app.
* Llamada a la Función en la Nube:
Utiliza FirebaseFunctions para invocar una función HTTPS en la nube llamada eliminarUsuarioPorCorreo.
La función se llama con el parámetro necesario, que es el correo del usuario que debe ser eliminado.
* Manejo del Éxito en la Eliminación:
Si la función en la nube logra eliminar al usuario de Firebase Auth, muestra un mensaje de éxito en pantalla indicando que el usuario fue eliminado correctamente del sistema de autenticación.
* Manejo de Errores en la Eliminación:
Si ocurre un error durante el proceso de eliminación en la autenticación, el método muestra un mensaje informativo con el error, para que el usuario o desarrollador comprenda qué sucedió.

* Este sistema de funciones asegura que los usuarios puedan ser eliminados de manera completa, tanto en la base de datos como en la autenticación, garantizando que la aplicación mantenga la seguridad y consistencia en la gestión de los administradores.

![image](https://github.com/user-attachments/assets/e3c4fdae-a032-4e99-9104-918d1c2fc9df)

## Pantalla ingresar y registrarse.
## Clase MainActivity
## Descripción General: La clase MainActivity representa la pantalla de inicio de la aplicación, donde el usuario puede elegir entre iniciar sesión o registrarse. Esta pantalla muestra dos botones principales: uno para redirigir al usuario a la pantalla de inicio de sesión y otro para dirigirlo a la pantalla de registro.

## Paso a Paso del Método onCreate
* Configuración de la Pantalla Principal:
Se configura la pantalla principal con el layout activity_main, que define la estructura visual de esta actividad, incluyendo los botones de "Login" (iniciar sesión) y "Registro".
* Inicialización de Botones:
Los botones loginButton y registroButton se asocian a sus respectivos elementos en el layout mediante el método findViewById.
Si alguno de estos botones no se encuentra en el layout (es null), se registra un mensaje de error en el log para facilitar la depuración.
* Configuración del Botón de Login:
Se configura un OnClickListener para el botón loginButton.
Al hacer clic, se crea un Intent que redirige al usuario a la actividad Login, donde podrá ingresar sus credenciales para iniciar sesión.
La actividad Login se abre mediante el método startActivity.
* Configuración del Botón de Registro:
Similar al botón de login, se configura un OnClickListener para el botón registroButton.
Al hacer clic, se crea un Intent que redirige al usuario a la actividad Registro, donde podrá registrarse como nuevo usuario.
La actividad Registro también se abre mediante startActivity.

* Este flujo de trabajo ofrece una interfaz inicial sencilla y clara, permitiendo al usuario seleccionar rápidamente entre las opciones de iniciar sesión o registrarse. Además, el uso de mensajes en el log asegura que cualquier problema con la carga de los botones se pueda identificar fácilmente en el proceso de desarrollo.

![image](https://github.com/user-attachments/assets/628e131b-f080-4b36-a777-7bd1bc4f5216)


## Pantalla mach usuario
## Clase MarchUsuario
## Descripción General: 
* La clase MarchUsuario representa una pantalla donde se muestra la información de una oferta de trabajo y permite al usuario aprobar o rechazarla. La pantalla se llena con detalles como descripción, sueldo, vacantes, modalidad y fecha límite. Además, ofrece dos botones para que el usuario decida aprobar o rechazar la oferta de trabajo.

## Paso a Paso del Método onCreate
* Inicialización de la Interfaz:
La interfaz de usuario se carga con el diseño definido en machusuario.xml.
Los elementos visuales, como los campos de texto para mostrar la información de la oferta y los botones de acción (aprobar y rechazar), se asocian a sus correspondientes vistas en el layout.
* Recepción de Datos del Intent:
La clase espera recibir datos de una actividad anterior mediante un Intent, tales como título, descripción, sueldo, vacantes, modalidad y fecha límite de la oferta.
Estos datos se almacenan en variables, y si algún valor no está disponible, se asigna un texto por defecto (por ejemplo, "Sin descripción" si no hay descripción).
* Llenado de los Campos de Texto:
Los campos de texto (etDescripción, etSueldo, etVacantes, etModalidad, y etFechaLimite) se completan con los valores obtenidos del Intent.
Este paso asegura que la oferta de trabajo se muestre con la información proporcionada o, si falta algún dato, con un mensaje indicando que la información no está disponible.
* Obtener el Tipo de Usuario:
La función getUserType() se llama para identificar el tipo de usuario que está viendo la pantalla. Esto puede servir para ajustar permisos o el flujo de trabajo según el tipo de usuario (por ejemplo, un administrador podría tener permisos diferentes).
* Configuración del Botón Rechazar:
El botón btnRechazar se configura para ejecutar una acción cuando se hace clic en él.
Al hacer clic, primero verifica si el usuario tiene permiso para aprobar o rechazar la oferta mediante el método canMakeMatch().
Si tiene permiso, ejecuta la acción de rechazo:
Llama al método updateJobStatus() para actualizar el estado de la oferta a "Rechazado" y muestra un mensaje (Toast) confirmando el rechazo.
Cierra la pantalla y regresa a la actividad anterior.
* Configuración del Botón Aprobar:
El botón btnAprobar se configura para ejecutar una acción similar al botón de rechazo.
Al hacer clic, también verifica si el usuario tiene permiso.
Si puede aprobar la oferta, ejecuta la acción de aprobación:
Llama a updateJobStatus() para actualizar el estado de la oferta a "Aprobado" y muestra un mensaje (Toast) confirmando la aprobación.
Cierra la pantalla y regresa a la actividad anterior.

* Este flujo de trabajo permite al usuario visualizar fácilmente la información de una oferta de trabajo y tomar decisiones de aprobación o rechazo de manera rápida y controlada. Los mensajes emergentes brindan retroalimentación visual inmediata y aseguran que el usuario comprenda el resultado de su acción.

![image](https://github.com/user-attachments/assets/08c17493-cfad-472b-8430-4e309c93e2cc)
![image](https://github.com/user-attachments/assets/6cd06852-166b-4c88-858f-c4e31b721e8b)

## Método getUserType
## Descripción General: 
* Este método obtiene el tipo de usuario actual (por ejemplo, usuario, entrenador, etc.) de Firebase para determinar qué acciones tiene permitido realizar. Esta información se usa en la aplicación para gestionar permisos y accesos.
## Paso a Paso:
* Obtener el ID del Usuario:
Se obtiene el ID del usuario actual que ha iniciado sesión a través de Firebase Authentication.
Este ID único se utiliza para ubicar al usuario en la base de datos.
* Obtener la Referencia de Usuario en la Base de Datos:
Se crea una referencia en Firebase Database que apunta al nodo users en el que está almacenada la información del usuario, utilizando el ID obtenido.
* Lectura del Tipo de Usuario:
Con un Listener, se lee el campo userType en el nodo del usuario para saber su rol o tipo. Este valor se guarda en la variable userType para usarse posteriormente.
* Manejo de Errores:
Si ocurre algún problema al obtener la información de usuario, se muestra un mensaje emergente (Toast) para notificar al usuario sobre el error.

## Método canMakeMatch
## Descripción General: 
* El método canMakeMatch verifica si el usuario tiene permitido realizar una acción de "match" (por ejemplo, aprobar o rechazar una oferta). Esto depende del tipo de usuario (usuario o entrenador), asegurando que solo roles específicos puedan realizar ciertas acciones.
## Paso a Paso:
* Verificación del Tipo de Usuario:
* Dependiendo del valor de userType, el método permite o restringe la acción de "match":
Si el userType es "usuario", permite al usuario hacer "match" solo con entrenadores, y muestra un mensaje de confirmación.
Si el userType es "entrenador", permite al entrenador hacer "match" solo con empresas, y también muestra un mensaje de confirmación.
Si el tipo de usuario no coincide con ninguno de los valores esperados, muestra un mensaje indicando que el tipo de usuario no es válido y devuelve false, prohibiendo la acción.
## Devolución de Resultado:
* El método retorna true si el usuario tiene permitido hacer "match" o false si no tiene permiso, de acuerdo a las reglas del tipo de usuario.

## Método updateJobStatus
## Descripción General: 
* Este método actualiza el estado de una oferta de trabajo en la base de datos de Firebase. Puede ser útil, por ejemplo, para indicar que un trabajo ha sido "Aprobado" o "Rechazado".
## Paso a Paso:
* Obtener la Referencia de la Oferta de Trabajo:
Se obtiene la referencia en Firebase Database para el nodo jobs, que contiene los datos de las ofertas de trabajo.
* Actualizar el Estado del Trabajo:
* Utilizando el título del trabajo (o un identificador único), se busca la oferta específica en la base de datos y se actualiza su campo status con el nuevo estado (Aprobado o Rechazado).
* Este sistema de métodos permite gestionar permisos y roles, y actualizar la información en Firebase, brindando a la aplicación una estructura clara y controlada para el manejo de usuarios y ofertas de trabajo.

![image](https://github.com/user-attachments/assets/29c5b42e-ae28-468d-ba1b-a50d93346c17)
![image](https://github.com/user-attachments/assets/1689d0e8-76fa-4780-96c2-4cf803aff94d)

## Pantalla menú empresa
## Clase Menu Empresa
## Descripción General: 
* La clase Menu Empresa representa el menú principal de una empresa en la aplicación, permitiéndole al usuario acceder a distintas funciones, como editar su perfil o cerrar sesión.

## Paso a Paso del Método onCreate
* Configuración de la Vista:
Se establece el layout menu empresa como la interfaz visual de esta actividad, donde se encuentran los botones para las distintas opciones del menú.
* Inicialización de Botones:
Se asignan las referencias de cada botón (btnEditarPerfilEntrenador, btnMensaje, y btnCerrarseccion) a sus elementos correspondientes en el layout mediante findViewById.
Los botones permiten al usuario realizar diferentes acciones, como editar su perfil de entrenador, acceder a mensajes y cerrar sesión.
* Configuración de btnEditarPerfilEntrenador:
Al hacer clic en btnEditarPerfilEntrenador, se llama al método abrirPerfilEntrenador, que crea un Intent para redirigir al usuario a la actividad Menu_entrenador, donde puede editar su perfil de entrenador.
* Configuración de btnCerrarseccion:
Al hacer clic en btnCerrarseccion, se llama al método cerrarSeccion, que cierra la actividad actual, lo cual permite al usuario "cerrar sesión" volviendo a la pantalla anterior o a la pantalla de inicio.

* Explicación de Métodos Adicionales
* Método abrirPerfilEntrenador:
Este método inicia la actividad Menu entrenador utilizando un Intent, lo cual permite que el usuario acceda a la pantalla donde puede editar la información de su perfil de entrenador.
* Método cerrarSeccion:
Este método finaliza la actividad Menu Empresa, lo que simula un cierre de sesión y lleva al usuario de regreso a la pantalla anterior.
* Método abrirMensajes (comentado):
El método abrirMensajes está comentado y, en su estado actual, no se ejecuta. Su objetivo es proporcionar una lógica para abrir una actividad de mensajes en el futuro. Cuando se implemente, creará un Intent para iniciar MensajesActivity, permitiendo al usuario ver sus mensajes.

* Este diseño del menú permite a la empresa acceder rápidamente a las opciones necesarias para la gestión de su perfil, mensajes y cierre de sesión, facilitando una navegación fluida dentro de la aplicación.

![image](https://github.com/user-attachments/assets/22367594-aa52-4024-a449-5757ff388dfc)

## Pantalla menú entrenador
## Breve Explicación
Este código crea una pantalla de menú para un entrenador en una aplicación de Android. Contiene botones que permiten al usuario acceder al chat, editar su perfil, buscar coincidencias, y cerrar sesión. Cada botón muestra un mensaje de confirmación de la acción y, en algunos casos, abre una nueva pantalla o redirige al usuario.
## Paso a Paso
* Pantalla de menú cargada: Al abrirse la pantalla, se cargan todos los botones y elementos visuales definidos en el diseño menú entrenador.
* Configurar botones: La aplicación conecta cada botón en la interfaz con su función correspondiente.
* Botón de Chat: Al hacer clic, muestra un mensaje de “Abriendo Chat...”.
* Botón de Editar Perfil:
Verifica si el usuario está autenticado.
Si el usuario está autenticado, obtiene su ID, muestra un mensaje, y abre la pantalla de perfil.
Si no hay un usuario autenticado, muestra un mensaje de error.
* Botón de Match: Muestra el mensaje “Buscando un Match...”.
* Botón de Cerrar Sesión:
Muestra “Sección Cerrada”.
Redirige a la pantalla principal y cierra la pantalla de menú actual.
Este flujo asegura que cada acción del usuario sea reconocida y gestionada según la intención del botón.

![image](https://github.com/user-attachments/assets/ca49a538-23fa-499d-9162-176452f2d063)
![image](https://github.com/user-attachments/assets/89168920-85f1-47d9-9f04-53fcd7c67ef9)

## Pantalla menu usuario
## Breve Explicación
Este código crea una pantalla de menú para un usuario en una aplicación Android, con botones que permiten acceder al perfil, iniciar chats con entrenadores, buscar coincidencias, y cerrar sesión. Cada botón activa una acción específica, ya sea abrir una nueva pantalla o cerrar la sesión actual.
## Paso a Paso Detallado
* Cargar Pantalla del Menú Usuario:
Al abrir esta pantalla, el sistema carga el diseño visual (menu_usuario), que define la estructura y los elementos de la interfaz como los botones y el título.
* Inicialización de Botones:
La aplicación ubica y enlaza los botones en la interfaz, permitiendo que el sistema sepa qué hacer cuando el usuario interactúe con cada botón:
btnPerfilUsuario: Para acceder al perfil del usuario.
btnChatEntrenadores: Para iniciar un chat con entrenadores.
btnMatch: Para buscar coincidencias.
btnCerrarSesion: Para cerrar sesión.
* Función del Botón Perfil Usuario:
Al hacer clic en “Perfil Usuario”, el sistema verifica si el usuario está autenticado actualmente.
* Si el usuario está autenticado:
Obtiene su ID a través de Firebase, muestra el mensaje “Abriendo Perfil Entrenador...”, y abre la pantalla de perfil (Perfilusuario), enviando el ID del usuario a esta pantalla para cargar los datos específicos.
* Si no hay un usuario autenticado:
Muestra el mensaje “Usuario no autenticado” para indicar que no se ha iniciado sesión.
* Función del Botón Chat Entrenadores:
Al presionar “Chat Entrenadores”, se abre una pantalla de chat (Chats) para que el usuario pueda comunicarse con los entrenadores. Esto se realiza mediante un cambio directo a la actividad correspondiente sin mensajes adicionales.
* Función del Botón Match:
Al presionar “Match”, el sistema abre una nueva pantalla (TrabajoGeneral). Esto indica que el sistema ha reconocido la solicitud de buscar coincidencias o emparejamientos.
* Función del Botón Cerrar Sesión:
Cuando se selecciona “Cerrar Sesión”, el sistema realiza los siguientes pasos:
Llama a un método específico (cerrarSesion) para cerrar sesión del usuario.
Dentro de este método, se muestra un mensaje “Sesión cerrada” como confirmación.
Finaliza la pantalla actual para asegurar que la sesión esté cerrada y no permita que el usuario regrese al menú sin autenticarse nuevamente.
* Cada botón y función permite que el usuario realice acciones dentro de la aplicación, manteniendo una navegación clara y feedback inmediato sobre cada acción que selecciona en el menú del usuario.

![image](https://github.com/user-attachments/assets/bc971db8-73d0-4fe5-b97a-e516a3f6b687)
![image](https://github.com/user-attachments/assets/bd76bcc4-aa74-48ff-a6ed-18b40770873c)

## Pantalla menú administrador
## Breve Explicación
* Este código define una pantalla de menú para un administrador en una aplicación Android. Contiene botones que permiten al administrador realizar tareas de gestión, como crear, editar, eliminar usuarios, y ver la lista de usuarios. Cada botón abre una nueva pantalla que permite ejecutar la acción correspondiente.
## Paso a Paso Detallado
* Cargar Pantalla de Menú del Administrador:
Al abrir esta pantalla, el sistema carga el diseño visual (administrador), que contiene la estructura de los botones y otros elementos de la interfaz.
* Inicialización de Botones:
Se localizan y conectan los botones de la interfaz con las funciones correspondientes, permitiendo que el sistema sepa qué hacer cuando el usuario interactúe con cada botón:
btnCrear: Para acceder a la creación de un nuevo usuario.
btnEditar: Para modificar los datos de un usuario existente.
btnEliminar: Para eliminar un usuario.
btnVerUsuarios: Para visualizar la lista completa de usuarios.
* Función del Botón Crear Usuario:
Cuando se hace clic en el botón de “Crear Usuario”, el sistema abre una nueva pantalla (CrearUsuarioAdmin) que permite al administrador agregar un nuevo usuario a la base de datos.
* Función del Botón Ver Usuarios:
Al hacer clic en “Ver Usuarios”, el sistema abre la pantalla VerUsuarios, que muestra una lista de usuarios registrados, permitiendo que el administrador consulte la información.
* Función del Botón Editar Usuario:
Al presionar el botón de “Editar Usuario”, el sistema abre la pantalla EditarAdmin, que facilita al administrador modificar los datos de un usuario existente.
* Función del Botón Eliminar Usuario:
Al hacer clic en “Eliminar Usuario”, el sistema abre la pantalla EliminarAdmin, donde el administrador puede seleccionar y eliminar un usuario de la lista.
* Este flujo asegura que cada botón en el menú del administrador permita realizar una tarea específica, ofreciendo una navegación intuitiva para que el administrador acceda a las funciones principales de gestión de usuarios.

![image](https://github.com/user-attachments/assets/e4ab74b5-98c1-4f2b-b65e-9ea647ed4894)

## Pantalla olvide contraseña
## Breve Explicación
* Este código define una pantalla de recuperación de contraseña en una aplicación Android. Contiene un botón para regresar a la pantalla anterior y otro para iniciar el proceso de recuperación de contraseña (aunque la funcionalidad de recuperación aún no está implementada en este código).
## Paso a Paso Detallado
* Cargar Pantalla de Recuperación de Contraseña:
Al abrir la pantalla, el sistema carga el diseño visual (olvidarpass), que define los botones de “Volver” y “Recuperar Contraseña”.
* Inicialización de Botones:
La aplicación conecta los botones en la interfaz, permitiendo al sistema reconocer las interacciones del usuario:
backButtonOlvidarPass: Para regresar a la pantalla anterior.
recuperarPassButton: Este botón está presente, pero su funcionalidad aún no está implementada en este código.
* Función del Botón de Volver:
Cuando el usuario hace clic en el botón de “Volver” (backButtonOlvidarPass), se ejecuta el método finish(), que cierra la pantalla actual y devuelve al usuario a la pantalla anterior.
* Función del Botón de Recuperar Contraseña:
Aunque el botón recuperarPassButton está declarado, no se le asigna ninguna acción en este código, por lo que no realiza ninguna función en esta implementación.
* Este flujo permite al usuario regresar a la pantalla anterior fácilmente y deja preparado el botón de “Recuperar Contraseña” para una futura implementación de recuperación de contraseña.

![image](https://github.com/user-attachments/assets/dc4327e2-a1dd-487c-b6b5-c89d4158433b)

## Pantalla trabajo general
## Breve Explicación
* Este código configura una pantalla de la aplicación llamada TrabajoGeneral, que muestra una lista de trabajos almacenados en Firebase. Cada trabajo se muestra en una tarjeta individual dentro de un contenedor de lista. La aplicación permite que el usuario consulte detalles como el título, descripción, sueldo, vacantes, modalidad, y fecha límite del trabajo. Al hacer clic en “Ver” dentro de cada tarjeta, se abre una pantalla detallada de ese trabajo específico.
## Paso a Paso Detallado
* Cargar Pantalla de Trabajos Generales:
Al abrir esta pantalla, el sistema carga el diseño visual (trabajogeneral), que contiene el botón para regresar y un contenedor donde se agregan las tarjetas de los trabajos.
* Inicialización de Vistas y Botones:
La aplicación conecta dos elementos principales de la interfaz:
btnRegresarTarjeta: Un botón que permite volver a la pantalla anterior al hacer clic.
jobListContainer: Un contenedor que sostendrá una lista de tarjetas de trabajos.
* Función del Botón de Regreso:
Cuando el usuario hace clic en el botón de regresar, se ejecuta el método finish(), cerrando la pantalla actual y volviendo a la pantalla anterior de la aplicación.
* Cargar Trabajos desde Firebase:
La aplicación accede a la base de datos Firebase para obtener la lista de trabajos. Cada trabajo tiene atributos como nombre de la empresa, fecha límite, descripción, sueldo, título, número de vacantes y modalidad de trabajo.
Se configura un “listener” para cargar estos datos una sola vez.
* Extracción y Validación de Datos del Trabajo:
Para cada trabajo en la base de datos:
Se extraen los datos necesarios.
Si el trabajo tiene al menos un título o descripción, se crea una tarjeta para ese trabajo.
* Creación de la Tarjeta de Trabajo:
La aplicación usa un diseño predefinido (job_card_match) para crear una tarjeta para cada trabajo.
La tarjeta contiene:
jobTitle: Muestra el título del trabajo.
jobDescription: Muestra la descripción del trabajo.
jobSalary: Muestra el sueldo.
jobVacancies: Muestra el número de vacantes.
jobMode: Muestra la modalidad del trabajo.
jobDeadline: Muestra la fecha límite para aplicar.
Si alguno de estos datos está ausente, se muestran mensajes como “No disponible” o “Sin especificar” en su lugar.
* Función del Botón “Ver” en la Tarjeta de Trabajo:
Cada tarjeta incluye un botón “Ver” que, al hacer clic, abre una nueva pantalla (MarchUsuario) mostrando el detalle del trabajo.
Los datos específicos de ese trabajo (como el título, descripción, sueldo, vacantes, modalidad, y fecha límite) se envían a esta pantalla de detalle para que el usuario pueda ver la información completa.
* Agregar la Tarjeta al Contenedor:
La tarjeta recién creada se agrega al contenedor jobListContainer, permitiendo que la lista de trabajos sea visible y desplazable en la interfaz.
* Este flujo permite al usuario explorar una lista de trabajos con detalles básicos y acceder a más información a través de la opción “Ver”, proporcionando una experiencia intuitiva para consultar ofertas laborales.

![image](https://github.com/user-attachments/assets/8e447825-0825-426d-ad83-60dc00b76fcb)
![image](https://github.com/user-attachments/assets/e955a15a-5f63-4a32-af4b-5ec0376e5d88)
![image](https://github.com/user-attachments/assets/1eac90af-72be-4836-b7c7-175c7005e3a9)

## Pantalla ver usuarios
## Breve Explicación
* Este código configura la pantalla VerUsuarios para mostrar una lista de usuarios almacenados en Firebase en una tabla. La pantalla permite al usuario buscar usuarios por correo electrónico y ver la lista en tiempo real. Además, incluye un botón para volver a la pantalla anterior.
## Paso a Paso Detallado
* Cargar Pantalla de Usuarios:
Al abrir la pantalla VerUsuarios, se carga el diseño (verusuario) que contiene una barra de búsqueda, una tabla para mostrar los usuarios, y un botón para regresar a la pantalla anterior.
* Inicialización de Componentes de la Interfaz:
La aplicación conecta los elementos visuales de la interfaz:
editTextBuscar: Un campo de texto donde el usuario puede escribir para buscar un correo electrónico.
buttonVolver: Un botón para regresar a la pantalla anterior.
tblUser: Una tabla donde se mostrará la lista de usuarios.
Se configura la conexión con Firebase para obtener los datos de los usuarios desde la base de datos (databaseReference).
* Cargar Usuarios desde Firebase:
La aplicación llama al método cargarUsuarios() que:
Borra el contenido actual de la tabla.
Usa un “listener” para escuchar los cambios en Firebase. Cada vez que la lista de usuarios cambia, los datos se descargan nuevamente y se guardan en userList.
Finalmente, la función mostrarUsuarios(userList) se llama para mostrar la lista completa de usuarios en la tabla.
* Configuración de Búsqueda Reactiva:
Se agrega un TextWatcher al campo editTextBuscar, lo que permite actualizar los resultados de búsqueda en tiempo real a medida que el usuario escribe.
Si el campo de búsqueda está vacío, se muestra la lista completa de usuarios.
Si el usuario escribe algo, se llama a filtrarUsuariosPorCorreo(searchEmail), que filtra la lista en base al texto ingresado.
*Función de Mostrar Usuarios:
La función mostrarUsuarios() se encarga de:
Borrar el contenido actual de la tabla.
Crear una fila de encabezado que muestra “Correo” en la primera columna.
Para cada usuario, crea una nueva fila en la tabla, mostrando únicamente su correo electrónico en cada fila.
* Función para Crear Texto en la Tabla:
La función createTextView() configura un TextView para cada celda de la tabla, estableciendo el texto y añadiendo un margen alrededor del contenido para una mejor visualización.
* Función de Filtrado de Usuarios por Correo:
La función filtrarUsuariosPorCorreo() recorre la lista completa de usuarios y selecciona aquellos cuyos correos electrónicos contienen el texto ingresado en el campo de búsqueda.
Luego, llama a mostrarUsuarios(filteredList) para mostrar solo los usuarios filtrados en la tabla.
* Función del Botón de Volver:
Cuando el usuario hace clic en el botón buttonVolver, se cierra la pantalla actual mediante el método finish(), regresando a la pantalla anterior.
* Este flujo permite al usuario buscar y ver fácilmente los correos electrónicos de los usuarios registrados en la base de datos y proporciona una experiencia de búsqueda en tiempo real.

![image](https://github.com/user-attachments/assets/bd3e7be9-68ff-4048-b50d-69becb08f5ad)

