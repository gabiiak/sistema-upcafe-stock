# Spec 000X — _(Título de la funcionalidad)_

> Copia este archivo a `specs/000X-nombre-corto.md` y completá cada sección.
> La spec describe el **qué** y el **por qué**; el **cómo** va en el plan/PR.

```yaml
id: 000X
titulo: ""
estado: Borrador        # Borrador | En revisión | Aprobada | Implementada | Descartada
autor: ""
revisores: []
creado: 2026-11-16
actualizado: 2026-11-16
modulo: ""              # ej. stock, ventas, autenticación
prioridad: Media        # Alta | Media | Baja
```

---

## 1. Contexto y problema

_¿Cuál es la situación actual y qué dolor resuelve esta funcionalidad?_
_Referencias al legacy (PHP + MySQL) si aplica._

---

## 2. Objetivos

- _(Objetivo medible 1)_
- _(Objetivo medible 2)_

### No-objetivos (fuera de alcance)

- _(Lo que explícitamente NO se hará en esta spec)_

---

## 3. Historias de usuario

| ID   | Como…      | Quiero…            | Para…              | Prioridad |
|------|------------|--------------------|--------------------|-----------|
| US-1 | _(rol)_    | _(acción)_         | _(beneficio)_      | Alta      |
| US-2 |            |                    |                    |           |

---

## 4. Requisitos funcionales

| ID    | Requisito                                            | Prioridad |
|-------|------------------------------------------------------|-----------|
| FR-1  | El sistema debe…                                     | Alta      |
| FR-2  | El sistema debe…                                     | Media     |

---

## 5. Requisitos no funcionales

| ID     | Categoría      | Requisito                                   |
|--------|----------------|---------------------------------------------|
| NFR-1  | Rendimiento    | _(ej. respuesta < 300 ms en p95)_           |
| NFR-2  | Seguridad      | _(ej. solo usuarios con rol X)_             |
| NFR-3  | Usabilidad     | _(ej. funciona en móvil)_                   |

---

## 6. Criterios de aceptación

_Formato Given/When/Then. Cada criterio debe ser verificable._

**CA-1 — _(nombre)_**
- **Dado** _(contexto)_
- **Cuando** _(acción)_
- **Entonces** _(resultado esperado)_

**CA-2 — _(nombre)_**
- **Dado** …
- **Cuando** …
- **Entonces** …

---

## 7. Modelo de datos / API _(si aplica)_

**Entidades / tablas afectadas:**

| Campo        | Tipo       | Reglas                |
|--------------|------------|-----------------------|
| _(campo)_    | _(tipo)_   | _(obligatorio, único)_|

**Endpoints / contratos:**

| Método | Ruta            | Descripción        | Auth |
|--------|-----------------|--------------------|------|
| GET    | `/api/...`      | _(qué hace)_        | Rol  |

---

## 8. UI / UX _(si aplica)_

- Wireframes o descripción de pantallas.
- Estados: cargando, vacío, error, éxito.
- Mensajes al usuario.

---

## 9. Dependencias y riesgos

| Tipo        | Descripción                     | Mitigación            |
|-------------|---------------------------------|-----------------------|
| Dependencia | _(equipo, servicio, dato)_      |                       |
| Riesgo      | _(qué puede fallar)_            | _(plan)_              |

---

## 10. Preguntas abiertas

- [ ] _(Pregunta pendiente de definir)_
- [ ] _(...)_

---

## 11. Plan de implementación (borrador)

1. _(Paso 1)_
2. _(Paso 2)_

### Tareas

- [ ] _(Tarea técnica 1)_
- [ ] _(Tarea técnica 2)_
- [ ] _(Migración de datos del legacy, si aplica)_

---

## 12. Plan de pruebas

| Nivel        | Caso de prueba                    | Cubre    |
|--------------|-----------------------------------|----------|
| Unitaria     | _(descripción)_                   | FR-1     |
| Integración  | _(descripción)_                   | CA-1     |
| E2E / manual | _(descripción)_                   | US-1     |

---

## 13. Definición de hecho

- [ ] Todos los criterios de aceptación cumplidos.
- [ ] Pruebas automatizadas pasan.
- [ ] Lint y typecheck sin errores.
- [ ] Sin regresiones.
- [ ] Spec actualizada (estado → Implementada).

---

## Historial de cambios

| Versión | Fecha      | Cambio          | Autor |
|---------|------------|-----------------|-------|
| 0.1.0   | 2026-11-16 | Creación        |       |
