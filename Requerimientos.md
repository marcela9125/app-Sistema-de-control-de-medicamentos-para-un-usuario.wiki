### **Interfaz de Usuario**

* La aplicación debe ser fácil de usar, con una interfaz clara y accesible en dispositivos móviles y de escritorio.

* La aplicación debe mostrar la lista de medicamentosz, horarios, recordatorios y notificaciones de manera clara y ordenada.

### **Perfil de Usuario**

* El sistema permitirá que los usuarios se registren con datos personales como nombre, dirección, EPS y otros datos relevantes.

* Los usuarios deberán autenticarse para acceder a sus registros de medicamentos, historial, y configuraciones.

* El sistema debe permitir la recuperación de contraseñas en caso de olvido.

### **Gestión de Medicamentos**

* El usuario podrá ingresar los medicamentos que está tomando, con detalles como nombre, dosis, frecuencia, y horario de toma.

* Permitir la modificación de los medicamentos registrados, como el cambio de dosis o horarios.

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
