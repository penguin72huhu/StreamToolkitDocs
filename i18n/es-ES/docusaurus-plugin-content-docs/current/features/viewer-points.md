---
sidebar_position: 8.3
---

# Puntos de espectadores

Los espectadores registran su asistencia y ganan puntos viendo tu stream: chateando, siguiéndote, suscribiéndose, enviando Bits y donando. Pueden gastar los puntos en las recompensas que configures o usarlos en minijuegos (apuesta, tragaperras, dados y plinko). Todo funciona dentro de la app: los puntos se guardan en tu ordenador y los resultados se muestran en OBS.

Twitch y YouTube tienen cada uno su propia lista de espectadores y sus propias reglas de puntos. Las recompensas y los juegos son compartidos por ambas plataformas.

:::tip
Activa el interruptor junto a **Puntos de espectadores** en el menú izquierdo y después activa **Twitch** y/o **YouTube** en la pestaña **Ajustes**. Los puntos solo se dan mientras estás en directo.
:::

:::info YouTube
La app nunca publica texto en el chat de YouTube. En YouTube, todos los resultados (asistencias, consultas de puntos, resultados de juegos) solo se muestran en los overlays de OBS. YouTube necesita el [inicio de sesión con un clic](../platforms/youtube).
:::

La página tiene siete pestañas: **Ajustes**, **Fuentes de puntos**, **Comandos**, **Lista de recompensas**, **Juegos**, **Espectadores** y **Apariencia**.

{/* TODO: 截圖 — 觀眾點數設定頁 */}

## URLs de origen para OBS
Copia las URLs desde **URL de origen para OBS** en la parte superior de la página y añade cada una a OBS como fuente de navegador. Consulta [Cómo agregar fuentes en OBS](../getting-started/obs-source).

| Fuente | URL | Qué muestra |
|---|---|---|
| Asistencia / Consulta de puntos | `http://127.0.0.1:7272/points` | Una tarjeta de sellos cuando un espectador registra su asistencia, y tarjetas pequeñas con los resultados de los comandos (los resultados de YouTube solo se muestran aquí) |
| Clasificación | `http://127.0.0.1:7272/points-board?n=10` | Los espectadores con más puntos, Twitch y YouTube en una sola lista. `n` define cuántos se muestran |
| Juegos | `http://127.0.0.1:7272/points-games` | Todos los juegos, uno tras otro, con los avisos de juegos arriba |
| Lista de recompensas | `http://127.0.0.1:7272/points-rewards` | Todas las recompensas activadas y su coste, siempre visibles |

:::warning
La tarjeta de asistencia y los juegos reproducen sonidos. Marca **Controlar audio vía OBS** en las propiedades de la fuente de navegador, o el sonido no se oirá en el stream.
:::

## Pestaña Ajustes
- **Nombre de los puntos**: cómo se llaman tus puntos, p. ej. "Galletas". Se usa en las respuestas del chat, en OBS y en el título de la clasificación.
- **Tipos de asistencia**: elige uno.
  - **Asistencia por directo**: una vez por directo. Los días en que no haces directo no rompen la racha. Si vuelves a estar en directo en los 30 minutos siguientes a terminar, cuenta como el mismo directo.
  - **Asistencia diaria**: una vez al día, para quienes hacen directo todos los días. Un día en que no hagas directo, márcalo como día de pausa (consulta **Espectadores**), o los espectadores pierden su racha.
- **Asistencia automática al chatear**: el primer mensaje de un espectador mientras estás en directo registra su asistencia, así que nadie tiene que escribir el comando de asistencia. Los comandos también cuentan: si el primer mensaje de un espectador es `!points`, primero se registra su asistencia y luego ve el nuevo total.
- **Hitos de racha**: puntos extra cuando la racha de asistencia de un espectador llega a estas cifras (por defecto 7, 14 y 28). Después del último, cada N más seguidos vuelve a dar puntos. Fallar una vez reinicia la racha.
- **Cuentas ignoradas**: cuentas que nunca registran asistencia ni ganan puntos, p. ej. otros bots de chat. Una por línea.

## Fuentes de puntos
Define cuántos puntos da cada acción. Twitch y YouTube tienen ajustes separados, y cada fuente se puede desactivar.

| Fuente | Notas |
|---|---|
| Asistencia por directo / diaria | Puntos por cada asistencia |
| Mensajes del chat | Puntos por mensaje, con un tiempo de espera y un límite por directo para que hacer spam no salga a cuenta |
| Seguimiento (Twitch) | Solo una vez por persona |
| Suscripción, suscripciones de regalo (Twitch) | Las suscripciones de regalo dan puntos a quien regala, no a quienes las reciben |
| Bits (Twitch) | Puntos por cada 100 Bits |
| Suscribirse (YouTube) | Solo funciona con personas cuyas suscripciones son públicas |
| Nuevo miembro, renovación de membresía, membresías regaladas (YouTube) | Las membresías regaladas dan puntos a quien regala |
| Super Chat, Super Sticker (YouTube) | |
| Donaciones (servicios de pago) | Las donaciones de ECPay, O'Pay, PayPal y Stripe solo tienen un apodo, así que la mayoría no se puede asociar a un espectador del chat. Desactivado por defecto |

**Bonificaciones por rol** multiplica los puntos de asistencia y de chat para suscriptores, miembros, VIP y moderadores. Las bonificaciones se acumulan multiplicándose (100 × 120% × 150% = 180).

## Comandos
Todos los comandos comparten un mismo prefijo (por defecto `!`). Puedes cambiar la palabra de cada comando. Los comandos que ya usa otra función (Bot de chat, Solicitudes de canciones, Sorteos) se muestran en rojo.

| Comando | Quién | Qué hace |
|---|---|---|
| `!checkin` | Todos | Registra la asistencia (no hace falta con la asistencia automática activada) |
| `!points` | Todos | Tus propios puntos. `!points @nombre` muestra los de otra persona |
| `!redeem nombre de la recompensa` | Todos | Canjea una recompensa |
| `!shop` | Todos, **Solo Twitch** | Muestra las recompensas en el chat de Twitch. Los espectadores de YouTube ven el overlay de la **Lista de recompensas** |
| `!addpoints @nombre 100` | Streamer y MOD | Añade puntos (usa un número negativo para quitarlos) |
| `!setpoints @nombre 500` | Streamer y MOD | Establece los puntos de un espectador |

Las palabras de comando predeterminadas siguen el idioma de la app (chino para chino tradicional / simplificado, inglés para los demás). Las palabras que hayas cambiado tú se conservan.

**Respuestas de texto en Twitch**: cada comando puede responder en el chat de Twitch; desactívalo por comando. **Mostrar también los resultados de Twitch en la pantalla de OBS** muestra los resultados de Twitch también en `/points`.

### Comandos de juegos
Una lista de solo lectura con los comandos de los juegos. El punto es verde cuando el juego está activado y gris cuando está desactivado. Haz clic en **Editar** para abrir ese juego en la pestaña **Juegos**.

### Mensaje fijado en el chat
Genera una línea con los comandos que pueden usar tus espectadores, lista para pegar en el chat y fijar. Haz clic en **Copiar** junto a **Twitch** o **YouTube**, envíala en el chat y luego fija ese mensaje.

- Solo se incluyen los comandos activados que pueden usar los espectadores. Los comandos de staff se omiten, el comando de asistencia se omite cuando la asistencia automática está activada, y `!shop` solo aparece en la línea de Twitch.
- Aparece una nota en rojo cuando la línea supera el límite del chat (Twitch 500, YouTube 200 caracteres).

## Pestaña Lista de recompensas
### Recompensas
Haz clic en **+ Añadir** y rellena:

- **Nombre de la recompensa** y **Coste**
- **Al canjear**:
  - **Aviso en OBS (lo haces tú mismo)**: aparece una tarjeta en `/points` y tú cumples la recompensa
  - **Petición de canción (suena a continuación)**: los espectadores escriben `!redeem nombre de la recompensa canción o enlace`; la canción se coloca la siguiente en [Solicitudes de canciones](./song-request)
  - **Girar una ruleta**: gira una de tus [ruletas](./turntable)
  - **Añadir tiempo al temporizador**: añade (o quita) segundos a uno de tus [temporizadores de cuenta atrás](./timer)
- **Por espectador por directo** y **Espera** (0 = sin límite)
- **Requiere tu aprobación**: el canje espera en **Pendientes de aprobación** hasta que hagas clic en **Aprobar**. **Rechazar** devuelve los puntos
- **Solo en directo**

Cada recompensa tiene un botón **Probar** que muestra su tarjeta en OBS (no se ejecuta nada y nadie paga). Arrastra el tirador ⠿ para reordenar las recompensas; el overlay de la lista de recompensas sigue el mismo orden.

Debajo de las recompensas están **Pendientes de aprobación** e **Historial de canjes**, por separado para Twitch y YouTube.

### Overlay de la lista de recompensas
`/points-rewards` muestra cada recompensa activada con su coste, y cómo canjearla junto al título. Las recompensas de petición de canción muestran el comando completo debajo, p. ej. `!redeem Canción siguiente canción o enlace`. Su aspecto se configura en la pestaña **Apariencia**.

## Pestaña Juegos
Cuatro juegos: **Apuesta**, **Tragaperras**, **Dados** y **Plinko**. Los ajustes son compartidos por Twitch y YouTube.

- Los juegos solo funcionan mientras estás en directo.
- La app decide cada resultado; OBS solo reproduce la animación.
- Los puntos se descuentan (y se ganan) en el momento en que una partida entra en la cola. Todos los juegos comparten una cola de hasta 20; cuando está llena, se avisa al espectador de que lo intente más tarde y no se descuenta nada.
- Cada juego tiene **Apuesta mínima**, **Apuesta máxima** (0 = sin límite) y una **Espera** por espectador. Los espectadores pueden apostar `all`.
- La página de ajustes muestra el **retorno a largo plazo** de cada juego. Más del 100% significa que los espectadores acaban con más puntos cuanto más juegan.
- Cada juego tiene un botón **Probar** que reproduce una muestra en OBS.

En la parte superior de la pestaña:

- **Texto de avisos de juegos**: fuente, color y tamaño de los avisos que aparecen encima del juego en `/points-games`, p. ej. "Bob: La cola de juegos está llena". Los avisos siempre indican de quién era el comando. Haz clic en **Probar aviso** para recorrer los ejemplos.
- **Retraso del resultado en el chat**: los resultados de la apuesta, las tragaperras y los dados llegan al chat de Twitch este número de segundos después de que OBS los muestre, para que los espectadores no lean el resultado antes de verlo en el stream. Ajústalo a tu retraso de emisión (normalmente 2–10 segundos en Twitch).

Cada juego tiene las pestañas **Ajustes** y **Apariencia**.

### Apuesta
`!gamble 500`. Define la **probabilidad** de ganar y cuánto paga una victoria (apuesta × pago). En OBS se lanza una moneda. Apariencia: imágenes de victoria/derrota, colores de la moneda y textos.

### Tragaperras
`!slots 500`. Tres rodillos; tres iguales pagan la apuesta × el multiplicador **Triple** de ese símbolo, y dos iguales pagan el multiplicador compartido **Par** (0 = nada).

- De 3 a 8 símbolos. Cada uno tiene un **Peso** (cuanto más alto, más a menudo sale); la probabilidad de cada uno se muestra a su lado. Cambia la imagen de un símbolo ahí mismo, o arrastra ⠿ para reordenarlos.
- Usa los símbolos incluidos o sube tus propias imágenes.
- **Imagen de la máquina**: la máquina incluida (puedes cambiar sus tres colores) o tu propio PNG de 1024 × 1024 con los huecos de los rodillos transparentes. Haz clic en **Descargar plantilla** para ver dónde van los huecos y el texto.
- El sonido de giro, los clics al pararse y la melodía de victoria se pueden activar o desactivar. El multiplicador se puede mostrar debajo de cada símbolo.

### Dados
Se abre una ronda automáticamente cada N minutos mientras estás en directo (por defecto 30), o haz clic en **Abrir una ronda ahora**. Los espectadores apuestan durante el tiempo de apuestas (por defecto 60 segundos):

| Apuesta | Comando | Gana con |
|---|---|---|
| Impar / Par | `!odd 1000` / `!even 1000` | 1, 3, 5 / 2, 4, 6 |
| Alto / Bajo | `!big 1000` / `!small 1000` | 4–6 / 1–3 |
| Un número | `!1` a `!6`, p. ej. `!6 500` | Ese número |

- Los espectadores pueden hacer varias apuestas en una ronda, hasta el **Máximo por espectador y ronda**. Define el pago de cada apuesta.
- Mientras hay una ronda en curso, los demás juegos se pausan y se avisa a los espectadores de que lo intenten dentro de un momento.
- Terminar el directo, **Cancelar ronda (devolver apuestas)** o cerrar la app devuelve todas las apuestas.
- Las apuestas no reciben respuesta en el chat. En Twitch, la apertura de la ronda y el resultado se anuncian en el chat una vez cada uno.
- Música de espera (8 pistas incluidas o ninguna, con volumen) y un sonido de tirada.

### Plinko
`!plinko 500`. La bola cae a través de 8–12 filas de clavos y paga la apuesta × el multiplicador de la casilla donde cae. Los extremos son raros y las casillas del centro son habituales; tú defines el multiplicador de cada casilla. Un espectador puede soltar hasta 5 bolas a la vez, y el siguiente jugador de la cola no espera a que el tablero se cierre y se vuelva a abrir. Plinko nunca responde en el chat.

## Pestaña Espectadores
Busca espectadores, edita puntos a mano y consulta la racha de asistencia de cada espectador.

- **Días de pausa** (asistencia diaria): marca un día en que nadie pudo registrar asistencia (sin directo, un baneo, un corte de luz). Los espectadores que no pudieron conservan su racha. Hasta 14 días atrás.
- **Directos que no cuentan para rachas** (asistencia por directo): marca los directos solo para miembros o solo para suscriptores. Los espectadores que se los perdieron conservan su racha.

Los datos de los espectadores se guardan en su propio archivo y se hace una copia de seguridad cada vez que empiezas un directo (se conservan las últimas 7 copias). Si el archivo no se puede leer, se carga la copia de seguridad más reciente y la app te avisa.

## Pestaña Apariencia
Elige **Asistencia / Consulta de puntos**, **Clasificación** o **Lista de recompensas** en la parte superior. Cada una tiene una vista previa, fuente, color y tamaño para cada tipo de texto, colores de fondo y CSS personalizado. **Restablecer valores** devuelve el aspecto original.

Las tres se pueden compartir como [temas](./themes) y aplicarse desde el Workshop. Los juegos tienen sus propias pestañas **Apariencia** en la pestaña **Juegos** y no forman parte de los temas.

:::info Límites de la versión de prueba
- Solo se puede activar un juego a la vez
- Las tragaperras no pueden usar tus propias imágenes (símbolos ni imagen de la máquina)
- Solo 1 recompensa
- Música de espera de los dados: solo pistas integradas
- No se puede cambiar el nombre de los puntos (solo el predeterminado)
- Sin CSS personalizado, y no se pueden aplicar temas
- Los overlays muestran una marca de agua: en los overlays de asistencia y de juegos mientras se muestra algo, y cada pocos minutos en la clasificación y en la lista de recompensas

Consulta [Comparación entre versión de prueba y versión completa](../getting-started/trial-comparison).
:::
