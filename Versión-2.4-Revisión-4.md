Esta versión provee cambios significativos en el aplicativo, simplificando procesos en la liquidación brindando mayor velocidad en la liquidación de periodos de tiempos.

## Fecha Compilación: 2022.08.29
![image](https://user-images.githubusercontent.com/50025240/187403892-b8433105-7a55-44c9-93c2-98c58a39bcf0.png)

### En esta compilación del SCAP3k se agregan los siguientes cambios.

* se agregan las columnas idsegundamarcación o ID reloj2 y exportarnomina o exportar en el reporte de exportación a excel de empleados y en el visor de reporte consolidado de empleados

![image](https://user-images.githubusercontent.com/50025240/187404510-cb8c3f1b-d34e-4b84-a3d4-6c2a4a6ddcd2.png)

![image](https://user-images.githubusercontent.com/50025240/187404722-89fc9f1f-0cb1-49fb-a1c6-1088a2e36f57.png)

![image](https://user-images.githubusercontent.com/50025240/187405010-a18faa8c-c7c6-4b5b-8dcd-34938111f527.png)

![image](https://user-images.githubusercontent.com/50025240/187405109-cdd3a765-1af6-4ab0-9aa0-50f9267680b1.png)

* se agrega lógica para calcular extras al combinar turnos partidos o cuando se usan dos turnos flexibles en un mismo día, para el procesamiento de esta última condición (dos turnos flexibles) es importante colocar en 1 la variable del sistema llamada "CombinarJornadaTurno"

![image](https://user-images.githubusercontent.com/50025240/187405640-e128aad4-71f9-4a2d-9b0b-07a951edf2a1.png)

adicional se debe tener en cuenta la variable "JornadaPorDefecto" para determinar cual será el tope de jornada ordinaria y si se cumple este tope empezar a reportar extras cuando existe la combinación de turnos

![image](https://user-images.githubusercontent.com/50025240/187406255-185e7ee0-4ef4-4a46-a941-1f9ae982e90f.png)

para el caso de los turnos partidos o fraccionados es necesario marcar en la configuración del turno partido que el mismo se debe comportar como combinado, para que se activo

![image](https://user-images.githubusercontent.com/50025240/187406523-273bea79-2124-4c6d-94d5-a8babe0cb40d.png)

![image](https://user-images.githubusercontent.com/50025240/187406671-21cb3644-282c-4218-a981-466ed0e26408.png)

### Ejemplo de liquidación de turnos combinados para cliente abastecemos de occidente
Configuración de politica

![image](https://user-images.githubusercontent.com/50025240/187407314-f7dc149e-7ea6-4a38-8096-ac70d2604d69.png)

![image](https://user-images.githubusercontent.com/50025240/187407352-dc27d8a7-d7a8-46cf-b430-b1973dfaad24.png)

![image](https://user-images.githubusercontent.com/50025240/187407506-8da75e0d-846b-4ee5-8c08-a555f8fd2e3c.png)





