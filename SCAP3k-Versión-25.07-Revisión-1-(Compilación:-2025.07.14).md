## Esta versión contiene las siguientes mejoras:

* se agrega nueva funcionabilidad para el archivado de turnos: esto implica que los turnos ahora se van a poder activar e inactivar para efectos de mejor visualización en pantallas, adicional va de la mano de las reducciones de jornada implementadas en Colombia. (se agrega nuevo campo llamado **activo** en la tabla tturnos)
* se agrega nueva opción para activar e inactivar centros de costos, ya que algunos clientes tienen cambios en sistemas de nómina y se ven en la tarea de cambiar las codificaciones de sus centros de costos, esto genera que el listado de centros de costo crezca de maneran inmanejable. (se agrega nuevo campo llamado **activo** en la tabla tcc)
* se agrega nuevas variables para el control de inactivación de usuarios por no uso de la aplicación, dichas variables son: **Habilitar_Inactivar_Usuarios** (esta variable permite controlar si el sistema ejecuta la validación de usuarios que no han ingresado al sistema por x cantidad de dias, **Dias_Inactividad_Usuario** (controla el número de días en los cuales los usuarios no han accedido a la aplicación y si la resta de la fecha actual menos su ultimo ingreso es mayor al valor definido para la variable, se procede a inactivar el usuario), se agrega nuevo campo en llamado **ultimo_acceso** en la tabla tusuarios **Nota: se agregan disparadores (triggers) en las tablas tusuarios, tcloud_usuario y web_usuario**
* Nueva funcionabilidad para determinar si una marcación de salida, que es la primera del día, y que no tiene turno de amanecida establecido, se reporte en la liquidación como una salida de amanecida o una salida normal del dia, para ello se creo la variable: ****Reportar_Salida_Sin_Turno_AM**** (si el valor de la variables 0, se reporta la salida como una normal del dia, si el valor es mayor que cero, se evalua si la marcacion supero el medio dia, si no lo supero, se reporta como una salida Am, en caso contrario se reporta como una salida normal)
* Archivado de turnos: se agrega nueva funcionabilidad en modulo de turnos autorizados para poder seleccionar los turnos que se desean archivar, esto implica que el sistema inactiva el turno seleccionado y genera un turno nuevo para modificarse, esto con el fin de que si existen registros historicos los mismo no sufran afectación.

## Módulos Afectados por los cambios
* SCAP3k Autoliquidación (liberado)
* SCAP3k Push (liberado)
* Conector Pull Zkteco (liberado)
* SCAP3k Reporter (liberado)
* Backend API Talma (**pendiente**)
* API Integración (**pendiente**)

## Enlace de liberación de artefactos:
* [Artefactos SCAP3k](https://drive.google.com/drive/folders/1O3UB-wEU4C2JPFsBsb5rHXSKl_mqqbFx?usp=drive_link)

* [Formatos Excel SCAP3k](https://drive.google.com/drive/folders/1IccJIU4NFafE-4z_439F6oegQbESrlDM?usp=drive_link)