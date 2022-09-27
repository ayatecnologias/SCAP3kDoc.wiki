
![image](https://user-images.githubusercontent.com/50025240/192367615-5c01d467-24f1-4b8e-9d23-108f9117e775.png)

### En esta compilación del SCAP3k se agregan los siguientes cambios.

* <b>Nueva Interfaz Nomina HEINSOHN - Cliente Pentagrama</b><br/>
se agregó la nueva interface de nómina Heinsohn, de acuerdo con la documentación compartida

![image](https://user-images.githubusercontent.com/50025240/192410212-1047157c-1483-4241-83c7-ff22940d31c2.png)
![image](https://user-images.githubusercontent.com/50025240/192410311-03ec69ff-9c4a-4d25-b04a-eacf24b79c2b.png)

* <b>Nueva Interfaz Nomina I-LTDA - Cliente Autogas</b><br/>
se agregó la nueva interface de nómina I-LTDA, de acuerdo con la documentación compartida

![image](https://user-images.githubusercontent.com/50025240/192410491-e6d4e56c-64d5-4107-9d6d-8611d9324a0c.png)
![image](https://user-images.githubusercontent.com/50025240/192410539-f5690ff6-47a4-4321-9285-a1e8e1b21e0d.png)

* <b>Ajustes en asunto para correos de solución de SFTP PQ</b><br/>
se realiza ajuste en el servicio SCAP3kFTPCorreo para que se envien correos de notificación o con el archivo adjunto de acuerdo al siguiente ejemplo:
<br/>
"Envio de archivo de nomina SCAP3k - ROSAMINA S.A.S. - 2022/08/21 08:06 - [Registros en archivo 97] por: <br/>
SCAP3k Exportacion Novedades - ROSAMINA S.A.S. - FechaInicial - Fecha Final [97 registros] <br/>
Las Fechas en formato YYYY-MM-DD <br/>
y el otro subject <br/>
Notificacion servicio SCAP3kFtpCorreo - ROSAMINA S.A.S. <br/>
por <br/>
Notificacion SCAP3kFtpCorreo - ROSAMINA S.A.S. - FechaInicial - Fecha Final [XXX registros]"

* <b>Ajuste en rango de Fechas para Solucion SFTP en PQ</b><br/>
se agrega nueva interfaz gráfica en el modúlo "Exportar Nómina (FTP/Correo)" para definir los rangos de calendario para la exportación del archivo de nómina.

![image](https://user-images.githubusercontent.com/50025240/192410933-d91d9793-aad7-439f-9623-21c0e0b8a936.png)
![image](https://user-images.githubusercontent.com/50025240/192410960-372ff381-bb82-4e26-a0db-5d25319d0257.png)
![image](https://user-images.githubusercontent.com/50025240/192410987-3946eb2c-b52d-44f5-a912-d4b8b471280e.png)

* <b>Nueva variable para control de calendarios de exportación</b><br/>
se agrega nueva variable para controlar alertas relacionadas con la existencia de calendarios de exportación de nómina.

![image](https://user-images.githubusercontent.com/50025240/192411956-30519da2-4d3e-4821-8f3c-23a2bddba7f9.png)


* <b>Validación caso Aldor por reporte de liquidación y Reporte de Marcaciones vs ausencias y novedades</b><br/>
se remueve filtro de empleados activos en reportes de liquidación para mostrar la liquidación de todos los empleados de acuerdo con el criterio de búsqueda pero sin filtrar por el estado del empleado, por otra parte se optimiza la consulta SQL del reporte en mención para evitar demoras en la generación del mismo, para lo cual se genera un Indices en las tablas tinconsistencias/tnovedadempleado/templeados

![image](https://user-images.githubusercontent.com/50025240/192411545-b6e0ef38-5026-45c3-9437-18a423bc2c42.png)

* <b>Optimización de integridad relacional en tabla tempresasnomina</b><br/>
se agrega nueva integridad relacional en la tabla tempresasnomina para generar mayor rendimiento en las consultas relacionadas en esta tabla.

![image](https://user-images.githubusercontent.com/50025240/192411781-a0ee651a-d9df-4800-8dfe-33875a969286.png)

* <b>Nuevo control para ejecucción Script de base de datos al iniciar el programa</b><br/>
se agrega nuevo control para evitar la ejecucción de Script de bases de datos en desorden, este control evita que se generen inconsistencias en la base de datos al ejecutarse los scripts en desorden.

![image](https://user-images.githubusercontent.com/50025240/192412527-3b27a638-595b-403a-be94-88f9d5107334.png)

![image](https://user-images.githubusercontent.com/50025240/192412551-4a1455c4-1f25-42a5-950a-79066e59fbf2.png)




