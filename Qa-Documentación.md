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

## Plan de Pruebas: Front-End y Back-End (22/10/2024)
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