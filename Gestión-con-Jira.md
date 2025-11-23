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

## Informes Primer Sprint

Tras finalizar el primer sprint, Jira recabó la información del trabajo realizado a lo largo del sprint. Esta información se muestra en forma de distintos informes que indican el flujo de trabajo que se ha seguido, el trabajo completado, tiempo empleado... En esta sección se presentan los informes del primer sprint junto con la interpretación de los mismos.

### Informe de trabajo realizado
El **informe de trabajo realizado** tiene tres campos de estimación distintos que reflejan distintos aspectos del trabajo que se ha realizado en este sprint: **Tiempo**, **recuento de actividades** y **puntos de historia**. Estos informes presentan siempre tres variables en su gráfico: Trabajo completado, que refleja las horas empleadas en el sprint, directriz, que marca la evolución ideal que debería tener la variable del trabajo realizado, y el alcance de trabajo, que marca las actividades a realizar en el sprint.

Debido a un error en la configuración, los tiempos de completado de las **historias de usuario** realizadas no se ven reflejados de manera correcta en el sprint, pues, aunque todos los tiempos de las subtareas están registrados, estos no se han trasladado a las historias o a las épicas correspondientes, registrando un total de 0 horas de trabajo realizado o de trabajo a realizar:

<img width="1665" height="500" alt="Informe de trabajo completado: tiempo(gráfica)" src="https://github.com/user-attachments/assets/63ed038d-c213-412c-9419-d26e2d879d97" />

Lo mismo ocurre con la tabla correspondiente a la gráfica mostrada:

<img width="1629" height="500" alt="Informe de trabajo completado: tiempo(tabla)" src="https://github.com/user-attachments/assets/75a6039d-8751-4fde-a789-78f8a673032c" />

Esto mismo ocurre con los puntos de actividad, dando lugar a otra gráfica plana:

<img width="1668" height="500" alt="Informe de trabajo completado: puntos de actividad(gráfica)" src="https://github.com/user-attachments/assets/b5a8feda-248e-46b7-afd2-46a769b5b844" />

Junto a su correspondiente tabla:

<img width="1629" height="500" alt="Informe de trabajo completado: puntos de actividad(tabla)" src="https://github.com/user-attachments/assets/cc3b4e99-6615-47a6-b5d4-40d18eace669" />

Sin embargo, como el campo de estimación de Recuento de Actividades no depende del tiempo registrado, esta gráfica se muestra de forma correcta, pudiendo interpretarla. La línea roja marca el número de actividades necesarias para completar el sprint, mientras que la línea verde marca las actividades ya completadas a lo largo de la duración del sprint. La línea gris muestra una guía de cómo debería ser el crecimiento de la línea verde hasta alcanzar a la roja:

<img width="1664" height="500" alt="Informe de trabajo completado: recuento de actividades(gráfica)" src="https://github.com/user-attachments/assets/970e2125-1600-45fd-8975-36d9003457a3" />

Vemos que el incremento de la línea verde se encuentra por debajo de la línea gris en todo momento, con un crecimiento puntual frente al crecimiento lineal de esta. La diferencia de crecimientos es lógica debido a que este informe no tiene en cuenta el tiempo tardado en completar cada actividad, sino simplemente si estas han sido o no completadas, lo que imposibilita un crecimiento lineal.

Esto no significa que el crecimiento de la línea verde sea idóneo, pues tiene planos y picos dispares que reflejan periodos de trabajo más o menos óptimos. Aún así, todo el trabajo quedó completado, lo que indica un final exitoso para el sprint.

Esto también se ve reflejado en la tabla que acompaña a la gráfica anterior:

<img width="1639" height="500" alt="Informe de trabajo realizado: recuentos de actividades(tabla)" src="https://github.com/user-attachments/assets/766dcb54-0a2d-4fa5-87c9-51b860cf11b4" />

### Informe del trabajo pendiente

Este informe es opuesto al informe presentado anteriormente, sin embargo, comparte tanto los **campos de estimación** como algunas de sus variables, aunque interpretadas de formas opuestas. Esta vez, la línea roja marca las horas de trabajo restante por realizar, por lo que esta irá decreciendo conforme la línea verde del anterior informe va avanzando. La línea gris sigue marcando una estimación de cómo debe decrecer la línea roja mencionada anteriormente.

Debido al mismo error mencionado anteriormente, las gráficas para los campos de estimación del tiempo y los puntos de historia son planas y no refleja los datos reales del sprint.

<img width="1212" height="500" alt="Informe del trabajo pendiente: Tiempo (gráfica)" src="https://github.com/user-attachments/assets/3420d5ff-9dd0-4952-8c02-407b3c43649b" />

En este caso, la tabla muestra las tareas completadas durante el sprint, aunque, una vez más, no reflejan el tiempo invertido en cada una de ellas:

<img width="1226" height="350" alt="Informe del trabajo pendiente: Tiempo (gráfica)" src="https://github.com/user-attachments/assets/4765f093-fc0a-4fd8-b18e-edc8506a79aa" />

Y esto mismo ocurre con el campo de estimación de puntos de historia, tanto en su gráfica como en su tabla:

<img width="1600" height="500" alt="Informe de trabajo pendiente: Puntos de historia (gráfica)" src="https://github.com/user-attachments/assets/6161a8e6-d11e-4b82-b083-0e5c926e4f94" />

<img width="1588" height="350" alt="Informe de trabajo pendiente: Puntos de historia (tabla)" src="https://github.com/user-attachments/assets/6607fada-8e90-4fd5-803c-42be05b4d820" />

Una vez más, como el campo "Recuento de actividades" no es dependiente del tiempo registrado, sus resultados en el informe se muestran de forma correcta, correspondiendo a los del informe anterior. La gráfica desciende acorde al ascenso de la línea verde del informe de trabajo realizado.

<img width="1599" height="500" alt="Informe de trabajo pendiente: Recuento de actividades (gráfica)" src="https://github.com/user-attachments/assets/33c4438d-e195-442a-8292-7005341517f0" />

Y aunque se han terminado las tareas más allá de la fecha prevista, según muestra la tabla, ninguna tarea ha sido finalizada fuera de sprint:

<img width="1594" height="350" alt="Informe de trabajo pendiente: Recuento de actividades (tabla)" src="https://github.com/user-attachments/assets/cfd0aa68-30bd-4f7c-b14d-6942b8910a07" />

### Informe de velocidad

El informe de velocidad hace la media de las estimaciones totales completadas en los sprints correspondientes, teniendo en cuenta cuándo se inició el sprint y, en verde, las estimaciones totales al finalizarlo.

Una vez más, debido al error de registro de tiempo, la velocidad no se ha calculado de forma correcta y el informe muestra un resultado plano, con un total confirmado y completado de 0 minutos:

<img width="1583" height="500" alt="Informe de velocidad" src="https://github.com/user-attachments/assets/bca241a5-b7be-4b56-a3d2-93d5f83b0162" />

## Informes Segundo Sprint

### Informe de trabajo realizado

En el **Informe de Tiempo estimado** encontramos lo siguiente:

<img width="1656" height="500" alt="Informe de Tiempo estimado: Gráfica" src="https://github.com/user-attachments/assets/2df8b74a-688c-487e-aeae-2cc23a9b340e" />

En la gráfica vemos que el equipo no tuvo un avance uniforme cercano a la _directriz_, sino que tuvo un comienzo lento y luego tuvo un gran avance a partir de cerca de la mitad del Sprint aproximadamente.

Dicha conclusión la podemos evidenciar también la tabla que describe a la gráfica:

<img width="1701" height="500" alt="Informe de Tiempo estimado: Tabla" src="https://github.com/user-attachments/assets/0b24fa77-f48c-4653-8875-7f84d05e50d9" />

En el caso del **Informe de Puntos de historia** nos encontramos una gráfica y una tabla sin cambios pues la estimación que ha usado el equipo para el proyecto ha sido en base al tiempo, en lugar de en base a puntos de historia:

<img width="1700" height="500" alt="Informe de Puntos de historia" src="https://github.com/user-attachments/assets/38a9de5c-599c-4517-977d-f354d2d2b916" />

En el **Informe de Recuento de actividades** encontramos lo siguiente:

<img width="1701" height="500" alt="Informe de recuento de actividades" src="https://github.com/user-attachments/assets/7fee08c6-bca3-4b18-aa39-69158efa39a7" />

En la gráfica se aprecia algo similar a lo visto en el **Informe de Tiempo estimado** donde el equipo no tuvo un avance uniforme al completar actividades sino que empezó lento respecto a la _directriz_ su progreso pero cerca de la mitad del Sprint tuvo un gran avance superior al dictado por la _directriz_ en ese momento, generando líneas parecidas a las verticales.

Esto no refleja un trabajo idóneo del equipo, pero tiene sentido pues cada miembro del equipo tiene un calendario distinto y tiene solo ciertos días para enfocarse y dar un gran avance al proyecto. Al final, lo que refleja es que el equipo logra dar cierre a los sprints aunque necesite jornadas intensivas para cerrarlo. 

Esto también se ve reflejado en la tabla que acompaña a la gráfica anterior del **Informe de Recuento de actividades**:

<img width="1699" height="500" alt="Informe de recuento de actividades: Gráfica" src="https://github.com/user-attachments/assets/d8ab20e7-c236-45f5-ab65-5260564b8658" />

### Informe del trabajo pendiente

En el **Informe de Tiempo estimado**, nos encontramos con la siguiente gráfica:

<img width="1701" height="500" alt="Informe de Tiempo estimado: Gráfica" src="https://github.com/user-attachments/assets/34623e51-8327-4571-b1cb-e385a49be1a0" />

Vemos en la gráfica el comportamiento indicado en el **Informe de trabajo realizado** donde el equipo no sigue un avance uniforme en el cierre de subtareas a tiempo sino que tuvo un avance lento y luego tuvo ciertas jornadas intensivas en las que se cerraron tareas pendientes.

En el mismo informe podemos ver que durante el desarrollo del Sprint hubo un ligero cambio en dos **Historias de usuario**, pues se aumentó el tiempo de estimación de las mismas al ver al detalle lo que había que hacer en cada una:

<img width="1692" height="180" alt="Informe de tiempo estimado" src="https://github.com/user-attachments/assets/0840e70b-c9bf-4924-8ec5-2aa16dca6cd4" />

Además en el informe también podemos ver dos tablas con las **Historias de usuario** incompletas y completadas durante el Sprint evidenciando que el equipo realizó por completo el trabajo estimado para el Sprint:

<img width="1688" height="500" alt="Informe de tiempo estimado: tablas" src="https://github.com/user-attachments/assets/205163c8-8678-43ee-b55f-cdb57a608a86" />

En el caso del **Informe de Puntos de historia** nos encontramos con lo mismo que ocurrió en el **Informe de trabajo realizado** donde se muestra una gráfica sin información pues la estimación que ha usado el equipo para el proyecto ha sido en base al tiempo, en lugar de en base a puntos de historia:

<img width="1704" height="500" alt="Informe de puntos de historia" src="https://github.com/user-attachments/assets/9f6e42f6-421d-4eb2-a89a-6ec7ec9505fa" />

En el **Informe de Recuento de actividades** encontramos lo siguiente:

<img width="1703" height="500" alt="Informe de recuento de actividades" src="https://github.com/user-attachments/assets/bde9e709-43d1-40e2-876c-cbe37e1d40e3" />

La gráfica se corresponde con lo comentado para el **Informe de Tiempo estimado** donde el equipo no tuvo un avance uniforme al completar actividades sino que tuvo un inicio más lento al ideal pero cerca de la mitad del Sprint tuvo un gran avance generando líneas parecidas a las verticales.

Además en el informe también podemos ver, al igual que con el **Informe de Tiempo estimado**, dos tablas con las **Historias de usuario** incompletas y completadas durante el Sprint evidenciando que el equipo realizó por completo el trabajo estimado para el Sprint:

<img width="1701" height="500" alt="Informe de recuento de actividades: tabla" src="https://github.com/user-attachments/assets/0fd91e71-9f6c-484a-80ad-7e7e41eb4466" />

### Informe de velocidad

En el **Informe de velocidad** nos encontramos con el siguiente gráfico:

<img width="1720" height="500" alt="Informe de velocidad" src="https://github.com/user-attachments/assets/883ef44f-5517-46ab-8fe2-472832a9415f" />

En el gráfico se evidencia lo comentado en el **Informe del trabajo pendiente** donde el equipo completó todo el trabajo estimado en el inicio del Sprint pero en cuanto al tiempo, tuvo que incrementar la estimación hecha unas 2 horas y 50 minutos más debido a un par de **Historias de usuario** que al ser revisadas con detalles se ha visto que demorarían más tiempo en completarse que el estimado inicialmente.

## Informes Tercer Sprint

### Informe de trabajo realizado

En el tercer y último informe de trabajo realizado encontramos lo siguiente:

<img width="1597" height="500" alt="Informe de trabajo realizado: Tiempo (gráfica)" src="https://github.com/user-attachments/assets/32ed4779-1f5f-417d-ae31-b8b1623d310f" />

La gráfica muestra un avance muy desparejo a la directriz marcada junto a una elevada tasa de rendimiento en el último día. Esto indica la disparidad de trabajo a lo largo del sprint, mostrando que, debido a las dificultades de horarios de los miembros, el trabajo ha tenido que ser finalizado a último momento.

Esto mismo puede verse en la tabla que acompaña a la gráfica, pues muestra las fechas de completado de las tareas:

<img width="1456" height="500" alt="Informe de trabajo realizado: Tiempo (tabla)" src="https://github.com/user-attachments/assets/dfee0bc4-01c5-41e3-9840-4d8352980239" />

El **campo de estimación** de recuento de actividades muestra una gráfica muy similar a esta por los motivos ya mencionados:

<img width="1635" height="500" alt="Informe de Trabajo realizado: recuento de actividades (gráfica)" src="https://github.com/user-attachments/assets/525c9b61-9c41-43a7-8631-77bbf61d3764" />

Y lo mismo con su correspondiente tabla:

<img width="1590" height="500" alt="Informe de trabajo realizado: Recuento de actividades (tabla)" src="https://github.com/user-attachments/assets/78e2bdc9-5bc1-45ed-bc1c-334030401ce7" />

El campo de estimación **puntos de historia** no ha sido relevante para la elaboración de este informe, por lo que no se ha añadido a este documento.


### Informe de Trabajo pendiente.

El **informe de trabajo pendiente**, como ya se ha mencionado anteriormente, es opuesto al informe de trabajo pendiente. 

Es por ello que la gráfica que muestra este informe es muy similar a la del anterior, solo que es decreciente:

<img width="1621" height="500" alt="Informe de trabajo pendiente: Tiempo (gráfica)" src="https://github.com/user-attachments/assets/3effdf38-1a15-493d-b2be-38557ec90698" />

Y la tabla refleja acordemente esta información:

<img width="1623" height="500" alt="Informe de trabajo pendiente: Tiempo (tabla)" src="https://github.com/user-attachments/assets/54acca7f-ea92-4c16-8010-0c3afc69b02e" />

El campo **recuento de actividades** concuerda con todo lo mencionado anteriormente:

<img width="1634" height="500" alt="Informe de trabajo pendiente: Recuento de Actividades (gráfica)" src="https://github.com/user-attachments/assets/abbaf95e-3f6c-4520-8155-7ae3e20ba96a" />

<img width="1633" height="500" alt="Informe de trabajo pendiente: Recuento de Actividades (tabla)" src="https://github.com/user-attachments/assets/395c2a87-a2b6-466e-961e-6a7dd1f670e9" />

Una vez más, la información mostrada por el campo **puntos de historia** no es relevante para este informe y no se ha incluido

### Informe de velocidad

El informe de velocidad de este sprint muestra lo siguiente:

<img width="1634" height="500" alt="Informe de velocidad" src="https://github.com/user-attachments/assets/ac353e3c-952f-4202-b1d6-41b37a9df1ed" />

Al contrario que el sprint anterior, el equipo ha logrado cumplir todos los objetivos sin necesidad de tener que ampliar la duración del sprint, indicando así un aumento de rendimiento y eficiencia de trabajo.

# Conclusiones

A lo largo de los tres sprints, los informes de Jira han proporcionado una visión clara del rendimiento del equipo, lo que nos ha ayudado a ir mejorando ese aspecto de la organización del proyecto a desarrollar. Aún con el error del registro de tiempo del primer sprint, Jira ha demostrado ser una herramienta muy útil para gestión de proyectos software, especialmente gracias a su integración con control de versiones (GitHub). Además, usar el flujo de trabajo GitFlow también nos ha ayudado a seguir una metodología clara a la hora de integrar las funcionalidades correspondientes a las historias de usuario.

