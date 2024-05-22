## Versión 2024.05.15

### Descripción
la presente versión contiene los siguientes ajustes en la versión del producto SCAP3kDMS (Conector push)

* se actualizan las referencias de varios campos en las clases entidades en el conector para las tablas tempresasnomina y talgoritmojor lo cual generaba error al importar usuarios desde la base del SCAP3k al conector

* se actualiza la tabla de usuarios ya que generaba errores cuando se tenian imagenes de usuarios con resolucion superior a 300x300 pixeles

* cuando se marca como enviado el comando al reloj se deja en blanco el campo msg de la tabla tmsg_reloj ya que al dejar el comando explicito enviado al reloj la base de datos empezaba a crecer de forma desproporcional generando lentitud en el aplicativo

* se cambio contexto de depliegue de la aplicacion de http://localhost:8080/ a http://localhost:8080/iclock

## Versión 2024.01.19

### Descripción
la presente versión contiene los siguientes ajustes en la versión del producto SCAP3kDMS (Conector push)

* Se detectan nuevos campos en el layout de las BIOPHOTO descargadas de los nuevos relojes ZKTeco, se agrega logica para considerar dichos campos y poder procesar esta información sin que genere excepciones en el proceso

![image](https://github.com/ayatecnologias/SCAP3kDoc/assets/50025240/617e4ff8-f288-47b4-a544-2f0a8bb111ac)


* se agrega logica al botón de "Importar Usuarios SCAP3k" en el conector Push, para que al momento de importar usuarios desde la base del SCAP3k valide si existen cambios sobre usuarios ya existentes en el conector y genere actualización de los mismo.

![image](https://github.com/ayatecnologias/SCAP3kDoc/assets/50025240/1d690b9d-9490-4b4a-a707-ed481020e693)

## Versión 2023.12.11

### Descripción
la presente versión contiene los siguientes ajustes en la versión del producto SCAP3kDMS (Conector push)

* Sincronización Total de usuarios y templates en relojes con estado Online: a través del menú **Intercambio >> Intercambio templates** se podrá acceder al botón "Sincronizar Reloj(es) Online" con el cual se enviarán todos los registros en base de datos referentes a usuarios y templates a todos los relojes que esten online

<img width="715" alt="image" src="https://github.com/ayatecnologias/SCAP3kDoc/assets/50025240/db9f1b6c-f3d2-415e-b2a8-e35a80d0c4ca">


* Nueva vista para control de comandos pendientes de relojes: a través de esta nueva vista será posible visualizar los comandos pendientes por sincronizar que tiene un reloj en un determinado momento, esta vista se auto refresca cada 30 segundos, para acceder a ella debemos irnos a la siguiente ruta en el menú **Intercambio >> Ver comandos pendientes relojes**

<img width="750" alt="image" src="https://github.com/ayatecnologias/SCAP3kDoc/assets/50025240/75978218-1086-4879-8b61-c9f66b47f6d2">








