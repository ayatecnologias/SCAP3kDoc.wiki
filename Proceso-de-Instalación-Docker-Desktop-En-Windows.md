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
En la ruta del usuario admin con el que se instala Docker se debe crear un archivo .wlconfig, en este caso la ruta es C:\users\<Usuario>
<img width="421" height="311" alt="image" src="https://github.com/user-attachments/assets/46afa2bf-eba5-4a75-bb0e-517a48cdc482" />

este archivo debe tener la siguiente configuración:
`
[wsl2]
# Memoria máxima asignada a WSL2 (Docker corre aquí)
memory=2GB

# Número de procesadores virtuales
processors=2

# Tamaño del archivo de swap
swap=2GB

# Ubicación del archivo de swap (opcional, por defecto en %TEMP%)
swapFile=C:\\Users\\Tecos\\AppData\\Local\\Temp\\wsl-swap.vhdx

# Deshabilita memoria dinámica (evita que WSL2 consuma RAM agresivamente)
pageReporting=false

# Límite del espacio en disco virtual del kernel
kernelCommandLine=vsyscall=emulate

[experimental]
# Libera memoria de vuelta al host cuando WSL2 no la necesita
autoMemoryReclaim=gradual

# Mejora el rendimiento de red
networkingMode=mirrored
`

Datos criticos a modificar
<img width="498" height="325" alt="image" src="https://github.com/user-attachments/assets/73f73e99-3e21-4a31-95c8-cb29fb7ff507" />


