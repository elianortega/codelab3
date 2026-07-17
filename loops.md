# Loops

## 1. Agentic loop vs. orchestration loop

El **agentic loop** es el ciclo interno del modelo (pensar -> herramienta -> observar -> repetir), que corre solo mientras dura una tarea; el **orchestration loop** es el ciclo externo que diseño yo alrededor de eso: qué lo despierta, con qué contexto arranca, qué puede tocar y cuándo se detiene.

## 2. Triggers

| Trigger | Cuándo dispara | Ejemplo | Night shift |
| --- | --- | --- | --- |
| Manual | Cuando una persona lo arranca, ahí y en ese momento | Escribo `/review` antes de abrir el PR | No |
| Reloj (cron) | A una hora fija del calendario | Todos los días a las 02:00, revisa los tickets nuevos de Jira | Sí |
| Intervalo | Cada X tiempo desde que terminó la corrida anterior | Cada 10 minutos, chequea si el deploy pasó | No |
| Evento | Cuando algo ocurre afuera y avisa | Llega un webhook de un push a `main` | No |

El night shift usa cron: arranca a una hora fija de la noche, hace su pasada y deja el resultado listo para la mañana.

## 3. Closed loop vs. open loop

Un **open loop** produce un resultado y termina; un **closed loop** además lo mide contra un criterio y devuelve esa medición a la entrada, así que puede corregirse y sabe cuándo parar.
