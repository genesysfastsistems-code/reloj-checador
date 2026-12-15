# Reloj checador KEVANIX

Control de asistencia web con modo **checador** (kiosco) y **administración**, con datos en Firebase (Firestore + Authentication) y publicado en GitHub Pages.

## Funciones
- Checador: número + clave, entrada / salida a descanso / regreso / salida automáticos, retardos, salidas anticipadas, aviso y mensajes. Funciona sin internet y sincroniza al volver.
- Administración: panel del día, empleados con foto y ficha, horarios (incluye nocturnos), eventos con corrección manual, permisos, feriados, mensajes, reportes con copia a Excel/CSV, consultas, empresa, usuarios con permisos por módulo y respaldo.

## Membresías (SaaS)
- Cada cliente es una empresa en `empresas/{id}` con plan, estado y vencimiento.
- **Panel de desarrollador** (`#dev`), solo para los correos de `DEV_EMAILS` / `firestore.rules`: empresas, cobros que extienden el vencimiento, pagos, planes, WhatsApp para avisar y renovar, suspender y entrar a una empresa para dar soporte.
- **Prueba gratis** desde la pantalla de ingreso. Al vencer, la empresa queda bloqueada (también en las reglas de Firestore) hasta que se registre un cobro.

## Configuración
1. En Firebase crea el proyecto y activa **Firestore** y **Authentication → Correo/contraseña**.
2. Agrega una **app web** y copia su `firebaseConfig` en `firebase-config.js`.
3. En **Firestore → Reglas**, pega el contenido de `firestore.rules` y publica.
4. En **Authentication → Configuración → Dominios autorizados** agrega `genesysfastsistems-code.github.io`.
5. Abre el sistema y usa **Crear cuenta del primer administrador**: se crea la empresa con datos de muestra (se borran en Respaldo → Empezar en blanco).
6. En **Usuarios**, crea un usuario solo con «Usar el checador» para la PC o tablet del reloj.

## Estructura en Firestore
- `dev/main`: nombre comercial, WhatsApp, días de prueba y planes
- `pagos`: cobros de membresías
- `usuarios/{correo}`: a qué empresa pertenece cada usuario
- `empresas/{id}`: configuración y membresía; subcolecciones `empleados`, `eventos`, `permisos`, `mensajes`

## Publicar
GitHub → Settings → Pages → Deploy from branch → `main` / root.
URL: `https://genesysfastsistems-code.github.io/reloj-checador/`
- Checador: `.../#checador` · Administración: `.../#admin`
