# Contrato de arte — JobTycoon

Pixel art **16 bits, estilo Super Nintendo**: colores planos, silueta grande, contorno de 1 px, poca paleta, píxel nítido. Sirve para un generador de imágenes o para dibujar a mano. Ningún modelo de código pinta estos PNG ni escribe aquí prompts de generación.

El juego arranca sin estas hojas. Si falta un archivo, dibuja un rectángulo del tamaño de celda indicado. Sustituir una hoja no cambia el código: mismas rutas, mismas celdas, mismo pivote.

## Reglas de píxel

- Fondo transparente. Alfa solo 0 o 255. Sin antialiasing, sin degradados, sin blur, sin textura fotográfica.
- Contorno exterior `#10203F`. Luz de UI `#FFF0B8`. Como máximo **15 colores + contorno** por hoja, tomados de la paleta de su faena.
- Nada de texto, números ni letras dentro del PNG. Los rótulos los dibuja la interfaz.
- Un solo cuerpo de trabajador. Delantal y gorro son recolores de los índices de color marcados abajo, no otro dibujo.
- Los fotogramas de una misma fila comparten silueta y pivote. No se recentra el personaje entre frames.
- Exportar a **1×**. Prohibido entregar la hoja ya escalada.

## Paleta

| Uso | Hex |
|---|---|
| Contorno | `#10203F` |
| Piel | `#F2C39A` |
| Piel sombra | `#D4926A` |
| Pelo | `#3A2A28` |
| Tela oscura | `#2C3148` |
| Luz UI | `#FFF0B8` |

| Faena | Base | Medio | Claro |
|---|---|---|---|
| Pesca | `#176C72` | `#27B8A6` | `#7FE0C7` |
| Agua | `#204C87` | `#42A5D9` | `#A3EDFA` |
| Madera (futura) | `#68432E` | `#B77B42` | `#E5B777` |
| Huerta (futura) | `#355E3B` | `#6EA346` | `#C1DB77` |
| Electricidad (futura) | `#704626` | `#D99725` | `#F9D66A` |

Índices intercambiables del trabajador, para vestir sin redibujar:

| Índice | Pieza | Pesca | Agua | Ayudante bot |
|---|---|---|---|---|
| A | Gorro | `#C44848` | `#204C87` | `#6E7488` |
| B | Delantal | `#E2B13C` | `#42A5D9` | `#A8B0C0` |

El bot usa el mismo cuerpo y los mismos frames. Solo cambian A y B.

## Lienzo, escala y zoom

Vista vertical 9:16. Lienzo lógico **288 × 512** px. Entra exacto en una grilla de 16: 18 × 32 tiles.

| Franja | Y | Alto | Tiles |
|---|---|---|---|
| Encabezado | 0–63 | 64 | 4 |
| Exterior | 64–175 | 112 | 7 |
| Interior | 176–511 | 336 | 21 |

El exterior es cámara fija. La carga entra por la derecha y camina hacia la puerta.

Escala de pantalla **S**: el mayor entero tal que `288×S` y `512×S` caben en la ventana. Mínimo 2. En una captura 1080×1920 el valor es **3** (864×1536). Nunca escala fraccionaria. `imageSmoothingEnabled = false`.

Zoom de cámara **Z**, solo en el interior. El HUD no se escala.

| Z | Ventana de mundo | Efecto |
|---|---|---|
| 1 | 288 × 336, todo el interior | Vista de la línea |
| 2 | 144 × 168, origen múltiplo de 8 | Un puesto, manos y producto legibles |

Cada píxel de mundo ocupa `S×Z` píxeles físicos enteros. El origen del recorte se alinea a 8 px para que el contorno no quede entre dos píxeles. No hay zoom 1.5 ni desplazamiento subpíxel.

A Z=1 y S=3, una persona de 32×48 se ve a 96×144 px físicos y una mesa de 96×64 a 288×192. A Z=2 esos tamaños se duplican y el puesto llena la franja.

## Hojas del piloto

Cuatro fotogramas por ciclo. Duración: caminar **120 ms**, trabajo de mesa **180 ms**, idle **240 ms**. Fila única de izquierda a derecha. Sin separación entre celdas.

Pivote de personas: centro de los pies. El número es la distancia desde la esquina superior izquierda de la celda.

### Personas

| Archivo | Hoja | Celda | Filas | Pivote |
|---|---|---|---|---|
| `assets/characters/worker_interior.png` | 128×384 | 32×48 | 8 × 4 frames | (16, 46) |
| `assets/characters/carrier_left.png` | 192×240 | 48×48 | 5 × 4 frames | (24, 46) |
| `assets/characters/overlays_cargo.png` | 64×80 | 16×16 | 5 objetos | (8, 14) el agarre |

`worker_interior.png`, de arriba abajo:

1. Idle de frente, brazos bajos.
2. Recibir: manos al frente, toman la carga.
3. Apoyar: manos bajan la carga a la mesa.
4. Seleccionar: mano sobre la bandeja.
5. Calibrar: mano en la balanza.
6. Lavar: manos en el chorro.
7. Accionar agua: mano en la válvula.
8. Reserva. Misma silueta idle, sin usar en el piloto.

`carrier_left.png`, perfil hacia la izquierda:

1. Caminar.
2. Agacharse y levantar.
3. Caminar con carga a dos manos.
4. Dejar la carga en la puerta.
5. Caminar con saco al hombro.

El cuerpo del portador puede espejarse si algún día camina a la derecha. La carga **no** se espeja: va en `overlays_cargo.png` y se dibuja después, en el punto de agarre del frame. Puntos de agarre, en px de la celda 48×48, frame 0 a 3:

| Fila | Manos (x, y) por frame |
|---|---|
| Caminar | sin carga |
| Levantar | (30, 28), (26, 24), (22, 18), (20, 16) |
| Cargar | (18, 20), (18, 20), (18, 19), (18, 20) |
| Dejar | (16, 22), (14, 26), (12, 30), (12, 34) |
| Saco | hombro (28, 14) en los cuatro frames |

Objetos de `overlays_cargo.png`, una celda cada uno: cajón vacío, cajón lleno, saco, bidón vacío, bidón lleno.

### Puestos y máquinas

Celda de mesa **96×64**. El tablero ocupa el tercio inferior; el trabajador se ancla en (48, 28) de la mesa, pies sobre el borde trasero. Máquinas animadas en hoja aparte, 4 frames, ancladas al punto indicado.

| Archivo | Tamaño | Notas |
|---|---|---|
| `assets/stations/pesca_recepcion.png` | 96×64 | Dos cubetas de pescado |
| `assets/stations/pesca_seleccion.png` | 96×64 | Dos bandejas, talla chica y grande |
| `assets/stations/pesca_calibrado.png` | 96×64 | Bandeja y balanza |
| `assets/stations/pesca_lavado.png` | 96×64 | Pileta. Solo cuando Pesca II existe |
| `assets/stations/agua_captacion.png` | 96×64 | Reja y agua cruda |
| `assets/stations/agua_tratamiento.png` | 96×64 | Filtro |
| `assets/stations/agua_despacho.png` | 96×64 | Dos bidones |
| `assets/stations/maquinas.png` | 256×192 | 4 columnas × 4 filas, celda 64×48. Filas: cinta recta, curva, válvula, chorro. 4 frames por fila |
| `assets/stations/cinta.png` | 32×32 | Tramo recto. La curva es la celda de `maquinas.png` |

Anclas de máquina sobre la mesa, desde la esquina de la mesa: cinta (80, 24), válvula (70, 16), chorro (48, 8).

### Producto

Forma distinta además del color. El pescado chico no es el grande reescalado.

| Archivo | Hoja | Celda | Contenido, en orden |
|---|---|---|---|
| `assets/items/pescado.png` | 96×32 | 24×16 | chico crudo, chico seleccionado, grande crudo, grande seleccionado |
| `assets/items/cajones.png` | 64×32 | 32×32 | vacío, lleno a granel, lleno calibrado, lleno lavado |
| `assets/items/bidones.png` | 64×32 | 16×32 | vacío, crudo, tratado, de despacho |
| `assets/items/marcas.png` | 32×16 | 16×16 | icono de talla S, icono de talla L |

Agua cruda y agua tratada se distinguen por el icono de la etiqueta (ola turbia / gota lisa), no solo por el azul.

### Exterior y pueblo

| Archivo | Tamaño | Contenido |
|---|---|---|
| `assets/world/suelo.png` | 16×16 × 4 en hoja 64×16 | camino, vereda, agua, piso de galpón |
| `assets/world/galpon_pesca.png` | 144×80 | Fachada con hueco de puerta en x=8, y=32, hueco 32×48 |
| `assets/world/galpon_agua.png` | 144×80 | Igual, paleta de agua |
| `assets/world/puerta.png` | 64×48 | 2 frames de 32×48: cerrada, abierta |
| `assets/world/carro.png` | 64×32 | Progreso. No hace falta en el primer Live |
| `assets/world/camion.png` | 96×48 | Igual |
| `assets/world/pueblo.png` | 288×112 | Ribera, camino y embarcadero. Sin personajes |
| `assets/world/hitos.png` | 192×64 | 6 celdas de 64×64: casa apagada, casa con luz, comedor cerrado, comedor abierto, punto de agua seco, punto de agua activo |

Los vecinos del pueblo son el mismo `worker_interior` idle recoloreado, a escala 1, sin hoja nueva.

### Interfaz

Iconos **16×16**, hoja `assets/ui/icons.png` de **128×32** (8 × 2). Orden: pedido, caja, agua, ficha, XP, mejora, conexión, puesto, candado, alerta. El resto de celdas queda vacío. Una fuente de mapa de bits 8×8, `assets/ui/font.png`, 16 columnas por el ancho que hagan los glifos usados (dígitos, letras del HUD y `!`). Si el texto va en HTML sobre el canvas, la fuente puede esperar: los iconos no.

## Manifiesto

`assets/manifest.json` lista cada archivo con `path`, `sheet`, `cell`, `columns`, `rows`, `pivot` y `animations`. Un script compara esas medidas con el PNG real y nombra el archivo que no coincide. El piloto marca como opcionales `pesca_lavado`, `carro`, `camion` y `font`. Lo demás del piloto, si se quiere el arte puesto, tiene que cumplir la tabla. El rectángulo de respaldo usa el `cell` de esta tabla aunque el PNG no esté.

## Fuera del piloto

No dibujar todavía madera, huerta, electricidad, carnes, textil ni vehículos fabricados. Esas faenas reutilizan persona, cinta, cajón y la celda de mesa 96×64 con otra paleta.
