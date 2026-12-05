# Roadmap

Ideas y funcionalidades grandes a medio/largo plazo. **Sin fechas y sin seguridad de que
se hagan**: el orden se reajusta por impacto. Lo que ya es una tarea concreta vive en
[`TODO.md`](TODO.md); lo ya publicado, versión a versión, en [`CHANGELOG.md`](CHANGELOG.md);
y el detalle de lo que antes figuraba aquí como «Hecho», en
[`docs/HISTORIAL.md`](docs/HISTORIAL.md).

## Lo que ya existe (resumen)

- **Juego:** campaña de niveles fijos con jefe y final, modo sin fin (ranking propio), combo
  de puntuación, cifras flotantes de daño y temblor de pantalla.
- **Progresión:** monedas y árbol de 30 mejoras permanentes; guardado de la campaña
  (continuar / elegir nivel / nueva partida) y disparo automático opcional.
- **Opciones:** volumen, idioma (español e inglés), controles reasignables, interruptores de
  temblor, cifras de daño y FPS.
- **Menú:** pantalla de novedades tras actualizar e historial de versiones.
- **Distribución:** `.zip` portable e instalador de Windows en cada Release, con aviso y
  actualización desde el juego (verificada con SHA-256).
- **Base técnica:** datos de niveles y de dificultad en tablas, hojas de sprites, herramienta
  de balance (`tools/balance.py`), suite de tests headless y CI.

## Nota sobre assets

**Ya no se añadirán assets nuevos** (arte ni sonido): el autor los reserva para un futuro
juego en Unity. Aquí se sigue añadiendo lógica y sistemas, y como mucho algún icono suelto;
lo que dependía de arte nuevo está en «Ideas descartadas».

## Ideas

### Combate y contenido
- **Jefe con fases** — por umbral de vida, cambiando de patrón (depende de los patrones de
  disparo, que están en `TODO.md`).
- **Mini-jefe** — variante reforzada y más grande de un enemigo normal (más vida, quizá un
  patrón extra); reutiliza el sprite existente, sin ser una pieza nueva.
- **Habilidades nuevas (antes «ítems»)** — al quitar los ítems de la partida, el **escudo
  temporal** y la **bomba de pantalla** (daño en área + limpia balas) dejan de encajar como
  objetos que caen; podrían volver como habilidades del árbol. Cada una necesitaría un icono
  suelto. Pendiente de decidir ahora que el reequilibrio ha terminado.
- **Partículas de impacto** (hoy solo hay explosión al morir, no al golpear) — dibujadas por
  código, sin assets.
- **Boss Rush**: encadenar solo jefes. No prioritario; depende de cuántos jefes acabe teniendo
  la campaña.

### Interfaz y experiencia
- **Intro / transiciones entre niveles** con narrativa ligera — el autor revisa y ajusta, la
  redacción la propone Claude.
- **HUD reescalable y más limpio** — con cuidado: el juego es vertical (nave abajo, enemigos
  desde arriba) y hay que comprobar cómo queda en cada cambio.
- **GIF del juego en el README**.
- **Soporte de mando (Xbox)** — el autor tiene un mando para probarlo.
- **Logros** — no ahora, posible más adelante.

### Distribución y comunidad
- **Builds de Linux/macOS** en `build.yml` — hoy no se pueden probar; se retoma si hace falta.
- **Publicación en itch.io** — la hace el autor; candidato natural: cuando la progresión y algo
  del contenido nuevo estén listos, para enseñar algo más que el juego base.
- **Ranking online** — necesita un sitio donde guardar las puntuaciones (servidor/base de
  datos). El juego tiene que seguir siendo 100 % gratis de mantener, así que solo si aparece
  una opción con capa gratuita seria y sin complicar demasiado el proyecto. Sin prisa.

## Ideas descartadas

Registro de lo que se propuso y no se hizo; nunca se borra una entrada. Las fechas marcadas
«por confirmar» son las de git (cuándo entró la idea en este documento), no necesariamente
las de la decisión.

- **Assets nuevos en general** (arte y sonido) (2026-09-20, por confirmar) — el autor prefiere
  reservarlos para un futuro juego en Unity, que le resulta más cómodo para trabajar en un
  videojuego. Este proyecto sigue con el arte que tiene. Las hojas de sprites ya están listas
  por si algún día hicieran falta, pero no se espera usarlas. Lo que dependía de arte nuevo
  queda aquí:
  - **Enemigos nuevos** — necesitaban un set de arte de un mismo autor.
  - **Eventos ambientales** (lluvia de asteroides, campo de minas) — necesitan sprites nuevos.
  - **Varias naves jugables** con estadísticas distintas — necesitan arte por nave. La
    variedad de estadísticas la cubrirán las mejoras permanentes de la progresión, sobre la
    nave actual.
- **Reto diario con semilla fija + ranking del día** (2026-09-13, por confirmar) — complejidad
  que no compensa para lo que se busca con este juego.
- **Accesibilidad dedicada** (reducir destellos, modo daltónico) (2026-09-13, por confirmar) —
  no se considera necesaria para el alcance actual del juego.
- **Object pooling de proyectiles** (2026-09-20, por confirmar) — medido y descartado: crear una
  bala cuesta ~0,46 µs y reutilizarla ~0,44 µs, así que no ahorra nada. Lo que escala es cada
  bala *viva* (mover + colisionar + dibujar, ~1–2 µs por frame), que el pooling no reduce: con
  300 balas a la vez el frame usa ~5 % del presupuesto de 16,7 ms; con 1.000, ~12 %; con 2.000,
  ~23 % (headless, esta máquina). Más cadencia o más tipos de bala no cambian eso. Volver a
  mirarlo solo si aparecen miles de balas simultáneas o lentitud medida con un profiler;
  entonces las palancas serían colisiones más baratas o dibujar menos, no el pooling.
- **Hit-stop** (congelar la partida unos milisegundos al perder una vida o derrotar al jefe)
  (2026-09-20, por confirmar) — implementado y descartado tras probarlo: no convenció al autor,
  y el screen shake solo ya da el peso al golpe que se buscaba. Se probó con 150 ms al perder
  una vida y 250 ms con el jefe.
- **Menú de opciones — vídeo** (ventana 1×/2×/pantalla completa/automático, `pygame.SCALED`)
  (2026-09-13, por confirmar) — implementado y descartado tras probarlo: la experiencia con
  varios tamaños de ventana no convenció al autor. El juego se queda fijo a 600×800.
