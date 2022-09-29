
![image](https://user-images.githubusercontent.com/50025240/192940159-4603f084-a69c-4ba2-b013-e123e5abe883.png)


### En esta compilación del SCAP3k se agregan los siguientes cambios.

* <b>Reversa cambio reporte liquidación para mostrar información empleados activos/Inactivos</b><br/>
se revierte cambio aplicado en anterior versión (solicitud de cliente Aldor y Plasticel) para ver información de liquidación de empleados activos e inactivos, se construirá un reporte exclusivo para mostrar la información de liquidación de los empleados inactivos en la próxima versión.

* <b>Validación de campo Patch en la table tversion</b><br/>
se agrega validación de existencia del campo patch en la tabla tversion para garantizar un parcheo seguro de la base de datos cuando se esta actualizando de una versión muy antigua a la mas reciente disponible.