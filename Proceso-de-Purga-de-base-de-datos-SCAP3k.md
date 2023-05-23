## Proceso

1. hacer copia de respaldo de la base de datos actual.
2. Una vez salvaguardada la copia se debe proceder con la ejecucción de las siguientes consultas SQL:
2.1. delete from tbitacora where fecha <= (current_date - 730);
2.2. delete from tmarcaciones where fecha <= (current_date - 730);
2.3. delete from tmarcacionesliq where fecha <= (current_date - 730);
2.4. delete from tprohorario where fecha <= (current_date - 730);
2.5. delete from tliquidacion where fecha <= (current_date - 730);
2.6. delete from tinconsistencias where fecha <= (current_date - 730);
2.7. VACUUM FULL FREEZE VERBOSE ANALYZE;
2.8. REINDEX DATABASE <NOMBRE_BASE_DATOS>;
3.restaurar la copia tomada en el punto 1. y dejar como nombre scap3k_historico_<ANNIO>
4. comprobar acceso a la base haciando intercambio en la base.