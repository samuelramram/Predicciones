# CLAUDE.md

Modelo de quiniela del Mundial 2026 (Poisson + Dixon-Coles + Elo, picks
EV-óptimos). La documentación completa está en `README.md`.

## Regla de interacción: los PRs de Claude se mergean solos (12 oct 2026)

Decisión del usuario ("Mergea, siempre"): cuando Claude abre un PR en este repo y el
CI está verde en el head actual (y no hay conflicto ni review pendiente), lo marca
listo y lo **mergea sin preguntar** (merge commit). Si el CI está rojo, primero lo
arregla; nunca mergea en rojo.

## Proyecto activo: adaptación a Liga MX Apertura

Se está reusando este motor para el **Apertura de Liga MX** (ganar la quiniela
del pool privado + módulo de apuestas de valor). El **plan completo, el estado
por fases y los puntos de acoplamiento a refactorizar** están en
`docs/ligamx_apertura.md` — **léelo antes de tocar cualquier cosa de Liga MX.**

Estado: **Fase 1b** — ya hay pipeline Liga MX funcional y picks reales por
jornada. El `generate_picks` del Mundial sigue intacto (Liga MX corre por su
propio `pipeline/ligamx.py`, reusando el core). Las reglas de picks de abajo
aplican al Mundial; para Liga MX ver el runbook siguiente.

### Picks de Liga MX (runbook)

Perfil `LIGAMX_APERTURA_PROFILE` (`src/wc_predictor/leagues.py`), datos en
`data/ligamx/`. Cuando el usuario pida picks de Liga MX **sin jornada**,
pregúntale cuál (`j1`..`j17`). Flujo:

```bash
# 1) Refrescar datos (historial + calendario/resultados) — key premium en THESPORTSDB_API_KEY
python -m wc_predictor.ingest.ligamx --bootstrap
# 1b) Odds de mercado (1X2 devigado para el blend). CUIDA CRÉDITOS (ver abajo):
#     1 crédito por corrida (eu, solo 1X2); no repite si los momios tienen <2 h y
#     no paga sin partidos en 96 h. --totals (2 créditos) solo para ligamx_bets.
python -m wc_predictor.ingest.ligamx_odds
# 2) Re-fit (Elo replay + Poisson·DC) sobre el historial actualizado
python -m wc_predictor.pipeline.ligamx fit
# 3) Picks de la jornada (EV por partido)
python -m wc_predictor.pipeline.ligamx picks --round j2

# 3c) Liguilla — picks por leg (ida y vuelta a 90') de una ronda del playoff.
#     Antes de que termine el rol regular usa el bracket PROYECTADO desde la
#     tabla actual; cuando se definan los cruces, fíjalos en
#     data/ligamx/liguilla.json y se recalcula solo. Rondas: quarter_final |
#     semi_final | final.
python -m wc_predictor.pipeline.ligamx picks --round quarter_final
#     LA LIGUILLA ES OTRO POOL (app: matchdays.tournament='liguilla_mx', bolsa
#     propia 80/20, todos desde 0, 14 piernas). El boleto se optimiza contra ESE
#     pool con data/ligamx/liguilla_pool.json (puntos de liguilla de cada quien +
#     su habilidad y % de empates del rol regular) — NO con pool_standings.json.
#     --leg decide solo la pierna que se captura ahora; la otra es horizonte.
#     Tras cada pierna, actualiza points/exactos en liguilla_pool.json desde la BD.
python -m wc_predictor.pipeline.ligamx picks --round quarter_final --objective pool --leg ida
#     Las piernas usan el MERCADO (antes corrían con odds={}), con P(X) del mercado
#     +0.03 (liguilla_market_draw_shift) y sin veto duro a la X. Evidencia y
#     políticas comparadas con z pareado:
python -m wc_predictor.pipeline.ligamx_liguilla_backtest

# 3d) Proyección del torneo (Monte-Carlo): simula el resto de la temporada →
#     tabla final → siembra → bracket, y da P(cada equipo llega a liguilla,
#     semis, final, campeón). CÓRRELA SIEMPRE que generes picks y entrégasela
#     al usuario sin que la pida (ver "Regla de interacción" más abajo).
python -m wc_predictor.pipeline.ligamx liguilla --sims 10000

# 3b) Picks optimizados para P(quedar 1.º) — requiere pool_standings.json
#     (ingiere primero los exports de la app; sin ellos degrada a EV)
#     --start-round 3: el pool puntúa desde J3 (J1-J2 no cuentan); --liguilla-matches
#     ancla el horizonte real (regular + liguilla), no el calendario completo.
#     --you Claudio: es el HANDLE del usuario DENTRO del pool, no su nombre. Si
#     no coincide con ningún jugador del leaderboard, el optimizador se queda sin
#     tu fila y el objetivo degrada en silencio.
#     Las filas exportadas como "Pendiente" se re-puntúan solas contra el
#     resultado final de fixtures.json (el export es un snapshot y nunca se
#     actualiza; sin eso el leaderboard queda corto — J9 midió 36 vs 39 reales).
#     --leaderboard: la Tabla REAL de la app manda (los exports omiten jugadores).
python -m wc_predictor.ingest.ligamx_pool data/ligamx/pool_exports/*j*.csv --you Claudio \
    --start-round 3 --liguilla-matches 17 --leaderboard data/ligamx/pool_leaderboard.json
python -m wc_predictor.pipeline.ligamx picks --round j2 --objective pool

# 4) Apuestas de valor. Por DEFAULT cotiza solo en TUS casas (data/ligamx/books.json)
#    y parte el boleto por CLV, no por edge: la prueba es si el precio le gana a la
#    línea justa afilada, no si el modelo le gana al mercado (no le gana).
#    Caliente no está en The Odds API → sus precios se capturan a mano en books.json.
python -m wc_predictor.pipeline.ligamx_bets --round j2 --bankroll 500
python -m wc_predictor.pipeline.ligamx_bets --round j2 --require-clv   # solo lo apostable
python -m wc_predictor.pipeline.ligamx_bets --round j2 --all-books     # medir el modelo, NO apostar
#    El BOLETO DISCIPLINADO: --require-clv + --min-stake 20 (default). Los
#    stakes de ¼-Kelly caen en $3–$10, bajo el mínimo de la casa; se redondean a
#    múltiplos de $20 para que el boleto sea copy-paste. --min-stake 0 = Kelly crudo.
python -m wc_predictor.pipeline.ligamx_bets --round j2 --require-clv --min-stake 20
#    El BOLETO DE DESPLIEGUE (experimento): --budget 0.9 pone ~90% del roll a
#    trabajar con UN pick 1X2 por partido, peso mixto (base igual + bonus por CLV+
#    + bonus por ventaja del modelo). Acción medida sobre el roll, NO boleto +EV:
#    la mayoría de los picks empiezan con CLV negativo. El CLV de cada uno se
#    registra igual para medir al modelo a lo largo del torneo.
python -m wc_predictor.pipeline.ligamx_bets --round j2 --budget 0.9
#    El BOLETO POR CASA (lo que apuesta el usuario de verdad): despliega el
#    presupuesto de CADA casa por separado, a SU precio, un pick 1X2 por partido,
#    mínimo $20/predicción en unidades de $20. --log-boleto lo registra en el
#    ledger con la casa + precio REALES (no la medición all-books).
python -m wc_predictor.pipeline.ligamx_bets --round j2 \
    --budget-betway 300 --budget-caliente 200 --log-boleto
#    --house-totals: además del pick 1X2 por partido, agrega una pierna Over/Under
#    (al precio de la casa) SOLO cuando el modelo ve valor real ahí (edge>0 y +EV).
#    Así el boleto lleva la acción de totals, no solo el 1X2. Ojo: si el feed de
#    odds no trae los totals de una casa (p.ej. Betway en algunas jornadas), esa
#    casa se queda 1X2 — no se inventa un precio.
python -m wc_predictor.pipeline.ligamx_bets --round j2 \
    --budget-betway 300 --budget-caliente 200 --house-totals --log-boleto

# 4b) Ledger de CLV — mide si el edge de apuestas es REAL a lo largo del torneo.
#     log al apostar → close cerca del kickoff (tras refrescar odds) → settle con
#     resultados → report (CLV promedio, % que le gana al cierre, ROI + HTML).
#     El ledger se versiona en data/ligamx/clv_ledger.json (es el registro).
python -m wc_predictor.pipeline.ligamx_clv log --round j2 --bankroll 500
python -m wc_predictor.pipeline.ligamx_clv close     # cerca del kickoff
python -m wc_predictor.pipeline.ligamx_clv settle    # con resultados
python -m wc_predictor.pipeline.ligamx_clv report    # → outputs/ligamx_clv.html

# 5) Backtest walk-forward (validación out-of-sample, sin odds)
python -m wc_predictor.pipeline.ligamx_backtest --since 2025-07-01

# 6) Tracker de fuentes — ¿le gana el BLEND (90% mercado desde J15) al modelo solo y al
#    mercado solo? El peso del mercado NO se puede backtestear (no hay feed
#    histórico de odds de Liga MX), así que se MIDE en vivo: log por jornada →
#    settle con resultados → report acumulado. En ~5-6 jornadas dice si conviene
#    mover blend_odds_weight. También mide la congestión (ver abajo).
#
#    OJO: el `log` YA NO se corre a mano — `ligamx picks --round jN` lo dispara
#    solo. El tracker lee el snapshot VIVO de odds, que solo trae partidos sin
#    patear; loguear después del kickoff pierde esas filas PARA SIEMPRE (no hay
#    feed histórico). Por eso se registra al generar los picks: único momento con
#    odds frescas y garantizado pre-kickoff. Si el log avisa "⚠ N partidos SIN
#    línea", la ronda se logueó tarde y esa muestra ya no se recupera.
#    (Medido: J5 registró 2 de 9 partidos e imprimía un éxito engañoso.)
python -m wc_predictor.pipeline.ligamx_source_tracker log --round j4   # solo backfill manual
python -m wc_predictor.pipeline.ligamx_source_tracker settle
python -m wc_predictor.pipeline.ligamx_source_tracker report
```

### Créditos de The Odds API: compartidos, no los quemes (nov 2026)

La llave (500 créditos/mes del plan gratis) la usan **otros proyectos del usuario**.
Cada `/odds` cobra **#mercados × #regiones**. Al 24 nov iban 430 usados: `ligamx_odds`
cobraba 6 por corrida (us,eu,uk × h2h,totals) con 3-4 re-corridas por jornada, y el VPS
pedía las 3 copas UEFA a diario (6) aunque no hubiera partidos. `ingest.odds_budget` usa
solo endpoints gratis (`/sports` = saldo, `/events` = calendario) para:
- pagar solo competencias con partido próximo (Liga MX 96 h, copas/ligas 72 h);
- respetar una **reserva** para los demás proyectos: `ODDS_API_RESERVE` (default 100)
  en lo automático; `ligamx_odds --reserve` (default 25) en la quiniela, que es el
  consumidor prioritario. `--force` salta todo: úsalo solo si el usuario lo pide.
No agregues llamadas a `/odds` sin pasar por `odds_budget`, y no subas regiones ni
mercados "por si acaso": el blend solo necesita el 1X2 de eu (11-16 casas, con Pinnacle).

### Liga de bots (`wc_predictor.liga`, oct 2026)

Varios pronosticadores compiten en la misma quiniela contra Samuel: **estadistico**
(modelo sin mercado), **calibrado** (el blend de producción), **borrego** (mercado
puro: favorito de la línea justa + marcador más común). Se califican con las reglas
del pool, Brier/log-loss y un bankroll **ficticio** (1,000 por bot). Los boletos se
sellan con SHA-256 encadenado en `data/liga/ledger.jsonl` (`liga.seal`): un pick
editado o un registro borrado rompe la cadena.

```bash
# Momios HISTÓRICOS de cierre (Football-Data, 2020→hoy) — sí existen, ver docs §9
python -m wc_predictor.ingest.ligamx_fd_odds
# Backtest de la liga (walk-forward, mismos partidos para todos; ~4 min)
python -m wc_predictor.pipeline.liga_backtest --sweep 0.3,0.75,0.9
```

Al reportar resultados de la liga, **acompaña cada diferencia con su z pareado**
(el backtest lo imprime): con ~900 partidos, ±15 puntos entre bots suele ser suerte.

**Europa y mercados nuevos.** La liga también juega las 5 ligas top
(Premier, LaLiga, Serie A, Bundesliga, Ligue 1) con datos de Football-Data
(`data/europa/matches.csv`, 2020→hoy, momios de cierre de 1X2, O/U 2.5 y hándicap
asiático). Cada bot "apuesta" en 1X2, Over/Under 2.5 y hándicap asiático, y se
califica en ambos anotan; todo sale de su matriz de marcadores (`liga.markets`).
El boleto de Samuel en Europa = partidos con un equipo del **top-3 Elo** de su liga
(`data/europa/top_override.json` los fija a mano), **incluidos sus partidos de Champions,
Europa League y Conference** (`ingest.uefa_odds`: The Odds API, una vez al día →
`$LIGA_HOME/uefa_fixtures.json`; resultados por TheSportsDB). En copas los modelos por liga
no sirven (no comparten escala entre ligas): los bots con mercado pican desde la línea del
mercado (`europa.market_view`) y el estadístico no juega; sin CLV (no hay cierre de FD). Si
la jornada crece a media semana, `seal_bots` sella lo nuevo como `eu-…/2` (como las tandas
del Notario). En Europa el mercado manda: el peso
de mercado es **0.9**, medido en `europa_backtest`. El Poisson de Europa se ajusta sobre
**0.25·goles + 0.75·xG** (Understat, `data/europa/xg.csv`; mejora al bot sin mercado con
z≈−3). El backtest usa **momios previos** por default (los de cierre inflan; `--odds close`
para comparar) y el ingest descarta precios corruptos (margen fuera de 0–15%). Probado y
descartado: prior de ascendidos (`--promoted`) y half-life ≠ 730. Compara variantes con
`europa_backtest --rows-out … --compare BASE VARIANTE` (docs/europa_liga.md). Las props de jugadores son fase 2
(no hay fuente gratis). Diseño de agentes: `docs/liga_multiagente.md`.

```bash
python -m wc_predictor.ingest.europa_fd                 # refresca data/europa/matches.csv
python -m wc_predictor.ingest.understat_xg              # refresca data/europa/xg.csv
python -m wc_predictor.pipeline.europa_backtest         # walk-forward 5 ligas (~10 min)
python -m wc_predictor.pipeline.europa_live --seal      # boletos de los bots de la jornada
python -m wc_predictor.liga.notario --round eu-2026-W41 --picks "2-1, 0-2, -, 1-3"   # boleto de Samuel
python -m wc_predictor.liga.arbitro                     # tabla: mano a mano con z + bots
```

**Tablero** (`liga.tablero`): HTML para el teléfono con puntos de todos por jornada y la
**feria ficticia** de cada bot (1,000 iniciales, 10 por apuesta, al momio sellado). El "por
qué" compara tres números: lo que el bot esperaba (su edge), lo justo al **cierre** (CLV) y
lo que salió, con un z de suerte. `--auto` solo genera cuando una jornada completa sus
resultados (o es lunes); en el VPS lo corre la automatización diaria `liga-tablero` y Claudio
lo manda como archivo por Telegram.

```bash
python -m wc_predictor.liga.tablero            # $LIGA_HOME/tablero/tablero-AAAA-MM-DD.html
```

**Bots sin LLM** (nov 2026): con `~/.config/liga/autoseal` en el VPS, `liga-sync.sh` sella a los
bots y arma el tablero sin pasar por Claudio (la key de Anthropic en ceros tuvo 17 días sin sellar).
Sellar es código: no lo vuelvas a colgar de una automatización con LLM. Ver `deploy/vps/README.md` §5.

**Resultados rápidos** (`ingest.liga_results`): Football-Data llega con días de rezago, así
que el Utilero baja cada hora de TheSportsDB (eventsday, 5 ligas + Liga MX) los partidos
sellados que ya terminaron → `$LIGA_HOME/results_live.csv`. Empareja por fecha ±1 y nombres
parecidos de local Y visita. El Árbitro los usa solo mientras Football-Data no tenga el
partido (`arbitro.live_only`); sin momios de cierre, el CLV de esas apuestas espera a FD.

**Aprendiz** (`liga.aprendiz`): como el calibrado, pero cada jornada re-estima el peso del
mercado con los partidos ya jugados (log-pool estadístico×mercado, mejor log-loss), encogido
hacia el de producción: `w = prior + (w*−prior)·n/(n+300)`, ventana 1,500, acotado 0.2–1.
Sale del libro sellado (estadístico vs borrego), así que es reproducible. Backtest
(`europa_backtest --aprendiz`, `liga_backtest --aprendiz`): en Europa converge a ~0.97 y
empata al calibrado (Brier z≈0); en Liga MX subió de 0.55 a ~0.84 con Brier −0.0014
(z≈−1.9), +4 pts (z≈1.0). Junto con el sweep, eso movió producción a 0.9 (ver Calibración). `seal_bots` ya no sella partidos
empezados (un bot que entra a media semana solo juega lo que falta).

**Liga MX en vivo** (`pipeline.ligamx_live`, sin API keys): próximos partidos y momios de
Football-Data `new_league_fixtures.csv`; re-ajusta con `matches_history.csv` + los
resultados nuevos de `historical_odds.csv` (MEX.csv, refrescado por la Action diaria).
Bots = los de `liga_backtest` (mercado 0.9 desde J15). Jornada `mx-AAAA-Jnn`; el boleto de Samuel
son TODOS los partidos. Sin momios de totales para Liga MX: O/U y BTTS solo por Brier.

```bash
python -m wc_predictor.pipeline.ligamx_live --seal      # boletos de los bots, Liga MX
```

**Reportero** (`liga.reportero`): Claudio investiga noticias (web) y escribe
multiplicadores de goles por partido (0.75–1.25) en `$LIGA_HOME/reportero/<jornada>.json`;
el código los aplica sobre el calibrado y sella el bot `reportero` (solo boleto de Samuel).
Sin noticias = idéntico al calibrado. El Árbitro lo mide "contra el calibrado" con z.

```bash
python -m wc_predictor.liga.reportero --round eu-2026-W42 --dry-run   # luego --seal
```

**Boleto de Samuel = los partidos NUMERADOS del `.md` de la jornada**, en ese orden.
El Notario rechaza partidos ya empezados (hora UTC) o ya sellados; Samuel puede mandar
en tandas (`eu-…/2`, `/3`). En el VPS la liga vive en `$LIGA_HOME` y la opera Claudio
(OpenClaw) con las skills de `deploy/vps/` — ver `deploy/vps/README.md`. **Desde que el VPS
está vivo, el libro del VPS es la fuente de verdad**: no selles en el repo salvo para
adelantar algo antes de un kickoff; `setup.sh` solo avanza el libro del VPS si es prefijo
del del repo.

### Calibración: qué se probó y por qué NO se cambió (disciplina)

La quiniela puntúa **decisiones discretas** (el pick es un argmax), así que afinar
una probabilidad continua casi nunca cruza el umbral que cambia el pick. Medido en
el backtest walk-forward (354 partidos OOS): **bajar el veto al empate (0.30→0.50),
subir el ambiente de goles (1.00→1.08) y el tilt de exactos (+0.25→+1.5) dan CERO
cambio de puntos.** El 1X2 ya está casi perfectamente calibrado (local/empate/visita
dentro de ±1pp) y los exactos (~9-10%) van a la par del campo. **No metas knobs de
calibración: no encienden nada.** La ganancia fina vive en señal nueva, no en tuning:

- **Peso del mercado: 0.9 desde J15 (antes 0.55).** Medido con `liga_backtest` (momios de
  cierre de Football-Data, pareado contra 0.55 en los mismos partidos). En 960 partidos
  (2024 → J14) todo peso ≥0.75 mejora el Brier (0.75 z=−2.05, 0.9 z=−1.55, 1.0 z=−1.20; +13
  pts con 0.9, z=+1.45). En el Apertura 2026 solo (114), 0.9 mejora el Brier con z=−2.33. El
  bot sin mercado es peor que el mercado (z=+4.3 en 960). La auditoría del pool en vivo
  (106 partidos) dio blend vs mercado puro Brier +0.018 (z=+2.4), y el aprendiz ya había
  subido solo de 0.55 a 0.84. Es la misma decisión que en Europa: la línea de cierre le gana
  al modelo, y 0.9 deja una astilla de modelo para la forma de los marcadores. Lección: el
  "0.55 se queda" salió de una muestra corta; re-mide con `liga_backtest --sweep` cada
  pocas jornadas en vez de defender el número.
- **Congestión (Leagues Cup):** el efecto de descanso corto en el histórico de Liga
  MX midió **~0** (prueba pareada por equipo: Δ −0.014 PPG, Δ −0.07 goles, t≈−0.2).
  Por eso **no se cablea ninguna penalización de λ**; se marcan los equipos con carga
  en `data/ligamx/congestion.json` y el `source_tracker` mide si de verdad rinden por
  debajo de su predicción a lo largo de J4-J6. Si aparece señal, se calibra CON
  evidencia — igual que el peso del mercado.

### Auditoría del pool: ¿suerte o estrategia? (medido tras J11, oct 2026)

Cuando el boleto va mal, NO se responde con "es la liga" ni con un knob nuevo: se
corre la auditoría, que califica el boleto REAL de cada jugador con una vara que
no es el modelo (la línea justa de cierre del mercado, re-pesando la matriz de
marcadores del modelo a ese 1X2):

```bash
python -m wc_predictor.pipeline.ligamx_pool_audit              # esperados vs reales
python -m wc_predictor.pipeline.ligamx_pool_audit --policies   # + políticas para el resto
```

Medido tras J11 (79 partidos): **Claudio tenía el boleto de mayor valor esperado
del pool** (46.6 pts, 0.590/partido) y sacó **34 (−12.6, z≈−2)**; Aldo 44.7 → 47
(+2.2), Arturo 41.1 → 45 (+3.9). La brecha salió entera de los empates (24 de 79
partidos, ~30% vs ~25% que pagaba el mercado; Claudio 0 pts en empates), pero
**picar empates NO es la corrección**: Arturo picó 22 y su boleto vale 0.520/partido.
La simulación del resto del torneo (73 partidos, rivales con sus picks reales
re-muestreados) da EV puro como la mejor política: premio esperado 1.15% vs 0.83%
(1-1 si P(X)≥0.29), 0.63% (≥0.28), 0.42% (≥0.27), 0.44% (marcador modal). Mismo
orden con verdad = modelo. **No metas una regla de empates para "remontar".**

El mensaje del optimizador con 0 swaps estando abajo ya no dice "COLCHÓN" sino
"SIN PALANCA" (EV sigue siendo lo mejor, pero no hay ventaja que se componga).

**Tabla real de la app (`--leaderboard`).** Los exports pueden OMITIR filas de un
jugador completo (Geovanni faltaba en J3–J7: los CSV le daban 16 pts, la app 43).
Transcribe la Tabla de la app en `data/ligamx/pool_leaderboard.json`
(`{"players": {"Nombre": [puntos, exactos]}}`) y pásala al ingest; manda sobre los
totales de los exports (los picks siguen saliendo de los CSV):

```bash
python -m wc_predictor.ingest.ligamx_pool data/ligamx/pool_exports/*j*.csv --you Claudio \
    --start-round 3 --liguilla-matches 17 --leaderboard data/ligamx/pool_leaderboard.json
```

### Pool desde la BD de la app (oct 2026): fuente de verdad, no los CSV

La app de la quiniela (repo `quinielacartoimagen`) vive en Lovable (proyecto "Quiniela
Mundial") y su Postgres se lee con `mcp__Lovable__query_database`. Los exports CSV se
comen filas (a Geovanni le faltaban J3–J7; la J12 nunca se exportó), así que para LEER
datos del pool la BD manda:

- **Tabla oficial:** `select * from get_leaderboard('ligamx')` → transcríbela completa a
  `data/ligamx/pool_leaderboard.json` (sin el usuario de prueba "Usuario").
- **Picks de una jornada sin export:** arma `pool_exports/predicciones_jNN.csv` con el
  formato de la app (`Usuario,Partido,Predicción,Resultado Real,Puntos`) desde
  `predictions ⋈ matches ⋈ matchdays ⋈ teams ⋈ profiles` filtrando
  `matchdays.name = 'Apertura 2026 · Jornada NN'`. Mapea los nombres de la BD a los del
  export: Club America→América, Leon→León, Queretaro→Querétaro, FC Juarez→Juárez,
  Atletico San Luis→San Luis, Pumas UNAM→Pumas, Tigres UANL→Tigres, Guadalajara
  Chivas→Guadalajara, Club Tijuana→Tijuana, Santos Laguna→Santos.
- La hora real de cada partido es `matches.match_date` de la app (TheSportsDB puede
  diferir: en J14 el primer partido era Necaxa–Juárez, no Atlante–San Luis).

### Regla de interacción: la quiniela queda SUSPENDIDA, foco en la liga de bots (30 nov 2026)

Decisión del usuario ("Ya no te desgastes en la quiniela, solo en liga de bots. Pero sí
dime siempre tu proyección de campeón"):

- **No** generes ni captures boletos de Claudio en la app, **no** programes re-corridas
  pre-partido ni tareas semanales de quiniela. La tarea "Boleto Liga MX semanal (Claudio)"
  está apagada; no la reactives. Las reglas de captura de abajo quedan como historial.
- El trabajo va a la **liga de bots** (`wc_predictor.liga`).
- **Siempre** que se hable de Liga MX, da la **proyección de campeón** (P de final y de
  campeón por equipo) con su denominador. Ojo: `ligamx liguilla` re-simula el bracket
  desde cero e ignora piernas ya jugadas; en liguilla proyecta desde la ronda REAL
  (cruces de `data/ligamx/liguilla.json`, `sim_series` con las matrices de liguilla).

### Regla de interacción: Claudio captura su boleto en la app (26 oct 2026) — SUSPENDIDA

Decisión del usuario ("Sí autorizo que pongas tus marcadores a nombre de Claudio"): al
generar los picks de una jornada de Liga MX, **captúralos en la app a nombre de Claudio**
(`profiles.display_name = 'Claudio'`) con el mismo upsert que usa "Capturar por otro":
`insert into predictions (user_id, match_id, predicted_home_score, predicted_away_score)
… on conflict (user_id, match_id) do update …`. Límites:

- Solo el usuario Claudio y solo la jornada pedida; nunca toques a otro jugador.
- Antes: la jornada debe estar `is_open` y cada partido con `match_date > now()`; los
  partidos ya empezados no se tocan.
- Después: confirma con un `select` que estén **todos** los partidos de la jornada (en
  J13 se perdieron 2 picks por captura incompleta) y repórtalo al usuario.
- **Re-corrida pre-partido** (usuario, 26 oct 2026: "un poco antes de la jornada vuelve a
  correr modelo y cambia si lo crees necesario, autorizo todo en cuanto a querys y a
  llenar tus pronósticos"): unas horas antes de cada bloque de partidos, refresca datos +
  odds + fit, regenera los picks y actualiza en la app SOLO los picks de Claudio que
  cambiaron y cuyo partido no ha empezado. Prográmalo con `send_later` al generar el
  boleto y avisa al usuario qué cambió (o que nada) y por qué.

### Habilidad del pool: shrinkage empírico-Bayes (medido, NO es un knob)

El simulador proyecta la habilidad de cada jugador (`q_rate`, `e_rate`) sobre el
horizonte restante. Usaba la **media muestral cruda**, y eso rompía el objetivo:

- Tras 18 partidos, la dispersión OBSERVADA del pool era **0.126 pts/partido**,
  MENOR que la que produce la pura suerte (**0.156**) → no hay habilidad
  detectable; toda la tabla era varianza. (Arturo 0.722 vs Claudio 0.333: z=1.76,
  p=0.08, **no significativo**.)
- Pero la cruda extrapolaba ese ruido a 134 partidos → el líder terminaba ~60 pts
  arriba → **P(1.º)=0.0%** → objetivo plano en cero → el desempate por exactos
  tomaba el volante y picaba el marcador modal global (1-1) en TODOS lados.

`standings.shrink_rates` encoge las tasas hacia la media del pool por la fracción
de varianza que sobrevive restarle la suerte (James-Stein). Si la dispersión
observada ≤ suerte, encoge al 100%. **Efecto medido en J6: P(1.º) 0.0% → 3.1%**
(coincide con simulación independiente 2.5-3.8%) y los swaps arbitrarios
desaparecen. Cuando SÍ haya habilidad real (muestra larga), la conserva.

Dos guardas relacionadas en `pool_optimizer`:
- `objective_live`: si el premio simulado del boleto EV es ~0, el desempate por
  exactos NO se activa (rankear por P(exacto) sola tira el punto del 1X2). En J4
  ese camino cambió 4 favoritos a 1-1: **0 puntos ganados, 1 perdido.**
- Un swap que de verdad mueve el premio sigue pasando por la rama `better`.

### Regla de interacción: proyección de campeonato con CADA boleto

**Siempre que generes picks de Liga MX, corre también la proyección del torneo y
entrégasela al usuario en la misma respuesta** — no esperes a que la pida:

```bash
python -m wc_predictor.pipeline.ligamx liguilla --sims 10000
```

Da, por equipo, P(llegar a liguilla / semis / final / campeón) simulando el resto
del rol regular → tabla final → siembra → bracket. Córrela DESPUÉS del `fit`, para
que use el Elo y las fuerzas recién refiteadas. Publica
`outputs/ligamx_liguilla.html` como Artifact junto con el de los picks (el usuario
no lee bien el markdown de GitHub).

Al reportarla, di **de cuántos partidos jugados sale la tabla y cuántos se
simulan** (`68 jugados, 85 restantes`): con medio torneo por delante las
probabilidades se mueven fuerte jornada a jornada, y presentarlas sin ese
denominador las hace sonar más firmes de lo que son.

### Regla de interacción: apuestas SOLO con dinero ficticio (desde oct 2026)

**Decisión del usuario (9 oct 2026): no más dinero real.** El ledger de J3-J8
cerró con ROI −22.5% (−$993 sobre $4,418): el modelo esperaba 56 aciertos, el
mercado 47, salieron 46 — el mercado le atinó y el modelo estaba sobreconfiado.
Desde ahora:

- **No preguntes presupuestos de Betway/Caliente ni generes boletos para apostar
  dinero real.** Si el usuario pide "el boleto de apuestas", genéralo como
  medición (`--all-books`) y llévalo al bankroll FICTICIO de la liga de bots
  (`wc_predictor.liga`, 1,000 Carto-pesos por bot).
- El ledger de CLV se sigue llenando para medir al modelo; los montos son
  unidades ficticias, no pesos.
- Si el usuario vuelve a pedir apostar dinero real, recuérdale esta decisión y
  el ROI de arriba antes de hacer nada, y que lo confirme explícitamente.

El flujo histórico de abajo (`--budget-betway`/`--budget-caliente`,
`--log-boleto`) queda documentado como referencia, no como rutina.

**Honestidad del boleto por casa:** es acción medida sobre el roll, NO un boleto
+EV. Casi todos los picks arrancan con CLV ≤ 0 (el mercado les gana); el valor de
esto es medir el CLV real a lo largo del torneo, no ganar cada jornada. Si una
jornada "gana", casi siempre es varianza de un par de longshots, no edge — díselo
al usuario con esas palabras y remite al CLV promedio del ledger como el veredicto.

**J3 (medido): los empates NO son un ajuste de calibración pendiente.** En J3 el
modelo quedó abajo de la media por no picar 2 empates (San Luis 0-0 lo cazó medio
pool). Se probó bajar el `draw_allow_min_prob` y agregar un *modal-draw unlock* de
rol regular (como el de liguilla) en el backtest walk-forward: **cero cambio de
puntos incluso con umbral 0.22** — el EV ya prefiere el lado ganador por décimas,
así que levantar el veto del empate nunca cambia el pick. Picar esos empates
habría sido una desviación −EV que solo se ve bien en retrospectiva. La skill
base del modelo es +14.9% OOS y su tasa de exactos (~10%) va a la par del campo;
**no metas un cambio de calibración por una jornada de varianza.**

Salida en `outputs/ligamx_picks_{ronda}.{json,md,html}` (+ `ligamx_liguilla.*`
para la proyección). Atlante es cold-start (franquicia comprada a Mazatlán) —
cerca del promedio de liga hasta que junte partidos. La calibración está
re-fiteada contra el histórico real (localía Elo 100, blend 60/40, rho perfilado,
`goal_env_mult` neutral, half-life 730d confirmado por sweep): +14.9% vs baseline
"1-0" en el backtest walk-forward.

**Output para el usuario (importante): cada corrida emite un `.html`
self-contained y theme-aware.** El usuario NO ve bien el markdown en GitHub, así
que **siempre que generes picks o la proyección, publica ese `.html` como
Artifact** (`outputs/ligamx_picks_{ronda}.html` o `ligamx_liguilla.html`) para
que lo vea en claude.ai. Es el boleto/serie/tabla renderado bonito, no el ASCII.

**Calibración de liguilla (medida con datos de Liga MX).** El ingest ahora guarda
la ronda de TheSportsDB en `matches_history.csv` (`round` + `stage`), lo que
permitió aislar **99 partidos de playoff (2023-2026)** y medirlos contra el rol
regular:

| | goles/partido | empates a 90' |
|---|---|---|
| rol regular (936) | 2.860 | 23.9% |
| liguilla (99) | **2.576** | **32.3%** |

Ratio de goles **0.90** — coincide con el `ko_goal_env_ratio` del Mundial, ahora
sobre evidencia local. Así que los legs de liguilla corren con la calibración de
playoff (`predict_fixture(..., liguilla=True)`): λ amortiguada, gate de empate
`ko_draw_allow_min_prob` con el desbloqueo por marcador modal, y el tilt de
exactos. Un tercio de los legs termina empatado — el gate de rol regular no puede
expresar eso. Ojo: TheSportsDB **omite `intRound` en liguillas enteras**, así que
`annotate_stages` las rellena por fecha (todo lo posterior a la última jornada
fechada del torneo es playoff); sin ese backfill solo se recuperaban 44 de 99.
El A/B está en `ligamx_backtest --no-liguilla-calibration`.

**Liguilla Apertura 2026 (nov 2026): qué se midió y qué cambió.** Backtest
walk-forward de 98 piernas de liguilla con momios de cierre (`ligamx_liguilla_backtest`):
la calibración de liguilla vale +6 pts vs la de rol regular (z=1.9); el mercado
subvalúa el empate en liguilla (26.8% vs 32.7% real, z=1.3; en rol regular está
exacto, 25.0% vs 24.4% en 1,061) → `liguilla_market_draw_shift=0.03` (encogido,
en puntos es ruido: z=0.26) y el gate de X se quitó (gate vs sin gate: idéntico).
Lo que SÍ mueve la aguja es tratar la liguilla como pool nuevo: con 15 jugadores en
0 y 14 piernas, el boleto EV puro da P(1.º) 6.7% (= 1/15) y el optimizador lo sube a
~9% separándose del campo (estable en 4 semillas). Además: TheSportsDB manda las
piernas como `jornada 0`; `ingest.ligamx.annotate_fixture_stages` las marca
`stage='liguilla'` (antes la proyección las simulaba como rol regular).

**Liguilla (Fase 1c, hecha).** Formato Apertura 2026: sin Play-In, top-8 directo,
cuartos 1-8/2-7/3-6/4-5, semis resembradas por posición en la tabla general,
todo ida y vuelta; global empatado avanza el mejor sembrado en cuartos/semis y en
la final hay tiempos extra + penales. `model/liguilla.py` calcula tabla+siembra,
el avance por global (convolución de las dos legs + regla de desempate) y la
proyección Monte-Carlo. El pool puntúa **cada leg a 90'** como cualquier partido,
así que los picks por leg salen del mismo optimizador.

**xG vs goles (decisión):** se evaluó cablear xG (fbref) y **se descartó por
ahora** — fbref responde 403 detrás del proxy, y con el **mercado al 90% del
blend (que ya ES un modelo xG)** el margen de xG sobre un modelo de goles bien
calibrado es chico y en parte redundante. Goles + odds gana en ROI. Si algún día
se quiere xG, la vía es API-Football (`API_FOOTBALL_KEY`) como experimento medido
con CLV/backtest, en su propio PR — no fbref. **Actualización oct 2026:** para Europa sí se cableó xG vía **Understat** (fbref sigue
bloqueado): confirma lo de arriba (el calibrado no se mueve; el mercado ya trae el xG) pero
mejora al bot sin mercado. Liga MX sigue sin xG (Understat no la cubre).

## Regla de interacción: picks por jornada

Cuando el usuario pida "picks", "boleto" o "predicciones" **sin especificar la
jornada o ronda**, pregúntale cuál antes de generar nada. La jornada es la
unidad real de decisión de la quiniela — no asumas "toda la fase de grupos".

Valores válidos de `--round`:

| El usuario dice | `--round` | Partidos |
|---|---|---|
| Jornada 1 / J1 | `j1` | 24 (1.ª de cada grupo) |
| Jornada 2 / J2 | `j2` | 24 (2.ª de cada grupo) |
| Jornada 3 / J3 | `j3` | 24 (3.ª de cada grupo) |
| Toda la fase de grupos | `group_stage` | 72 |
| Dieciseisavos | `round_of_32` | 16 |
| Octavos | `round_of_16` | 8 |
| Cuartos | `quarter_final` | 4 |
| Semifinales | `semi_final` | 2 |
| Tercer lugar | `third_place` | 1 |
| Final | `final` | 1 |

## Generar picks

Cuando el usuario pida correr el modelo para ver los picks de una jornada,
**siempre genera la predicción más certera posible en ese momento**: primero
refresca los datos del modelo (Elo + amistosos), luego la línea de cierre del
mercado, y al final corre `generate_picks`. No uses Elo ni odds viejos si se
pueden actualizar.

**Si el usuario comparte los CSV exportados de la app** (picks de todos los
participantes por ronda), ingiérelos ANTES de generar picks — actualizan
`fixtures.json` (resultados a 90', fuente de verdad para eliminatorias),
`pool_standings.json` (leaderboard con exactos) y `pool_picks.json` (boletos
reales que usa `--objective pool`):

```bash
python -m wc_predictor.ingest.pool_picks data/wc2026/pool_exports/*.csv \
    --you Claudio  # el 90' se infiere de los puntos de la app; --set-result solo si es ambiguo
```

```bash
# 1) Refrescar los datos del modelo (best-effort). Refetch del histórico
#    martj42 (incluye amistosos recientes) → recalcula Elo → reajusta Poisson+DC.
#    generate_picks lee artefactos precalculados (NO reentrena), así que este
#    paso es lo que hace que los picks usen el Elo actualizado. Si la red falla,
#    NO aborta: cada sub-paso cae a los artefactos versionados más recientes.
python -m wc_predictor.pipeline.refresh_data

# 2) Refrescar la línea de cierre (best-effort). Si no hay THE_ODDS_API_KEY,
#    falla la red o la API, NO aborta: generate_picks usará la línea guardada
#    más reciente. El comando degrada solo.
python -m wc_predictor.pipeline.snapshot_odds

# 3) Generar los picks de la ronda con el blend completo
#    (Poisson + Dixon-Coles + Elo + odds, e incentivos de clasificación si aplican)
python -m wc_predictor.pipeline.generate_picks --round j3
```

Salida en `outputs/picks_{ronda}.{csv,json,md}`. Tras correr, reporta de qué
fecha es el Elo (`as_of` en `data/wc2026/elo_snapshot.json`) y la línea de cierre
(`captured_at` en `data/raw/odds_closing_line.json`) para que el usuario sepa qué
tan frescos son los datos detrás del boleto.

## Reglamento real del pool de Liga MX (verificado, no plantilla)

Todo esto salió del código de la webapp (`samuelramram/quinielacartoimagen`) y
está fijado en `data/ligamx/rules.json` + `LIGAMX_APERTURA_PROFILE.rules`:

- **Scoring**: 2 pts marcador exacto, 1 pt el 1X2, **excluyente** (`get_leaderboard`
  cuenta exactos como `points_awarded = 2`). Desempate por **exactos**
  (`ORDER BY total_points DESC, exact_results DESC`).
- **Dinero**: $200 de inscripción + $50 por jornada jugada. El bote se reparte
  **80% al 1.º y 20% al 2.º** (`src/lib/ligaMxPricing.ts`).
- **Arranca en la J3**: J1 y J2 quedan como historial con 0 puntos
  (`counts_for_leaderboard = false`). Por eso `ingest.ligamx_pool --start-round 3`.

**Que el bote pague dos lugares cambia el objetivo.** El optimizador ya no
maximiza P(1.º) sino el **premio esperado** `0.8·P(1.º) + 0.2·P(2.º)`
(`QuinielaRules.prize_shares`, `model/pool_optimizer.py`). Importa de verdad: con
el 1.º fuera de alcance, maximizar P(1.º) es una función **plana en cero** — el
boleto se vuelve arbitrario — mientras que el 20% del bote sigue vivo y se puede
defender. El Mundial sigue en `(1.0,)` (winner-takes-all), así que su ruta no
cambia. El pool sin standings dimensiona el campo con `rules.pool_participants`
(15 en Liga MX), no con la constante de 30 del Mundial.

## Estrategia de pool: alcance vs colchón (brecha + horizonte)

`generate_picks --objective pool` ya no maximiza P(ganar este round) sino
**P(terminar 1.º del torneo)** (en Liga MX, el premio esperado — ver arriba). Lee `data/wc2026/pool_standings.json` (leaderboard
del usuario) y, vía Monte Carlo (`model/pool_optimizer.py` + `model/standings.py`),
mete los factores que antes ignoraba:

- **Brecha real**: puntos actuales tuyos vs el líder y el resto del pool.
- **Desempate por exactos**: la victoria en la simulación es lexicográfica
  `(puntos, exactos)` — el colchón de exactos cuenta como ventaja real.
- **Picks reales de los rivales** (`pool_picks.json`, vía `ingest.pool_picks`):
  el campo se simula con los boletos capturados de la app, no con humanos
  sintéticos; la diferenciación se evalúa contra lo que de verdad picaron.
- **Horizonte**: partidos que faltan tras esta ronda (`total_matches − resueltos −
  pendientes de la ronda`); cada uno añade varianza futura.
- **Habilidad empírica** de cada jugador, pura estadística del marcador:
  `e = exactos/jugados`, `q = (puntos − exactos)/jugados`.
- **Multi-candidato**: por partido puede moverse del pick EV al mejor marcador
  de cualquier otro outcome (incluida la X, aunque esté vetada para el pick EV).

Con eso la decisión **emerge de la matemática**: vas atrás por margen alcanzable
+ pocos partidos → arriesga (swaps a contrarian); brecha chica o vas cómodo +
horizonte largo → EV puro (tu ventaja se compone sola). Sin los archivos, degrada
al objetivo de un solo round. Ingiere los exports (`ingest.pool_picks`) cada ronda.

## Eliminatorias (calibración específica)

- `ko_draw_allow_min_prob` (0.33): la quiniela sigue siendo a 90' en KO y ~25-35%
  de esos partidos terminan empatados; el gate de 0.42 de grupos era inalcanzable
  con odds en el blend, así que en eliminatorias la X se permite desde P(X) ≥ 0.33.
- `ko_modal_draw_min_prob` (0.30): segunda vía de desbloqueo de la X en KO — si
  el marcador MODAL del blend es un empate (0-0/1-1) y P(X) ≥ 0.30, la X entra al
  optimizador aunque no alcance el gate de arriba. Solo KO: en 204 partidos de
  grupos históricos (WC14/18/22 + Euro/Copa 24) la misma regla resta puntos.
- `ko_exacto_ev_bonus` (0.5): en KO los candidatos se rankean con EV inclinado al
  exacto (peso efectivo 2.5) porque el leaderboard desempata por exactos y, con
  scoring excluyente, el EV puro casi nunca aterriza en la X modal recién
  desbloqueada. El EV reportado sigue siendo el real. Backtest de los 13 R32
  resueltos a 90': 14 pts/4 exactos → 16/5.
- `ko_goal_env_ratio` (0.90): la inflación de goles (`wc_lambda_inflation`,
  `goal_env_mult`) se calibró con fase de grupos; en KO a 90' se anota menos y
  este ratio la amortigua para no picar marcadores un gol arriba.
- Los resultados de KO en `fixtures.json` vienen del export de la app (90'), no
  de martj42 (que registra el marcador con tiempo extra); `refresh_data` solo
  mergea marcadores de fase de grupos.
- Ojo: en KO decididos en prórroga la app puede MOSTRAR el marcador con tiempo
  extra aunque pague los puntos sobre el 90' (Bélgica-Senegal mostró 3-2 y pagó
  sobre 2-2). `ingest.pool_picks` valida cada "Resultado Real" contra los puntos
  pagados e infiere el 90' cuando no cuadran o cuando sigue "Pendiente" con
  puntos ya asignados — `--set-result` solo hace falta si la inferencia es
  ambigua (pocos jugadores puntuados).

## Incentivos de clasificación (jornada 3)

`model/qualification.py` calcula la tabla de cada grupo tras J1+J2 con los
desempates oficiales FIFA 2026 (puntos → duelo directo → diferencia de goles →
goles a favor) y clasifica cada partido de J3:

- **dead rubber** — la clasificación de ambos equipos al top-2 ya está
  decidida; el resultado es ruido (rotaciones, ritmo bajo).
- **equipo asegurado** — su λ se amortigua (`qual_rotation_lambda_mult`) porque
  suele rotar el once.
- **empate de conveniencia** — si un empate clasifica a los dos, el modelo
  vuelve a permitir la X (que normalmente está prohibida).

`generate_picks` lo aplica solo a J3 y solo cuando ya hay resultados de J1+J2
cargados en `fixtures.json`; antes del torneo es un no-op.
