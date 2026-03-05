### **Interfaz de Usuario**

* La aplicación debe ser fácil de usar, con una interfaz clara y accesible en dispositivos móviles y de escritorio.

* <html>
<body>
<!--StartFragment--><p data-start="357" data-end="691">La aplicación deberá mostrar al usuario diferentes listas relacionadas con la gestión de sus medicamentos. La información debe presentarse de forma <strong data-start="505" data-end="545">clara, ordenada y fácil de consultar</strong>, permitiendo al usuario identificar rápidamente qué medicamento debe tomar, en qué horario y qué recordatorios o notificaciones tiene pendientes.</p>
<p data-start="693" data-end="772">A continuación se especifica la información que deberá mostrarse en cada lista:</p>
<hr data-start="774" data-end="777">
<h1 data-section-id="18le5oy" data-start="779" data-end="805">1. Lista de Medicamentos</h1>
<p data-start="807" data-end="879">Esta sección mostrará todos los medicamentos registrados por el usuario.</p>
<p data-start="881" data-end="934">Cada elemento de la lista deberá incluir como mínimo:</p>
<ul data-start="936" data-end="1406">
<li data-section-id="1a728ee" data-start="936" data-end="964">
<p data-start="938" data-end="964"><strong data-start="938" data-end="964">Nombre del medicamento</strong></p>
</li>
<li data-section-id="16q9xf3" data-start="965" data-end="1007">
<p data-start="967" data-end="1007"><strong data-start="967" data-end="976">Dosis</strong> (ej. 500 mg, 1 tableta, 10 ml)</p>
</li>
<li data-section-id="gaimr2" data-start="1008" data-end="1077">
<p data-start="1010" data-end="1077"><strong data-start="1010" data-end="1033">Tipo de medicamento</strong> (tableta, cápsula, jarabe, inyección, etc.)</p>
</li>
<li data-section-id="1xchdl6" data-start="1078" data-end="1140">
<p data-start="1080" data-end="1140"><strong data-start="1080" data-end="1105">Frecuencia de consumo</strong> (ej. cada 8 horas, una vez al día)</p>
</li>
<li data-section-id="404c68" data-start="1141" data-end="1178">
<p data-start="1143" data-end="1178"><strong data-start="1143" data-end="1178">Fecha de inicio del tratamiento</strong></p>
</li>
<li data-section-id="15r5v5b" data-start="1179" data-end="1234">
<p data-start="1181" data-end="1234"><strong data-start="1181" data-end="1222">Fecha de finalización del tratamiento</strong> (si aplica)</p>
</li>
<li data-section-id="r5upal" data-start="1235" data-end="1269">
<p data-start="1237" data-end="1269"><strong data-start="1237" data-end="1269">Indicaciones médicas o notas</strong></p>
</li>
<li data-section-id="l5yxug" data-start="1270" data-end="1328">
<p data-start="1272" data-end="1328"><strong data-start="1272" data-end="1298">Estado del medicamento</strong> (activo, finalizado, pausado)</p>
</li>
<li data-section-id="1j84zu1" data-start="1329" data-end="1406">
<p data-start="1331" data-end="1406"><strong data-start="1331" data-end="1365">Icono o imagen del medicamento</strong> (opcional para facilitar identificación)</p>
</li>
</ul>
<p data-start="1408" data-end="1433">Ejemplo de visualización:</p>
<ul data-start="1435" data-end="1556">
<li data-section-id="1i47ffn" data-start="1435" data-end="1495">
<p data-start="1437" data-end="1495">Paracetamol – 500 mg – Cada 8 horas – Tratamiento activo</p>
</li>
<li data-section-id="1izdt1q" data-start="1496" data-end="1556">
<p data-start="1498" data-end="1556">Amoxicilina – 1 cápsula – Cada 12 horas – Hasta 10/04/2026</p>
</li>
</ul>
<hr data-start="1558" data-end="1561">
<h1 data-section-id="1eqjrd7" data-start="1563" data-end="1585">2. Lista de Horarios</h1>
<p data-start="1587" data-end="1663">Esta sección mostrará los horarios programados para la toma de medicamentos.</p>
<p data-start="1665" data-end="1694">Cada registro deberá mostrar:</p>
<ul data-start="1696" data-end="1984">
<li data-section-id="bc1t64" data-start="1696" data-end="1717">
<p data-start="1698" data-end="1717"><strong data-start="1698" data-end="1717">Hora programada</strong></p>
</li>
<li data-section-id="1gafp0b" data-start="1718" data-end="1755">
<p data-start="1720" data-end="1755"><strong data-start="1720" data-end="1755">Nombre del medicamento asociado</strong></p>
</li>
<li data-section-id="nznqem" data-start="1756" data-end="1775">
<p data-start="1758" data-end="1775"><strong data-start="1758" data-end="1775">Dosis a tomar</strong></p>
</li>
<li data-section-id="10p8un6" data-start="1776" data-end="1804">
<p data-start="1778" data-end="1804"><strong data-start="1778" data-end="1804">Frecuencia del horario</strong></p>
</li>
<li data-section-id="pndion" data-start="1805" data-end="1870">
<p data-start="1807" data-end="1870"><strong data-start="1807" data-end="1835">Día o días de aplicación</strong> (todos los días, días específicos)</p>
</li>
<li data-section-id="1l5w1fl" data-start="1871" data-end="1924">
<p data-start="1873" data-end="1924"><strong data-start="1873" data-end="1895">Estado del horario</strong> (pendiente, tomado, omitido)</p>
</li>
<li data-section-id="fs9fk7" data-start="1925" data-end="1984">
<p data-start="1927" data-end="1984"><strong data-start="1927" data-end="1961">Indicador visual de proximidad</strong> (ej. próximo, vencido)</p>
</li>
</ul>
<p data-start="1986" data-end="1994">Ejemplo:</p>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Hora | Medicamento | Dosis | Estado
-- | -- | -- | --
08:00 | Paracetamol | 1 tableta | Pendiente
14:00 | Amoxicilina | 1 cápsula | Tomado

</div></div>
<hr data-start="2166" data-end="2169">
<h1 data-section-id="16byokp" data-start="2171" data-end="2198">3. Lista de Recordatorios</h1>
<p data-start="2200" data-end="2307">Esta sección mostrará los recordatorios configurados para alertar al usuario sobre la toma de medicamentos.</p>
<p data-start="2309" data-end="2342">Cada recordatorio deberá incluir:</p>
<ul data-start="2344" data-end="2652">
<li data-section-id="1a728ee" data-start="2344" data-end="2372">
<p data-start="2346" data-end="2372"><strong data-start="2346" data-end="2372">Nombre del medicamento</strong></p>
</li>
<li data-section-id="1v9egdu" data-start="2373" data-end="2400">
<p data-start="2375" data-end="2400"><strong data-start="2375" data-end="2400">Hora del recordatorio</strong></p>
</li>
<li data-section-id="1rsc69s" data-start="2401" data-end="2471">
<p data-start="2403" data-end="2471"><strong data-start="2403" data-end="2431">Mensaje del recordatorio</strong> (ej. "Es hora de tomar tu medicamento")</p>
</li>
<li data-section-id="2f6tnq" data-start="2472" data-end="2532">
<p data-start="2474" data-end="2532"><strong data-start="2474" data-end="2498">Tipo de recordatorio</strong> (sonido, vibración, notificación)</p>
</li>
<li data-section-id="1y547mo" data-start="2533" data-end="2599">
<p data-start="2535" data-end="2599"><strong data-start="2535" data-end="2566">Frecuencia del recordatorio</strong> (diario, semanal, personalizado)</p>
</li>
<li data-section-id="6l6nrr" data-start="2600" data-end="2652">
<p data-start="2602" data-end="2652"><strong data-start="2602" data-end="2629">Estado del recordatorio</strong> (activo / desactivado)</p>
</li>
</ul>
<p data-start="2654" data-end="2662">Ejemplo:</p>
<ul data-start="2664" data-end="2789">
<li data-section-id="jwpsb8" data-start="2664" data-end="2723">
<p data-start="2666" data-end="2723">Recordatorio – Paracetamol – 08:00 AM – Diario – Activo</p>
</li>
<li data-section-id="17cotts" data-start="2724" data-end="2789">
<p data-start="2726" data-end="2789">Recordatorio – Vitamina C – 09:00 AM – Lunes a Viernes – Activo</p>
</li>
</ul>
<hr data-start="2791" data-end="2794">
<h1 data-section-id="1cc265u" data-start="2796" data-end="2824">4. Lista de Notificaciones</h1>
<p data-start="2826" data-end="2941">Esta sección mostrará las notificaciones generadas por la aplicación relacionadas con medicamentos y recordatorios.</p>
<p data-start="2943" data-end="2976">Cada notificación deberá mostrar:</p>
<ul data-start="2978" data-end="3263">
<li data-section-id="72ypax" data-start="2978" data-end="3009">
<p data-start="2980" data-end="3009"><strong data-start="2980" data-end="3009">Título de la notificación</strong></p>
</li>
<li data-section-id="k7kcb5" data-start="3010" data-end="3037">
<p data-start="3012" data-end="3037"><strong data-start="3012" data-end="3037">Mensaje o descripción</strong></p>
</li>
<li data-section-id="c1ccf8" data-start="3038" data-end="3079">
<p data-start="3040" data-end="3079"><strong data-start="3040" data-end="3067">Medicamento relacionado</strong> (si aplica)</p>
</li>
<li data-section-id="1gqips6" data-start="3080" data-end="3117">
<p data-start="3082" data-end="3117"><strong data-start="3082" data-end="3117">Fecha y hora de la notificación</strong></p>
</li>
<li data-section-id="1phab71" data-start="3118" data-end="3212">
<p data-start="3120" data-end="3212"><strong data-start="3120" data-end="3144">Tipo de notificación</strong> (recordatorio de toma, medicamento omitido, tratamiento finalizado)</p>
</li>
<li data-section-id="ggzj6t" data-start="3213" data-end="3263">
<p data-start="3215" data-end="3263"><strong data-start="3215" data-end="3244">Estado de la notificación</strong> (leída / no leída)</p>
</li>
</ul>
<p data-start="3265" data-end="3274">Ejemplos:</p>
<ul data-start="3276" data-end="3456">
<li data-section-id="1adovqs" data-start="3276" data-end="3322">
<p data-start="3278" data-end="3322">"Hora de tomar Paracetamol" – Hoy 08:00 AM</p>
</li>
<li data-section-id="16tczsj" data-start="3323" data-end="3403">
<p data-start="3325" data-end="3403">"Medicamento omitido" – No registraste la toma de Amoxicilina – Hoy 02:00 PM</p>
</li>
<li data-section-id="1sa6vim" data-start="3404" data-end="3456">
<p data-start="3406" data-end="3456">"Tratamiento finalizado" – Ibuprofeno – 01/03/2026</p></li></ul><!--EndFragment-->
</body>
</html>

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
