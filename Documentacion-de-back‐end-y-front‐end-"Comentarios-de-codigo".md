## Breve Explicación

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
