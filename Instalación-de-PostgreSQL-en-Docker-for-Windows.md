## El presente tutorial describe los pasos a tener en cuenta para instalar PostgreSQL usando Docker

* **Configuración Inicial**

se debe descargar el archivo docker-componse.yml contenido en el siguiente [Link](https://drive.google.com/file/d/1UFyHsuAkt6Zz53V-nNEV2yKauS_jnl3e/view?usp=drive_link)

se debe crear dos carpetas en la raiz del sistema operativo, se sugieres una llamada **docker_pg** y otra **data_pg**

<img width="210" height="60" alt="image" src="https://github.com/user-attachments/assets/1c96dbd0-b26f-4ecd-b7aa-c3f7bfded3bb" />

* **Ejecución de Docker Compose (se debe contar con Internet en la maquina para este punto)** 

**Nota: si se quiere ampliar los recursos del postgresql es necesario abrir el archivo docker-compose.yml y modificar la sección de resources**

<img width="374" height="297" alt="image" src="https://github.com/user-attachments/assets/7b40b1e6-a02c-4962-bc00-0727129c5f60" />

se debe abrir una consola de CMD ubicado desde la carpeta docker_pg y se debe ejecutar el siguiente comando:

**docker compose up -d**

<img width="287" height="125" alt="image" src="https://github.com/user-attachments/assets/6870507d-430d-490e-adce-796fa155ba9b" />


* **Configuración Base de Postgresql**

una vez terminado el docker compose se debe validar en la carpeta **data_pg** (C:\data_pg\18\docker) para ubicar los archivos
**pg_hba.conf** y **postgresql.conf**, adicional se debe crear el archivo **hostname.conf** el cual debe contener el nombre del servidor

<img width="287" height="303" alt="image" src="https://github.com/user-attachments/assets/20288fc1-2989-4786-b150-9154b51edd96" />

en el **pg_hba.conf**

se debe configurar en la sección IPv4 el registro de la red

<img width="520" height="315" alt="image" src="https://github.com/user-attachments/assets/ce275789-953f-49b0-802c-ede820ec03c9" />


en el **postgresql.conf**

se debe configurar las variables mostradas en la imagen en función de los recursos asignados al docker

<img width="480" height="305" alt="image" src="https://github.com/user-attachments/assets/f6083e0c-d17a-462e-8ff6-d9ee193e6658" />

en el **hostname.conf**

debe ir el nombre de la maquina host

<img width="979" height="369" alt="image" src="https://github.com/user-attachments/assets/f65acfcc-b889-4f21-a1b0-576b778f84e8" />


* **Acceso a la base de datos**

para acceder a la base de datos se debe instalar el PGAdmin ubicado en el siguiente [Link](https://drive.google.com/file/d/1k4-AXLN6oAzHfTSk8sV8XunbuKVcIdcn/view?usp=drive_link) y se debe acceder a la base usando el host: localhost, puerto: 5432, username: postgres, password: el asignado al hacer el compose de docker

* **Configuración SCAP3kBackup con Docker**

se debe descargar la carpeta de backup del SCAP3k en el siguiente [Link](https://drive.google.com/file/d/1ctfpbpxFNl7LDx5XSQ2l4T780n2nekoL/view?usp=sharing)

y se debe apuntar la tarea al .bat llamado: **Backup_DB_Docker.bat**

<img width="268" height="95" alt="image" src="https://github.com/user-attachments/assets/3468bdad-f016-4f48-8120-f71885126508" />
