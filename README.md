# Viaje


FASE 1

1. Listado de 6 herramientas de Google

Gmail: Sirve para enviar, recibir y ordenar correos mediante etiquetas, filtros y respuestas automáticas. Lo usa cualquier persona, estudiante o empresa.

Google Calendar: Es una agenda online para apuntar citas, eventos que se repiten y reuniones con invitados. Ideal para equipos, estudiantes y familias.

Google Maps: Sirve para buscar sitios y crear rutas con varias paradas de ida y vuelta. Lo usan viajeros, repartidores y empresas.

Google Sheets: Es una hoja de cálculo en la nube para hacer presupuestos y usar fórmulas (como SUM o IF). Pensado para estudiantes, oficinas y equipos.

Google Tasks: Es una lista de tareas con fechas límite para no olvidar gestiones pendientes (como reservar hoteles). Útil para organizarse a nivel personal o en grupo.

Google Drive: Sirve para guardar archivos en la nube y compartirlos decidiendo quién puede verlos o editarlos. Lo usa todo tipo de usuarios y centros educativos.

1.2. Diferencia entre IMAP y POP3

Con IMAP, los correos se quedan en el servidor y todo lo que haces se sincroniza en todos tus dispositivos. Con POP3, los correos se descargan en un solo ordenador y se suelen borrar del servidor, así que no se sincronizan entre equipos.

1.3 Crear etiquetes Institut i Promocions
<img width="1920" height="1080" alt="imatge" src="https://github.com/user-attachments/assets/c68c3440-cb3e-43a4-acea-744890b69f1d" />

1.4 crear 5 filtros y etiqueta Alemania para el viaje
<img width="1920" height="1080" alt="imatge" src="https://github.com/user-attachments/assets/0d06d03b-9267-441d-bcc8-6d8174c3e3bb" />

1.5. Activar la respuesta automática de vacaciones
<img width="1920" height="1080" alt="imatge" src="https://github.com/user-attachments/assets/f9b046a6-bd71-4d35-ab29-c9d19a3d21ef" />


FASE 2

2.1. Revisar IMAP y tabla de parámetros
<img width="1920" height="1080" alt="imatge" src="https://github.com/user-attachments/assets/f484d13d-5871-410a-ab59-a31f2e23765e" />
En mi cuenta educativa de Institut Puig Castellar, el botón para activar o desactivar IMAP manualmente no aparece porque el administrador del instituto ya lo gestiona y lo deja habilitado por defecto, mientras que el acceso POP está inhabilitado.

Entrada IMAP: Servidor imap.gmail.com, puerto 993 y cifrado SSL/TLS.

Entrada POP3: Servidor pop.gmail.com, puerto 995 y cifrado SSL/TLS.

Salida SMTP: Servidor smtp.gmail.com, puerto 465 o 587 y cifrado SSL/TLS o STARTTLS.

2.2 y 2.3. Prueba de correo entre dos cuentas
<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/a07e5509-4bd8-41db-8fa9-9f357c3e2291" />

2.4. Análisis del  mensaje original (SPF, DKIM, DMARC y servidores)

Al abrir el correo de mi compañero (`wbautista@elpuig.xeill.net`) y darle a Mostra l'original, he comprobado estos datos:
<img width="1920" height="1080" alt="imatge" src="https://github.com/user-attachments/assets/bcf6f8b0-a5bf-4df9-a8df-b96249edee17" />

SPF (`PASS`): Sale que sí (`PASS` con la IP `209.85.220.41`), así que confirma que el servidor de Google que ha mandado el correo tiene permiso real para hacerlo desde el dominio del instituto.
DKIM (`PASS`): También sale bien (`PASS`), lo que asegura que nadie ha tocado ni modificado el mensaje por el camino.
DMARC (`FAIL`): Este sale fallido (`FAIL`) porque el dominio del instituto (`elpuig.xeill.net`) no tiene configurada esa regla extra en su DNS, pero el correo es totalmente real porque ya pasa tanto el SPF como el DKIM.
Servidores por los que pasa (`Received`): Mirando el código de abajo hacia arriba, el correo ha pasado por 2 servidores de Google y solo ha tardado 11 segundos en llegar: primero sale del servidor de envío (`mail-sor-f41.google.com`) y entra directo al servidor interno de Google (`mx.google.com`) que lo deja en mi bandeja de entrada.

2.5. Tabla de pruebas de correo

| N.º | Qué he probado | Cómo lo he hecho | Qué esperaba | Qué ha pasado |
| :---: | :--- | :--- | :--- | :--- |
| 1 | Etiqueta `Institut` | Mirar el menú izquierdo de Gmail | Que salga la etiqueta en verde | Sale bien y en color verde |
| 2 | Filtro `puig` | Recibir un correo con `puig` en el asunto | Que se ponga sola la etiqueta `Institut` | Se ha etiquetado solo al llegar |
| 3 | Filtro `publicitat` | Recibir un correo con `publicitat` en el texto | Que se archive y vaya directo a `Promocions` | No sale en Recibidos, va directo |
| 4 | Filtro Profesor 1 | Recibir un correo del primer profesor | Que se marque solo como importante | Sale marcado en amarillo |
| 5 | Filtro Profesor 2 | Recibir un correo del segundo profesor | Que se marque solo como importante | Sale marcado en amarillo |
| 6 | Filtro `Alemanya` | Recibir un correo con la palabra `Alemanya` | Que se le ponga la etiqueta `Alemanya` | Se ha aplicado bien |
| 7 | Respuesta vacaciones | Enviar un correo desde otra cuenta | Que devuelva el mensaje `Estic de vacances!` | Ha respondido solo al momento |
| 8 | Acceso IMAP | Entrar en *Reenviament i POP/IMAP* | Comprobar si IMAP está activado | Está activo por el dominio del centro |
| 9 | Envío entre cuentas | Enviar correo desde la cuenta de mi compañero | Que llegue a mi bandeja y pueda responder | Ha llegado y la respuesta ha vuelto |
| 10 | Cabeceras originales | Abrir *Mostra l'original* en el correo recibido | Ver el estado de SPF, DKIM y DMARC | SPF y DKIM dan `PASS`; DMARC da `FAIL` |


FASE 3 

Enlace: https://maps.app.goo.gl/aZZ5qy7C8de9rqiWA

3.1. Ruta en Google Maps
<img width="1920" height="1080" alt="imatge" src="https://github.com/user-attachments/assets/c2c57e4d-51ba-419e-b747-d6fbdcf57f57" />

Enlace: https://docs.google.com/spreadsheets/d/1tbYntYk1XkPFZl0RWwOEfXGGOuPUkv8p25CopIPBpyA/edit?usp=sharing

3.2. Hoja de cálculo con presupuesto y funciónes
<img width="1920" height="1080" alt="imatge" src="https://github.com/user-attachments/assets/3d76297d-c827-4600-bee6-a5b20c115b3e" />

3.3. Compartir la hoja de cálculo con el profesorado
<img width="1920" height="1080" alt="imatge" src="https://github.com/user-attachments/assets/39eb680e-7796-4e8d-8967-a542db0c22a9" />

3.4 y 3.5. Crear calendario y añadir eventos

Enlace: https://calendar.google.com/calendar/u/0?cid=Y19iZGVmY2UzZjYzZDcxMWEyODVmODBkM2EyYTJkMDc5MzAzNDI2NDEyMjVjYTFjNGQ4OGViYWRlZGVjNmM3Njk4QGdyb3VwLmNhbGVuZGFyLmdvb2dsZS5jb20

Dia 1
<img width="1920" height="1080" alt="imatge" src="https://github.com/user-attachments/assets/44a54e57-9dfd-4bc5-bcf2-768e3bb9c695" />

Dia 2
<img width="1920" height="1080" alt="imatge" src="https://github.com/user-attachments/assets/d212a19b-e33f-4b87-84ba-915953ed1263" />

Dia 3
<img width="1920" height="1080" alt="imatge" src="https://github.com/user-attachments/assets/4bc605cf-d1d1-478f-9a51-321f45cdb839" />

Dia 4
<img width="1920" height="1080" alt="imatge" src="https://github.com/user-attachments/assets/e76b824e-77a8-4070-9a13-babcb9100a73" />

Dia 5
<img width="1920" height="1080" alt="imatge" src="https://github.com/user-attachments/assets/87b1d529-2435-40ad-a0a8-ce4148cce28a" />

Dia 6
<img width="1920" height="1080" alt="imatge" src="https://github.com/user-attachments/assets/61c90fb6-7040-4a4b-b5c3-df9f6d0cbf96" />

Dia 7
<img width="1920" height="1080" alt="imatge" src="https://github.com/user-attachments/assets/84826a93-fa17-4f1c-bc12-3beda6080cfc" />

3.6 Lista de tareas (Google Tasks)
<img width="1920" height="1080" alt="imatge" src="https://github.com/user-attachments/assets/27e2f5e3-90e6-47c8-abee-26ada0a71f19" />

3.7. Compartir el calendario (Con William)
<img width="1920" height="1080" alt="imatge" src="https://github.com/user-attachments/assets/8e4027e0-7265-4f53-94df-d4a9763bb59f" />


Fase 4

4.1 y 4.2. Revisión de permisos y verificación en dos pasos (2FA)
<img width="1920" height="1080" alt="imatge" src="https://github.com/user-attachments/assets/6c05ccc3-34c1-41d4-9ae5-7e413bbcbf9d" />

4.3. Tabla de pruebas del calendario y viaje
### Registro de pruebas (Fase 4)

| N.º | Elemento probado | Acción realizada | Resultado esperado | Estado |
| :---: | :--- | :--- | :--- | :---: |
| 1 | Creación del calendario | Comprobar la lista de calendarios en Google Calendar | Aparece `CALENDARI_XAVI_CHURATA` creado 
| 2 | Itinerario de 7 días | Revisar vista semanal del 4 al 10 de enero de 2027 | Hay un evento diario con ubicación y descripción 
| 3 | Evento repetido con fin | Comprobar `Revisar equipatge i documentació` (21:00) | Se repite a diario y termina el 10 de enero 
| 4 | Invitado a evento | Invitar al compañero al vuelo del Día 1 | El compañero acepta la invitación (`Sí`) 
| 5 | Recordatorio previo | Revisar notificaciones del evento del Día 1 | Aviso configurado 1 día antes del viaje 
| 6 | Lista de tareas (Tasks) | Abrir panel lateral Tasks en Calendar | 3 tareas de reservas con fecha límite 
| 7 | Compartir calendario | Abrir `CALENDARI_XAVI_CHURATA` desde la cuenta del compañero | Ve todos los detalles sin poder editar 
| 8 | Ruta en Google Maps | Abrir el enlace guardado de Maps | Ruta circular Barcelona-Alemania-Barcelona 
| 9 | Presupuesto y fórmula `IF` | Revisar suma y condición en Google Sheets | Total de `1460 €` y mensaje `"Dins del pressupost"` 
| 10 | Seguridad y permisos | Revisar permisos de Sheets y 2FA en `myaccount.google.com` | Acceso solo al profesor/compañero y 2FA activo 

Pregunta final

Diferencia entre compartir con cualquier persona con el enlace  y con personas concretas.

Si compartes la hoja con cualquier persona con el enlace, cualquier persona que tenga la URL puede entrar y ver el documento sin iniciar sesión. En cambio, si compartes con personas concretas, solo pueden acceder las cuentas de Google que tú autorices por correo.

Yo he elegido personas concretas porque es mucho más seguro, mantiene la privacidad del presupuesto y evita que otra gente pueda entrar al archivo.
