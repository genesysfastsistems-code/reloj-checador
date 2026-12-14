# Reloj checador KEVANIX

Control de asistencia web con modo **checador** (kiosco) y **administración**, con datos en Firebase (Firestore + Authentication) y publicado en GitHub Pages.

## Funciones
- Checador: número + clave, entrada / salida a descanso / regreso / salida automáticos, retardos, salidas anticipadas, aviso y mensajes. Funciona sin internet y sincroniza al volver.
- Administración: panel del día, empleados con foto y ficha, horarios (incluye nocturnos), eventos con corrección manual, permisos, feriados, mensajes, reportes con copia a Excel/CSV, consultas, empresa, usuarios con permisos por módulo y respaldo.

## Configuración
1. En Firebase crea el proyecto y activa **Firestore** y **Authentication → Correo/contraseña**.
2. Agrega una **app web** y copia su `firebaseConfig` en `firebase-config.js`.
3. En **Firestore → Reglas**, pega el contenido de `firestore.rules` y publica.
4. En **Authentication → Configuración → Dominios autorizados** agrega `genesysfastsistems-code.github.io`.
5. Abre el sistema y usa **Crear cuenta del primer administrador**: se crea la empresa con datos de muestra (se borran en Respaldo → Empezar en blanco).
6. En **Usuarios**, crea un usuario solo con «Usar el checador» para la PC o tablet del reloj.

## Estructura en Firestore
- `config/main`: empresa, configuración, aviso, horarios, parámetros, feriados y usuarios
- `empleados`, `eventos`, `permisos`, `mensajes`

## Publicar
GitHub → Settings → Pages → Deploy from branch → `main` / root.
URL: `https://genesysfastsistems-code.github.io/reloj-checador/`
- Checador: `.../#checador` · Administración: `.../#admin`
