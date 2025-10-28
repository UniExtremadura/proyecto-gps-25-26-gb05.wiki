# Introducción
Tras el desarrollo inicial de la planificación y la estructura de trabajo en **ProjectLibre**, se hace necesario un sistema más dinámico para la ejecución y el seguimiento en el día a día: **Jira**.

Esta sección pretende introducir la gestión que se implementará a través de Jira. Se detallará cómo los elementos definidos en ProjectLibre se traducirán en elementos gestionables dentro de Jira.

Jira nos proporciona un marco ágil para la gestión del flujo de trabajo (workflow), permitiendo:

* Visibilidad del progreso: Uso de tableros (Kanban/Scrum) para visualizar el estado actual de cada tarea, de calendarios para saber las tareas asignadas por día y cronogramas para saber el tiempo estimado de cada sprint.

* Colaboración en tiempo real: Asignación clara del personal y edición instantanea. 

* Priorización dinámica: Flexibilidad para reordenar el trabajo y adaptarnos a los requisitos cambiantes.

* Generación de informes: Estadísticas detalladas sobre el rendimiento, trabajo realizado, trabajo por realizar y velocidad del proyecto.

# Creación de un espacio en Jira

La creación de un espacio de proyecto en Jira es el primer paso para centralizar la gestión, la colaboración y el seguimiento de las tareas del equipo. En este espacio se importarán y organizarán las tareas del proyecto previamente estructuradas en el Project Libre.

Para la crear un espacio en Jira, primero debemos ir a su página web pinchando [aquí](https://www.atlassian.com/software/jira) y registrarnos en Atlassian. Una vez registrado, crearemos un nuevo proyecto de Jira y eligiremos el desarrollo del software, en nuestro caso **Scrum**. Será un proyecto gestionado por el equipo y posteriormente nos pedirán los detalles del proyecto, nosotros hemos llamado al proyecto GB05-GPS. Tras seguir estos pasos ya habremos creado un espacio en el que trabajaremos con nuestro equipo.

# Configuración del espacio creado

Una vez creado el espacio, debemos configurarlo para que podamos sacar el máximo partido a Jira. Para ello, vamos a dirigirnos a los espacios creaos y a configuración del espacio.

![Configuración del espacio en Jira](https://imgpx.com/en/BTQ3WV4EivHg.png)

Ya dentro de este apartado nos dirigiremos a funciones, dentro veremos distinas opciones para nuestro espacio de Jira. Para nuestro proyecto hemos dejado marcadas: resumen, cronograma, backlog, lista, calendario, informes, navegador de incidencias, sprints, estimación en tiempo, código y desarrollo. El resto de opciones las hemos dejado desmarcadas.

## Añadir personas a nuestro espacio

Ya que estamos dentro de la configuración del proyecto, se va a explicar a como invitar a personas a que se unan al proyecto. Para ello iremos a la sección de **Acceso** en el menú hamburguesa de la izquierda. Una vez allí, pincharemos sobre el botón azul de **Añadir personas** y pondremos el correo electrónico de la persona a la que queramos invitar.

![Añadir personas al espacio](https://imgpx.com/en/asdqvlsesv0H.png)

# Añadir actividades a Jira (Sprints, tareas, subtareas)
 
A continuación, vamos a explicar la parte más importante de Jira: la inserción de Sprints, épicas, historias de usuarios, tareas y subtareas en el apartado donde aparece el Backlog y el cronograma. Tomaremos como referencia los valores que establecimos en la aplicación ProjectLibre.

Para hacer esto, primero debemos añadir los 3 Sprints necesarios para poder añadir épicas, historias de usuario, tareas y subtareas. En la pestaña del backlog, donde está el apartado del Backlog, hacemos click en "_crear Sprint_", hasta tener 3 apartados diferentes que representan los 3 Sprints diferentes que planeamos. Modificamos su nombre, duración, fecha de inicio y la meta de los Sprint.

![Añadir Sprints](https://imgpx.com/en/kVxr3FEifulj.png)

Después, añadimos las 4 épicas que necesitamos en la pestaña del cronograma, haciendo click en "_Crear Epic_". Aquí podemos modificar los valores de dichas épicas, como sus nombres, su duración, los responsables de dicha épicas, etc.

![Añadir Épicas](https://imgpx.com/en/ThhtfJGe6OQi.png)

Por otra parte, para añadir las historias de usuario y las tareas, nos metemos en la pestaña del backlog, y hacemos click en "_Crear_" y elegimos el tipo de actividad que queremos crear. Luego, modificamos sus valores, como su nombre, su duración, los responsables de dicha actividades, etc. con el panel que aparece a la derecha de la pantalla al hacer click a las actividades. Además, aquí podemos asignar dichas tareas e historias de usuario a cada épica.

![Añadir Tareas e Historias de Usuario](https://imgpx.com/en/2Ff9oV5DUyPk.png)

Por último, para asignar subtareas a las tareas/historias de usuario (que solamente se han planificado en el primer Sprint), abrimos el panel derecho al hacer click en una actividad, y hacemos click en el apartado _subtareas_, y hacemos click en el símbolo "+". A continuación, si se hace click al nombre de las subtareas, se abre un apartado en el cual podemos modificar sus valores, como su nombre, su duración, los responsables de dicha subtarea, etc.

![Añadir Subtareas](https://imgpx.com/en/zTswH6JuT8cI.png)

# División del trabajo en Jira

Cada miembro del grupo se ha encargado de rellenar los datos necesarios en Jira de una manera u otra. A continuación se detalla que ha realizado cada miembro:

* Daniel Barrantes Pulido
> Ha introducido todos los Sprints, épicas e historias de usuario en el Backlog y en el cronograma.
* Pablo Rebanales Álvarez
> Ha introducido las subtareas del primer Sprint y ha ordenado cada historia de usuario por Sprint.
* Miguel Alejandro García
> Ha añadido descripciones a cada épica, historia de usuario y subtarea.
* Alejandro Paniagua García
> Ha añadido las personas responsables de cada subtarea, los labels de épicas, tareas y subtareas y la duración de cada subtarea.
* Iván Ruiz López
> Ha añadido las relaciones entre historias de usuario y realizado la planificación del desarrollo en el cronograma.

# Informe de Jira
Tras el duro trabajo realizado por nuestro equipo de desarrollo pasando todas las épicas, historias de usuario y subtareas del ProjectLibre a Jira. Jira nos ha devuelto un informe del flujo acumulado antes de empezar el sprint.

![Informe generado por Jira](https://imgpx.com/en/mXY1y2asq7no.png)
