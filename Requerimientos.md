| Código | Descripción | Rol | Usuario Funcional |
|------|-------------|-----|----------------|
| RF-01 | La aplicación debe ser fácil de usar, con una interfaz clara y accesible en dispositivos móviles y de escritorio. | Usuario | Paciente |
| RF-02 | El sistema deberá mostrar listas claras y ordenadas para gestionar medicamentos, horarios, recordatorios y notificaciones. | Sistema | Paciente |
| RF-03 | El sistema mostrará una lista de medicamentos registrados por el usuario con nombre, dosis, tipo, frecuencia, fechas de tratamiento, indicaciones y estado. | Sistema | Paciente |
| RF-04 | El sistema mostrará una lista de horarios de toma con hora programada, medicamento asociado, dosis, frecuencia, días de aplicación y estado del horario. | Sistema | Paciente |
| RF-05 | El sistema mostrará una lista de recordatorios con nombre del medicamento, hora del recordatorio, mensaje, tipo de alerta, frecuencia y estado del recordatorio. | Sistema | Paciente |
| RF-06 | El sistema mostrará una lista de notificaciones con título, mensaje, medicamento relacionado, fecha y hora, tipo de notificación y estado (leída o no leída). | Sistema | Paciente |
| RF-07 | El sistema permitirá que los usuarios se registren con datos personales como nombre, dirección, teléfono, correo, tipo de sangre, edad, peso, altura, EPS y alergias a medicamentos. | Usuario | Paciente |
| RF-08 | Los usuarios deberán autenticarse mediante usuario y contraseña para acceder a la aplicación y a sus registros. | Usuario | Paciente |
| RF-09 | El sistema permitirá la recuperación de contraseña mediante un enlace para ingresar una nueva contraseña. | Sistema | Paciente |
| RF-10 | El usuario podrá registrar medicamentos indicando nombre genérico, miligramos, dosis, frecuencia y horario de toma. | Usuario | Paciente |
| RF-11 | El usuario podrá modificar medicamentos registrados como dosis, frecuencia u horarios. | Usuario | Paciente |
| RF-12 | El usuario podrá eliminar medicamentos que ya no esté tomando. | Usuario | Paciente |
| RF-13 | El sistema enviará notificaciones o alertas para recordar la toma de medicamentos en el horario establecido. | Sistema | Paciente |
| RF-14 | El usuario podrá configurar el tipo de notificación y la frecuencia del recordatorio. | Usuario | Paciente |
| RF-15 | Los recordatorios estarán disponibles en un calendario o lista visual para mostrar horarios de toma de medicamentos. | Sistema | Paciente |
| RF-16 | El usuario podrá solicitar la entrega de medicamentos a domicilio si su EPS lo permite. | Usuario | Paciente |
| RF-17 | El sistema consultará si la EPS del usuario permite la entrega a domicilio de medicamentos. | Sistema | EPS |
| RF-18 | El usuario podrá realizar seguimiento al estado de la entrega (pendiente, en camino, entregado). | Usuario | Paciente |
| RF-19 | Si la EPS no ofrece entrega a domicilio, el sistema mostrará información sobre dónde reclamar el medicamento. | Sistema | Paciente |
| RF-20 | La aplicación podrá integrarse con la API de la EPS para consultar disponibilidad de medicamentos y entregas. | Sistema | EPS |
| RF-21 | La aplicación verificará los datos del usuario con la EPS para garantizar la entrega correcta. | Sistema | EPS |
| RF-22 | El sistema enviará recordatorios automáticos para evitar que el usuario olvide tomar su medicación. | Sistema | Paciente |
| RF-23 | Si hay cambios en el tiempo de entrega de medicamentos a domicilio, el sistema notificará al usuario. | Sistema | Paciente |