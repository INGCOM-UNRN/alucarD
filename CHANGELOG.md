# Changelog

Todos los cambios notables del proyecto se documentan en este archivo.

El formato está basado en [Keep a Changelog](https://keepachangelog.com/es/1.0.0/),
y este proyecto adhiere a [Semantic Versioning](https://semver.org/lang/es/).

---

## [2027-A.0] - 2026-12-02

### Incompatible

- **gift**: bancos GIFT que Moodle importa tal cual (`dee05c9`)
- **pdf**: Typst como único motor de PDF, sin WeasyPrint (`c4119ae`)

### Agregado

- **diagramas**: entender !blank de dibu en los bloques estructura (`4193af9`)
- **diagramas**: themes de dibu y los 26 tipos nuevos (`9513961`)
- **diagramas**: resolver binario dibu desde .venv/bin instalado por uv (`0cd0797`)
- **diagramas**: diagramas de química orgánica e inorgánica (`ddbea1d`)
- **diagramas**: diagramas de química universitaria (`69cfbb7`)
- **omr**: modo planilla, con las notas en una planilla docente en lugar de las hojas de los estudiantes (`bd8efc0`)
- **diagramas**: diagramas de control de procesos (`77c7ac8`)
- **registro**: registro de exámenes tomados y calidad de las preguntas (`0ea425c`)
- **doctor**: revisar lo que usan los exámenes con carátula OMR (`c0610cc`)
- **omr**: exámenes con carátula OMR según OMR_SPEC.md (`fcb3e4d`)
- **temas**: avisar cuando dos temas salen con las mismas preguntas (`3740cf0`)
- **estilo**: renglón para el nombre en cada hoja del examen (`1ccbd38`)
- **informe**: diagnóstico en informe.md cuando la generación falla (`e7f60c5`)
- **bancos**: dejar asentados los ids repetidos (`592e3c6`)
- **bancos**: categorías y etiquetas a partir de las carpetas (`788eb87`)
- **bancos**: caché de los bancos ya leídos (`9d3c902`)
- **clave**: el comentario de arriba de una pregunta GIFT es su criterio de corrección (`327ea27`)
- **debug**: debug_candidatas lista las preguntas que cada pool podía elegir (`2f4519b`)
- **plantuml**: escala por diagrama y general; ancho y alto como límites (`b2890fb`)
- **pdf**: avisar lo que el armado del PDF no puede acomodar (`dd8dfde`)
- **pools**: sortear_por_tema, otra pregunta en cada tema (`f0cdfbf`)
- **codigo**: números de línea en los bloques de código (`2b9685f`)
- **generar**: resumen final de los exámenes que fallaron y de los avisos (`26ce3f9`)
- **diagramas**: stack y heap, estructuras cabecera y dueñas en listas y matrices (`c2b9a57`)
- **debug**: marca de agua «Debug» con debug_consignas (`00785ef`)
- **debug**: debug_consignas muestra de qué pregunta del banco salió cada una (`e3c371a`)
- **examen**: renglones en el espacio de las preguntas de desarrollo (`545e825`)
- **examen**: espacio de las preguntas de desarrollo, general y por pregunta (`67887bb`)
- **pdf**: saltos de página por pregunta, con `// [corte]` y hoja separada (`9b3a233`)
- **plantuml**: diagramas ```plantuml en el PDF y el HTML (`428f65d`)
- **moodle**: fórmulas como SVG y tablas con estilos en línea para Moodle (`71845e0`)
- **generar**: varias definiciones por corrida, desde -d o desde alucard.toml (`7c8f43d`)
- **diagramas**: structs, TADs, complejidad, flujo, costos, trazas y matriz plana (`952f161`)
- **bancos**: cargar carpetas de bancos con sus subcarpetas (`4b06c72`)
- **tablas**: bloque ```tabla con opciones de presentación para el PDF (`819835a`)
- **formulas**: fórmulas LaTeX en preguntas y consignas, en HTML y en PDF (`e33e6e6`)
- **repartir**: el tema de cada estudiante, en la carpeta que sella uatu (Ola 47) (`d9152aa`)
- **estilo**: tipografía, encabezado y pie, logotipo y alto contraste (`30f9d42`)
- **examen**: sección de justificación con renglones en la selección múltiple (`b224980`)
- **diagramas**: pila de llamadas con marcos de activación y su evolución (`b071a53`)
- **diagramas**: comando y hook de pre-commit para versionar los diagramas como SVG (`979f4ac`)
- **diagramas**: matrices dentadas con arreglo de largos o centinela (`401b900`)
- **diagramas**: matrices estáticas y dinámicas en los bloques estructura (`bdaf48f`)
- **sintetizar**: formato final del banco con voight (`70badbf`)
- **ortografia**: diccionario de la cátedra en alucard.toml (`61ae8b6`)
- **categorias**: --resumen con el inventario del banco y si alcanza para los pools (`fbec635`)
- **sintetizar**: catálogo con cómo se verifica cada plantilla y --muestra (`5339ca3`)
- **lint-gift**: revisar los bloques estructura y, con --compilar, el código C (`6f076bc`)
- **informe**: informe.md con qué se eligió, de dónde y qué quedó afuera (`b7cb245`)
- **watch**: --watch en generar y ver para regenerar al guardar (`29d608f`)
- **errores**: decir en qué pregunta, sección o pool está el problema (`07238ad`)
- **ver**: vista previa de una pregunta o de un banco (`a5a8783`)
- **config**: alucard.toml con la configuración del curso (`9133b45`)
- **cli**: cada tarea es un comando (generar, validar, ortografia, categorias, asistente, iniciar) (`c525bb6`)
- **sintetizador**: categoría sintetizados/<plantilla> en el banco GIFT (`1c704d9`)
- **diagramas**: estructuras de datos de statics como SVG en preguntas y consignas (`0eb402d`)
- **sintetizador**: comando sintetizar, opciones configurables y plantillas de memoria (`0947b85`)
- **pools**: sorteo con la semilla del examen y fuentes nuevas en todos los comandos (`1071cd7`)
- **consignas**: consignas prácticas de deckard y repositorios externos (`4b4d39b`)
- **build**: alucard build -i y balance-check, exámenes impresos desde el XML de idkfa (Ola 14, Decisión 4, QoL #517, #546, #7, #20) (`1170545`)
- **claves**: la opción correcta se reparte entre las letras, también entre temas (Ola 14, QoL #20) (`88b5857`)
- **clave**: verificar que toda pregunta tenga respuesta correcta y evitar rachas de la misma letra (QoL #7, #20) (`ecb491b`)
- **cli**: `alucard lint-gift` reemplaza al ejecutable suelto gift-linter, que queda como alias (N-ALUCARD-02) (`028b3aa`)

### Cambiado

- **diagramas**: delegar renderizado de diagramas SVG al binario dibu (`c2d9a67`)
- **pdf**: separar el Typst del examen de su compilación (`fea51a4`)
- **pdf**: cargar las fuentes de Typst una vez por proceso (`cea5fe4`)
- **visor**: el HTML del árbol de categorías pasa a una plantilla Jinja (N-ALUCARD-03) (`adcec49`)
- **cli**: tomar el contrato de línea de comandos y los textos en español de yutani (N-ECO-14) (`12e0785`)

### Corregido

- **calidad,ci**: resolver errores de mypy/ruff, limpiar core/vigilancia y fijar dibu/yutani (`0f68402`)
- **doctor**: buscar dibu como al dibujar e informar tipos y themes (`a79e282`)
- **diagramas**: una proyección de Fischer con un centro en blanco no calcula R/S (`b671cc5`)
- **diagramas**: el centroide del lugar de las raíces queda en blanco con blankMarks (`251dd2d`)
- **lint**: agregar strict=True a zip() para ruff B905 (`28360a1`)
- **examen**: el dato del estudiante es «Legajo / DNI» (`81dc879`)
- **consignas**: `presentacion_consignas.lineas: 0` deja la consigna sin renglones (`f50d0dd`)
- **accesible**: --accessible agranda la letra y sube el contraste (`0484713`)
- **cli**: balance-check y build toman los bancos de alucard.toml (`9e89b83`)
- **pools**: aplicar el filtro `banco` (`58e43d6`)
- **moodle-xml**: aplicar la categoría y leer el tamaño del desarrollo de su etiqueta (`00f75ab`)
- **texto**: conservar superíndices y normalizar el ancho completo sin [markdown] (`4e7ebb7`)
- **tipos**: dejar mypy sin errores y sumar los stubs al grupo dev (`bc01395`)
- **ruff**: importar Path en diagramas a nivel del módulo (`71e2da3`)
- **ruff**: importar Path en diagramas y pedir strict en el zip de las franjas (`b3a0bbb`)
- **diagramas**: las columnas de la pila de llamadas crecen con su rótulo (`0224cc8`)
- **diagramas**: el SVG se ensancha para que entren el título y el subtítulo (`8cc34ae`)
- **gift**: respetar las marcas escapadas \=, \~ y \# en las opciones (`6deb1c6`)
- **diagramas**: una matriz de más de 10x10 es un error, no se recorta (`f13d8ee`)
- **diagramas**: etiquetas de las listas enlazadas en negro y un punto más grandes (`0bbb5af`)
- **omr**: generar --omr se cortaba antes de escribir el descriptor (`cf48b38`)
- **sintetizador**: numerar los títulos repetidos con n en lugar de # (`30aa4d7`)
- **sintetizador**: dos puntos en ancho completo en el GIFT (`db82751`)
- **ci**: ruff B905 en el sintetizador y mypy en la compilación de Typst (`f22e473`)
- **pdf**: no reintentar con el binario typst un error de compilación (`08aa322`)
- **spellcheck**: revisar sólo las consignas que los pools pueden elegir (`6daed48`)
- **gift**: las opciones en [markdown] no quedan envueltas en un párrafo (`99e9e78`)
- **consignas**: secciones_excluidas también omite directivas con título (`c0aa8ca`)
- **pools**: el puntaje fijo del pool vale también para las preguntas fijadas (`fdae19c`)
- **ci**: compilar typst sin raíz inválida, letras en html y actualizar dependencias vulnerables en uv.lock (`161ee99`)
- **markdown**: el ↵ de voight duplicaba cada salto de línea del código (`6b2e32c`)
- **pdf**: el examen impreso mostraba las respuestas y no los enunciados (Ola 14) (`bde2875`)
- **visor**: el script del árbol de categorías no compilaba y la página no mostraba nada (N-ALUCARD-05) (`4bb662b`)
- **gift-linter**: --install-completion sin ~/.bashrc es un error (N-ECO-18) (`e7127e9`)
- **gift-linter**: ayuda y mensajes en español (N-ECO-14) (`7797efd`)
- **spellcheck**: indicar el repo real de alucarD al pedir el extra languagetool (`8427b3e`)
- **spellcheck**: cargar los bancos con core.logic para que --spellcheck revise las preguntas (N-ALUCARD-04) (`e1dd735`)

### Documentación

- documentar los themes y los diagramas nuevos de dibu (`9903fd4`)
- **changelog**: escape del dígito en las fórmulas (`b4a33c2`)
- **readme**: actualizar información de contacto (`1fefd31`)
- **readme**: registro de exámenes, carátula OMR, diagramas de control y métricas actuales (`f61dbc5`)
- **manual**: actualizar versión 5.11.0, CLI unificada alucard y tabla de subcomandos (`d98823c`)
- **diagramas**: diagramas de control de procesos en el manual (`3252509`)
- **registro**: registro de exámenes tomados en el manual (`533d20f`)
- **omr**: especificación y manual de los exámenes con carátula OMR (`8dea3ac`)
- **manual**: cómo indicar un banco de preguntas de directorio (`8bbdb68`)
- **manual**: referencia de todas las claves de la definición y de alucard.toml (`21ab081`)
- **readme**: regenerar la referencia con alucard diagramas-md (`0cc2cc9`)
- **changelog**: dos puntos en ancho completo y formato con voight en sintetizar (`93b4525`)
- **changelog**: comandos, alucard.toml, ver, watch, informe, inventario y lint de diagramas y código (`3ed15c2`)
- **manual**: ejemplo completo de parcial práctico (`5a1489b`)
- moodle-toolbox ahora se llama voight (`d968424`)
- **convert**: el editor de bancos se llama voight ui (`2188388`)
- **readme**: códigos de salida y salida JSON en la referencia generada (N-ECO-09) (`283f04c`)
- **manual**: instalar desde git y no desde la ruta local del docente (N-ECO-21) (`0637b33`)
- **cli**: no repetir el valor por defecto en la ayuda y quitar «default»/«override» (`3676f6e`)
- **readme**: referencia generada de requisitos por sistema y comandos (N-ECO-09) (`1209dc0`)

### Mantenimiento

- **deps**: actualizar dibu a a29b60d (`5c37fff`)
- **deps**: actualizar dibu a bfd96da (`7cc7757`)
- **deps**: actualizar dibu a 176374e (`80b7f1b`)
- **deps**: actualizar dibu a 2e1b7e8 (`9177a45`)
- **deps**: actualizar dibu a 022af07 (`2ec2ce1`)
- **main**: el banco vacío deja su informe fuera del repositorio (`1712af0`)
- **deps**: subir pypdf a 7.1.1 por CVE (`a3dea44`)
- **repo**: sacar de la raíz los resúmenes de sesiones y el demo del asistente (`0b66e7f`)
- **workflows**: actualizar setup-uv a v7 para soporte nativo de Node 24 (`0ec1099`)
- **mypy**: tipos del paquete sin errores y exigidos en el CI (`eab42d8`)
- **ruff**: reglas B (bugbear, sin B008) corregidas y exigidas en el CI (`9360b0e`)
- **deps**: sube yutani a cf49348 (problemas de YAML en español) y alinea fijaciones (`e50111d`)
- **deps**: subir yutani a 31f79c9 (taxonomía común de hallazgos) (`7836765`)
- **pyproject**: apuntar las URLs al repositorio real (N-ECO-11) (`f3e0faf`)
- **deps**: subir yutani a 4b99a42 (N-ECO-14) (`a233bb9`)
- **extras**: comparar la ayuda sin los códigos ANSI que agrega Typer en el CI (`c7cf6a3`)
- **deps**: declarar daedalus (extra ecosistema) y myst-tools (extra languagetool) en lugar de importarlos de carpetas hermanas (N-ECO-01) (`7711744`)

## [Sin publicar]

### Agregado

- **diagramas de computación, señales, probabilidad y circuitos**: los 26 tipos nuevos de dibu se usan en bloques ```` ```estructura ```` como los demás. Sistemas digitales (`truth_table`, `karnaugh`, `logic_circuit`), arquitectura (`pipeline`, `ieee754`, `cache`), sistemas operativos (`cpu_scheduling`, `page_table`, `page_replacement`), redes (`subnetting`), bases de datos (`transaction_schedule`), estructuras y algoritmos (`heap`, `hash_table`, `avl`, `bplus_tree`, `dp_table`, `dijkstra`, `turing`), señales (`signal`, `convolution`, `fourier`, `sampling`), probabilidad (`distribution`, `venn`) y circuitos (`circuit`, `phasor`). Los tipos los informa el binario (`dibu list-types`), así que `alucard diagrama` acepta los que traiga cada versión.
- **themes de los diagramas**: `estilo.tema_diagramas` elige el theme de dibu para todo el examen (`ink`, `color`, `high-contrast`, `dark`, un archivo YAML/JSON o `{extends, colors, typography}`). Con `alto_contraste` (y `--accessible`) los diagramas se dibujan con `high-contrast`. `alucard diagrama` y `diagramas-md` aceptan `--theme`, también con un archivo. `alucard doctor` muestra cuántos tipos y qué themes tiene el `dibu` instalado.
- **diagramas de química orgánica e inorgánica**: `newman` (nombra la conformación), `chair` (axiales y ecuatoriales, inversión del anillo, cis/trans y estabilidad por valores A), `fischer` (R/S por las reglas CIP y la serie D/L), `crystal_field` (alto y bajo espín por la serie espectroquímica, EECC y μ de solo espín), `complex` (estado de oxidación, coordinación e isómeros cis/trans y fac/mer), `latimer` y `frost` (potenciales entre especies no vecinas y desproporción) y `born_haber` (energía de red por Hess). Los títulos de los diagramas de química aceptan fórmulas, y `\2` escribe un dígito que no es subíndice.
- **diagramas de química**: trece tipos de bloque ```` ```estructura ```` (`molecule`, `reaction`, `vsepr`, `orbitals`, `energy_profile`, `titration`, `speciation`, `kinetics`, `phase_diagram`, `heating_curve`, `spectrum`, `galvanic_cell`, `unit_cell`) con las cuentas en `generador_examenes/quimica.py`, sin dependencias nuevas. Calcula el pH por balance de cargas, las configuraciones electrónicas con excepciones, los orbitales moleculares con mezcla s-p, la cinética de orden 0, 1 y 2, consecutiva y reversible, los diagramas de fases ajustados a los puntos triple, crítico y normales, la pila con Nernst y la densidad de las celdas. Los rótulos aceptan fórmulas con subíndices y superíndices, y cada tipo tiene claves `blank*` para completar.
- **omr, modo planilla**: `alucard omr build --modo planilla` deja las burbujas fuera de las hojas de los estudiantes. Los exámenes salen sin franja, con el nombre y la variante, y `planilla_<exam_id>.pdf` trae el marco OMR de cada estudiante (ArUco, burbujas, QR firmado y nombre), varios por hoja con líneas de corte (`--por-hoja`). La app lo escanea igual que una carátula. `verify-geometry` verifica cada marco de una página con varios.
- **diagramas de control de procesos**: nueve tipos de bloque ```` ```estructura ```` con las cuentas hechas por alucarD (`generador_examenes/control.py`, sin numpy): `block_diagram` (realimentación, perturbación y cascada), `time_response` (escalón, rampa e impulso, de lazo abierto o cerrado con PID y tiempo muerto; sobrepico, tiempos de pico, subida y establecimiento, τ, θ y la tangente de la curva de reacción), `bode` (asíntotas y márgenes), `nyquist`, `pole_zero`, `root_locus` (asíntotas y ganancia crítica), `instrumentation` (P&ID ISA-5.1), `ladder` (PLC) y `grafcet`. Cada uno con casilleros `blank*` para completar.
- **registro**: registro de exámenes tomados en JSON (`alucard-examen/1`, con JSON Schema), un archivo por examen en `<carpeta>/<cuatrimestre>/<id>.json`. Guarda la definición, cada pregunta con su contenido y huella, el orden de preguntas y opciones de cada tema y los resultados. `alucard registro guardar` (o `generar --registrar`) lo guarda explícitamente; `generar` y `validar` dejan afuera las preguntas que ya salieron en el cuatrimestre (`repetidas`: `evitar`, `avisar` o `permitir`). `registro resultados` importa un CSV por estudiante; `registro analizar` calcula la dificultad, la discriminación, el índice D, las omisiones y los distractores de cada pregunta, sumando todos sus usos, y el alfa de cada tema. `registro listar` y `registro usadas` cruzan los datos.
- **omr**: `alucard omr build|validate|preview-curve|calibration-sheet|verify-geometry` implementa `OMR_SPEC.md`. Genera un examen por estudiante con carátula OMR: fiduciales ArUco, burbujas de la rúbrica y de la nota final, y un QR con `STUDENT_ID` y `CHK` HMAC, más QR de pie en las páginas 2..N. También genera la nómina con `student_id` internos, el manifiesto `omr-layout/2` validado con JSON Schema, la hoja docente con los QR de configuración `OMRCFG2:` y `OMRCFG/2`, la hoja de calibración y el log del lote. `verify-geometry` mide en el PDF que cada burbuja quede a menos de 0,3 mm de su lugar. Dependencias nuevas: `segno` y `jsonschema`; `zxing-cpp` para los tests.
- **temas**: `generar` y `validar` avisan cuando dos o más temas salen con las mismas preguntas (con sólo el orden cambiado, o idénticos: mismo orden de preguntas y de opciones), con qué cambiar para que difieran; el `informe.md` lo asienta en «Orden de cada tema».
- **estilo**: el PDF del examen lleva un renglón «Apellido y Nombre» debajo del encabezado de cada página impar desde la 3, para que cada hoja impresa a doble faz diga de quién es; `estilo.nombre_en_hojas = false` lo saca.
- **informe**: si la generación falla después de leer los bancos, `informe.md` se escribe igual con el error, cada pool con lo que podía elegir, el filtro que lo dejó sin preguntas y qué hay parecido en el banco (`¿Quisiste decir «punteros»?`), las rutas de `input_banco`, las categorías y etiquetas cargadas y los ids repetidos; el resumen final dice dónde quedó. El error de un pool insuficiente también nombra el filtro y las sugerencias. El informe de una generación buena suma las categorías del banco.
- **bancos**: un `banco.toml` en una carpeta de bancos toma la categoría (`categoria = "carpeta"`, `"prefijo"` o `"si_falta"`) y las etiquetas (`etiquetas = true`, `agregar_etiquetas`) de la estructura de carpetas; uno en una subcarpeta cambia sólo su subárbol.
- **bancos**: los ids repetidos quedan asentados: qué pregunta queda y cuál se descarta, con sus archivos, en el resumen final de `generar` y `validar` (y en `avisos` con `--json`), en una sección de `informe.md` y al final de `alucard categorias --resumen`.
- **bancos**: caché de los bancos ya leídos en `~/.cache/alucard/bancos/`, por contenido del archivo y versión del código, con los avisos del parser; `ALUCARD_SIN_CACHE=1` lo apaga y `ALUCARD_CACHE_DIR` lo mueve.
- **criterio de corrección**: el comentario pegado arriba de una pregunta GIFT, salvo las etiquetas, la categoría y los separadores, sale en la clave del profesor.
- **debug_candidatas**: en `alucard.toml` o en `configuracion_examen`, `generar` deja `candidatas.txt` en la salida con cada pregunta que cada pool podía elegir, como `banco:id` y con su comentario de etiquetas en el renglón de abajo.
- **PlantUML**: `configuracion_examen.escala_plantuml` cambia el tamaño de todos los diagramas sin `[escala]`. `[ancho]` y `[alto]` son límites: un diagrama chico ya no se agranda.
- **sortear_por_tema**: en `configuracion_examen` o en un pool, cada tema toma otras preguntas y se usan todas las candidatas antes de repetir. El informe muestra las de todos los temas.
- **avisos de desborde**: `generar` avisa, con la pregunta y los temas, de los renglones de código, fórmulas, tablas y partes de una pregunta que el armado del PDF no puede acomodar.
- **números de línea**: `configuracion_examen.numerar_codigo` para todo el examen, y `// [numerar]` y `// [sin-numerar]` antes de un bloque de código. Moodle descarta las marcas.
- **generar, validar**: terminan con un resumen de los exámenes que fallaron, con el motivo, y de los avisos a revisar antes de imprimir. Con `--json`, van en `motivo` y `avisos`.
- **diagramas**: `linked_list` y `matrix` dibujan el stack y el heap (`zones`), una estructura cabecera (`header`) o dueña de la matriz (`owner`), con punteros a los nodos, a las filas y a los largos, y `nodeType`, `lengthsType` y `lengthsAddr`. Las matrices aceptan direcciones simbólicas (`@M`, `@F0`).
- **espacio de los desarrollos**: `configuracion_examen.espacio_desarrollo` y las etiquetas `desarrollo-cero`, `-chico`, `-mediano`, `-grande` y `-pagina` eligen el recuadro de cada pregunta, que lleva renglones en el PDF y en el HTML. La etiqueta manda sobre la opción general, salvo con `forzar_espacio_desarrollo: true`. `pequeno` se sigue leyendo como `chico`.
- **debug_consignas**: en `alucard.toml` o en `configuracion_examen`, muestra junto a cada pregunta el título o el id de la pregunta del banco y pone la marca de agua «Debug» en cada página; `generar` avisa mientras esté activo.
- **manual**: referencia de todas las claves de la definición YAML y de `alucard.toml`; un test falla si una queda sin documentar.
- **diagramas PlantUML**: los bloques ```` ```plantuml ```` se dibujan en el PDF y el HTML, con sus opciones en comentarios (`[centrado]`, `[ancho, 60%]`, `[alto]`, `[escala]`, `[letra]`, `[color]`, `[tema]`, `[alt]`). Salen en blanco y negro salvo `[color]` o `[tema]`, y cada dibujo queda en una caché por contenido. `lint-gift` informa los inválidos y `doctor` dice qué PlantUML encontró.
- **Moodle XML**: la etiqueta `desarrollo-pequeno`, `-mediano` o `-grande` da el tamaño de un desarrollo, igual que en GIFT, y no queda entre las etiquetas de la pregunta.
- **saltos de página**: una pregunta que no entra en una página ya no sale con el texto encimado: se corta por sus encabezados, antes de las opciones y, si hace falta, por donde toque. La marca `// [corte]` indica dónde se puede cortar. `desarrollo_en_hoja_separada` lleva cada pregunta de desarrollo a su propia hoja, con el resto para responder.
- **bancos**: `input_banco`, `-i` y `alucard lint-gift` aceptan carpetas y recorren sus subcarpetas, leyendo solo `.gift` y `.xml`: un `.txt` se lee únicamente si se lo nombra. El filtro `banco` de un pool distingue por subcarpeta (`unidad1/teoria.gift`).
- **tablas**: bloque ```` ```tabla ```` con sintaxis Markdown y opciones de presentación en comentarios (`// [centrado] [ancho, 80%]`): ubicación, ancho, columnas, alineación, alto de las celdas vacías, relleno, letra, bordes, sombreado y encabezado. En Moodle el bloque se ve como código y no choca con GIFT; `voight unify` lo convierte en una tabla HTML. `lint-gift` y `generar` avisan las opciones inválidas. Una celda vacía es para completar: en el PDF su columna toma el ancho disponible. En HTML las tablas tienen bordes.
- **fórmulas y tablas para Moodle**: `matematica.a_svg` dibuja una fórmula como SVG con Typst y `tablas.tabla_a_moodle` arma una tabla HTML con sus estilos en línea; son lo que usa `voight unify` en Moodle XML.
- **fórmulas**: `$...$`, `$ ... $` y `$$...$$` con LaTeX en preguntas y consignas, como MathML en el HTML y matemática de Typst en el PDF, sin dependencias nuevas. Una fórmula inválida sale como código, con aviso en `generar` y error en `lint-gift`.
- **diagramas**: tipos nuevos para evaluar más temas: `struct` (offsets, relleno y `sizeof` calculados como en gcc de 64 bits, con `typedef`, y `variant: opaque` para los tipos opacos), `adt` (operaciones, invariante y representaciones de un TAD), `complexity` (curvas de crecimiento, también con mediciones, y `variant: classes` con conjuntos anidados), `flowchart` (secuencia, decisión y repetición), `cost_table` (costo y veces por línea, y T(n)), `trace_table` (la de statics y una de variables para pruebas de escritorio) y `call_tree` (árbol de llamadas recursivas, con orden, retornos y costo por nivel). Todos admiten casilleros en blanco para completar.
- **diagramas**: `matrix` con `variant: flat` (matriz dinámica plana: un solo `malloc` y `m[i * C + j]`, con `showLogical` para ver también la matriz) y, en `linked_list`, `pointers` (cursores como `actual` y `ant`, o `final` en una cola enlazada) y la lista vacía con `values: []`.
- **generar**: la clave `definicion` de `alucard.toml` (una o una lista) dice qué exámenes arman `alucard generar` y `alucard validar` sin `-d`, y `-d` se puede repetir. Con varias definiciones, cada examen sale en `<salida>/<nombre del YAML>/` o en el `subdirectorio` de la definición, relativo a la salida, que agrupa las partes de un examen compuesto; si una falla, las demás se generan igual y el comando sale con 1. Con `--json`, un solo documento con el resultado de cada una en `examenes`. `alucard iniciar` deja el proyecto listo para `alucard generar` sin opciones.
- **estilo**: `[estilo]` en `alucard.toml` (y `estilo` en la definición, que manda clave por clave) personaliza la tipografía del texto y del código y su tamaño, el encabezado y el pie de página (izquierda, centro y derecha, con `{institucion}`, `{materia}`, `{examen}`, `{fecha}`, `{tema}`, `{pagina}` y `{paginas}`) y un logotipo a la izquierda o a la derecha del encabezado, en el examen y en la clave, en HTML y PDF. `alto_contraste = true` deja todo el texto en negro, sin grises (también en los diagramas y en el código) y los bordes negros.
- **justificación**: `configuracion_examen.lineas_justificacion` agrega debajo de cada pregunta de selección múltiple una sección «Justificación» con esa cantidad de renglones (HTML y PDF); cada pool la cambia o la quita con su propio `lineas_justificacion`, y `titulo_justificacion` cambia el título (por omisión, el del idioma).
- **diagramas**: tipo `call_stack` (pila de llamadas): marcos de activación desde `main` hasta el tope, con parámetros, variables, tipos, direcciones (la pila crece hacia abajo; punteros de 8 bytes), flechas de puntero entre marcos y a dónde vuelve cada uno; con `steps`, la pila en varios momentos alineados en la base, con los marcos que acaban de retornar punteados y su valor de retorno. Valores y direcciones en blanco para completar.
- **diagramas-md**: `alucard diagramas-md` y el hook de pre-commit `alucard-diagramas` dibujan los bloques ```` ```estructura ```` de los Markdown en `<dir>/diagramas/estructura-<hash>.svg` (hash del contenido del bloque) y borran los que sobran, para publicar los enunciados con sus diagramas sin alucarD (`deckard export myst`). `--verificar` sólo informa.
- **diagramas**: tipo `matrix` en los bloques ```` ```estructura ````: matriz estática (`int m[F][C]`, con índices, direcciones en orden de filas y, con `showLinear`, su disposición en memoria) y dinámica (`variant: dynamic`, `int **m`: arreglo de punteros a filas, filas de largo propio o NULL). Resaltado de celdas, filas y columnas, y valores/direcciones en blanco para completar. Hasta 10×10: una matriz más grande (o `rows`/`cols` fuera de 1–10) es un error. Matrices dentadas (`variant: jagged`): filas de distinto largo con el arreglo de largos (`showLengths`, `lengths`, `blankLengths`) o un centinela al final de cada fila (`sentinel`).
- **consignas prácticas**: tipo de pregunta `consigna_practica` para ejercicios en el formato de deckard (`<tema>/<id>/ejercicio.yaml` + `enunciado.md`, `solucion.c`, `.h`), leídos sin depender de deckard. `--init` crea `consignas/` con una de ejemplo y la definición de ejemplo la usa (`input_consignas`).
- **repositorios externos**: clave `repositorios_externos` de la definición para sumar al banco del proyecto carpetas de la misma computadora: bancos GIFT/XML (`tipo: preguntas`) o bancos de consignas deckard, como el repositorio de enunciados (`tipo: deckard`; `auto` lo detecta). Cada pregunta lleva la etiqueta `repo:<nombre>`.
- **presentación de las consignas**: `configuracion_examen.presentacion_consignas` y `presentacion` por pool deciden qué se muestra (título, metadatos, enunciado y secciones a omitir, tabla de funciones, cabecera, cuántas pistas), si hay espacio para resolver y con cuántos renglones, y si la solución va a la clave.
- **pools**: filtros por tiempo requerido `minutos_min`, `minutos_max` y `presupuesto_minutos` (suma máxima de lo elegido).
- **typst**: las tablas, títulos y listas del HTML de las preguntas pasan al PDF.
- **pools**: sorteo de las preguntas que entran en cada pool con la semilla del examen (reproducible, y el mismo en `build` y `balance-check`); `configuracion_examen.sortear_preguntas: false` vuelve a tomar las primeras que pasan los filtros.
- **diagramas**: bloques de código `estructura` en preguntas y consignas con el formato de bloques de statics, dibujados como SVG en el HTML y en el PDF de Typst: arreglo, lista enlazada (simple, doble, circular y circular doble), pila (también en varios pasos), cola (lineal y circular) y árboles (binario, ABB e AVL por inserciones con factor de balance, montículo con su arreglo, y nodos con `*izq`/`*der`). Comando `alucard diagrama` para dibujar un bloque o un documento de statics.
- **sintetizador**: plantillas `array-decay`, `punteros-salvajes`, `punteros-colgantes` y `fugas-malloc`. Las de comportamiento indefinido se verifican con los avisos de `gcc -fanalyzer` y mezclan variantes correctas; las de fugas cuentan los bytes sin liberar envolviendo `malloc`/`calloc`/`realloc`/`free`.
- **sintetizador**: el banco GIFT pone cada plantilla en la categoría `sintetizados/<plantilla>`, para elegirla desde un pool.
- **sintetizador**: `--opciones` fija cuántas opciones tiene cada pregunta (2 a 8).
- **comandos**: cada tarea es un comando: `generar`, `validar`, `ortografia`, `categorias`, `asistente` e `iniciar` (`c525bb6`).
- **config**: `alucard.toml` con la configuración del curso (bancos, salida, temas, semilla, formato, ortografía); la línea de comandos manda sobre la definición y la definición sobre el toml (`9133b45`).
- **ver**: `alucard ver BANCO` muestra una pregunta (por título, id o línea) o el banco entero como sale en el examen, en HTML o PDF y con `--clave` (`a5a8783`).
- **watch**: `generar -w` y `ver -w` regeneran al guardar una fuente (definición, toml, bancos, consignas, imágenes, plantilla) (`29d608f`).
- **informe**: `informe.md` junto a los temas, con los pools, las preguntas elegidas, el orden de cada tema y las consignas que no podían entrar con su motivo (`b7cb245`).
- **lint-gift**: revisa los bloques `estructura` y, con `--compilar`, el código C de las preguntas con `gcc -fsyntax-only` (`6f076bc`).
- **sintetizar**: el catálogo dice cómo se verifica cada plantilla, `--muestra` imprime una pregunta de ejemplo y el MANUAL explica cómo agregar una plantilla (`5339ca3`).
- **categorias**: `--resumen` muestra el inventario por categoría y tipo y si cada pool tiene las que pide (`fbec635`).
- **ortografia**: diccionario de la cátedra en `alucard.toml` (`palabras` y `diccionario`) (`61ae8b6`).
- **sintetizar**: el banco se formatea con `voight fix code-indent`, `code-chars --to-fullwidth` y `format` (`--sin-voight` lo saltea) (`70badbf`).
- **comandos**: `build` y `balance-check` usan `input_consignas` y `repositorios_externos` de la definición, ya no exigen `-i` y suman `--consignas` y `--repositorio` (también sin YAML); `--spellcheck` revisa también las consignas y los repositorios de la definición; `--category-tree` acepta carpetas (repositorios de preguntas o de consignas) y, con `-d`, suma las fuentes de la definición; `--wizard` pregunta por bancos, consignas, repositorios externos y sorteo, y arma pools de consignas con filtros de tiempo y renglones.

### Cambiado

- **examen**: el dato del estudiante es «Legajo / DNI», en lugar de «Padrón / DNI» e «ID/Matrícula»; la hoja de asistencia dice «Legajo». `--padron` y `padron.txt` de `repartir` siguen igual: son la lista de usuarios de GitHub.
- **GIFT**: los bancos se importan en Moodle tal cual. Las etiquetas van en un comentario (`// [tag, punteros, facil]`) y la categoría de una pregunta en `// [category, …]`, sin `:` (`[tag:x]`, el formato que exporta Moodle, se lee y `lint-gift --fix` lo cambia); el desarrollo es `{}` y su tamaño una etiqueta (`[tag, desarrollo-grande]`). Las preguntas no usan `:` (salvo los bloques `estructura` y las fórmulas, que hay que preprocesar de todas formas): `alucard lint-gift` lo marca como error. La sintaxis anterior se sigue leyendo con un aviso y `alucard lint-gift --fix` la migra.
- **pdf**: Typst es el único motor de PDF y `alucard doctor` lo exige (también comprueba que el módulo se pueda importar). Se quitó WeasyPrint, con sus dependencias del sistema (Pango, Cairo y GTK3 en Windows). Si Typst no compila, `alucard generar` dice en qué pregunta y sale con 1, en vez de armar otro PDF con un formato distinto; `alucard ver` hace lo mismo.
- **diagramas**: más contraste en las listas enlazadas: las etiquetas `dato`, `*sig`, `*ant` y `sig:…`/`ant:… | sig:…` pasan de gris a negro (sin negrita) y un punto más grandes.
- **cli**: `--init`, `--wizard`, `--category-tree`, `--spellcheck` y `--validate` siguen andando con un aviso y no aparecen en la ayuda (`c525bb6`).
- **sintetizador**: `alucard sintetizar <plantilla>` es un comando (sin plantilla, lista las disponibles); reemplaza a `--sintetizar`, `--listar-sintetizadores`, `--cantidad` y `--formato-banco` (ahora `-c` y `-f`). Las plantillas pasan a `synthesizer/plantillas.py` y la compilación a `synthesizer/sandbox.py`.

### Corregido

- **caché de bancos**: la clave incluye el binario `dibu` y el theme de los diagramas. Antes, al actualizar `dibu` o cambiar de theme, se reusaban los SVG dibujados con lo anterior.
- **doctor**: busca `dibu` como al dibujar (`ALUCARD_DIBU` / `DIBU_BIN`, el `.venv` y el `$PATH`); antes lo daba por faltante si estaba sólo en el `.venv`.
- **GIFT**: un comentario que nombraba `[corte]` contaba como un bloque, corría los ids de las preguntas y cambiaba el sorteo.
- **consignas**: `presentacion_consignas.lineas: 0` era un error de validación, y el examen no se volvía a generar. Ahora es sin renglones.
- **PDF**: el tamaño de las preguntas de desarrollo se ignoraba: todas salían con el mismo recuadro. Ahora se respetan las etiquetas.
- **PDF**: una pregunta en hoja propia que era la primera del examen saltaba a la página siguiente y dejaba la primera casi vacía.
- **Moodle XML**: `responseformat` ya no decide el tamaño de un desarrollo.
- **GIFT**: `\:` se imprimía con la barra dentro de un bloque de código.
- **`lint-gift --fix`**: agregaba renglones en blanco en cada pasada; ahora solo escribe lo que corrige.
- **texto**: los caracteres en ancho completo se normalizan también en las preguntas sin `[markdown]`.
- **texto**: los superíndices, subíndices y fracciones ya no se pierden al leer un banco: `O(n²)` salía `O(n2)` y `O(2ⁿ)`, `O(2n)`, también en los diagramas.
- **`--accessible`**: se aceptaba y no hacía nada. Ahora genera letra de 14 puntos y alto contraste; los tamaños fijos del PDF y sus diagramas crecen con la letra.
- **pools**: el filtro `banco` se ignoraba y el pool tomaba preguntas de todos los bancos; ahora filtra por el nombre del archivo.
- **Moodle XML**: la categoría de un `<question type="category">` no se aplicaba y todo caía en `General`. Vale para las preguntas que le siguen, como ruta (`$course$/top/estructuras/listas` es `estructuras/listas`).
- **`balance-check` y `build`**: con `-d`, toman los bancos de `alucard.toml` si la definición no los trae.
- **GIFT**: `{=a =b}` es una respuesta corta con varias respuestas aceptadas, no una selección múltiple sin incorrectas; `{TAD}` o `{FIFO}` son respuestas cortas, no verdadero/falso; y los escapes (`\=`, `\{`…) se aplican también en el enunciado, donde se imprimían con la barra.
- **html**: los diagramas anchos (una lista de 4 nodos, una matriz plana) se salían del recuadro de la pregunta; ahora se achican.
- **diagramas**: un bloque con un dato de otro tipo (por ejemplo, una lista donde va un número) cortaba la generación del examen; ahora sale como «Diagrama inválido», como cualquier otro bloque mal escrito.
- **diagramas**: en `call_stack` con `steps`, la columna de cada momento crece con su rótulo; un rótulo largo («segunda llamada, antes de c++») ya no se corta ni lo pisa la columna siguiente.
- **diagramas**: un `title` o `subtitle` más ancho que el dibujo quedaba cortado; el SVG ahora se ensancha para que entren.
- **parser GIFT**: las marcas escapadas `\=`, `\~` y `\#` de una opción se tomaban como una opción nueva o como retroalimentación (`p->sig \=\= HEAD` se partía en tres opciones, dos «correctas»). Ahora son texto y se desescapan, en selección múltiple y en respuesta corta.
- **sintetizador**: los dos puntos del título, el enunciado y las opciones del GIFT van en ancho completo (`：`) (`db82751`).
- **sintetizador**: los títulos repetidos se numeran `n2`, `n3`… en lugar de `#2` (el `#` colisiona en GIFT).
- **errores**: si Typst no compila, el aviso dice qué pregunta y de qué banco; un diagrama inválido se avisa con su pregunta; «Preguntas insuficientes» dice la sección, el pool, su filtro y qué hacer; el proyecto de `iniciar` pedía más preguntas de las que tiene su banco (`07238ad`).
- **pdf**: las fuentes de Typst se cargan una vez por proceso: cada compilación las volvía a buscar (0,3 s); 4 temas con clave bajan de 3,8 s a 1,5 s (`cea5fe4`).
- **pdf**: cuando Typst falla al compilar, el respaldo con WeasyPrint ya no queda colgado. Un error de la librería `typst` reintentaba con el binario del sistema, que fallaba igual después de recorrer todas las fuentes instaladas (casi un minuto por tema y por clave). Ahora el binario sólo se usa sin la librería y tiene un tiempo máximo.
- **spellcheck**: con `-d` revisa los bancos del proyecto y, de las consignas y los repositorios externos, sólo lo que algún pool puede elegir (antes mandaba el repositorio entero a LanguageTool); las consignas se revisan sobre su Markdown y no sobre el HTML resaltado (la API pública respondía 413), y los diagramas SVG se enmascaran.
- **sintetizador**: el banco GIFT declara `[markdown]` en cada pregunta (el código en línea salía con los acentos graves).
- **gift**: las opciones en `[markdown]` ya no quedan envueltas en `<p>`.
- **pools**: `puntaje_fijo_por_pregunta` también se aplica a las `preguntas_fijadas` (antes quedaban con el puntaje del banco) (`fdae19c`)
- **consignas**: `secciones_excluidas` también omite las directivas MyST con título, como `:::{tip} Ayuda (pseudocódigo)` (`c0aa8ca`)

### Documentación

- **manual**: ejemplo completo de parcial práctico con banco GIFT, consigna local fija y consignas sorteadas del repositorio de enunciados

## [5.11.0] - 2026-09-28

### Agregado

- **cli**: cumplir el contrato de línea de comandos de LINEAMIENTOS §3.2 (N-ECO-04) (`f61b796`)

### Documentación

- agregar el texto de la licencia GPL-3.0-or-later que declara pyproject (N-ECO-06) (`f66ea3b`)
- **readme**: enlazar COMPLIANCE_REPORT y descripcion en su ubicación actual (N-ECO-17) (`230b6b1`)
- incorporar manual de uso integral y referencia tecnica (alucarD) (`8712b94`)

### Mantenimiento

- **calidad**: verificar errores de Python y dependencias vulnerables (N-ECO-08, N-ECO-13) (`28b9315`)
- **deps**: mover las dependencias de desarrollo a dependency-groups (N-ECO-07) (`e951848`)
- **deps**: quitar las cotas superiores que fijaban versiones vulnerables (N-ALUCARD-01) (`4a120f2`)

## [5.10.1] - 2025-11-06

### 🐛 Correcciones

#### Parser GIFT - Soporte para $CATEGORY
- ✅ **Directiva `$CATEGORY:`** ahora procesada correctamente
- ✅ **Categorías aplicadas** a todas las preguntas siguientes
- ✅ **Jerarquía completa** en explorador de categorías
- ✅ **Compatible con** formato Moodle GIFT estándar
- ✅ **Mantiene soporte** para `[category: nombre]` inline

**Problema resuelto**: El explorador de categorías mostraba todas las preguntas bajo "General" en lugar de la estructura jerárquica correcta definida con `$CATEGORY:` en archivos GIFT.

**Impacto**: El explorador de categorías ahora muestra correctamente la estructura completa de categorías anidadas (ej: `$course$/top/programacion_1/arrays/arreglos`).

### 📂 Commits
- `a00d4af` - Corrige parser GIFT para soportar formato estándar $CATEGORY

---

## [5.10.0] - 2025-11-06

### ✨ Nuevas Funcionalidades

#### 📋 Configuraciones de Ejemplo
- ✅ **5 configuraciones YAML completas** en `examenes_prueba/`
  - `ejemplo_1_basico.yaml`: Configuración mínima
  - `ejemplo_2_mixto.yaml`: Múltiples layouts y tipos
  - `ejemplo_3_analisis_codigo.yaml`: Layout para código extenso
  - `ejemplo_4_categorias.yaml`: Filtrado avanzado por categorías
  - `ejemplo_5_completo.yaml`: Todas las características disponibles
- ✅ **Demuestran** variables personalizadas, layouts, filtros, etiquetas
- ✅ **Validadas** con bancos reales del proyecto

#### 🔧 Linter GIFT Mejorado
- ✅ **Validación mejorada** con nombre de pregunta en errores
- ✅ **Detecta** formato incorrecto de tags y categorías
- ✅ **Verifica** opciones vacías o sin marcadores válidos
- ✅ **Preserva** bloques de código markdown durante formateo
- ✅ **Normaliza** espacios alrededor de componentes GIFT
- ✅ **Mensajes** de error más descriptivos y contextualizados

### 🐛 Mejoras

#### 📝 Logging Mejorado
- ✅ **Nombre de banco** incluido en warnings del parser GIFT
- ✅ **Conteo de bloques** procesados en mensajes de éxito
- ✅ **Errores contextualizados** con información del archivo fuente
- ✅ **Facilita debugging** de bancos problemáticos

#### 📚 Documentación Consolidada
- ✅ **README.md** y **CHANGELOG.md** como documentación principal
- ✅ **Archivos antiguos** movidos a `.docs_backup/old_root/`
- ✅ **Sección de ejemplos** agregada al README
- ✅ **Reducción de redundancia** en documentación

### 📂 Commits
- `e270712` - Mejora mensajes de logging con información más detallada
- `[hash]` - Agrega 5 configuraciones de ejemplo para verificar funcionalidad
- `7f8dad7` - Consolida documentación: mueve archivos redundantes a backup
- `58c5cee` - Mejora linter GIFT con validaciones adicionales y mejor formato

---

## [5.9.1] - 2025-11-06

### 🐛 Corregido

#### Explorador de Categorías - Clasificación por Tipos
- ✅ **Agregado desglose por tipos de pregunta** en el árbol de categorías
- ✅ **Visualización mejorada** mostrando conteo por tipo (Sel. Múltiple, V/F, Desarrollo, etc.)
- ✅ **Ejemplo de salida**: "15 preguntas (10 Sel. Múltiple | 3 V/F | 2 Desarrollo)"
- ✅ **Estilos CSS** para badges de tipos con formato compacto
- ✅ **Labels traducidos** en español para mejor legibilidad

#### Cambios Técnicos
- Agregado `type_counts: Dict[str, int]` a clase `CategoryNode`
- Método `add_question()` ahora acepta parámetro `question_type`
- Actualizado `build_category_tree()` para pasar tipo de pregunta
- JavaScript del viewer con diccionario `typeLabels` para traducciones
- Nuevo estilo CSS `.type-breakdown` para mostrar desglose inline

---

## [5.9.0] - 2025-11-05

### ✨ Agregado - Explorador de Categorías

#### Nueva Herramienta: Visor de Árbol de Categorías
- ✅ **Generación HTML interactiva** del árbol de categorías de bancos
- ✅ **Visualización jerárquica** con estructura de árbol expandible/colapsable
- ✅ **Contadores de preguntas** por categoría y subcategoría
- ✅ **Botones de copiado** para nombres de categorías al portapapeles
- ✅ **Búsqueda en tiempo real** para filtrar categorías
- ✅ **Interfaz moderna** con gradientes, sombras y animaciones
- ✅ **Responsive design** adaptado a diferentes tamaños de pantalla
- ✅ **Estadísticas globales** de total de preguntas y bancos cargados
- ✅ **Controles de navegación**: Expandir/colapsar todo
- ✅ **Atajos de teclado**: Presiona `/` para enfocar búsqueda

#### Integración en CLI
```bash
# Uso básico
generador-examenes --category-tree bancos/teorico.gift

# Múltiples bancos
generador-examenes --category-tree bancos/*.xml bancos/*.txt

# Con directorio de salida custom
generador-examenes --category-tree bancos/*.xml -o reportes
```

#### Características Técnicas
- **Módulo nuevo**: `generador_examenes/config/category_tree_viewer.py`
- **Estructura de árbol**: Clase `CategoryNode` para representación jerárquica
- **Parser integrado**: Usa el sistema de parsers existente (GIFT, XML)
- **Generación HTML**: Template completo con CSS y JavaScript embebidos
- **Tooltips visuales**: Notificaciones toast al copiar categorías
- **Colores codificados**: Badges para contadores y tipos de archivo

#### Beneficios para el Usuario
1. **Descubrimiento**: Explora qué categorías existen en tus bancos
2. **Planificación**: Ve cuántas preguntas hay disponibles por tema
3. **Configuración rápida**: Copia nombres exactos para tu YAML
4. **Documentación**: Exporta estructura de bancos para referencia
5. **Debugging**: Verifica organización y conteos de preguntas

### 🔧 Modificado
- 📝 **README.md**: Agregada sección "Explorador de Categorías"
- 📝 **CLI (__main__.py)**: Nuevo argumento `--category-tree`
- 📝 **Documentación**: Ejemplos de uso del visor de categorías

### 📊 Estadísticas
- **Tests totales**: 253 (sin cambios)
- **Tests pasando**: 253/253 (100%)
- **Cobertura**: 72% (nueva funcionalidad sin tests por ahora)
- **Líneas de código**: +400 (nuevo módulo category_tree_viewer)

---

## [5.8.0] - 2025-11-05

### ✨ Agregado

#### Mejoras de CSS para Impresión
- ✅ **Optimización de bloques de código**: Bordes simples, fondo blanco, mejor legibilidad
- ✅ **Modo B/N mejorado**: Eliminación completa de colores en impresión para ahorro de tinta
- ✅ **Guardas de markdown**: Estilos específicos para código con bordes simples
- ✅ **Reducción de espacio**: Padding y márgenes optimizados para papel

#### Logging Mejorado
- ✅ **Campo `fuente_banco`**: Agregado a modelo `Pregunta` para trazabilidad
- ✅ **Método `__str__` mejorado**: Más información en logs (banco origen, opciones, tags)
- ✅ **Método `__str__` para `PoolConfig`**: Información detallada de filtros y configuración
- ✅ **Logs con checkmarks**: Uso de ✓ para indicar operaciones exitosas

#### Soporte para Múltiples Categorías
- ✅ **Campo `categorias`**: Lista de categorías en `PoolConfig` (OR lógico)
- ✅ **Filtrado mejorado**: Soporte para `categoria` (single) o `categorias` (multiple)
- ✅ **Wizard actualizado**: Opción para seleccionar múltiples categorías

#### Wizard Mejorado
- ✅ **Selección de layouts**: Interfaz para elegir layout por sección
- ✅ **Descripción de layouts**: Info de densidad y páginas por layout
- ✅ **Soporte categorías múltiples**: Configuración de varias categorías por pool

#### Configuraciones de Exámenes de Prueba
- ✅ **5 exámenes completos** en `examenes_prueba/`:
  - `examen_01_mixto_basico.yaml`: Mixto con 3 secciones y 3 layouts
  - `examen_02_codigo_intensivo.yaml`: Análisis de código profundo
  - `examen_03_compacto_multiple.yaml`: 10 temas con layouts compactos
  - `examen_04_desarrollo_puro.yaml`: Solo preguntas de desarrollo
  - `examen_05_layouts_mixtos.yaml`: Demostración de todos los layouts
- ✅ **Variables personalizadas**: Uso extensivo de f-strings
- ✅ **Configuración completa**: Todos los parámetros en YAML

#### Documentación Consolidada
- ✅ **README.md**: Sección de especificación técnica agregada
- ✅ **Arquitectura de plugins**: Documentación de parsers y renderers
- ✅ **Flujo de ejecución**: Diagrama completo del pipeline
- ✅ **Modelos Pydantic**: Estructura de datos documentada
- ✅ **Limpieza de docs**: Eliminados archivos redundantes, solo README y CHANGELOG

### 🔧 Modificado
- 📝 **Parsers**: `gift_parser.py` y `moodle_parser.py` agregan `fuente_banco` automáticamente
- 📝 **Logic**: Función `_filtrar_preguntas_pool` soporta `categorias` múltiples
- 📝 **Models**: `Pregunta.fuente_banco` agregado como campo opcional

### 🗑️ Eliminado
- 🧹 **Documentación redundante**: 17 archivos markdown consolidados en README.md y CHANGELOG.md
- 🧹 **Backups**: Archivos movidos a `.docs_backup/` para referencia

### 📊 Estadísticas
- **Tests totales**: 253 (sin cambios)
- **Tests pasando**: 253/253 (100%)
- **Cobertura**: 77% (sin cambios)
- **Exámenes de prueba**: 5 configuraciones completas
- **Líneas de documentación**: -15K (consolidación)

---

## [5.7.0] - 2025-11-05

### ✨ Agregado - Configuración en YAML con CLI Override

#### Nueva Funcionalidad: Configuración Completa en YAML
- ✅ **Campos de generación en YAML**: Ahora se puede especificar toda la configuración en el YAML
  - `input_banco`: Lista de rutas a bancos de preguntas
  - `output_dir`: Directorio de salida (default: "./output")
  - `path_images`: Directorio de imágenes (opcional)
  - `numero_temas`: Número de temas a generar (default: 1)
  - `semilla`: Semilla aleatoria (default: 42)
  - `formato`: Lista de formatos de salida (default: ["html"])
- ✅ **CLI Override**: Argumentos de línea de comandos sobrescriben valores del YAML
- ✅ **Uso simplificado**: Ejecutar con solo `-d archivo.yaml` si todo está en el YAML
- ✅ **Backward compatible**: Sigue funcionando con CLI tradicional

#### Ejemplo de Uso
```bash
# Solo con YAML (si todo está configurado)
generador-examenes -d mi_examen.yaml

# Override de opciones específicas
generador-examenes -d mi_examen.yaml -n 5  # Genera 5 temas en vez de lo configurado
generador-examenes -d mi_examen.yaml -f pdf  # Genera PDF en vez de HTML
generador-examenes -d mi_examen.yaml -o ./mis_examenes  # Cambia directorio de salida
```

#### Ejemplo de YAML Completo
```yaml
# Configuración tradicional
nombre_examen: "Parcial de Programación"
institucion: "Universidad Nacional"
materia: "Programación 1"

# Nueva configuración de generación (opcional)
input_banco:
  - "bancos/codigo.xml"
  - "bancos/teorico.gift"
output_dir: "./output"
numero_temas: 3
semilla: 42
formato:
  - "html"
  - "pdf"

secciones_examen:
  - nombre: "Sección 1"
    pools:
      - cantidad: 10
```

### 🔧 Arreglado
- 🐛 Tests actualizados para soportar nueva funcionalidad

### 📊 Estadísticas
- **Tests totales**: 253 (sin cambios)
- **Tests pasando**: 253/253 (100%)
- **Cobertura**: 77% (sin cambios)

---

## [5.6.0] - 2025-11-05

### ✨ Agregado - Modularización de Tipos de Preguntas

#### Nuevo Módulo: `question_types.py`
- ✅ **Enum `QuestionType`** con metadatos completos de cada tipo
- ✅ **Propiedades por tipo**:
  - `display_name`: Nombre legible ("Selección Múltiple", "Verdadero/Falso", etc.)
  - `requires_options`: Indica si requiere opciones de respuesta
  - `supports_partial_credit`: Soporte para puntos parciales
  - `typical_points`: Puntaje sugerido típico
  - `ideal_time_minutes`: Tiempo sugerido para resolver
- ✅ **Conversión Moodle**: Métodos `from_moodle_type()` y `to_moodle_type()`
- ✅ **Registry Pattern**: `QuestionTypeRegistry` para gestión centralizada
- ✅ **Estimación de duración**: `estimate_exam_duration()` basado en tipos y cantidades
- ✅ **Funciones helper**: `is_valid_question_type()`, `get_display_name()`, `requires_options()`

#### Tests
- ✅ **24 nuevos tests** con 100% cobertura del módulo
- ✅ Tests de propiedades, conversiones, registry y helpers
- ✅ Tests de integración con estimación de duración

### 📊 Estadísticas
- **Tests totales**: 253 (↑22 desde 231)
- **Cobertura**: 77% (↑1% desde 76%)
- **Líneas de código**: +420 en nuevos módulos

### 📚 Documentación
- ✅ **COMPLIANCE_REPORT.md**: Reporte completo de cumplimiento con `descripcion.md`
  - 100% cumplimiento confirmado
  - 11 mejoras adicionales documentadas
  - Estado: PRODUCCIÓN READY
- ✅ **Sección "Documentación Adicional"** agregada a README
- ✅ **Documentación consolidada**: Eliminados 4 archivos redundantes
- ✅ **Enlaces cruzados**: Referencias entre documentos principales

### 🔧 Arreglado
- 🐛 Badges de README actualizados con estadísticas correctas (253 tests, 77% coverage)

---

## [5.5.0] - 2025-11-05

### ✨ Agregado - Preguntas de Desarrollo

#### Nuevo Tipo de Pregunta: Desarrollo
- ✅ **Tipo `desarrollo`** agregado a modelo `Pregunta`
- ✅ **Tres tamaños configurables**: `pequeno` (4-6 líneas), `mediano` (8-10 líneas), `grande` (14-16 líneas)
- ✅ **Renderizado visual**: Cajas rectangulares en blanco para que el alumno escriba
- ✅ **Adaptación a layouts**: Se ajusta a default, compact-2col, compact-3col y compact-4col
- ✅ **Optimización de impresión**: Tamaños reducidos automáticamente para ahorrar papel

#### Soporte en Parsers
- ✅ **Parser GIFT**: Formato `{desarrollo}`, `{desarrollo:pequeno}`, `{desarrollo:mediano}`, `{desarrollo:grande}`
- ✅ **Parser Moodle XML**: Mapeo automático de tipo `essay` a `desarrollo`
- ✅ **Detección de tamaño**: Mapeo desde `responseformat` en XML (noinline→pequeno, plain→mediano, editor→grande)

#### Estilos CSS
- ✅ **Clase `.desarrollo-box`** con variantes por tamaño
- ✅ **Estilos de pantalla**: Fondo gris claro, bordes definidos
- ✅ **Estilos de impresión**: Fondo blanco, padding reducido, bordes conservados
- ✅ **Adaptación a layouts**: Reglas específicas para layouts compactos

#### Banco de Preguntas y Ejemplos
- ✅ **Banco `desarrollo.gift`**: 10 preguntas de ejemplo con diferentes tamaños
- ✅ **Examen de verificación**: `examen_layouts_verificacion.yaml` con 7 secciones probando todos los layouts
- ✅ **Documentación completa**: Sección en README.md con ejemplos y uso

### 🔧 Arreglado

#### CSS de Layouts
- 🐛 **Posicionamiento de opciones**: Reglas `grid-column` y `grid-row` limitadas solo a layout default
- 🐛 **Layouts compactos**: Ahora muestran correctamente opciones en columnas debajo del enunciado
- 🐛 **Herencia no deseada**: Eliminada interferencia entre reglas CSS de diferentes layouts

---

## [5.4.0] - 2025-11-04

### ✨ Agregado

#### Variables Personalizadas Mejoradas
- ✅ **Evaluación automática** de variables personalizadas con f-strings
- ✅ **Paso a plantillas**: Variables ahora disponibles en `base_examen.html.j2` y `clave_profesor.html.j2`
- ✅ **Contexto enriquecido**: Variables automáticas de fecha (`fecha_actual`, `anio_actual`, etc.)
- ✅ **Composición de variables**: Referencias entre variables personalizadas
- ✅ **Interpolación flexible**: Acceso a todos los campos de `DefinicionExamen`

#### Configuraciones de Examen de Prueba
- ✅ **5 configuraciones completas** en `examenes_prueba/`:
  - `parcial1_basico.yaml` - Layout compact-2col y compact-3col
  - `parcial2_codigo.yaml` - Análisis de código con layout default
  - `final_completo.yaml` - 3 secciones con layouts mixtos
  - `recuperatorio_mixto.yaml` - Todas las configuraciones combinadas
  - `quiz_rapido.yaml` - Evaluación rápida con compact-4col
- ✅ **Casos de uso reales** para validación de funcionalidad
- ✅ **Diferentes layouts** y configuraciones por archivo

### 🎨 Mejorado

#### CSS de Impresión para Bloques de Código
- 🖨️ **Optimización de espacio**: Line-height reducido (1.4 → 1.3)
- 🖨️ **Mayor legibilidad**: Font-size ajustado (0.9em → 0.8em)
- 🖨️ **Mejor contraste**: Fondo gris suave (#f9f9f9) con borde oscuro
- 🖨️ **Word-wrap mejorado**: `white-space: pre-wrap` y `word-wrap: break-word`
- 🖨️ **Márgenes compactos**: Padding reducido (0.8em → 0.4em)
- 🖨️ **Fuente monoespaciada**: 'Courier New', 'Courier' para código
- 🖨️ **Reducción de párrafos**: Márgenes de párrafo minimizados (0.2em)

#### Mensajes de Logging
- 📊 **Más informativos**: Nombres de archivo en logs de generación
- 📊 **Formato mejorado**: `✓ Examen HTML generado: examen_tema_01.html (tema 1)`
- 📊 **Consistencia**: Uso de símbolos ✓ para operaciones exitosas
- 📊 **Información contextual**: Número de tema incluido en mensajes

### 🔧 Arreglado
- 🐛 Variables personalizadas no se pasaban a templates HTML/PDF
- 🐛 CSS de código en impresión era demasiado espacioso

---

## [5.3.0] - 2025-11-04

### 🎨 Agregado - Layouts de Secciones

#### Sistema de Layouts Múltiples
- ✨ **4 layouts optimizados** para diferentes densidades de contenido:
  
  **Layout `default` (Análisis de Código):**
  - Enunciado: 2/3 ancho, Opciones: 1/3 columna derecha
  - 3-5 preguntas por página
  - Ideal para código extenso y análisis
  
  **Layout `compact-2col` (Dos Columnas):**
  - Enunciado arriba, opciones en 2 columnas abajo
  - 6-10 preguntas por página
  - Ahorro: 30-40% papel
  - Ideal para preguntas teóricas
  
  **Layout `compact-3col` (Tres Columnas):**
  - Enunciado arriba, opciones en 3 columnas abajo
  - 12-20 preguntas por página
  - Ahorro: 50-60% papel
  - Ideal para respuestas cortas
  
  **Layout `compact-4col` (Cuatro Columnas - Máxima Densidad):**
  - Enunciado arriba, opciones en 4 columnas abajo
  - 20-30 preguntas por página
  - Ahorro: 60-70% papel
  - Ideal para Verdadero/Falso

- 🎨 **Layouts mezclables** por sección en el mismo examen
- 📐 **Campo `layout`** en `SeccionExamen` con validación Pydantic
- 🎨 **CSS Grid** para layouts flexibles y responsive
- 📊 **Comparativa visual** y mejores prácticas documentadas

#### Optimización para Impresión
- 🖨️ **Estilos específicos @media print** para layouts compactos:
  - Padding reducido: 1em → 0.3em
  - Margins menores: 1.5em → 0.5em
  - Bordes más delgados: 1px → 0.5px
  - Checkbox más pequeños: 15px → 10px
  - Line-height reducido: 1.6 → 1.2
  - Font-size ajustado: 1em → 0.85em

- 📄 **Page breaks inteligentes** para mantener preguntas completas
- 💾 **Ahorro de tinta** con bordes simplificados
- 📏 **Márgenes optimizados** por layout

---

## [5.2.0] - 2025-11-03

### ✨ Agregado - Asistente Interactivo (Wizard)

#### Funcionalidad del Wizard
- 🧙 **Asistente completo** para crear/editar configuraciones YAML
- 📝 **Modo creación**: Crea nuevas configuraciones desde cero
- ✏️ **Modo edición**: Modifica configuraciones existentes
- 🎨 **Interfaz Rich**: Experiencia visual mejorada con colores y tablas
- ✅ **Validación en tiempo real**: Verifica datos mientras se ingresan
- 📊 **Vista previa**: Resumen completo antes de guardar

#### Flujo del Wizard
1. **Información Básica**
   - Nombre del examen, institución, materia
   - Fecha y duración
   - Instrucciones generales

2. **Configuración de Examen**
   - Mezclar preguntas/opciones
   - Generar clave de profesor
   - Incluir metadata de debug

3. **Secciones del Examen**
   - Agregar/editar secciones
   - Configurar nombre, instrucciones, layout
   - Múltiples secciones soportadas

4. **Pools de Preguntas**
   - Configurar filtros por categoría
   - Tipos de preguntas
   - Etiquetas (tags)
   - Cantidad y puntaje

5. **Variables Personalizadas** (opcional)
   - Definir variables custom
   - Usar f-strings
   - Referencias entre variables

#### Uso
```bash
# Crear nueva configuración
generador-examenes --wizard

# Editar configuración existente
generador-examenes --wizard mi_examen.yaml
```

---

## [5.1.0] - 2025-11-02

### ✨ Agregado - Variables Personalizadas

#### Sistema de Variables
- 🎨 **Variables personalizadas** en configuración YAML
- 🔄 **F-strings**: Interpolación con formato Python `{variable}`
- 📚 **Contexto automático**: Acceso a campos de `DefinicionExamen`
- 🔗 **Composición**: Variables pueden referenciar otras variables
- 📅 **Variables de fecha**: `fecha_actual`, `anio_actual`, `mes_actual`, `dia_actual`

#### Variables Disponibles en Contexto
```python
{
    'nombre_examen': str,
    'institucion': str,
    'materia': str,
    'fecha': str,
    'duracion_minutos': int,
    'idioma': str,
    'fecha_actual': str,
    'anio_actual': int,
    'mes_actual': int,
    'dia_actual': int
}
```

#### Ejemplos de Uso
```yaml
variables_personalizadas:
  profesor: "Dr. García"
  titulo_completo: "{nombre_examen} de {materia}"
  periodo: "Segundo Cuatrimestre {anio_actual}"
  pie_pagina: "{materia} - {profesor} - {periodo}"
```

#### Método en DefinicionExamen
- ✅ `evaluar_variables_personalizadas()`: Evalúa todas las variables
- ✅ **Manejo de errores**: Mantiene valor original si falla evaluación
- ✅ **Logging**: Advertencias para variables que no se pueden evaluar

---

## [5.0.0] - 2025-11-01

### 🎉 Versión Mayor - Refactorización Completa

#### Arquitectura de Plugins
- ✨ **BaseParser ABC**: Clase base para parsers de entrada
- ✨ **BaseRenderer ABC**: Clase base para renderers de salida
- ✨ **Registro automático**: Parsers y renderers se registran automáticamente
- ✨ **Extensible**: Fácil agregar nuevos formatos

#### Validación con Pydantic
- ✅ **Modelos completos**: `Pregunta`, `Opcion`, `PoolConfig`, `SeccionExamen`, `DefinicionExamen`
- ✅ **Validación automática**: Type checking y constraints
- ✅ **Mensajes de error claros**: Detalla problemas de validación
- ✅ **Métodos `__str__` y `__repr__`**: Logging informativo

#### Sistema de Categorías
- 🗂️ **Categorías anidadas**: Organización jerárquica tipo Moodle
- 🔍 **Wildcards**: `*` (un nivel) y `**` (múltiples niveles)
- 🎯 **Filtrado flexible**: Por categoría exacta o subcategorías
- 📊 **Normalización**: Case-insensitive, manejo de separadores

#### Procesamiento de Markdown
- 📝 **Formato `[markdown]`**: Detección automática en GIFT
- 🎨 **Pygments**: Syntax highlighting para código
- 💻 **Múltiples lenguajes**: Python, Java, C++, JavaScript, etc.
- 🔧 **Configuración**: Estilo, numeración de líneas

#### Sistema de Logging
- 📊 **Niveles configurables**: DEBUG, INFO, WARNING, ERROR
- 🐛 **Modo debug**: `--debug` para troubleshooting
- 📝 **Contexto rico**: Módulo, función, mensaje
- ✅ **Logs estructurados**: Fácil parsing y análisis

#### CLI Mejorado
- 🖥️ **argparse**: Interfaz de línea de comandos robusta
- 📚 **Help detallado**: Descripción de cada argumento
- ✅ **Validación de entrada**: Verifica archivos y directorios
- 🎯 **Modo validación**: `--validate` sin generar archivos

#### Internacionalización
- 🌍 **i18n completo**: Español (es) e Inglés (en)
- 📁 **Archivos JSON**: Fácil agregar nuevos idiomas
- 🎨 **Templates**: Uso de variables de idioma en Jinja2
- 🔧 **Extensible**: Sistema simple para agregar traducciones

---

## [4.0.0] - 2025-10-28

### 🎨 Agregado - Templates Jinja2

#### Sistema de Plantillas
- ✨ **Jinja2**: Motor de plantillas flexible
- 📁 **Directorio `templates/`**: Plantillas separadas del código
- 🎨 **Personalizable**: Modifica apariencia sin tocar Python
- 📄 **Múltiples plantillas**: `base_examen.html.j2`, `clave_profesor.html.j2`

#### CSS Optimizado
- 🎨 **Estilos modernos**: CSS Grid y Flexbox
- 📱 **Responsive**: Se adapta a diferentes tamaños
- 🖨️ **Print-friendly**: Estilos específicos para impresión
- 🎨 **Syntax highlighting**: Colores para código

---

## [3.0.0] - 2025-10-20

### ✨ Agregado - Generación PDF

#### WeasyPrint
- 📄 **PDF desde HTML**: Conversión de calidad
- 🎨 **CSS aplicado**: Mantiene estilos visuales
- 📏 **Page breaks**: Inteligentes para preguntas
- 🖨️ **Print-ready**: Listo para imprimir

---

## [2.0.0] - 2025-10-15

### ✨ Agregado - Parser Moodle XML

#### Soporte XML
- 📦 **Parser completo**: Lee archivos XML de Moodle
- 🏷️ **Extracción de tags**: Lee etiquetas de preguntas
- 📁 **Categorías**: Extrae y respeta jerarquía
- 🔧 **Robusto**: Manejo de errores y validación

---

## [1.0.0] - 2025-10-01

### 🎉 Versión Inicial

#### Funcionalidad Básica
- ✅ **Parser GIFT**: Lee archivos GIFT
- ✅ **Generación HTML**: Crea exámenes en HTML
- ✅ **Mezcla aleatoria**: Preguntas y opciones
- ✅ **Múltiples temas**: Genera N versiones
- ✅ **Clave de respuestas**: Para profesores
- ✅ **CLI básico**: Interfaz de línea de comandos

---

## Formato de Versionado

El proyecto sigue **Semantic Versioning** (SemVer):

- **MAJOR** (X.0.0): Cambios incompatibles en la API
- **MINOR** (0.X.0): Nuevas funcionalidades compatibles
- **PATCH** (0.0.X): Correcciones de bugs

### Tipos de Cambios

- **✨ Agregado**: Nuevas funcionalidades
- **🔧 Arreglado**: Correcciones de bugs
- **🎨 Mejorado**: Mejoras a funcionalidad existente
- **🗑️ Deprecado**: Funcionalidad que se eliminará
- **🚫 Eliminado**: Funcionalidad eliminada
- **🔒 Seguridad**: Correcciones de seguridad

---

## Próximas Versiones (Roadmap)

### [5.8.0] - Planificado
- 🔄 **Importar desde Banco**: Wizard para importar preguntas
- 📊 **Estadísticas**: Análisis de dificultad y uso
- 🎨 **Temas visuales**: Múltiples estilos CSS
- 📋 **Plantillas de configuración**: Templates predefinidos de YAML

### [6.0.0] - Futuro
- 🌐 **API REST**: Servicio web para generación
- 📱 **Interfaz Web**: UI web completa
- 🔐 **Autenticación**: Sistema de usuarios
- 💾 **Base de datos**: Storage persistente

---

**Para más detalles sobre cada versión, consulta los commits del repositorio.**
