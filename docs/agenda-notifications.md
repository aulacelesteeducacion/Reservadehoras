# Aviso de nueva cita por correo
El origen de verdad es Firestore, colección reservas_privadas. La función
avisarNuevaCita se activa después de que se crea la reserva y no cambia sus datos.
Envía a aulaceleste.educacion@gmail.com exclusivamente fecha/hora y enlace a agenda.
Requiere desplegar en el proyecto Firebase existente, configurar RESEND_API_KEY como
Secret Manager, definir RESEND_FROM con remitente verificado y revisar cuota y plan.
No adjuntar una clave al repositorio ni habilitar planes de pago sin autorización.
Validar primero en emulador con fetch simulado; después comprobar entrega de una
cita de prueba con autorización del administrador.
