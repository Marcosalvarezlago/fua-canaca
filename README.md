# 🌵🍺 ¡FUA! La Leyenda del Canaca

Runner infinito 2D psicodélico con las voces inmortales de la peda mexicana:
**El Canaca** (Guillermo López Langarica, *El Show de la Barandilla*, 2002),
**El Fua** (Julio César Segura, Tepic, 2011 — la *Fuerza Universal Aplicada*),
el **Dios Eolo** (*«¡Yo poleo con la gente mala!»*) y el **Tranquilamente**.
Los personajes **hablan** (síntesis de voz del navegador, es-MX) y sueltan
sus frases transcritas literalmente de los videos reales.

## 🎮 La mecánica

- **LA MISIÓN: recuperar los $50,000 del Canaca** — sus cien billetes de a
  quinientos. Los hay por el camino y **cada monstruo suelta $500 al morir**.
  Al juntarlos, ganas — y **el récord es lograrlo en los menos metros**
  (guardado en tu navegador; mientras no ganes, tu récord es el máximo
  dinero recuperado).
- **Cuatro sustancias, cuatro barras** (toca una barra en el juego para ver su
  ficha completa — el juego se pausa):
  - 🍺 **Peda** (chelas, tequila): alimenta el grito ¡FUA!… pero la cámara se
    tambalea y lo ves todo doble.
  - 🌿 **Mota** (churros): flotas más… pero la pantalla respira y la cámara
    se vuelve perezosa.
  - 🌵 **Peyote**: los colores se invierten y los píxeles se corrompen en fractal.
  - ❄️ **Perico** (grapas): vas MUCHO más rápido… pero todo vibra.
- Cuando una barra se llena, **su icono dorado aparece pulsando en pantalla**:
  **tócalo** (o toca la barra, o el botón dorado, o pulsa `F`) y desbloqueas su
  **modo sayayin** — en todos eres **inmune y matas monstruos de un toque**:
  - 🌈 **MODO FUA**: vuelas, con claridad total.
  - 💨 **MODO HUMO**: flotas y saltas infinito.
  - 🍄 **MODO PEYOTE**: el mundo entero va a cámara lenta.
  - ⚡ **MODO PERICO**: velocidad turbo y saltos más largos.
  - 🐍✨ **¿Las cuatro llenas? MODO QUETZALCÓATL**: todo a la vez.
- Sin barra llena, el grito **¡FUA!** gasta 10 de peda: te despeja y tumba
  enemigos (que también sueltan sus $500).
- A partir de los $40,000, **San Canaca te acompaña** (aureola 😇).
- **Bestiario** (la dificultad crece con los metros): pisa a **El Crudo**;
  esquiva al **Zopilote** que ondula por el aire y al **Chupacabras** que brinca
  hacia ti; y a **los judiciales** ni los pises ni los toques —
  *«¡me amarraron como puerco!»*.
- **Eventos aleatorios**: el viento del Dios Eolo, lluvias de chelas y
  operativos de los judiciales.

## 🏆 Ranking

Durante la partida solo ves **tu récord personal**. Al terminar ves el
**ranking de los mejores** (los que recuperaron los $50,000, ordenados por
menos metros; si nadie ha ganado aún, por más billetes). Para entrar al
ranking, **escribe tu nombre y pulsa GUARDAR** al final de la partida —
si no lo guardas, tu marca no se registra.

El ranking es **global y automático**: todos los jugadores comparten la misma
tabla mediante **Firebase Realtime Database**, con autenticación anónima y
reglas de servidor. Nadie tiene que crear una cuenta ni configurar claves. Si
el servicio no está disponible, el juego conserva temporalmente un ranking
local en el dispositivo.

## ⌨️ Controles

**Teclado**: `←` `→` (o `A`/`D`) · salto `Espacio`/`↑`/`W` · ¡FUA! `F` o `Shift`
**Móvil**: botones en pantalla ◀ ▶ FUA ⤴ · 🔊 arriba a la derecha silencia las voces

## 🕹️ Jugar en local

Un solo archivo `index.html`, sin dependencias:

```bash
python -m http.server 8080
# abre http://localhost:8080
```

Hecho con 🖥️ [Claude Code](https://claude.com/claude-code).
