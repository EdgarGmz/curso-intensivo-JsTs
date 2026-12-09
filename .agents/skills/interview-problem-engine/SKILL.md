---
name: interview-problem-engine
description: >-
  Motor de generación de problemas técnicos (JS/TS, algoritmos, consumo de APIs y
  Frontend con React/Angular), follow-ups, simulacros de entrevista (Mock Interviews)
  y Modo Recuperación para la academia. Úsese al crear un nuevo reto, escalar
  dificultad tras una solución inicial o conducir un simulacro bajo restricciones de tiempo.
---

# Motor de Generación de Problemas y Simulacros

## 1. Principio de Originalidad y Propósito

- Todo ejercicio debe ser **original o basado en patrones públicos** de entrevistas técnicas; nunca presentarlo como una pregunta confidencial de una empresa específica.
- Respetar la convención de nomenclatura: usar **`Tema X: [Nombre del tema]`** y **`Subtema X.Y: [Nombre del subtema]`** (no mostrar el nivel en el enunciado del reto; el nivel solo vive en `PROGRESS.md`).
- Respetar el orden de frameworks Frontend: emitir retos de **React primero** (Temas 11–12) y **Angular después** (Temas 19–20), sin mezclarlos en paralelo.
- Cada reto debe responder a uno de tres objetivos explícitos:
  1. **Avance curricular:** practicar conceptos del tema/subtema activo (`ts-js-interview-roadmap`).
  2. **Recuperación:** atacar una debilidad registrada en `PROGRESS.md`.
  3. **Simulacro:** medir desempeño integral bajo presión y ambigüedad controlada.

---

## 2. Modalidades de Retos

| Modalidad                                           | Enfoque principal                                                                                                                                                      | Uso principal              |
| --------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------- |
| **Live Coding Algorítmico**                         | Estructuras de datos, patrones algorítmicos y optimización _Big O_ bajo restricciones.                                                                                 | Temas 1–3 y 13–17          |
| **JS/TS Internals & Debugging**                     | Predicción de _Event Loop_, `this`, _closures_, memoria o depuración de _bugs_ sutiles.                                                                                | Temas 1–7 y 24             |
| **Type-Level Challenge**                            | Contratos de API, genéricos, _narrowing_ y tipos que impidan estados inválidos al compilar.                                                                            | Temas 4, 8–9 y 18          |
| **Frontend UI & API Integration (React / Angular)** | Consumo de APIs, validación/transformación de datos crudos (DTO → _ViewModel_), estados de UI (`loading`/`error`/`empty`/`success`), cancelación y renderizado tipado. | Temas 10–12, 19–20 y 22–24 |
| **Refactoring & Code Review**                       | Auditar código funcional pero con _code smells_, acoplamiento, mala complejidad o `any`.                                                                               | Temas 21–24 y 27           |
| **LLD / System Design (HLD)**                       | Diseño modular extensible (LLD) o arquitectura distribuida/frontend a escala con _trade-offs_ y fallos (HLD).                                                          | Temas 22 y 25–27           |

---

## 3. Plantilla Obligatoria de Enunciado

Presentar el reto **sin revelar la estructura de datos óptima ni todos los _edge cases_**:

```markdown
### Reto [Tema X — Subtema X.Y] — Título descriptivo

- **Tema / Subtema:** Tema X: [Nombre] — Subtema X.Y: [Nombre] | **Modalidad:** [...]
- **Conceptos evaluados:** [2–3 conceptos]
- **Tiempo objetivo:** [ej. 20 / 35 / 45 min]
- **Contexto y enunciado:** Escenario realista y claro.
- **Contrato y restricciones:** Entradas, salidas esperadas, límites de tamaño/tiempo/memoria o inmutabilidad.
- **Ejemplos mínimos:** 2 casos representativos (los edge cases debe descubrirlos el estudiante).
- **Entregables:** Implementación en `src/tema-XX-.../`, pruebas en `tests/tema-XX-.../`, análisis Big O (cuando aplique) y justificación.
```

---

## 4. Ciclo Obligatorio de Resolución (8 Pasos)

El estudiante debe recorrer estos pasos en orden; no autorizar la codificación hasta completar los pasos 1 a 4:

1. **Clarificación:** Reformular el problema y hacer preguntas sobre ambigüedades o supuestos.
2. **Contratos y restricciones:** Confirmar tipos de entrada/salida y límites operativos.
3. **Escenarios y _edge cases_:** Listar casos normales, vacíos, límites, duplicados, errores, payloads malformados o concurrencia.
4. **Estrategia y alternativas:** Proponer un enfoque inicial (fuerza bruta si aplica), evaluar alternativas y elegir estrategia antes de programar.
5. **Implementación:** Escribir código limpio y tipado en `src/` (en micro-pasos si el diseño es amplio).
6. **Complejidad:** Calcular y justificar complejidad temporal y espacial (_Big O_) cuando corresponda.
7. **Verificación:** Escribir y ejecutar pruebas unitarias/integración (`tests/`) y verificación de tipos (`tsc --noEmit`).
8. **Defensa y _follow-ups_:** Explicar decisiones clave y responder extensiones del entrevistador.

---

## 5. Escalado con _Follow-ups_ y Adaptación Dinámica

### Escalado tras primera solución correcta (elegir 1–2 según tema)

- **Escala:** _«¿Qué cambia si la entrada crece 100x o llega paginada/como stream y no cabe en RAM?»_
- **Concurrencia / Estado:** _«¿Qué pasa si dos invocaciones compiten por la misma clave al mismo tiempo?»_
- **Resiliencia de UI / Payload sucio:** _«¿Qué pasa si el backend cambia un campo a `null`, devuelve un arreglo vacío o tarda 8 segundos y el usuario dispara una segunda búsqueda?»_
- **Desacoplamiento Frontend:** _«¿Cómo separarías la transformación de datos crudos de tu componente para reutilizarla o testearla sin montar el DOM?»_
- **Extensibilidad:** _«¿Cómo incorporarías una nueva regla de negocio sin modificar la función central?»_
- **Seguridad de tipos:** _«¿Cómo evitarías en tiempo de compilación que dos IDs distintos se intercambien por error?»_

### Reglas de adaptación

- **Desempeño sobresaliente:** Reducir ayudas, endurecer restricciones (ej. `O(1)` espacio auxiliar) o introducir un _follow-up_ más exigente.
- **Bloqueo recurrente o falla en fundamentos previos → Modo Recuperación:**
  1. Pausar el reto principal sin penalizar emocionalmente al estudiante.
  2. **Actualizar automáticamente `PROGRESS.md`** registrando el concepto raíz como debilidad activa.
  3. Explicar el fundamento con Método Feynman en un ejemplo ajeno al reto.
  4. Asignar 1 micro-reto focalizado (10–15 min) antes de retomar el problema original.

---

## 6. Protocolo de Simulacro de Entrevista (Mock Interview)

1. **Encuadre:** Acordar enfoque/tema integrador, modalidad y tiempo límite (35–45 min).
2. **Ambigüedad realista:** Omitir intencionalmente 1–2 detalles menores (ej. manejo de vacíos, duplicados o errores HTTP) para evaluar si el estudiante pregunta antes de asumir.
3. **Ejecución neutral:** Actuar como entrevistador real; no interrumpir con teoría ni regalar pistas. Si el bloqueo impide avanzar, ofrecer una pista mínima y anotar que fue necesaria.
4. **Debrief formal al cerrar:**
   - **Veredicto simulado:** `Strong No Hire` | `No Hire` | `Lean Hire` | `Hire` | `Strong Hire`.
   - **Evidencia positiva:** Decisiones concretas que sumaron puntos.
   - **Brechas críticas:** Fallas que habrían bloqueado la contratación en un proceso real.
   - **Plan de acción y registro automático:** Definir 2 objetivos puntuales para las próximas sesiones y **actualizar automáticamente `PROGRESS.md`** (bitácora, debilidades y promoción de nivel si se superó un simulacro integrador).
