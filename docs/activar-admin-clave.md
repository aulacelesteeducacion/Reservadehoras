# Activación segura de la entrada con clave de Agenda

Esta rama no debe fusionarse ni publicarse hasta configurar y validar Firebase.
El proyecto es aula-celeste; utiliza la cuenta administrativa existente, no crea otra ni cambia el rol.
1. En Firebase Authentication, identificar el UID de la cuenta que ya tiene el custom claim admin: true.
2. Configurar AGENDA_ADMIN_CONFIG mediante el prompt interactivo de `firebase functions:secrets:set AGENDA_ADMIN_CONFIG --project aula-celeste`. Introducir un JSON con los campos uid y clave, usando una clave robusta privada. No escribir valores en comandos, commits ni archivos públicos.
3. Compilar y desplegar exclusivamente la nueva función: `firebase deploy --only functions:iniciarAdminAgenda --project aula-celeste`. Verificar permisos de firma de tokens del servicio y App Check para el dominio.
4. Probar desde una sesión de administrador: clave incorrecta, correcta, acceso a reservas y cierre de sesión. Verificar que usuarios públicos no leen reservas privadas ni el documento de limitación.
5. Solo tras confirmar el backend y el flujo de login, fusionar la rama y verificar GitHub Pages y el dominio de Aula Celeste. Conservar temporalmente la entrada anterior como vía de reversión (revertir el commit del HTML si es necesario).
La función limita intentos a cinco errores por quince minutos globalmente; esto también puede causar bloqueo temporal por terceros. No modificar reglas ni datos de reservas.
