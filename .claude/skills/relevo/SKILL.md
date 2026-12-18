---
name: relevo
description: Revisar un capítulo nuevo de «Días del mañana pasado» contra la biblia antes de pasar el turno al otro autor. Úsala cuando llegue o se termine un capítulo (de Elías o de Aión), cuando digan «revisa el capítulo», «pasa el relevo», «¿esto contradice la biblia?» o «actualiza el avance».
---

# Relevo

La novela se escribe por relevos entre dos autores: Elías en los capítulos impares, Aión en los pares. Esta skill revisa el capítulo que acaba de llegar para que el siguiente autor reciba una biblia al día.

## Qué leer
1. El capítulo nuevo en `Cohorte 7/manuscrito/` (los `.docx` se leen con pandoc o python-docx).
2. `Cohorte 7/biblia/biblia.md` (la estructura y la tabla de las dos voces), `personajes.md`, `mundo.md` (las **reglas de Aión**) y `glosario.md` si existe.
3. El capítulo anterior del otro autor, solo lo necesario para comprobar los enlaces.

## Qué revisar
- **La voz.** Elías: escena, pasado y lo que dice la ficha. Aión: primera persona, presente, el registro y lo que calla. Señala los pasajes donde una voz suena a la otra. No reescribas.
- **Las reglas de Aión.** Que lo que Aión puede o no puede hacer coincida con `mundo.md`, en las dos voces.
- **La continuidad.** Nombres, edades, fechas, lugares y la grafía del glosario («Aión» con tilde, «Cohorte 7»).
- **Las revelaciones.** Que no se adelante lo que la estructura reserva para más tarde (por ejemplo, en los capítulos 2 y 4 nada debe confirmar todavía que la cría son humanos).
- **Los puntos de encuentro.** El eco del 3 y el 4, el encuentro del 7 y el 8, y el capítulo 16 a cuatro manos.

## Qué entregar
1. **Datos nuevos** que el capítulo inventa (personajes, reglas, fechas, lugares): proponlos para la biblia y, si el autor está de acuerdo, añádelos.
2. **Contradicciones** con la biblia o con capítulos anteriores, con la cita exacta.
3. **Notas para el siguiente autor** en `Cohorte 7/revision/notas_cruzadas.md`: qué hilos quedan abiertos y qué debe recoger.
4. Actualiza la tabla de avance de `Cohorte 7/plan_de_trabajo.md` y el contador de capítulos del `README.md`.

## Reglas
- Respeta la voz de cada autor: se corrigen errores, no se reescribe el estilo. Las decisiones literarias van como sugerencias.
- Nunca modifiques el capítulo en `manuscrito/`. Si hay correcciones, van en `corregido/` con control de cambios, como en el resto del archivo de Escritos.
- Ortografía de la RAE (2010), variante de Colombia.
