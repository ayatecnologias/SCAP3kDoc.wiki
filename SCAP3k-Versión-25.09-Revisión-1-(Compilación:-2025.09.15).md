## Ajustes y/o desarrollos liberados con la versión:

* Implementación ajustes de Ley 2466 de 2025: Articulo 14, parágrafo 3: Las partes del contrato de trabajo podrán convenir por escrito que su día de descanso sea distinto al domingo. En caso de que las partes no lo hagan expreso en el contrato u otro sí, se presumirá como día de descanso obligatorio el domingo. para esto se habilito la posibilidad en el SCAP3k de reportar el dominical cualquier día de la semana, esto a través de la sección **Dominical/Festivo** en la politica de pago

<img width="495" height="423" alt="image" src="https://github.com/user-attachments/assets/94306335-5a81-4856-9b41-9c082526a42c" />

* Implementación de liquidación mediante API: esta nueva funcionabilidad permite generar liquidaciones mas rapidas usando un API Rest publicado en el ambiente del cliente, dicha comunicación entre el Cliente de SCAP3k y el API Rest se da a través de HTTP, lo cual hace que la comunicación sea mas fluida en comparación con la conexion desde el Desktop app a la base de datos mediante un Socket TCP/IP

<img width="786" height="595" alt="image" src="https://github.com/user-attachments/assets/4f8d37e7-5132-455b-90a9-df63ae1a28a0" />

Variables nuevas incluidas

**Liquidacion_Por_Api** : variable que controla si se activa la funcionabilidad de liquidacion desde API de Integracion, 1 - activa liquidacion por api, 0 - liquidacion tradicional

**URL_API_INTEGRACION_LOGIN** : variable que controla el apuntamiento al API de Integracion login

**USERNAME_INTEGRACION_API** : variable que controla el usuario para el API de Integracion

**PASSWORD_INTEGRACION_API** : variable que controla la contraseña para el API de Integracion

**URL_API_INTEGRACION_LIQUIDACION** : variable que controla el apuntamiento al API de Integracion liquidacion

* Muestra de Biophoto sincronizada desde reloj SpeeFace Zkteco en Ventana de Agregar/Editar Empleado en el SCAP3k: esta nueva funcionabilidad permitirá a los clientes del SCAP3k que usen el conector Push de los relojes ZkTeco visualizar en la pantalla de empleados la foto registrada en el reloj mediante el uso de la variable **biophotoEmp**, si el valor de la variable es 1: Si muestra foto sincronizada (si existe), 0: No muestra foto sincronizada (si existe)

<img width="726" height="691" alt="image" src="https://github.com/user-attachments/assets/37be99ca-0999-4921-a373-a4cae6de0f72" />

## Módulos Liberados
* SCAP3k Desktop
* SCAP3kAutoliquidacion
* SCAP3kReporter
* SCAP3k-Backend (Integracion API Rest)

## Artefactos
[Drive Compartido](https://drive.google.com/drive/folders/13AREWUWo1Yg171QSW1SlrXyRBwS1itMj?usp=drive_link)
