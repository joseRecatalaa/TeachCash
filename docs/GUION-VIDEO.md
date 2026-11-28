# Guion del vídeo de TeachCash

Un vídeo de **15 a 17 minutos** en cuatro actos, como un juego con sus fases.
Primero la presentación, diapositiva a diapositiva, que en la 2 y la 3 le hace
**una pregunta al oyente que no sabe contestar**. Ese problema vuelve en el acto
3, donde se juega justo el nivel que lo resuelve, y se cierra al final. Entre
medias, la web desde incógnito, el juego y, lo que más pesa para el tribunal, el
código por dentro.

Cada bloque tiene lo que se ve en pantalla (🎥) y lo que se dice (🎙️). Lo que
se dice no es para leerlo palabra por palabra, es una base para contarlo con tus
palabras. Las rutas de código llevan la línea exacta a la que hay que ir.

Las marcas de cada bloque del acto 4 sirven para recortar si te pasas de tiempo.
⭐ es imprescindible, ✂️ se puede quitar sin que se rompa el hilo.

| Acto | Qué | Duración |
|---|---|---|
| 1 | La presentación | 4 o 5 min |
| 2 | La portada, desde incógnito | 1 min |
| 3 | Jugar y usar la app | 2 min y medio |
| 4 | El código por dentro | 7 u 8 min |
| | Cierre | 45 s |

---

## Antes de grabar

Ten abiertas estas cosas, cada una en su sitio, para no perder tiempo buscando
durante la grabación.

**Una ventana normal** con `www.teachcash.es/presentacion`, a pantalla completa
(tecla **F**). Si quieres ver tus notas mientras hablas, la tecla **N** las saca
abajo, pero apágalas antes de pasar de diapositiva para que no salgan en el
vídeo.

**Una ventana de incógnito** sin abrir todavía. Así se ve TeachCash como lo ve
alguien que llega por primera vez, sin sesión y con la pantalla de carga.

**VS Code** con el proyecto abierto, el explorador de ficheros a la izquierda y
la letra un poco más grande de lo normal (Ctrl + `+` dos veces) para que se lea
en el vídeo. Deja abierta también una terminal integrada, con el árbol de git
limpio (para la demo de Husky).

**Y una pestaña de GitHub** con la PR #52 (la de la presentación), que tiene los
checks del CI en verde. Sirve para enseñar el pipeline sin esperar a que corra.

---

## Acto 1 · La presentación

Se sigue la presentación en su orden, de la 1 a la 17, y lo que se dice parte
de las notas de orador de cada diapositiva. Lo único que cambia está en la 2 y
la 3: en vez de contar el problema, **se lo preguntas al oyente**, con lo que ya
sale en pantalla, y le dejas un segundo para que conteste en su cabeza. Si
duda, el problema ya no es "la educación financiera en España". Es suyo.

🎥 **Diapositiva 1, la pantalla de título.** El héroe en su isla, respirando.

🎙️ Hola, soy Jose Recatalá y este es TeachCash, mi Trabajo de Final de Máster en
The Big School. Educación financiera al alcance de cualquiera, pero no en forma
de curso aburrido, sino de videojuego a píxel. Esta presentación no está hecha
en PowerPoint, es una página más de la aplicación, y este héroe es el de verdad,
que nos acompaña todo el vídeo. Pero antes de enseñaros el juego, os quiero
hacer dos preguntas.

🎥 **Diapositiva 2, el problema.** Señala con el ratón el titular, luego las once
huchas y después el 36,4 %.

🎙️ La primera, la del titular. ¿Quién os enseñó a manejar el dinero? A mí,
nadie. Pero vamos a lo concreto. Imagina que mañana te llega una factura de
novecientos euros que no esperabas. Se te rompe el coche, o la lavadora.
¿Podrías pagarla con tus ahorros, sin pedir prestado?

🎥 Pausa de dos segundos, sin hablar.

🎙️ Mirad estas once huchas. Cuatro están vacías. Según el INE, el 36,4 % de la
gente en España no podría pagar ese imprevisto con sus ahorros. Si nos
pusiéramos once personas en fila, cuatro serían esa hucha vacía. Y el héroe se
lo pregunta también: ¿y mis ahorros?

> 💡 Los 900 € no son inventados: es exactamente el imprevisto por el que
> pregunta el INE en la Encuesta de Condiciones de Vida
> (`content/heroe/ahorro/FUENTES.md`).

🎥 **Diapositiva 3, el elefante en la habitación.** Señala las etiquetas "TIN ???"
y "TAE ???" que flotan alrededor del elefante.

🎙️ La segunda pregunta, rápida. El banco te ofrece dos préstamos. Uno con un TIN
del 6 %, el otro con una TAE del 7 %. ¿Cuál es más barato?

🎥 Pausa de tres segundos.

🎙️ Con eso no se puede saber. El TIN no incluye las comisiones y la TAE sí, así
que solo se puede comparar TAE con TAE. Si has dudado, no es culpa tuya. Nadie
nos prepara para el mundo real. TIN, TAE, IPC, IRPF, Euríbor, facturas... son
objetos desconocidos del inventario. La falta de educación financiera es el
elefante en la habitación, todos lo vemos y nadie lo señala. Y el resultado es
que no tenemos una mentalidad sana para gestionar nuestro patrimonio.

🎥 **Diapositiva 4, la idea.** Las tres cartas y el héroe cruzando la pantalla.

🎙️ La idea es sencilla. Si no lo aprendimos en clase, lo aprendemos jugando. Y
se apoya en tres palabras. Interactivo, porque aquí se practica. Veraz, porque
todas las cifras son de España y salen de fuentes oficiales. Y lúdico, porque
aprender tiene que apetecer.

🎥 **Diapositivas 5 y 6, los mundos.** El héroe saltando de planeta en planeta.

🎙️ Cuatro mundos, cada uno un planeta. Salud financiera, Ahorro, Inversión, y
Deuda y crédito. Treinta y seis niveles y ciento ocho estrellas. Y todos abiertos
desde el principio. ¿Lo de los novecientos euros? Eso es Ahorro. ¿Lo del TIN y
la TAE? Eso es Deuda. Empiezas por el que te duela.

🎥 **Diapositivas 7, 8 y 9, el camino, los jefes y el combate.**

🎙️ Dentro de cada mundo hay un camino. Lecciones de tres o cuatro minutos con un
minitest, prácticas con casos reales, y arriba del todo, el jefe. La Niebla
Financiera, el Tragaperras, el Oráculo de Humo y el Marqués del Mínimo. Cada
golpe que le das es una idea que has aprendido. Lo que aprendes es literalmente
tu arma.

🎥 **Diapositiva 10, la tienda.** Pulsa un par de casillas del probador en
directo, que funciona de verdad, y dale a "Todo de oro".

🎙️ Las estrellas sirven para algo. En la tienda equipas a tu héroe, en cuero,
hierro u oro. Y no llegan para todo, así que toca elegir. Que, pensándolo bien,
también es educación financiera.

🎥 **Diapositiva 11, tu héroe crece contigo.**

🎙️ Todo se junta en el Cuadro de mando, con siete estadísticas. Los cursos suben
cuatro, pero Riqueza y Constancia solo suben si a tu dinero de verdad le va bien.
El juego se cruza con tu vida.

🎥 **Diapositiva 12, el dinero de verdad.**

🎙️ Porque TeachCash no se queda en el juego. Tiene un gestor de patrimonio para
aplicar lo aprendido con tu propio dinero.

🎥 **Diapositivas 13 y 14, veraz y sin excusas.**

🎙️ Aquí no se inventa ni un dato. Para mí, un dato mal es un bug. Y para que
nadie se quede fuera, es gratis, no hace falta registrarse y cada lección cabe
en un trayecto de bus.

🎥 **Diapositiva 15, bajo el capó.** Pasa rápido, porque luego lo enseñas en el
código.

🎙️ Por dentro, Next 16, Supabase, Drizzle, más de mil quinientos tests y un
pipeline que vigila cada cambio. Ahora os lo enseño de verdad.

🎥 **Diapositivas 16 y 17, lo que viene y CONTINUE.** Deja correr la cuenta
atrás un par de segundos.

🎙️ El Trabajo de Final de Máster se acaba, pero el proyecto no. Y como acaban
los juegos, ¿continuamos? Vamos a verlo funcionando.

---

## Acto 2 · La portada, desde incógnito

🎥 Abre la ventana de incógnito y escribe `www.teachcash.es`.

🎙️ Esto es lo que ve cualquiera que llega por primera vez, sin cuenta y sin
nada. Una pantalla de título de videojuego.

🎥 Baja despacio por la portada. Para un segundo en el dato del INE, en el héroe
saltando entre planetas y en el combate contra el jefe. En el probador, toca dos
o tres casillas.

🎙️ La portada se pinta en el servidor, tiene datos estructurados para Google y
los cursos tienen su página pública. Pero lo importante es que se entiende de un
vistazo qué es esto y apetece jugar.

🎥 Pulsa **Jugar gratis**.

🎙️ Sin registrarme, sin email, sin nada. Al pulsar nace una sesión de invitado
en el momento, protegida con un CAPTCHA invisible de Cloudflare. Dura cuatro
días, y si me gusta, creo la cuenta y no pierdo nada.

---

## Acto 3 · Jugar y usar la app

### 3.1 Resolver el problema del principio

🎥 **El mapa de mundos.** Elige **Ahorro**.

🎙️ ¿Os acordáis de los novecientos euros del coche? Vamos a arreglarlo. Entro en
Ahorro.

🎥 **El camino.** Pulsa el primer nivel, **el fondo de emergencia**, y juégalo.
Lee un poco la lección (sin leerla entera), haz el minitest y falla una a
propósito para que se vea la explicación del error.

🎙️ El primer nivel es justo eso, el fondo de emergencia. El dinero que tienes
apartado para cuando se rompe el coche. Una lección corta y un minitest. Si
fallo, me explica por qué, que es lo que de verdad enseña. Y por dentro, quien
corrige es el servidor, no el navegador. Las estrellas valen lo que dicen.

🎥 Termina el nivel y enseña las estrellas y cómo se abre el siguiente.

🎙️ Tres minutos. Esto es lo que le faltaba a la persona que no tenía los
novecientos euros. Y la del TIN y la TAE está en el primer nivel de Deuda.

### 3.2 La tienda y el Cuadro

🎥 **La tienda.** Compra una pieza y equípala. Que se vea la animación del
estreno.

🎙️ Con las estrellas me compro una pieza, y el héroe la estrena.

🎥 **El Cuadro de mando** (`/`). Pasa el ratón por el héroe para que salgan los
bocadillos de cada pieza, y enseña el radar.

🎙️ Mi héroe con su equipo y sus siete estadísticas.

### 3.3 El dinero de verdad

🎥 **Gestión de patrimonio.** Abre el menú lateral (la pestaña de la izquierda) y
entra en Gestión de patrimonio. Elige un patrimonio inicial, por ejemplo 1.500 €,
y anota un gasto de supermercado. Vuelve a Inicio y enseña que el saldo y el
gráfico han cambiado.

🎙️ Le digo con cuánto empiezo, anoto un gasto y la portada se actualiza sola. El
saldo y los gráficos se calculan desde los movimientos, no se guardan en ningún
sitio. Así nunca pueden mentir. Y ese gasto que acabo de escribir es el que
vamos a seguir ahora por dentro del código.

---

## Acto 4 · El código por dentro

Este es el acto que más pesa en la nota. Tiene dos objetivos a la vez:

1. **Contar un hilo**, no hacer un recorrido por carpetas. El hilo es el gasto
   que acabas de anotar, desde la pantalla hasta la base.
2. **Que se note que lo has hecho tú.** Eso no se demuestra enseñando mucho
   código, sino contando **decisiones** ("lo hice así porque…", "probé esto y lo
   descarté") y **cicatrices** ("esto me pasó y por eso ahora hay un test").
   Nadie puede inventarse las cicatrices de un proyecto. Hay una lista de ellas
   al final del acto, en "Las cicatrices", para tirar de la que te salga natural.

### 4.1 La estructura ⭐

> 📚 **Del máster.** *Arquitectura de software* (Fundamentos de Clean Architecture) e *Ingeniería de software* (Buenas prácticas y principios de diseño). Las capas son las del módulo de Clean Architecture, y el reto de aprobación de gastos del curso es casi el mismo dominio que aquí.

🎥 En el explorador de VS Code, la raíz del proyecto. Pasa el ratón carpeta por
carpeta.

🎙️ Así está organizado. `app` son las rutas de Next, una carpeta por pantalla, y
son finas: casi no tienen lógica. `src` es la aplicación de verdad. `lib` son
utilidades puras que no saben nada de la aplicación, como el dinero o las
fechas. `db` es el esquema y las migraciones de Postgres. `content` son los
cursos, en JSON. `e2e`, los tests de navegador. Y `docs`, la documentación,
partida por tarea.

🎥 Despliega `src/` y enseña las cuatro carpetas.

🎙️ Dentro de `src`, Clean Architecture en cuatro capas. `types`, los contratos,
que no dependen de nadie. `infrastructure`, los repositorios, que son el único
sitio que habla con la base de datos. `application`, las Server Actions, los
hooks y los providers, que es la frontera con el navegador. Y `presentation`,
la interfaz.

🎥 Abre `eslint.config.mjs` en la **línea 59**.

🎙️ Y esto no es una convención de buena fe. ESLint impide que una capa importe
de la que no debe. Si un componente de `presentation` intenta importar la base
de datos, el commit no se crea. Luego os lo enseño en directo.

### 4.2 Cómo es un componente ⭐

> 📚 **Del máster.** *Buenas prácticas y principios de diseño* (responsabilidad única, una pieza genérica en vez de muchas copias) y *Diseño visual asistido por IA* (sistema de diseño propio con tokens).

🎥 Abre la carpeta `src/presentation/components/ui/SketchButton/`. Que se vean
los dos ficheros.

🎙️ Así es un componente en TeachCash. Una carpeta con dos ficheros, el
componente y su hoja de estilos. Nada más.

🎥 Abre `SketchButton.tsx`. Para en el comentario de arriba y luego en los tipos
`NativeProps`, `LinkProps` y `RecargaProps`.

🎙️ Primero, un comentario que no dice qué hace, sino **por qué existe**. Este
botón existe porque el de Mantine no puede ser un enlace de Next sin perder el
tipado. Y fijaos en los tipos. Es una unión discriminada. Si le paso `href`, es
un enlace y TypeScript solo me deja pasarle props de enlace. Si no, es un botón.
El compilador hace de revisor.

🎥 Abre `SketchButton.module.css` y baja por `.root`.

🎙️ Y el estilo. CSS Modules, sin Tailwind, y sin un solo color escrito a mano.
Todo sale de un token, `--sd-ink`, `--sd-surface`, `--sd-stroke`. Los tokens
viven en un único sitio, `app/globals.css`, y por eso el modo oscuro es un
bloque de veinte líneas y no una revisión de treinta ficheros. Un hexadecimal
dentro de un módulo es un bug de modo oscuro, y hay un test que lo vigila.

🎥 Abre `src/presentation/styles/mantine-sketch.module.css` en la **línea 16** y
luego la **31**.

🎙️ Y el truco que más me gusta del sistema de diseño. La mayoría de componentes
no son míos, son de Mantine. Pero en vez de reescribirlos, este fichero se
engancha al tema y todos los botones, inputs y tarjetas de Mantine heredan el
trazo dibujado a mano. Los selectores van doblados, `.button.button`, para ganar
en especificidad. Si alguien los "limpia", en producción el tema deja de
aplicarse, y eso está apuntado aquí mismo.

### 4.3 Qué componentes usamos ✂️

🎥 Abre `docs/COMPONENTS.md` y baja despacio por "El catálogo".

🎙️ Los componentes vienen de tres sitios. Mantine 9 para lo básico: inputs,
modales, notificaciones, fechas, y `mantine-datatable` para las tablas. Los
iconos son Tabler y los gráficos, Recharts. Encima, nuestros siete primitivos
del sistema de diseño, como el botón que acabáis de ver o `AnimatedMoney`, que
hace contar una cifra sin dejar de ser exacta al céntimo. Y luego las piezas
genéricas: `GenericForm`, `AppTable` y `EntityListPage`. Y todo el pixel art,
que también son componentes.

🎥 Abre `src/presentation/entidades/movimientos/formularios.ts` en la **línea
36**.

🎙️ Y lo más distintivo del proyecto. Los formularios no se escriben, se
**declaran**. Este fichero describe el formulario de un movimiento, y no tiene
JSX. No puede tenerlo: es un `.ts` y hay un test que lo vigila por carpeta.
`GenericForm` lo pinta. Así, cambiar el aspecto de un formulario cambia todos, y
añadir una entidad nueva son unas pocas líneas de configuración. Fijaos en que el
importe es de tipo `money`, nunca `number`.

🎥 Abre `src/presentation/components/Forms/GenericForm/MoneyInput.tsx`.

🎙️ Porque el dinero en esta app es sagrado. `MoneyInput` lee lo que escribes
como texto y publica un entero en céntimos. Y si el texto no es un importe,
publica `null`, nunca el último importe bueno. Así no se guarda una cifra que ya
no se ve en pantalla.

🎥 Abre `src/presentation/components/Pixel/sprites.ts` en la **línea 190**.

🎙️ Y esto me encanta. Todo el pixel art es código. Cada letra es un color de la
paleta y `PixelSprite` lo convierte en un SVG. No hay ni una imagen en todo el
proyecto, así que no pesa, sigue el modo oscuro y no hay que abrir la política de
seguridad a ningún servidor de imágenes.

### 4.4 Los hooks ⭐

> 📚 **Del máster.** *Paradigmas de programación* (una factoría que genera hooks en vez de escribirlos a mano) y *Buenas prácticas* (no repetirse).

🎥 Abre `src/application/hooks/useMovimientos.ts`.

🎙️ Los datos llegan a las pantallas por hooks. Por debajo está Refine, con React
Query, que nos da caché, reintentos y estados de carga. Pero nadie escribe un
`useList` a mano. Mirad los hooks de movimientos: una línea llama a una
factoría y el resto son nombres de dominio.

🎥 Abre `src/application/hooks/createEntityHooks.ts` y baja hasta
`createEntityHooks`.

🎙️ Esta es la factoría. Recibe el nombre del recurso y devuelve los cinco hooks
del CRUD: listar, uno, crear, editar y borrar. Si los hooks de cada entidad
pudieran divergir, divergirían también las pantallas. Así son iguales por
construcción.

🎥 Abre `src/application/hooks/useEntityFormSubmit.ts` y luego
`src/application/hooks/useInformes.ts` en la **línea 84**.

🎙️ `useEntityFormSubmit` es el envío de todos los formularios: el alta y la
edición se comportan igual en toda la app, con los errores pintados en el campo
que está mal, no en un aviso arriba. Y este, `useInvalidarDerivados`, tiene
historia. El saldo y los gráficos son sumas de movimientos, y Refine no sabe que
dependen de ellos. Sin este hook, anotabas un gasto y la portada seguía
enseñando la cifra de antes. Y lo peligroso es que no parece un error, parece un
dato. Así que toda mutación lo llama.

🎙️ Y hay hooks de interfaz, como `useCuenta`, que anima las cifras y respeta a
quien tiene activado el movimiento reducido, o `useEscalaEscenario`, que busca la
mayor escala entera a la que cabe el héroe para que los píxeles salgan nítidos.

### 4.5 Cómo hablamos con la base de datos ⭐

> 📚 **Del máster.** *Buenas prácticas y principios de diseño* (repositorios detrás de una interfaz, `EntityRepository`), *Bases de datos* y *Prácticas de codificación segura*.

🎥 Abre `docs/ARCHITECTURE.md`, en el diagrama de "Cómo viajan los datos". Déjalo
de fondo mientras lo cuentas.

🎙️ Este es el viaje del gasto que he anotado antes. Hay un único camino y todo
pasa por él. La página llama a un hook, el hook al DataProvider de Refine, el
DataProvider a una Server Action, la Server Action al repositorio, y el
repositorio a Postgres con Drizzle. **No hay API REST**, y es una decisión: un
salto de red contra mi propia base y la sesión comprobada dos veces. Vamos paso
a paso.

🎥 Abre `src/application/providers/refine-data-provider.ts` en la **línea 117**.

🎙️ El DataProvider. Refine cree que habla con una API, y aquí cada operación se
traduce a una Server Action. Es una traducción mecánica, sin un solo `if` de
negocio, porque este fichero corre en el navegador y ahí no se puede sostener
ninguna garantía.

🎥 Abre `src/application/actions/entity.actions.ts` en la **línea 96**
(`createEntity`).

🎙️ La Server Action. Una sola para crear cualquier entidad: recibe el nombre del
recurso y unos valores sin tipar. Parece peligroso, y por eso se sostiene sobre
cuatro reglas. El nombre se busca en un mapa cerrado, así que uno inventado no
ejecuta nada. Los valores nunca se esparcen sobre la tabla. El usuario sale de la
sesión, jamás de los argumentos. Y todo `where` lleva ese usuario dentro.

🎥 Abre `src/application/actions/resultado.ts` en la **línea 49** (`ejecutar`), y
de ahí salta a `src/application/actions/sesion.ts` en la **línea 18**.

🎙️ Todo pasa por `ejecutar`. Lo primero, la sesión. Cada Server Action es un
endpoint público, alcanzable sin pasar por mi interfaz. Y no me fío de la
cookie: verifico la firma del token y además pregunto a la base si esa sesión
sigue abierta, para que cerrar sesión corte de verdad una cookie robada. Luego un
límite de peticiones por usuario. Y los errores esperados se **devuelven**, no
se lanzan, porque en producción una excepción llega al navegador como "An error
occurred" y eso no le sirve a nadie que está rellenando un formulario.

🎥 Abre `src/application/actions/frontera.ts`.

🎙️ Todo lo que llega del cliente pasa por Zod antes de tocar nada. Ids, filtros,
páginas. El cliente nunca es de fiar.

🎥 Abre `src/infrastructure/repositories/movimientos.repository.ts` en la
**línea 61** (el esquema Zod) y luego en la **221** (`create`).

🎙️ Y el repositorio, que es donde viven las reglas. El esquema dice que el
importe es un entero positivo con tope, que la fecha no puede ser futura, que la
descripción no está vacía. Y en `create`, tres cosas que me costaron. La
idempotencia: si el formulario se envía dos veces, no se crea dinero dos veces.
La cuota: un invitado no puede llenar la base. Y el candado: contar y escribir
se hace con un candado por usuario, porque sin él dos altas a la vez contaban
las dos antes de escribir y las dos pasaban.

🎥 Baja hasta la **línea 204** (`get`).

🎙️ Y fijaos en el `where`. El usuario de la sesión va **dentro** de la consulta.
No leo el movimiento y luego miro de quién es, que es justo lo que se pierde en
el primer refactor. Lo ajeno ni se llega a leer.

🎥 Abre `db/schema.ts` en la **línea 139**, y luego en la **82**
(`soloLeerLoSuyo`).

🎙️ En la base, el importe es un `integer`. La regla del dinero llega hasta el
esquema. Y cada tabla tiene RLS de solo lectura, como red por si alguien llama a
la API de Supabase con su propia sesión.

🎥 Abre `db/client.ts` y `db/index.ts`.

🎙️ Y la conexión. Postgres en Supabase por su pooler, con `prepare: false`, que
es otra cicatriz: con sentencias preparadas funcionaba en local y fallaba en
Supabase de vez en cuando, porque el pooler reparte las consultas entre
conexiones. Y `server-only` en la primera línea convierte en error de build lo
que antes era una convención. Si alguien importa la base desde un componente de
navegador, no compila, porque metería la cadena de conexión en el bundle.

### 4.6 La seguridad ✂️

> 📚 **Del máster.** El módulo entero de *Seguridad*: OWASP Top 10 Web (2025), OWASP API Top 10 (2023), prácticas de codificación segura y metodologías de desarrollo seguro. Y de *Calidad*, el de Seguridad + ENV + OWASP. Si hay tiempo, enseña `lib/env.ts` en la **línea 142**, que valida las variables de entorno al arrancar y no deja levantar el servidor si falta una.

🎥 Abre `proxy.ts` y `lib/csp.ts` en la **línea 32**.

🎙️ Cada petición lleva una Content Security Policy con un nonce nuevo. Si alguien
consiguiera inyectar un script, no se ejecutaría. Las cookies son `httpOnly`, así
que ningún JavaScript puede leer el token. Pasé una auditoría completa contra el
OWASP Top 10 y el API Top 10, y está punto por punto en `docs/SECURITY.md`.

### 4.7 El juego por dentro ✂️

> 📚 **Del máster.** *Análisis de requisitos* y *Spec Driven Development* (los cursos tienen un esquema Zod que es su especificación, y el contenido que no la cumple no entra).

🎥 Abre `content/heroe/ahorro/01-fondo-de-emergencia.json` y al lado
`content/heroe/ahorro/FUENTES.md`.

🎙️ El nivel que acabo de jugar. Los cursos no son código, son JSON, así que se
revisan en una pull request, y si uno está mal escrito la CI lo rechaza. Y aquí
está el dato de los novecientos euros, con su fuente del INE apuntada.

🎥 Abre `src/infrastructure/repositories/heroe.repository.ts` en la **línea 248**
(`completarNivel`), y `src/infrastructure/repositories/transaccion.ts` en la
**línea 22**.

🎙️ Cuando terminas un nivel, el navegador solo manda tus respuestas. Las
estrellas las calcula el servidor. Y comprar en la tienda va con el mismo
candado por usuario de antes: sin él, dos clics muy seguidos gastaban dos veces
las mismas estrellas.

### 4.8 Los tests ⭐

> 📚 **Del máster.** *Calidad*, con Testing y Métricas, coverage y complejidad. Y *Ojos para los agentes*, porque Playwright también hace capturas para la regresión visual (`e2e/visual.spec.ts`).

🎙️ Más de mil quinientos tests, y en capas. Os enseño una de cada.

🎥 Abre `lib/__tests__/money.test.ts` en la **línea 48**.

🎙️ Unitarios, y este es de mis favoritos porque es de propiedades. No pruebo
cuatro casos a mano. fast-check genera miles de importes aleatorios y comprueba
que sumar y restar lo mismo te devuelve siempre al principio. Si hay un céntimo
que se pierde, lo encuentra.

🎥 Abre `db/testing.ts`.

🎙️ De integración, contra la base. Y sin mocks: un Postgres de verdad, compilado
a WebAssembly, que corre dentro del propio proceso con las migraciones reales.
Rápidos, y sin tocar Supabase.

🎥 Abre `src/infrastructure/repositories/__tests__/movimientos.repository.test.ts`
en la **línea 133**.

🎙️ Y prueban justo lo que os contaba: que no puedo usar, editar ni borrar nada de
otro usuario. Si alguien quita el usuario de un `where`, esto se pone en rojo.

🎥 Abre `src/presentation/components/Forms/GenericForm/__tests__/MoneyInput.test.tsx`.

🎙️ De componentes, con Testing Library: se escribe en el input como lo haría una
persona y se comprueba el entero que publica.

🎥 Abre `e2e/heroe.spec.ts` en la **línea 16**.

🎙️ Y de punta a punta con Playwright. Un navegador de verdad entra como invitado,
supera la primera lección de Ahorro, la que habéis visto, y comprueba que se abre
la siguiente.

🎥 En la terminal, lanza un fichero para que se vea en verde:

```bash
pnpm vitest run lib/__tests__/money.test.ts
```

🎙️ Dos cosas más que no son obvias. La suite entera corre dos veces, la segunda
con el reloj en Kiritimati, la zona horaria más adelantada del planeta, a UTC+14.
Es lo que caza una fecha que se ha guardado como instante y salta de día. Y la
cobertura va por niveles y por fichero: el núcleo del dinero y las fechas, al
100 %. Un umbral no se baja para que pase. Y una regla de equipo: un bug se
arregla escribiendo primero el test que lo reproduce y viéndolo en rojo.

### 4.9 Husky: el portero de cada commit ⭐

> 📚 **Del máster.** *Calidad en tiempos agénticos*: redes que no dependen de acordarse, ni de la persona ni de la IA.

🎥 Abre `.husky/pre-commit` y `lint-staged.config.mjs`.

🎙️ Antes de que un commit exista, Husky lanza dos cosas. ESLint sobre los
ficheros que entran en él, con `--fix` para lo que sabe arreglar solo. Y el
typecheck entero de TypeScript. Lo lento, los tests y el build, lo deja para el
CI, porque un commit no puede tardar lo que tarda la suite.

🎥 **Demo en directo.** Abre `src/presentation/components/Navbar.tsx` y añade
arriba del todo:

```ts
import { db } from '@/db'
```

Guarda y en la terminal:

```bash
git add src/presentation/components/Navbar.tsx
git commit -m "prueba"
```

Que se vea el error de ESLint y que el commit no se crea. Después, deshazlo:

```bash
git restore --staged src/presentation/components/Navbar.tsx
git restore src/presentation/components/Navbar.tsx
```

🎙️ Mirad. Un componente de la interfaz intentando hablar con la base de datos. Y
el commit no se crea, con un mensaje que dice por qué. La arquitectura no la
defiende mi memoria, la defiende el repositorio. Y además ESLint corta cualquier
función con complejidad cognitiva mayor de 15.

### 4.10 El pipeline ⭐

> 📚 **Del máster.** *Infraestructura y Cloud*, con DevOps y CI/CD y Cloud computing, y del *Ciclo de vida del desarrollo de software*, el flujo de ramas (cada cambio en su rama, PR a `develop`, release a `main`).

🎥 Abre `.github/workflows/calidad.yml` y ve parando en la **línea 50**, la
**114** y la **146**.

🎙️ Y en cada pull request a `develop`, GitHub Actions. Primero mira si la PR solo
toca documentación, y entonces se salta la parte cara. Si no, en orden: tipos,
lint, los tests con los umbrales de cobertura, toda la suite en Kiritimati y el
build de producción. Y en paralelo, una auditoría de dependencias que no admite
ni un aviso. Las acciones de GitHub van fijadas por su hash y no por su versión,
porque una etiqueta se puede mover y ejecutaría código que nadie ha revisado.

🎥 Cambia a la pestaña de GitHub con la PR #52 y enseña los checks en verde.

🎙️ Si algo está en rojo, no se puede mezclar: `develop` exige los tres checks.
Cuando se mezcla en `main`, Vercel lo despliega solo en producción. Y Dependabot
abre cada mes las actualizaciones agrupadas, que pasan por este mismo pipeline.

### 4.11 La IA ⭐

> 📚 **Del máster.** *Flujo de desarrollo con IA* (desarrollo en la era de los agentes, y contexto, capacidades y extensiones para agentes, que son justo `AGENTS.md`, las skills y el MCP), *Herramientas* (VS Code y Claude), *Multi-Agents* (los subagentes que investigaron los mundos en paralelo), *Prompting* (los prompts de los cursos en `docs/plans/PROMPT-CURSOS.txt`), *IA responsable* (revisión de cada cifra, aviso de que no es asesoramiento financiero y ninguna marca ni producto recomendado) y *Calidad en tiempos agénticos* (la IA propone y el repositorio decide).

🎥 Abre `AGENTS.md` y baja hasta **"Reglas duras"** y después hasta **"Trampas
de este repo"**.

🎙️ Y como esto es un máster de desarrollo con inteligencia artificial, lo
último. TeachCash está construido con Claude Code como compañero de equipo, pero
el criterio es mío, y está escrito aquí. Siete reglas duras que, si se rompen,
dan bugs de dinero. Las trampas que fallan en silencio, cada una con la historia
de cuando nos pasó. Y cada decisión con su porqué. Lo lee cualquier persona que
entre al proyecto, y lo lee la IA en cada sesión.

🎥 Abre `.claude/skills/` y luego `docs/plans/`.

🎙️ Le he escrito siete skills propias, como la del dinero o la de seguridad de
las Server Actions, que carga cuando la tarea las pide. Cada bloque grande
empezó con un plan, que veis aquí, y cada fase la revisaba yo antes del commit.
Los cursos se investigaron con Gemini Deep Research, los pasó a JSON Claude, y
cada cifra se revisa contra la fuente oficial. Pero con una regla: la IA propone
y el repositorio decide. Nada entra porque la IA diga que funciona. Entra porque
pasa Husky, los tests y el pipeline. Igual que si lo hubiera escrito yo.

### Las cicatrices (para que se note que es tuyo)

No hace falta contarlas todas. Mete dos o tres donde encajen, con tus palabras.
Son lo que distingue a quien ha construido algo de quien lo ha generado.

- **La app entera en Times New Roman.** Las clases de las fuentes iban en el
  `<body>` y los tokens se resolvían en `:root`. No había ningún error, solo se
  veía mal. Ahora hay un test de Playwright que lo vigila
  (`e2e/tipografia.spec.ts`).
- **`'100' + '50'` daba `'10050'`.** postgres-js devuelve las sumas como texto.
  Por eso todo agregado lleva `.mapWith(Number)`.
- **El pooler y las sentencias preparadas.** Funcionaba en local y fallaba en
  Supabase de vez en cuando. `prepare: false` en `db/client.ts`.
- **El generador que se saltaba pasos.** Un fichero con finales de línea de
  Windows hacía que Plop no encontrara dónde escribir, sin avisar. Por eso el
  repo es LF y el generador comprueba después lo que ha hecho.
- **La auditoría de seguridad.** Por la API REST de Supabase, un invitado podía
  saltarse las cuotas y llenar la base gratuita. Se cerró con RLS de solo
  lectura y quitando los permisos de escritura (migraciones 0007 a 0009), y hay
  un test que rompe si una tabla nueva nace abierta.
- **Las estrellas dobles.** Dos clics seguidos en la tienda gastaban dos veces.
  De ahí el candado por usuario.
- **El nivel que heredaba al anterior.** Al pulsar "Siguiente nivel", la lección
  nueva se abría en el minitest con las respuestas de la vieja. Se arregló
  montando el reproductor con la clave del nivel que pinta, y lo vigila
  `SiguienteNivel.test.tsx`.

---

## Cierre

🎥 Si te sobra tiempo, antes de la última diapositiva, treinta segundos con el
anexo del final de este guion.

🎙️ Y un apunte para el tribunal. TeachCash no es un proyecto al que se le ha
pegado lo aprendido. Cada módulo del máster tiene su sitio aquí, desde Clean
Architecture y el análisis de requisitos hasta OWASP, el CI/CD y el trabajo con
agentes. Y también lo que decidí no usar, como Sentry o un modelo de lenguaje en
producción, tiene su porqué.

🎥 Vuelve a la presentación, a la última diapositiva, la de **CONTINUE?** con el
QR.

🎙️ Al principio os he preguntado si podríais pagar novecientos euros mañana. Si
la respuesta fue que no, no es culpa vuestra, es que nadie os lo enseñó. Ahora
hay un sitio donde aprenderlo en tres minutos, jugando, con datos de verdad y
hecho como se hacen las aplicaciones de dinero de verdad. Está en producción en
www.teachcash.es, es gratis y no hace falta registrarse. Escanead el QR y probad
la primera lección. Vuestro héroe os está esperando. Muchas gracias.

---

## Anexo · Lo que he aplicado del máster

Esta tabla es para tenerla a mano. Si en el vídeo quieres un momento explícito
para esto, el mejor sitio es justo antes del cierre, en treinta segundos, con la
idea de que **TeachCash no es un proyecto al que se le ha pegado lo aprendido,
sino uno en el que cada módulo del máster tiene su sitio**.

| Módulo del máster | Dónde está en TeachCash | Qué enseñar |
|---|---|---|
| **IA en el proceso de desarrollo** | Todo el proyecto está hecho con un agente de IA como compañero | `AGENTS.md` y `docs/plans/` |
| **Ciclo de vida del desarrollo** | Planes, fases revisadas antes de cada commit, ramas, PR, CI y releases | El historial de PR en GitHub |
| **Análisis de requisitos** | Cada bloque empezó con un plan escrito (alcance, decisiones, lo que queda fuera) | `docs/plans/PLAN-V1.md` y `docs/plans/CAMINO-HEROE.md` |
| **Spec Driven Development** | Los planes como especificación, y el esquema Zod como contrato del contenido | `src/types/heroe.types.ts` y `pnpm heroe:validar` |
| **Paradigmas de programación** | Funciones puras e inmutables para el dinero, configuración declarativa para formularios y tablas, una factoría de hooks | `lib/money.ts`, `src/presentation/entidades/`, `createEntityHooks.ts` |
| **Buenas prácticas y principios de diseño** | Responsabilidad única por capa, dependencias hacia dentro, piezas genéricas en vez de duplicadas, comentarios que explican el porqué | `GenericForm`, `AppTable`, `EntityRepository` en `src/infrastructure/repositories/types.ts` |
| **Fundamentos de Clean Architecture** | Cuatro capas, con las fronteras impuestas por ESLint | `src/` y `eslint.config.mjs` |
| **Ejemplo y reto (préstamos, aprobación de gastos)** | El mismo patrón aplicado a un dominio de gastos reales | `movimientos.repository.ts` |
| **IA generativa y Prompting** | Investigación con Gemini Deep Research y conversión a JSON con Claude, con prompts versionados | `docs/plans/PROMPT-CURSOS.txt` |
| **IA responsable** | Fuentes oficiales para cada dato, revisión, aviso de contenido educativo y ninguna marca recomendada | `content/heroe/*/FUENTES.md` y `docs/investigación-heroe/REVISION-CIFRAS.md` |
| **Herramientas (VS Code, Claude)** | Claude Code dentro de VS Code durante todo el desarrollo | |
| **Diseño visual asistido por IA** | Skills de diseño, paleta de gráficos validada con un script, sistema de diseño propio | `.claude/skills/` y `app/globals.css` |
| **MVP con IA** | De la primera versión a producción con dominio propio | `docs/plans/PLAN-V1.md` |
| **Contexto, capacidades y extensiones para agentes** | `CLAUDE.md` y `AGENTS.md` como contexto, 7 skills propias, MCP de Supabase en solo lectura | `.claude/skills/` |
| **Multi-Agents** | Subagentes trabajando en paralelo, uno por mundo, para investigar y revisar cifras | `REVISION-CIFRAS.md` (lo cuenta) |
| **Testing** | Más de 1.500 tests: unitarios, de integración con Postgres real, de componentes, de propiedades y E2E | `lib/__tests__/money.test.ts`, `db/testing.ts`, `e2e/` |
| **Code smells, refactor y deuda** | Refactors con los tests escritos antes del corte (`AppTable` partido en piezas), y las decisiones abiertas apuntadas como deuda conocida | `AGENTS.md`, "Decisiones abiertas" |
| **Métricas, coverage y complejidad** | Cobertura por niveles y fichero (100 % en el núcleo), complejidad cognitiva máxima de 15 | `vitest.config.mts` y `eslint.config.mjs` |
| **Seguridad + ENV + OWASP** | Variables validadas al arrancar, sin secretos en el repo ni en el cliente | `lib/env.ts` y `.env.example` |
| **Documentación con IA** | Documentación partida por tarea y actualizada en el mismo commit que el código | `docs/` |
| **Usabilidad** | Teclado en todo, `aria` en lo dibujado, movimiento reducido respetado, contrastes validados | `globals.css`, bloque `prefers-reduced-motion` |
| **Calidad en tiempos agénticos** y **Ojos para los agentes** | Redes de seguridad para el código que escribe la IA (Husky, CI), y capturas automáticas para que el agente vea lo que hace | `.husky/pre-commit`, `e2e/visual.spec.ts` |
| **DevOps y CI/CD** | GitHub Actions en cada PR, Husky en cada commit, Dependabot y despliegue automático | `.github/workflows/calidad.yml` |
| **Cloud computing** | Serverless en Vercel y base gestionada en Supabase, en la misma región (París) | `docs/DESPLIEGUE.md` |
| **Bases de datos** | Postgres con migraciones, RLS, candados por usuario, un job de `pg_cron` y saldos derivados | `db/schema.ts`, `db/migrations/`, `transaccion.ts` |
| **OWASP Top 10 Web y API Top 10** | Auditoría completa, punto por punto | `docs/SECURITY.md` |
| **Prácticas de codificación segura** | Sesión verificada en cada Server Action, `userId` en cada `where`, Zod en la frontera, CSP con nonce | `sesion.ts`, `frontera.ts`, `lib/csp.ts` |
| **Uso de la IA en el desarrollo seguro** | Una skill propia para escribir Server Actions seguras y una skill de auditoría de seguridad | `.claude/skills/server-action-safety/` |
| **Desarrollo potenciado por IA** | Un proyecto full stack completo, de la interfaz a PostgreSQL, en producción | `www.teachcash.es` |
| **Comunicación y marca personal** | La portada pensada para Google, la presentación hecha con el propio producto y este vídeo | `app/page.tsx`, `/presentacion` |

### Lo que decidí no usar, y por qué

Esto también demuestra criterio, y si el tribunal pregunta, conviene tenerlo
claro.

**Sentry** (módulo de Observabilidad) se descartó por coste y por privacidad,
porque los errores de una app de dinero llevan importes y descripciones. En su
lugar hay logs saneados sin datos personales y eventos de seguridad
estructurados (`lib/log.ts`, `registrarEvento`).

**Contenedores** (módulo de Contenerización) no hacen falta en este despliegue,
porque Vercel ejecuta Next.js en serverless y Supabase gestiona la base. Si
algún día se autoaloja, el sitio de Docker estaría ahí.

**LangChain, LLMOps y OWASP LLM Top 10** se aplican a aplicaciones que llaman a
un modelo de lenguaje en producción, y TeachCash, a propósito, no lo hace. La IA
se ha usado para construir el producto y el contenido, pero ningún modelo genera
en directo lo que lee el usuario, porque en educación financiera un dato
inventado es un bug. Esa decisión es en sí misma de IA responsable.

**Tailwind** se retiró al adoptar Mantine: su `preflight` reescribe los estilos
base de todos los elementos y peleaba con los de Mantine por quién manda en un
`<button>`. Los estilos son CSS Modules con tokens.

**Una API REST** se descartó a favor de Server Actions: habría añadido un salto
de red contra la propia base y duplicado la comprobación de sesión en cada
endpoint.

---

## Consejos para la grabación

Graba **cada acto por separado** y júntalos al final. Si te trabas en el código,
solo repites ese trozo. Las diapositivas 1 a 3 grábalas varias veces: los primeros
treinta segundos deciden si el resto se escucha.

En las diapositivas 2 y 3, **deja los silencios** después de cada pregunta. Esas
pausas son las que hacen que el oyente conteste. Si las cortas en el montaje, la
pregunta se vuelve retórica y pierde la gracia.

En el código, **no leas el código en voz alta**. Señala la línea con el ratón y
cuenta la idea. Al tribunal le interesa por qué está así, no qué pone. Y habla
de decisiones: "lo hice así porque", "probé esto y lo descarté", "esto nos pasó".

La demo de Husky (4.9) ensáyala una vez antes de grabar, y comprueba al acabar
con `git status` que el árbol vuelve a estar limpio.

Si te pasas de tiempo, recorta primero el acto 3 y luego los bloques ✂️ del
acto 4. Los ⭐ son los que más pesan en la nota.
