# Fecha: 04/10/24 - 16/10/24

### 1. Resumen de Actividades
- Durante el periodo del 04/10/24 al 16/10/24, se llevaron a cabo reuniones para planificar y coordinar las tareas del proyecto "Vanner". Las reuniones se centraron en la asignación de tareas para cada integrante del equipo, la comunicación con el cliente y la definición de requisitos, así como en la evaluación del progreso del desarrollo del proyecto Android. A continuación, se detalla cada sesión:
#
### 2. Detalle de Reuniones
- 04/10/24 - 22:00 horas: Se realizó la reunión inicial para organizar las tareas semanales del sprint. Se estableció la distribución de tareas por áreas: Front-end, Back-end, Testing, Documentación y Coordinación del líder de proyecto. Cada miembro del equipo asumió responsabilidades en función de su especialización.
- 07/10/24 - 19:00 horas: Se revisó el avance del desarrollo del proyecto Android, cubriendo aspectos del Front-end, Back-end, Testing y Documentación. Se definieron los objetivos de la semana, destacando la necesidad de contactar al cliente para clarificar los requisitos y obtener su aprobación sobre un prototipo inicial. Se enfatizó la importancia de alinear las expectativas del cliente con el desarrollo para evitar desviaciones y retrasos innecesarios.
Detalles adicionales de la información del QA: Implementación inicial del front-end en Kotlin fue un error, ya que el proyecto debía ser en Java. Esto generó problemas y se tuvo que readaptar el código a Java. Luego de la modificación, la implementación fue exitosa y se verificó el correcto funcionamiento de los botones.

- 08/10/24 - 17:58 horas: El líder de proyecto, Gamaliel Moya, comunicó la cancelación de la reunión debido a la falta de especificaciones por parte del cliente, lo cual detuvo temporalmente el desarrollo del "Proyecto Vanner". Se mantuvo la programación de la reunión del día siguiente.
Detalles adicionales de la información del QA: Se modificó la imagen de fondo del front-end usando Photoshop para mejorar la visibilidad de textos e íconos. 

- 09/10/24 - 19:00 horas: No se llevó a cabo la reunión debido a la ausencia de nueva información por parte del cliente. Se planificó una reunión para el 10/10/24 para presentar un prototipo y evaluar el cliente el cual participara en una sesión con el líder del proyecto para definir los requerimientos de manera precisa.

- 10/10/24 - 19:30 horas: Se presentó un prototipo preliminar al cliente, enfocándose en la fase de diseño de la aplicación. El cliente confirmó una reunión para el 11/10/24 a las 15:45 horas, donde se discutirían los cambios necesarios y la viabilidad del prototipo. El resultado de esta reunión determinaría los próximos pasos del desarrollo del proyecto.

- 11/10/24 - 15:45 horas: Se concretó la reunión con el cliente, quien proporcionó especificaciones claras y definió el enfoque del proyecto, permitiendo así iniciar formalmente el desarrollo de "Vanner". Se estableció la necesidad de crear una base de datos en Firebase y realizar la autenticación con un sistema personalizado en Java, integrando los servicios de Google dentro del proyecto.

- 14/10/24 - 19:00 horas: Se llevó a cabo una revisión técnica del progreso, identificando defectos y áreas de mejora. Se discutieron los nuevos requisitos propuestos por el cliente, destacando la necesidad de detallar la documentación técnica. Cada área (Front-end, Back-end, Control de Calidad y Documentación) asumió la responsabilidad de proporcionar informes detallados para garantizar la transparencia del desarrollo.
Detalles adicionales de la información del QA: Se entregó una parte del front-end que incluye una ventana para la creación de perfiles de usuario. La parte visual funciona, pero el back-end necesita más desarrollo.

- 15/10/24 - 19:00 horas: Se realizó una reunión de seguimiento para revisar el progreso del proyecto "Vanner". Durante la sesión, se abordaron varios temas:
Front-end: Se revisaron las nuevas funciones agregadas, como las ventanas adicionales y las imágenes que se incorporaron a la aplicación. Se aseguró que estos cambios cumplieran con el diseño que habíamos planeado.
Back-end: Se examinó el avance en la base de datos y las tablas que se habían creado. El encargado del Back-end logró avances en la base de datos y avanzo en la aplicación.
Orientación del Líder de Proyecto: El líder revisó todo lo que se había presentado y dio instrucciones claras sobre lo que debíamos trabajar al día siguiente, 16/10/24. Se enfocó en los objetivos de cada área y en lo que se esperaba lograr para mantener el ritmo del proyecto.

- 16/10/24 - 19:00 horas: Se realizó una reunión de seguimiento sobre los avances del back-end para revisar el progreso del proyecto "Vanner". Durante la sesión, se abordó el tema sobre el back-end ya que era lo más importante en avanzar el día de hoy:
- Back-end: Se examinó el avance de las funciones y conexión a base de datos para recuperar los datos a través del back-end con el front-end, en la reunión sucedieron problemas con recuperar los datos ya que el back-end no podía acceder a guardar la información el problema producido era “Error de autentificación” con firebase y empezamos el proceso de dar solución al problema, lo cual quedo en proceso de solución para el siguiente día.
- 17/10/24 - 19:30 horas: Se realizó una reunión y completamos los últimos cambios

- QA (Antonio Verdugo) - Última actividad: 17/10/2024
Se realizaron modificaciones en la aplicación. Se habilitó el ingreso de correo y contraseña para el registro, y el login funciona correctamente. Sin embargo, la ventana de creación de perfil presenta problemas de visualización y funcionalidad, como campos de texto juntos y botones que no operan. Además, la recuperación de contraseña aún requiere ajustes en su funcionalidad.

- Back-End (Leonardo Miranda) - Última actividad: 17/10/2024
Entre los días 16 y 17 de octubre de 2024, se integró Firebase Authentication a la aplicación Android mediante Android Studio y Java. Esto incluyó la configuración de Firebase, integración en el entorno de desarrollo, y pruebas exhaustivas para asegurar que el registro y autenticación de usuarios funcione sin errores. El sistema permite un registro seguro de usuarios, y la interfaz se ajusta según el estado de la autenticación.

- Front-End (Luis Tobar) - Última actividad: 17/10/2024
La mayoría de los cambios en el front-end se realizaron entre el 4 y el 17 de octubre de 2024. Se diseñó la interfaz del perfil de usuario, incluyendo la creación del archivo perfilusuario.xml y la integración de botones para editar, eliminar, guardar, regresar y salir. Además, se añadieron campos de texto y opciones para la selección del tipo de cliente y especialización. El diseño visual está listo, pero depende del progreso del back-end para completar las funcionalidades.
#
### 3. Requerimientos Técnicos y Avances
- Implementación de Firebase: Configuración de la base de datos y autenticación a través de servicios de Google. Integración del SDK de Firebase y adaptación del sistema de login a través de métodos de validación en el entorno Android.
- Estructura de la Base de Datos: Creación de tablas para perfiles de usuarios, empresas, fotos y currículums. Validación de datos y estandarización de contraseñas.
- Metodología de Trabajo: Se adoptó una estructura de documentación en GitHub para gestionar el progreso del proyecto, categorizando tareas en "Todo", "In Progress" y "Done". Cada cambio realizado en el Back-end y Front-end es documentado minuciosamente.
#
### 4. Conclusiones
- Hasta el 17/10/24, el proyecto se encuentra en la fase de desarrollo inicial, con avances en la definición de requerimientos y la implementación de herramientas tecnológicas clave como Firebase. Se espera que la próxima reunión con el cliente que será realizada el día 18/10/24, permita consolidar las expectativas y asegurar la alineación de los objetivos del proyecto con las funcionalidades solicitadas.
