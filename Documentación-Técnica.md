# Documentación técnica — Generador de horarios escolares

Este documento describe la arquitectura interna de `Horario_v1.11.html` para
quien tenga que leer, mantener o extender el código. No es una guía de uso
(para eso está la Guía de Usuario del wiki); aquí se asume que quien lee sabe
JavaScript y va a tocar el archivo.

La fuente más detallada y "cronológica" del proyecto es
`refactor-guardia-grupo-fantasma-AVANCE.md`, un diario de desarrollo con
todas las decisiones de diseño, discusiones con el usuario y bugs
encontrados a lo largo de la vida del proyecto. Este documento es un resumen
organizado por tema, pensado para orientarse rápido; para el detalle
completo de una decisión concreta, ese archivo es la referencia.

## 1. Qué es y cómo está construido

Es una aplicación de una sola página HTML (`Horario_v1.11.html`), sin
backend, sin build step y sin dependencias instaladas: se abre directamente
en el navegador. Las únicas dependencias externas son dos librerías cargadas
por CDN (`xlsx.full.min.js` y `xlsx-js-style`) para leer/escribir ficheros
Excel. Todo lo demás — HTML, CSS y la lógica del generador — vive en ese
único archivo.

El generador de horarios es computacionalmente intensivo (miles de
iteraciones de un algoritmo de recocido simulado), así que usa **Web
Workers** para paralelizar la Fase 2 en varios hilos sin bloquear la
interfaz. Esto crea un problema estructural: el código que genera y refina
horarios tiene que poder ejecutarse tanto en el hilo principal (página)
como dentro de un Worker, y ambos contextos no comparten memoria ni pueden
`import`/`require` el uno del otro directamente en un archivo único servido
como `file://`.

### El patrón `sharedCore`

La solución adoptada (ver AVANCE.md, "Decimosexta anotación", que fue un
refactor grande dedicado enteramente a esto) es un bloque:

```html
<script type="text/plain" id="sharedCore">
  // ~24 funciones puras: resolver(), calcularCalidad(), contarConflictos(),
  // swapValido(), aplicarSwap(), moverAHuecoValido(), tresOptMejor(),
  // propagarConflictos(), diasDisponibles(), opcionesInicio(), etc.
</script>
```

Al llevar `type="text/plain"`, el navegador **no ejecuta** este bloque como
script — es simplemente texto disponible vía `document.getElementById(...).textContent`.
Se usa de dos formas:

1. **Script principal**: el `<script>` de la página (justo después de
   `sharedCore` en el HTML) hace `eval()` de ese texto al arrancar. Gracias
   al modo no estricto ("sloppy mode"), las funciones evaluadas quedan
   disponibles en el mismo ámbito global que el resto del script principal,
   como si se hubieran escrito ahí directamente.
2. **Workers**: `workerSourceF1` y `workerSourceF2` son también bloques
   `type="text/plain"` con el código específico de cada worker (la
   orquestación de Fase 1 sistemática y de Fase 2 respectivamente). Cuando
   el script principal construye el `Blob` para lanzar cada Worker,
   **antepone el texto de `sharedCore`** al texto del worker antes de
   crear el Blob — así que cada worker recibe, en su propio hilo aislado,
   una copia idéntica de esas ~24 funciones seguida de su propia lógica.

El efecto práctico: si hay que corregir un bug en, por ejemplo,
`calcularCalidad()` o `swapValido()`, **se edita una sola vez**, dentro de
`sharedCore`, y el cambio se propaga automáticamente al script principal y a
ambos workers la próxima vez que se recarga la página (no hay caché de
Blobs entre sesiones). Antes de este refactor, esas mismas funciones estaban
triplicadas a mano y era fácil arreglar un bug en una copia y olvidar las
otras dos — de hecho, así se originaron varios de los bugs históricos que se
describen más abajo.

**Qué va en `sharedCore` y qué no**: el criterio es "cualquier función que
tanto el hilo principal como al menos un worker necesiten ejecutar de forma
idéntica". Cosas que solo tienen sentido en la página (manipulación del DOM,
`renderVista()`, exportación a XLSX, los `onclick` de los botones) se quedan
fuera, en el `<script>` principal. La única excepción notable y documentada
es el bucle central de Fase 2 (`refinarSolucion()` en el script principal
vs. `ejecutarSemillaWorkerCore()` en `workerSourceF2`): **permanece
duplicado a propósito** — ver la sección de limitaciones conocidas más
abajo.

### Los 4 bloques `<script>` del archivo

| Bloque | Tipo | Contenido |
|---|---|---|
| `sharedCore` | `text/plain` | Funciones puras compartidas (motor de generación y validación) |
| Script principal (sin id) | ejecutable | UI, `estado`, render, exportación, orquestación de Fase 1/2/3 en el hilo principal |
| `workerSourceF1` | `text/plain` | Cuerpo del Worker de Fase 1 sistemática (exploración cartesiana de combinaciones de día de inicio) |
| `workerSourceF2` | `text/plain` | Cuerpo del Worker de Fase 2 (una semilla de recocido simulado por worker) |

Al editar el archivo, `node --check` (o un `new Function(...)` sobre el
texto extraído) sobre estos 4 bloques es la comprobación de sintaxis mínima
que se hace tras cada cambio, antes de correr ningún harness.

## 2. Modelo de datos: `estado`

Todo el estado de la aplicación vive en un único objeto global `estado`,
persistido/restaurado vía exportación a `.xlsx` (ver sección 6). Los campos
principales:

- `estado.gruposNombres`: array de nombres de grupo (p. ej. `["1A","1B",...]`).
- `estado.curriculo`: `{ [grupo]: [ {id, tipo:'simple'|'desdoble', nombre, horas, altoEsfuerzo, ...} ] }` — qué asignaturas y cuántas horas semanales tiene cada grupo.
- `estado.asignaciones`: `{ "grupo|curriculoId": profesorId }` (o array de profesores en un desdoble) — qué profesor da cada asignatura de cada grupo.
- `estado.profesores`: array de `{id, nombre, diasN, diaInicio, diaInicioLibre, grupoDiaInicio, preferencia, guardias, guardiasRecreo, esTutor, cargoDirectivo, lectivasCargoDirectivo, esDirector, diaLibreDireccion, maxLectivasDia, ...}`.
- `estado.reuniones`: array de `{id, nombre, dia, franja, profIds, diaAsignado, franjaAsignada}` — ver sección 4.4, es más sutil de lo que parece.
- `estado.apoyos`, `estado.horasSinDocencia`: intenciones de asignación que no llegan a ocupar (apoyos sí; horas sin docencia no) una celda física antes de generar, pero sí después.
- `estado.celdasExcluidas`, `estado.celdasBloqueadas`: restricciones manuales por celda (grupo, día, franja).
- `estado.franjasGlobales`: franjas bloqueadas para todos los grupos (recreo, actividades comunes...).
- `estado.franjasDesfavorables`: `{ "dia|franja": true }` — franjas marcadas como poco propicias para asignaturas de alto/bajo esfuerzo académico.
- `estado.duracionesFranja`: `null` (horario uniforme) o array de minutos por franja (horario no uniforme).
- `estado.mecanismosF2`: qué mecanismos de Fase 2 están activos.

Una vez generado un horario, el resultado vive en dos estructuras paralelas:

- `grupoSched[grupo][dia][franja]`: qué hay en cada celda de cada grupo (objeto de clase, o `null`/`'RECREO'`/exclusión).
- `profSched[profId][dia][franja]`: qué hace cada profesor en cada celda — puede llevar el string `'CLASE'`, `'REUNION'`, etc. **`profSched` no distingue el origen de una marca `'CLASE'`**: una clase real y una guardia dejan exactamente la misma marca (ver sección 3.2, es la base del refactor de guardias). Esto es lo que permite que funciones como `profesorViolaPosicionEnCelda()` o el panel de Fase 3 traten guardias y clases de forma idéntica sin ningún caso especial.

`_todosResultados[idx]` es el array de resultados generados en una tanda:
cada entrada es `{resultado:{grupoSched, profSched, diasInicioAsignados}, conflictos, calidad, calidadItems, reunColocadas, reunSinColocar, nivelRelajacion}`. Importante para quien edite Fase 3: `resultado` se pasa **por referencia** a `horarioResult` cuando se carga un resultado en pantalla (`cargarResultado()`), así que mutar `grupoSched`/`profSched` en sitio se refleja solo en `_todosResultados`. Pero `reunColocadas`/`reunSinColocar` son *copias* planas (snapshots) tomadas en el momento de generar — ver la trampa descrita en la sección 4.4.

## 3. El pipeline de generación: Fase 1 → Fase 2 → Fase 3

### 3.1 Fase 1 — construcción inicial (`resolver()`)

`resolver()` (en `sharedCore`) construye un horario desde cero con una
heurística voraz aleatorizada: recorre las "tareas" pendientes (una por
sesión de cada asignatura de cada grupo) en orden aleatorio y, para cada
una, elige el hueco de menor coste (`costeTarea()`) entre los válidos,
aplicando penalizaciones blandas (preferencia de posición del profesor,
franjas desfavorables, adyacencia de alto esfuerzo académico...) como
desempate, nunca como bloqueo duro.

Las restricciones "duras" (disponibilidad del profesor, exclusiones,
bloqueos, no-repetición de asignatura el mismo día) se relajan en 4 niveles
sucesivos si un primer intento no encuentra sitio para todo (`nivelRelajacion`
0 a 3b) — cada nivel afloja una restricción distinta, nunca todas a la vez,
y el nivel usado queda registrado en el resultado para que el usuario sepa
si tuvo que relajarse algo.

`resolver()` se invoca muchas veces (random restarts) desde
`generarHorarios()`/`generarHorariosConWorkers()`, y además hay una **fase
sistemática** que explora exhaustivamente (producto cartesiano) todas las
combinaciones posibles de día de inicio de los profesores con jornada
parcial y día libre (`diaInicioLibre`), en vez de dejarlo solo al azar —
esto corre repartido entre workers vía `workerSourceF1` cuando hay más de
un hilo disponible.

Profesores enlazados en un mismo `grupoDiaInicio` (ver sección 4.3) cuentan
como **una sola dimensión** de ese producto cartesiano, no una por profesor
— si no fuera así, la exploración sistemática probaría combinaciones donde
dos profesoras "enlazadas" empiezan en días distintos, que es justo lo que
no se quiere.

### 3.2 Fase 2 — refinamiento (recocido simulado)

Tras Fase 1, cada semilla (resultado inicial) se refina con un bucle de tipo
*simulated annealing*: en cada ciclo se elige al azar uno de los mecanismos
activos, se prueba un cambio, y se acepta o rechaza según el criterio
habitual de SA (siempre si mejora, con una probabilidad decreciente si
empeora, gobernada por una temperatura que baja con reinicios adaptativos).
Los pesos de selección de cada mecanismo se reparten con un esquema
"water-filling" que favorece a los mecanismos que últimamente están teniendo
más éxito arreglando violaciones.

Existen **9-10 mecanismos** (el número exacto ha ido creciendo; comprobar
`_PESO_BASE_F2` en el código vivo para el recuento actual en vez de confiar
en un número fijo aquí — este es precisamente el tipo de comentario que se
ha desactualizado varias veces en el pasado, ver sección 5):

- `mutacionDiaInicio` — cambia el día de inicio de un profesor (o de un
  *grupo* de profesores enlazados, ver sección 4.3) con jornada parcial rotativa.
- `tresOpt` / `tresOptPreferencia` — rotación de 3 celdas dentro de un grupo.
- `swapHuecos` — intercambio simple entre dos celdas del mismo grupo.
- `swapInterGrupo` (rediseñado, ver sección 5) — en realidad **mueve** una
  clase a un hueco libre, no intercambia contenido de currículos entre grupos.
- `swapCoordinado`, `swapRepeticiones`, `swapPreferencia` — variantes
  orientadas a resolver, respectivamente, coordinación entre profesores,
  repeticiones de asignatura el mismo día, y preferencia de posición horaria.
- `swapEstandar` — respaldo incondicional, sin sorteo propio en el reparto
  de pesos (por eso el recuento de "mecanismos con sorteo" y el recuento
  "total" no coinciden — confirmar cuál es cuál si se toca este número).
- `swapTopeDiario` — corrige el exceso de lectivas de un profesor en un día
  concreto respecto a su `maxLectivasDia`.
- `swapEsfuerzoAcademico` — evita/corrige asignaturas de alto esfuerzo
  académico en franjas desfavorables o consecutivas entre sí, y aprovecha
  huecos desfavorables con asignaturas de bajo esfuerzo (bonus).

**Duplicación deliberada del bucle principal**: `refinarSolucion()` (script
principal, usado cuando solo hay 1 semilla y por tanto no hace falta
paralelizar) y `ejecutarSemillaWorkerCore()` (dentro de `workerSourceF2`,
una copia por worker cuando hay varias semillas) contienen, cada uno, una
copia casi idéntica de este bucle de ~1800 líneas con los 9-10 mecanismos.
**No están unificadas vía `sharedCore`** — a diferencia de casi todo lo
demás — porque el hilo principal necesita ceder el control al bucle de
eventos del navegador en lotes (para no congelar la UI), mientras que el
worker no lo necesita (corre aislado). Esto es una decisión consciente y
documentada, no un descuido: cualquier cambio a un mecanismo de Fase 2 hay
que aplicarlo **dos veces**, con cuidado de que ambas copias queden
idénticas salvo el nombre de la variable de estadísticas
(`_f2StatsPorTipo` en el script principal vs. `_f2StatsPorTipoLocal` en el
worker). Ver sección 7 para cómo se ha mitigado el riesgo de que diverjan.

**`estadoSnapshot`**: como los workers no pueden acceder al `estado` de la
página (solo reciben lo que se les pasa por `postMessage`), existe una
función que construye una copia reducida de `estado` con solo los campos
que el motor de Fase 2 necesita leer. **Este snapshot ha sido, históricamente,
la causa de un bug grave** (ver sección 5, "Infinity conflictos"): cada vez
que se añade un campo nuevo a `estado` que el motor de Fase 2 llega a leer,
hay que acordarse de añadirlo también aquí. Existe un harness de regresión
estructural (`harness_worker_snapshot_completo.js`) que compara
automáticamente el conjunto de `estado.X` leídos por el código de Fase 2
contra el conjunto de campos copiados al snapshot — correrlo tras cualquier
cambio que añada un campo nuevo a `estado`.

### 3.3 Fase 3 — ajuste fino manual (post-generación)

Añadida después de que Fase 1/2 llevaran ya bastante rodaje, permite marcar
celdas concretas de un horario ya generado (una clase, una guardia o una
reunión que "no acaba de cuadrar") y pedir alternativas, sin regenerar nada
ni tocar el resto del horario.

Arquitectura común a las tres variantes (grupo/guardias, y reuniones con un
mecanismo algo distinto):

1. **Marcar**: se guarda la celda marcada en un mapa global
   (`_fase3Marcadas` para clases/guardias, indexado por `"grupo|d|f"`;
   `_fase3MarcadasReun` para reuniones, indexado por id de reunión — una
   reunión no tiene una celda de `grupoSched` fija a la que asociarse).
2. **Buscar alternativas**: `buscarAlternativasCelda()` (clases/guardias) o
   `buscarAlternativasReunion()` (reuniones), ambas en `sharedCore`, con el
   mismo patrón interno: por cada candidato posible, **aplicar → medir
   (`contarConflictos()`+`calcularCalidad()`) → deshacer**. Son funciones
   puras: al terminar, el horario recibido queda exactamente como estaba.
   Los resultados se ordenan por conflictos y luego por calidad, y se
   devuelven **todos**, incluidos los que empeoran algo — el criterio
   explícito del usuario fue que en este ajuste manual el coordinador quiere
   ver el abanico completo y decidir, no que el sistema filtre por él.
3. **Respaldo 3-opt** (solo clases/guardias): si el swap/movimiento directo
   no encuentra ningún candidato, `buscarAlternativas3OptCelda()` reutiliza
   `tresOptMejor()`/`aplicarTresOpt()` (el mismo primitivo del mecanismo de
   Fase 2) para probar rotaciones de 3 celdas.
4. **Destino manual**: además de elegir de la lista, se puede proponer un
   destino cualquiera; se valida con las mismas funciones
   (`swapValido()`/`moverAHuecoValido()` para clases/guardias; "¿todos los
   asistentes libres ahí?" para reuniones) y solo se aplica si es válido —
   nunca se fuerza un destino inválido, ni con aviso.
5. **Aplicar**: ejecuta de verdad el cambio elegido, recalcula
   conflictos/calidad sobre el resultado cargado, descarta las alternativas
   ya calculadas para *cualquier otra* celda marcada (pueden haber quedado
   obsoletas por el cambio) y refresca la vista.

**Filtro de "alternativas idénticas"**: una alternativa que intercambia una
celda con otra hora de la *misma* asignatura y *mismo* profesor no cambia
nada observable del horario, aunque técnicamente sea un candidato válido con
delta 0. `_firmaClaseFase3()` identifica una clase por
`asignatura::profesorId` y se usa para descartar estos no-ops antes incluso
de probarlos, tanto en el swap simple como en el 3-opt.

**Alcance limitado al mismo grupo**: `buscarAlternativasCelda()` nunca cruza
el límite de un grupo — es una restricción deliberada y permanente, no una
limitación pendiente de arreglar. `swapValido()`/`moverAHuecoValido()`
fuerzan un único parámetro de grupo en toda la base de código, precisamente
porque un mecanismo anterior que sí cruzaba grupos (`swapInterGrupo`,
versión original) corrompió currículos reales al intercambiar celdas entre
grupos que no compartían esa asignatura (ver sección 5).

**Fase 3 para reuniones — alcance limitado a indeterminadas**: solo aplica a
reuniones con `dia===-1` (colocadas por el motor). Las reuniones de día fijo
(`dia>=0`) son configuración explícita del coordinador y quedan fuera del
ajuste fino, por el mismo motivo por el que una celda fijada manualmente
(fijación) queda fuera del alcance de Fase 3 para clases: no tiene sentido
"sugerir alternativas" a algo que el usuario ya decidió a mano.

## 4. Piezas de diseño que no son obvias leyendo el código superficialmente

### 4.1 Guardias como "grupo fantasma" (`GRUPO_GUARDIAS`)

Las guardias no tienen un subsistema propio de colocación/reparación: se
modelan como un grupo más, `GRUPO_GUARDIAS`, con su propia entrada en
`grupoSched` y en `profSched`, marcada `'CLASE'` igual que cualquier
asignatura real. Esto es el resultado de un refactor grande (el primero del
proyecto, ver AVANCE.md desde el principio) que eliminó una clase entera de
bugs de sincronización entre el conteo de conflictos "en vivo" durante la
búsqueda y el conteo final, causados por tener mecanismos de reparación de
guardias separados del resto del motor. Cualquier función que ya sepa tratar
"un grupo con su `grupoSched`/`profSched`" (Fase 2, Fase 3, cálculo de
calidad, exportación...) trata las guardias automáticamente sin ningún caso
especial — confirmado repetidamente, cada vez que se añade una función
nueva, leyendo si necesita un `if` específico para `GRUPO_GUARDIAS` (casi
nunca lo necesita).

### 4.2 Presupuesto de horas (`presupuestoHorasProf()`)

Calcula, para cada profesor, sus horas lectivas/complementarias/de libre
disposición según la normativa de referencia usada en el diseño original
(18+8h jornada completa como base, hasta 21 lectivas con ajuste de
complementarias en el caso excepcional, 10+4h para jornada parcial),
ajustado por:

- `p.esTutor` (+`TUTOR_LECTIVAS` horas lectivas de tutoría).
- `p.cargoDirectivo` + `p.lectivasCargoDirectivo`: sustituye el rango
  general por un número FIJO de lectivas (sin margen), las complementarias
  se quedan en el estándar.
- `estado.horasSinDocencia`: partidas genéricas (coordinaciones y similares)
  que no ocupan celda del horario pero sí cuentan en el presupuesto.
- `estado.apoyos`, guardias y reuniones también alimentan el cómputo.
- `p.maxLectivasDia`: tope diario de periodos lectivos (vigilado solo por
  arriba, nunca por abajo — un día con pocas lectivas puede deberse
  legítimamente a horas sin docencia ya reconocidas).
- `p.esDirector` + `p.diaLibreDireccion`: si está marcado, ese día queda
  excluido de la disponibilidad del profesor en el único punto de verdad
  (`diasDisponibles()`/`diasDispFromMap()`), así que la exclusión se
  propaga sola a todo el motor sin tocar guardias, reuniones ni mecanismos
  de Fase 2 explícitamente.

### 4.3 Sincronización de día de inicio entre profesores enlazados

Un profesor con `diaInicioLibre=true` tiene una jornada parcial cuyo día de
inicio dentro de la semana no está fijado — el motor lo explora como una
variable más (aleatoriamente en Fase 1, sistemáticamente en la fase
cartesiana, y como mutación en Fase 2). Cuando dos o más profesores deben
compartir siempre el mismo día de inicio (p. ej. por coordinación entre
ellos), se enlazan poniendo el mismo texto libre en `p.grupoDiaInicio` —
un grupo con nombre, no un enlace por pares, para soportar 2 o más miembros
sin rediseñar nada si se añade un tercero.

Piezas clave:

- `agruparProfesLibresPorDiaInicio(profesores)`: agrupa los profesores de
  día libre según `grupoDiaInicio` (los que no tienen texto quedan cada uno
  en su propio grupo de 1).
- `opcionesInicioGrupo(miembros)`: intersección de las opciones de inicio
  válidas de cada miembro (`opcionesInicio(diasN)` de cada uno) — los
  miembros pueden tener `diasN` distinto, y aun así compartir día de inicio,
  siempre que ese día esté dentro del rango de ambos. En la práctica, con
  los rangos válidos de `diasN` (1-4) y el hecho de que `opcionesInicio()`
  siempre incluye el día 0, la intersección nunca es vacía — el código de
  "grupo sin ningún día compatible" es defensivo, para el futuro, no
  alcanzable hoy con datos reales (confirmado con harness).
- Cada punto que antes trataba "un profesor de día libre" como la unidad
  de sorteo/mutación (sorteo inicial en `resolver()`, producto cartesiano
  de la fase sistemática, contrato `postMessage` de los workers de Fase 1,
  mecanismo `mutacionDiaInicio` de Fase 2 en ambas copias) se cambió para
  tratar **el grupo entero** como esa unidad: todos los miembros reciben
  siempre el mismo día de inicio sorteado/mutado a la vez.

**Cuidado con reuniones al mutar el día de inicio**: una reunión no ocupa
ninguna celda de `grupoSched`, así que el coste de `mutacionDiaInicio`
(basado en contar clases que quedan fuera del nuevo rango de días) no la
veía — un bug real, corregido añadiendo a `contarConflictos()` un chequeo
específico que recorre `estado.reuniones` y penaliza cualquier asistente
cuyo día de reunión ya no esté dentro de su disponibilidad vigente. Ver
sección 5.

### 4.4 Reuniones: doble almacenamiento de la colocación (¡importante!)

Este es el detalle más fácil de pasar por alto si se toca código de
reuniones sin haberlo leído antes.

Una reunión indeterminada (`dia===-1`) se coloca una vez por cada resultado
generado, en Fase 1. El resultado de esa colocación se guarda en **dos
sitios distintos**:

1. `estado.reuniones[].diaAsignado`/`franjaAsignada` — el estado "vivo" que
   lee la UI mientras se navega un resultado concreto.
2. `_todosResultados[idx].reunColocadas`/`reunSinColocar` — un snapshot
   plano de la colocación de *ese* resultado en particular, guardado junto
   al resto de datos del resultado.

`cargarResultado(idx)` **resincroniza (2) → (1)** cada vez que se cambia de
resultado en la tabla — es lo correcto en el caso normal (cada resultado
puede haber colocado las reuniones en sitios distintos). Pero significa que
si se muta `diaAsignado` directamente y luego se llama a `cargarResultado()`
sin haber actualizado también el snapshot, **el cambio se deshace en
silencio** — el snapshot antiguo pisa la mutación recién hecha. Esto
mordió durante el desarrollo de Fase 3 para reuniones (ver sección 5) y la
función `_fase3TrasAplicarCambioReunion()` existe específicamente para
actualizar el snapshot *antes* de refrescar la vista. Cualquier código
nuevo que mueva una reunión debe seguir el mismo orden: actualizar el
snapshot del resultado activo, y solo después refrescar/recargar.

### 4.5 Horario no uniforme (franjas de distinta duración)

Por defecto todas las franjas duran lo mismo. Si se activa "Horario no
uniforme", `estado.duracionesFranja` fija una duración en minutos por
franja (misma plantilla los 5 días). Las horas semanales de una asignatura
pueden entonces ser decimales (4,5h), y se resuelven con un
**pre-tratamiento**, no con un rediseño del motor:
`desglosarHoras(horas, duracionesDisponibles)` descompone, una sola vez y
antes de colocar nada, cada entrada de currículo decimal en la combinación
exacta de sesiones de distinta duración que suma ese total (agotando
primero la duración más larga). A partir de ahí cada sesión individual
lleva una etiqueta `duracionRequerida`, y el resto del pipeline (Fase 1,
Fase 2, Fase 3) simplemente trata una franja de duración distinta como un
hueco no válido para esa sesión — el mismo mecanismo que ya existía para
celdas excluidas, sin necesidad de tocar el simulated annealing.

## 5. Bugs históricos y lecciones aprendidas

Documentados con más detalle en AVANCE.md; aquí solo el resumen orientado a
"qué hay que tener en cuenta para no repetirlos".

- **El "salto" de guardias** (bug original, motivo del primer refactor
  grande del proyecto): con guardias reparadas por un subsistema aparte del
  resto del motor, el conteo de conflictos "en vivo" durante la búsqueda y
  el conteo final podían no coincidir. Solución: tratar las guardias como
  un grupo más (`GRUPO_GUARDIAS`, sección 4.1) en vez de un caso especial.
  **Lección**: cualquier tipo de "cosa que ocupa horario" debería, en la
  medida de lo posible, pasar por el mismo `grupoSched`/`profSched` que
  todo lo demás, en vez de un camino de conteo/reparación paralelo.

- **`swapInterGrupo` corrompía currículos**: la versión original
  intercambiaba objetos de celda completos entre grupos, sin comprobar que
  la asignatura intercambiada perteneciera al currículo del grupo destino —
  una sesión de una asignatura podía acabar contabilizada en un grupo que
  ni siquiera la cursaba. Rediseñado como "Reubicar en hueco libre" (mover,
  no intercambiar, y siempre a un hueco vacío dentro del **mismo** grupo)
  vía `moverAHuecoValido()`/`aplicarMoverAHueco()`. Esta es la razón directa
  por la que `swapValido()`/`moverAHuecoValido()` fuerzan hoy un único
  parámetro de grupo en toda la base de código — no tocar ese límite sin
  releer esta historia primero.

- **Snapshot incompleto de `estado` para los workers → "Infinity
  conflictos"**: `estadoSnapshot` (construido en `refinarSolucionConWorkers()`)
  es una lista de campos escrita a mano cuando se implementó el
  paralelizado, y no se actualizó al añadir campos nuevos a `estado` en
  sesiones posteriores. El síntoma fue un `TypeError` silencioso dentro de
  cada worker (capturado, pero sin detener el proceso), de forma que
  ninguna semilla llegaba a producir un resultado válido y la UI mostraba
  literalmente "Infinity" en vez de un error. Arreglado añadiendo los
  campos que faltaban y, más importante, con un harness de regresión
  estructural (`harness_worker_snapshot_completo.js`) que compara
  programáticamente qué campos de `estado` lee el código de Fase 2 contra
  qué campos copia el snapshot — correrlo es la forma de no repetir esto.
  **Lección**: cualquier campo nuevo en `estado` que el motor de Fase 2
  (sharedCore + workerSourceF2) llegue a leer tiene que añadirse también al
  snapshot, y el propio código que lo lee debería ser defensivo
  (`(estado.campo||valorPorDefecto)`) como cinturón de seguridad adicional.

- **Reunión colocada fuera de la disponibilidad real del profesor**: el
  mecanismo `mutacionDiaInicio` de Fase 2 solo miraba clases (`grupoSched`)
  al calcular el coste de cambiar el día de inicio de un profesor rotativo,
  nunca reuniones (que viven aparte, en `estado.reuniones`). Podía "liberar"
  a un profesor de un día dejando una reunión colgando fuera de su nuevo
  rango, sin que ningún conflicto lo reflejara. Arreglado añadiendo a
  `contarConflictos()` (único punto de verdad) un chequeo que recorre todas
  las reuniones ya colocadas. **Lección**: `contarConflictos()` es el único
  sitio que de verdad importa — cualquier tipo de dato nuevo que pueda verse
  afectado por un cambio de Fase 2 debe estar reflejado ahí, no confiar en
  que cada mecanismo lo compruebe por su cuenta.

- **Fase 3 para reuniones — el snapshot `reunColocadas`/`reunSinColocar`
  pisando el cambio recién aplicado**: descrito en detalle en la sección
  4.4. Encontrado *durante* el desarrollo (no reportado por el usuario
  después), gracias a un caso de harness dedicado a probar exactamente ese
  camino con una fila de `_todosResultados` seleccionada.

- **Comentarios de código con recuentos de mecanismos desactualizados**: al
  añadir un mecanismo nuevo de Fase 2 es fácil actualizar la tabla visible
  en el modal de Ayuda y olvidar los comentarios internos que citan el
  número a mano en 3-4 sitios distintos (`_PESO_BASE_F2`,
  `_registrarAceptacion`, el texto junto al reparto de pesos...). Sin
  impacto funcional (son comentarios), pero conviene un grep de "mecanismos"
  tras añadir uno nuevo.

## 6. Persistencia: perfil XLSX

`exportarPerfilXLSX()`/`cargarPerfilDesdeWorkbook()` son el mecanismo de
"guardar y retomar sesión": vuelcan todo `estado` a varias hojas de un
libro Excel (Config, Grupos, Curriculo, Profesores, Asignaciones,
Reuniones...) y lo reconstruyen al importar. El patrón seguido de forma
consistente en **todas** las funcionalidades añadidas a lo largo del
proyecto es: **columna nueva, al final de su hoja**, con un valor por
defecto seguro si está ausente al importar (perfil antiguo). Nunca se
inserta una columna en medio ni se reordenan las existentes — así un perfil
exportado por una versión antigua del archivo se puede seguir importando
sin corromper nada, y basta con revisar `sheetToRows()`/el bloque de
importación correspondiente para ver qué pasa si la columna no existe.

Al añadir un campo nuevo a `estado.profesores[]`, `estado.reuniones[]`, etc.
que deba persistir, seguir ese mismo patrón: añadir la columna al final,
leerla con un fallback explícito al importar, y — si el campo es de los que
lee el motor de Fase 2 — no olvidar añadirlo también a `estadoSnapshot`
(sección 5).

También existe `exportarHorarioXLSX()`/`exportCSV()`/`exportCSVProfes()`
para exportar el horario ya generado (no la configuración) en varios
formatos, y `guardarSesionCompleta()` que hace ambas cosas de una vez.

## 7. Metodología de pruebas: harnesses

No hay framework de test instalado (no hay `npm test`, ni Jest, ni Mocha).
Cada `harness_*.js` es un script de Node independiente que se ejecuta con
`node harness_xxx.js`, pensado para probar **el código real del HTML
tal cual vive en el archivo**, no una reimplementación de la lógica.

Patrón usado consistentemente en todos los harnesses del proyecto:

1. **Extraer** el código real: leer `Horario_v1.11.html` como texto y, con
   una regex + conteo de llaves (`extraerFuncion(src, nombre)`) o
   extracción de un bloque `<script id="...">` completo
   (`extraerScriptPorId(src, id)`), sacar exactamente el código fuente de
   las funciones a probar — nada tecleado a mano de nuevo.
2. **Evaluar** ese texto con `eval()` en el ámbito superior del script de
   Node. Gracias al modo no estricto, las funciones extraídas comparten
   ámbito entre sí y pueden referirse unas a otras por su nombre (igual que
   en la página real), y a un `estado` global que el harness define.
3. **Stubear lo mínimo imprescindible**: `document.getElementById`,
   `alert`, y cualquier función de renderizado que la función bajo prueba
   llame pero que no sea el objeto de la prueba (p. ej. `goTab`,
   `renderLeyenda`...). Cuando la función usa `document.createElement()` +
   `appendChild()` en vez de concatenar `innerHTML`, el stub de DOM tiene
   que imitar eso (ver `harness_dia_inicio_sync_ui.js` para el patrón).
4. **Aserciones contra comportamiento real**, nunca contra una
   reimplementación de la lógica esperada.

Algunos harnesses de "regresión estructural" no prueban comportamiento sino
invariantes del propio código — por ejemplo
`harness_worker_snapshot_completo.js` (sección 5), que compara qué campos
de `estado` se leen contra qué campos se copian al snapshot. Vale la pena
crear uno de estos cuando un bug fue causado por dos sitios del código que
deberían mantenerse en sincronía pero no hay nada que lo fuerce
estructuralmente.

**Antes de dar por bueno cualquier cambio**: `node --check` (o
`new Function()`) sobre los 4 bloques `<script>` no vacíos, y correr la
suite completa de harnesses relevantes (decenas de archivos —
`ls harness_*.js` para verlos todos).

**Caso conocido y persistente**: `harness_guardia_sin_asignar.js` está en
rojo desde hace varias sesiones y **no** indica una regresión — depende de
copias de código cacheadas y desactualizadas
(`_resolver_for_pref.js`, `_contarConflictos_deps.js`, `_w2_check.js`,
generadas en una sesión muy anterior del proyecto), no del código vivo del
HTML. Confirmado repetidamente, cada vez que aparece en rojo, leyendo el
propio harness antes de descartarlo — no asumir por precedente sin volver a
mirar si alguna vez se sospecha que sí sea una regresión real.

## 8. Limitaciones conocidas / deuda técnica intencional

- **Duplicación del bucle de Fase 2** entre `refinarSolucion()` (script
  principal) y `ejecutarSemillaWorkerCore()` (`workerSourceF2`): no está
  unificada vía `sharedCore` a propósito (el hilo principal necesita ceder
  el control al bucle de eventos en lotes; el worker no). Cualquier cambio
  a un mecanismo de Fase 2 debe aplicarse dos veces, con cuidado de que
  ambas copias queden idénticas salvo el nombre de la variable de
  estadísticas. Es la mayor carga de mantenimiento recurrente del proyecto.
- **`estadoSnapshot` requiere disciplina manual**: cualquier campo nuevo de
  `estado` leído por el motor de Fase 2 debe añadirse a mano al snapshot.
  Mitigado (no eliminado) por el harness de regresión estructural de la
  sección 7 — correrlo tras cualquier cambio de este tipo.
- **`harness_guardia_sin_asignar.js` en rojo de forma permanente** (sección
  7) — deuda de limpieza, no de comportamiento: el harness debería
  reescribirse para extraer del HTML vivo como el resto, en vez de depender
  de archivos de caché de una sesión anterior.
- **Reglas de acumulación de cargos directivos y mínimo de 4h de presencia
  diaria**: identificadas como posibles huecos frente a la normativa de
  referencia (junto con el tope diario y el día libre de dirección, que sí
  se implementaron), descartadas explícitamente por decisión del usuario.
  Si en el futuro se retoman, el punto de partida es la "Vigesimosexta
  anotación" de AVANCE.md, que documenta las 4 opciones evaluadas.
- **Fase 3 no cruza grupos** (sección 3.3/5) — restricción permanente, no
  pendiente de resolver, por la historia de `swapInterGrupo`.
