## Ajustes y/o desarrollos liberados con la versión:
* **Ajuste en Log de Auditoria para el aplicativo SCAP3k**
se mejoro la sincronización de eventos de auditoria en el aplicativo para mayor entendimiento de los usuarios finales al consultar el reporte

* **Ajusta de conteo semanal para contemplar cambio de dia dominical**
teniendo en cuenta que ahora por politica de pago se pueda cambiar el dia de descanso dominical acorde con lo estipulado en la ley, el sistema ahora tiene en cuenta esta situacion y considera en la sumatoria semanal los domingos como ordinarios, si el mismo es tomado otro dia de la semana.
* **⁠⁠inclusión de nueva novedad PSRSP permisos especiales solo con horas (ya no pide hora inicio y fin) suma al ordinario unicamente**
este tipo de novedad permitirá registrar tiempo que se sumará al orinario sin validar hora de inicio y/o hora fin en la novedad.
* **⁠⁠Nuevo Algoritmo Estandar para SAI/LASA (copia del normal pero con efecto para LASA/SAI)**
Se agrega nuevo algoritmo Especial[VT: Algoritmo Estandar SAI/LASA] para manejar la liquidación de LASA/SAI acorde a los flujos de aprobación 
* **Se libera el reporte de extras de detallado como producto**
Se hace liberación de reporte detallado de horas extras para que las mismas puedan ser revisadas sin problema por los clientes-
* **⁠⁠Mejora en el manejo de Inconsistencias (ahora se usa fecha y hora para evaluar desfases entrada/salida y turno)**
Se aplica mejora para evaluación de inconsistencias en el sistema.
* **Se Incluye JRE8 en Carpeta de SCAP3k**
Para evitar problemas de versión en clientes que tienen varias versiones de java, ahora el ejecutable del SCAP3k tiene incorporada la versión con la que trabaja el SCAP3k para evitar errores con versiones instaladas en el cliente

## Artefactos de Instalación tradicional
* **Postgresql: [Link](https://drive.google.com/file/d/1yuABLBguzMfn5d9FbSY_sM6efY71B57_/view?usp=drive_link)**
* **JRE17: [Link](https://drive.google.com/file/d/1-sR0PoO3ZXmem9CumtqOJA_F5bq9ks--/view?usp=drive_link)**
* **Tomcat10: [Link](https://drive.google.com/file/d/1KaVbN-h89eWwhS-0cC5BxJ8JTuVnR7cP/view?usp=drive_link)**
* **SCAP3k: [Link](https://drive.google.com/drive/folders/1GM8KHdghQUrfP5FkZuGO_2eqlmrKukxU?usp=drive_link)**
* **ZktecoPull: [Link](https://drive.google.com/file/d/1TVwtwcQcgk4C1G6ya3WrdLzI6EZYsebQ/view?usp=drive_link)**
* **SCAP3kDMS (Conector Push - Nueva Versión Tomcat10): [Link](https://drive.google.com/file/d/1wJS5ChxaBTByrUb8wP_YcBQ12zsQlXBG/view?usp=drive_link)**

## Recuersos Importantes de la versión Para Docker:
* **[Instalación Docker](https://github.com/ayatecnologias/SCAP3kDoc/wiki/Proceso-de-Instalaci%C3%B3n-Docker-Desktop-En-Windows)**
* **[Postgresql en Docker](https://github.com/ayatecnologias/SCAP3kDoc/wiki/Instalaci%C3%B3n-de-PostgreSQL-en-Docker-for-Windows)**
* **[Scap3k-Backend en Docker](https://github.com/ayatecnologias/SCAP3kDoc/wiki/Proceso-Despliegue-SCAP3k%E2%80%90Backend-en-Docker)**

