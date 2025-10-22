## Ajustes y/o desarrollos liberados con la versión:
* **Creación de nueva variable del sistema Dias_Activar_Compensacion_LASA** para parametrizar el número de dias en los cuales se dispará la compensación en el algoritmo especial de LASA
<img width="355" height="296" alt="image" src="https://github.com/user-attachments/assets/a2c1ad9a-5c1e-4b66-a1c5-70e117f0f09a" />

* **Fix error en liquidación de recargos nocturnos algoritmo especial por horas SAI:** se identifica que las variables Tope_Hora_Dia y Jornada_Max estaban interfiriendo con el comportamiento funcional de las politicas de pago de SAI, esto generaba que se dieran calculos incorrectos en los recargos, se implementa ajuste para respetar la jornada indicado en la politica de pago
<img width="489" height="420" alt="image" src="https://github.com/user-attachments/assets/3f251b60-9577-4c88-8ce0-8763b8372da4" />

* **Validación de fecha de cierre al momento de crear novedades extras SCAP3k Cloud:** se detecto que al momento de crea novedades extras a traves de la plataforma SCAP3kCloud no se estaba cumpliendo el control de cierre de periodo indicado en el aplicativo de escritorio, se aplican los correctivos para que se cumpla esta validación correctamente.

* **Fix error en pantalla de marcaciones/revisar:** se detecto un error en la pantalla de revisar marcaciones, el cual se generaba cuando la empresa usaba la funcionabilidad de asignación automatica de turnos, se aplica correctivo sobre la pantalla en cuestión.

* **Pantalla de programación Manual de turno aceptaba turnos inactivos ingresados manualmente por usuario:** se detecto inconsistencia en la validación de turnos de la pantalla de programación manual, se procede a aplicar ajuste para evitar esta novedad, ahora se valida el estado del turno antes de guardar los turnos programados.

* **Ajuste en modulo de liquidación automatica por caso de LASA:** acorde con reuniones sostenidas con el cliente LASA se implementan controles en el módulo de liquidación automatica del SCAP3k para evaluar el rango de liquidación en curso y de esta manera no afectar liquidaciones ya efectuadas de periodos previos, se implementa la lógica descrita en el diagrama a continuación.
<img width="1169" height="758" alt="image" src="https://github.com/user-attachments/assets/60bc88aa-2d06-4468-a8dc-301a0ea99ef0" />

## Módulos Liberados
* SCAP3k Desktop
* SCAP3kAutoliquidacion
* SCAP3kReporter
* SCAP3kCloud **[Se migra proyecto a Java 17 (corre sobre Apache Tomcat 10)]**
* SCAP3kPush **[Se migra proyecto a Java 17 (corre sobre Apache Tomcat 10)]**

## Artefactos
[Drive compartido](https://drive.google.com/drive/folders/1KADHUISKcv93IkI8hUsFdsJIZavCtAs2?usp=drive_link)



