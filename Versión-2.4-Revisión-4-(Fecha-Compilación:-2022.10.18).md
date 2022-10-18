![image](https://user-images.githubusercontent.com/50025240/196416570-4395a8b9-9d12-4274-b645-5666255f4cba.png)

### En esta compilación del SCAP3k se agregan los siguientes cambios.

* Reporte liquidacion de empleados inactivos - aldor/Plasticel - liquidacion decimal

se agrega nuevo reporte para visualizar liquidación decimal de empleados inactivos
![image](https://user-images.githubusercontent.com/50025240/196416977-da683e42-2fc1-42c1-b42f-081b8b414266.png)


* Ajuste para NO Reporta Ausencias de personal nuevo en fechas previas a su ingreso - Reporte Marcaciones vs Ausencias/Retardos/Salidas Anticipadas

se aplica condición especial en el código para evitar generar registros con ausencias en empleados cuya fecha de ingreso sea superior a la fecha de inicio del corte
![image](https://user-images.githubusercontent.com/50025240/196417614-e73298e1-9b25-4dfe-9b1f-452ac1c3d1d3.png)

* Ajuste para generar inconsistencias cuando existen registros de novedad creados previos al cambio de empresa del empleado

se hace cambio en pantalla para mostrar la empresa a la cual quedo asociada la novedad
![image](https://user-images.githubusercontent.com/50025240/196418101-f3ea21ec-9e07-4de5-8bb6-07ebd1ef7e28.png)

adicional se agrega nueva inconsistencia para avisar al usuario que existe una novedad en el sistema de este tipo
![image](https://user-images.githubusercontent.com/50025240/196418247-fd3508f7-f485-496d-af64-dd8ec1387e1a.png)


* Agregar Turnos Fraccionados en sumatoria semanal - Abastecemos

se agrega condición en algoritmo de liquidación de abastecemos para tener en cuenta los turnos fraccionados en el conteo semanal de horas, solo cuando esta marcada la politica de liquidacion con el check de reportar extras después de XX horas semanales
![image](https://user-images.githubusercontent.com/50025240/196418521-f86dba66-2e14-48cb-8f84-1d86e56bd637.png)


