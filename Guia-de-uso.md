# Guía de usuario — Generador de horarios escolares

Esta guía está pensada para cualquier coordinador o coordinadora de
horarios de un centro educativo (colegio, instituto...) que quiera usar
esta herramienta para generar el horario semanal de su centro. No asume
ningún centro, grupo o profesorado concreto: todos los ejemplos son
ilustrativos.

## Qué es y qué necesitas para usarlo

Es un generador automático de horarios escolares que corre **entero en tu
navegador**, en un único archivo HTML. No hay que instalar nada, no
necesita conexión a internet salvo la primera vez que se abre (para cargar
dos pequeñas librerías de lectura/escritura de Excel), y no envía tus datos
a ningún servidor: todo el cálculo ocurre en tu propio ordenador.

Para usarlo solo hace falta:

- Un navegador moderno (Chrome, Firefox, Edge...).
- El archivo `.html` del generador, abierto con doble clic o arrastrado a
  una pestaña del navegador.

Como todo vive en el navegador, si recargas la página o la cierras sin
guardar, pierdes el trabajo. Por eso la sección "Guardar y retomar" más
abajo es importante desde el primer día de uso.

## Flujo de trabajo general

La aplicación se organiza en 4 pestañas, pensadas para rellenarse en orden:

1. **Grupos y asignaturas** — qué grupos hay y qué currículo (asignaturas y
   horas semanales) tiene cada uno.
2. **Profesores** — quiénes son, su disponibilidad, sus guardias y las
   reuniones periódicas del centro.
3. **Asignación** — qué profesor imparte cada asignatura de cada grupo, más
   tutorías, cargos directivos, horas sin docencia y apoyos.
4. **Generar horario** — el propio generador (en 3 fases, ver más abajo),
   la exportación del resultado y el guardado de la sesión.

Cada pestaña tiene un botón "Siguiente →" al final, y arriba puedes saltar
libremente entre pestañas en cualquier momento. Un pequeño indicador junto
a cada pestaña avisa si falta algo por rellenar ahí.

## 1. Grupos y asignaturas

### Configuración de la jornada

Antes de nada, define cuántas franjas horarias tiene tu jornada y en qué
posición cae el recreo (p. ej. 6 franjas, recreo en la 4ª). Esto es la
rejilla base sobre la que se construye todo lo demás.

Si tu centro tiene **franjas de duración distinta** dentro del mismo día
(por ejemplo, tres sesiones de 50 minutos seguidas de una de 30 minutos
antes del recreo), activa **"⚙ Horario no uniforme"**: se despliega una
tabla para fijar la duración en minutos de cada franja. Con esto activado,
las horas semanales de una asignatura pueden ser decimales (4,5h en vez de
un número entero de sesiones) — el generador se encarga de descomponerlas
en la combinación exacta de sesiones que corresponda, respetando siempre
esa duración a la hora de colocarlas. Si tu jornada es uniforme (todas las
franjas duran lo mismo), no hace falta tocar esto.

### Grupos

Añade cada grupo con el botón "+ Añadir grupo" (p. ej. "1ºA", "2ºB"...). No
hay límite de grupos.

### Franjas globales bloqueadas

Si hay franjas que nunca deben usarse para ningún grupo (una actividad
común a todo el centro, una hora reservada institucionalmente...), márcalas
aquí — se excluyen automáticamente de la generación para todos los grupos.

### Asignaturas por grupo (currículo)

Para cada grupo, añade sus asignaturas con sus horas semanales. Puedes usar
una entrada "simple" (una asignatura, un profesor) o un "desdoble" (la
misma franja se reparte entre dos profesores distintos, p. ej. para grupos
partidos en un laboratorio o en informática).

Cada entrada de currículo puede marcarse opcionalmente como:

- **Alto esfuerzo académico**: para asignaturas que conviene evitar en
  franjas poco propicias (última hora del día, tras el recreo...) y no
  colocar en horas seguidas junto a otra asignatura también de alto
  esfuerzo.
- **Bajo esfuerzo académico**: justo lo contrario — asignaturas que
  conviene aprovechar precisamente para ocupar esas franjas poco
  propicias, ya que exigen menos concentración sostenida.

Estas dos marcas son **preferencias suaves**: el generador intenta
respetarlas, pero nunca las prioriza por encima de llegar a un horario sin
conflictos. Si el único hueco disponible para una asignatura de alto
esfuerzo es una franja poco propicia, se coloca ahí igualmente antes que
dejarla sin colocar.

### Franjas poco propicias

Tabla de casillas (día × franja) donde marcas qué horas del horario
consideras menos adecuadas para la concentración — normalmente la última
hora, o la que sigue al recreo. Esta tabla es la que usan las marcas de
"alto/bajo esfuerzo académico" de arriba: no tiene ningún efecto por sí
sola si ninguna asignatura está marcada.

## 2. Profesores

### Lista de profesores

Por cada profesor indica:

- **Nombre**.
- **Días/semana que viene**: para jornada completa, marca todos los días
  disponibles; para jornada parcial, cuántos días viene a la semana.
- **Horas guardia/sem**: cuántas horas de guardia debe cubrir semanalmente
  (guardias normales y, si aplica, guardias de recreo/patio, que se
  configuran aparte).
- **Preferencia horaria**: si el profesor prefiere entrar tarde, salir
  pronto, concentrar sus horas, o no tiene preferencia. Es una preferencia
  suave, igual que el esfuerzo académico: el generador la respeta cuando
  puede, sin sacrificar por ella llegar a un horario válido.

### Día de inicio libre (jornada parcial rotativa)

Si un profesor de jornada parcial **no** tiene fijado en qué día concreto
de la semana empieza su horario (por ejemplo, viene 3 días de 5, pero da
igual cuáles, siempre que sean consecutivos según cómo lo necesite el
centro), márcalo como "día de inicio libre". El generador explorará
distintas combinaciones de día de inicio como parte de la búsqueda, en vez
de fijarlo tú a mano.

**Sincronizar el día de inicio entre varios profesores**: si dos o más
profesores de día libre deben empezar siempre el mismo día de la semana
(por ejemplo, porque coordinan una misma materia o proyecto y necesitan
coincidir), escribe el mismo texto cualquiera en el campo "sincronizar día
con" de cada uno de ellos (p. ej. "coordinación X"). Todos los profesores
que compartan ese mismo texto quedarán enlazados: el generador probará
siempre el mismo día de inicio para todos ellos a la vez, sin dejar de
explorar distintas opciones. Si los profesores enlazados tienen distinto
número de días semanales, el generador solo considera los días de inicio
compatibles con todos ellos a la vez.

### Guardias

Además de las horas de guardia normales, puedes activar la **guardia de
recreo/patio** para los profesores que corresponda, con su propio contador
de horas independiente del resto de guardias.

### Reuniones

Añade cada reunión periódica del centro (claustro, reuniones de
coordinación, de departamento...) indicando quién asiste. Hay dos formas de
colocarlas:

- **Día y hora fijos**: tú decides de antemano en qué franja cae, y esa
  franja queda reservada tal cual para todos sus asistentes en cualquier
  horario que se genere. Útil para reuniones institucionales con horario ya
  decidido de antemano.
- **Hora a determinar**: dejas que el generador busque, entre los huecos
  donde todos los asistentes estén libres, la mejor franja posible. Esta es
  la opción a usar cuando lo único fijo es "quién debe reunirse", no
  "cuándo".

## 3. Asignación

### Tutorías

Marca qué profesores son tutores de un grupo — añade automáticamente sus
horas lectivas de tutoría al presupuesto de horas de ese profesor.

### Cargo directivo

Si un profesor forma parte del equipo directivo (dirección, jefatura de
estudios, secretaría...), márcalo aquí e indica sus horas lectivas fijas
(en vez del rango general que aplica al resto del profesorado). Si además
es el/la director/a del centro, puedes asignarle un **día libre de
dirección**: ese día queda completamente reservado para él o ella (sin
clases, sin guardias, sin reuniones) en cualquier horario generado.

### Horas sin docencia

Para partidas de horario que no ocupan ninguna celda física (coordinaciones,
labores específicas...) pero sí deben contarse en el presupuesto de horas
de un profesor. Se listan aquí con su concepto y sus horas.

### Asignación de asignaturas por profesor

Aquí es donde conectas el currículo de la pestaña 1 con los profesores de
la pestaña 2: para cada asignatura de cada grupo, eliges qué profesor la
imparte (o los dos profesores, si es un desdoble). El panel de la ficha de
cada profesor muestra, además de sus asignaturas asignadas, una fila
especial por cada tutoría, hora sin docencia o apoyo que tenga, para tener
de un vistazo todo lo que cuenta en su horario.

### Profesores de apoyo

Si un profesor de apoyo entra en el aula de otro grupo de forma puntual
(coapoyando una asignatura concreta), regístralo aquí indicando la
asignatura, el grupo y las horas.

### Restricciones sobre celdas concretas

Una vez tengas un horario generado (ver siguiente sección), sobre la
rejilla de cada grupo puedes marcar celda a celda:

- 🔒 **Fijar** una celda manualmente: esa asignatura queda fija en ese día y
  hora en todos los horarios que se generen a partir de ese momento.
- 🚫 **Excluir** una asignatura de una celda concreta: esa combinación
  día/hora queda prohibida para esa asignatura en particular, sin afectar
  al resto del grupo.

### Presupuesto de horas

Un panel flotante (y una vista dedicada por profesor) muestra, para cada
profesor, el desglose de horas lectivas, complementarias y de libre
disposición según lo configurado (tutoría, cargo directivo, apoyos, horas
sin docencia, guardias, reuniones...), con un código de color (verde/ámbar/
rojo) que indica si está dentro de lo esperado, cerca del límite, o
excedido.

## 4. Generar horario

### Fase 1 — generación inicial

El botón **"✨ Generar"** construye uno o varios horarios desde cero,
respetando todas las restricciones configuradas (disponibilidad,
exclusiones, bloqueos, no repetir la misma asignatura el mismo día...).
Cuantas más semillas/iteraciones le pidas, más alternativas genera entre
las que elegir — a costa de más tiempo de cálculo. Los resultados aparecen
en una tabla ordenada, con su número de conflictos y su puntuación de
calidad; puedes hacer clic en cualquiera para verlo en la rejilla.

Si el generador no consigue encajar todo sin relajar ninguna restricción,
lo indica junto al resultado (qué nivel de relajación tuvo que aplicar), en
vez de fallar en silencio.

### Fase 2 — refinamiento automático

Una vez elegido un resultado de partida, **"▶ Fase 2: Refinar solución
seleccionada"** lo pule mediante un proceso de búsqueda automática que va
probando pequeños cambios (intercambiar dos clases, mover una a un hueco
libre, ajustar el día de inicio de un profesor rotativo...) y se queda con
los que mejoran el resultado. Hay un desplegable **"⚙ Mecanismos de Fase 2"**
donde puedes activar o desactivar cada tipo de ajuste individualmente, y
otro **"ℹ Cómo funciona la Fase 2"** con la explicación de cada uno. Por
defecto están todos activos.

### Interpretar conflictos y calidad

- **Conflictos**: violaciones duras (un profesor con dos clases a la vez,
  una celda excluida ocupada, disponibilidad no respetada...). El objetivo
  es siempre llegar a 0.
- **Calidad**: la suma con signo de todas las preferencias suaves
  (posición horaria, esfuerzo académico, repeticiones evitadas...). Puede
  ser negativa — no es un error, significa que hay más bonificaciones
  (por ejemplo, buen aprovechamiento de franjas poco propicias con
  asignaturas de bajo esfuerzo) que penalizaciones. Cuanto más baja, mejor.
  Haz clic en la puntuación de cualquier resultado para ver el desglose
  completo, item a item.

### Fase 3 — ajuste fino manual

Una vez tengas un horario prácticamente definitivo pero con alguna celda
concreta que "no acaba de cuadrar" (por ejemplo, una clase que cayó a
primera hora pese a que ese profesor prefiere entrar tarde), puedes pedir
alternativas **solo para esa celda**, sin volver a generar ni tocar el
resto del horario:

1. Haz clic en el icono 🎯 de la celda (disponible en las vistas de Grupo,
   Guardias y Reuniones — junto al nombre, en el caso de una reunión con
   "hora a determinar").
2. Pulsa "Buscar alternativas": se muestra una lista ordenada de opciones
   válidas, con la mejora o empeoramiento de calidad que supondría cada una
   — incluidas alternativas que empeoran algo, porque a veces el criterio
   de quien coordina pesa más que el número. Las que no generan ningún
   conflicto nuevo se listan todas; las que sí, quedan agrupadas aparte y
   colapsadas por defecto.
3. Si ninguna alternativa de la lista convence, puedes elegir un destino
   cualquiera a mano — se comprueba automáticamente que sea válido antes de
   aplicarlo; si no lo es, avisa sin aplicar nada.
4. Pulsa "Aplicar" sobre la que prefieras. No se aplica nada de forma
   automática: siempre es el coordinador quien decide.

Este ajuste fino solo actúa dentro del mismo grupo (nunca mueve una clase a
otro grupo) y, para reuniones, solo sobre las que tienen "hora a
determinar" — las reuniones con día y hora fijados manualmente quedan fuera
a propósito, porque ya son una decisión tomada, no algo que ajustar.

### Exportar

- **Exportar horario (.xlsx)**: una hoja por grupo y una por profesor (con
  su resumen de presupuesto de horas y, si tiene algo pendiente por
  encajar, un aviso destacado).
- **CSV por grupo** / **CSV por profesor**: el mismo horario en formato
  CSV, por si necesitas importarlo en otra herramienta.

### Guardar y retomar sesión

Como todo el trabajo vive solo en la pestaña del navegador, guarda tu
progreso con regularidad:

- **💾 Guardar sesión completa**: genera dos archivos — un perfil de
  configuración (`.xlsx`, con grupos, currículo, profesores, restricciones,
  todo lo de las pestañas 1-3) y el mejor horario generado hasta ese
  momento (CSV). Para retomar, vuelve a abrir el generador y carga el
  perfil `.xlsx` — todo lo configurado se restaura tal cual.
- El perfil de configuración es también la forma de **compartir tu
  configuración** con otra persona, o de mantener varias versiones (por
  ejemplo, un perfil por curso escolar).

## Consejos y solución de problemas

- **Si Fase 1 no encuentra ningún horario sin conflictos**: revisa primero
  si hay restricciones contradictorias (por ejemplo, un profesor con muy
  pocos días disponibles y muchas horas asignadas). El mensaje de "nivel de
  relajación" de cada resultado te indica qué tipo de restricción tuvo que
  aflojarse para poder generar algo.
- **Si Fase 2 con varias semillas no mejora nada** (o tarda mucho):
  reducir el número de semillas o desactivar temporalmente algún mecanismo
  concreto desde el panel de "Mecanismos de Fase 2" puede ayudar a
  diagnosticar si un mecanismo en particular está teniendo problemas con tu
  configuración.
- **Preferencias suaves que "no se cumplen"**: recuerda que la posición
  horaria, el esfuerzo académico y similares son preferencias, no
  restricciones duras — si el horario tiene 0 conflictos pero alguna
  preferencia sigue sin cumplirse del todo, prueba primero con Fase 2 (más
  semillas o más ciclos) y, si una celda concreta sigue sin convencer,
  recurre al ajuste fino de Fase 3 sobre esa celda en particular.
- **Antes de cerrar el navegador**, guarda la sesión completa — no hay
  autoguardado.
