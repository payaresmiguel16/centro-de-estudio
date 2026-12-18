# Centro de Estudio

Página personal de estudio (un solo archivo `index.html`) de un estudiante del programa Técnico Profesional en Servicio de Policía (Policía Nacional de Colombia). Tiene TDAH y le cuesta leer: textos cortos, frases separadas, botones grandes, mucho refuerzo visual. Responde siempre en español.

## Cómo trabajar
- El usuario dice los temas que le tocan y tú los agregas con estrategias de estudio. Los textos se muestran completos, no solo en audio.
- Cada tema es un objeto del arreglo `TEMAS` (se agregan antes de `/*__NUEVOS_TEMAS__*/`).
  Campos: id, u (unidad), titulo, materia, resumen, notaTexto, ganchos, texto[] ("|" separa frases), estrategia[{t,d}], tarjetas[{q,a}], quiz[{q,o[],c,e}], ordenes[{titulo,items}], insignias (solo 'rangos'), pegar:true (el usuario pega la letra).
- `tipo`: 'memoria' (por defecto: pestaña Texto con frase por frase y huecos), 'entender' o 'mixto'. Los temas de entender y mixtos se definen en el bloque `ENT` (idea, simple, ejemplo, ojo, claves[]) y usan la pestaña Entender.
- No reproducir letras de himnos ni canciones: el usuario las pega desde su material (`pegar:true`, guardadas en `S.letras`).
- Las insignias de rangos son dibujos propios, no oficiales.

## Restricciones técnicas
- Un solo HTML, sin build. Solo CDNs/Google Fonts permitidos por la CSP.
- Progreso en localStorage (clave `centro-estudio-v1`) dentro de try/catch.
- `speechSynthesis` no funciona en el visor de la app de Claude; sí en un navegador normal.
- Móvil primero, modo claro/oscuro, `prefers-reduced-motion`. Rutas por hash: `#t-<id>`, `#jefe`.
- Juego: XP (`XPF=0.4`), 15 rangos, logros, racha y batalla del jefe. Los premios son de una sola vez para evitar abusos.

## Verificar antes de entregar
Extraer los `<script>` y correr `node --check`; probar con Playwright que todos los temas y pestañas se pinten sin errores.

## Pendiente
- Horario de la próxima semana (el de la semana 7-13 dic ya pasó).
- Confirmar con el instructor: Decreto 113 (2022 o 2023), Decreto 0446 de 1950 citado para dos escuelas, y la diapositiva de "13 tipos de unidades" que muestra 4.
- Versión del Código de Ética ("oficiosamente" o "ilegalmente").
- Contenido diferido: "Señor de ti mismo", alfabeto radiofónico, códigos 9- y 5-.
