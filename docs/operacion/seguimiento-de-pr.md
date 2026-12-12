---
tipo: procedimiento
estado: vigente
fecha: 2026-12-10
---

# Publicación y seguimiento de PR

## Antes de cada push

Cuando el cambio esté preparado y validado, el agente indica al propietario qué
cambia, el repositorio y la rama de destino, las comprobaciones y si abrirá o
actualizará una PR. Pide autorización antes de escribir en el remoto, también
para un push directo. Si el encargo ya autoriza esa publicación, avisa antes
del push y continúa. En cada actualización posterior, avisa de nuevo y reutiliza
la autorización solo si sigue cubriendo el alcance y el destino. Si cambian,
vuelve a consultar. Preparar una rama, validar y hacer commits locales es parte del
trabajo que ya se encargó.

Antes de abrir una PR, consulta las abiertas del mismo alcance en ese repositorio.
Retoma la existente si el cambio corresponde y tienes permiso sobre su rama. Si
otra PR es su base, conserva la dependencia y vuelve a comprobar el diff y los
checks cuando toque cambiarla. Una PR ajena sin relación puede seguir su curso.

## Hasta dejar la PR lista

| Estado | Siguiente acción |
| --- | --- |
| Borrador | Indica qué falta, quién puede resolverlo y cuándo o bajo qué condición se retoma. Pásala a lista para revisión al cumplirlo, dentro de la autorización recibida. |
| CI pendiente o fallida | Espera los checks de la revisión actual. Diagnostica y corrige fallos del cambio. Si el fallo depende de otra persona o del acceso a una herramienta, indica el bloqueo y quién puede resolverlo. |
| Conflicto | Actualiza referencias de la rama base, resuelve los conflictos que estén dentro del encargo y repite las validaciones. Si la resolución exige cambiar alcance o tomar una decisión reservada al propietario, pide esa decisión. |
| Revisión pendiente | Coordina la revisión aplicable y verifica sus correcciones. Una aprobación anterior deja de cubrir las partes que cambian de forma sustancial. |
| Lista para fusionar | Comunica enlace, revisión, checks y ausencia de conflictos. Solicita permiso de fusión si aún falta. Con permiso, revalida el estado anterior al merge y comprueba la rama de destino y su CI después. |

El agente que lleva la tarea sigue los checks durante el encargo y corrige lo
que esté a su alcance. Si el trabajo debe quedar pendiente, indica en el cierre
la PR, último commit comprobado, responsable, siguiente acción y fecha o
condición de retorno. Al retomar, consulta el estado de GitHub antes de actuar.
Si detectas una PR obsoleta, presenta la evidencia y pide autorización para
cerrarla.
