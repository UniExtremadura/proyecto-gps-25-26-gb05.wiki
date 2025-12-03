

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

# Servicio Front-end (Miguel Alejandro García Sevilla)

* Proyecto de SonarCloud: [https://sonarcloud.io/project/overview?id=MiguelGarcia23_proyecto-gps-25-26-gb05-frontend-SC](https://sonarcloud.io/project/overview?id=MiguelGarcia23_proyecto-gps-25-26-gb05-frontend-SC).

* Fork del repositorio: [https://github.com/MiguelGarcia23/proyecto-gps-25-26-gb05-frontend-SC](https://github.com/MiguelGarcia23/proyecto-gps-25-26-gb05-frontend-SC).

## Incidencias resueltas

### Rama: `hotfix/nested-ternary-operation`

* Reemplazar operador ternario por sentencia independiente.

<img width="480" height="200" alt="numero-errores-inicial" src="https://github.com/user-attachments/assets/4395f4f9-c35b-42dd-9aa2-d217406d953f" />
<img width="1046" height="300" alt="problema" src="https://github.com/user-attachments/assets/7cc03068-ca11-4bdf-a654-beeb3b3098a8" />
<img width="480" height="200" alt="numero-errores-ej1" src="https://github.com/user-attachments/assets/2313ae78-20a6-4fa6-9a79-b26c145628b8" />

### Rama: `hotfix/use-input-button`

* Usar etiquetas <input> o <button> en lugar del rol "button".

<img width="1038" height="150" alt="problema-2" src="https://github.com/user-attachments/assets/fc5bbc5a-58e4-4e10-b137-2ce0a5ce77c7" />
<img width="480" height="200" alt="numero-errores-ej2" src="https://github.com/user-attachments/assets/8bc676cf-8320-4648-a5fb-75f0bb567af9" />

### Rama: `hotfix/number-parseint`

* Preferible usar `Number.parseInt` sobre `parseInt`.

<img width="1038" height="150" alt="problema-3" src="https://github.com/user-attachments/assets/40717892-a891-4db1-baeb-8f1b145e6842" />
<img width="480" height="200" alt="numero-errores-ej3" src="https://github.com/user-attachments/assets/4684fc40-a5b8-40cd-8579-8a1c394009fc" />

### Rama: `hotfix/anchor-button`

* `Anchor` usado como `button`.

<img width="695" height="751" alt="problema-4-completo" src="https://github.com/user-attachments/assets/0b12097d-9fde-48f9-a6a9-44df0341b4c3" />
<img width="480" height="200" alt="numero-errores-final" src="https://github.com/user-attachments/assets/ee259026-ca0d-4d61-a847-996cc60deaa6" />

### Mejora final del servicio
En la siguiente gráfica se muestra la mejora en el número de incidencias del servicio de Front-end, pasando de 524 incidencias iniciales a 508.
<img width="1000" height="450" alt="numero-problemas-iniciales" src="https://github.com/user-attachments/assets/54858ab6-b85b-45d7-8912-f3e861ed006e" />
<img width="1000" height="450" alt="numero-problemas-finales" src="https://github.com/user-attachments/assets/6c80879b-cdd7-4660-a641-34d142990e6f" />
