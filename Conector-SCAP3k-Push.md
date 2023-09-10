### Descripción

la presente wiki muestra un breve paso a paso para el correcto despliegue del conector SCAP3k Push, el cual permite la descarga de marcaciones y templates desde relojes ZKTeco que soporte la tecnologia PUSH.

### Pasos de instalación

### Nota: es importante que para esta instalación ya se encuentre actualizada la versión del SCAP3k (23.09 Revisión 2 - Compilación 2023.09.11)

1. descarga de instalador apache tomcat - link aca: [Descarga](https://drive.google.com/file/d/1TVpR1MpBbMmV0dkYsJhUB5lSe3fss_uk/view?usp=sharing)

2. descarga del artefacto (war) del SCAP3k Push - link aca: [Descarga](https://drive.google.com/file/d/1Qn50QWiX2Zp1EYjD4f06SXgNn_8qysrt/view?usp=sharing)

3. Instalación del apache tomcat, para ellos es pre-requisito que el equipo donde se vaya a instalar contenga el JRE de Java.

4. durante el proceso de instalación del tomcat se debe indicar el puerto donde estará tomcat atendiendo peticiones, asi como el usuario y contraseña para seguridad

![image](https://github.com/ayatecnologias/SCAP3kDoc/assets/50025240/085b6ab4-3fe0-4cb7-93af-79d24ecaf139)

5. una vez finalizado el proceso de instalación se debe acudir a la ruta de instalación de tomcat y buscar el archivo server.xml y modificar el parametro que controla el maximo de parametros por petición

![image](https://github.com/ayatecnologias/SCAP3kDoc/assets/50025240/50163edc-36e9-4bff-99c5-a278d470b61c)

![image](https://github.com/ayatecnologias/SCAP3kDoc/assets/50025240/103c0355-cb3b-4c25-9ea2-f807df6be66e)


este paso es importante porque nos garantiza un correcto funcionamiento del conector

6. se reinicia el tomcat y se accede a la ruta http://localhost:<PUERTO_DEFINIDO>

se deberia observa la pagina de inicio de tomcat

7. se debe acceder a la caperta webapps/ROOT en la ruta de instalación de tomcat

![image](https://github.com/ayatecnologias/SCAP3kDoc/assets/50025240/99a7f4ed-d0c2-427a-bec9-db6238883487)


8. se deben borrar todos los archivos contenidos en el carpeta ROOT

9. el archivo .war (artefacto) se debe pegar y descomprimir en la carpeta ROOT

![image](https://github.com/ayatecnologias/SCAP3kDoc/assets/50025240/d0ce73c2-f91a-4080-91d3-67570fa84c65)


10. debemos buscar y abrir el archivo application.properties en la ruta: Tomcat 9.0\webapps\ROOT\WEB-INF\classes

11. en este archivo modificamos la conexion a la base de datos y descomentareamos la linea del log

![image](https://github.com/ayatecnologias/SCAP3kDoc/assets/50025240/f5d07921-a3e0-495f-9d5d-943415cb4c56)


12. guardamos y reiniciamos el tomcat, esperamos unos minutos y podremos ver la página de inicio

![image](https://github.com/ayatecnologias/SCAP3kDoc/assets/50025240/dc7719f4-07f1-48bf-b4ad-58a8b788d336)




