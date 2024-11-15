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

#
## Plan de Pruebas: Front-End y Back-End (21/10/2024 - 22/10/2024)
Objetivo: Probar la funcionalidad del nuevo front-end junto con las interacciones y validaciones del back-end. En particular, queremos verificar que los datos ingresados en el front-end sean correctamente enviados y procesados por el back-end, y que las respuestas del servidor sean adecuadas.

## Tabla De las Tareas De Front-End
| Identificación Del Caso | Componentes   | Descripción                                                     | Entradas                                                | Resultados Esperados                                                                                                                                              |
|-------------------------|---------------|-----------------------------------------------------------------|---------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 01                      | Botones       | Verificación de que los botones cumplen con su función, es decir hacer clic. | Que todos los botones se puedan hacer clic               | El botón responde visualmente y realiza la acción asignada, tales como cambiar de ventanas o cambiar de colores                                                   |
| 02                      | TextEdit      | Que el TextEdit acepte el texto que le estamos asignando al campo | Que se pueda ingresar el campo correspondiente en cada uno de los TextEdit | Que se pueda ingresar el texto correspondiente en cada uno de los TextEdit                                                                                        |
| 03                      | RadioButton   | Que el RadioButton permita seleccionar una sola opción           | Que se seleccione solo una opción                        | Solo una opción debe seleccionarse (un solo radiobutton), y debe ser posible visualizar ese cambio                                                                |
| 04                      | Imagen De Fondo | Verificar que la nueva imagen de fondo se visualice correctamente | Cargar la página de front-end                           | La imagen de fondo se muestra bien alineada y no afecta en ninguna funcionalidad del front-end                                                                     |
| 05                      | Responsabilidad | Verificación de que la interfaz se adapte a diferentes tamaños de la pantalla | Cambiar el tamaño de la ventana                          | Los componentes (button, RadioButton, TextEdit, etc.) se adaptan a distintos tamaños de pantalla                                                                  |

## Tabla De las Tareas De Back-End
| Identificación del caso | Función del back-end                           | Descripciones Entradas                                                | Resultados Esperados                                                                                                                                          |
|-------------------------|-----------------------------------------------|----------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 101                     | Envíos De Datos (Guardar)                     | Verifique que los datos enviados desde el front-end lleguen al back-end correctamente | Hacer clic en el botón guardar con datos del formulario                                                                                                        | Los datos del formulario se envían al back-end y son almacenados correctamente                                                                                  |
| 102                     | Validación de Entradas                        | Verificar que el back-end valida los datos correctamente antes de guardarlos. | Verificar que el back-end valida los datos correctamente antes de guardarlos                                                                                   | El back-end devuelve un mensaje de error adecuado y no guarda datos incorrectos.                                                                                |
| 103                     | Respuesta del servidor                        | Verifique que el servidor devuelva una respuesta adecuada después de guardar los datos. | Envía los datos ingresados correctamente                                                                                                                       | El back-end responde con un mensaje de éxito y el front-end lo muestra adecuadamente.                                                                            |
| 104                     | Actualización de datos                        | Verifique que el back-end pueda actualizar los datos existentes.      | Enviar un formulario con datos actualizados                                                                                                                   | Los datos son actualizados correctamente                                                                                                                        |

## Ejecución de Pruebas Front-End
| Identificación Del Caso | Componentes     | Resultados | Descripción del defecto (si aplica)                                                                 |
|-------------------------|-----------------|------------|-----------------------------------------------------------------------------------------------------
| 01                      | Botones         | Aprobado   | Los botones responden bien tanto visualmente como su funcionamiento de back-end.                     |
| 02                      | TextEdit        | Desarrollo | Si mas bien todos los TextEdit funcionan a la perfeccion  |
| 03                      | RadioButton     | Desarrollo  | Los RadioButton funcionan de momento a la perfeccion        |
| 04                      | Imagen De Fondo | Aprobado   | La imagen de fondo se adecua a lo necesario y es muy adaptable, facilitando la experiencia del usuario.|
| 05                      | Responsabilidad | Aprobado   | La interfaz se adapta correctamente a distintos tamaños de pantalla.                                  |

## Ejecución de Pruebas Back-end
| Identificación del caso | Función del back-end         | Resultado  | Descripción del defecto (si aplica)                                                                 |
|-------------------------|-----------------------------|------------|-----------------------------------------------------------------------------------------------------|
| 101                     | Envío de datos (Guardar)     | Aprobado   | Los datos (correo y contraseña) se guardan a la perfección.                                          |
| 102                     | Validaciones de entrada      | Aprobado   | El back-end cumple con los mensajes cuando un dato es incorrecto.                                    |
| 103                     | Respuesta del servidor       | Desarrollo  | El envío de datos es correcto, pero falta mostrar el mensaje de éxito en el front-end.               |
| 104                     | Actualización de datos       | Desarrollo  | Los datos se actualizan correctamente en la base de datos, pero falta una validación adecuada.       |

## Observaciones Generales
Al revisar el front-end, se detectan algunos inconvenientes que afectan la funcionalidad de ciertos elementos de la interfaz de usuario:
-	TextEdit : Algunos campos de texto están visibles en la interfaz, pero no están operativos. No responden a la interacción del usuario, lo que significa que no es posible ingresar o modificar el texto.
-	RadioButton : Los RadioButtons presentan un comportamiento incorrecto, ya que permiten seleccionar múltiples opciones a la vez, lo cual no debería ser posible. Este problema sugiere una falla en la configuración del grupo de RadioButtons o la lógica asociada a ellos en el front-end.
En resumen, aunque la interfaz del front-end es visualmente adecuada y presenta una imagen más profesional y agradable, aún necesita ajustes en la funcionalidad de estos componentes interactivos.

En cuanto al back-end, su estado actual es satisfactorio. Las funciones principales para gestionar los datos funcionan correctamente:
-	Ingreso de datos: Las funcionalidades para ingresar el correo y la contraseña se comportan de manera correcta. Los datos ingresados desde el front-end se envían al back-end, donde son validados y almacenados sin problemas.
-	Implementación inicial del CRUD: El equipo ha comenzado a implementar funcionalidades básicas del sistema CRUD (Crear, Leer, Actualizar, Eliminar), aunque solo se han habilitado parcialmente. A pesar de esto, los primeros resultados son positivos, ya que la integración del back-end con el front-end ha sido exitosa en las partes implementadas

#
## Plan de pruebas: Front-End y Back-End (23/10/2024)
Objetivo
El objetivo es avanzar en el desarrollo del back-end y front-end de la aplicación. En cuanto al back-end, se implementó la funcionalidad de registro de usuarios a través del RUT (Rol Único Tributario), con una validación adecuada que incluye el formato completo del RUT, verificando correctamente el dígito verificador, incluyendo el guion y la letra ' K'cuando corresponde.

El front-end debe ser visualmente coherente y ofrecer una experiencia de usuario fluida, con todos los elementos interactivos operando correctamente.
El backend debe asegurar el correcto procesamiento y almacenamiento de datos, permitiendo el exitoso registro de usuarios con validaciones exhaustivas del RUT.
En resumen, el objetivo es que ambas partes del sistema sean robustas tanto a nivel visual como a nivel de código, garantizando la funcionalidad total del registro de usuarios y su validación.

## Tabla De Las Tareas De Front-End
| Identificación del caso | Componentes        | Descripción                                                  | Entradas                       | Resultados Esperados                                                         |
|-------------------------|--------------------|-------------------------------------------------------------|--------------------------------|-----------------------------------------------------------------------------|
| 01                      | Iconos y Gráficos  | Verifique que los iconos y fondo se visualicen correctamente | Cargar la aplicación y verificar la visualización | Los iconos y el fondo se muestran correctamente sin ningún error             |
| 02                      | Formulación de Entrada | Comprobación de que los formularios permiten el ingreso de todos los datos | Llenar los formularios         | Los formularios aceptan datos en los campos correspondientes                  |

## Tabla De Las Tareas De Back-End
| Identificación del caso | Componentes             | Descripción                                                 | Entradas                                        | Resultados Esperados                                                            |
|-------------------------|-------------------------|------------------------------------------------------------|-------------------------------------------------|---------------------------------------------------------------------------------|
| 01                      | Registro de usuarios     | Implementación del registro de usuarios con validación del RUT | Ingreso de RUT, correo, contraseña, nombre, etc. | Los usuarios se pueden registrar con sus datos personales de manera correcta    |
| 02                      | Validación Del RUT      | Verificación de que el RUT sea válido según el formato chileno | Ingreso del RUT con un formato correcto         | El sistema acepta solo los RUT válidos                                         |

## Ejecución de Pruebas Front-End
| Identificación del caso | Ejecución de la prueba | Resultado  | Descripción del defecto (si aplica)                           |
|-------------------------|---------------------|------------|--------------------------------------------------------------|
| 01                      | Iconos y Gráficos   | Aprobado   | Al momento de inicializar la aplicación se puede visualizar a la perfección. |
| 02                      | Formulación de Entrada| Aprobado   | Al momento de ingresar a algún formulario se visualiza a la perfección.      |

## Ejecución de Pruebas Back-End
| Identificación del caso | Ejecución de la prueba                                                | Resultado  | Descripción                                              |
|-------------------------|-----------------------------------------------------------------------|------------|--------------------------------------------------------|
| 01                      | Se realizó la prueba de registro de usuario, se ingresan datos válidos tales como el RUT, correo, nombre, etc. | Aprobado   | Los usuarios se pueden registrar a la perfección.     |
| 02                      | Se verificó que el sistema validara correctamente el formato del RUT, ingresando RUT válidos y el formato con el “-K”. | Aprobado   | El sistema verifica correctamente que el RUT sea válido. |

## Observaciones generales
Se han detectado buenos avances, tanto en el front-end como en el back-end. Por parte del front-end, no hay ningún inconveniente, todas las tareas funcionaban a la perfección.

#
## Plan de pruebas: Front-End y Back-End (24/10/2024)

## Objetivo
El objetivo de hoy es implementar y completar un módulo de registro de usuarios en nuestra aplicación, asegurando que el proceso CRUD (Crear, Leer, Actualizar, Eliminar) funcione de manera óptima y eficiente.

## Tareas de Front-end
| Identificación del caso | Componentes                        | Descripción                                                    | Resultados Esperados                                     |
|-------------------------|------------------------------------|---------------------------------------------------------------|---------------------------------------------------------|
| 01                      | Diseño de formularios de registros | Cree un formulario de registro con los campos requeridos      | Que se cree un formulario con los datos esperados       |
| 02                      | Validación de entradas             | Implementar validaciones para asegurar que cada dato que se ingrese en los EditText sea correcto | Que al momento de ingresar un dato en algún EditText sea correcto |
| 03                      | Mensajes de Éxitos y Errores      | Implementar mensajes de errores y verificaciones              | Que al momento de ingresar un dato aparezca un mensaje si está correcto o incorrecto |
| 04                      | Diseño de formulario para admin    | Crear un formulario en el cual sea para el modo administrador  | Que se cree un formulario específico para el admin      |

## Tareas de back-end
| Identificación del caso | Componentes                    | Descripción                                                            | Resultados Esperados                                       |
|-------------------------|--------------------------------|-----------------------------------------------------------------------|-----------------------------------------------------------|
| 01                      | Creación de usuario            | Se debe realizar un CRUD para solo un usuario                        | Se espera un CRUD de solo un usuario                      |
| 02                      | Probar Validación              | Se debe realizar validaciones sobre los datos correctos e incorrectos | Se esperan validaciones de cada uno de los datos          |
| 03                      | Verificación del CRUD          | Se debe realizar una verificación del CRUD                           | Se debe realizar una pequeña verificación del CRUD al ingresar todos los EditText |
| 04                      | Creación de un admin          | Se debe realizar un CRUD para el administrador                        | Se espera el inicio o realización del CRUD del admin      |

## Ejecución de tareas del Front-end
| Identificación del caso | Ejecución de la prueba                                   | Descripción                                                                 | Resultados  |
|-------------------------|--------------------------------------------------------|-----------------------------------------------------------------------------|-------------|
| 01                      | Diseño de formularios de registro                      | Se espera que el diseño del formulario sea llamativo y esté en funcionamiento | Aprobado    |
| 02                      | Validación de entradas                                  | Se espera que al ingresar algún dato en los EditText sea correcto          | Aprobado    |
| 03                      | Mensaje de éxito y errores                              | Se espera que se realicen mensajes de errores y de éxito al ingresar un dato en los EditText | Aprobado    |
| 04                      | Diseño del formulario del Admin                         | Se espera tener un avance o que esté realizado el formulario del admin      | Desarrollo   |

## Ejecución de tareas del Back-end
| Identificación del caso | Ejecución de la prueba                                  | Descripción                                                                  | Resultados  |
|-------------------------|--------------------------------------------------------|----------------------------------------------------------------------------|-------------|
| 01                      | Creación de Usuario                                    | Se espera un CRUD de un usuario                                           | Aprobado    |
| 02                      | Probar Validación                                      | Se deben realizar validaciones de los EditText para ingresar correctamente a la base de datos | Aprobado    |
| 03                      | Verificación de CRUD                                   | Se espera que al ingresar un EditText se verifique la creación del usuario  | Aprobado    |
| 04                      | Creación de Admin                                      | Se espera un CRUD de un admin                                             | Desarrollo   |

## Observaciones generales
Se cumplió con la mayoría de las tareas tanto en el front-end como en el back-end. El único detalle a resaltar es que en el back-end el CRUD está en desarrollo.

#
## Plan de Pruebas: Front-End y Back-End (28/10/2024)

## Tareas Front-End
| Identificación del caso | Ejecución de prueba | Descripción                                                                                                                      | Resultados Esperados                                     |
|-------------------------|---------------------|----------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------|
| 01                      | Botones             | Se necesita que todos los botones cumplan con su funcionamiento, es decir, si hay un botón para volver, debe cumplir esa función | Se espera que los botones cumplan con su funcionalidad  |
| 02                      | EditText            | Se necesita que todos los EditText sean accesibles y permitan ingresar el campo correspondiente                                 | Se espera que los EditText cumplan con su funcionalidad |
| 03                      | TextView            | Se necesita que los TextView identifiquen el campo correspondiente de cada EditText y sean visibles para el usuario              | Se espera que los TextView cumplan con su funcionalidad |
| 04                      | Fondo               | Se necesita que el fondo sea sencillo y llamativo, pero agradable para el usuario                                               | Se espera que el fondo sea llamativo y agradable        |
| 05                      | Radio Button        | Se necesitan radio buttons que sean visibles y funcionales, permitiendo seleccionar solo un elemento                            | Se espera que los Radio Buttons cumplan su funcionalidad |

## Ejecucion de Tareas Front-End
| Identificación del caso | Ejecución de prueba | Descripción                                                                                                                      | Resultado |
|-------------------------|---------------------|----------------------------------------------------------------------------------------------------------------------------------|-----------|
| 01                      | Botones             | Se necesita que todos los botones cumplan con su funcionamiento, es decir, si hay un botón para volver, debe cumplir esa función | Desarrollo|
| 02                      | EditText            | Se necesita que todos los EditText sean accesibles y permitan ingresar el campo correspondiente                                 | Aprobado  |
| 03                      | TextView            | Se necesita que los TextView identifiquen el campo correspondiente de cada EditText y sean visibles para el usuario              | Aprobado  |
| 04                      | Fondo               | Se necesita que el fondo sea sencillo y llamativo, pero agradable para el usuario                                               | Aprobado  |
| 05                      | Radio Button        | Se necesitan radio buttons que sean visibles y funcionales, permitiendo seleccionar solo un elemento                            | Desarrollo|

## Tareas Back-End
| Identificación del caso        | Ejecución de prueba       | Descripción                                                                                                                                                         | Resultados Esperados                                                         |
|--------------------------------|---------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------|
| 01                             | Validación de credenciales| Se requiere que el sistema tenga validaciones de credenciales, permitiendo que un usuario o admin ingrese sin errores                                              | Que las validaciones funcionen perfectamente                                |
| 02                             | Validaciones de botones   | Se requiere la validación de cada botón, asegurando que cumplan su función correspondiente                                                                          | Que los botones cumplan con su función                                      |
| 03                             | Validaciones de campos de texto | Se requiere que cada campo de texto esté validado, coincida con los datos de Firebase, y que muestre un mensaje si un campo falta o es incorrecto               | Que los EditText coincidan con los datos requeridos y muestren mensajes de error si es necesario |
| 04                             | Implementación de CRUD    | Se necesita un CRUD completo para el administrador, permitiéndole crear, eliminar, editar y listar elementos, incluyendo usuario, empresa y admin                 | Se requiere un CRUD 100% funcional para el apartado de administrador         |

## Ejecución de tareas back-end
| Identificación del caso        | Ejecución de prueba       | Descripción                                                                                                                                                         | Resultados       |
|--------------------------------|---------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------|
| 01                             | Validación de credenciales| Se requiere que el sistema tenga validaciones de credenciales, permitiendo que un usuario o admin ingrese sin errores                                              | Aprobado         |
| 02                             | Validaciones de botones   | Se requiere la validación de cada botón, asegurando que cumplan su función correspondiente                                                                          | Aprobado         |
| 03                             | Validaciones de campos de texto | Se requiere que cada campo de texto esté validado, coincida con los datos de Firebase, y que muestre un mensaje si un campo falta o es incorrecto               | Aprobado         |
| 04                             | Implementación de CRUD    | Se necesita un CRUD completo para el administrador, permitiéndole crear, eliminar, editar y listar elementos, incluyendo usuario, empresa y admin                 | Desarrollo (CRUD en 4 tablas diferentes) |

## Pruebas que se hicieron al proyecto
Las pruebas que se realizaron fueron las siguientes:

- Login: Se verificó el correcto ingreso de datos con credenciales válidas y el sistema respondió adecuadamente sin errores al presionar repetidamente los botones. Al ingresar credenciales incorrectas, se mostró el mensaje "Credenciales incorrectas", y al dejar los campos de texto vacíos, el sistema solicitó ingresar las credenciales con un mensaje claro. Estas pruebas aseguran la funcionalidad y la usabilidad del sistema de autenticación.

- Registro: Primero se verifico que se pueda ingresar datos correctos y que no sean datos repetidos, y también se probo al momento de cuando presionamos el botón “Registrar” y no hay ningún dato ingresado debería de mandar un mensaje en cual coloque un mensaje donde pida que ingrese las credenciales

- La ventana de admin: si mas bien al momento de ingresar las credenciales en las cuales están validadas y aparecerá una ventana en la cual hay 4 botones que 2 de ellos funcionan a la perfección hay uno que está en desarrollo. 

Ventanas:
- Ventana crear:  La ventana interactúa bien con lo que viene siendo el usuario, es decir tanto los EditText, TextView, RadioButton, y botones, tiene una buena respuesta y funciona a la perfección.
- Ventana Editar: si mas bien nos deja acceder a la ventana, pero la ventana de momento está en desarrollo.
- Ventana eliminar: en desarrollo.
- Ventana ver usuarios: en desarrollo

- Ventana perfil usuario: si mas bien se hicieron las pruebas correspondientes en las cuales, fueron verificación de EditText en los cales si registraron los datos solicitados, y los textView se visualizan bien a los ojos de cualquier usuario, los botones también se implementan bien a la perfección, aunque hay algunos detalles (que hay algunos botones que no tiene funcionamiento, pero si están ahí presente) pero aun así con esos errores esta todo en desarrollo.

- Observaciones: Si más bien las observaciones más notorias en el cual se cambio el fondo de la aplicación, lo decidimos cambiar para que allá un mejor contraste con los EditText, TextView, Buttons, etc. Este cambio nos ayudó para que la aplicación fuera mas sencilla para los ojos de usuario, también se implemento un logo en el cual fue hecho con la ayuda de IA, hay algunas ventanas en las cuales nos faltaría algunos botones para volver, también se implementaron algunos detalles en los EditText como algunos textos que tiene las páginas web que tienen letras al fondo y pones “Ejemplo RUT: 12345678-9”, eso por parte del front-end

Ahora algunas observaciones para el back-end, hay un CRUD ya funcional, ahora el CRUD de administrador si más bien podemos crear, editar, nos faltarían algunos detalles del apartado de eliminar, si mas bien solo nos faltaría el eliminar la foto de perfil de algunas credenciales, que eso estaría en desarrollo, si más bien son algunos detalles de que faltarían que están en desarrollo.

#
## Plan de Pruebas: Front-End y Back-End (29/10/2024)

## Tareas para el Front-End
| Identificación del Caso | Ejecución de Prueba                         | Descripción                                                                                  | Resultados Esperados                                                   |
|-------------------------|---------------------------------------------|----------------------------------------------------------------------------------------------|------------------------------------------------------------------------|
| 01                      | Modificaciones del modo admin               | Se requieren algunas modificaciones en el front-end, ya que algunos componentes no deberían estar en ciertas ventanas, o faltan otros como RadioButtons. | Se necesita corrección de esos componentes en esta pestaña.            |
| 02                      | Integración de tablas                       | Se requiere una integración de tablas para el apartado de administrador.                     | Se necesita integración de tablas para que el back-end pueda cargar datos de clientes o administradores. |

## Ejecución de Tareas Front-End

| Identificación del Caso | Ejecución de Prueba                         | Descripción                                                                                  | Resultados                                                           |
|-------------------------|---------------------------------------------|----------------------------------------------------------------------------------------------|----------------------------------------------------------------------|
| 01                      | Modificaciones del modo admin               | Se requieren algunas modificaciones en el front-end, ya que algunos componentes no deberían estar en ciertas ventanas, o faltan otros como RadioButtons. | Aprobado                                                             |
| 02                      | Integración de tablas                       | Se requiere una integración de tablas para el apartado de administrador.                     | Aprobado                                                             |

## Tareas para el Back-End

| Identificación del Caso      | Ejecución de Prueba                                            | Descripción                                                                | Resultados Esperados                                               |
|------------------------------|-----------------------------------------------------------------|---------------------------------------------------------------------------|--------------------------------------------------------------------|
| 01                           | Implementación de CRUD administrador                           | Se requiere un CRUD para el apartado de administrador que pueda realizar todas sus funcionalidades. | Se necesita una implementación de un CRUD para el administrador.   |
| 02                           | Implementación con las nuevas ventanas de administrador        | Se requiere que el back-end esté bien integrado con el front-end.          | Se necesita que las nuevas ventanas tengan una buena interacción con el back-end. |

## Ejecución de Tareas Back-End

| Identificación del Caso      | Ejecución de Prueba                                            | Descripción                                                                | Resultados                  |
|------------------------------|-----------------------------------------------------------------|---------------------------------------------------------------------------|-----------------------------|
| 01                           | Implementación de CRUD administrador                           | Se requiere un CRUD para el apartado de administrador que pueda realizar todas sus funcionalidades. | En Desarrollo               |
| 02                           | Implementación con las nuevas ventanas de administrador        | Se requiere que el back-end esté bien integrado con el front-end.          | En Desarrollo               |

## Pruebas que se Realizaron:
Bueno ahora solo se implementarán pruebas en el modo administrador, si mas bien el login ya verifica las credenciales a la perfección, ahora en el apartado de administrador lo primero que veremos serán 4 botones que nos guiaran a distintas ventanas, estas son:
- Ventana de crear: si mas bien en esta ventana tendríamos que crear un usuario, ahora al momento de presionar el botón de crear cuenta, nos devuelve a la ventana anterior los RadioButtons, están en funcionamiento, pero faltaría que solo se seleccione 1 solamente.

- Ventana de Editar: bien la interacción con el front-end y back-end son perfectas, ahora lo que esta en la ventana son varios EdtitText, botones, TextView, radiobuttons, y una tabla abajo, ahora esta ventana hace que al momento de presionar un correo que aparece ene la tabla se llenan los campos, es decir se rellenan los EditText, radiobuttons se llenan con los datos correspondientes y deja editar cualquier dato y aparece un mensaje diciendo que el usuario fue editado a la perfección.

- Ventana Eliminar: en esta ventana si mas bien lo que aparece son 3 botones cada uno cumple una función diferente, y con una tabla en la cual deberían de aparecer todos los usuarios cargados ya, y un EditText, en el cual debería de ingresar el correo electrónico, ahora faltan detalles, si mas bien deja ingresar el correo en el EditText, y de hecho cuando alguien presiona el botón para eliminar, aparece un mensaje que se elimino el usuario, o que no se encontró el correo, si mas bien cumple con esas verificaciones básicas, pero no se puede visualizar ningún correo en la tabla, tampoco cuando uno pone un correo valido elimina al usuario, es mas cuando alguien pone un correo valido, pone un mensaje en el cual no se encontró el usuario.

-Ventana Listar: lo único que hace esta ventana es que se pueda visualizar a los usuario por medio a los correos electrónicos, ahora si más bien el botón redirige bien a lo que es la ventana, pero pasa que hay un error o quizás mal manejo de ventana, ya que después de entrar a la ventana pasan como 2 o 3 segundo y me lleva a la ventana principal, si mas bien deja visualizar lo que hay, se puede visualizar 2 botones uno que es para buscar, otro para volver con un EditText para buscar a un usuario medio al correo electrónico, y un TextView.

## Observaciones Generales:
De momento solo se hicieron pruebas en el apartado de administrador, faltan algunas cosas por mejorar que son:
Ventana Listar
Ventana Eliminar
Si mas bien son detalles, pero se requiere que estos detalles puedan ser solucionados de inmediato para que así la aplicación este en buenas condiciones

#
## Plan de Pruebas: Front-End y Back-End (30/10/2024)
## Tareas de Front-End

| Identificación del Caso | Ejecución de Prueba                                                 | Descripción                                                                                                       | Resultados Esperados                                                |
|-------------------------|---------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------|
| 01                      | Modificaciones del modo admin                                       | Se requiere sacar el logo de la aplicación en algunas pestañas y ordenar algunos componentes y agregar componentes faltantes. | Se requiere ordenar las pestañas de admin, sacar el logo y agregar componentes. |

## Ejecución de Tareas de Front-End

| Identificación del Caso | Ejecución de Prueba                                                 | Descripción                                                                                                       | Resultado  |
|-------------------------|---------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------|------------|
| 01                      | Modificaciones del modo admin                                       | Se requiere sacar el logo de la aplicación en algunas pestañas y ordenar algunos componentes y agregar componentes faltantes. | Aprobado   |

## Tareas de Back-End

| Identificación del Caso | Ejecución de Prueba                                                 | Descripción                                                                                                       | Resultados Esperados                                                |
|-------------------------|---------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------|
| 01                      | Corregir algunas cosas del CRUD admin                               | Aunque ya tenemos el CRUD de admin, hay detalles por corregir, especialmente en la funcionalidad de edición.      | Que el CRUD de admin funcione a la perfección.                       |
| 02                      | Corregir algunas funciones de RadioButtons                          | Algunos RadioButtons no funcionan correctamente, permitiendo marcar múltiples opciones sin desmarcar las anteriores. | Que los RadioButtons funcionen a la perfección.                      |
| 03                      | Corregir funciones de la tabla                                      | En el apartado de administrador hay varias tablas, y cada una debe funcionar a la perfección.                     | Que las tablas cumplan con su función.                               |

## Ejecución de Tareas de Back-End

| Identificación del Caso | Ejecución de Prueba                                                 | Descripción                                                                                                       | Resultados  |
|-------------------------|---------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------|-------------|
| 01                      | Corregir algunas cosas del CRUD admin                               | Aunque ya tenemos el CRUD de admin, hay detalles por corregir, especialmente en la funcionalidad de edición.      | Desarrollo  |
| 02                      | Corregir algunas funciones de RadioButtons                          | Algunos RadioButtons no funcionan correctamente, permitiendo marcar múltiples opciones sin desmarcar las anteriores. | Desarrollo  |
| 03                      | Corregir funciones de la tabla                                      | En el apartado de administrador hay varias tablas, y cada una debe funcionar a la perfección.                     | Desarrollo  |

## Pruebas que se realizaron
Solo se realizaron pruebas para el apartado de administrador ya que el resto esta con buen funcionamiento y no tiene ningún error o no presenta ningún error de momento si mas bien de manera general, se debería de quitar el logo en las ventanas Crear, Visualizar, Eliminar, y Editar, para así tener un mejor orden con los componentes.

Ventanas que se deben modificar son las siguientes:
- Ventana Crear: si mas bien esta ventana se debería de quitar el logo, ahora esta ventana interactúa bien con el ingreso de datos, ya que deja ingresar datos válidos, y es mas en el número telefónico solo deja ingresar número y simbología que seria el +, no deja ingresar datos como texto.
- Ventana Editar: Si mas bien algunas pruebas que se realizaron fueron el ingreso de datos, el ingreso de datos desde la tabla, es decir cuando nosotros hacemos click en la tabla se cargan los datos en los EditText, hay algunos errores, como por ejemplo de que no funciona el cargar los datos de la tabla.
- Ventana Eliminar: Si más bien en la ventana eliminar tenemos una tabla que cumple la función de hacer clik y al momento de hacer clik en ella o uno del nombre se rellena el EditText y hay un botón de eliminar en el cual aparece un mensaje donde dice que el usuario no existe, se está trabajando para eliminar esos datos, los botones interactúan a la perfección, es más cuando no se puede eliminar aparece un mensaje que no se pudo eliminar la cuenta o
 la persona.
- Ventana Visualizar: Si mas bien en la ventana de visualizar hay 2 botones que funciona a la perfección, con un EditText, en el EditText se le ingresa un correo que sea válido, ahora si más bien abajo aparece una tabla en el cual aparecen los correo que están ingresado, en pocas palabras lo que hace es filtrar los correo de los usuarios que queremos buscar, ahora esta ventana funciona a la perfección, ya que tanto los botones como el Edittext se les hicieron pruebas y las pruebas dieron resultados positivos.

- Observaciones generales:
Se requieren de algunas modificaciones, ya que hay algunos componentes que no funcionan a la perfección, también hay algunas cosas del Front-End que se debe cambiar, como sacar el logo de la aplicación, para así ganar mas espacio en las ventanas diferentes, ahora por parte de Back-End, tanto los botones funcionan bien muestran los mensajes que se debería de mostrar cuando un dato esta correcto o incorrecto, los Edittext se llenan con los campos correspondiente, la única modificación o funcionalidad que está a medias es la tablas de la ventana editar ya que esta con cumple con lo esperado

#
## Plan de Pruebas: Front-End y Back-End (04/11/2024)
## Tareas de Front-End

| Identificación del Caso | Ejecución de Prueba                                            | Descripción                                                                                                                                                 | Resultados Esperados                                                                                                              |
|-------------------------|----------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------|
| 01                      | Creación de nuevas pestañas                                    | Se requieren nuevas pestañas donde se puedan realizar "matches"; estas deben estar disponibles tanto para el usuario como para el admin. Una pestaña para visualizar trabajos en formato de tarjeta minimizada, también una vista general, y otra donde se pueda editar, agregar, y visualizar la empresa. | Nuevas pestañas: "matches" para usuario y admin, vista de trabajos en tarjeta, creación y edición de empresas, implementadas en el proyecto. |

## Ejecución de Tareas de Front-End

| Identificación del Caso | Ejecución de Prueba                                            | Descripción                                                                                                                                                 | Resultado |
|-------------------------|----------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------|
| 01                      | Creación de nuevas pestañas                                    | Se requieren nuevas pestañas donde se puedan realizar "matches"; estas deben estar disponibles tanto para el usuario como para el admin. Una pestaña para visualizar trabajos en formato de tarjeta minimizada, también una vista general, y otra donde se pueda editar, agregar, y visualizar la empresa. | Aprobado  |

## Tareas de Back-End

| Identificación del Caso | Ejecución de Prueba                                            | Descripción                                                                                                                                                 | Resultados Esperados                                                                                                              |
|-------------------------|----------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------|
| 01                      | Se implementó el perfil de empresa                             | Se requiere un perfil de empresa en el cual se puedan crear nuevos trabajos para los usuarios.                                                             | Que se puedan agregar nuevos empleos.                                                                                             |
| 02                      | Implementación de front-end con back-end                       | Se requiere que las nuevas ventanas creadas en el front-end estén correctamente integradas con el back-end.                                                | Que al momento de ingresar con el usuario "empresa", la integración entre el front-end y el back-end sea visible y funcional.     |

## Ejecución de Tareas de Back-End

| Identificación del Caso | Ejecución de Prueba                                            | Descripción                                                                                                                                                 | Resultado |
|-------------------------|----------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------|
| 01                      | Se implementó el perfil de empresa                             | Se requiere un perfil de empresa en el cual se pueda acceder y realizar un CRUD completo en el perfil.                                                      | Aprobado  |
| 02                      | Implementación de front-end con back-end                       | Se requiere que las nuevas ventanas creadas en el front-end estén correctamente integradas con el back-end.                                                 | Aprobado |

## Pruebas que se realizaron
Al momento de ingresar con las credenciales correspondientes se nos abrirá una ventana en la cual hay una tarjeta con los datos del trabajo que ingresamos, y 2 botones, uno que es crear un nuevo empleo y aparecerá una ventana emergente en la cual se deberá ingresar los datos correspondientes.
 
- Se hicieron pruebas con los EditText, para verificar si se ingresar datos, pero si mas bien hay algunos EditText que no están validados, es decir si en un EditText necesito ingresar un valor numérico, ingresa letras, número y hasta simbología.

- También al momento de editar tampoco están los campos validados.
Al momento de eliminar se elimina a la perfección tanto en la base de datos como en la aplicación.

- Hay un botón sin funcionamiento que sería el cerrar sesion.

# Observaciones generales:
Si mas bien por parte del front-end hay algunos detalles en la ventana emergente que es para crear un nuevo empleo, ahora por parte del back-end faltaría solo algún funcionamiento de botones que serían 5 botones aproximado y los campos de EditText validarlos para que solo deje ingresar los datos solicitados

#
# Plan de Pruebas: Front-End y Back-End (13/11/2024)

# Tareas de Front-End
| Identificación del Caso | Ejecución de Prueba                              | Descripción                                       | Resultados Esperados      |
|-------------------------|-------------------------------------------------|---------------------------------------------------|---------------------------|
| 01                      | Realizar nuevas ventanas                         | Se requiere la creación de una ventana para mensajes. | La creación de la ventana |

# Ejecución de Tareas de Front-End
| Identificación del Caso | Ejecución de Prueba                              | Descripción                                       | Resultado |
|-------------------------|-------------------------------------------------|---------------------------------------------------|-----------|
| 01                      | Realizar nuevas ventanas                         | Se requiere la creación de una ventana para mensajes. | Aprobado  |

# Tareas de Back-End
| Identificación del Caso | Ejecución de Prueba                              | Descripción                                                                                 | Resultados Esperados          |
|-------------------------|-------------------------------------------------|---------------------------------------------------------------------------------------------|-------------------------------|
| 01                      | Implementación de las nuevas ventanas            | Algunas ventanas no tienen implementación; es necesario añadirlas.                          | Completa implementación de las nuevas ventanas |
| 02                      | Validación de campos                             | Hay campos sin validación, como la fecha, que permite ingresar letras.                      | Que los campos estén validados y seguros       |

# Ejecución de Tareas de Back-End

| Identificación del Caso | Ejecución de Prueba                              | Descripción                                                                                 | Resultado |
|-------------------------|-------------------------------------------------|---------------------------------------------------------------------------------------------|-----------|
| 01                      | Implementación de las nuevas ventanas            | Algunas ventanas no tienen implementación; es necesario añadirlas.                          | Aprobado  |
| 02                      | Validación de campos                             | Hay campos sin validación, como la fecha, que permite ingresar letras.                      | Desarrollo, aplica el mismo procedimiento en las 4 tablas. |

#
# Pruebas que se realizaron
Lo que se hizo fue validar que cada ventana esté en funcionamiento, y implementadas con el back-end, ahora, también se revisaron pruebas de validación de campos, es decir cuando un tipo de usuario ingresa con sus credenciales correspondientes se redirige a la pestaña correspondiente.
La validación de campos las pruebas que se realizaron fueron correos y contraseñas erróneas al momento de inicializar la aplicación, y al momento de un correo o contraseña errónea, pasa de que en la pantalla aparece un mensaje diciendo que las contraseña o correo están erróneos.

#
# Observaciones generales
-   Algunas observaciones por parte del Front-End, cambiar algunas letras de colores, pero, eso se esta en desarrollo, es más el Front-end está casi terminando.
-   Algunas observaciones por parte del Back-End de momento faltaría validar algunos campos que se vieron, tales como la fecha del trabajo, son pequeños detalles.

## Plan de Pruebas: Front-End y Back-End (14/11/2024)
# Tareas de Front-End

| Identificación del Caso | Ejecución de Prueba                              | Descripción                                                                           | Resultados Esperados                                   |
|-------------------------|-------------------------------------------------|---------------------------------------------------------------------------------------|--------------------------------------------------------|
| 01                      | Correcciones de todas las ventanas               | El Front-End revisará y corregirá los errores en cada ventana.                        | Que todas las ventanas estén en su versión final y completadas. |

#
# Ejecución de Tareas de Front-End
| Identificación del Caso | Ejecución de Prueba                              | Descripción                                                                           | Resultado |
|-------------------------|-------------------------------------------------|---------------------------------------------------------------------------------------|-----------|
| 01                      | Correcciones de todas las ventanas               | El Front-End revisará y corregirá los errores en cada ventana.                        | Aprobado, sigue el mismo procedimiento en estas dos tablas. |

#
# Tareas de Back-End
| Identificación del Caso | Ejecución de Prueba                                       | Descripción                                                                       | Resultados Esperados                                   |
|-------------------------|-----------------------------------------------------------|-----------------------------------------------------------------------------------|--------------------------------------------------------|
| 01                      | Validación de campos                                      | Algunos campos no están validados; por ejemplo, el campo de fecha permite letras. | Que los campos estén correctamente validados.           |
| 02                      | Faltan implementaciones con el Front-End                  | Faltan algunas implementaciones en ventanas, ya que no están completamente integradas. | Que el 80% de las ventanas esté implementado correctamente. |

#
# Ejecución de Tareas de Back-End
| Identificación del Caso | Ejecución de Prueba                                       | Descripción                                                                       | Resultados |
|-------------------------|-----------------------------------------------------------|-----------------------------------------------------------------------------------|------------|
| 01                      | Validación de campos                                      | Algunos campos no están validados; por ejemplo, el campo de fecha permite letras. | En Desarrollo |
| 02                      | Faltan implementaciones con el Front-End                  | Faltan algunas implementaciones en ventanas, ya que no están completamente integradas. | En Desarrollo, sigue el mismo procedimiento en estas dos tablas. |

#
# Pruebas que se realizaron
Si mas bien se hicieron las pruebas correspondientes, en las cuales se validaron cada ventana hay que tener en cuenta que quizás hay algunas ventnas que no están implementadas, pero a pesar de eso, se esta trabajando para que estén implementadas, ahora también falta algún que otro campo por validar, pero son detalles.

#
# Observaciones generales
Hay que decir y destacar que a pesar de los errores el equipo trabajo para que la aplicación funcionara por lo menos un 80%, ahora faltan si, pero solo faltan los detalles últimos que sería la implementación de chats y quizás validación en algún que otro campo, destaco es una aplicación en estado beta, así que puede tener errores.
