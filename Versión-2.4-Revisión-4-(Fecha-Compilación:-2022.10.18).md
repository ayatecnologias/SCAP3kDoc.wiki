![image](https://user-images.githubusercontent.com/50025240/196416570-4395a8b9-9d12-4274-b645-5666255f4cba.png)

### En esta compilación del SCAP3k se agregan los siguientes cambios.

* Reporte liquidacion de empleados inactivos - aldor/Plasticel - liquidacion decimal

se agrega nuevo reporte para visualizar liquidación decimal de empleados inactivos
![image](https://user-images.githubusercontent.com/50025240/196416977-da683e42-2fc1-42c1-b42f-081b8b414266.png)


* Ajuste para NO Reporta Ausencias de personal nuevo en fechas previas a su ingreso - Reporte Marcaciones vs Ausencias/Retardos/Salidas Anticipadas

se aplica condición especial en el código para evitar generar registros con ausencias en empleados cuya fecha de ingreso sea superior a la fecha de inicio del corte
![image](https://user-images.githubusercontent.com/50025240/196417614-e73298e1-9b25-4dfe-9b1f-452ac1c3d1d3.png)


