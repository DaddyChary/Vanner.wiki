## Fecha: 04/10/24 - 16/10/24 - Proyecto "Vanner"
## 1. Resumen de Actividades
* Durante el periodo del 04/10/24 al 16/10/24, se llevaron a cabo reuniones para planificar y coordinar las tareas del proyecto "Vanner". Las reuniones se centraron en la asignación de tareas para cada integrante del equipo, la comunicación con el cliente y la definición de requisitos, así como en la evaluación del progreso del desarrollo del proyecto Android. A continuación, se detalla cada sesión:
2. Detalle de Reuniones
## * 04/10/24 - 22:00 horas. 
Se realizó la reunión inicial para organizar las tareas semanales del sprint. Se estableció la distribución de tareas por áreas: Front-end, Back-end, Testing, Documentación y Coordinación del líder de proyecto. Cada miembro del equipo asumió responsabilidades en función de su especialización.

## * 07/10/24 - 19:00 horas:
Se revisó el avance del desarrollo del proyecto Android, cubriendo aspectos del Front-end, Back-end, Testing y Documentación. Se definieron los objetivos de la semana, destacando la necesidad de contactar al cliente para clarificar los requisitos y obtener su aprobación sobre un prototipo inicial. Se enfatizó la importancia de alinear las expectativas del cliente con el desarrollo para evitar desviaciones y retrasos innecesarios. Detalles adicionales de la información del QA: Implementación inicial del front-end en Kotlin fue un error, ya que el proyecto debía ser en Java. Esto generó problemas y se tuvo que readaptar el código a Java. Luego de la modificación, la implementación fue exitosa y se verificó el correcto funcionamiento de los botones.

## * 08/10/24 - 17:58 horas.
El líder de proyecto, Gamaliel Moya, comunicó la cancelación de la reunión debido a la falta de especificaciones por parte del cliente, lo cual detuvo temporalmente el desarrollo del "Proyecto Vanner". Se mantuvo la programación de la reunión del día siguiente. Detalles adicionales de la información del QA: Se modificó la imagen de fondo del front-end usando Photoshop para mejorar la visibilidad de textos e íconos.

## * 09/10/24 - 19:00 horas.
No se llevó a cabo la reunión debido a la ausencia de nueva información por parte del cliente. Se planificó una reunión para el 10/10/24 para presentar un prototipo y evaluar el cliente el cual participara en una sesión con el líder del proyecto para definir los requerimientos de manera precisa.

## * 10/10/24 - 19:30 horas.
Se presentó un prototipo preliminar al cliente, enfocándose en la fase de diseño de la aplicación. El cliente confirmó una reunión para el 11/10/24 a las 15:45 horas, donde se discutirían los cambios necesarios y la viabilidad del prototipo. El resultado de esta reunión determinaría los próximos pasos del desarrollo del proyecto.

## * 11/10/24 - 15:45 horas.
Se concretó la reunión con el cliente, quien proporcionó especificaciones claras y definió el enfoque del proyecto, permitiendo así iniciar formalmente el desarrollo de "Vanner". Se estableció la necesidad de crear una base de datos en Firebase y realizar la autenticación con un sistema personalizado en Java, integrando los servicios de Google dentro del proyecto.

## * 14/10/24 - 19:00 horas.
Se llevó a cabo una revisión técnica del progreso, identificando defectos y áreas de mejora. Se discutieron los nuevos requisitos propuestos por el cliente, destacando la necesidad de detallar la documentación técnica. Cada área (Front-end, Back-end, Control de Calidad y Documentación) asumió la responsabilidad de proporcionar informes detallados para garantizar la transparencia del desarrollo. Detalles adicionales de la información del QA: Se entregó una parte del front-end que incluye una ventana para la creación de perfiles de usuario. La parte visual funciona, pero el back-end necesita más desarrollo.

## * 15/10/24 - 19:00 horas.
Se realizó una reunión de seguimiento para revisar el progreso del proyecto "Vanner". Durante la sesión, se abordaron varios temas: Front-end: Se revisaron las nuevas funciones agregadas, como las ventanas adicionales y las imágenes que se incorporaron a la aplicación. Se aseguró que estos cambios cumplieran con el diseño que habíamos planeado. Back-end: Se examinó el avance en la base de datos y las tablas que se habían creado. El encargado del Back-end logró avances en la base de datos y avanzo en la aplicación. Orientación del Líder de Proyecto: El líder revisó todo lo que se había presentado y dio instrucciones claras sobre lo que debíamos trabajar al día siguiente, 16/10/24. Se enfocó en los objetivos de cada área y en lo que se esperaba lograr para mantener el ritmo del proyecto.

## * 16/10/24 - 19:00 horas.
Se realizó una reunión de seguimiento sobre los avances del back-end para revisar el progreso del proyecto "Vanner". Durante la sesión, se abordó el tema sobre el back-end ya que era lo más importante en avanzar el día de hoy:

1. Back-end: Se examinó el avance de las funciones y conexión a base de datos para recuperar los datos a través del back-end con el front-end, en la reunión sucedieron problemas con recuperar los datos ya que el back-end no podía acceder a guardar la información el problema producido era “Error de autentificación” con firebase y empezamos el proceso de dar solución al problema, lo cual quedo en proceso de solución para el siguiente día.

## * 17/10/24 - 19:30 horas: Se realizó una reunión y completamos los últimos cambios

1. QA (Antonio Verdugo) - Última actividad: 17/10/2024 Se realizaron modificaciones en la aplicación. Se habilitó el ingreso de correo y contraseña para el registro, y el login funciona correctamente. Sin embargo, la ventana de creación de perfil presenta problemas de visualización y funcionalidad, como campos de texto juntos y botones que no operan. Además, la recuperación de contraseña aún requiere ajustes en su funcionalidad.

2. Back-End (Leonardo Miranda) - Última actividad: 17/10/2024 Entre los días 16 y 17 de octubre de 2024, se integró Firebase Authentication a la aplicación Android mediante Android Studio y Java. Esto incluyó la configuración de Firebase, integración en el entorno de desarrollo, y pruebas exhaustivas para asegurar que el registro y autenticación de usuarios funcione sin errores. El sistema permite un registro seguro de usuarios, y la interfaz se ajusta según el estado de la autenticación.

3. Front-End (Luis Tobar) - Última actividad: 17/10/2024 La mayoría de los cambios en el front-end se realizaron entre el 4 y el 17 de octubre de 2024. Se diseñó la interfaz del perfil de usuario, incluyendo la creación del archivo perfilusuario.xml y la integración de botones para editar, eliminar, guardar, regresar y salir. Además, se añadieron campos de texto y opciones para la selección del tipo de cliente y especialización. El diseño visual está listo, pero depende del progreso del back-end para completar las funcionalidades.

3. Requerimientos Técnicos y Avances
Implementación de Firebase: Configuración de la base de datos y autenticación a través de servicios de Google. Integración del SDK de Firebase y adaptación del sistema de login a través de métodos de validación en el entorno Android.
Estructura de la Base de Datos: Creación de tablas para perfiles de usuarios, empresas, fotos y currículums. Validación de datos y estandarización de contraseñas.
Metodología de Trabajo: Se adoptó una estructura de documentación en GitHub para gestionar el progreso del proyecto, categorizando tareas en "Todo", "In Progress" y "Done". Cada cambio realizado en el Back-end y Front-end es documentado minuciosamente.
4. Conclusiones
Hasta el 17/10/24, el proyecto se encuentra en la fase de desarrollo inicial, con avances en la definición de requerimientos y la implementación de herramientas tecnológicas clave como Firebase. Se espera que la próxima reunión con el cliente que será realizada el día 18/10/24, permita consolidar las expectativas y asegurar la alineación de los objetivos del proyecto con las funcionalidades solicitadas.
---------------------------------------------------------------------------------------------------------------------------------------------------------
## Fecha: 21/10/24 - 24/10/24 - Proyecto "Vanner"
## * 1. Resumen de Actividades 
* Durante el periodo del 21/10/24 al 22/10/24, se llevaron a cabo reuniones para planificar y coordinar las tareas del segundo avance del proyecto "Vanner". Las reuniones se enfocaron en la asignación de responsabilidades para cada miembro del equipo, la comunicación con el cliente y la definición de requisitos. Además, se evaluó el progreso del desarrollo de la aplicación Android. A continuación, se detalla el contenido de cada sesión:

2. Detalle de Reuniones
Reunión del 21/10/24:
* En esta sesión, nuestro líder presentó la nueva información y los requisitos específicos proporcionados por el cliente para el proyecto "Vanner". El objetivo de este proyecto es desarrollar una aplicación Android según las expectativas del cliente. La fecha de entrega del siguiente avance se estableció para el 25/10/24, y desde este día iniciamos oficialmente con el segundo avance, dado que la entrega anterior se realizó el 18/10/24. Con este plan, nuestro equipo espera cumplir con el objetivo de completar la entrega y garantizar la satisfacción del cliente.

## * Reunión del 22/10/24:
* Hoy, nuestro líder asignó las tareas correspondientes para cada área del proyecto, incluyendo el back-end, front-end, QA, y documentación. Con estas asignaciones, comenzamos a trabajar en los avances que se mostrarán al cliente en la reunión programada para el 25/10/24. Durante la sesión, tuve la oportunidad de interactuar con los diferentes miembros del equipo:

1. Back-end: Consulté sobre su progreso, y me explicó que está trabajando en la implementación del sistema CRUD para el registro de usuarios y la 
modificación de perfiles. Además, está desarrollando las funcionalidades necesarias para las ventanas del front-end, asegurando que todo esté 
correctamente configurado y operativo para la fecha de entrega. Sin embargo, ha enfrentado algunos inconvenientes, como la integración de funciones que 
no siempre se comportan de acuerdo a los requisitos establecidos o que presentan problemas de compatibilidad con las necesidades del proyecto.

2. Front-end: Estoy desarrollando las interfaces de usuario y estableciendo la navegación entre las diferentes pantallas de la aplicación para mejorar 
la experiencia y hacerla más intuitiva y amigable. Se integraron varios elementos técnicos: se añadieron los layouts logo y envío de mensaje, se 
actualizó el fondo de la aplicación, y se están ajustando los colores de las letras, fondos de textos y botones para mejorar la estética. En la carpeta 
drawable, se incorporaron imágenes de "aprobar" y "rechazar" para usuarios utilizando un ImageButton. Además, se agregó un nuevo recurso drawable 
llamado perfil_usuario.

3. QA: Estoy documentando el plan de pruebas para el front-end y back-end, verificando que las funcionalidades del front-end, como botones, TextEdit, 
RadioButton y la imagen de fondo, se comporten correctamente y sean intuitivas. También aseguro que las validaciones y respuestas del back-end 
funcionen de manera adecuada, incluyendo la correcta recepción, almacenamiento y actualización de datos desde el front-end. A pesar de algunos defectos 
detectados, como problemas en algunos campos de texto y la selección de RadioButtons, se han logrado avances importantes en la integración y 
funcionalidad general del sistema.

4. Documentador: Estoy elaborando los manuales de usuario, registrando los procesos de desarrollo y las decisiones clave del proyecto, también estoy 
documentando la información que comparten los equipos de back-end, front-end, QA y nuestro lider.

## * Reunión del 23/10/24:
* En esta junta, llevamos a cabo una reunión en Discord con nuestro equipo y líder. Comenzamos explicando los puntos finales necesarios para realizar los últimos cambios en los avances de la segunda entrega del proyecto "Vanner" en Android Studio. Durante la reunión, conversé con los distintos equipos para documentar todo su progreso y asegurar que todos estemos alineados antes de la entrega.

1. Back-end: El equipo está trabajando en el desarrollo del CRUD, implementando las funciones para los botones y las validaciones de datos. Además, están 
manejando la lógica de las ventanas y el redireccionamiento entre ellas.

2. Front-end: Se agregaron nuevas interfaces para hacerlas más intuitivas y mejorar la experiencia del usuario. También se añadieron iconos y se 
estructuraron bien los formularios.

3. QA: Las pruebas realizadas mostraron que tanto el back-end como el front-end funcionan correctamente. El registro de usuarios y la validación del RUT 
fueron exitosos, y la interfaz del front-end resultó fluida.

4. Documentación: Hoy se avanzó en el manual de usuario y se registraron los procesos de desarrollo del proyecto hasta el momento. Además, se documentó la informacion del equipo, que incluye al líder, back-end, front-end y QA.

En resumen, el proyecto está avanzando bien en cada área, y todos los equipos están alineados con los objetivos propuestos.

## * Reunión del 24/10/24:
* En esta junta, llevamos a cabo una reunión en Discord con nuestro equipo y líder. Comenzamos explicando los puntos finales necesarios para realizar los últimos cambios en los avances de la segunda entrega del proyecto "Vanner" en Android Studio. Durante la reunión, conversé con los distintos equipos para documentar todo su progreso y asegurar que todos estemos alineados antes de la entrega.

1. Back-end: Se nos informa que está completando sus tareas, quedando pendiente la lógica y el manejo de ventanas en administración, así como algunos detalles. Además, explica que ha terminado la mayoría de sus trabajos y que su último aporte al proyecto de esta semana está en progreso.

2. Front-end: Se explicó que realizó su entrega con todas las ventanas, botones, textos, iconos y colores especificados por el cliente. Por su parte, el trabajo ya se ha completado y tiene todo listo para esta segunda entrega.

3. QA: Quiero informar sobre el desarrollo y revisión de la aplicación. En el back-end, se está trabajando en algunas tareas que aún están en progreso. En cuanto al front-end, se han creado todas las ventanas sin problemas y se han completado todas las labores. Esto permitió cumplir con la meta establecida para la segunda entrega, incluyendo todo el contenido que se había especificado.

4. Documentación: Hoy termine se termino el manual de usuario y se registraron todos los progresos de desarrollo del proyecto "Vanner". Además, se documentó ultima informacion para la segunda entrega, la cual incluye informacion completa del back-end, front-end, QA y documentacion.

En esta ocasion el proyecto está avanzando en cada área de la forma mas rapida posible para hacer la segunda entrega del proyecto "Vanner", y todos los equipos están concentrados en terminar sus trabajos para entregar la version hacia el cliente.

El equipo ha iniciado el segundo avance con entusiasmo y compromiso, con la meta de ofrecer al cliente una solución acorde a sus expectativas para el 25/10/24.

![image](https://github.com/user-attachments/assets/b2d65af6-2e13-4611-8caa-753f0acd77e7)

---------------------------------------------------------------------------------------------------------------------------------------------------------
## Fecha: 28/10/24 - 29/10/24
## * Reunión del 28/10/2024 - Proyecto "Vanner"

* Líder de Proyecto: Hoy, el líder mencionó que estamos muy ajustados con el tiempo para completar el proyecto "Vanner," y si no logramos organizarnos mejor, podríamos enfrentarnos a retrasos en la entrega final.

1. Front-End: El equipo de front-end tiene varias tareas pendientes: ajustar los colores de algunos textos, añadir nuevas ventanas con sus respectivos botones y títulos, y mostrar ejemplos en los campos de texto, como “Ejemplo: [correo@gmail.com](mailto:correo@gmail.com)” en el campo de correo, para guiar al usuario. Cuando terminen, harán push de los avances a GitHub para que el equipo de back-end pueda seguir adelante.

2. Back-End: El equipo de back-end también va contra el tiempo y necesita implementar la lógica de la aplicación. Todas las áreas están trabajando con plazos muy ajustados, lo cual podría afectar la entrega si no logramos coordinar mejor el trabajo.

3. QA (Control de Calidad): QA está haciendo pruebas continuas para encontrar y corregir errores. Cada vez que se publica una nueva versión, revisan y envían un reporte con los ajustes necesarios para asegurarse de que el proyecto avance en buenas condiciones.

4. Documentación: Se están registrando los detalles de cada reunión y se añaden comentarios al código en un documento, con el fin de que quede claro qué se ha hecho y cómo funciona cada parte del proyecto.

## * Reunión del 29/10/2024: Avances del Proyecto
Durante la reunión de hoy, nuestro líder revisó el progreso del equipo, solicitando actualizaciones de cada área: front-end, back-end, QA y documentación. Aquí se detalla el estado actual de cada uno:


1. Front-End
Avances y Mejoras en la Experiencia del Usuario: El equipo de front-end reporta buen progreso. Actualmente, están desarrollando nuevos campos para capturar la información del usuario de forma intuitiva. Además, se están implementando mejoras visuales, tales como una paleta de colores optimizada y un fondo de ventanas amigable que busca ofrecer una experiencia cómoda y agradable al usuario. Esto es especialmente importante para mejorar la usabilidad de la aplicación en su versión final para Android.


2. Back-End
CRUD y Lógica de la Aplicación: En el lado del back-end, el equipo está por finalizar el desarrollo del CRUD (Crear, Leer, Actualizar y Eliminar) en las ventanas diseñadas por el front-end. Esto incluye no solo el manejo de la lógica y la funcionalidad subyacente de la aplicación, sino también el aseguramiento de la estabilidad del código, para que cada función interactúe correctamente con la base de datos y cumpla con los requisitos de rendimiento y confiabilidad.


3. QA (Calidad y Pruebas)
Testing y Control de Calidad: El equipo de QA está en proceso de documentar y probar exhaustivamente las funcionalidades implementadas, tanto en el front-end como en el back-end. También están registrando cada error detectado y organizando la información en la wiki, específicamente en la sección de "backlog". Este backlog se actualiza en tiempo real, marcando el estado de cada tarea (en progreso, completada, o pendiente), lo cual permite mantener informado al líder y al equipo sobre cualquier nuevo requerimiento o ajuste pendiente.


4. Documentación
Wiki y Manual de Usuario: En la parte de documentación, se está trabajando en la creación de una página en la wiki para detallar cada sección del código del back-end, con comentarios técnicos y explicaciones de funcionalidad. De igual manera, se está documentando cada aspecto del front-end, incluyendo el propósito de los botones y funcionalidades. Además, cada reunión es registrada con los temas discutidos y se está actualizando el manual de usuario para reflejar los cambios recientes en la interfaz y las nuevas funciones en el front-end y back-end.

## * Reunión del 30/10/24: Avance del Proyecto "Vanner"
En esta reunión, el líder revisó los avances en cada área del proyecto, y cada equipo reportó el estado actual de sus actividades:

1. Front-end: El equipo de front-end informó que ha agregado nuevas ventanas (Activity) para visualizar los trabajos recientes y ha ajustado los colores de la interfaz. Se realizaron mejoras significativas en todas las ventanas creadas hasta el momento, logrando un avance notable en cuanto al diseño, estética e intuitividad de la interfaz. Actualmente, el front-end avanza de acuerdo a lo planeado, quedando pendiente responder a las solicitudes diarias del líder para completar el desarrollo de la aplicación en Android.

2. Back-end: El equipo de back-end implementó la funcionalidad CRUD (Crear, Leer, Actualizar y Eliminar) en la ventana de administración, desarrollando la lógica para su correcto funcionamiento. Durante el proceso, surgieron algunos problemas en las funciones de actualización y eliminación, los cuales fueron resueltos de manera efectiva en pocas horas, realizando las modificaciones necesarias para garantizar el correcto desempeño del módulo de administración.

3. QA: El equipo de QA realizó pruebas en cada commit para verificar que todo el sistema funcionara adecuadamente. Cada error encontrado fue documentado y comunicado al miembro correspondiente del equipo, lo que permitió a los equipos de back-end y front-end resolver los problemas en cuestión de horas. Gracias a esta coordinación, el proyecto "Vanner" ha mantenido un flujo de trabajo estable y sin interrupciones.

4. Documentación: El documentador ha estado al tanto de cada reunión y de los detalles específicos del avance en cada área, incluyendo al líder, back-end, front-end, QA, y el equipo de documentación. La aplicación ha mostrado tanto avances como desafíos, y aunque surgen problemas, estos se abordan en cada reunión. El proyecto "Vanner" avanza con el esfuerzo conjunto de todo el equipo y del liderazgo, manteniendo un progreso continuo y sin retrasos significativos hasta la fecha.

## * 31/10/24 y 01/11/24: Sin Reunión de Avance.
No se realizaron reuniones los días 31/10/24 y 01/11/24, ya que en esos momentos no había pendientes críticos y ambos días fueron feriados. Durante los fines de semana, el equipo avanza de forma voluntaria; no es obligatorio trabajar en estos días de descanso, pero quienes desean avanzar lo hacen para reducir la carga de trabajo durante la semana.

## Informe de Reunión del Proyecto "Vanner" - 04/11/2024

## Resumen General En la reunión de hoy.
el líder de equipo destacó la necesidad de avanzar en la implementación y ajustes de las pestañas de "ventanas" en la aplicación Android del proyecto "Vanner." Esto se realizó con el objetivo de culminar detalles pendientes y avanzar de manera integral en el desarrollo.

1. Front-end
El equipo de front-end trabajó en la creación y modificación de ventanas adicionales, y también realizó ajustes estructurales en los componentes principales, como los campos de texto y botones. Se cambiaron colores de los textos para mejorar la visualización en los campos de entrada de datos, facilitando el almacenamiento de información en la base de datos. Estas modificaciones se diseñaron para optimizar la experiencia del usuario y asegurar una presentación más intuitiva de los datos.

2. Back-end
En el back-end, se corrigieron errores y se implementó la lógica del perfil de empresas mediante un sistema CRUD (Crear, Leer, Actualizar y Borrar). Adicionalmente, el equipo está trabajando en la validación de cada ventana y sus funciones, con el fin de optimizar el flujo de trabajo y la eficiencia del sistema. Estas validaciones ayudarán a prevenir errores y asegurar la integridad de los datos a medida que se interactúa con el sistema.

3. QA (Control de Calidad)
El equipo de QA ha estado realizando pruebas constantes en el proyecto "Vanner" cada vez que se realizan actualizaciones en GitHub por parte de los equipos de front-end y back-end. Este proceso garantiza la detección temprana de errores, permitiendo al equipo resolverlos de inmediato y optimizar el avance sin retrasos. QA también ha finalizado la documentación detallada de sus pruebas, incluyendo resultados y problemas identificados en cada iteración, lo que proporciona un historial claro y preciso para el equipo.

4. Documentación
El documentador del proyecto está trabajando en el manual de usuario, pero el proceso ha sido más lento de lo esperado debido a los cambios frecuentes en la estructura y diseño del front-end, tales como ajustes en colores, botones e información visual. Cada actualización exige la verificación y adaptación de la documentación para mantener su precisión y coherencia con el producto final. A pesar de los desafíos, el documentador está esforzándose por registrar los avances en cada área (front-end, back-end y QA) y asegurar que el manual refleje fielmente el estado actual del proyecto.

## Conclusión:
El proyecto "Vanner" continúa avanzando gracias al trabajo colaborativo de todos los equipos. La implementación de cambios en las ventanas y la validación de funcionalidades son prioridades para alcanzar los objetivos planteados. El equipo de QA está contribuyendo a la estabilidad del proyecto mediante pruebas sistemáticas, mientras que el equipo de documentación trabaja para alinear el manual de usuario con las actualizaciones frecuentes.

## 05/11/24 y 07/11/24: Sin Reunión de Avance

## Resumen: 
Durante los días 5, 6 y 7 de noviembre de 2024, no se realizaron reuniones formales de avance. Aunque cada equipo (front-end, back-end, QA y documentación) trabajó en sus tareas, hubo retrasos en algunas áreas que nos impidieron subir todos los avances al repositorio de GitHub.

## Detalles:
* 05/11/24: No hubo reunión de equipo, pero los miembros avanzaron en sus tareas de forma independiente. Sin embargo, algunas tareas quedaron pendientes, por lo que no se pudo hacer el push al repositorio.
* 06/11/24: Continuamos trabajando en las tareas asignadas. Aunque se logró avanzar, aún teníamos algunos puntos pendientes, así que tampoco subimos el progreso a GitHub.
* 07/11/24: No tuvimos reunión de avance este día. Cada equipo siguió trabajando, pero el desarrollo no estaba listo para reflejarse en el repositorio debido a que ciertos detalles aún estaban en proceso.
## Conclusion: 
aunque hemos avanzado en el desarrollo, los pendientes y ciertos retrasos han impedido que actualicemos el repositorio de GitHub como estaba previsto.

## Fecha de reuniones desde el dia 11/11/24 al 15/11/24.

## Fecha de la reunión: 11/11/2024.

## Resumen de la Reunión y Objetivos Finales:
* El líder del proyecto explicó las tareas específicas para cada equipo involucrado: Front-end, Back-end, QA, y Documentación. El objetivo principal es completar todas las tareas antes del jueves a las 23:59, ya que esta será la última revisión del proyecto antes de la entrega de la versión final de la beta al cliente.

## Tareas por Área:
1. Front-end:

* Objetivo: Completar todas las ventanas de la interfaz. Aunque se estima que faltan tres ventanas, el equipo deberá enfocarse en los detalles finales, incluyendo ajustes de colores y estructura del contenido en cada ventana.
* Responsabilidad: Revisión y optimización visual de cada pantalla para garantizar una experiencia coherente y profesional.

2. Back-end:

* Objetivo: Finalizar la lógica del proyecto "Vanner". Sin embargo, el desarrollo en back-end avanzará en sincronía con el estado de las ventanas de front-end, ya que la funcionalidad del sistema depende en gran parte de la disponibilidad de estas interfaces.
* Responsabilidad: Asegurar la integración con el front-end conforme al avance para una lógica completa y funcional.

3. QA (Calidad):

* Objetivo: Realizar pruebas exhaustivas de cada actualización en el código, verificando al menos dos veces al día los avances en Git.
* Responsabilidad: Completar la documentación de errores y sus soluciones. Este proceso garantizará la estabilidad y calidad de la versión beta antes de la entrega.

4. Documentación:

* Objetivo: Finalizar todos los documentos, que incluyen:
Manual de usuario
Registro de reuniones
Documentación del código (tanto para Front-end como Back-end)
* Responsabilidad: Completar estos documentos garantizará una base sólida para el usuario final y para cualquier ajuste técnico posterior.

## Conclusión:

* El equipo trabajará intensamente esta semana para lograr la meta y presentar al cliente la versión beta de "Vanner". El cliente realizará una prueba exhaustiva de la aplicación y revisará la documentación, lo que determinará la aprobación final del proyecto.   
