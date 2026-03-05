### **Interfaz de Usuario**

* La aplicación debe ser fácil de usar, con una interfaz clara y accesible en dispositivos móviles y de escritorio.

* La aplicación deberá mostrar al usuario diferentes listas relacionadas con la gestión de sus medicamentos. La información debe presentarse de forma clara, ordenada y fácil de consultar, permitiendo al usuario identificar rápidamente qué medicamento debe tomar, en qué horario y qué recordatorios o notificaciones tiene pendientes.

A continuación se especifica la información que deberá mostrarse en cada lista:

1. Lista de Medicamentos

Esta lista mostrará todos los medicamentos registrados por el usuario.

Cada elemento de la lista deberá incluir como mínimo:

Nombre del medicamento, dosis, tipo de medicamento, frecuencia de consumo, fecha de inicio del tratamiento, fecha de finalización del tratamiento, indicaciones médicas o notas (si aplica), estado del medicamento.

2. Lista de Horarios

Esta sección mostrará los horarios programados para la toma de medicamentos.

Cada registro deberá mostrar:

Hora programada, nombre del medicamento asociado, dosis a tomar, frecuencia del horario, día o días de aplicación(dias espeificos), estado del horario (pendiente, tomado, omitido), indicador visual de proximidad (ej. próximo, vencido)

3. Lista de Recordatorios

Esta sección mostrará los recordatorios configurados para alertar al usuario sobre la toma de medicamentos.

Cada recordatorio deberá incluir:

Nombre del medicamento, hora del recordatorio, mensaje del recordatorio (ej. "Es hora de tomar tu medicamento"), tipo de recordatorio (sonido, vibración, notificación), frecuencia del recordatorio (diario, semanal, personalizado), estado del recordatorio (activo / desactivado).

4. Lista de Notificaciones

Esta sección mostrará las notificaciones generadas por la aplicación relacionadas con medicamentos y recordatorios.

Cada notificación deberá mostrar:

Título de la notificación, mensaje o descripción, medicamento relacionado (si aplica), fecha y hora de la notificación, tipo de notificación (recordatorio de toma, medicamento omitido, tratamiento finalizado), estado de la notificación (leída / no leída).
### **Perfil de Usuario**

* El sistema permitirá que los usuarios se registren con datos personales como nombre completo, dirección, telefono, correo electronico, tipo de sangre, edad, peso, altura, EPS y si es alergico a algun medicamento y el nombre del medicamento.

* Los usuarios deberán autenticarse por medio de usuario y contraseña, para acceder a la aplicacion y tener acceso a sus registros de medicamentos, historial y configuraciones.

* El sistema debe permitir la recuperación de contraseñas en caso de olvido por medio de un enlace que redirige al usuario a un cuadro de dialogo donde nos indica que coloquemos la nueva conntraseña, la cual quedara guardada, para poder realizar su nuevo ingreso.

### **Gestión de Medicamentos**

* El usuario podrá ingresar los medicamentos que está tomando, con detalles como nombre generico, miligramos, dosis, frecuencia, y horario de toma.

* Permitir la modificación de los medicamentos registrados, como el cambio de dosis, frecuencia u horarios.

* El usuario podrá eliminar medicamentos que ya no esté tomando o que haya dejado de usar.

### **Recordatorios de Medicamentos**

* El sistema enviará notificaciones (por ejemplo, alertas en la web, correos electrónicos o notificaciones push) para recordar al usuario que debe tomar sus medicamentos en el horario establecido.

* El usuario podrá configurar el tipo de notificación (sonido, mensaje, etc.) y la frecuencia (una vez al día, cada vez que debe tomar una dosis, etc.).

* Los recordatorios estarán disponibles en un calendario o lista visual donde se muestre qué medicamentos deben tomarse y en qué horarios.

### **Entrega a Domicilio (con EPS asociada)**

* El usuario podrá solicitar la entrega de medicamentos a su domicilio si su EPS lo ofrece, especificando la cantidad y tipo de medicamento.

* El sistema consultará si la EPS del usuario permite la entrega a domicilio de los medicamentos solicitados.

* El usuario podrá realizar el seguimiento de las entregas solicitadas, con información sobre el estado de la solicitud (pendiente, en camino, entregado).
* Si la EPS no hace entrega a domicilio. La EPS debe traer un mensaje con infomación donde puede ir el usuarioa reclamar su medicamento.

### **Interacción con EPS (si aplica)**

* Si la EPS del usuario proporciona una API o acceso a su sistema, la aplicación podrá integrarse para obtener información sobre la disponibilidad de medicamentos y entregas a domicilio.

* La aplicación podrá verificar los datos de usuario con la EPS para garantizar que la entrega se realice correctamente.

### **Notificaciones y Alertas**

* Recordatorios automáticos para que el usuario no olvide tomar su medicación.

* Si se realizan modificaciones en la entrega a domicilio (por ejemplo, cambios en el tiempo estimado de llegada), el sistema debe notificar al usuario.
