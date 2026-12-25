# Centro de Estudio

Página personal de estudio (un solo archivo `index.html`) de un estudiante del programa Técnico Profesional en Servicio de Policía (Policía Nacional de Colombia). Tiene TDAH y le cuesta leer: textos cortos, frases separadas, botones grandes, mucho refuerzo visual. Responde siempre en español.

## Cómo trabajar
- El usuario dice los temas que le tocan y tú los agregas con estrategias de estudio. Los textos se muestran completos, no solo en audio.
- Cada tema es un objeto del arreglo `TEMAS` (se agregan antes de `/*__NUEVOS_TEMAS__*/`).
  Campos: id, u (unidad del camino), ico (ícono: ver `ICO`), titulo, materia, resumen, notaTexto, ganchos, texto[] ("|" separa frases), estrategia[{t,d}], tarjetas[{q,a}], quiz[{q,o[],c,e}], ordenes[{titulo,items}], pares[[a,b]] (para el ejercicio de unir), insignias (rangos y un-insignias), pegar:true (el usuario pega la letra).
- Memorizar al pie de la letra SOLO: oraciones, Código de Ética, saludos, himnos y artículos o definiciones de normas (pestaña Texto y huecos). Lo demás se entiende y se practica sin texto literal: lista `SIN_LITERAL`; los temas sin `texto` quedan como 'entender'.
- Regla: toda pregunta debe poder responderse con la explicación. `slidesDe` agrega al final "Datos que te van a preguntar" con lo que falte (cobertura < 60 %), y al fallar se muestra respuesta correcta, por qué (`e`) y la parte de la explicación donde está (`porque`).
- Cada lección empieza con pantallas "Aprende" (bloque `APR`: {t,d,ico,lista[],num[[cifra,texto]],col[[nombre,#color]],ins[rangos]}); si un tema no tiene, se arman solas con ENT, resumen, estrategia y tarjetas. Al escribir un tema nuevo, agrégale su entrada en `APR`.
- Luego vienen las preguntas, generadas desde quiz, tarjetas, pares, ordenes y texto (más insignias si aplica). SIN vidas: lo que se falla vuelve al final. 5 estrellas por tema (`S.lv`).
- `tipo`: 'memoria' (por defecto: pestaña Texto con frase por frase y huecos), 'entender' o 'mixto'. Los temas de entender y mixtos se definen en el bloque `ENT` (idea, simple, ejemplo, ojo, claves[]) y usan la pestaña Entender.
- No reproducir letras de himnos ni canciones: el usuario las pega desde su material (`pegar:true`, guardadas en `S.letras`).
- Las insignias de rangos son dibujos propios basados en la descripción de la Res. 3372 de 2009 (generales: estrellas de 10 puntas; superiores: barras con laurel; subalternos: barras; nivel ejecutivo: estrella + barras, y ángulos desde Intendente Jefe). No son la imagen oficial.

## Restricciones técnicas
- Un solo HTML, sin build. Solo CDNs/Google Fonts permitidos por la CSP.
- Progreso en localStorage (clave `centro-estudio-v1`) dentro de try/catch.
- `speechSynthesis` no funciona en el visor de la app de Claude; sí en un navegador normal.
- Móvil primero, modo claro/oscuro, `prefers-reduced-motion`. Rutas por hash: `#` camino, `#t-<id>` estudiar, `#l-<id>` lección, `#mixta`, `#repasar`, `#retos`, `#perfil`, `#mas`, `#jefe`.
- Diseño: paleta cobalto #2E5BFF, girasol #F5A300, verde #12A150, rojo #E5484D; letra Lexend; mascota propia (cachorro con gorra, SVG original). No usar escudos ni logos oficiales.
- Juego: XP (`XPF=0.4`), curva `cumXP=80*n*(n-1)` (el usuario pidió que cueste más subir), 15 rangos, logros, racha y batalla del jefe sin vidas (gana con 70 %). Cada práctica da XP por aciertos a la primera (el usuario quiere practicar y practicar); los bonos (estrella nueva, perfecta, jefe del día) son de una sola vez.

## Cuentas (tercer `<script>`)
- Cuentas ACTIVAS (proyecto Firebase `centro-de-estudios-ae801`, plan Spark; publicada en GitHub Pages desde `main`: https://payaresmiguel16.github.io/centro-de-estudio/). El admin ya entró. Con `NUBE_CFG=null` la página funcionaría sola, sin inicio de sesión. Con la configuración: pantalla de acceso (`#acceso`, `body.cerrado`), el usuario crea **usuario** y contraseña (por dentro `usuario@aula-estudio.app`, sin correo real), solicitud `pendiente` → aviso al admin, que **acepta** o **bloquea** en `#admin` (en Más). Bloqueado ve exactamente: "No fue posible ingresar al aula de estudios".
- Firestore: `usuarios/{uid}` {usuario, estado: pendiente|aprobado|bloqueado, creado, cambio} y `progreso/{uid}` {s: JSON de S, xp, nivel, t}. La seguridad está en `firestore.rules` (el admin es el usuario que se escribe en las reglas dentro de la consola, nunca en el repo). No poner seguridad solo en el cliente.
- Progreso por cuenta: `LS_KEY` pasa a `centro-estudio-v1-<uid>`; al entrar gana el que tenga más XP (nube o dispositivo); `save()` sube a la nube a los 2,5 s.
- Pruebas: emulador de Firebase (`firebase-tools@13`, Java 21) + `window.__NUBE_TEST={cfg,emu:true}` y rutas de Playwright que sirven el SDK. El contenido de los temas sigue siendo público (repo público).

## Verificar antes de entregar
Extraer los `<script>` y correr `node --check`; probar con Playwright que todos los temas y pestañas se pinten sin errores.

## Pendiente
- Constitución, artículos 1 al 73 (materia "Constitución Política", temas `cp-*`): texto literal de SUIN-Juriscol (oct. 2024) con tildes corregidas; art. 65 según Acto Legislativo 01 de 2025; del art. 48 solo los seis primeros párrafos (faltan las reglas de pensiones del A.L. 01 de 2005). Revisar si se promulgó la reforma del art. 48 sobre mesada 14 de docentes. No mezclar estos temas con los casos de clase.
- Fuentes ya cargadas: Reglamento de Doctrina (Res. 1528/2024), Guarnición (Res. 0242/2023), Uniformes (Res. 3372/2009), Bienestar (Res. 1572/2023) y presentación de Régimen Institucional.
- Horario de la próxima semana (el de la semana 7-13 dic ya pasó).
- Confirmar con el instructor: Decreto 113 (2022 o 2023), Decreto 0446 de 1950 citado para dos escuelas, y la diapositiva de "13 tipos de unidades" que muestra 4.
- Versión del Código de Ética ("oficiosamente" o "ilegalmente").
- Contenido diferido: "Señor de ti mismo", alfabeto radiofónico, códigos 9- y 5-.
