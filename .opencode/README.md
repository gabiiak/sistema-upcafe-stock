# `.opencode/` — Configuración del proyecto

Estructura de agentes y subagentes para opencode. Los archivos se cargan al
iniciar la sesión (no hay hot-reload: reiniciar opencode tras editar).

```
.opencode/
├── agent/                 # Agentes y subagentes (*.md)
│   └── plantilla-subagente.md
└── README.md
```

## Agentes

Colocá cada agente en `.opencode/agent/<nombre>.md`. El nombre del archivo es el
nombre del agente. Frontmatter mínimo:

```yaml
---
description: Qué hace y cuándo usarlo.
mode: subagent           # primary | subagent | all
---

Instrucciones del agente (cuerpo = prompt).
```

- `primary`: agente principal seleccionable.
- `subagent`: invocable con la herramienta Task.
- `all`: ambos.

Para documentar sin activar, usá `disable: true` en el frontmatter.

## Comandos y skills (opcionales)

- Comandos: `.opencode/command/<nombre>.md`
- Skills: `.opencode/skill/<nombre>/SKILL.md`

Ver `AGENTS.md` y `docs/constitution.md` para las reglas del proyecto.
