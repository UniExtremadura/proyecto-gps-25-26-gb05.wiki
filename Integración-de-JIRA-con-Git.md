# Informes de JIRA

# Configuración de la conexión con GitHub

Para configurar la integración de JIRA con GitHub, lo primero que hay que hacer es instalar la aplicación  ["**GitHub for Atlassian**"](https://gb05-gps.atlassian.net/jira/marketplace/discover/app/com.github.integration.production).
Esta aplicación nos permitirá crear y vincular ramas, commits, pull request y mucho más mediante Jira.

Tras instalarla, nos pidió conectarnos a la organización **UniExtremadura**, para ello hemos escrito un correo al profesor para que nos de acceso.

Una vez con el acceso a la organización, ya podemos crear ramas de nuestros microservicios desde Jira. Para cada **historia de usuario**, se creará una **nueva rama** desde **develop **con el nombre que Jira defina.

![Fase 1 Creación rama](https://imgpx.com/YSWHG9RILuvX.png)

![Fase 2 Creación rama](https://imgpx.com/rH5U3UtYo9t7.png)

Cada vez que hagamos un **commit** en una rama de una historia de usuario, será la finalización de una **subtarea**. Para que Jira lo detecte, tenemos que poner en el commit una **clave** que Jira genera para **vincular el commit con la subtarea**.

![Código de commit de Jira](https://imgpx.com/uvCuOztg6qwy.png) 