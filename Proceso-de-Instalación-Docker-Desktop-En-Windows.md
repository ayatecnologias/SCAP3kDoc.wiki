## El presente tutorial describe los pasos a tener en cuenta para instalar Docker Desktop en Windows
* **Descarga de Docker Desktop**
se debe consultar la página oficial de docker para obtener el instalador: https://docs.docker.com/desktop/setup/install/windows-install/
<img width="626" height="336" alt="image" src="https://github.com/user-attachments/assets/441224d2-5e9b-4a8e-8aca-31740653a981" />

* **Instalación**
se debe seguir el paso a paso que indica el instalador de Docker sin mayores contratiempos
<img width="255" height="175" alt="image" src="https://github.com/user-attachments/assets/57554f71-a6c7-4dc4-bf93-1585aa1181ab" />

<img width="254" height="174" alt="image" src="https://github.com/user-attachments/assets/8044bb19-728a-4a8a-b21f-b62d16bb80e9" />

<img width="260" height="180" alt="image" src="https://github.com/user-attachments/assets/f9fa2ba0-041a-4b28-a05e-8d4409cc9615" />


* **Configuración**
En la ruta del usuario admin con el que se instala Docker se debe crear un archivo .wlconfig, en este caso la ruta es C:\users\USUARIO

<img width="421" height="311" alt="image" src="https://github.com/user-attachments/assets/46afa2bf-eba5-4a75-bb0e-517a48cdc482" />

este archivo debe tener la siguiente configuración: <br/>
<img width="498" height="325" alt="image" src="https://github.com/user-attachments/assets/73f73e99-3e21-4a31-95c8-cb29fb7ff507" />
<br/>
**[Archivo .wslconfig ejemplo](https://drive.google.com/file/d/18lCXEAEx3q7Gajs-MDCDD5_bw2Vr3SaC/view?usp=drive_link)**
La cantidad de memoria RAM y número de CPU depende los recursos de Host, se recomienda siempre usar el 40% de los recursos

* **Ejecutar Docker como servicio en Windows**

para poder ejecutar docker como servicio de windows se debe abrir la consola de Powershell como admin y ejecutar los siguientes comandos:<br/>
**Set-Service -Name "com.docker.service" -StartupType Automatic**<br/>
**Start-Service -Name "com.docker.service"**<br/>

<img width="342" height="180" alt="image" src="https://github.com/user-attachments/assets/5ff2839c-a3a0-4b14-a87a-43468cd92412" />

una vez ejecutado estos comando se debe reiniciar el server, posterior al inicio se debe validar en los servicios de windows si el servicio esta ejecutandose.

<img width="379" height="105" alt="image" src="https://github.com/user-attachments/assets/84bb58c1-0791-4431-9351-895ff4ec38cd" />

cuando se inicia el equipo se deben aceptar los terminos de docker

y en la ventana de inicio se debe hacer un "Skip" saltar el inicio de sesión sugerido

<img width="633" height="348" alt="image" src="https://github.com/user-attachments/assets/85589165-ab88-49ed-8cfa-a9f95110934a" />

<img width="663" height="349" alt="image" src="https://github.com/user-attachments/assets/60365e09-f41d-4179-8620-be4a4a753991" />

