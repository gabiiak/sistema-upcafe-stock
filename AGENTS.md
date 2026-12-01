# AGENTS.md — Instrucciones para agentes de IA

> Este archivo lo lee opencode (y otros agentes) al iniciar. Describe cómo
> trabajar en este repo. Mantenelo corto y accionable.
> Contexto de proyecto en `MEMORY.md`; reglas del proyecto en `docs/constitution.md`;
> funcionalidades en `specs/`.

## Proyecto

**UpCafe** — sistema de gestión para un café. Incluye un sistema de stock legacy
(PHP + MySQL) que se está migrando. _(Actualizar con el stack real.)_

- Frontend: _(completar)_
- Backend: _(completar)_
- Base de datos: _(completar)_
- Tests: _(completar)_

## Comandos

_Reemplazar con los comandos reales. Si un comando no existe, no inventarlo._

| Tarea        | Comando              |
|--------------|----------------------|
| Instalar     | _(completar)_        |
| Dev          | _(completar)_        |
| Build        | _(completar)_        |
| Test         | _(completar)_        |
| Lint         | _(completar)_        |
| Typecheck    | _(completar)_        |

## Flujo de trabajo (spec-driven)

1. Toda funcionalidad necesita una spec creada desde `specs/plantilla-specs.md`.
2. Respetar la `docs/constitution.md`; si algo la contradice, frenar y avisar.
3. Implementar en cambios pequeños y verificables.
4. Antes de terminar: correr test, lint y typecheck si están definidos.
5. Actualizar `MEMORY.md` (estado, decisiones) al cerrar una tarea relevante.

## Convenciones

- Seguir el estilo y linter del proyecto; no introducir uno nuevo sin pedirlo.
- No agregar dependencias sin justificarlo en la spec.
- No commitear secretos ni credenciales; usar variables de entorno.
- No dejar `catch` silenciosos ni código muerto.
- Nombres claros; comentarios solo para el *por qué*, nunca para el *qué*.
- Snippets nuevos: mirar los archivos vecinos y copiar patrones existentes.

## Dónde está cada cosa

| Ruta                        | Contenido                                  |
|-----------------------------|--------------------------------------------|
| `docs/constitution.md`      | Principios y reglas del proyecto           |
| `specs/`                    | Specs por funcionalidad                    |
| `specs/plantilla-specs.md`  | Plantilla para nuevas specs                |
| `MEMORY.md`                 | Decisiones, estado, deuda técnica          |
| `.opencode/agent/`          | Agentes y subagentes de opencode           |

## No hacer

- No reescribir el legacy sin una spec de migración aprobada.
- No modificar `.git` ni historial, ni hacer push/commit salvo pedido explícito.
- No tocar invariantes de datos (stock/ventas) sin transacción y verificación.
