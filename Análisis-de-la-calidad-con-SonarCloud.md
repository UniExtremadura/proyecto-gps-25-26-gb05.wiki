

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