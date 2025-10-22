## Ajustes y/o desarrollos liberados con la versión:
* Creación de nueva variable del sistema: **Dias_Activar_Compensacion_LASA** para parametrizar el número de dias en los cuales se dispará la compensación en el algoritmo especial de LASA
<img width="355" height="296" alt="image" src="https://github.com/user-attachments/assets/a2c1ad9a-5c1e-4b66-a1c5-70e117f0f09a" />

* Fix error en liquidación de recargos nocturnos algoritmo especial por horas SAI: se identifica que las variables Tope_Hora_Dia y Jornada_Max estaban interfiriendo con el comportamiento funcional de las politicas de pago de SAI, esto generaba que se dieran calculos incorrectos en los recargos, se implementa ajuste para respetar la jornada indicado en la politica de pago
<img width="489" height="420" alt="image" src="https://github.com/user-attachments/assets/3f251b60-9577-4c88-8ce0-8763b8372da4" />

