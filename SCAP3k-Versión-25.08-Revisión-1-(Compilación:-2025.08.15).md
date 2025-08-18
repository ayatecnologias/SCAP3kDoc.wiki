## Ajustes y/o desarrollos liberados con la versión:

* Se agrega parámetro de nombre: **Reportar_Tiempo_Novedad_Liquidacion**, cuando este tiene el valor de **0** no se refleja el tiempo de las novedades de ausentismo en el reporte general de liquidación y el API de compensación, si se coloca el valor de **1** se refleja el tiempo de la novedad de ausentismo en el reporte y en el API.

* Se genera arreglo de Reporte por Diferencias en información mostrada en reporte consolidado de horas liquidadas por centro de costo (Excel vs Visor)

* Se agrega campo: **codigo_turno** en JSON de respuesta en API compensaciones por pedido del personal de LASA

* Se genera corrección en Descripción de variable: **MAX_HORAS_EXTRAS** para evitar confusiones de uso.

* Se agrega parámetro de nombre: **Jornada_Descuento_Dia_Feriado** para definir el número de minutos a descontar en un dia feriado para cuando se descuenta la jornada festiva en el conteo ordinario semanal.

* Se Agregar holgura de 30 minutos al algoritmo de LASA para reportar horas en bolsa y extras, adicional en el algoritmo de SAI para el reporte y liquidación de horas extras

* Se Genera Alerta visual si un usuario de SCAP3k Desktop tiene novedades extras pendientes de aprobar al iniciar sesión

* Se Agrega inconsistencia si una novedad de extra aprobada tiene un turno diferente al de la programación de horario del colaborador


## Módulos liberados:
* SCAP3k Desktop
* Servicio autoliquidación SCAP3k
* Servicio Reporteador SCAP3k
* Artefacto de SCAP3kCloud (SAI)
* Artefacto de SCAP3k-Backend (LASA)

## Enlace de artefactos para descarga
* [Artefactos](https://drive.google.com/drive/folders/1i-htrvbAbP_R_TDy-Hdt4zqqfUVu1edC?usp=drive_link)