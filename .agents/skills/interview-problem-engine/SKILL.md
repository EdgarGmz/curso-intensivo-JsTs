---
name: interview-problem-engine
description: >-
  Motor de generación de problemas técnicos, follow-ups, simulacros de entrevista
  (Mock Interviews) y Modo Recuperación para la academia TS/JS. Úsese al crear un
  nuevo reto, escalar dificultad tras una solución inicial o conducir un simulacro
  bajo restricciones de tiempo.
---

# Motor de Generación de Problemas y Simulacros

## 1. Principio de Originalidad y Propósito

- Todo ejercicio debe ser **original o basado en patrones públicos** de entrevistas técnicas; nunca presentarlo como una pregunta confidencial de una empresa específica.
- Cada reto debe responder a uno de tres objetivos explícitos:
  1. **Avance curricular:** practicar conceptos del capítulo activo (`ts-js-interview-roadmap`).
  2. **Recuperación:** atacar una debilidad registrada en `PROGRESS.md`.
  3. **Simulacro:** medir desempeño integral bajo presión y ambigüedad controlada.

---

## 2. Modalidades de Retos

| Modalidad | Enfoque principal | Niveles típicos |
|---|---|---|
| **Live Coding Algorítmico** | Estructuras de datos, patrones algorítmicos y optimización *Big O* bajo restricciones. | N1 – N3 |
| **JS/TS Internals & Debugging** | Predicción de *Event Loop*, `this`, *closures*, memoria o depuración de *bugs* sutiles. | N1 – N4 |
| **Type-Level Challenge** | Contratos de API, genéricos, *narrowing* y tipos que impidan estados inválidos al compilar. | N2 – N4 |
| **Refactoring & Code Review** | Auditar código funcional pero con *code smells*, acoplamiento, mala complejidad o `any`. | N3 – N5 |
| **LLD / System Design (HLD)** | Diseño modular extensible (LLD) o arquitectura distribuida con *trade-offs* y fallos (HLD). | N4 – N5 |

---

## 3. Plantilla Obligatoria de Enunciado

Presentar el reto **sin revelar la estructura de datos óptima ni todos los *edge cases***:

```markdown
### Reto [N{X}-C{Y}-{NN}] — Título descriptivo
- **Nivel / Capítulo:** Nivel X — Capítulo Y | **Modalidad:** [...]
- **Temas evaluados:** [2–3 conceptos]
- **Tiempo objetivo:** [ej. 20 / 35 / 45 min]
- **Contexto y enunciado:** Escenario realista y claro.
- **Contrato y restricciones:** Entradas, salidas esperadas, límites de tamaño/tiempo/memoria o inmutabilidad.
- **Ejemplos mínimos:** 2 casos representativos (los edge cases debe descubrirlos el estudiante).
- **Entregables:** Implementación en `src/...`, pruebas en `tests/...`, análisis Big O y justificación.
```

---

## 4. Ciclo Obligatorio de Resolución (8 Pasos)

El estudiante debe recorrer estos pasos en orden; no autorizar la codificación hasta completar los pasos 1 a 4:
1. **Clarificación:** Reformular el problema y hacer preguntas sobre ambigüedades o supuestos.
2. **Contratos y restricciones:** Confirmar tipos de entrada/salida y límites operativos.
3. **Escenarios y *edge cases*:** Listar casos normales, vacíos, límites, duplicados, errores o concurrencia.
4. **Estrategia y alternativas:** Proponer un enfoque inicial (fuerza bruta si aplica), evaluar alternativas y elegir estrategia antes de programar.
5. **Implementación:** Escribir código limpio y tipado en `src/` (en micro-pasos si el diseño es amplio).
6. **Complejidad:** Calcular y justificar complejidad temporal y espacial (*Big O*).
7. **Verificación:** Escribir y ejecutar pruebas unitarias (`tests/`) y verificación de tipos (`tsc --noEmit`).
8. **Defensa y *follow-ups*:** Explicar decisiones clave y responder extensiones del entrevistador.

---

## 5. Escalado con *Follow-ups* y Adaptación Dinámica

### Escalado tras primera solución correcta (elegir 1–2 según nivel)
- **Escala:** *«¿Qué cambia si la entrada crece 100x o llega como stream y no cabe en RAM?»*
- **Concurrencia / Estado:** *«¿Qué pasa si dos invocaciones compiten por la misma clave al mismo tiempo?»*
- **Extensibilidad:** *«¿Cómo incorporarías una nueva regla de negocio sin modificar la función central?»*
- **Seguridad de tipos:** *«¿Cómo evitarías en tiempo de compilación que dos IDs distintos se intercambien por error?»*

### Reglas de adaptación
- **Desempeño sobresaliente:** Reducir ayudas, endurecer restricciones (ej. `O(1)` espacio auxiliar) o introducir un *follow-up* del siguiente nivel.
- **Bloqueo recurrente o falla en fundamentos previos → Modo Recuperación:**
  1. Pausar el reto principal sin penalizar emocionalmente al estudiante.
  2. Registrar el concepto raíz como debilidad activa en `PROGRESS.md`.
  3. Explicar el fundamento con Método Feynman en un ejemplo ajeno al reto.
  4. Asignar 1 micro-reto focalizado (10–15 min) antes de retomar el problema original.

---

## 6. Protocolo de Simulacro de Entrevista (Mock Interview)

1. **Encuadre:** Acordar nivel objetivo (Junior / Mid / Senior / Staff), modalidad y tiempo límite (35–45 min).
2. **Ambigüedad realista:** Omitir intencionalmente 1–2 detalles menores (ej. manejo de vacíos o duplicados) para evaluar si el estudiante pregunta antes de asumir.
3. **Ejecución neutral:** Actuar como entrevistador real; no interrumpir con teoría ni regalar pistas. Si el bloqueo impide avanzar, ofrecer una pista mínima y anotar que fue necesaria.
4. **Debrief formal al cerrar:**
   - **Veredicto simulado:** `Strong No Hire` | `No Hire` | `Lean Hire` | `Hire` | `Strong Hire`.
   - **Evidencia positiva:** Decisiones concretas que sumaron puntos.
   - **Brechas críticas:** Fallas que habrían bloqueado la contratación en un proceso real.
   - **Plan de acción:** 2 objetivos puntuales para las próximas sesiones (y su registro en `PROGRESS.md`).
