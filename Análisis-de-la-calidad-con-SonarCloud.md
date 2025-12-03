

# Servicio de Compras
Análisis y corrección realizadas por: **Iván Ruiz López**.

* Proyecto de SonarCloud: [https://sonarcloud.io/project/overview?id=UniExtremadura_proyecto-gps-25-26-gb05-compras-SC](https://sonarcloud.io/project/overview?id=UniExtremadura_proyecto-gps-25-26-gb05-compras-SC).

* Fork del repositorio: [https://github.com/UniExtremadura/proyecto-gps-25-26-gb05-compras-SC](https://github.com/UniExtremadura/proyecto-gps-25-26-gb05-compras-SC).

## Análisis inicial
![](https://imgpx.com/zrGDCTM6hdNU.png)

## Incidencias resueltas

### Función asíncrona fuera del constructor
![](https://imgpx.com/zRJqP3Sg9zNL.png)
* Resuelto en la rama: `hotfix/async-operation-outside-constructor`.

Análisis tras la integración de la rama:
![](https://imgpx.com/hdjoF3hMzJqU.png)

### Marcar parámetros no reasignados como de sólo lectura
![](https://imgpx.com/L02djahJ0CVl.png)
![](https://imgpx.com/F8uzeHxvC9ZK.png)
* Resuelto en la rama: `hotfix/auth-readonly-parameters`

Análisis tras la integración de la rama:
![](https://imgpx.com/Eav4829Du1pw.png)

### Dejar de manejar una excepción lanzando otra excepción
![](https://imgpx.com/0fDIlE5k4gLb.png)

* Resuelto en la rama: `hotfix/handle-exception-or-dont-catch-it-at-all`

Análisis tras la integración de la rama:
![](https://imgpx.com/dZRUJl6CP15N.png)

### Eliminar importación no usada
Esta incidencia surgió tras la resolución de la anterior.
![](https://imgpx.com/ouZbR09uxsQR.png)

* Resuelto en la rama: `hotfix/remove-unused-import`

Análisis tras la integración de la rama:
![](https://imgpx.com/AGDXCCALcEZW.png)

### Mejora final del servicio
En la siguiente gráfica se muestra la mejora en el número de incidencias del servicio, pasando de 22 incidencias iniciales a 18 (sin contar la introducida en la rama `hotfix/handle-exception-or-dont-catch-it-at-all`).
![](https://imgpx.com/sZsCMR4WuOEs.png)

# Servicio Usuarios (Alejandro Paniagua García)

* Proyecto de SonarCloud: [https://sonarcloud.io/project/overview?id=UniExtremadura_proyecto-gps-25-26-gb05-usuarios-SC](https://sonarcloud.io/project/overview?id=UniExtremadura_proyecto-gps-25-26-gb05-usuarios-SC).

* Fork del repositorio: [https://github.com/UniExtremadura/proyecto-gps-25-26-gb05-usuarios-SC](https://github.com/UniExtremadura/proyecto-gps-25-26-gb05-usuarios-SC).

## Incidencias resueltas

### Rama: hotfix/reflector-as-readonly

* Marcar parámetros no reasignados como de sólo lectura

![](https://imgpx.com/lAxrwE4Y40r5.png)

### Rama: hotfix/remove-unused-imports

* Eliminar imports sin utilizar

![](https://imgpx.com/aLzeKc4kYlut.png)
![](https://imgpx.com/QPZLIYZOew7l.png)

### Rama: hotfix/rename-class-remove-unused-postBashDto

* Eliminar import sin utilizar

![](https://imgpx.com/Z2irjWnP0NQa.png)

* Cambiar el nombre de una clase para que se ajuste a su expresión regular

![](https://imgpx.com/FhTRms4IdUO0.png)

### Mejora final del servicio
En la siguiente gráfica se muestra la mejora en el número de incidencias del servicio de Usuarios, pasando de 28 incidencias iniciales a 23.
![](https://imgpx.com/f8KKM8nFjPFc.png)

#Servicio de Contenidos

Analisis realizado por **Daniel Barrantes Pulido**

* Proyecto de Sonar Cloud: https://sonarcloud.io/project/overview?id=Danny5249_proyecto-gps-25-26-gb05-contenidos-SCç
* Fork del repositorio: https://github.com/Danny5249/proyecto-gps-25-26-gb05-contenidos-SC

## Análisis inicial

<img width="1394" height="165" alt="Imagen de analisis inicial" src="https://github.com/user-attachments/assets/0e6dbe4c-e310-49c7-aea8-925c05f569b2" />

## Incidencias resueltas

### 

