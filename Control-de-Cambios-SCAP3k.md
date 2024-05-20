## Versión 24.05 Revisión 1 - compilación: 2024/05/15

### Descripción
la presente versión contiene los siguientes ajustes en la versión del producto SCAP3k

* se incluye filtro para mostrar información de activos en reporte de excel para el reporte de extracto acumulado decimal

* nueva inconsistencia para aviso al momento de liquidar horas extras programadas

* Ajuste en liquidación de horas extras con hora fin turno 00:00

* Ajuste para visualización de detalle de novedad en formulario de revisión

* Cambio de número de contacto ADDSYS en leyenda del aplicativo

## Versión 24.04 Revisión 2 - compilación: 2024/04/15

### Descripción
la presente versión contiene los siguientes ajustes en la versión del producto SCAP3k

* ajuste en reporte personalizado Hilton, quedando de acuerdo con la solicitud elevada por el cliente

* se agrega filtro sobre reporte de liquidacion decimal para permitir mostrar el reporte por hoja para cada colaborador

* nuevo algoritmo de liquidación para el cliente SAI - Lasa

## Versión 24.04 Revisión 1 - compilación: 2024/04/01

### Descripción
la presente versión contiene los siguientes ajustes en la versión del producto SCAP3k

* Reporte Personalizado de Novedades Extras Hilton: este reporte fue construido en base al diseño provisto por el Ing. Luis de Hilton corferias, el reporte solo podra ser visualizado por los siguientes clientes:

<img width="164" alt="image" src="https://github.com/ayatecnologias/SCAP3kDoc/assets/50025240/122f07bf-95ac-44bf-a043-d1333b30b828">

a continuacion se muestra el reporte como saldria:

![image](https://github.com/ayatecnologias/SCAP3kDoc/assets/50025240/a9067117-a823-4203-a4fb-bacb0ccda0c0)

![image](https://github.com/ayatecnologias/SCAP3kDoc/assets/50025240/042e4cd2-6a24-47ad-a048-0828955fedfd)


* Exportación de registros de tiempos a sistema de nómina Heinhson a traves de servicios Web para SAI Talma: esta nueva funcionabilidad permitirá a los usuarios del SCAP3k exportar los tiempos liquidados al sistema de nómina heinhson o cualquier otro sistema externo mediante el envio de dicha información a servicios web disponibilizados del lado del sistema externo

se habilita una nueva opción en el perfil administrador:

![image](https://github.com/ayatecnologias/SCAP3kDoc/assets/50025240/673e5ec2-fd6b-453b-8ce1-677f3e6e0c08)

![image](https://github.com/ayatecnologias/SCAP3kDoc/assets/50025240/5e7546ec-d941-4798-af83-d5891fd55d91)

es importante que el proveedor del sistema externo indique la informacion de la URL, usuario y clave para la autenticación en el servicio web, adicional a esto, se debe contar con la URL para el reporte de la información liquidada.

![image](https://github.com/ayatecnologias/SCAP3kDoc/assets/50025240/bb8f9775-d9e4-49ae-bdcb-bb2801592e5c)

para esta nueva funcionabilidad, se crearon variables en el sistema que son importantes para el correcto funcionamiento.

![image](https://github.com/ayatecnologias/SCAP3kDoc/assets/50025240/1e4783df-b9c1-4fc2-a1be-6f731cad74a4)

![image](https://github.com/ayatecnologias/SCAP3kDoc/assets/50025240/4b537647-a5bd-4bf1-895c-de385b4bb262)

![image](https://github.com/ayatecnologias/SCAP3kDoc/assets/50025240/7836c241-3328-468f-9b7f-0328afcbfc65)



## Versión 24.01 Revisión 4 - compilación: 2024/01/26

### Descripción
la presente versión contiene los siguientes ajustes en la versión del producto SCAP3k

* Liberacion algoritmo "Especial[VT: Domingo Habitual]" a nivel producto, por ser un tema de ley en colombia, el algoritmo puede ser usado por cualquier usuario que tenga instalado la ultima version del SCAP3k
* Ajuste en tamaño, y tipo de letra en la pantalla de programacion manual de turnos, para brindar una mejor experiencia al usuario final

## Versión 24.01 Revisión 3 - compilación: 2024/01/24

### Descripción
la presente versión contiene los siguientes ajustes en la versión del producto SCAP3k

* Corrección en modúlos de generación de novedades en programación manual e inconsistencias, se estaba guarando el campo detalle con valor null, y en el modelo de datos este campo esta definido como "not null", esto generaba una excepción al querer guardar.
* Se genera correción de bug en la pantalla emergente (al presionar F4) en el modulo de programacion manual de turnos, al moverse entre los dias del mes seleccionado, si se generaba un cambio este se aplicaba al dia seleccionado inicialmente y no en la fecha.

## Versión 24.01 Revisión 2 - compilación: 2024/01/19

### Descripción
la presente versión contiene los siguientes ajustes en la versión del producto SCAP3k

* Se agrega campo detalles en los formularios de creación de todas las novedades en el SCAP3k (el campo no es obligatorio, por lo cual se puede guardar vacio)
* Versionado de cambio en campo de tabla usada por el conector Push, se cambio de tipo entero a tipo cadena de caracteres.

## Versión 24.01 Revisión 1 - compilación: 2024/01/17

### Descripción
la presente versión contiene los siguientes ajustes en la versión del producto SCAP3k

* Ajuste en pantallas de creación y edición de novedades extras de acuerdo con el incidente elevado por el cliente Hilton Corferias.
* Ajuste en ventana emergente de la programación manual de turnos, para evitar mostrar fechas fuera el rango de consulta del mes.
* Ajuste en módulo de corrección masiva de inconsistencias, ya que no se estaba guardando el usuario al momento de corregir desfases
* Mejora en el módulo de bitacora del sistema, se agrega posibilidad de busqueda por detalle de eventos.

## Versión 23.09 Revisión 3 - compilación: 2023/09/13

### Descripción
la presente versión contiene los siguientes ajustes en la versión del producto SCAP3k

* Solución a error de sistema detectado en el modulo de liquidación, no se estaba teniendo en cuenta la fecha de ingreso del colaborador al momento de liquidar el periodo, lo cual generaba discrepancia cuando la fecha de ingreso del colaborador era mayor o igual a la fecha de inicio de liquidación y menor o igual a la fecha fin del periodo de liquidación

## Versión 23.09 Revisión 2 - compilación: 2023/09/11

### Descripción
la presente versión contiene los siguientes ajustes en la versión del producto SCAP3k

* Corrección de reportes Decimales para SAI, es decir se ajusta el parametro de inclusión de historial para que se puede visualizar la información de lo colaboradores consultados
* Script de base de datos para creación de tablas y vistas necesarias para el funcionamiento del conector SCAP3k Push


## Versión 23.06 Revisión 3 - compilación: 2023/06/26

### Descripción
la presente versión contiene los siguientes ajustes en la versión del producto SCAP3k

* Se agrega nueva interfaz para sistema de nómina ContarERP
* se realiza ajuste en ventana de creación/edición de archivos de nómina para visualizar nuevo formato CSV, adicional se agrega restricción
para que se elija un separador de campos cuando el formato de archivo es CSV.

## Versión 23.06 Revisión 2 - compilación: 2023/06/07

### Descripción
la presente versión contiene los siguientes ajustes en la versión del producto SCAP3k

* Ajuste en ventana de reportes generales (boton de salir corrido de posición)
* Se incluye filtro de historial en reporte de extracto acumulado de liquidación
* Corrección en ventanas emergentes del aplicativo las cuales daban la sensación que el aplicativo estaba bloqueado

## Versión 23.06 Revisión 1 - compilación: 2023/06/05

### Descripción
la presente versión contiene los siguientes ajustes en la versión del producto SCAP3k

* Corrección error en planilla de programación manual de turnos al dar click sobre el nombre del colaborador
* Corrección error al generar el Reporte "Consolidado de horas x Empleado"

![image](https://github.com/ayatecnologias/SCAP3kDoc/assets/50025240/d63cbf45-8901-40c0-aa8d-cb3a01952768)

* Ajuste en vista de creación de novedades, para evitar errores incorrectos
* Se agrega filtro de control de selección históricos en Reporte General de Liquidacion (Decimal)

![image](https://github.com/ayatecnologias/SCAP3kDoc/assets/50025240/7690246b-ee0b-4459-a77b-1f51443b8451)


## Versión 23.04 Revisión 1 - compilación: 2023/04/12

### Descripción
la presente versión contiene los siguientes ajustes en la versión del producto SCAP3k

* Ajuste en la interfaz de nómina Factory NE
se identifica una inconsistencia con la consulta SQL que genera la información a exportar mediante la interfaz de nómina Factory NE, se aplica la corrección requerida y se hacen las pruebas necesarias para comprobar el correcto funcionamiento. 

## Versión 23.03 Revisión 3 - compilación: 2023/03/28

### Descripción
la presente versión contiene los siguientes ajustes en la versión del producto SCAP3k

* Ajuste en opciones del menu de reporte - Allied

se agrega opción para visualizar opción de Menu del reporte Allied en pantalla de reporte de liquidación

![WhatsApp Image 2023-03-29 at 12 44 37](https://user-images.githubusercontent.com/50025240/228644386-a0b8f2b9-843d-4075-8236-7c123d3f6fc1.jpg)


* Ajuste en interfaz Nomina Electronica Factory

se hace ajuste en la consulta para exportación de tiempos liquidados, Novedades diarias y novedades por hora


## Versión 23.03 Revisión 2 - compilación: 2023/03/27

### Descripción
la presente versión contiene los siguientes ajustes en la versión del producto SCAP3k

* Ajuste en reporte de liquidación para cliente  - ALLIED

se hicieron ajuste en los margenes del reporte, organización del logo y ajuste en totales de las columnas.


## Versión 23.03 Revisión 2 - compilación: 2023/03/21

### Descripción
la presente versión contiene los siguientes ajustes en la versión del producto SCAP3k

* Ajuste en botón de inconsistencias - pantalla de liquidacion

![image](https://user-images.githubusercontent.com/50025240/227156690-33245773-6158-4a25-aba2-28680869708e.png)

se habilita la posibilidad de filtrar la información de inconsistencias a traves de centros de costos

* Inclusión nuevo reporte de Liquidación por Visor y Excel para cliente Allied Aviation Colombia

![image](https://user-images.githubusercontent.com/50025240/227157061-a0573a45-4af3-46d6-a143-5f53ea3503b7.png)

haciendo uso de la variable del sistema "ESPECIAL" con el valor "ALLIED" es posible activar el nuevo reporte de liquidación para el cliente Allied Aviation Colombia

Visor:

![image](https://user-images.githubusercontent.com/50025240/227157547-558adaf7-ff93-48ca-b15f-cdc135e7dfed.png)

Excel:

![image](https://user-images.githubusercontent.com/50025240/227159562-509f4279-4761-46d6-9429-99da1cc9fca3.png)

* Ajuste algoritmo liquidación SAI

se detecta inconsistencia en la liquidación del cliente SAI cuando existen turnos partidos con cambio de día, novedad extra en amanecida y novedad de libre en el dia, esta casuistica es nueva, por lo cual se aplica ajuste en el algoritmo especial de liquidación SAI.



## Versión 23.03 Revisión 1 - compilación: 2023/03/03

### Descripción
a partir de la presente versión se liberaran las versiones basados en el año YY.MM adicional a la revisión X

* Ajustes en el modulo de mantenimiento de marcaciones

en dicho modulo se genero mejora para clasificar correctamente las marcaciones indefinidas, basandose en el concepto de marcación implicita, esto debido al reporte generado para el cliente lady marcel.

![image](https://user-images.githubusercontent.com/50025240/223018707-29bc32e0-cba8-4548-a728-a93447f214ff.png)

* Ajuste en reporte de liquidación a nivel de producto

se genero mejora en el reporte general de liquidación para permitirle a los usuarios finales agregar o no historial de liquidación en empleados que han sido movidos de una empresa o otra dentro del mismo programa, para lo cual en adelante se podrá observar un mensaje haciendo la siguiente pregunta

![image](https://user-images.githubusercontent.com/50025240/223018904-83a075d8-862d-47ce-a4db-c525d48d590a.png)

con la opción "Sí"

![image](https://user-images.githubusercontent.com/50025240/223019007-a6a16bc5-3022-4fb8-b49b-10845ed5e957.png)

con la opción "No"

![image](https://user-images.githubusercontent.com/50025240/223019054-d6aff3e5-a410-4752-980b-60f8ae97ce76.png)


* Ajuste en el cargue de bases de datos en el combo de selección al inicial sesión

![image](https://user-images.githubusercontent.com/50025240/223019171-39260b40-69b0-43ad-9f39-24be66c40000.png)

para esto se creo una variable en el sistema en caso que por temas de rendimiento el inicio de sesión se vea degradado, pero este control es necesario para evitar fallos inducidos por escoger bases de datos que no son del aplicativo SCAP3k.

![image](https://user-images.githubusercontent.com/50025240/223019338-a1f66310-905a-4f5f-9f9b-5bcd2b9dd9a7.png)



## Versión 2.4 Revisión 5 - compilación: 2023/02/28

### Descripción
la presente versión contiene los siguientes cambios

* ajuste a interface Factory de Nomina electronica por error detectado en cliente.


## Versión 2.4 Revisión 5 - compilación: 2023/02/20

### Descripción
la presente versión contiene los siguientes cambios

* Nueva Interfaz de Nómina SIESA Conector

![image](https://user-images.githubusercontent.com/50025240/220872796-1f83bfe9-b62e-4e30-bb8c-adac9a7d0c53.png)

* Se agrega posibilidad de búsqueda por cédula en módulo de marcaciones borradas

![image](https://user-images.githubusercontent.com/50025240/220873013-5a3e5f56-5191-4558-9e0a-465bb559d188.png)

* Correción Bug exportación registros Nómina Electrónica Factory

![image](https://user-images.githubusercontent.com/50025240/220873309-f6b7394c-bb39-417c-a97a-711b1411be35.png)
 