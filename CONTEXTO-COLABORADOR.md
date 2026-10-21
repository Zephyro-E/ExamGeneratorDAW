# Contexto para Claude: Generador de Exámenes DAW (resúmenes interactivos)

> **Para el Claude que lea esto:** aquí están las instrucciones para seguir trabajando en este repo desde otro equipo. Léelo entero antes de tocar nada, y después lee `CLAUDE.md`, que está en la raíz del repo. Responde siempre en español.

---

## 1. Qué es el proyecto

- **App:** "Generador de Exámenes DAW", el simulador de exámenes y resúmenes de estudio del Grado Superior DAW.
- **Producción:** https://exam-generator-daw.vercel.app
- **Repo:** https://github.com/BryGomezDev/ExamGeneratorDAW.git (rama `master`). Responsable: Brayan.
- **Despliegue:** cada **push a `master` despliega automáticamente en Vercel**. No hay entorno de pruebas, así que lo que se sube va directo a producción.
- **Stack:** Express (`server.js`) + HTML/CSS/JS vanilla, sin frameworks y sin build. Vercel enruta todo a `server.js` (ver `vercel.json`), que solo sirve `public/` y `/api/*`.
- **Dos secciones:**
  - **Pruebas Test:** exámenes generados a partir de `data/<cod>/u<N>.txt`.
  - **Resúmenes Interactivos:** resúmenes por unidad a partir de `data/<cod>/u<N>.resumen.json`, que se ven en `public/summaries.html`.

**Esta línea de trabajo se ocupa solo de los resúmenes interactivos.** Los tests (`u<N>.txt`) los prepara Brayan aparte, al final de cada unidad, y los mete él en `data/`. **No generes tests ni toques ficheros `.txt` de `data/`.**

---

## 2. Arranque en un equipo nuevo

```bash
git clone https://github.com/BryGomezDev/ExamGeneratorDAW.git
cd ExamGeneratorDAW
npm install                         # express + playwright (dev)
npm run dev                         # http://localhost:3000  (sin hot-reload: reinicia tras cambios)
```

- `npm run validate` valida todos los `data/*/u*.resumen.json`.
- `npm run qa` hace la QA con Playwright, que recorre todas las unidades y guarda capturas en `docs/qa/fase3/`. Si Playwright pide navegador: `npx playwright install chromium`.
- Antes de empezar cada sesión, ejecuta `git pull`: otra persona trabaja en el mismo repo.

---

## 3. Estado actual (21/10/2026)

17 resúmenes publicados:

| Código | Asignatura | Unidades con resumen |
|---|---|---|
| `lm` | Lenguaje de marcas y sistemas de gestión de información | u0, u1, u2, u3, u4 |
| `prog` | Programación | u0, u1, u2, u3, u4, u5 |
| `ip` | Inglés profesional | u1, u2, u3 |
| `ipe` | Ampliación de itinerario personal para la empleabilidad | u1, u2, u3 |
| `si` | Sistemas informáticos | solo tests, sin resúmenes |

El botón "Hacer el test →" del visor solo aparece si existe `data/<cod>/u<N>.txt`.

---

## 3 bis. Tu ámbito: asignaturas del Bloque 1

**Te encargas de las asignaturas del Bloque 1.** Las del Bloque 2 (lm, prog, ip, ipe) las lleva Brayan: no las toques.

| Asignatura | Código | Estado en la app | Unidades con temario |
|---|---|---|---|
| Sistemas informáticos | `si` (ya existe) | Tests u1–u7 + `ps.txt`; **sin resúmenes** | U1–U7 (y un U0 de introducción dentro de `Unidad 1`) |
| Entornos de desarrollo | `ed` (nuevo) | No existe en la app | U1–U7 |
| Bases de datos | `bd` (nuevo) | No existe en la app | U0 (dentro de `Unidad 1`), U1–U8 |

Los códigos `ed` y `bd` son una propuesta. Confírmalos con Brayan antes de crear carpetas en `data/`.

### Cambio de código obligatorio antes de publicar `ed` o `bd`

- **El problema:** `GET /api/subjects` (`server.js`, ~línea 224) **descarta las asignaturas que no tienen tests**:
  ```js
  .filter(s => s.units.length > 0 || s.hasPs);
  ```
  Una asignatura con solo resúmenes (como `ed` o `bd` al principio) **no aparecería** en Resúmenes Interactivos.
- **El arreglo mínimo:** añadir `|| s.summaryUnits.length > 0` a ese filtro. Comprueba que entonces la sección Pruebas Test (`public/index.html`) no muestra `ed`/`bd` sin tests; si los muestra, que filtre `units.length > 0 || hasPs` en el cliente.
- **Además:** añade `ed` y `bd` a `SUBJECT_NAMES`, `SUBJECT_FULL_NAMES` y `SUBJECT_ICONS` en **los dos** HTML (sin emojis de bandera).
- Es un cambio de código: haz un commit aparte y pide a Brayan la auditoría antes del push (sección 7).

### Qué leer y qué ignorar en las carpetas del Bloque 1

- **Fuente válida:** el PDF principal de la unidad, `Síntesis`, `DIAPOSITIVAS` y los PDF oficiales `RESUMEN …` o `RESUMEN ANEXO …`. Algunos `RESUMEN` pesan mucho (10–24 MB) y probablemente son imagen: léelos como imagen con Read.
- **Ignorar:**
  - los `.docx` y los PDF pequeños con nombre de resumen propio (`Resumen_U4_SQL_DDL.pdf`, `Resumen_U6_BaseDatos.pdf`, `Resumen_U5_UML_Entornos.pdf`, `ED_U1_Desarrollo_Software.pdf`…), que son resúmenes de Brayan y no temario;
  - los `Ejercicio`/`EJERCICIO`, los `SOLUCIONARIO`, los `*_Repaso_Examen.docx` y las `Temporalizacion`;
  - las carpetas `Examen` y `Clase online` (caso práctico y material de clase): no son fuente, salvo que Brayan diga otra cosa.
- **Duplicados:** hay varios, como `(1)`, `v2.0` frente a la versión sin número, o `informacion` frente a `información`. Compáralos; si son iguales usa uno, y si difieren usa los dos. Dilo en el informe.
- **Unidades 0:** en Bases de datos y Sistemas informáticos, la carpeta `Unidad 1` también contiene un `U0 …`. Ese U0 va en `u0.resumen.json`. En el U0 de Bases de datos, ignora el "(caso práctico)".
- **Ojo con `si`:** ya tiene `u1.txt`–`u7.txt` y `ps.txt`. No los toques; solo añades los `u<N>.resumen.json`.

---

## 4. Esquema del JSON

El esquema completo está en `CLAUDE.md`. Como modelo de buena calidad, usa `data/lm/u3.resumen.json`, `data/lm/u4.resumen.json` o `data/prog/u5.resumen.json`.

- **Claves:** `subject`, `unit` (entero), `title`, `intro`, `objectives[]`, `sections[{id, label, short, blocks}]`, `glossary[{term, def}]`, `quiz[{question, options, correct, explanation}]` (6–10 preguntas) y `_sources`.
- **Tipos de bloque:** `text`, `cards`, `accordion`, `timeline`, `flipcards`, `chips`, `table`, `code`.
- **Formato:** `id` de sección con el patrón `s1`, `s2`…; `short` de 25 caracteres como máximo, porque es la etiqueta del menú; texto plano, sin Markdown.

---

## 5. Reglas de contenido (obligatorias)

Salen de errores reales de revisiones anteriores. Cúmplelas todas.

1. **Única fuente: los PDF de la unidad.**
   - Nada de conocimiento general.
   - Lee los PDF por rangos de páginas (máximo 20 por lectura) hasta cubrirlos enteros.
   - Si un PDF o una página es una imagen sin capa de texto (infografías, por ejemplo), **léelo como imagen con Read**. No lo des por ilegible.
2. **Qué ignorar:** la carpeta `Ejercicios` o los PDF de ejercicios, los "Answer key", los `.docx` (son resúmenes de Brayan, no fuente), los PDF de Temporalización y los instaladores (`.exe`).
3. **Títulos de sección:** cada `label` es el texto exacto del índice del temario (por ejemplo, "4.2.1. DTD (definición de tipo de documento)").
4. **Código literal.** Los bloques `code` reproducen el código del temario **tal cual, también si tiene erratas**.
   - Nunca lo "arregles" en silencio. Ya pasó: en lm/u4 se quitó un `#REQUIRED` y en prog/u4 se cambió `/**` por `/*(doc)`.
   - Si el validador protesta por algo que es sintaxis correcta, **se arregla el validador, nunca el contenido**, y se avisa.
5. **Notas "⚠ Ojo":** solo si el temario tiene un error evidente. Van en un bloque `text` justo después del concepto o del código.
   - **La nota tiene que ser exacta.** Comprueba si el ejemplo compila o valida de verdad y señala el error real.
   - Ejemplo: en prog/u5, `breack` hace que el código no compile. En lm/u4, el ejemplo `flora` no es válido porque `precio` no está declarado en el DTD.
   - No copies erratas en los títulos.
6. **Quiz:**
   - Entre 6 y 10 preguntas, cada una con una sola respuesta inequívoca y la explicación sacada del temario.
   - Evita las cifras sueltas sin valor.
   - **Reparte la respuesta correcta entre las posiciones.** El validador avisa (WARN) cuando más de la mitad caen en la misma.
   - Las opciones incorrectas pueden ser términos que no aparecen en el temario.
7. **`_sources`:** nombre real del PDF más apartado o página, por sección. Incluye la síntesis y las diapositivas si aportan algo. **Nunca cites ficheros intermedios** (los `.txt` de extracción).
8. **No dejes ficheros intermedios** (`.txt` de extracción, scripts temporales) ni en las carpetas de los PDF ni en el repo.
9. **Asignatura nueva:** añade su código a `SUBJECT_NAMES`, `SUBJECT_FULL_NAMES` y `SUBJECT_ICONS` en `public/index.html` **y** en `public/summaries.html`. No uses emojis de bandera: en Windows se ven como letras.
10. **Idioma:** en Inglés profesional, las explicaciones van en español y los ejemplos y el vocabulario en inglés. Las unidades de ip terminan con una sección "Vocabulario — Unit N".

---

## 6. Flujo para añadir una unidad

1. **Material.** Los PDF de la unidad: principal, síntesis, diapositivas y RESUMEN, si los hay. Lista la carpeta y detecta:
   - duplicados con "(1)" o nombres casi iguales: compáralos y, si difieren, usa los dos;
   - PDF que son imagen;
   - ficheros que hay que ignorar.
2. **Generación.** Delega en subagentes especializados, uno por unidad, en lugar de hacerlo todo en el hilo principal. Genera `data/<cod>/u<N>.resumen.json` siguiendo las reglas de la sección 5.
3. **Validación.** `npm run validate` y `npm run qa` tienen que pasar. Las capturas de `docs/qa/fase3/<cod>-u<N>-*.png` deben ser nuevas y distintas entre sí: compara tamaños o hashes. Si es una unidad nueva, añádela al array `UNITS` de `scripts/qa-summaries.js`.
4. **Autorrevisión antes del commit.** No te fíes de lo que digan los subagentes; compruébalo tú:
   - [ ] las secciones coinciden con el índice del PDF;
   - [ ] **cada línea de cada bloque `code` aparece literal en el PDF** (con los espacios normalizados);
   - [ ] todas las cifras del JSON aparecen en los PDF;
   - [ ] cada nota ⚠ describe el error real;
   - [ ] `_sources` usa nombres reales de PDF;
   - [ ] el quiz tiene la respuesta correcta repartida y no hay Markdown (`**`, `__`).
5. **Commit** de cada unidad por separado, con un mensaje claro: `feat: resumen interactivo <cod>/u<N>`.
6. **Push.** Coordínalo con Brayan antes de subir, porque el push publica directamente en producción. Tras el push, comprueba en producción:
   - que `GET /api/summary/<cod>/<N>` devuelve el JSON con las secciones y preguntas esperadas;
   - que `GET /api/subjects` incluye la unidad en `summaryUnits`.

   `summaries.html` es una aplicación de una sola página, así que basta con verificar la API.
7. **Informe final.** Indica qué aporta cada PDF, las fuentes por sección, las notas ⚠, los huecos no cubiertos y lo que no se ha podido verificar, dicho así.

---

## 7. Cambios de código (no solo de contenido)

- Para cambios en `public/` o `server.js`, mantén el diff mínimo y no rompas los modos de test: por unidad, conjunto, simulacro e histórico.
- **Seguridad:** todo dato que se pinte con `innerHTML` pasa por `esc()`, que ya existe en los dos HTML. La API valida los parámetros con las regex `^[a-z0-9]+$` y `^(u\d+|ps)\.txt$` / `^\d+$`.
- **Antes de publicar un cambio de código** hay que pasar una auditoría previa: seguridad (XSS, secretos), responsive a 375, 768 y 1440 px y riesgos de despliegue. La última está en `docs/auditoria.md`, del 10/10/2026, sin hallazgos críticos ni altos.
  - Si tu entorno no tiene un skill de auditoría, haz esa revisión a mano y avisa a Brayan para que la pase él antes del push.
  - Los cambios en `scripts/` no se despliegan y no la necesitan.

---

## 8. Pendientes opcionales (no urgentes)

- Hay WARN de sesgo del quiz en unidades antiguas (ip u1-u2, lm u0-u2, prog u0-u2): reordenar las opciones sin cambiar el texto.
- Sacar de git `scripts/_patch-image-pdfs.js` y `scripts/qa-fase3.js`, que son scripts de un solo uso.
- Que el validador exija que `sections[].id` cumpla `^s\d+$`.
- Ideas: ejercicios interactivos; un h2 "Introducción" en la intro; flipcards algo más bajas.

---

## 9. Qué NO hacer

- No tocar las asignaturas del Bloque 2 (lm, prog, ip, ipe): las lleva Brayan.
- No hacer push sin coordinarlo con Brayan.
- No generar ni modificar tests (`data/*/u*.txt`).
- No alterar el contenido del temario para pasar validaciones.
- No usar conocimiento general en los resúmenes.
- No subir a git `node_modules/`, `.env`, `docs/qa/`, `.claude/settings.local.json`, capturas ni material de diseño: ya están en `.gitignore`.
