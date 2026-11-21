# Guion del vídeo de TeachCash

Un vídeo de **12 a 15 minutos** en cuatro actos, como un juego con sus fases.
Primero la presentación, que engancha con el problema. Después la web desde
una ventana de incógnito, como la vería cualquiera. Luego se juega un poco. Y al
final se abre el capó y se enseña el código, que es donde el tribunal va a mirar
con lupa.

Cada bloque tiene lo que se ve en pantalla (🎥) y lo que se dice (🎙️). Lo que
se dice no es para leerlo palabra por palabra, es una base para contarlo con tus
palabras. Las rutas de código llevan la línea exacta a la que hay que ir.

| Acto | Qué | Duración |
|---|---|---|
| 1 | La presentación | 4 o 5 min |
| 2 | La portada, desde incógnito | 1 min y medio |
| 3 | Jugar y usar la app | 3 min |
| 4 | El código por dentro | 5 o 6 min |
| | Cierre | 30 s |

---

## Antes de grabar

Ten abiertas tres cosas, cada una en su sitio, para no perder tiempo buscando
durante la grabación.

**Una ventana normal** con `www.teachcash.es/presentacion`, a pantalla completa
(tecla **F**). Si quieres ver tus notas mientras hablas, la tecla **N** las saca
abajo, pero apágalas antes de pasar de diapositiva para que no salgan en el
vídeo.

**Una ventana de incógnito** sin abrir todavía. Así se ve TeachCash como lo ve
alguien que llega por primera vez, sin sesión y con la pantalla de carga.

**VS Code** con el proyecto abierto, el explorador de ficheros a la izquierda y
la letra un poco más grande de lo normal (Ctrl + `+` dos veces) para que se lea
en el vídeo. Deja abierta también una terminal integrada.

**Y una pestaña de GitHub** con la PR #52 (la de la presentación), que tiene los
checks del CI en verde. Sirve para enseñar el pipeline sin esperar a que corra.

---

## Acto 1 · La presentación

🎥 **Diapositiva 1, la pantalla de título.** El héroe en su isla, respirando.

🎙️ Hola, soy Jose Recatalá y este es TeachCash, mi Trabajo de Final de Máster en
The Big School. TeachCash es educación financiera al alcance de cualquiera, pero
no en forma de curso aburrido, sino de videojuego a píxel. Y antes de nada, un
detalle. Esta presentación no está hecha en PowerPoint. Es una página más de la
aplicación, hecha con los mismos componentes del juego. Este héroe que veis es
el de verdad, y nos va a acompañar todo el vídeo.

🎥 **Diapositiva 2, el problema.**

🎙️ Empiezo con una pregunta. ¿Quién os enseñó a manejar el dinero? A mí, nadie.
Y no es solo cosa mía. Según el INE, el 36,4 % de la gente en España no podría
pagar un gasto imprevisto con sus ahorros. Cuatro de cada once huchas, vacías.

🎥 **Diapositiva 3, el elefante en la habitación.**

🎙️ En el colegio aprendimos ecuaciones, pero no qué es el TIN, la TAE o el IPC,
ni a leer una factura. La falta de educación financiera de los jóvenes es el
elefante en la habitación que nadie señala, y es la causa de que no sepamos
gestionar nuestro patrimonio. TeachCash existe para señalarlo.

🎥 **Diapositiva 4, la idea.** Las tres cartas y el héroe cruzando la pantalla.

🎙️ La idea es sencilla. Si no lo aprendimos en clase, lo aprendemos jugando. Y
se apoya en tres palabras. Interactivo, porque aquí se practica. Veraz, porque
todas las cifras son de España y salen de fuentes oficiales. Y lúdico, porque
aprender tiene que apetecer.

🎥 **Diapositivas 5 y 6, los mundos.** El héroe saltando de planeta en planeta.

🎙️ El juego tiene cuatro mundos, cada uno un planeta. Salud financiera, Ahorro,
Inversión, y Deuda y crédito. Treinta y seis niveles y ciento ocho estrellas en
juego. Y están todos abiertos desde el principio, empiezas por el que más te
preocupe.

🎥 **Diapositivas 7, 8 y 9, el camino, los jefes y el combate.**

🎙️ Dentro de cada mundo hay un camino. Lecciones de tres o cuatro minutos con un
minitest, prácticas con casos reales, y arriba del todo, el jefe. Cada mundo
tiene el suyo, la Niebla Financiera, el Tragaperras, el Oráculo de Humo y el
Marqués del Mínimo. Y lo bonito es que cada golpe que le das es una idea que has
aprendido. Lo que aprendes es literalmente tu arma.

🎥 **Diapositiva 10, la tienda.** Aquí puedes pulsar un par de casillas del
probador en directo, que funciona de verdad, y darle a "Todo de oro".

🎙️ Las estrellas sirven para algo. En la tienda equipas a tu héroe, en cuero,
hierro u oro. Y no llegan para todo, así que toca elegir, que, pensándolo bien,
también es educación financiera.

🎥 **Diapositiva 11, tu héroe crece contigo.**

🎙️ Todo se junta en el Cuadro de mando, con siete estadísticas. Los cursos suben
cuatro de ellas, pero Riqueza y Constancia solo suben si a tu dinero de verdad
le va bien. El juego se cruza con tu vida.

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

🎙️ La portada está pensada también para Google. Se pinta en el servidor, tiene
datos estructurados y los cursos tienen su página pública. Pero lo importante es
que se entiende de un vistazo qué es esto y apetece jugar.

🎥 Pulsa **Jugar gratis**.

🎙️ Y ahora la magia. Sin registrarme, sin email, sin nada. Al pulsar, nace una
sesión de invitado en el momento, protegida con un CAPTCHA invisible de
Cloudflare. Dura cuatro días, y si me gusta, creo la cuenta y no pierdo nada.

---

## Acto 3 · Jugar y usar la app

🎥 **El mapa de mundos.** Elige **Ahorro**.

🎙️ Este es el mapa. El héroe corre al mundo que elijo. Entro en Ahorro.

🎥 **El camino.** Pulsa el primer nivel y juégalo. Lee un poco la lección (sin
leerla entera), haz el minitest y falla una a propósito para que se vea la
explicación del error.

🎙️ Una lección corta, con un minitest al final. Y fijaos, si fallo, me explica
por qué. Eso es lo que de verdad enseña. Y algo importante por dentro, quien
corrige es el servidor, no el navegador. Las estrellas valen lo que dicen.

🎥 Termina el nivel y enseña las estrellas y cómo se abre el siguiente nivel.

🎥 **La tienda.** Compra una pieza y equípala. Que se vea la animación del
estreno.

🎙️ Con las estrellas me compro una pieza, y el héroe la estrena.

🎥 **El Cuadro de mando** (la portada con sesión, `/`). Pasa el ratón por el
héroe para que salgan los bocadillos de cada pieza, y enseña el radar.

🎙️ Este es mi Cuadro de mando. Mi héroe con su equipo y sus siete estadísticas.

🎥 **Gestión de patrimonio.** Abre el menú lateral (la pestaña de la izquierda) y
entra en Gestión de patrimonio. Elige un patrimonio inicial, por ejemplo 1.500 €,
y anota un gasto de supermercado. Vuelve a Inicio y enseña que el saldo y el
gráfico han cambiado.

🎙️ Y el otro módulo. Le digo con cuánto empiezo, anoto un gasto y la portada se
actualiza sola. Todo lo que veis aquí, el saldo, los gráficos, se calcula desde
los movimientos, no se guarda en ningún sitio. Así nunca puede mentir.

---

## Acto 4 · El código por dentro

Este es el acto más importante para el tribunal. La idea es contar **un hilo**,
no hacer un recorrido por carpetas. El hilo es seguir un gasto desde que lo
escribo en la pantalla hasta que se guarda en la base, y de camino enseñar las
decisiones de las que estoy orgulloso.

### 4.1 La estructura y el contrato

🎥 En el explorador de VS Code, despliega `src/` y enseña las cuatro carpetas.

🎙️ La aplicación sigue Clean Architecture en cuatro capas. `types`, con los
contratos. `infrastructure`, los repositorios, que son el único sitio que habla
con la base de datos. `application`, con las Server Actions, que son la
frontera con el navegador. Y `presentation`, la interfaz.

🎥 Abre `eslint.config.mjs` en la **línea 59**.

🎙️ Y esto no es una convención de buena fe. ESLint impide que una capa importe
de la que no debe. Si un componente intenta hablar con la base de datos, el
commit no se crea.

🎥 Abre `AGENTS.md` y baja hasta **"Reglas duras"**.

🎙️ Y este fichero es el contrato del proyecto. Siete reglas duras que, si se
rompen, dan bugs de dinero, las trampas que fallan en silencio y cada decisión
tomada con su porqué. Lo lee cualquier persona que entre al proyecto, y lo lee
también la IA en cada sesión. Luego vuelvo a esto.

### 4.2 El viaje de un gasto, de la pantalla a la base

🎥 Abre `src/presentation/entidades/movimientos/formularios.ts`, **línea 36**.

🎙️ Este es el formulario de un movimiento, y fijaos en que no hay JSX. Los
formularios y las tablas se **declaran**, y un formulario genérico los pinta. Y
el importe es de tipo `money`, nunca `number`.

🎥 Abre `src/presentation/components/Forms/GenericForm/MoneyInput.tsx`.

🎙️ Porque el dinero en esta app es sagrado. `MoneyInput` lee lo que escribes
como texto y lo convierte a un entero en céntimos. Nunca un decimal.

🎥 Abre `lib/money.ts` en la **línea 61**, y luego en la **131**.

🎙️ Aquí está el porqué. En coma flotante, 0,1 más 0,2 no da 0,3. Así que todo
importe es un entero en céntimos, y solo se convierte a euros en el último paso,
al pintarlo. Y si alguien intenta sumar dos monedas distintas, esto lanza un
error. Y `allocate` reparte un importe en partes sin perder ni un céntimo.

🎥 Abre `src/application/actions/entity.actions.ts` en la **línea 96**
(`createEntity`) y luego `src/application/actions/sesion.ts` en la **línea 18**.

🎙️ Cuando guardo, el navegador llama a una Server Action. No hay API REST, y eso
es una decisión. Cada Server Action es un endpoint público, así que lo primero
que hace es comprobar la sesión. Y no se fía de la cookie. Verifica la firma del
token y además pregunta a la base si esa sesión sigue abierta, para que cerrar
sesión cierre de verdad.

🎥 Abre `src/application/actions/frontera.ts`.

🎙️ Todo lo que llega del cliente pasa por Zod antes de tocar nada. Ids, filtros,
páginas. El cliente nunca es de fiar.

🎥 Abre `src/infrastructure/repositories/movimientos.repository.ts` en la
**línea 121** y luego en la **204**.

🎙️ Y aquí llegamos a la base. Fijaos en que el `userId` de la sesión va dentro
del `where` de cada consulta. No se lee el dato y luego se comprueba de quién
es. Se filtra en la propia consulta, así que lo ajeno ni se llega a leer.

🎥 Abre `db/schema.ts` en la **línea 139**.

🎙️ Y en la base, el importe es un `integer`. La regla del dinero llega hasta el
esquema.

### 4.3 La seguridad

🎥 Abre `proxy.ts` y `lib/csp.ts` en la **línea 32**.

🎙️ Cada petición lleva una Content Security Policy con un nonce nuevo. Si alguien
consiguiera inyectar un script, no se ejecutaría. Las cookies son `httpOnly`, y
en Supabase todas las tablas tienen RLS de solo lectura, así que la API pública
no sirve ni para leer lo ajeno ni para escribir nada. Pasé una auditoría completa
contra OWASP Top 10, y está todo documentado en `docs/SECURITY.md`.

### 4.4 El juego por dentro

🎥 Abre `content/heroe/ahorro/01-fondo-de-emergencia.json` y al lado
`content/heroe/ahorro/FUENTES.md`.

🎙️ Los cursos no son código, son JSON. Así se revisan en una pull request, y si
uno está mal escrito, la CI lo rechaza. Y cada dato tiene su fuente oficial
apuntada en este fichero.

🎥 Abre `src/infrastructure/repositories/heroe.repository.ts` en la **línea
248** (`completarNivel`).

🎙️ Cuando terminas un nivel, el navegador solo manda tus respuestas. Las
estrellas las calcula el servidor. Si alguien manipula el navegador, no se
regala estrellas.

🎥 Abre `src/infrastructure/repositories/transaccion.ts` en la **línea 22**.

🎙️ Y un detalle fino. Comprar en la tienda va con un candado por usuario dentro
de la transacción. Sin él, dos clics muy seguidos gastarían dos veces las mismas
estrellas.

🎥 Abre `src/presentation/components/Pixel/sprites.ts` en la **línea 190**.

🎙️ Y esto me encanta. Todo el pixel art es código. Cada letra es un color de la
paleta. No hay ni una sola imagen en todo el proyecto, así que no pesa, sigue el
modo oscuro y la presentación que habéis visto está hecha con esto mismo.

### 4.5 Los tests

🎥 Abre `lib/__tests__/money.test.ts` en la **línea 48**.

🎙️ Más de mil quinientos tests. Este es uno de mis favoritos. Es un test basado
en propiedades. No pruebo cuatro casos a mano, fast-check genera miles de
importes aleatorios y comprueba que las reglas del dinero se cumplen siempre.

🎥 Abre `db/testing.ts`.

🎙️ Y los tests de base de datos no usan un mock. Corren contra un Postgres de
verdad, compilado a WebAssembly, dentro del propio proceso y con las migraciones
reales. Rápidos, y sin tocar Supabase.

🎥 Abre `src/infrastructure/repositories/__tests__/movimientos.repository.test.ts`
en la **línea 133**.

🎙️ Y estos prueban justo lo que os contaba antes. Que no se puede usar, editar
ni borrar nada de otro usuario.

🎥 En la terminal, lanza un fichero de tests para que se vea en verde:

```bash
pnpm vitest run lib/__tests__/money.test.ts
```

🎥 Abre `e2e/heroe.spec.ts` en la **línea 16**.

🎙️ Y por encima, tests de punta a punta con Playwright. Un navegador de verdad
entra como invitado, supera la primera lección y comprueba que se abre la
siguiente.

### 4.6 El pipeline

🎥 Abre `.github/workflows/calidad.yml` en la **línea 114**.

🎙️ Y nada de esto depende de acordarse. En cada commit, Husky pasa ESLint y los
tipos. Y en cada pull request a `develop`, GitHub Actions pasa tipos, lint, los
tests con umbrales de cobertura, toda la suite en otro huso horario para cazar
errores de fechas, el build y una auditoría de dependencias.

🎥 Cambia a la pestaña de GitHub con la PR #52 y enseña los checks en verde.

🎙️ Si algo está en rojo, no se puede mezclar. Y cuando se mezcla en `main`,
Vercel lo despliega solo en producción. Todo el despliegue está contado en
`docs/DESPLIEGUE.md`.

### 4.7 La IA

🎥 Abre la carpeta `.claude/skills/` y luego `docs/plans/`.

🎙️ Y como este es un máster de desarrollo con inteligencia artificial, lo
último. TeachCash está construido con Claude Code como compañero de equipo. Le
he escrito siete skills propias, como la del dinero o la de seguridad de las
Server Actions, que carga cuando la tarea las pide. Cada bloque grande empezó
con un plan escrito con la IA, que veis aquí. Los cursos se investigaron con
Gemini Deep Research y los pasó a JSON Claude. Pero con una regla, la IA propone
y el repositorio decide. Nada entra porque la IA diga que funciona, entra porque
pasa los tests y el pipeline.

---

## Cierre

🎥 Vuelve a la presentación, a la última diapositiva, la de **CONTINUE?** con el
QR.

🎙️ Y esto es TeachCash. Un juego para aprender a manejar el dinero, hecho como se
hacen las aplicaciones de dinero de verdad. Está en producción en
www.teachcash.es, es gratis y no hace falta registrarse. Si queréis, escanead el
QR y probad la primera lección. Vuestro héroe os está esperando. Muchas gracias.

---

## Consejos para la grabación

Graba **cada acto por separado** y júntalos al final. Si te trabas en el código,
solo repites ese trozo.

En el código, **no leas el código en voz alta**. Señala la línea con el ratón y
cuenta la idea. Al tribunal le interesa por qué está así, no qué pone.

Si un tramo se alarga, el que se puede recortar es el acto 3. El acto 4 es el
que más pesa en la nota.
