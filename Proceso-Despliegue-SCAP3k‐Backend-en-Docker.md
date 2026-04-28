## El presente tutorial describe los pasos a tener en cuenta para desplegar el componte SCAP3k-Backend Usando Docker

* **Configuración Inicial**

se deben descargar los archivos listados a continuación en la imagen y en el [Link](https://drive.google.com/drive/folders/1_bf3Ctlz0L27ZHWDr4VUCd4nGjlbrjj5?usp=drive_link)

<img width="345" height="207" alt="image" src="https://github.com/user-attachments/assets/6984b9c9-b77e-46ed-968d-c0fde6517bf7" />

* **Proceso de despliegue**

se debe crear una carpeta llamada **docker_scap3k_backend** en la raiz del disco y dentro de deben crear otras carpetas auxiliares con los nombres: **backup_files** y **logs** y adicional los archivos scap3k-backend-*.**.tar, docker-compose.yml y .env.prod

**scap3k-backend-x.x.x.tar** es la imagen del artefacto liberado

**docker-compose.yml** contiene las instrucciones para el despliegue de la imagen

ver datos a modificar

<img width="1278" height="817" alt="image" src="https://github.com/user-attachments/assets/052467e5-aea0-4799-9067-ee1caedecee5" />

**.env.prod** contiene datos de la conexion a la base de datos y puerto

<img width="1242" height="245" alt="image" src="https://github.com/user-attachments/assets/b9279265-7434-4664-b635-c63f58efdcd9" />


se debe abrir una consola CMD sobre la carpeta donde esten los archivos y se deben ejecutar los siguientes comandos

**docker load -i <Nombre_archivo>.tar**

**docker compose up -d**

<img width="994" height="554" alt="image" src="https://github.com/user-attachments/assets/571e53e8-b5fb-40c6-9e8e-729dc16ec33e" />


luego de ejecutar los comandos podremos ver en el Docker Desktop el contenedor desplegado

<img width="1590" height="640" alt="image" src="https://github.com/user-attachments/assets/f04a549d-822b-411a-96d3-9717e019af9a" />

asi mismo podremos inspeccionar los logs en la ruta de logs antes indicada

<img width="1644" height="669" alt="image" src="https://github.com/user-attachments/assets/5f75e4ac-9f2b-4f0f-851f-ac0ca1629639" />

podemos validar que los servicios estan corriendo adecuadamente usando el API **http://localhost:4002/backend/v1/api/healthcheck**

<img width="1226" height="306" alt="image" src="https://github.com/user-attachments/assets/25fbb73d-932d-4696-b06a-eaa8768bd74b" />





