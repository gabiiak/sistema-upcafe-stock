# Constitución del Proyecto — UpCafe

> Documento vivo. Define los principios y reglas que gobiernan el desarrollo.
> Toda spec, plan o PR debe respetarlo. Si algo lo contradice, se pregunta al usuario antes de actualizar
> este documento (con justificación en el historial de cambios).

- **Versión:** 0.1.0
- **Última actualización:** 2026-11-16
- **Estado:** Borrador inicial

---

## 1. Propósito y alcance

**Qué construimos:** sistema de gestión para UpCafe (stock, productos, compras, ventas, proveedores).

**Problema que resolvemos:** rediseñar el sistema anterior cambiando el stack por completo (upcafe legacy: CRUD simple con php + mysql)

**Alcance:** todo lo que sea Facturación electrónica, consumo de APIs de Mercado pago o similares para registrar pagos a proveedores o cálculo de ganancias netas (por ahora ganancia bruta ya que se desconoce el gasto de impuestos) queda fuera de esta etapa

---

## 2. Principios fundamentales

1. **Spec primero.** Ninguna funcionalidad se implementa sin una spec aprobada
   en `specs/`. La spec es la fuente de verdad del *qué* y el *por qué*.
2. **Simplicidad (YAGNI).** La solución más simple que cumpla los requisitos.
   Sin abstracciones ni dependencias prematuras.
3. **Legibilidad > ingenio.** El código lo leen personas. Nombres claros,
   funciones pequeñas, sin comentarios que expliquen lo obvio.
4. **Seguridad por defecto.** Nunca confiar en la entrada del usuario. Sin
   secretos en el repo. Validación y sanitización en los bordes del sistema.
5. **Integridad de datos.** El inventario y las ventas no se corrompen. Toda
   operación crítica es transaccional y auditable.
6. **Codigo reutilizable**: si escribiste código que ya resuelve un problema, evita escribir otra solución que pise la que ya está implementada. 
7. **Pequeños pasos verificables.** Cambios pequeños, cada uno con pruebas y
   criterios de aceptación medibles.
8. **Iteración**: El orquestador leerá las specs, armará un plan y el agente constructor de código las implementará. otro agente hará tests
   y otro agente dará un veredicto teniendo en cuenta la spec, el plan y lo realizado. 

---

## 3. Stack tecnológico

_Toda desviación requiere justificación explícita._

| Capa            | Tecnología        | Notas                         |
|-----------------|-------------------|-------------------------------|
| Frontend        | _(completar)_     |                               |
| Backend         | _(completar)_     |                               |
| Base de datos   | _(completar)_     |                               |
| Autenticación   | _(completar)_     |                               |
| Hosting / CI    | _(completar)_     |                               |
| Tests           | _(completar)_     |                               |
| Lint / formato  | _(completar)_     |                               |

**Regla:** no se introduce una librería o servicio nuevo sin evaluar
alternativas y dejarlo registrado en la spec correspondiente.

---

## 4. Estándares de código

- **Estilo:** seguir el linter/formatter configurado en el proyecto.
- **Convención de nombres:** _(ej. `camelCase` en JS/TS, `snake_case` en SQL)_.
- **Estructura:** el código nuevo no se mezcla con el legacy sin capa de
  adaptación explícita.
- **Manejo de errores:** errores explícitos, mensajes accionables, sin `catch`
  silenciosos.
- **Comentarios:** solo cuando aclaran el *por qué*, nunca el *qué*.

---

## 5. Testing y calidad

- **Obligatorio:** toda spec debe incluir criterios de aceptación verificables.
- **Cobertura mínima:** _(definir, ej. 70% en lógica de negocio)_.
- **Tipos de pruebas:** unitarias, integración y e2e según el riesgo del módulo.
- **Definición de hecho (DoD):**
  - [ ] La funcionalidad cumple todos los criterios de aceptación de la spec.
  - [ ] Tiene pruebas automatizadas que pasan.
  - [ ] Pasa lint y typecheck sin errores.
  - [ ] No rompe funcionalidad existente (regresión).
  - [ ] Documentada en la spec / readme si cambia el uso.

---

## 6. Seguridad y privacidad

- Sin credenciales ni secretos en el repositorio (usar variables de entorno).
- Validar y sanitizar toda entrada en el servidor.
- Autenticación y autorización por rol antes de exponer datos o acciones.
- Minimizar datos personales almacenados; documentar qué se guarda y por qué.
- Registrar _(o no)_ las acciones sensibles: _(definir política de auditoría)_.

---

## 7. Datos y migración

- Los cambios de esquema se versionan como migraciones reproducibles.
- La migración del legacy es idempotente y verificable (conteos y checksums).
- Backup antes de cualquier transformación destructiva.
- Nombres de tablas/columnas explícitos y consistentes.

---

## 8. Flujo de trabajo

1. Crear una spec desde `specs/plantilla-specs.md`.
2. Refinar y aprobar (estado `Aprobada`).
3. Implementar en rama propia; commits atómicos y con mensaje descriptivo.
4. PR pequeño que referencia la spec (`Spec: specs/000X-nombre.md`).
5. Revisión contra criterios de aceptación y DoD.
6. Merge y actualización del estado de la spec a `Implementada`.

---

## 9. Gobernanza

- Este documento se modifica por PR con justificación.
- Todo cambio incompatible con el presente requiere enmienda previa aquí.
- Los principios 1, 4 y 5 son **innegociables**.

---

## Historial de cambios

| Versión | Fecha      | Cambio                          | Autor |
|---------|------------|---------------------------------|-------|
| 0.1.0   | 2026-11-16 | Borrador inicial de la plantilla |       |
