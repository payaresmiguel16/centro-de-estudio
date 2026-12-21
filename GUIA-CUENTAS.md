# Cómo activar las cuentas (usuario, contraseña y administrador)

La página ya trae todo lo necesario para las cuentas. Solo falta conectarla a **Firebase**, un servicio gratuito de Google.

Son 6 pasos. Te toma unos 15 minutos.

---

## Paso 1. Crea el proyecto

1. Entra a **console.firebase.google.com** con tu cuenta de Google.
2. Toca **Crear un proyecto**.
3. Ponle de nombre `centro-de-estudio`.
4. Cuando te pregunte por **Google Analytics**, desactívalo. No hace falta.
5. Toca **Crear proyecto**.

## Paso 2. Registra la página web

1. En el inicio del proyecto, toca el ícono **`</>`** (Web).
2. Ponle de apodo `pagina`. **No** marques "Firebase Hosting".
3. Toca **Registrar app**.
4. Aparece un bloque que empieza con `const firebaseConfig = {`.
5. **Copia ese bloque y pégamelo en el chat.**
   - No es una contraseña: Google lo diseñó para que vaya dentro de la página.
   - La seguridad la ponen las reglas del paso 5.

## Paso 3. Activa el inicio de sesión con correo

1. En el menú de la izquierda, entra a **Compilación > Authentication** y toca **Comenzar**.
2. En **Método de acceso**, elige **Correo electrónico/contraseña**.
3. Activa el primer interruptor y toca **Guardar**.
4. Ve a la pestaña **Configuración**, luego **Dominios autorizados**, y toca **Agregar dominio**.
5. Escribe `payaresmiguel16.github.io` y guarda.

## Paso 4. Crea la base de datos

1. En el menú, entra a **Compilación > Firestore Database** y toca **Crear base de datos**.
2. Ubicación: elige `southamerica-east1 (São Paulo)`, que es la más cercana.
3. Elige **Iniciar en modo de producción** y toca **Crear**.

## Paso 5. Pega las reglas de seguridad

1. Dentro de Firestore, abre la pestaña **Reglas**.
2. Borra todo lo que haya.
3. Pega el contenido del archivo `firestore.rules`, que está en este repositorio.
4. Busca `CORREO_DEL_ADMINISTRADOR` y cámbialo por **tu correo, en minúsculas**.
   - Ese correo será la cuenta de administrador.
   - Ponlo solo aquí en Firebase, no en el repositorio, porque el repositorio es público.
5. Toca **Publicar**.

## Paso 6. Tu primera entrada como administrador

Hazlo cuando yo te confirme que la página ya tiene tu configuración.

1. Abre la página y toca **Pedir acceso**.
2. Escribe tu nombre, **el mismo correo del paso 5** y una contraseña.
3. Te llega un correo para confirmar tu dirección. Ábrelo y toca el enlace. Si no lo ves, revisa Spam.
4. Vuelve a la página y toca **Ya confirmé mi correo**.
5. Entras como administrador.

---

## Cómo se usa

**Tus compañeros:**
1. Abren el enlace y tocan **Pedir acceso**.
2. Ven "Solicitud enviada" hasta que tú los apruebes.
3. Cuando los apruebas, la página se les abre sola.

**Tú, como administrador:**
1. En **Más**, abre **Administrar compañeros**. El punto rojo te avisa cuando hay solicitudes nuevas.
2. Ahí ves las pestañas Pendientes, Aprobados, Denegados y Bloqueados.

| Botón | Qué pasa |
|---|---|
| Aprobar | La persona entra a estudiar. |
| Denegar | No entra, pero puede volver a pedir acceso. |
| Bloquear | Sale de la página al instante y no puede volver a pedir. |
| Desbloquear | Vuelve a entrar. |

Para denegar o bloquear hay que tocar dos veces, así no se hace por error.

**El progreso** (XP, estrellas, racha) se guarda en la cuenta de cada persona. Si cambia de celular, lo encuentra igual. Como administrador, ves el XP y el rango de cada compañero.

**Si alguien olvida su contraseña,** toca "Olvidé mi contraseña" y le llega un correo para cambiarla.

## Qué protege y qué no

- **Protege de verdad:** las reglas de Firebase revisan cada petición en el servidor.
  - Nadie puede aprobarse solo, ni ver los datos o el progreso de otro.
  - Una cuenta bloqueada no puede guardar ni leer nada, aunque modifique la página.
- **No protege el texto de estudio:** el contenido de los temas está dentro del archivo de la página, y el repositorio de GitHub es público. Alguien que sepa leer código podría ver ese texto sin cuenta.
  - Si algún día necesitas protegerlo también, se puede mover a la base de datos.

## Costo

El plan gratuito de Firebase (Spark) alcanza de sobra para un curso: hasta 50.000 lecturas y 20.000 escrituras al día. No pide tarjeta.
