# JobTycoon — plan de producción

Juego web 2D de faenas cooperativas. Se juega en solitario y desde el chat de TikTok LIVE. Título visible: **JobTycoon**. Interfaz y documentación en español.

El proyecto vive en https://github.com/CareZapato/JobTycoon. Ahí se guarda el código, esta documentación y cada versión. Un paso terminado es un commit en `main`.

La referencia pixel art marca composición y estilo. El primer pueblo es chico: unas casas, un comedor, un embarcadero precario y un galpón de pesca. No es un puerto industrial.

## Qué modelo hace qué

No conviene hacer todo con Opus. Opus cobra caro el texto largo y el relleno, y rehacer una pantalla o una hoja de sprites no se beneficia de ese modelo. Lo que sale caro de verdad es equivocarse en las reglas: la cola de la faena, el cobro, la cuenta de TikTok y las dependencias entre Pesca y Agua.

Opus trabaja en sesiones cortas, sobre un brief cerrado. El resto del código lo rellena otro modelo siguiendo el contrato que Opus dejó. Los PNG no los genera ningún modelo de código: se dibujan o se piden a un generador con `docs/art/asset-contract.md`.

| Paso | Quién lo programa | Qué se construye, en cristiano | Listo cuando |
|---|---|---|---|
| 1 | Modelo barato | Este plan y la lista de dibujos. Todavía no hay juego | Esos archivos están guardados |
| 2 | Opus | Lo mínimo jugable: guardar al jugador de TikTok, mover una caja de pescado por las mesas, pagarle, y un chat de mentira para probar `!turno` sin abrir un Live | Alguien de prueba cobra y, al cerrar y abrir el juego, sigue con sus fichas |
| 3 | Modelo barato | La pantalla: título, mesas de Pesca y los letreros «Viendo» y «Turno abierto». Con rectángulos de color, sin dibujos finales | Se ve la faena en vertical |
| 4 | Opus, solo si el paso 3 rompió las reglas | La mesa vacía, el ayudante automático y el cambio de puesto entre dos personas. Que una caja se pague una sola vez | Eso funciona y no se reescribe el resto |
| 5 | Modelo barato | La faena de Agua y la ampliación de Pesca (el lavado), copiando cómo ya funciona Pesca | Están en los datos del juego |
| 6 | Opus, corto | Revisar dos reglas finas: un bidón de agua no se vende y se gasta a la vez, y una mejora comprada en la web entra en el próximo turno | Hay una prueba de esas dos cosas |
| 7 | Modelo barato | La página del personaje: entrar con TikTok, gastar fichas, mejorar tareas y equipar un accesorio | Comprar algo no cambia el turno que ya está en curso |
| 8 | Opus, corto | Conectar el chat de verdad (TikFinity) y unir esa persona con la que entra por la web | El chat de mentira y el Live real hacen lo mismo |
| 9 | Quien dibuje, o un generador de imágenes | Los sprites. Opus no los dibuja | Las medidas coinciden con la lista |
| 10 | Modelo barato | Poner esos dibujos en el juego y el zoom de acercar una mesa | Cambiar un dibujo no obliga a tocar las reglas |

Cada paso se hace en un chat nuevo. El texto para pegar está en «Textos para pegar en cada chat», al final de este archivo. No se pega este documento entero ni el contrato de arte. No se le pide a ningún chat que pinte sprites.

Si hay que recortar, se recortan variantes visuales y recetas, no el ciclo insumo → turno → paga → pedido → cuenta que persiste.

## Visión

Los jugadores abastecen un pueblo a orillas de un río. La jugabilidad ocurre en la faena. Hay selector de faenas, sin mapa interactivo, sin construcción libre y sin simular cada vecino. El anfitrión puede mirar otra faena sin cambiar el puesto de nadie y sin mover el lugar donde entra el chat. La pantalla separa **Viendo** y **Turno abierto**. El anfitrión también puede trabajar, con la misma cuenta si vincula TikTok, o con un perfil local.

El progreso exterior va de persona con caja o saco, a carro y después a camión. Una faena puede sacar varios resultados según el insumo, el pedido y la última etapa que esté cubierta.

## Entrar a jugar y guardar la cuenta

El espectador juega desde el chat de su teléfono. No abre la web para el primer turno.

El primer `!turno` con identidad verificable hace las dos cosas en el mismo paso, sin otro comando y sin pantalla de registro:

1. Crea la cuenta si ese TikTok no existe, o la recupera si ya jugó.
2. Lo sienta en el siguiente puesto humano libre y le confirma el puesto en la superposición del juego.

La clave es el `userId` estable que entrega TikFinity. El `@usuario` y el apodo se guardan para los rótulos y se actualizan si cambian. Un cambio de nombre no abre otra cuenta. Un comentario repetido, un reintento del WebSocket o un evento sin `userId` no crean puesto ni cuenta. El evento sin identidad se descarta.

La escritura en SQLite ocurre en la misma transacción que la asignación del puesto. Al volver en otro Live, fichas, experiencia, cosméticos, tareas desbloqueadas y mejoras siguen ahí. Cada pueblo o partida guarda sus turnos aparte de la cuenta del jugador: la cuenta viaja con la persona, el estado de la línea se queda en la partida.

Comandos del piloto: `!turno`, `!caja`, `!cambio @usuario`, `!aceptar`, `!cuenta`. `!caja` suma una carga gratuita limitada por persona y por turno. Los regalos reales, si se leen, llegan desactivados por defecto y no dan fichas, skins ni XP al donante. Las fichas salen del trabajo.

### Web

En la web hay **Entrar con TikTok**. El modo personal también se puede usar con un perfil local, sin TikTok.

TikTok Login Kit devuelve un `open_id` distinto del `userId` del Live. Por eso el vínculo es explícito en los datos y automático para el jugador cuando se puede:

- Si el username de Login Kit coincide con una sola cuenta ya creada en un Live, se vinculan en ese login y entra directo a su personaje, con sus fichas.
- Si no coincide (nombre cambiado, o ninguna partida previa), la web pide el código de `!cuenta`. Ese comando genera un código corto, de un solo uso y de pocos minutos, asociado al `userId` del Live. Se muestra en la superposición junto a su nombre. Lo escribe una vez. Los siguientes ingresos son solo «Entrar con TikTok».
- El piloto incluye un login de prueba que imita ese vínculo, para jugar la web sin la aprobación de una app de TikTok. El OAuth real queda detrás de configuración.

Desde la ficha puede comprar con fichas, equipar cosméticos, ver lo acumulado y mejorar las tareas. No hay pago con dinero real. Una compra hecha con el turno ya abierto entra en el turno siguiente.

## Tareas por faena

Las tareas no son las mismas en todas las faenas. Cada una tiene su lista, y el jugador puede desbloquear y mejorar todas las de esa faena. Lo aprendido en Pesca no sube Agua.

Sentarse por `!turno` no exige tener la tarea desbloqueada: el Live no se traba. El desbloqueo y los niveles comprados en la web se copian al abrir el turno (snapshot). El turno en curso no cambia sus números a mitad de una pieza.

Cada tarea tiene tres mejoras, compradas por separado con fichas: **ritmo**, **calidad** y **consistencia**. Valores iniciales en configuración, topes incluidos:

- ritmo = `1 + 0.05 × nivel`, tope 2
- calidad = `1 + 0.04 × nivel`
- consistencia = `1 + 0.04 × nivel`
- la siguiente mejora de una stat cuesta `10 × (nivel + 1)` fichas
- desbloquear la siguiente tarea de la misma faena cuesta 25 fichas y 3 veces hecha la tarea anterior

| Faena | Tarea | Para qué | Desbloqueo |
|---|---|---|---|
| Pesca | Recibir | Mete el lote a la línea | Desde el primer turno |
| Pesca | Seleccionar | Separa tamaños | Después de Recibir |
| Pesca | Calibrar | Arma calibres | Después de Seleccionar |
| Pesca | Lavar | Salida lavada | Después de Calibrar, y con Pesca II ya abierta en el pueblo |
| Agua | Captar | Entra el agua cruda | Cuando Agua I está abierta |
| Agua | Tratar | La deja en condición de juego | Después de Captar |
| Agua | Despachar | Cierra el bidón | Después de Tratar |

La experiencia de la tarea sube al trabajar ese puesto. Mirar un puesto vecino da una fracción menor, configurable. El nivel general del personaje pide hitos en más de un oficio, no solo subir una faena. Al menos un accesorio cosmético se compra con fichas y se equipa en la ficha web.

## Flujo de la faena

1. Se abre un turno de pesca con un suministro inicial desde el río. La carga entra por la derecha del exterior y un portador la lleva a la puerta. El mismo lote aparece en el inventario interior.
2. El anfitrión puede jugar solo en Recepción y vender pescado entero a granel al comedor. La pesca inicial no necesita la planta de Agua.
3. La línea inicial es Recepción → Selección → Calibrado. Cada persona nueva ocupa el siguiente puesto humano libre. En operación normal, cada incorporación extiende la línea por el extremo de salida. Lo ya ocupado conserva su estado. Con pocos puestos siempre existe una salida básica.
4. El anfitrión puede contratar un ayudante con la caja de la empresa. Cubre el siguiente puesto, cobra por turno y rinde al 40 % de un humano principiante (valor configurable). Cuando un humano toma su mesa, el bot termina la pieza en curso y entrega el puesto. Dos jugadores pueden pedir `!cambio` y `!aceptar`: se aplica al terminar las piezas de ambas mesas.
5. Cada lote pasa por cola, estaciones activas, salida y entrega. Se vende una sola vez. Hay producto básico, seleccionado y calibrado, con cantidades, precio y calidad simples, y dos tallas. Si un puesto queda vacío a mitad de la cadena, se termina o se guarda el trabajo en curso y los lotes siguientes usan la última salida que la cadena activa todavía puede cubrir. No se reasignan humanos para tapar el hueco. La cola es FIFO y no se bloquea para siempre.
6. Al cumplir el pedido se pagan fichas (sueldo y bono), se acredita la experiencia de esa tarea y se guarda. La caja de la empresa y las fichas personales van separadas.
7. El pedido cumplido se nota en el pueblo. Los pedidos siguientes piden agua.

### Industrias del piloto

- **Pesca I** empieza abierta. La primera meta es el pescado del comedor.
- **Agua I** se abre con demanda del comedor, inversión de la caja y un hito simple de pedidos de Pesca I. Tres puestos: captación, tratamiento y despacho. Una sola persona puede cerrar el ciclo básico y entregar un bidón apto. Con más gente, el trabajo se reparte y rinde más. El agua cruda no se marca como potable. Es una abstracción de juego.
- **Pesca II** pide demanda, inversión, pedidos básicos, Agua I operativa y agua ya entregada. Agrega **Lavado** al final, con otra salida. El agua del lavado y el agua vendida al pueblo son asignaciones distintas: un bidón no se vende y se consume a la vez. Si falta agua, Lavado espera y el resto sigue vendiendo como antes.
- Las mejoras de categoría se compran o se activan cuando se cumplen las condiciones. Entrar a un turno habilita los puestos ya construidos. La cantidad de espectadores no construye puestos. Hay una configuración rápida de prueba y otra para un piloto de varios Lives. Sin dependencias circulares.
- Tope orientativo de 15 humanos por faena. Los cupos reales son los puestos habilitados. Si se llenan, hay cola.

## TikTok LIVE

Conector real a **TikFinity Desktop** en el PC del anfitrión, Event API por WebSocket local. Valor inicial `ws://localhost:21213/`. Hay que confirmar el contrato vigente de chat e identidad en https://tikfinity.zerody.one/es/tiktok/dapi antes de fijar los nombres de los campos. El punto de partida del adaptador es el `userId` estable, el `uniqueId`, el apodo, el texto del comentario y un id de mensaje para deduplicar.

El chat entra al mismo manejador que los controles locales. La superposición muestra conexión, reintentos y última actividad. Los controles del anfitrión no se exponen en una interfaz pública. Las confirmaciones salen en el juego, no hace falta escribir al chat.

El simulador local usa identidades de prueba y los mismos eventos. Simulador y conector real son dos entradas de una sola lógica. El README explica cómo conectar TikFinity, abrir la escena vertical en OBS o TikTok LIVE Studio, mandar `!turno` desde otro teléfono y ver el puesto. Tiene que quedar dicho qué se probó con eventos simulados y qué con un Live real.

## Cómo se ve

Pixel art 16 bits, estilo Super Nintendo: colores planos, siluetas geométricas, pocos tonos, contorno de 1 px, píxel nítido. Nada de 3D ni de texturas blandas.

Medidas, zoom, paleta y lista de hojas están cerrados en `docs/art/asset-contract.md`. Resumen para quien implemente la vista, sin redibujar nada:

- Lienzo lógico **288×512** (9:16, grilla de 16). Encabezado 64 px, exterior 112 px, interior 336 px.
- Escala de pantalla entera. En 1080×1920 se usa **3×** (864×1536). Sin suavizado.
- Zoom del interior: **Z=1** muestra toda la franja; **Z=2** recorta 144×168 px alineados a 8 y los estira al mismo rectángulo. El HUD no entra al zoom.
- Persona interior: celda **32×48**, hoja 128×384, pivote de pies (16, 46). Portador de perfil: celda **48×48**. Mesa: **96×64**.
- Un solo cuerpo. Gorro y delantal se recolorean. El bot es el mismo cuerpo con otros índices.
- Si el PNG no está, se dibuja un rectángulo del tamaño de esa celda y el juego sigue.

Ese contrato es la lista que se le pasa a un generador o a quien dibuje. No forma parte del brief de Opus y no se generan las imágenes en la sesión de código.

## Qué queda fuera del piloto

Un solo pueblo en el Live. Solo el anfitrión contrata bots y abre el turno. El modo personal está abierto desde el inicio.

Anotado para más adelante, sin construirlo: otros anfitriones piden un pueblo en un mundo compartido y haría falta antigüedad, turnos en ese mundo y experiencia en varios oficios. Tampoco entran expedientes, multirregión ni comercio global.

Roadmap, sin faenas vacías en la interfaz: madera, huerta, electricidad y frío, carnes, textil, alimentos procesados, logística, fabricación de vehículos (distinta de usar un camión), gas, minería, metalurgia, bebidas. Productos y recetas van por datos. Más adelante: dinero real, anuncios, buffs temporales y juego offline. Los cosméticos se canjean con fichas. Las aportaciones a la empresa son en fichas. Dejar un punto en los datos para inversiones de socios, sin repartos.

## Cómo abrir los chats

El paso 1 ya está hecho: es esta documentación, guardada en GitHub.

1. Clona https://github.com/CareZapato/JobTycoon y abre esa carpeta en Cursor.
2. Abre un chat nuevo. No sigas en el chat del paso anterior.
3. Elige el modelo que indica el paso, antes de pegar.
4. Copia solo el bloque de ese paso, en «Textos para pegar en cada chat».
5. Pégalo, adjunta la imagen solo si el bloque lo pide, y envía.
6. Prueba lo que dice la columna «Listo cuando». Si se cumple, haz commit en `main` y súbelo. El mensaje del commit lleva el número de paso.

El paso 9 no es un chat de Cursor. Es una generación de imágenes, hoja por hoja.

## Textos para pegar en cada chat

### Paso 2 — chat nuevo, modelo Opus

Adjunta la imagen de referencia. Es solo composición: el chat no tiene que redibujarla.

```text
Construye el núcleo de JobTycoon en este repositorio. Lee en JobTycoon-Prompt-Opus55.md solo estas secciones: Visión, Entrar a jugar y guardar la cuenta, Tareas por faena, Flujo de la faena e Industrias del piloto. No leas el contrato de arte entero.

Si el repo no tiene código, usa TypeScript, Vite, Canvas 2D, Node.js y SQLite. Una sola simulación sirve al juego solitario, al panel del anfitrión y a los comandos. Separa reglas, datos, almacenamiento, entradas y render. Tiene que arrancar en Windows sin servicios de pago y sin dibujos finales.

No generes imágenes ni prompts para un generador. En el canvas usa rectángulos: persona 32×48, mesa 96×64, lienzo 288×512, escala entera, sin suavizado.

Implementa en esta sesión:

- Al escribir !turno con un userId de TikTok, crea o recupera su cuenta y siéntalo en el mismo paso. Guarda antes de confirmar el puesto. El @usuario no es la clave.
- La línea de Pesca: Recepción, Selección y Calibrado. Con pocos puestos existe una salida básica. Una caja de pescado se vende una sola vez. La cola es FIFO. Si una mesa queda vacía, no pases a otra persona a tapar el hueco.
- La caja de la empresa va aparte de las fichas de cada jugador. Al cumplir el pedido se pagan fichas y experiencia de esa tarea. Al cerrar y abrir el juego, la cuenta sigue.
- Las tareas de cada faena, con ritmo, calidad y consistencia, y los costos escritos en el plan. El turno copia esos niveles al abrirse y no los vuelve a leer a mitad de una pieza.
- Un chat de mentira, con personas de prueba, para probar sin un Live. Más adelante el chat real usará el mismo lugar del código. Un mensaje repetido no hace el efecto dos veces. Comandos: !turno, !caja, !cambio, !aceptar, !cuenta.
- Un ayudante que rinde el 40 %, se paga con la caja de la empresa y suelta la mesa al terminar la pieza cuando entra una persona.
- Un README corto: cómo instalar en Windows, cómo correr el modo personal y cómo disparar un !turno de prueba.

No conectes todavía el chat real, ni la página del personaje, ni Agua, ni el lavado, ni el zoom. Deja sitio en los datos para eso. Incluye una prueba: entra un jugador, se crea su cuenta, completa un pedido, cobra, se reinicia el juego y conserva las fichas. Un segundo !turno del mismo userId no crea otra cuenta ni otro puesto.
```

### Paso 3 — chat nuevo, modelo barato

```text
Trabaja en este repositorio. No cambies las reglas de la simulación ni la cuenta del jugador.

Haz la pantalla vertical del juego, como la describe «Cómo se ve» en JobTycoon-Prompt-Opus55.md y las medidas de docs/art/asset-contract.md: lienzo 288×512, encabezado 64 px, exterior 112 px, interior 336 px, escala entera y sin suavizado.

Dibuja las mesas de Pesca (Recepción, Selección y Calibrado) como rectángulos de 96×64 y a las personas como rectángulos de 32×48. Muestra los letreros «Viendo» y «Turno abierto» por separado. No generes imágenes.

Al terminar, deja el juego arrancando en Windows y dime cómo verlo.
```

### Paso 4 — chat nuevo, modelo Opus, solo si el paso 3 rompió estas reglas

Si la mesa vacía, el ayudante y el cambio de puesto ya funcionan, no abras este chat.

```text
Revisa solo estas reglas. No reescribas la pantalla ni las cuentas.

- Si una mesa queda vacía, la caja sigue por la última salida que todavía se puede hacer. No muevas a otra persona para tapar el hueco.
- El ayudante rinde el 40 %, se paga con la caja de la empresa y suelta la mesa al terminar la pieza cuando entra una persona.
- Dos jugadores cambian de puesto con !cambio y !aceptar, cuando ambas terminan la pieza que tenían.
- Una caja se paga una sola vez.

Si ya funciona, no cambies código y dímelo.
```

### Paso 5 — chat nuevo, modelo barato

```text
Agrega la faena de Agua y la ampliación de Pesca, copiando cómo ya funciona Pesca. Los requisitos están en «Industrias del piloto» de JobTycoon-Prompt-Opus55.md.

Agua tiene tres puestos: captar, tratar y despachar. Pesca II agrega el lavado al final y solo se abre si Agua ya entregó. Los números van en configuración. No cambies la cuenta de TikTok ni generes dibujos.
```

### Paso 6 — chat nuevo, modelo Opus

```text
Revisa solo estas dos reglas y agrega una prueba. No reescribas la pantalla ni la página del personaje.

1. Un bidón de agua no se vende al pueblo y se gasta en el lavado a la vez. Si falta agua, el lavado espera y el pescado anterior se sigue vendiendo.
2. Una mejora comprada para el personaje entra al abrir el turno siguiente. El turno ya abierto no cambia sus números a mitad de una pieza.
```

### Paso 7 — chat nuevo, modelo barato

```text
Agrega la página del personaje, como dicen «Web» y «Tareas por faena» en JobTycoon-Prompt-Opus55.md.

Tiene que poder entrar con un TikTok de prueba, ver sus fichas, desbloquear y mejorar las tareas de cada faena, y equipar un accesorio pagado con fichas. Mejorar Pesca no mejora Agua. Una compra hecha con el turno ya abierto entra en el turno siguiente. No conectes todavía el Live real y no generes dibujos.
```

### Paso 8 — chat nuevo, modelo Opus

```text
Conecta el chat real de TikFinity por WebSocket local, en ws://localhost:21213/. Antes de fijar los nombres de los campos, confirma el contrato vigente en https://tikfinity.zerody.one/es/tiktok/dapi.

El chat real y el chat de mentira entran al mismo lugar del código. Un mensaje repetido no crea otro puesto ni paga dos veces. La cuenta del Live y la de la web se unen como está escrito en «Entrar a jugar y guardar la cuenta»: si el usuario coincide, se vinculan solos; si no, vale el código de !cuenta.

No reescribas la simulación ni la pantalla. En el README deja los pasos para conectar TikFinity y qué se puede probar sin un Live de verdad.
```

### Paso 9 — generador de imágenes, no es un chat de código

No abras un chat con Opus para esto. Abre el generador, adjunta la imagen de referencia y pide una hoja por vez. Cada pedido lleva la fila de ese archivo en `docs/art/asset-contract.md`: ruta, tamaño de la hoja, tamaño de la celda, filas, colores y la descripción. Guarda el PNG en la ruta que dice esa fila.

### Paso 10 — chat nuevo, modelo barato

```text
Sustituye los rectángulos por los PNG que ya están en la carpeta de assets, respetando docs/art/asset-contract.md. Agrega el zoom del interior: Z=1 muestra toda la faena y Z=2 acerca una mesa, con píxeles enteros. Si falta un PNG, deja el rectángulo de su tamaño. No cambies las reglas, las cuentas ni los pagos.
```
