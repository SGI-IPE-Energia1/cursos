# Capacitación · Cursos online

Web de un solo `index.html` (sin instalación) para que los operarios hagan cursos desde el **celular o la computadora**, rindan una evaluación y obtengan su **certificado de aprobación**. El administrador ve quién aprobó, con qué puntaje y quién tiene cursos pendientes.

## Cómo entran
- **Usuario:** nombre y apellido (sin importar mayúsculas ni tildes). Ej.: `Juan Pérez`
- **Contraseña:** su DNI (con o sin puntos).
- **Administrador:** usuario `admin`.

## Qué hace cada rol
**Empleado** (pantalla simple, solo «Mis cursos»): lee el material o mira el video → rinde la evaluación → ve su puntaje → si aprueba, abre su certificado (se imprime o se guarda como PDF desde el celular o la PC). Si no aprueba, repasa y reintenta.

**Administrador:**
- **Panel**: avisos de cursos pendientes / plazos vencidos y resultados nuevos desde su último ingreso.
- **Pendientes y avisos**: quién no hizo o no aprobó cada curso; arma el mensaje y lo manda por correo o lo copia para WhatsApp.
- **Estadísticas**: aprobados, puntaje, intentos, fecha, por curso y por empleado; certificados; exporta a CSV.
- **Cursos**: crea cursos con texto, video (YouTube) y enlaces (PDF en Drive, etc.), puntaje mínimo, fecha límite, a quién se asigna (si no marca a nadie, a todos) y la evaluación.
- **Empleados**: carga masiva pegando `Nombre Apellido; DNI; email` (se puede copiar desde Excel).

La evaluación se escribe en texto: pregunta, opciones una por línea, la correcta con `*` adelante, y una línea en blanco entre preguntas.

## Modo local y modo nube
- **Local** (por defecto, mientras `firebase-config.js` esté vacío): datos solo en ese navegador. Sirve para probar. Administrador `admin` / `admin123`; empleado de ejemplo `Juan Pérez` / `30111222`.
- **Nube** (Firebase, gratis): todos comparten los datos. **Es lo que necesitan los operarios**, porque cada uno entra desde su propio teléfono.

### Activar la nube
1. console.firebase.google.com → Agregar proyecto (sin Analytics).
2. Compilación → Authentication → Comenzar → Correo electrónico/contraseña → Habilitar.
3. Authentication → Usuarios → Agregar usuario: `admin@cursos.app` con una clave de 6 o más caracteres (esa será la contraseña del administrador).
4. Compilación → Firestore Database → Crear base de datos (modo producción) → pestaña Reglas → pegar el contenido de `firestore.rules` → Publicar.
5. Configuración del proyecto → Tus apps → Web (</>) → copiar el objeto `firebaseConfig` y pegarlo en `firebase-config.js` como `export default { ... };`.
6. Publicar la web (ver abajo) y, en Authentication → Configuración → Dominios autorizados, agregar el dominio donde quede publicada.
7. Entrar como `admin` → Empleados → pegar la lista. Compartir el link con los operarios.

## Publicar
- **GitHub Pages**: Settings → Pages → Branch `main` / root. Queda en `https://<usuario>.github.io/<repo>/`.
- **Firebase Hosting**: `firebase init hosting` y `firebase deploy`.

Los operarios pueden agregar el link a la pantalla de inicio del celular.

## Límites a tener en cuenta
- La contraseña es el DNI, así que quien conozca el DNI de un compañero podría entrar como él. Los empleados no pueden cambiarla (para que siga siendo su DNI).
- Las respuestas correctas se guardan cifradas (hash) y las reglas impiden que un empleado vea datos de otros, pero la evaluación se corrige en el navegador: un usuario con conocimientos técnicos podría falsear su propio resultado. Para un control estricto haría falta un servidor.
- No hay envío automático de correos (requeriría un servidor o Cloud Functions, plan de pago): los avisos al administrador son en pantalla y el recordatorio a los pendientes se arma con un clic para correo o WhatsApp.
- No se suben archivos a la app (Firebase Storage es de pago): el material va como texto, video de YouTube o enlaces (Drive, etc.).
- Borrar un empleado quita su acceso, pero su cuenta de Firebase queda en la consola (se puede borrar ahí).
