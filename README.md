# Pong – modo local y multijugador cliente-servidor en red LAN

Proyecto Integrador – Primer Nivel (UIDE). Juego Pong en Python con pygame, con dos modos:

- **Modo local:** dos jugadores en el mismo computador (`juego.py`).
- **Modo multijugador:** arquitectura cliente-servidor con sockets TCP en red LAN (`server.py` y `client.py`).

Autoras: Samantha Orna y Kamila Galindo (paralelo B).

## Cómo ejecutarlo

Requisitos: Python 3.10 o superior y pygame (`pip install pygame`).

**Modo local**

    python juego.py

Muestra un menú (`1. Jugar`, `2. Salir`); si la opción no es 1 ni 2 avisa «Opción inválida» y la vuelve a pedir.
Con `1` pide los nombres y empieza la partida. Gana quien llega primero a 5 puntos. Pong se juega hasta ese
puntaje, por eso siempre hay un ganador y no existe el empate.

| Acción | Jugador 1 | Jugador 2 |
|---|---|---|
| Mover la paleta | `W` / `S` | flecha arriba / flecha abajo |
| Emotes (¡Jaja!, ¡Wow!, ¡GG!, ¡Uy!) | `1` `2` `3` `4` | `7` `8` `9` `0` |

`R` inicia la revancha y `ESC` vuelve al menú. Si un jugador manda un emote antes de que pase 1 segundo desde
el anterior, aparece un aviso en rojo con la jugada inválida.

**Modo multijugador (dos máquinas virtuales en la misma red)**

1. En la VM 1 (servidor): `python server.py` (puerto 5000 por defecto). La pantalla muestra la IP del servidor.
2. En la VM 2 (cliente): `python client.py IP_DEL_SERVIDOR`.
3. Si no conecta, permite el puerto 5000 en el firewall de la VM del servidor.

El servidor usa `W` / `S` y el cliente las flechas; los dos usan `1` `2` `3` `4` para los emotes.

## Organización del código

| Archivo | Qué contiene |
|---|---|
| `game_logic.py` | Toda la lógica en funciones, sin `input`, `print`, pygame ni red. El estado de la partida vive en **un diccionario**. |
| `juego.py` | Solo el menú y la interacción (teclado y pantalla) del modo local. Importa las funciones de `game_logic.py`. |
| `server.py` | Servidor: crea el socket, espera al cliente, recibe su jugada y envía el estado. Usa **las mismas funciones** de `game_logic.py`. |
| `client.py` | Cliente: se conecta al servidor, envía la jugada y muestra el estado recibido. |
| `interfaz.py` | Dibujo de la pantalla con pygame: fondo negro, paletas de colores, pelota blanca, marcador y emotes de texto. |

Las funciones que sirven para los dos jugadores son una sola: reciben `jugador` (1 o 2) como parámetro.
Los controles de cada jugador están en el diccionario `CONTROLES` de `juego.py`.

## Tabla de funciones

| Función | Archivo | Recibe | Devuelve | Diagrama de la Fase 2 |
|---|---|---|---|---|
| `crear_estado` | game_logic.py | nombre1, nombre2 | diccionario con el estado | DF1 (inicio de la partida) |
| `reiniciar_partida` | game_logic.py | estado, con_intro | nada (modifica el estado) | DF1 (inicio y revancha) |
| `iniciar_cuenta` | game_logic.py | estado | nada | DF1 |
| `sacar_pelota` | game_logic.py | estado, dirección | nada | DF1 |
| `limpiar_nombre` | game_logic.py | texto, valor por defecto | nombre limpio (texto) | DF2 (validación) |
| `validar_movimiento` | game_logic.py | estado, jugador, dirección | `(ok, motivo)` | DF2 (formato y reglas) |
| `mover_paleta` | game_logic.py | estado, jugador, dirección | `(ok, motivo)` | DF1 y DF2 |
| `validar_emote` | game_logic.py | estado, jugador, número | `(ok, motivo)` | DF2 (formato y reglas) |
| `enviar_emote` | game_logic.py | estado, jugador, número | `(ok, motivo)` | DF2 |
| `colisiona_con_paleta` | game_logic.py | estado, jugador | `True` o `False` | DF1 |
| `rebotar_en_paleta` | game_logic.py | estado, jugador | nada | DF1 |
| `mover_pelota` | game_logic.py | estado | nada | DF1 (ciclo de la partida) |
| `anotar_punto` | game_logic.py | estado, jugador | nada | DF3 (marcador) |
| `determinar_ganador` | game_logic.py | estado | 0 (nadie), 1 o 2 | DF3 (fin de la partida) |
| `actualizar_temporizadores` | game_logic.py | estado | nada | DF1 |
| `avanzar_fase` | game_logic.py | estado | nada | DF1 (cuenta regresiva) |
| `actualizar` | game_logic.py | estado | nada | DF1 (un cuadro de la partida) |
| `estado_publico` | game_logic.py | estado | diccionario para la pantalla y la red | DF1 (mostrar el estado) |
| `validar_puerto` | game_logic.py | texto | `(ok, puerto, motivo)` | Fase 5 (validación de datos de red) |
| `pedir_opcion` | juego.py | nada | `1` o `2` (número) | DF1 (menú con validación, `try/except`) |
| `pedir_nombre` | juego.py | texto, valor por defecto | nombre limpio | Fase 5 (entrada cerrada) |
| `procesar_eventos` | juego.py | estado | `(seguir, error)` | DF1 y DF2 |
| `mover_paletas` | juego.py | estado | nada | DF1 |
| `jugar_partida` | juego.py | nada | nada | DF1 (partida completa) |
| `ClienteRemoto._recibir` | server.py | conexión | nada | DF2 (valida los mensajes del cliente) |
| `pedir_puerto` | server.py | nada (usa `sys.argv`) | número de puerto | Fase 5 (validación) |
| `pedir_datos` | client.py | nada (usa `sys.argv` y teclado) | `(ip, puerto, nombre)` | Fase 5 (validación) |
| `conectar` | client.py | ip, puerto, nombre | socket conectado | Red (cliente) |

## Protocolo de comunicación

Mensajes JSON, uno por línea, sobre TCP:

| Dirección | Mensaje | Cuándo |
|---|---|---|
| Cliente → servidor | `{"nombre": "Ana"}` | Una vez, al conectarse |
| Cliente → servidor | `{"move": -1\|0\|1, "emote": 0\|1\|2\|3\|4}` | En cada cuadro |
| Servidor → cliente | Resultado de `estado_publico`: posiciones, marcador, ganador, fase, nombres, emotes y aviso de punto | En cada cuadro |

El servidor valida cada mensaje, ignora los inválidos y, si el cliente se desconecta, pausa la partida
y espera una nueva conexión sin cerrarse.

## Cambios desde la Fase 3

- La lógica pasó de una clase `PongGame` a **funciones sueltas** en `game_logic.py`, con el estado en un diccionario.
- Las funciones de validación devuelven `(ok, motivo)` en lugar de ignorar la jugada en silencio; `juego.py` muestra
  el motivo en un aviso en rojo.
- Una sola función para los dos jugadores (`mover_paleta`, `enviar_emote`, `colisiona_con_paleta`...) y un diccionario
  `CONTROLES` para el teclado, para no repetir código.
- `juego.py` quedó solo con el menú y la interacción; `game_logic.py` no usa `input` ni `print`.
- `server.py` y `client.py` usan las mismas funciones de `game_logic.py` (no repiten la lógica).

## Fase 5: pruebas y corrección de errores

Documento de pruebas: `PI_Fase5_Logica_<nombre-del-equipo>.pdf` (plan de pruebas, registro de errores y manejo de errores).
Se ejecutaron 14 casos de prueba reales sobre el código final y los 14 pasan.

Errores corregidos:

- **Menú (`juego.py`):** la opción se convierte con `int()` dentro de `try/except ValueError`; texto, entrada vacía o un número
  fuera de 1-2 muestran un mensaje que dice qué escribir. Si la entrada se cierra (Ctrl+D) o se pulsa Ctrl+C, el juego
  se despide sin mostrar un error técnico.
- **Puerto (`server.py` y `client.py`):** `validar_puerto` rechaza texto y números fuera de 1024-65535; un puerto ocupado
  o una IP vacía también tienen su mensaje.
- **Desconexión del cliente (`server.py`):** si el cliente se cierra o se cae, el servidor muestra "Cliente desconectado",
  pausa la partida y queda esperando una reconexión.
- **Cliente congelado:** el servidor usa un tiempo máximo de envío (`TIEMPO_ENVIO`, 2 s). Si el cliente no responde, se corta
  esa conexión en lugar de dejar el servidor bloqueado.
- **Mensajes enormes:** el servidor limita el tamaño del mensaje recibido (`MAX_BUFFER`, 64 KB).

## Video de avance

[PEGAR AQUÍ EL ENLACE DEL VIDEO]

## Licencia

Este proyecto se distribuye bajo la licencia de código abierto **MIT** (ver el archivo `LICENSE`).

## Créditos y declaración de autoría

- **Autoras:** Samantha Orna y Kamila Galindo (paralelo B).
- **Librería de terceros:** [pygame](https://www.pygame.org), con licencia LGPL, para la ventana y el dibujo.
- **Módulos estándar de Python:** `socket`, `threading`, `json`, `random`, `math` y `sys`.
- **Uso de inteligencia artificial:**
  - **Herramienta:** Claude (Anthropic).
  - **Para qué la usamos:** para generar el código base (lógica del juego en funciones, servidor, cliente, interfaz
    con emotes y pantalla de presentación) y para redactar este README.
  - **Qué cambiamos o revisamos nosotras:** [COMPLETAR: qué partes probaron, entendieron, modificaron o escribieron ustedes].
- **Recursos visuales y sonoros:** no se usaron imágenes ni sonidos de terceros; todo se dibuja con formas de pygame.
