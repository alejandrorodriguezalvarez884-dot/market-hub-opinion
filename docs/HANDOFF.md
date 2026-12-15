# Estado del proyecto y cómo continuar

Última actualización: 2026-12-15.

## Qué se pidió

El usuario quiere una sección de opinión en Market Hub (https://themarkethub.app/opinion/):

- artículos generados con IA a partir de las noticias del portal y de otras fuentes, de todo tipo;
- en un repo aparte del portal;
- que se actualice con una skill de Claude Code: él dice "actualízalo" y cuántos artículos quiere,
  y se añaden;
- con una portada en cada artículo, generada en la propia skill, en local y con Claude Code (sin
  Hugging Face ni otro servicio de imágenes), cada una de un estilo distinto, como si las subieran
  usuarios distintos;
- con comentarios de los lectores en cada artículo, tipo Reddit (se puede responder a un
  comentario), que piden estar logueado para escribir y no para leer;
- desde el 2026-10-13, entre uno y cinco artículos nuevos cada día, escritos y publicados solos
  por el mantenimiento diario del workspace.

## Dónde estamos

| Hecho | Pendiente |
|---|---|
| **Un explicativo sobre el CPI de septiembre, antes de que saliera** (2026-10-14, pedido por el usuario para enlazarlo desde el hilo de X de la cuenta `@the_market_hub_`): *Today's CPI is expected to jump on gasoline. Read the part that moves slowly* (`todays-cpi-is-expected-to-jump-on-gasoline-read-the-part-that-moves-slowly`, Explainer). Lo esperado (resumen de Kiplinger), agosto según el BLS, la subida de la Fed de septiembre y su reunión del 27-28 de octubre; pone a prueba el Counterpoint del 8 de octubre. Portada: póster serigrafiado (un surtidor enorme y una tortuga con una casa a cuestas). Ojo: en el portal el slug de un artículo va **sin la fecha**; un enlace interno es `/opinion/article/?slug=<slug sin fecha>` | Se escribió antes del dato (12:30 UTC): si el usuario lo pide, una corrección o una nota al final con el resultado |
| Formato de artículo (un Markdown con sus datos arriba) y su validador: `src/marketopinion/articles.py`, `make check`. 11 tests en verde | |
| Publicación: `make publish` escribe en el Firestore del portal (`opinion/{slug}` y `opinion_state/front`) con la sesión de `gcloud` del usuario; `make preview` los deja donde los lee un portal en local. **Hay veinticinco publicados** (el último, el 2026-11-04) y se ven en https://themarkethub.app/opinion/ | |
| Skill `update-opinion` (`.claude/skills/update-opinion/SKILL.md`): ver qué hay, reunir material, elegir, escribir, comprobar, publicar, commitear y contar | **Probada en una sesión nueva el 2026-10-08** (`/update-opinion 3`): el ciclo entero funcionó sin tocar la skill |
| **Seis artículos iniciales** (2026-10-06), todos a partir de noticias del portal y de sus documentos: el mercado laboral parado (Analysis), el consumidor que gasta lo que no ingresa (Column), la previsión de AbbVie y sus cargos por compras de I+D (Explainer), la escisión de Vylor y sus seis acuerdos (Explainer), el adelanto de resultados de Apollo y la cifra anualizada (Column) y leer el 8-K antes que el titular (Column) | |
| **Tres artículos más** (2026-10-08): las actas de la Fed de septiembre, que sube tipos donde no está la inflación (Counterpoint, Macro); la pérdida de 3.000 a 4.000 millones de Chevron al salir de Hess Midstream, que es un precio y va a partidas especiales (Column, Energy); y la deuda vieja de Digital Realty al 2,99 % de media frente al 5,125 % de su bono nuevo en euros (Analysis, Real Estate). Además de la noticia del portal y su documento, cada uno usa otro documento primario: el informe de empleo del BLS, el 10-Q de Hess Midstream y el 10-Q de Digital Realty | |
| **Artículos de lectores** (2026-10-08): el portal deja que un usuario con sesión envíe un artículo a revisión (`market-hub-landing`, `submissions.py`): lo guarda en un bucket, sin publicar nada y sin avisar a nadie (el usuario decidió no recibir correo: `make inbox` dice qué hay). Aquí, `src/marketopinion/inbox.py` y `make inbox`, `make fetch ID=`, `make mark ID= STATUS= SLUG=` lo traen como borrador a `inbox/` (sin commitear), y dicen a su autor qué fue de él. Un artículo gana la línea opcional `author:` (el nombre con el que firmó el lector), que el portal muestra como "By ...". 15 tests en verde | El portal lo lleva desplegado desde el 2026-10-08 (`market-hub-00028-dkp`) y el bucket existe, vacío. **Sin estrenar**: probar el ciclo con un envío de verdad: `make inbox`, `make fetch`, publicar, `make mark` |
| **Artículos diarios** (2026-10-13): la tarea programada `market-hub-maintenance` de la app de Claude del usuario (08:00, en su Mac) sigue la skill `maintenance` del workspace (`market-hub/.claude/skills/maintenance/`, tarea `tasks/opinion.md`), que usa `update-opinion` para escribir, publicar y commitear entre uno y cinco artículos, sin revisión previa. No publica artículos de lectores: solo cuenta los que esperan. Cada día sustituye el texto de esta fila | **Última tanda: 2026-12-15, cuatro artículos; hay 32 en total.** Oracle, segundo trimestre fiscal 2027: dice que está financiada hasta 2030, y parte del dinero son 110.000 millones de pagos aplazados en anticipos de clientes, hardware que ponen los clientes y crédito de proveedores (Analysis, Technology; portada de cerámica griega). Los convertibles de Amazon al 0,75 %: con el capped call de 1.385 millones, el coste es de un 4,6 % (cálculo propio) frente al 4,85 % del Tesoro a tres años (Explainer, Consumer Cyclical; portada de neón). El déficit comercial de octubre: cuatro líneas de equipo informático suben más este año que todas las importaciones juntas (Analysis, Macro; portada de etiqueta de caja de cerillas). Welltower y su programa de 7.500 millones en acciones: emite sin diluir mientras el precio sea alto (Explainer, Real Estate; portada de lámina botánica). SEC.gov devuelve 403 a las peticiones automáticas sin correo de contacto: los mismos documentos se leyeron en las webs de las empresas y en PR Newswire. Ojo: `make covers` sin `ONLY=` vuelve a generar portadas antiguas cuyo dibujo tiene fecha más nueva que su JPEG tras un checkout; se restauraron con `git checkout` |
| **Artículos pedidos a mano** (fuera de la tanda diaria; esta fila guarda la última tanda): **2026-11-04, cinco**, a partir de los temas de los reels de Instagram de esos días (el usuario: "subir varios artículos de opinión… te puedes basar en los temas de los reels… de 3 a 10"). Los escribió una sesión por artículo, en paralelo, cada una en su propio `git worktree` (`make publish` publica todo lo que hay en `articles/`, así que un borrador de otra sesión en la misma carpeta saldría a medias) y publicando tras `git rebase origin/main`, para que quien publique el último deje completa la portada de la sección. (1) "A chart pattern is a description, not a promise" (Explainer; TSLA, NVDA): el doble suelo de Tesla de 2025 que se cumplió y el hombro-cabeza-hombro de Nvidia de 2023 que se completó y falló; velas de Yahoo y reglas de StockCharts; portada de atlas estelar grabado. (2) "The S&P 500 got cheaper this year and still pays almost nothing over a Treasury" (Analysis): el rendimiento del beneficio del S&P 500 (FactSet) solo 0,4 puntos sobre el 10 años (FRED), frente a 2022; portada de azulejos de Delft. (3) "The market is not paying for growth. It is paying for how far ahead it can see" (Analysis; NVDA, GOOGL, META, MU, SNDK frente a WMT, KO, COST, PG): seis de IA y memoria a una mediana de 9,6 veces el beneficio esperado creciendo un 22 %, cuatro defensivas a 33 veces creciendo un 8 %; portada de teatro de sombras. (4) "A bubble does not tell companies apart. This market is doing little else" (Column; GOOGL, AMZN, MSFT, NOW, INTC): el mercado juzga una a una a las que gastan en IA, al revés que en 1999; portada de bodegón al óleo. (5) "Congress cannot end Trump's war. It can refuse to pay for a bigger one" (Analysis; LMT, NOC, RTX, LHX): el Congreso demócrata salido de las midterms no tumba un veto sobre Irán pero tiene la llave del dinero del Pentágono; portada de mosaico romano. **Un sexto no salió**: "Texas shut the gate on new data centers in August. Tuesday added a second lock" (midterms y neoclouds); su sesión desapareció esperando las cifras de la apertura y el usuario decidió dejarlo, y su borrador (nunca commiteado) se borró con su OK. Hay veinticinco publicados | |
| Repo en GitHub (`alejandrorodriguezalvarez884-dot/market-hub-opinion`), submódulo del workspace `market-hub` | |
| **Portadas** (2026-10-06): cada artículo tiene la suya. El dibujo es código (`covers/src/<slug>.svg` o `.html`), `make covers` lo convierte en `covers/<slug>.jpg` (1200x675) con el Chrome local (`covers/render.mjs`, `playwright-core`), `make check` exige que exista y la línea `cover:` (el texto alternativo), y `make publish` la sube a `opinion_covers/{slug}` solo si es nueva o cambió. Las seis primeras: papel recortado (escisión), plano técnico (AbbVie), risografía a dos tintas (Apollo), cartel constructivista (8-K), pixel art (consumidor), tinta y aguada (empleo). Las tres del 2026-10-08: linograbado a dos tintas (Fed), bodegón plano de un tique de caja con su sello (Chevron) y diagrama isométrico hecho con un script (Digital Realty) | **Publicadas el 2026-10-06** y comprobadas en https://themarkethub.app/opinion/ (las seis cargan). El paso de portadas de la skill, probado en una sesión nueva el 2026-10-08 (dos pasadas en dos de las tres) |

## Cómo está hecho

- **El portal lee, este repo escribe.** El portal (`market-hub-landing`, `src/markethub/opinion.py`)
  sirve la lista, cada artículo y los comentarios. Aquí no hay servicio ni web: solo los
  artículos, el validador y la publicación. Publicar no pide redesplegar el portal.
- **Los comentarios son del portal**, no de este repo: se guardan en su base de datos
  (`opinion_comments`), con su login.
- **Qué puede y qué no puede decir un artículo** está en `CLAUDE.md` y en la skill: opina, no
  aconseja; los hechos son de las fuentes que enlaza. `make check` para lo más evidente (frases de
  consejo, menos de dos fuentes, longitud, HTML en el texto) y no sustituye a leerlo.
- **Las portadas** viajan como bytes en un documento de Firestore cada una (por eso el tope de
  600 KB). La tarjeta del artículo lleva `cover: {alt, v}`; `v` es el hash de la imagen, va en la
  dirección que pide el navegador y así una portada redibujada se vuelve a pedir. Ningún servicio
  de imágenes: quien escribe el artículo dibuja la portada a mano, como código.
- **El primer tag** de un artículo dice a qué afecta: `Macro`, `Markets` o uno de los sectores del
  portal.
- Un artículo que se borra de `articles/` sale de la lista al volver a publicar; su documento en
  Firestore se queda (un enlace directo seguiría abriendo).

## Siguientes pasos

1. Decidir si los artículos llevan alguna indicación de que están escritos con IA (el usuario
   prefirió no decir en la web cómo está hecha; el Reglamento europeo de IA lo pide para texto
   que informa al público, salvo revisión humana con responsabilidad editorial).
