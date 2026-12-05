# AA1 - Cloud y DevOps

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

## Fase 2. Capa de red y seguridad

## Fase 3. Capa de datos y primera instancia de Odoo

## Fase 4. Presentación, Auto Scaling y pruebas