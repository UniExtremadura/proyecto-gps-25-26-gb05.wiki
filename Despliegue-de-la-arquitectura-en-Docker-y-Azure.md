# Práctica 3 - Despliegue de la arquitectura en Docker y Azure

## Enlaces a la arquitectura

* El frontend está disponible en [http://undersounds.98.66.152.129.sslip.io/](http://undersounds.98.66.152.129.sslip.io/)
* El panel de administración de APISIX está disponible en [http://undersounds.apisix.98.66.152.129.sslip.io/](http://undersounds.apisix.98.66.152.129.sslip.io/)
* Kibana (para visualizar los datos de Elastic) está disponible en [https://undersounds.kibana.98.66.152.129.sslip.io/](https://undersounds.kibana.98.66.152.129.sslip.io/)

## Contenerización de los microservicios
Para desplegar la arquitectura desarrollada hemos optado por la contenerización de la misma. Para ello hemos definido un fichero *Dockerfile* por servicio, así como un fichero *Docker Compose* por servicio que define toda la infraestructura necesaria para que dicho servicio funcione con normalidad (redes internas, bases de datos...)

A continuación detallamos el proceso seguido para la contenerización de cada servicio.

### Dockerfile
#### Servicios de Usuarios, Contenidos y Compras
Como estos tres servicios están desarrollados en el mismo framework (*NestJS*), hemos definido el mismo fichero *Dockerfile* para ellos. En él definimos dos *stages*: una para compilar el servicio (**builder**) y otra para iniciarlo (**runner**). Esto ayuda a disminuir de forma significativa el tamaño de la imagen resultante.

```docker
FROM node:20-alpine AS builder

WORKDIR /app

COPY package.json ./
COPY package-lock.json ./

RUN npm ci

COPY . .

RUN npm run build
RUN npm prune --production

FROM node:20-alpine

WORKDIR /app

COPY --from=builder /app/package*.json ./
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/dist ./dist

CMD ["node", "dist/main.js"]
```

#### Servicio de Estadísticas
El servicio de estadísticas usa un fichero *Dockerfile* distinto, puesto que está desarrollado bajo el framework *FastAPI* (**Python**). Define la imagen del microservicio a partir de Python 3.11-slim, instala las dependencias de requirements.txt y copia el código del servicio, exponiendo el puerto 3300 para recibir peticiones externas.

```
FROM python:3.12-slim

# Definimos una variable de entorno por defecto para el puerto
ENV PORT=3300

WORKDIR /app

COPY requirements.txt .

# Instalamos dependencias
RUN pip install --no-cache-dir -r requirements.txt

# Copiamos el contenido de la carpeta local "app" a la carpeta "/app/app" del contenedor
COPY app ./app

# Exponemos el puerto (informativo)
EXPOSE $PORT

# Usamos la sintaxis de lista, pero llamando a un shell para que reconozca $PORT
CMD ["sh", "-c", "uvicorn app.main:app --host 0.0.0.0 --port ${PORT}"]
```

#### Servicio de Frontend
El servicio de Frontend es particular, puesto que en vez de ejecutarse como tal, se compila (React -> HTML, CSS, JS) y se ejecuta bajo un servidor *NGINX*.

```docker
FROM node:20-alpine AS build

WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .
RUN npm run build

FROM nginx:alpine

COPY nginx.conf /etc/nginx/conf.d/default.conf

COPY --from=build /app/dist /usr/share/nginx/html

CMD ["nginx", "-g", "daemon off;"]
```

### Docker Compose
Debido a la complejidad de la arquitectura, hemos decidido crear un fichero *docker-compose.yml* por cada servicio, así como uno para el **API Gateway**.

Para interconectar todos los microservicios hemos creado una **red** de Docker:

`docker network create undersounds`

Para el despliegue de cada fichero de Docker Compose hemos usado el siguiente comando:

`docker compose -p undersounds --profile prod up -d`

#### Servicio de Usuarios
Se define un servicio llamado usuarios, la imagen se contruye a partir del archivo **Dockerfile** del directorio actual.

Para gestionar el ciclo de vida, si la aplicación falla, Docker intentará levantarla de nuevo automaticamente, este contenedor no se inicializará hasta que el servicio **usuarios-postgres** haya arrancado.

Se define que **POSTGRESQL_HOST** que es el servicio recien levantado **usuarios-postgres**. Esto es gracias a que Docker utiliza un DNS interno que permite llamar a otros contenedores por su nombre de servicio.

Para el servicio de usuarios-postgres se ha usado una imagen de **postgres:17.6-alpine**. Como el anterior, cada vez que se cae, Docker lo vuelve a levantar automaticamente. Este servicio **solo** se puede comunicar con el servicio de **usuarios**.

Definimos una red interna (**usuarios**) para una comunicación segura entre el servicio **usuarios** y **usuarios-postgres** y una externa (**unsersounds**) para que el servicio **usuarios** se pueda comunicar con otros microservicios.

```docker
services:
  usuarios:
    build:
      context: .
      dockerfile: Dockerfile
    container_name: usuarios
    restart: always
    environment:
      PORT: ${PORT}

      POSTGRESQL_HOST: usuarios-postgres
      POSTGRESQL_PORT: 5432
      POSTGRESQL_USERNAME: ${POSTGRESQL_USERNAME}
      POSTGRESQL_PASSWORD: ${POSTGRESQL_PASSWORD}
      POSTGRESQL_DATABASE: ${POSTGRESQL_DATABASE}

      SUPABASE_PROJECT_URL: ${SUPABASE_PROJECT_URL}
      SUPABASE_SERVICE_ROLE_KEY: ${SUPABASE_SERVICE_ROLE_KEY}
      SERVICE_AUTH_EMAIL: ${SERVICE_AUTH_EMAIL}
      SERVICE_AUTH_PASSWORD: ${SERVICE_AUTH_PASSWORD}

      CONTENIDOS_SERVICE_BASE_URL: ${CONTENIDOS_SERVICE_BASE_URL}
      COMPRAS_SERVICE_BASE_URL: ${COMPRAS_SERVICE_BASE_URL}
      ESTADISTICAS_SERVICE_BASE_URL: ${ESTADISTICAS_SERVICE_BASE_URL}
    depends_on:
      - usuarios-postgres
    networks:
      usuarios:
      undersounds:
    profiles:
      - prod

  usuarios-postgres:
    image: postgres:17.6-alpine
    container_name: usuarios-postgres
    restart: always
    environment:
      POSTGRES_USER: ${POSTGRESQL_USERNAME}
      POSTGRES_PASSWORD: ${POSTGRESQL_PASSWORD}
      POSTGRES_DB: ${POSTGRESQL_DATABASE}
    volumes:
      - usuarios-postgres-data:/var/lib/postgresql/data
    networks:
      usuarios:

volumes:
  usuarios-postgres-data:

networks:
  usuarios:
  undersounds:
    external: true
```

#### Servicio de Contenidos
Este servicio tendrá dos archivos de docker compose aparte del de Coolify, **docker-compose.yml** y **docker-compose-apigateway.yml**.

El primero se encargará de levantar el servicio de **Contenidos** desde el archivo **Dockerfile**, la **base de datos de mongo**, el **Bucket de MinIO**, **elasticsearch**, **kibana** y una base de datos de **Redis**.

También se definen una estructura de red con dos redes, **contenidos** y **undersounds**. La primera es la red interna privada donde los servicios definidos se comunican entre ellos. La segunda es para comunicarse con el resto de servicios.

El segundo se encarga del despliegue del **apigateway**. Este archivo define la infraestructura necesaria para desplegar **Apache APISIX**, un API Gateway de alto rendimiento, junto con su base de datos de configuración y su panel de control.
APISIX no guarda su configuración en una base de datos SQL tradicional; utiliza etcd, un almacén de clave-valor distribuido. Esto se define en el servicio **etcd**. El servicio **apisix** es la "puerta de enlace" o Proxy que recibirá las peticiones de los clientes.
El último servicio, **apisix-dashboard** es la herramienta visual para gestionar APISIX sin tener que usar la API directamente (crear rutas, servicios, plugins, etc.).

Por último, se definen una estructura de red con dos redes, **apisix** y **undersounds**. La primera es la red interna privada donde los tres servicios definidos se comunican entre ellos. La segunda es para comunicarse con el resto de servicios.

**docker-compose.yml**
```
services:
  contenidos:
    build:
      context: .
      dockerfile: Dockerfile
    container_name: contenidos
    restart: always
    environment:
      PORT: ${PORT}

      SUPABASE_PROJECT_URL: ${SUPABASE_PROJECT_URL}
      SUPABASE_SERVICE_ROLE_KEY: ${SUPABASE_SERVICE_ROLE_KEY}
      SERVICE_AUTH_EMAIL: ${SERVICE_AUTH_EMAIL}
      SERVICE_AUTH_PASSWORD: ${SERVICE_AUTH_PASSWORD}

      MONGODB_HOST: ${MONGODB_HOST}

      BUCKET_ENDPOINT: http://contenidos-storage:9000
      BUCKET_REGION: ${BUCKET_REGION}
      BUCKET_ACCESS_KEY: ${BUCKET_ACCESS_KEY}
      BUCKET_SECRET_KEY: ${BUCKET_SECRET_KEY}

      USUARIOS_SERVICE_BASE_URL: ${USUARIOS_SERVICE_BASE_URL}
      COMPRAS_SERVICE_BASE_URL: ${COMPRAS_SERVICE_BASE_URL}
      ESTADISTICAS_SERVICE_BASE_URL: ${ESTADISTICAS_SERVICE_BASE_URL}

      ELASTICSEARCH_HOST: http://contenidos-elasticsearch:9200

      BULLMQ_REDIS_HOST: "contenidos-redis"
      BULLMQ_REDIS_PORT: 6379

      MAIL_APP_PASSWORD: ${MAIL_APP_PASSWORD}
      APP_BASE_URL: ${APP_BASE_URL}
    depends_on:
      - contenidos-mongodb
      - contenidos-storage
      - contenidos-redis
      - contenidos-elasticsearch
    networks:
      contenidos:
      undersounds:
    profiles:
      - prod

  contenidos-mongodb:
    image: bitnami/mongodb:latest
    container_name: contenidos-mongodb
    restart: always
    environment:
      MONGODB_ROOT_USER: ${MONGODB_USERNAME}
      MONGODB_ROOT_PASSWORD: ${MONGODB_PASSWORD}
      MONGODB_DATABASE: ${MONGODB_DATABASE}
    volumes:
      - contenidos-mongodb-data:/bitnami/mongodb
    networks:
      contenidos:

  contenidos-storage:
    # image: minio/minio:RELEASE.2025-04-22T22-12-26Z
    image: minio/minio:latest
    container_name: contenidos-storage
    restart: always
    environment:
      MINIO_ROOT_USER: ${BUCKET_ACCESS_KEY}
      MINIO_ROOT_PASSWORD: ${BUCKET_SECRET_KEY}
    volumes:
      - contenidos-storage-data:/data
    command: minio server /data --console-address ":9001"
    networks:
      contenidos:
      undersounds:

  contenidos-elasticsearch:
    image: docker.elastic.co/elasticsearch/elasticsearch:9.2.0
    container_name: contenidos-elasticsearch
    restart: always
    environment:
      discovery.type: single-node
      xpack.security.enabled: "false"
    mem_limit: 1500m
    volumes:
      - contenidos-elasticsearch-data:/usr/share/elasticsearch/data
    networks:
      contenidos:

  contenidos-kibana:
    image: docker.elastic.co/kibana/kibana:9.2.0
    container_name: contenidos-kibana
    restart: always
    environment:
      ELASTICSEARCH_HOSTS: http://contenidos-elasticsearch:9200
    depends_on:
      - contenidos-elasticsearch
    networks:
      contenidos:

  contenidos-redis:
    image: redis:latest
    container_name: contenidos-redis
    restart: always
    command: redis-server --save 20 1 --loglevel warning
    volumes:
      - contenidos-redis:/data
    networks:
      contenidos:


volumes:
  contenidos-mongodb-data:
  contenidos-storage-data:
  contenidos-elasticsearch-data:
  contenidos-redis:

networks:
  contenidos:
  undersounds:
    external: true
```

**docker-compose-apigateway.yml**
```
services:
  etcd:
    image: bitnamilegacy/etcd:latest
    container_name: etcd
    environment:
      ALLOW_NONE_AUTHENTICATION: "yes"
      ETCD_ADVERTISE_CLIENT_URLS: "http://etcd:2379"
      ETCD_LISTEN_CLIENT_URLS: "http://0.0.0.0:2379"
    networks:
      - apisix
    volumes:
      - etcd-data:/bitnami/etcd

  apisix:
    image: apache/apisix:latest
    container_name: apisix
    depends_on:
      - etcd
    restart: always
    volumes:
      - ./apisix_config.yaml:/usr/local/apisix/conf/config.yaml:ro
    ports:
      - "9080:9080"
    networks:
      - apisix
      - undersounds
    extra_hosts:
      - "host.docker.internal:host-gateway"

  apisix-dashboard:
    image: apache/apisix-dashboard:latest
    container_name: apisix-dashboard
    depends_on:
      - apisix
    restart: always
    ports:
      - "9000:9000"
    networks:
      - apisix
    volumes:
      - ./dashboard_config.yaml:/usr/local/apisix-dashboard/conf/conf.yaml:ro

volumes:
  etcd-data:

networks:
  apisix:
  undersounds:
    external: true
```

#### Servicio de Compras
El servicio compras se construye a partir de un **Dockerfile** ubicado en el mismo directorio. 

Si se presentan fallos en la aplicación, está configurado para que se reinicie automáticamente al definirse variables de entorno, incluyendo el puerto de ejecución (**PORT**), la conexión a MongoDB (**MONGODB_HOST**), credenciales de Supabase, integración con Stripe y las URLs base del resto de servicios del sistema.

La aplicación depende del servicio **compras-mongodb**, que es una instancia de MongoDB que se inicializa con credenciales y un nombre de base definidos por variables de entorno y utiliza un volumen persistente para garantizar que la información se conserve aunque los contenedores se reinicien o se vuelvan a crear.

Ambos servicios se comunican a través de una red interna llamada **compras** y el servicio de compras se conecta a la red externa **undersounds**, lo que le permite interactuar con los demás servicios del sistema.

```
services:
  compras:
    build:
      context: .
      dockerfile: Dockerfile
    restart: always
    environment:
      PORT: ${PORT}

      MONGODB_HOST: ${MONGODB_HOST}

      SUPABASE_PROJECT_URL: ${SUPABASE_PROJECT_URL}
      SUPABASE_SERVICE_ROLE_KEY: ${SUPABASE_SERVICE_ROLE_KEY}
      SERVICE_AUTH_EMAIL: ${SERVICE_AUTH_EMAIL}
      SERVICE_AUTH_PASSWORD: ${SERVICE_AUTH_PASSWORD}

      STRIPE_API_KEY: ${STRIPE_API_KEY}
      STRIPE_WEBHOOK_SECRET: ${STRIPE_WEBHOOK_SECRET}

      CONTENIDOS_SERVICE_BASE_URL: ${CONTENIDOS_SERVICE_BASE_URL}
      USUARIOS_SERVICE_BASE_URL: ${USUARIOS_SERVICE_BASE_URL}
      ESTADISTICAS_SERVICE_BASE_URL: ${ESTADISTICAS_SERVICE_BASE_URL}
      APP_BASE_URL: ${APP_BASE_URL}
    depends_on:
      - compras-mongodb
    networks:
      compras:
      undersounds:
    profiles:
      - prod

  compras-mongodb:
    image: bitnami/mongodb:latest
    container_name: compras-mongodb
    restart: always
    environment:
      MONGODB_ROOT_USER: ${MONGODB_USERNAME}
      MONGODB_ROOT_PASSWORD: ${MONGODB_PASSWORD}
      MONGODB_DATABASE: ${MONGODB_DATABASE}
    volumes:
      - compras-mongodb-data:/bitnami/mongodb
    networks:
      compras:

volumes:
  compras-mongodb-data:

networks:
  compras:
  undersounds:
    external: true
```

#### Servicio de Estadísticas
Se define un servicio llamado estadisticas, la imagen se contruye a partir del archivo **Dockerfile** en el directorio actual.

Para gestionar el ciclo de vida, si la aplicación falla, Docker intentará levantarla de nuevo automáticamente. Este contenedor no se inicializará hasta que el servicio **estadísticas-redis** haya arrancado.

La aplicación depende del servicio **estadisticas-redis**, que es una instancia de Redis que mapea los puertos y utiliza un volumen persistente para garantizar que la información se conserve aunque los contenedores se reinicien o se vuelvan a crear.

Ambos servicios se comunican a través de una red interna llamada **estadisticas** y el servicio de estadisticas se conecta a la red externa **undersounds**, lo que le permite interactuar con los demás servicios del sistema.

```
services:
  estadisticas:
    build:
      context: .
      dockerfile: Dockerfile
    container_name: estadisticas
    restart: always
    environment:
      PORT: ${PORT}

      CONTENIDOS_SERVICE_BASE_URL: ${CONTENIDOS_SERVICE_BASE_URL}
      USUARIOS_SERVICE_BASE_URL: ${USUARIOS_SERVICE_BASE_URL}
      COMPRAS_SERVICE_BASE_URL: ${COMPRAS_SERVICE_BASE_URL}
      FRONTEND_SERVICE_BASE_URL: ${FRONTEND_SERVICE_BASE_URL}
      ESTADISTICAS_SERVICE_BASE_URL: ${ESTADISTICAS_SERVICE_BASE_URL}
      
      CONTENIDOS_SERVICE_PORT: ${CONTENIDOS_SERVICE_PORT}
      USUARIOS_SERVICE_PORT: ${USUARIOS_SERVICE_PORT}
      COMPRAS_SERVICE_PORT: ${COMPRAS_SERVICE_PORT}
      ESTADISTICAS_SERVICE_PORT: ${ESTADISTICAS_SERVICE_PORT}

      SUPABASE_PROJECT_URL: ${SUPABASE_PROJECT_URL}
      SUPABASE_SERVICE_ROLE_KEY: ${SUPABASE_SERVICE_ROLE_KEY}

      ADMIN_ESTADISTICAS_CORREO: ${ADMIN_ESTADISTICAS_CORREO}
      ADMIN_ESTADISTICAS_PASSWORD: ${ADMIN_ESTADISTICAS_PASSWORD}

      APP_BASE_URL: ${APP_BASE_URL}

      REDIS_HOST: ${REDIS_HOST}
      REDIS_PORT: ${REDIS_PORT}

    depends_on:
      - estadisticas-redis
    networks:
      - estadisticas
      - undersounds
    #profiles:
      #- prod

  estadisticas-redis:
    image: redis:latest
    container_name: estadisticas-redis
    restart: always
    ports:
      - "3201:6379"
    volumes:
      - estadisticas-redis:/data
    networks:
      - estadisticas

volumes:
  estadisticas-redis:

networks:
  estadisticas:
  undersounds:
    external: true
```

#### Servicio de Frontend
Se define un servicio *Frontend* cuya imagen se construye a partir del *Docker File* en el directorio actual.

Este servicio inicializa y gestiona toda la parte visual de la página y la comunicación con el backend, por lo que no tiene un Docker Compose complejo y simplemente inicializa un servidor para almacenar el HTML.

```
services:
  frontend:
    build:
      context: .
      dockerfile: Dockerfile
    ports:
      - "8080:80"
``


## Despliegue en Azure
Para desplegar la arquitectura software, hemos obtado por usar **Coolify**, un *PaaS* de código abierto y autogestionado. Esta herramienta la desplegaremos en el *IaaS* de Microsoft Azure, concretamente usando el servicio de **Máquinas Virtuales**.

### Creación de la máquina virtual

En primer lugar, nos dirigimos la sección *Máquinas virtuales* del panel de Azure.

![](https://imgpx.com/ytGTQYz6JEG3.png)

Una vez en el panel, crearemos una nueva **máquina virtual**. Los requisitos mínimos para Coolify son:

* **2GB de RAM**.
* **2 vCPU**.
* **16GB de almacenamiento libre**.

![](https://imgpx.com/Uc275GUQ5Wmo.png)

Creamos un nuevo grupo de recursos y establecemos un nombre descriptivo a la máquina virtual.

![](https://imgpx.com/RLyel90uVpsk.png)

Establecemos el tipo de máquina en **Estándar** y para el tamaño hemos obtado por *Standard_B2als_v2*, que cumple con los requisitos mínimos de Coolify.
**IMPORTANTE:** Para poder hibernar la máquina es necesario el tipo de máquina Estándar.

![](https://imgpx.com/ojI41lBVe1RF.png)

Creamos una clave SSH para acceder a la máquina.

![](https://imgpx.com/LdEa40XsDMgX.png)

Establecemos los puertos de entrada permitidos al de SSH (22). Más adelante configuraremos los puertos necesarios para el correcto funcionamiento de Coolify.

![](https://imgpx.com/8kmSfObze8uQ.png)

Creamos un nuevo disco de 32GB de almacenamiento.

![](https://imgpx.com/Qj3mwMtWDTpJ.png)

Creamos una nueva red virtual y le asignamos una IP pública.

![](https://imgpx.com/vxVfj3nVi2VH.png)
![](https://imgpx.com/cSPxePN7xXMQ.png)

Nos dirigimos al apartado *Revisar y crear* y pulsamos en **Crear**.

![](https://imgpx.com/cn4aDMYonepk.png)

Descargamos la clave SSH para acceder a la máquina.

![](https://imgpx.com/BeAyt5QI8Lgq.png)

Esperamos a que se complete la creación de la VM.

![](https://imgpx.com/xJyNpTgtOlYd.png)

Ahora configuraremos el firewall para permitir los puertos necesarios para el correcto funcionamiento de Coolify. Para ello nos dirigimos a *Redes* -> *Configuración de red*.

![](https://imgpx.com/mWVCCiCUjyyi.png)
![](https://imgpx.com/YCCCpQkKRv1d.png)

Haciendo caso a la [documentación oficial de Coolify](https://coolify.io/docs/knowledge-base/server/firewall), los puertos a permitir son:
* 8000
* 6001
* 6002
* 22
* 80
* 443

![](https://imgpx.com/bu6ISGK0MMZj.png)

### Instalación de Coolify

Para instalar Coolify en la máquina virtual, es necesario conectarse a la misma por SSH. Para ello copiaremos la **dirección IP pública** y nos conectaremos usando la clave privada descargada anteriormente.

![](https://imgpx.com/XVoercjm8BfX.png)

Una vez conectados, ejecutaremos el script de instalación de Coolify:
```sh
curl -fsSL https://cdn.coollabs.io/coolify/install.sh | sudo bash
```

![](https://imgpx.com/jjkBoBDWmh7k.png)

Creamos un nuevo usuario dirigiéndonos al panel de administración, situado en el puerto 8000.

![](https://imgpx.com/kv91TbcEvl05.png)
![](https://imgpx.com/9czDvKz0KzMR.png)
![](https://imgpx.com/oXaWAaYTlUan.png)
![](https://imgpx.com/9ejRurOcaUrB.png)
![](https://imgpx.com/g5vYcahO7Gdr.png)

### Despliegue de los servicios
A modo de ejemplo mostramos el despliegue del **Servicio de Usuarios**. El mismo proceso aplicaría para los servicios de **Contenidos, Estadísticas, Compras y Frontend**. 

Primero de todo creamos un nuevo destino. Esto es equivalente a crear una nueva **red** de Docker.

![](https://imgpx.com/Q72XOqOWuiua.png)
![](https://imgpx.com/Shm5eozUAnjF.png)

Para ello, creamos un nuevo **Recurso** en nuestro proyecto de Coolify.

![](https://imgpx.com/m5oE148esgEw.png)
![](https://imgpx.com/aTV0MeGxfsY9.png)
![](https://imgpx.com/cStWxwhJDSQm.png)
![](https://imgpx.com/OkUT98TFZBN2.png)
![](https://imgpx.com/NqsSWkxmsNt9.png)

Si es necesario, cambiamos la rama que contiene el código a desplegar.

![](https://imgpx.com/iyosLaO0sT4R.png)

Establecemos las variables de entorno.

![](https://imgpx.com/SKmrEIAIdfEF.png)

Creamos un dominio para acceder al servicio.

![](https://imgpx.com/OB8vvuzf0Mp0.png)

**IMPORTANTE: ** El dominio **siempre** se accede desde el puerto 80 (HTTP). Si el puerto del servicio es otro (como en este caso, el 3100), debemos añadir :3100 al final.

Por último, desplegamos el servicio.

![](https://imgpx.com/2AhVc1CoMlCS.png)