La presente Wiki describe una serie de pasos sugeridos para realizar la migración del SCAP3k de la versiones mas antiguas a la versión mas reciente:
1. <b>Validar los componentes que tiene instalado el cliente a migrar, esto incluye y no se limita a Versión Motor de base de datos, Conector Pull HandPunch/Zkteco, liquidación automática, reporteador automático, tarea de realización de respaldos de base de datos.</b><br/>
2. <b>Realización de copia de seguridad base de datos. - !!!IMPORTANTE EN CASO DE FALLOS!!!</b><br/>
3. <b>Respaldo de los instaladores actuales del cliente. - !!!IMPORTANTE EN CASO DE FALLOS!!!</b><br/>
4. <b>En caso de tratar de una actualización que incluye cambio de versión de PostgreSQL (v9.5 a v10.x), es importante realizar los siguientes pasos</b><br/>
4.1. <b>Instalar en en cualquier estación de trabajo o servidor la ultima versión disponible del SCAP3k y realizar el parcheo de la base de datos [en caso que algún script falle durante el proceso de parcheo se debe remitir el mensaje de error al equipo de desarrollo para su intervención]</b><br/> 
4.2. <b>si el paso anterior finaliza de forma correcta es necesario realizar un nuevo respaldo de la base de datos y se debe guardar con un nombre que indique la base quedo con los parches de la base de datos aplicados</b><br/> 
4.3. <b>Des-instalación de la versión antigua de PostgreSQL y todos sus componentes del servidor, se recomienda reiniciar el servidor una vez completado el proceso</b><br/>
4.4. <b>Instalación de la nueva versión PostgreSQL 10.X y sus componentes, link versión: https://drive.google.com/drive/u/2/folders/1nz0WYp_eFEMhAB4yxoB6f1a3K45pY18t</b><br/>
 
