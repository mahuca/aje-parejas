# Checklist: día de inicio del torneo

Producción: https://aje-parejas.onrender.com
Cuadro: `/parejas` · Lobby: `/corespon`

## Antes de crear el torneo

- [ ] Confirmar la fecha y la lista definitiva de jugadores (2–16).
- [ ] **No crear el torneo antes de tiempo**: al crearlo se generan las salas y se abre el alta de claves **72 h**. El plazo de cada partida no corre hasta que entran los dos, pero las salas ya existen.
- [ ] Comprobar que producción está sana: `GET /healthz` → `storage: postgres`.

## Crear el torneo

- [ ] Abrir `/parejas`.
- [ ] Pegar los nombres en «Jugadores del sorteo, uno por línea» y crear el torneo.
- [ ] Verificar en el cuadro: una **ida** por pareja, con su código y enlace. La vuelta se crea sola al terminar la ida.

## Reparto de claves (alta)

- [ ] Enviar a cada jugador el enlace de **su** sala: `/corespon/<CÓDIGO>`.
- [ ] Cada jugador elige su nombre y una clave de **4–6 dígitos**. Se pide **una vez por dispositivo** y se guarda en el navegador.
- [ ] Si el alta ha caducado, reabrir 24 h:

  ```bash
  curl -X POST "https://aje-parejas.onrender.com/api/admin/enrollment" \
    -H "Content-Type: application/json" \
    -H "x-admin-token: $ADMIN_TOKEN" \
    -d '{"abrir": true, "horas": 24}'
  ```

- [ ] Comprobar que no queda nadie sin clave: `GET /api/admin/enrollment` → `sinClave: 0`.
- [ ] Cerrar el alta:

  ```bash
  curl -X POST "https://aje-parejas.onrender.com/api/admin/enrollment" \
    -H "Content-Type: application/json" \
    -H "x-admin-token: $ADMIN_TOKEN" \
    -d '{"abrir": false}'
  ```

> Si hay partidas en curso al activar las claves, ejecutar antes `POST /api/admin/rotate-seats` (cambia los tokens de las salas sin tocar FEN, PGN, plazos ni turno).

## Inicio y seguimiento

- [ ] El **plazo de 2 días** empieza cuando **los dos** jugadores han entrado en la sala.
- [ ] Telegram avisa del turno al jugador que debe mover y del fin de partida.
- [ ] «Partidas abiertas» ordena por plazo y agrupa: *Te toca mover*, *Esperando al rival* y *Otras partidas*.
- [ ] **Bye (número impar):** al quedar un número impar de jugadores (con 6, en la ronda 2) comprobar que hay **un cruce menos** (2 partidas menos) y un jugador que **«pasa libre por sorteo»**. Ese jugador no tiene sala esa ronda y vuelve en la siguiente.

## Ida, vuelta y desempate

- [ ] Cada cruce son **dos partidas**: al terminar la ida se crea sola la **vuelta en otra sala**, con los **colores cambiados**. El cuadro muestra `Ida` y `Vuelta` con el marcador (**victoria 1 · tablas 0,5**).
- [ ] Pasa quien más puntos tiene. Con **1–1** (una victoria cada uno o dos tablas) se crea el **desempate**, que nace **🔴 En vivo** sin que nadie tenga que aceptar: sin plazo, sin prórroga y sin avisos de turno por Telegram.
- [ ] Las tablas en el desempate crean otra partida en vivo.
- [ ] Si el desempate no tiene ganador en **24 h desde que los dos entraron**, pasa solo a correspondencia con 2 días y llega un aviso por Telegram. Un desempate que nadie abrió no se convierte ni caduca.
- [ ] Espectadores: cualquier persona con el enlace puede mirar con `?ver=1` (no puede mover).

## Cruces que no empiezan

- [ ] Una sala que nadie abrió **no tiene plazo**: no caduca y **no se puede ganar por tiempo**. En el cuadro sale **⏳ Sin empezar** y en la sala aparece **«Sin empezar · falta <nombre>»** en vez de la cuenta atrás.
- [ ] A las **24 h** de crearse el cruce llega un aviso al grupo; se repite cada **72 h**. No hay resultado automático.
- [ ] Resolver a mano en `/parejas` → **Cruces parados**: pega el `ADMIN_TOKEN` arriba y elige **Gana <jugador>** (inasistencia) o **Anular cruce**.
- [ ] Por API: `POST /api/parejas/torneos/actual/cruces/<matchId>/resolver` con `{ "tipo": "inasistencia", "ganador": "Ana" }` o `{ "tipo": "anular" }`.
- [ ] `inasistencia`: la partida pendiente se da por ganada al que se presentó (motivo `inasistencia`) y el cruce avanza. `anular`: las pendientes quedan `cancelada` y los dos salen del torneo; si no queda nadie, responde `sin_rival` (usa inasistencia).

## Comprobaciones rápidas

- [ ] `GET /healthz` → `{ "ok": true, "storage": "postgres" }`.
- [ ] `GET /api/parejas/torneos/actual` → torneo `en_curso` con las partidas.
- [ ] `GET /api/partidas` → salas abiertas con `ritmo` (`correspondencia` / `vivo`).
- [ ] `GET /api/parejas/jugador/<Nombre>` → partidas y enlaces de un jugador.

## Si algo se atasca

- **Sala atascada o de prueba**: `DELETE /api/partidas/<CÓDIGO>` con `x-admin-token` (no genera resultado ni afecta a la clasificación). Si la sala es de un cruce del torneo responde **409 `sala_de_torneo`**: el cruce se resuelve desde el cuadro (inasistencia o anular), no se borra.
- **Cambiar o borrar la clave** de un jugador: `PATCH /api/tournament/players/<id>` con `{ "pin": "1234" }` o `{ "pin": null }`.
- **Dar de baja** sin borrar historial: `PATCH /api/tournament/players/<id>` con `{ "activa": false }`.
- **Reenviar enlaces**: `GET /api/parejas/jugador/<Nombre>`.

## Reglas de oro

- No tocar `neondb` (la base de `aje-corespon`) ni el servicio `aje-corespon`.
- Las salas no se vacían: se marcan `cancelada` o se borran de una en una con el endpoint admin.
- Tras cambiar una variable en Render: **Manual Deploy → Deploy latest commit**.
