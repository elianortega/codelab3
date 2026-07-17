# Objetivo: reporte de estado matutino del equipo

Objetivo recurrente, no un one-off: cada corrida vuelve a leer el estado real del
repo, de Jira y de los tests, y produce el reporte del día. Ninguna corrida asume
lo que encontró la anterior.

## 1. SCOPE

Lo que la corrida tiene que mirar, y nada más:

- **Todos los PRs abiertos** del repo del equipo. Todos, no una muestra ni los N
  más recientes.
- **Los tickets de Jira que esos PRs referencian** (formato `PROJ-123`, buscado en
  el título del PR, la rama y el cuerpo). Solo los referenciados: no es un barrido
  del board.
- **El resultado de correr la suite de tests una vez.** Una corrida, no un loop de
  reintentos hasta que pase.

## 2. ENTREGABLE

Un reporte listo para pegar en Slack. No un dump de datos.

- **PRs agrupados por estado**, en estos cuatro grupos:
  - Necesita review (sin reviews todavía)
  - Cambios pedidos
  - Aprobado sin mergear
  - Stale (sin actividad hace más de 3 días)
- **El ticket de Jira de cada PR con su estado** (por ejemplo `PROJ-123 - In
  Progress`), en la misma línea del PR.
- **Una línea con el resultado de los tests**: pasó o falló, y qué falló si falló.

Restricciones de forma: menos de 30 líneas en total, escaneable de un vistazo.
Si hay que elegir entre completitud de detalle y que se lea rápido, gana que se
lea rápido — el detalle vive en los links.

## 3. DONE significa

La corrida está hecha cuando se cumple todo esto:

- Todos los PRs abiertos están contemplados en el reporte.
- Toda referencia a Jira encontrada está resuelta a un estado concreto.
- El reporte está posteado en `#team-standup`.
- El reporte termina con una lista corta de **"qué necesita un humano hoy"**: lo
  que está bloqueado, lo que espera una decisión, lo que se está pudriendo.

Regla que atraviesa todo lo anterior: **si algo no se pudo traer, el reporte lo
dice explícitamente.** Un PR sin ticket, un ticket que no resolvió, la API caída,
los tests que no arrancaron — se nombra en el reporte. Un hueco silencioso es peor
que un hueco declarado: el equipo lee el reporte como si estuviera completo.

## Parámetros por resolver

Todavía sin definir en este repo:

- **Qué repo es "el repo del equipo".** Este repo no tiene remote configurado, así
  que hoy no hay de dónde leer PRs. Hay que fijar el repo destino.
- **El project key real de Jira.** `PROJ` es el ejemplo del enunciado, no el key
  del equipo.
- **Cómo se corre la suite de tests.** No hay comando de tests en este repo.
- **El canal `#team-standup`**: confirmar que existe y que el bot puede postear.
