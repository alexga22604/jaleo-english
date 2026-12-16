# JALEO ENGLISH: contexto del proyecto

Este archivo resume el chat donde se creó la app, para seguir trabajando en Claude Code.

## Qué es

Una PWA de la marca personal **Jaleo** (la misma de JaleoGym, la app de gimnasio de Alejandro, repo privado `alexga22604/JALEOGYM`). Sirve para repasar cada día el vocabulario de inglés que le cuesta mientras prepara el **B2 de Cambridge** (ahora tiene el B1). Funciona como Duolingo, con repetición espaciada.

## Cómo surgió (resumen del chat, 6-12-2026)

1. Alejandro hacía ejercicios del B2 (key word transformations y un reading sobre Alfred Brendel) y preguntaba palabras sueltas: taught, glimpse, seldom, pupil, subtlety, led, hurdle, huerto, puesto de comida…
2. Pidió una app para el móvil que le recordara esas palabras cada día y le obligara a escribirlas, al estilo de Duolingo. Cada palabra tenía que volver varios días hasta que, hacia el 5.º acierto, ya no hiciera falta.
3. Hubo una primera versión dentro de Claude («Repaso B2», con base de datos del artifact) que **se descartó**.
4. Después pidió:
   - un diseño tipo caricatura con un toque personal, en la línea de la marca Jaleo;
   - poder instalarla en el móvil como JaleoGym;
   - palabras en **orden aleatorio**;
   - **poder parar cuando quiera**, quedando guardado lo que lleva;
   - que al **añadir una palabra** le dé el significado y algún ejemplo;
   - que **abra rápido**.
5. Eligió **PWA propia** (en vez de seguir dentro de Claude): abre al instante y funciona sin conexión. A cambio, Claude no puede añadirle palabras desde el chat y los datos se quedan en el móvil.

## Estado actual

- La app está terminada y probada con Playwright en un viewport de móvil (390×844), sin errores de JS.
- Vista previa (sin service worker): https://claude.ai/artifact/4bZRxbfnR7tJstbRTFamX7
- **Pendiente:** publicarla. El plan es usar GitHub Pages:
  1. Crear el repo público y vacío `alexga22604/jaleo-english`.
  2. Subir todo lo de esta carpeta a la raíz.
  3. En Settings → Pages, elegir «Deploy from a branch», rama `main`, carpeta `/ (root)`.
  4. En el iPhone, abrir `https://alexga22604.github.io/jaleo-english/` en Safari y elegir Compartir → «Añadir a pantalla de inicio».

## Archivos

| Archivo | Qué hace |
| --- | --- |
| `index.html` | Toda la app: HTML, CSS y JS en línea, sin dependencias ni fuentes externas (por eso abre rápido). |
| `sw.js` | Service worker: primero la caché y luego actualiza en segundo plano. **Sube `VERSION` en cada cambio.** No cachea peticiones de otros dominios (APIs). |
| `manifest.webmanifest` | Nombre «JALEO ENGLISH», short_name «JALEO EN», standalone, colores #080808. |
| `icons/` | Iconos 192, 512, maskable-512, apple-touch-180 y favicons 32/48. Se generaron con `rsvg-convert` desde SVG con la fuente Archivo Black. |
| `README.md` | Instrucciones de publicación. |

## Diseño (marca Jaleo)

- Sale de los tokens de JaleoGym (`web/src/styles/tokens.css`): fondo `#080808`, superficies `#1b1b1d / #242427 / #2e2e32`, texto `#f2f2f2`, texto secundario `#a1a1a6`.
- Acento: **azul** desde el 9-12-2026 (antes rojo; se giró el tono en OKLCH manteniendo luminosidad): `#508bfd`, botones `#276efb` con sombra 3D `#1443a0`. Las variables CSS se siguen llamando `--red`, `--red2`, `--redd`. El rojo solo queda en el fallo (`--ko`). Verde `#2fbf5b` para acierto y dorado `#ffc23d` para racha y etiquetas.
- Icono: cuadrado negro con marco de degradado azul (como el logo de JaleoGym), la mascota y «JALEO» en blanco con «ENGLISH» en azul debajo.
- **Mascota:** un bocadillo de diálogo azul en caricatura, con ojos grandes, cejas y boca. Está en SVG en línea con tres caras: `#m` (normal), `#mwow` (acierto) y `#msad` (fallo, con lagrimita).
- `touch-action: manipulation` en todo para quitar el zoom por doble toque (13-12-2026); el zoom con dos dedos sigue funcionando.
- Tipografía del sistema redondeada (`ui-rounded`, SF Pro Rounded), sin descargas.
- Botones gruesos con sombra inferior y se usa con una mano. Barra de pestañas abajo: Inicio, Añadir y Mis palabras. Respeta las safe areas del iPhone.
- **Preferencia de Alejandro:** en los HTML/PHP que se le generen, poner siempre `lang="en"` en `<html>`.

## Lógica

- **Datos:** `localStorage['jaleo-english-v1']` = `{ words: [...], stats: { xp, streak, best, lastDay, dayXp, day } }`.
- **Palabra:** `{ id, en, es, ex, box (0-5), due 'YYYY-MM-DD', added, ok, ko, mastered, alt?, altAt? }` (`alt`: significados extra aceptados). En `en` caben varias respuestas válidas separadas por `/`.
- **Repetición espaciada:** si acierta a la primera, `box + 1` y `due = hoy + INT[box-1]`, con `INT = [1, 1, 2, 3, 5]` días. Con `box = 5` la palabra queda `mastered` y deja de salir. Si falla, baja un nivel (`box - 1`, mínimo 0; desde el 12-12-2026, antes volvía a 0), vuelve mañana y además se repite al final de la sesión con el ejercicio de su nuevo nivel.
- **Sesión:** primero las palabras que tocan hoy, **barajadas**. Cuando se acaban, una pantalla pregunta si sigue o para. El «repaso libre» saca palabras de una baraja barajada (primero las que no han salido en la sesión) y no repite ninguna hasta agotarla (desde el 13-12-2026; antes era azar puro y se repetían mucho): un acierto da 5 XP y no cambia el nivel; un fallo baja la palabra a nivel 1 y la deja para mañana.
- **Parar:** la ✕ termina en cualquier momento. Todo se guarda en cada respuesta.
- **Ejercicio (dificultad creciente desde el 12-12-2026):** nivel 0, elige entre 4 palabras de su lista (si hay al menos 4; si no, pasa al de nivel 1); nivel 1, «¿Cómo se escribe?», elige la grafía correcta entre erratas creíbles (`misspell`/`lookalikes`: dobles letras, grafías inglesas, vocales, letras cambiadas, y alguna palabra parecida de su lista); nivel 2, ordena las letras (fichas); niveles 3 y 4 (en pantalla «Nivel 4/5» y «5/5», porque la etiqueta muestra `box + 1` desde el 16-12-2026), **¿qué significa?**: sale la palabra en inglés y escribe en español su significado (antes aquí se escribía la palabra en inglés; ese ejercicio solo queda si la palabra no tiene significado guardado). La corrección (`senses`/`meaningMatch`) parte `es` por `/ , ; o`, quita los paréntesis y las palabras vacías, ignora tildes, acepta erratas, la misma raíz (enseñar/enseñado) y respuestas parciales. Si no coincide, pide una vez a MyMemory más traducciones y las guarda en `w.alt`. Tras responder enseña el significado completo, y si lo marca mal hay un botón «Mi respuesta también valía» que deshace el fallo y guarda esa respuesta en `w.alt`. Al escribir en inglés acepta una errata (Levenshtein 1) si la palabra tiene más de 3 letras, y lo avisa. Ignora mayúsculas, tildes y puntuación.
- **XP y racha:** 10 XP por acierto a la primera y 5 en el resto. La racha sube con el primer acierto del día. La meta diaria es 50 XP.
- **Pronunciación:** `speechSynthesis` en en-GB tras cada respuesta, con botón para repetir.
- **Añadir palabra:** se busca desde inglés o desde español.
  - Traducción: MyMemory (`api.mymemory.translated.net`, gratis, sin clave, unos 5000 caracteres al día).
  - Definición y ejemplo: `api.dictionaryapi.dev`. A veces no hay ejemplo, sobre todo en phrasal verbs; entonces se deja vacío o lo escribe él.
  - El ejemplo también se traduce.
  - Todos los campos se pueden editar antes de guardar. Las palabras guardadas se editan tocándolas en la lista.
- **Describir imágenes (pestaña «Imágenes», desde el 10-12-2026; revisada el 13-12-2026):** 20 escenas en caricatura dibujadas en SVG dentro de `index.html` (`PICS`), con situaciones de libro de B2 (restaurante, reunión, entrevista de trabajo, aeropuerto, hotel, tienda de ropa, supermercado, tareas de casa, médico, teletrabajo, además de mercado, playa, lluvia, gimnasio, cocina, parque, huerto, concierto, clase y estación). Personajes con piel clara y pelo visible (función `P`, colores `SK` y `HC`). Cada escena tiene vocabulario y una descripción modelo de nivel B2. También puede usar una foto suya (no se guarda).
  - **Dictado:** `SpeechRecognition` con acento elegible (británico o americano, `S.acc`). Sigue escuchando hasta que se toca el micro (se reinicia solo si el navegador corta tras una pausa), no pierde la última frase al parar, quita las repeticiones que mete iPhone/Android, entiende «full stop», «comma» y «question mark», y muestra el tiempo hablado.
  - **Corrección:** primero un corrector local (`RULES`/`localCheck`) con unas 60 reglas de fallos típicos de hispanohablantes en el B2 (concordancia, -s de tercera persona, modales, presente continuo, preposiciones, make/do, incontables, comparativos, falta de *it*…), explicadas en español; funciona sin internet. Después LanguageTool (`api.languagetool.org/v2/check`, `level=picky`); si se solapa con una regla local, gana la local. Los avisos de estilo van a «Para mejorar». Cada fallo se ve en contexto con su tipo, y hay un botón para practicar con el texto corregido. Las pruebas de las reglas se hicieron con frases buenas y malas (sin falsos positivos en las descripciones modelo).
  - Los consejos «Para mejorar» son reglas locales: longitud (meta 60 palabras), situar, presente continuo, especular, opinión, conectores, repeticiones y palabras flojas. 10 XP por descripción y 5 más con 60 palabras. Las imágenes hechas se cuentan en `S.pics`.
- **Copia de seguridad:** exportar e importar JSON en «Mis palabras». La importación acepta `{words:[...]}` o un array, y mezcla por `id`.
- **Palabras iniciales (16):** taught, glimpse, seldom/rarely, pupil, subtlety, led, hurdle, orchard, vegetable garden, food stall/food stand, look into, carry on, broken, would, postpone/put off, harm.

## Limitaciones conocidas e ideas

- Los datos solo están en el móvil. Si en algún momento quiere sincronizarlos, podría usar el backend de JaleoGym (Render + TiDB) o algo como Supabase.
- No hay notificaciones diarias. Se podrían añadir con Web Push, como hace JaleoGym con `push-sw.js`.
- Posibles mejoras: ejercicio inverso (inglés → español), modo escucha (oír la palabra y escribirla) y estadísticas por palabra.
- En la vista previa de Claude, el botón de exportar no descarga (el visor no deja descargas). En la PWA sí funciona.
