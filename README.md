# AA1 - Cloud y DevOps

**Alumno:** Daniel Azcárate Santafé

**Curso:** 2.º DAM - 2026/2027

**Repositorio:** [GitHub](https://github.com/azca99/aa1-odoo-aws-3capas)

## Fase 1. Análisis, diseño y documentación


### 1.1. Análisis de arquitecturas

#### Arquitectura monolítica

Este diseño es el más simple de los tres. Su principal característica es que agrupa todos sus elementos: aplicación + web, base de datos y otros almacenamientos en una misma capa. Es decir, todo dentro de una misma instancia EC2 y una misma subred pública, con todos los riesgos que ello conlleva.

#### Arquitectura de dos capas

Este diseño añade una segunda capa a la estructura. De este modo, separa el aplicativo, capa pública (o de presentación), de la base de datos, capa privada (o de base de datos). La principal ventaja es que mejora la seguridad de los datos frente a los posibles ataques de ciberdelincuentes.

#### Arquitectura de tres capas

Este diseño implementa una tercera capa, quedando de la siguiente manera: una capa pública (de presentación), donde se configura el acceso al resto de capas; una nueva capa privada, donde se aloja el aplicativo, quedando más protegido; y la capa privada de base de datos, similar a la de la arquitectura de dos capas.

#### Comparación de arquitecturas

Las ventajas de la arquitectura de tres capas frente a la monolítica y la de dos capas están muy relacionadas con la seguridad. A medida que añadimos capas, alejamos nuestros datos y aplicativos del alcance de ciberdelincuentes. Con esta arquitectura, reducimos considerablemente la superficie de ataque. Respecto a la dependencia, en la arquitectura monolítica, todo, tanto aplicación como base de datos, depende de una misma instancia EC2, así que si esta falla o es eliminada, todo se podrá ver afectado. Además, la redundancia y el escalado son más fácilmente implementables en arquitecturas de dos y tres capas.

Sin embargo, la desventaja más obvia es que mantener esta arquitectura en AWS supone un gasto mayor que cualquiera de las otras dos. Además, resulta algo más complejo su mantenimiento ya que introducimos más recursos de AWS. Por ello, la arquitectura monolítica presenta sus principales ventajas en su menor coste y mayor sencillez de configuración y mantenimiento.


### 1.2. Componentes de la infraestructura

#### VPC (Virtual Private Cloud)

Red virtual aislada dentro de AWS en la que alojaremos todos los recursos de nuestra infraestructura. En nuestro caso, tendrá un rango de direcciones IP de 10.100.0.0/16.

#### Zonas de disponibilidad (AZ)

Ubicaciones independientes dentro de una misma región de AWS. Distribuir los recursos entre diferentes zonas permite reducir el riesgo de caída del servicio.

#### Subredes públicas

Divisiones de la VPC que disponen de una ruta hacia Internet a través del Internet Gateway. En ellas se alojarán el ALB, el NAT Gateway y el Bastion Host.

#### Subredes privadas de aplicación

Subredes en las que se alojarán las instancias EC2 que ejecutan Odoo. No son accesibles directamente desde Internet, pero pueden establecer conexiones hacia el exterior mediante el NAT Gateway.

#### Subredes de datos

Subredes privadas destinadas al alojamiento de la base de datos. No disponen de una ruta hacia Internet.

#### Internet Gateway (IGW)

Componente que permite la comunicación entre la VPC e Internet.

#### NAT Gateway

Permite que las instancias de las subredes privadas de aplicación puedan conectarse a Internet sin permitir que desde Internet se inicien conexiones directamente hacia ellas.

#### Bastion Host

Instancia EC2 situada en una subred pública que actúa como intermediaria para acceder mediante SSH a las instancias privadas.

#### Application Load Balancer (ALB)

Balanceador de carga que recibe las peticiones HTTP de los usuarios y las distribuye entre las instancias disponibles de la aplicación que se encuentran operativas.

#### Target Group

Agrupación de los destinos a los que el balanceador puede dirigir las peticiones. Permite comprobar periódicamente el estado de las instancias mediante un health check.

#### Launch Template

Plantilla que contiene la configuración necesaria para crear nuevas instancias EC2, como el sistema operativo, el tipo de instancia, los grupos de seguridad y el script de inicialización.

#### Auto Scaling Group (ASG)

Servicio que permite gestionar automáticamente el número de instancias EC2 en función de la demanda, dentro de unos límites establecidos. También permite sustituir las instancias que dejan de funcionar.

#### EC2 con Docker

Servidores virtuales en los que instalaremos Ubuntu y Docker para ejecutar Odoo 19 mediante contenedores.

#### Amazon EFS (Elastic File System)

Sistema de almacenamiento de archivos compartido entre las diferentes instancias EC2. Permite que todas ellas tengan acceso a los mismos archivos adjuntos y sesiones de Odoo.

#### Amazon RDS for PostgreSQL (Multi-AZ)

Servicio de bases de datos gestionado por AWS. En nuestro caso, utilizaremos PostgreSQL con una instancia principal y otra de respaldo en una zona de disponibilidad diferente. Si falla la principal, AWS realiza automáticamente la conmutación a la instancia de respaldo.

#### Security Groups (SG)

Cortafuegos virtuales que permiten controlar el tráfico entrante y saliente de los recursos asociados a ellos mediante reglas de seguridad.


### 1.3. Diagrama de arquitectura

![Arquitectura de tres capas en AWS](diagrama/arquitectura.drawio.png)


### 1.4. Plan de direccionamiento

La VPC tendrá un CIDR de 10.100.0.0/16 y estará dividida
en seis subredes, repartidas entre dos zonas de disponibilidad.

| Subred | CIDR | AZ | Tipo | Ruta por defecto | Recursos |
|---|---|---|---|---|---|
| odoo-public-a | 10.100.1.0/24 | A | Pública | IGW | ALB, NAT, Bastion |
| odoo-public-b | 10.100.2.0/24 | B | Pública | IGW | ALB |
| odoo-app-a | 10.100.3.0/24 | A | Privada | NAT Gateway | EC2, montaje EFS |
| odoo-app-b | 10.100.4.0/24 | B | Privada | NAT Gateway | EC2, montaje EFS |
| odoo-data-a | 10.100.5.0/24 | A | Privada | Sin salida a Internet | RDS Primary |
| odoo-data-b | 10.100.6.0/24 | B | Privada | Sin salida a Internet | RDS Standby |

#### Tablas de rutas

| Tipo de subred | Destino | Target |
|---|---|---|
| odoo-public | 10.100.0.0/16 | local |
| odoo-public | 0.0.0.0/0 | odoo-igw |
| odoo-app | 10.100.0.0/16 | local |
| odoo-app | 0.0.0.0/0 | odoo-nat |
| odoo-data | 10.100.0.0/16 | local |


### 1.5. Grupos de seguridad

| Grupo de seguridad | Recurso asociado | Entrada permitida | Origen | Justificación |
|---|---|---|---|---|
| SG-ALB | odoo-alb | HTTP 80 | 0.0.0.0/0 | Permitir el acceso de los usuarios desde Internet. |
| SG-Bastion | odoo-bastion | SSH 22 | Mi IP pública | Restringir el acceso administrativo a nuestra IP. |
| SG-EC2 | odoo-server | HTTP 80 | SG-ALB | Permitir el acceso a Odoo únicamente desde el balanceador. |
| SG-EC2 | odoo-server | SSH 22 | SG-Bastion | Permitir la administración de las instancias privadas. |
| SG-EFS | odoo-efs | NFS 2049 | SG-EC2 | Permitir el acceso al almacenamiento compartido. |
| SG-Postgres | odoo-rds | PostgreSQL 5432 | SG-EC2 | Permitir que las instancias Odoo accedan a la base de datos. |


### 1.6. Persistencia de datos

En nuestra arquitectura, el Auto Scaling Group puede crear y eliminar instancias EC2 en función de la demanda. Si los datos
de Odoo se almacenaran dentro del contenedor o en el disco de la instancia, podrían perderse al eliminar estos recursos.

Además, al disponer de varias instancias de Odoo, necesitamos que todas ellas tengan acceso a la misma información.

Por este motivo, utilizaremos Amazon RDS para almacenar la base de datos PostgreSQL y Amazon EFS para almacenar los
archivos adjuntos y las sesiones de los usuarios.

De esta manera, el almacenamiento es independiente de las instancias EC2, permitiendo su creación, eliminación o
sustitución sin perder los datos de la aplicación.


### 1.7. Estimación de costes

Para realizar la estimación de costes hemos utilizado AWS Pricing
Calculator, seleccionando la región de Norte de Virginia y un
funcionamiento continuo de los recursos.

- Coste mensual estimado: 170,96 USD.
- Coste anual estimado: 2.051,52 USD.

![Estimación de costes AWS](estimacion_costes/estimacion-costes.png)

[Consultar el presupuesto completo en PDF](https://github.com/azca99/aa1-odoo-aws-3capas/blob/main/estimacion_costes/estimacion-costes.pdf)


## Fase 2. Capa de red y seguridad


### 2.1. Creación de la VPC

Se crea la VPC `odoo-vpc` con el bloque CIDR `10.100.0.0/16`, habilitando la resolución de DNS
y los nombres de host DNS para permitir, posteriormente, el acceso a EFS mediante su nombre DNS.

![Configuración de la VPC](evidencias/fase2/F2_01_vpc.png)


### 2.2. Creación de las subredes

Se crean las seis subredes siguiendo el plan de direccionamiento definido en la fase 1, distribuyendo
una subred de cada capa en cada zona de disponibilidad.

![Listado de subredes](evidencias/fase2/F2_02_subredes.png)

Se habilita la asignación automática de direcciones IPv4 públicas únicamente en las dos subredes públicas,
manteniendo deshabilitada esta opción en las subredes de aplicación y de datos.

![Configuración pública A](evidencias/fase2/F2_02_publica_a.png)

![Configuración pública B](evidencias/fase2/F2_02_publica_b.png)


### 2.3. Creación del Internet Gateway

Se crea el Internet Gateway `odoo-igw` y se asocia a la VPC `odoo-vpc`, permitiendo la comunicación
con Internet mediante las correspondientes rutas.

![Internet Gateway](evidencias/fase2/F2_03_internet_gateway.png)


### 2.4. Creación del NAT Gateway

Se crea el NAT Gateway `odoo-nat` en la subred `odoo-public-a`, asociándole una dirección IP elástica
para permitir la salida a Internet de las instancias situadas en las subredes de aplicación.

![NAT Gateway](evidencias/fase2/F2_04_nat.png)


### 2.5. Configuración de las tablas de enrutamiento

Se configuran tres tablas de enrutamiento, una para cada capa de la arquitectura, asociando a cada una las dos subredes correspondientes.

#### Tabla de enrutamiento pública

Se añade una ruta con destino `0.0.0.0/0` hacia el Internet Gateway, permitiendo la comunicación con Internet de los recursos públicos que dispongan de una IP pública.

![Rutas públicas](evidencias/fase2/F2_05_public_rutas.png)

![Asociaciones públicas](evidencias/fase2/F2_05_public_asociaciones.png)

#### Tabla de enrutamiento de aplicación

Se añade una ruta con destino `0.0.0.0/0` hacia el NAT Gateway, permitiendo la salida a Internet de las instancias privadas sin necesidad de disponer de una IP pública.

![Rutas de aplicación](evidencias/fase2/F2_05_app_rutas.png)

![Asociaciones de aplicación](evidencias/fase2/F2_05_app_asociaciones.png)

#### Tabla de enrutamiento de datos

Se reutiliza la tabla de enrutamiento principal de la VPC, renombrándola como `odoo-rt-data` y manteniendo únicamente la ruta local, sin acceso directo a Internet.

![Rutas de datos](evidencias/fase2/F2_05_data_rutas.png)

![Asociaciones de datos](evidencias/fase2/F2_05_data_asociaciones.png)


### 2.6. Creación de los grupos de seguridad

Se crean los cinco grupos de seguridad definidos en la fase 1, estableciendo las reglas de entrada necesarias para controlar la comunicación entre los distintos recursos de la infraestructura.

#### SG-ALB

Se permite el acceso HTTP desde cualquier dirección IPv4 a través del puerto 80, ya que el balanceador es el punto de entrada público de la aplicación.

![SG-ALB](evidencias/fase2/F2_06_sg_alb.png)

#### SG-Bastion

Se permite el acceso SSH a través del puerto 22, restringiendo las conexiones entrantes a la dirección IP pública del administrador.

![SG-Bastion](evidencias/fase2/F2_06_sg_bastion.png)

#### SG-EC2

Se permite el tráfico HTTP procedente del balanceador y el acceso SSH desde el Bastion Host, utilizando sus respectivos grupos de seguridad como origen.

![SG-EC2](evidencias/fase2/F2_06_sg_ec2.png)

#### SG-EFS

Se permite el acceso al almacenamiento compartido mediante el protocolo NFS, a través del puerto 2049, exclusivamente desde las instancias asociadas al SG-EC2.

![SG-EFS](evidencias/fase2/F2_06_sg_efs.png)

#### SG-Postgres

Se permite el acceso a la base de datos PostgreSQL a través del puerto 5432, exclusivamente desde las instancias asociadas al SG-EC2.

![SG-Postgres](evidencias/fase2/F2_06_sg_postgres.png)

En los cinco grupos se mantienen las reglas de salida predeterminadas, permitiendo todo el tráfico saliente.


### 2.7. Despliegue del Bastion Host

Se crea una instancia EC2 denominada `odoo-bastion`, utilizando Amazon Linux 2023 y una instancia de tipo `t3.micro`, ubicada en la subred `odoo-public-a` y asociada al grupo de seguridad SG-Bastion.

![Configuración del Bastion Host](evidencias/fase2/F2_07_bastion_1.png)

![Detalles del Bastion Host](evidencias/fase2/F2_07_bastion_2.png)

![Configuración adicional del Bastion Host](evidencias/fase2/F2_07_bastion_3.png)

Se comprueba el acceso remoto mediante SSH, utilizando la dirección IP pública de la instancia y la clave privada proporcionada por el laboratorio de AWS Academy.

![Conexión SSH](evidencias/fase2/F2_07_ssh.png)


### 2.8. Resultado final de la infraestructura de red

Una vez completada la configuración de la capa de red y seguridad, se obtiene el mapa de recursos de la VPC, donde se observa la distribución de las subredes, las tablas de enrutamiento y las puertas de enlace.

![Mapa de recursos de la VPC](evidencias/fase2/F2_07_mapa_vpc.png)


## Fase 3. Capa de datos y primera instancia de Odoo


### 3.1. Creación del DB Subnet Group

Se crea el grupo de subredes `odoo-db-subnet-group`, incluyendo las dos subredes privadas de la capa de datos (`odoo-data-a` y `odoo-data-b`), ubicadas en distintas zonas de disponibilidad.

Este grupo permitirá desplegar la base de datos RDS en una configuración Multi-AZ, manteniéndola aislada del acceso directo desde Internet.

![DB Subnet Group](evidencias/fase3/F3_01_db_subnet_group.png)


### 3.2. Despliegue de Amazon RDS PostgreSQL

Se crea la instancia de base de datos `odoo-rds` mediante Amazon RDS for PostgreSQL, utilizando una configuración Multi-AZ y la clase de instancia `db.t3.micro`.

![Configuración de RDS](evidencias/fase3/F3_02_rds_configuracion.png)

Se utiliza el grupo de subredes creado anteriormente y se asocia el grupo de seguridad SG-Postgres, permitiendo únicamente las conexiones procedentes de las instancias de aplicación. Se deshabilita el acceso público a la base de datos.

La instancia principal se ha desplegado en la zona de disponibilidad us-east-1b, en lugar de us-east-1a como se planteó inicialmente. Esta diferencia no afecta al diseño Multi-AZ, ya que lo relevante es que ambas instancias se encuentren en distintas zonas de disponibilidad.

Por motivos de seguridad, se oculta el endpoint de RDS en las evidencias publicadas en GitHub, evitando exponer información innecesaria sobre la infraestructura.

![Conectividad de RDS](evidencias/fase3/F3_02_rds_conectividad.png)


### 3.3. Creación del sistema de archivos Amazon EFS

Se crea el sistema de archivos `odoo-efs` con una configuración regional, permitiendo que los archivos compartidos de Odoo estén disponibles desde distintas zonas de disponibilidad.

![Configuración de EFS](evidencias/fase3/F3_03_efs_configuracion.png)

Se establecen dos puntos de montaje, uno en cada subred privada de aplicación (`odoo-app-a` y `odoo-app-b`), asociados al grupo de seguridad SG-EFS, que únicamente permite conexiones NFS desde las instancias de aplicación.

![Configuración de red de EFS](evidencias/fase3/F3_03_efs_red.png)

Se deshabilitan las copias de seguridad automáticas para reducir los costes del laboratorio y se guarda el nombre DNS del sistema de archivos para su posterior montaje en las instancias EC2.


### 3.4. Despliegue de la primera instancia de Odoo

Se crea una instancia EC2 de tipo `t3.small` en la subred privada `odoo-app-a`, sin dirección IP pública y asociada al grupo de seguridad SG-EC2.

![Configuración de EC2](evidencias/fase3/F3_04_ec2_configuracion.png)

![Configuración de red](evidencias/fase3/F3_04_ec2_red.png)


Se adapta el script `odoo_ec2_01_inicializar.sh` proporcionado por el profesor, introduciendo los datos de conexión a RDS y EFS. El script se incorpora como User Data para automatizar la instalación de Docker, el montaje de EFS y la inicialización de Odoo 19.

En esta primera instancia se utiliza Ubuntu 26.04 LTS en lugar de Ubuntu 24.04 LTS. Se comprueba que la instalación funciona correctamente. Las instancias definitivas del Auto Scaling Group utilizarán Ubuntu 24.04 LTS, tal y como establece el enunciado.

El script modificado no se incorpora al repositorio debido a que contiene credenciales de acceso a la base de datos.


### 3.5. Comprobaciones de funcionamiento

Se accede mediante SSH a la primera instancia privada de Odoo, utilizando el Bastion Host como intermediario desde Git Bash (mi IP), sin modificar las reglas de seguridad establecidas en la fase 2.

Se comprueba que cloud-init ha finalizado sin errores, que el script de inicialización se ha ejecutado correctamente y que el contenedor de Odoo 19 se encuentra en funcionamiento.

![Inicialización de Odoo y contenedor Docker](evidencias/fase3/F3_05_cloud_init.png)

Se revisan los registros del contenedor para comprobar el funcionamiento de la aplicación.

![Registros de Docker](evidencias/fase3/F3_05_docker_logs.png)

Se verifica que el sistema de archivos EFS está correctamente montado y que contiene los directorios de almacenamiento de Odoo y el fichero `.odoo-init-ready`, que indica que la inicialización ha finalizado.

![Montaje de EFS](evidencias/fase3/F3_05_efs.png)

Se realiza una petición HTTP desde la propia instancia, obteniendo una respuesta con código 200.

![Comprobación HTTP](evidencias/fase3/F3_05_http.png)

Finalmente, se accede a la interfaz web de Odoo desde el navegador mediante un túnel SSH a través del Bastion Host. De esta manera, se comprueba el funcionamiento de la aplicación sin exponer la instancia privada a Internet y antes de configurar el Application Load Balancer.

![Acceso web a Odoo](evidencias/fase3/F3_05_odoo_web.png)


## Fase 4. Presentación, Auto Scaling y pruebas

### 4.1. Creación del Launch Template

Se crea la plantilla de lanzamiento `odoo-lt`, utilizando Ubuntu Server 24.04 LTS, instancias de tipo `t3.small` y el grupo de seguridad SG-EC2, sin asignación de IP pública.

![Configuración del Launch Template](evidencias/fase4/F4_01_launch_template.png)

Se utiliza el script `odoo_ec2_02_y_siguientes.sh` como User Data, permitiendo arrancar nuevas instancias de Odoo que reutilicen la base de datos RDS y el almacenamiento EFS sin volver a inicializarlos.


### 4.2. Creación del Target Group

Se crea el Target Group `odoo-tg` de tipo instancia, utilizando el protocolo HTTP a través del puerto 80 dentro de la VPC `odoo-vpc`.

![Configuración del Target Group](evidencias/fase4/F4_02_target_group.png)

Se configura el health check sobre la ruta `/web/login`, considerando válidos los códigos de respuesta HTTP comprendidos entre 200 y 399.

![Configuración del health check](evidencias/fase4/F4_02_health_check.png)
![Configuración del health check](evidencias/fase4/F4_02_health_check_2.png)

No se registran instancias manualmente, ya que el Auto Scaling Group se encargará de registrarlas automáticamente.


### 4.3. Creación del Application Load Balancer

Se crea el Application Load Balancer `odoo-alb`, accesible desde Internet y distribuido entre las dos subredes públicas de la VPC, asociándolo al grupo de seguridad SG-ALB.

![Configuración del ALB](evidencias/fase4/F4_03_alb.png)

Se configura un listener HTTP en el puerto 80 que redirige las peticiones recibidas hacia el Target Group `odoo-tg`.

![Configuración del listener](evidencias/fase4/F4_03_listener.png)


### 4.4. Creación del Auto Scaling Group

Se crea el Auto Scaling Group `odoo-asg` a partir del Launch Template `odoo-lt`, distribuyendo las instancias entre las dos subredes privadas de aplicación.

Se establece una capacidad mínima de 2 instancias, una capacidad deseada de 2 y una capacidad máxima de 4.

![Configuración del ASG](evidencias/fase4/F4_04_asg.png)

Se configura la política de escalado `odoo-cpu-50`, cuyo objetivo es mantener la utilización media de CPU en un 50 %, aumentando o reduciendo el número de instancias según la demanda.

![Política de escalado](evidencias/fase4/F4_04_politica.png)

Se comprueba mediante el historial de actividad que las instancias EC2 se han creado automáticamente.

![Historial de actividad](evidencias/fase4/F4_04_actividad.png)

Finalmente, se verifica que ambas instancias se encuentran registradas automáticamente en el Target Group `odoo-tg` y que su estado es Healthy.

![Estado de las instancias](evidencias/fase4/F4_04_targets.png)


### 4.5. Acceso público a Odoo y eliminación de la instancia inicial

Se accede a Odoo desde el navegador mediante el nombre DNS del Application Load Balancer, sin necesidad de utilizar el Bastion Host.

![Acceso público a Odoo](evidencias/fase4/F4_05_inicio_sesion_odoo.png)

Por motivos de seguridad, se modifica la contraseña predeterminada del usuario administrador.

![Cambio de contraseña](evidencias/fase4/F4_05_cambiar_password.png)

Tras comprobar el funcionamiento de las instancias creadas por el Auto Scaling Group, se elimina la primera instancia de Odoo, cuya finalidad era inicializar la aplicación durante la fase 3.

![Eliminación de la instancia inicial](evidencias/fase4/F4_05_terminate_odoo_server.png)

Los datos se mantienen en RDS y EFS, por lo que la eliminación de esta instancia no afecta al funcionamiento de Odoo.


### 4.6. Pruebas de persistencia y autorreparación

#### Persistencia de datos

Se instala la aplicación Facturación de Odoo, se crea una factura de prueba y se incorpora el archivo adjunto proporcionado por el profesor. Tras recargar la página varias veces, se comprueba que tanto la sesión como la factura se mantienen.

![Factura creada en Odoo](evidencias/fase4/F4_06_persistencia.png)

#### Autorreparación

Se elimina manualmente una de las instancias EC2 gestionadas por el Auto Scaling Group para simular un fallo en la capa de aplicación.

![Eliminación de una instancia](evidencias/fase4/F4_06_terminar_una_instancia.png)

Se comprueba que Odoo continúa funcionando a través de la instancia restante y que la factura sigue disponible.

![Odoo continúa funcionando](evidencias/fase4/F4_06_sigue_funcionando.png)

El ASG detecta la pérdida de una instancia y crea automáticamente otra para recuperar la capacidad deseada.

![Creación automática de una instancia](evidencias/fase4/F4_06_asg_crea_instancia.png)

La nueva instancia pasa a estado Healthy en el Target Group, recuperando la disponibilidad de la aplicación en ambas zonas.

![Recuperación del Target Group](evidencias/fase4/F4_06_recuperacion_targets.png)

Se comprueba también que el archivo adjunto continúa disponible, demostrando la persistencia de los datos almacenados en RDS y EFS.

![Persistencia del archivo adjunto](evidencias/fase4/F4_06_adjunto.png)


### 4.7. Prueba de escalabilidad

Se aumenta manualmente la capacidad deseada del Auto Scaling Group de 2 a 3 instancias.

![Modificación de la capacidad deseada](evidencias/fase4/F4_07_modificar_instancias_3.png)

El ASG crea una tercera instancia en la zona de disponibilidad us-east-1a, alcanzando un total de tres instancias operativas.

![Escalado a tres instancias](evidencias/fase4/F4_07_3_instancias.png)

Posteriormente, se restablece la capacidad deseada a 2. El ASG elimina una de las instancias de la zona que dispone de dos servidores, manteniendo una instancia en cada zona de disponibilidad.

![Reducción de la capacidad](evidencias/fase4/F4_07_2_instancias.png)


### 4.8. Prueba de failover de RDS

Se realiza un reinicio de la base de datos RDS activando la opción Reboot with failover, simulando un fallo de la instancia principal.

![Reinicio de RDS](evidencias/fase4/F4_08_failover_reboot.png)

En el historial de eventos se comprueba que el proceso de failover comienza a las 09:33 y finaliza a las 09:34, con un tiempo de recuperación aproximado de un minuto.

![Historial de eventos del failover](evidencias/fase4/F4_08_failover_eventos.png)

La base de datos recupera el estado Available. Posteriormente, se verifica que la instancia principal ha pasado de la zona us-east-1b a us-east-1a.

![Recuperación de RDS](evidencias/fase4/F4_08_failover_fin.png)

Se comprueba que Odoo vuelve a funcionar sin necesidad de modificar su configuración y que la factura sigue disponible.

![Funcionamiento de Odoo tras el failover](evidencias/fase4/F4_08_failover_odoo.png)


### 4.9. Prueba de aislamiento de las capas privadas

Se comprueba que las instancias EC2 de Odoo no disponen de acceso público directo y se encuentran distribuidas entre las dos zonas de disponibilidad.

![Aislamiento de las instancias EC2](evidencias/fase4/F4_09_aislamiento_ec2.png)

Se verifica que la base de datos RDS tampoco es accesible públicamente.

![Aislamiento de RDS](evidencias/fase4/F4_09_aislamiento_rds.png)

Finalmente, se realiza una petición HTTP desde el ordenador local hacia la IP privada de una instancia EC2, obteniendo un error por tiempo de espera agotado.

![Intento de acceso directo](evidencias/fase4/F4_09_aislamiento_acceso.png)

De esta manera, se comprueba que los usuarios deben acceder a Odoo a través del Application Load Balancer.


### 4.10. Conclusión

Las pruebas realizadas permiten comprobar el funcionamiento de la arquitectura de tres capas desplegada en AWS, demostrando la persistencia de los datos, la autorreparación de las instancias, la escalabilidad, la recuperación de la base de datos ante fallos y el aislamiento de las capas privadas.