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
 