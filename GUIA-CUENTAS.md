# Cómo activar las cuentas (usuario, contraseña y administrador)

Cada persona crea su usuario y su contraseña. La solicitud le llega al administrador, que la **acepta** o la **bloquea**. Si alguien está bloqueado, ve el mensaje: *No fue posible ingresar al aula de estudios*.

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
   (Por dentro, la página usa "correo y contraseña", pero tus compañeros solo escriben un usuario.)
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
4. Busca `USUARIO_DEL_ADMINISTRADOR` y cámbialo por **el usuario que vas a usar tú**, en minúsculas. Por ejemplo: `miguel.admin`.
   - Ese usuario será la cuenta de administrador.
   - Ponlo solo aquí en Firebase, no en el repositorio, porque el repositorio es público.
5. Toca **Publicar**.

## Paso 6. Tu primera entrada como administrador

Hazlo cuando yo te confirme que la página ya tiene tu configuración.

1. Abre la página y toca **Crear usuario**.
2. Escribe **el mismo usuario del paso 5** y una contraseña.
3. Entras directo como administrador.

Hazlo apenas publiques las reglas, antes de pasarle el enlace a nadie. Así nadie más puede quedarse con ese usuario.

---

## Cómo se usa

**Tus compañeros:**
1. Abren el enlace y tocan **Crear usuario**.
2. Ven "Solicitud enviada" hasta que tú los aceptes.
3. Cuando los aceptas, la página se les abre sola.

**Tú, como administrador:**
1. Cuando llega una solicitud, te sale el aviso "Nueva solicitud de acceso" y un punto rojo en **Más**.
2. En **Más**, abre **Administrar compañeros**. Ahí ves las pestañas Solicitudes, Aceptados y Bloqueados.

| Botón | Qué pasa |
|---|---|
| Aceptar | La persona entra a estudiar. |
| Bloquear | No entra. Ve "No fue posible ingresar al aula de estudios". Si ya estaba dentro, sale al instante. |
| Desbloquear | Vuelve a entrar. |

Para bloquear hay que tocar dos veces, así no se hace por error.

**El progreso** (XP, estrellas, racha) se guarda en la cuenta de cada persona. Si cambia de celular, lo encuentra igual. Como administrador, ves el XP y el rango de cada compañero.

**Si alguien olvida su contraseña,** como no hay correo, no se puede recuperar: tiene que crear otro usuario y tú lo aceptas. Si quieres, puedes bloquear el usuario viejo.

## Qué protege y qué no

- **Protege de verdad:** las reglas de Firebase revisan cada petición en el servidor.
  - Nadie puede aceptarse solo, ni ver los datos o el progreso de otro.
  - Una cuenta bloqueada no puede guardar ni leer nada, aunque modifique la página.
- **No protege el texto de estudio:** el contenido de los temas está dentro del archivo de la página, y el repositorio de GitHub es público. Alguien que sepa leer código podría ver ese texto sin cuenta.
  - Si algún día necesitas protegerlo también, se puede mover a la base de datos.

## Costo

El plan gratuito de Firebase (Spark) alcanza de sobra para un curso: hasta 50.000 lecturas y 20.000 escrituras al día. No pide tarjeta.
