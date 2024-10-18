# QA: Información de los días en los que trabajo.
07/10/24 - 19:00 horas: 
- Detalles adicionales de la información del QA: Implementación inicial del front-end en Kotlin fue un error, ya que el proyecto debía ser en Java. Esto generó problemas y se tuvo que readaptar el código a Java. Luego de la modificación, la implementación fue exitosa y se verificó el correcto funcionamiento de los botones.
#
08/10/24 - 17:58 horas: 
- Detalles adicionales de la información del QA: Se modificó la imagen de fondo del front-end usando Photoshop para mejorar la visibilidad de textos e íconos. 
#
14/10/24 - 19:00 horas: 
- Detalles adicionales de la información del QA: Se entregó una parte del front-end que incluye una ventana para la creación de perfiles de usuario. La parte visual funciona, pero el back-end necesita más desarrollo.
#
17/10/2024 - 19:30 horas: 
- Detalles adicionales de la información del QA:
Se realizaron modificaciones en la aplicación. Actualmente, al presionar el botón "Registrar", solo es posible ingresar una dirección de correo electrónico y una contraseña. El proceso de inicio de sesión (login) funciona correctamente, permitiendo acceder con las credenciales correspondientes. Sin embargo, al ingresar a la aplicación, se redirige a una ventana de creación de perfil donde se presentan algunos problemas visuales y de funcionalidad.
#
Entre los problemas identificados en la ventana de creación de perfil se encuentran:
- TextEdit: Algunos campos están demasiado juntos, lo que afecta la presentación visual, y varios de ellos no funcionan correctamente.
- RadioButton: Los tres botones de opción se seleccionan simultáneamente, en lugar de permitir la selección de solo uno.
- Botones "Guardar", "Eliminar", "Regresar" y "Editar": Actualmente no tienen ninguna funcionalidad implementada.
- Botón "Salir del Perfil": Este botón sí funciona y redirige correctamente a la ventana de login.
#
Adicionalmente, la aplicación cuenta con una ventana de recuperación de contraseña accesible desde el login. La interfaz de esta ventana está visualmente correcta; sin embargo, en cuanto al funcionamiento:
- Botón "Recuperación": No tiene implementada su funcionalidad.
- Botón "Volver": Funciona correctamente, redirigiendo a la ventana de login.
- TextEdit: El campo para ingresar el correo electrónico está en funcionamiento, aunque falta implementar la lógica para capturar el correo y realizar el proceso adecuado de recuperación de contraseña.
