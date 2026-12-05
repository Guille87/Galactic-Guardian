# Historial

Archivo **congelado**: decisiones, notas de auditorías y lo que antes ocupaba otros
documentos pero ya no es trabajo abierto. Se **añade** a él; no se reescribe lo
antiguo. Lo que está pendiente vive en [`../TODO.md`](../TODO.md) y [`../ROADMAP.md`](../ROADMAP.md);
lo publicado, versión a versión, en [`../CHANGELOG.md`](../CHANGELOG.md).

## Índice

- [Auditoría integral](AUDITORIA.md) — estabilidad, rendimiento, arquitectura y
  jugabilidad (Fases 1–4 y el item 14, todo hecho). Documento original, sin cambios.
- [Lo hecho, según el ROADMAP anterior](#lo-hecho-según-el-roadmap-anterior)

## Lo hecho, según el ROADMAP anterior

Texto literal de la sección «Hecho» del `ROADMAP.md` hasta v0.13.0, retirada de allí al
reorganizar la documentación (el ROADMAP conserva un resumen). Cabecera original del
documento:

> Documento vivo: qué está hecho, qué se está haciendo y qué vendrá después. No es un
> compromiso de fechas; el orden se reajusta por impacto. El detalle de cada versión
> está en [`CHANGELOG.md`](../CHANGELOG.md).


- **Auditoría integral** (Fases 1–4) — estabilidad, rendimiento, arquitectura y
  jugabilidad. Detalle en [`AUDITORIA.md`](AUDITORIA.md).
- **Repositorio** — licencia MIT, `requirements` saneados, `pyproject.toml`,
  `.gitattributes`, `.gitignore` acotado, `CONTRIBUTING.md`.
- **Tests** — suite `pytest` headless (~93 % de cobertura).
- **Integración continua** — GitHub Actions (Python 3.11–3.13) + badge de cobertura;
  `main` protegido.
- **Fase 5 — bugs conocidos** — arreglados todos. Ver `CHANGELOG.md` → `[0.1.1]`.
- **Item 14 de la auditoría** — adelgazar el objeto-Dios `Juego`: managers
  mecánicos con dependencias explícitas; Vista/Controlador mantiene `Juego` a
  propósito. Ver `[0.1.2]`.
- **Empaquetado** — `GalacticGuardian.spec`, `.zip` portable e instalador Windows
  (Inno Setup) adjuntos automáticamente a cada Release. Ver `[0.1.3]`.
- **Actualización desde el juego** — aviso de nueva versión en el menú y botón
  *Actualizar* que descarga el instalador y se aplica solo en la versión
  instalada. Ver `[0.1.4]`.
- **Campaña con final** — `settings.NIVEL_MAX` niveles fijos; música de victoria,
  pantalla de "nivel completado" con selector de nivel (rejugar los ya
  superados en la partida actual), y pantalla de victoria final tras el último
  jefe. Ver `[0.2.0]`.
- **Menú de opciones — reasignar teclas** — tecla principal de mover/disparar/
  pausa reasignable (WASD + Espacio + P por defecto); flechas y Esc fijas,
  aviso si dos acciones chocan, botón de restaurar por defecto. Persistido en
  `config.ini`. Ver `[0.3.0]`.
- **Verificación del instalador** — la actualización desde el juego comprueba el
  SHA-256 del instalador (campo `digest` de la API de Releases de GitHub, sin
  tocar `build.yml`) antes de ejecutarlo. Ver `[0.4.0]`.
- **Localización (i18n)** — inglés y español, catálogo por idioma en
  `data/assets/idiomas/`, selector en Opciones con cambio al instante y
  arranque en el idioma del sistema. Añadir otro idioma es un JSON más. Ver
  `[0.4.0]`.
- **Modo sin fin** — oleadas de 45 s sin techo, jefe cada 5, ranking propio y
  pestañas Campaña / Sin fin en Puntuaciones. La curva es de primera pasada y
  quiere partidas de prueba para afinarla (`src/core/sin_fin.py`). Ver
  `[0.5.0]`.
- **Combo de puntuación** — racha de bajas sin recibir daño que sube el
  multiplicador de ×1 a ×5 (umbrales en `settings.py`); se rompe al primer golpe,
  se conserva entre niveles y oleadas, y el HUD lo muestra con una barra. Ver
  `[0.8.0]`.
- **Screen shake** — la pantalla tiembla (solo el mundo, no el HUD) al recibir un
  impacto, perder una vida y derrotar al jefe. Modelo de "trauma" con
  constantes en `settings.py`. Ver `[0.6.0]`.
- **Opción para desactivar el temblor** — pestaña **Pantalla** en Opciones con un
  interruptor del screen shake (accesibilidad), guardado en `config.ini`. Ver
  `[0.7.0]`.
- **Oleadas y niveles como datos** — cada nivel se define en una tabla
  (`src/core/niveles.py`); `WaveManager` solo la lee. Añadir contenido es
  "editar una tabla". Ver `[0.4.0]`.
- **Progresión entre partidas** — monedas ganadas jugando y un árbol de mejoras
  permanentes en tres ramas (Ataque, Defensa, Utilidad), con pantalla propia en el
  menú, guardado en `data/saves/progresion.json` y restablecer gratis. Ver
  `[0.9.0]` (primera versión, 12 mejoras) y `[0.10.0]` (árbol ampliado).
- **Hojas de sprites** — una animación puede ser una sola imagen con los
  fotogramas en una rejilla (`config.HOJAS`, `load_spritesheet` / `get_frames`);
  la explosión ya se carga así. Ver `[0.9.0]`.
- **Guardado de partida** — punto de control del último nivel de la campaña alcanzado, con su
  puntuación: *Continuar* / *Elegir nivel* (rejugar uno anterior) / *Nueva partida* al pulsar
  Campaña; se apunta al terminar cada nivel y se conserva aunque pierdas o cierres el juego
  (`src/core/guardado.py`). No guarda a mitad de nivel, y el sin fin no se guarda (solo asegura
  las monedas). Ver `[0.11.0]`.
- **Disparo automático** — opción en Opciones > Controles para que la nave dispare sola. Ver
  `[0.11.0]`.
- **Reequilibrio completo** — todo el poder de la nave sale del árbol de mejoras:
  ítems de la partida fuera, salud y daño en números reales (bala 10, salud 50),
  nave base nueva (velocidad 5, 4 disparos/s), árbol de **30 mejoras** (diez por
  rama, con disparo doble y triple, regeneración y topes de 6 de velocidad, 8
  disparos/s y 30 de daño) en una pantalla desplazable (también arrastrando con el
  ratón), dificultad por **tablas de nivel** (`src/core/escalado.py`), enemigos y
  balas retocados, economía pensada para unas **9 partidas** (1 moneda cada 25
  puntos), curación sin ítems (por nivel u oleada y regeneración), **cifras
  flotantes de daño** (apagables en Opciones), salud en cifras y la **herramienta de
  balance** (`tools/balance.py`, con sus objetivos como tests). Los números salen del
  modelo de esa herramienta y se afinan jugando. Ver `[0.10.0]`.


## Otros textos retirados del ROADMAP

Literal, tal como estaban antes de reorganizar los documentos: la lista «En curso / próximo»
(su punto 1 pasó a [`TODO.md`](../TODO.md); los puntos 2 a 4 siguen en el ROADMAP como ideas) y la
entrada del backlog cuyo título cambió a «Boss Rush».

## En curso / próximo (por orden)

**Ya no se añadirán assets nuevos** (arte ni sonido): el autor los reserva para
un futuro juego en Unity. Aquí se sigue añadiendo lógica y sistemas, y como
mucho algún icono suelto; lo que dependía de arte nuevo está en "Descartado".

### 1 · Patrones de disparo reutilizables
- Abanico, dirigido, ráfaga… para enemigos y jefes, con los sprites que ya hay.
  Es la vía para dar variedad sin arte nuevo, y prepara el punto siguiente.

### 2 · Jefe con fases
- Por umbral de vida, cambiando de patrón (depende de los patrones de disparo).

### 3 · Mini-jefe
- Variante reforzada y más grande de un enemigo normal (más vida, quizá un
  patrón extra) — reutiliza el sprite existente, sin ser una pieza nueva.

### 4 · Habilidades nuevas (antes "ítems")
- Al quitar los ítems de la partida, el **escudo temporal** y la **bomba de
  pantalla** (daño en área + limpia balas) dejan de encajar como objetos que
  caen; podrían volver como habilidades del árbol. Cada una necesitaría un icono
  suelto. Pendiente de decidir ahora que el reequilibrio ha terminado.

- **Mini-jefes / Boss Rush**: encadenar solo jefes. No prioritario; depende de
  cuántos jefes acabe teniendo la campaña.
