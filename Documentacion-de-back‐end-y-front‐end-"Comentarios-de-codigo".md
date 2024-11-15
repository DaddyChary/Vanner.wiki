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


