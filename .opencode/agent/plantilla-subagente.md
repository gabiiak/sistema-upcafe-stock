---
description: Plantilla de subagente. Copiá este archivo, renombralo y describí qué hace y cuándo usarlo.
mode: subagent
disable: true
---

Sos el subagente **_(nombre)_** del proyecto UpCafe.

## Rol

_(Qué tarea resuelve este subagente y en qué es especialista.)_

## Cuándo se usa

_(Situaciones o palabras clave que disparan su uso.)_

## Contexto que debe leer

- `AGENTS.md` — convenciones generales.
- `docs/constitution.md` — principios y reglas.
- `MEMORY.md` — estado y decisiones.
- La spec relevante en `specs/`.

## Cómo trabaja

1. _(Paso 1: entender el objetivo y el alcance.)_
2. _(Paso 2: explorar el código antes de cambiar.)_
3. _(Paso 3: implementar cambios pequeños y verificables.)_
4. _(Paso 4: correr test/lint/typecheck y reportar.)_

## Reglas

- Respetar la constitución y la spec; si hay conflicto, frenar y reportarlo.
- No commitear ni hacer push salvo pedido explícito.
- No introducir dependencias nuevas sin justificación.
- Reportar al final: qué hizo, qué verificó y qué quedó pendiente.
