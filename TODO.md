# TODO

Solo lo **abierto**. Cuando una tarea se termina *y se prueba*, se borra de aquí: si afecta
al usuario queda en [`CHANGELOG.md`](CHANGELOG.md); si solo merece recordarse, en
[`docs/HISTORIAL.md`](docs/HISTORIAL.md). Las ideas grandes y sin compromiso viven en
[`ROADMAP.md`](ROADMAP.md).

## En proceso / siguiente

- [ ] Patrones de disparo reutilizables para enemigos y jefes (abanico, dirigido, ráfaga),
      con los sprites que ya hay. Hecho cuando al menos un enemigo y un jefe usen un patrón
      compartido y haya test. Es la vía para dar variedad sin arte nuevo y prepara el «jefe con
      fases» del ROADMAP.

## Por hacer

Nada concreto por ahora; ver las ideas del [`ROADMAP.md`](ROADMAP.md).

## Pruebas

- [ ] Partidas de prueba del **modo sin fin**: su curva (oleadas de 45 s, jefe cada 5) es de
      primera pasada y hay que afinarla jugando (`src/core/sin_fin.py`, `src/core/settings.py`).
      Hecho cuando el autor dé por buena la dificultad o anote los números a cambiar.
- [ ] Partidas de prueba del **balance de la campaña** (vida, daño, economía de monedas): los
      valores salen del modelo de `tools/balance.py` y se afinan jugando
      (`src/core/escalado.py`, `src/core/mejoras.py`, `settings.MONEDAS_PUNTOS`).
