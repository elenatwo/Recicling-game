ECO BLAST · Versión 1.0.0
=========================

Puzle de bloques 8 × 8 sobre reciclaje y recuperación de ecosistemas.
Todo el juego está en un único archivo: index.html (HTML, CSS, JavaScript,
ilustraciones SVG, iconos, sonidos sintetizados y contenido educativo).
No necesita instalación, servidor ni conexión a Internet.


1. CÓMO EJECUTARLO
------------------
1. Descomprime la carpeta.
2. Haz doble clic en index.html (o ábrelo con Chrome, Edge, Firefox o Safari).
3. Pulsa «Jugar».

El progreso (récord, estadísticas, logros, configuración y partida en curso) se
guarda automáticamente en el almacenamiento local del navegador.

Si el navegador no permite guardar datos al abrir archivos locales (file://),
el juego funciona igualmente en memoria y muestra un aviso. Para habilitar el
guardado en ese caso, sirve la carpeta con un servidor local, por ejemplo:
    python -m http.server 8000
y abre http://localhost:8000 en el navegador.

Importante: el guardado pertenece a cada navegador y a cada ordenador. Copiar
index.html a otro equipo no copia las partidas ni las estadísticas.


2. REGLAS
---------
- Tablero de 8 × 8 y tres piezas disponibles. Se usan en cualquier orden y no
  se pueden girar. Cuando se usan las tres, aparecen tres nuevas.
- Arrastra una pieza al tablero. Solo se coloca si todas sus casillas quedan
  dentro y libres; si no, vuelve a su sitio sin penalización.
- Una fila o columna completa se elimina. Los demás bloques no se mueven.
- La partida termina cuando ninguna pieza disponible cabe en ningún sitio.

Puntuación
- 1 punto por bloque colocado.
- 80 puntos por línea + 40 por cada línea adicional en el mismo movimiento
  (1 línea = 80, 2 = 200, 3 = 320, 4 = 440).
- +30 por cada línea formada por un único tipo de residuo.
- Combo: movimientos consecutivos que eliminan líneas multiplican la
  puntuación de eliminación: ×1; ×1,25; ×1,5 … hasta ×3 (combo 9 o más).
  Un movimiento sin eliminar líneas reinicia el combo.

Residuos (colores de los contenedores en España)
- Amarillo: envases de plástico, latas y briks.
- Azul: papel y cartón.
- Verde: envases de vidrio.
- Marrón: residuos orgánicos.

Aventura infinita (un único modo)
- Océano (0–3.000), Bosque (3.000–7.000), Ciudad (7.000–12.000),
  Ártico (12.000–18.000) y, desde 18.000, Planeta Tierra saludable.
- La contaminación de cada ecosistema baja del 100 % al 0 % con la puntuación.
  El cambio de ecosistema no reinicia el tablero ni la partida.
- Los residuos reciclados y la contaminación son representaciones virtuales
  con fines educativos.

Controles
- Ratón o pantalla táctil: arrastrar y soltar.
- Teclado: 1, 2, 3 eligen pieza; flechas la mueven; Intro o Espacio la
  colocan; Esc cancela o pausa; P pausa.


3. INFORMACIÓN TÉCNICA
----------------------
- Arquitectura: el estado de la partida es un objeto serializable y es la
  única fuente de verdad. Módulos lógicos: GameEngine (reglas), BoardManager,
  PieceCatalog/PieceManager, ScoreManager, EnvironmentManager,
  StatisticsManager, AchievementManager, EducationalContent, StorageManager,
  AudioManager (Web Audio API), ParticleSystem (canvas), AnimationManager,
  UIManager y vistas (tablero, piezas, paisajes), InputManager (Pointer Events
  y teclado) y EcoBlastApp (máquina de estados: MENU, PLAYING, DRAGGING,
  RESOLVING_MOVE, PAUSED, GAME_OVER, STATISTICS, ACHIEVEMENTS, SETTINGS,
  HOW_TO_PLAY, ABOUT).
- Cada movimiento se resuelve de forma indivisible sobre una copia del estado
  (colocar, detectar filas y columnas, eliminar casillas únicas, puntuar,
  combos, ecosistemas, estadísticas, piezas nuevas y detección de final).
  Después se guarda y, por último, se animan los resultados.
- El ecosistema y la contaminación se calculan siempre a partir de la
  puntuación, por lo que no pueden contradecirse.
- Guardado: clave única «ecoBlast.save.v1» con número de versión y de revisión.
  Los datos se validan al cargar; una partida dañada se descarta sin perder las
  estadísticas. La finalización es idempotente (cada partida se contabiliza una
  sola vez). Si otra pestaña modifica el guardado, esta pestaña se pausa, avisa
  y deja de escribir para no sobrescribirlo. «Restablecer progreso» solo borra
  las claves que empiezan por «ecoBlast.».
- Generación de piezas: aleatoria ponderada (30 % pequeñas, 50 % medianas,
  20 % grandes), ajustada tras simular partidas. No se manipula la dificultad.


4. PRUEBAS INTERNAS
-------------------
Abre index.html?test=1 para ejecutar las 53 pruebas automáticas de la lógica
(tablero, líneas, intersecciones, puntuación, combos, ecosistemas, guardado,
datos dañados, duplicados, almacenamiento bloqueado y una simulación de 2.000
movimientos). Las pruebas no modifican tu progreso.
