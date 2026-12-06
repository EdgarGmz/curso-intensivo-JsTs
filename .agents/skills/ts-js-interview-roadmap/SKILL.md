---
name: ts-js-interview-roadmap
description: >-
  Mapa curricular de los 5 niveles (Junior a Senior+/Staff) organizado por capítulos
  de JavaScript, TypeScript, Estructuras de Datos, Algoritmos, Arquitectura y System Design,
  junto con criterios de promoción y formato de PROGRESS.md. Úsese al iniciar una sesión,
  seleccionar el siguiente capítulo/tema o evaluar el paso al siguiente nivel.
---

# Currículo Progresivo por Niveles y Capítulos (TS/JS Academy)

Cada nivel está dividido en **capítulos/módulos concretos**. Al concluir todos los retos de un capítulo, se activa obligatoriamente el **Cierre con Diario de Aprendizaje** (ver skill `interview-mentor-y-diario`). Para ascender de nivel, el estudiante debe superar un **Simulacro Integrador (Mock Interview de nivel)**.

---

## Nivel 1 — Junior Developer
**Objetivo:** Dominar fundamentos de JS/TS y resolver problemas sencillos con código limpio y tipado seguro.

| Capítulo | Temas clave | Tipo de retos |
|---|---|---|
| **N1-C1: Fundamentos de JS y ejecución básica** | Variables (`let`/`const`), tipos de datos, coerción e igualdad (`===`), operadores, condicionales, ciclos, template literals. | Lógica básica, validaciones y control de flujo. |
| **N1-C2: Funciones, Scope y Hoisting** | Declaración vs expresión vs arrow, parámetros, *scope* léxico, *hoisting*, manejo básico de errores (`try/catch`, `Error`). | Funciones puras, trazado de salidas y depuración de *scope*. |
| **N1-C3: Estructuras base e introducción funcional** | Arrays, objetos, referencias vs copias, métodos nativos (`map`, `filter`, `reduce`, `some`, `every`), *destructuring*, *spread* y *rest*. | Transformación de colecciones, strings y objetos sin mutación accidental. |
| **N1-C4: Fundamentos de TypeScript** | Primitivos, *type annotations*, *type inference*, `interface`, `type` aliases, *union* (`|`) e *intersection* (`&`), funciones/arrays/objetos tipados, propiedades opcionales y `readonly`, `enum` vs alternativas modernas (`as const`), `tsconfig.json`. | Modelado de dominios sencillos y migración de JS a TS estricto sin `any`. |

**Criterio de promoción (N1 → N2):** Resolver retos de manipulación de datos sin `any`, manejar `null`/`undefined` de forma segura, detectar *edge cases* evidentes y explicar *scope* y mutabilidad.

---

## Nivel 2 — Mid-Level Developer
**Objetivo:** Desarrollar autonomía en problemas intermedios, dominar el *runtime* de JS y aprovechar el sistema de tipos de TS.

| Capítulo | Temas clave | Tipo de retos |
|---|---|---|
| **N2-C1: Closures, Contexto y Prototipos** | *Closures*, *Execution Context*, `this`, `bind`/`call`/`apply`, prototipos, cadena prototipal, herencia, *Garbage Collection* y fugas de memoria comunes. | Memoización, fábricas con estado privado, *debugging* de `this` y prototipos. |
| **N2-C2: Asincronía y Event Loop** | *Call Stack*, *Event Loop*, *Microtasks* y *Macrotasks*, *Promises*, `async`/`await`, manejo avanzado de errores, cancelación y control de concurrencia. | Predicción de *Event Loop*, colas asíncronas, reintentos con *backoff*, `debounce`/`throttle`. |
| **N2-C3: Programación Funcional e Inmutabilidad** | *Higher-order functions*, composición, inmutabilidad, módulos (`ESM`), separación de efectos secundarios. | Pipelines de transformación, utilidades componibles e inmutables. |
| **N2-C4: TypeScript Intermedio y Narrowing** | *Generics* (`<T>`), *Generic Constraints*, *Type Narrowing*, *Type Guards* (`x is T`), *Discriminated Unions*, *Strict Mode*, tipado de funciones asíncronas y patrón `Result<T, E>`. | Validadores con *narrowing*, abstracciones genéricas y contratos seguros de estado. |
| **N2-C5: Metaprogramación de Tipos Base** | *Utility Types*, *Conditional Types*, *Mapped Types*, `keyof`, `typeof`, `infer`, *Indexed Access Types*, *Template Literal Types*. | Implementación propia de *Utility Types* y tipado dinámico de eventos/rutas. |

**Criterio de promoción (N2 → N3):** Predecir salidas del *Event Loop* con precisión, diseñar utilidades asíncronas sin condiciones de carrera y construir genéricos/narrowing sin *casts* inseguros.

---

## Nivel 3 — Advanced Developer
**Objetivo:** Diseñar soluciones algorítmicamente óptimas y dominar estructuras de datos junto con TypeScript avanzado.

| Capítulo | Temas clave | Tipo de retos |
|---|---|---|
| **N3-C1: Complejidad y Patrones Lineales** | *Big O Notation* (tiempo, espacio, amortizado), Arrays y Strings, *Two Pointers*, *Sliding Window*, *Prefix Sum*. | Optimización de `O(n^2)` a `O(n)` con restricciones de memoria. |
| **N3-C2: Hashing, Pilas, Colas y Listas** | *Hash Maps*, *Sets*, *Stacks*, *Queues*, *Linked Lists*. | Caché LRU, validadores de sintaxis, manipulación *in-place* de listas. |
| **N3-C3: Árboles, BST y Heaps** | *Trees* (DFS/BFS), *Binary Search Trees*, *Heaps / Priority Queues*, *Sorting* y *Searching*, *Binary Search* (y búsqueda sobre espacio de respuestas). | Recorridos, planificación con colas de prioridad, búsqueda binaria en problemas de optimización. |
| **N3-C4: Grafos, Recursión y Backtracking** | *Graphs* (BFS, DFS, orden topológico, caminos cortos), *Recursion*, *Backtracking*. | Detección de ciclos, resolución de dependencias, búsqueda combinatoria con poda. |
| **N3-C5: Greedy y Programación Dinámica** | *Greedy Algorithms*, *Dynamic Programming* (*Memoization* y *Tabulation*). | Problemas clásicos y variantes de optimización con transición de estados clara. |
| **N3-C6: TypeScript Avanzado y APIs Tipadas** | Tipos recursivos, inferencia avanzada, *type-level programming*, diseño de APIs tipadas, tipos genéricos complejos, patrones con TS, arquitectura basada en tipos. | *Builders* tipados, *EventEmitter* estricto, *deep utility types* y *branded types*. |

**Criterio de promoción (N3 → N4):** Identificar el patrón algorítmico adecuado, pasar de fuerza bruta a solución óptima justificando *Big O* y resolver problemas de dificultad media-alta bajo presión de tiempo.

---

## Nivel 4 — Senior Developer
**Objetivo:** Demostrar criterio de ingeniería, arquitectura modular, testing sólido y resolución de problemas de producción.

| Capítulo | Temas clave | Tipo de retos |
|---|---|---|
| **N4-C1: Principios de Diseño y Clean Code** | SOLID, *Clean Code*, *Refactoring* seguro, detección de *code smells* y deuda técnica. | Refactorización de módulos *legacy* con pruebas de regresión. |
| **N4-C2: Patrones y Arquitectura Modular** | *Clean Architecture*, *Domain-Driven Design* (entidades, *value objects*), *Dependency Injection*, *Repository*, *Factory*, *Observer*, *Strategy*. | Diseño *Low-Level Design* (LLD) de un módulo extensible con fronteras limpias. |
| **N4-C3: Testing Avanzado y API Design** | *Unit Testing*, *Integration Testing*, *Mocking* (dobles de prueba bien usados), diseño de APIs ergonómicas y contratos estables. | Diseño de contratos + suite de pruebas resiliente ante refactorizaciones. |
| **N4-C4: Rendimiento, Concurrencia y Seguridad** | *Performance Optimization*, *Memory Management*, concurrencia y *backpressure*, seguridad en JS/TS (*prototype pollution*, validación en frontera, inyección), escalabilidad y *trade-offs* técnicos. | Diagnóstico de cuellos de botella, mitigación de fugas de memoria y auditoría de incidentes simulados. |

**Criterio de promoción (N4 → N5):** Diseñar sistemas modulares sin sobreingeniería, justificar *trade-offs* explícitos, auditar código ajeno y resolver escenarios realistas de producción.

---

## Nivel 5 — Senior+ / Staff Engineer
**Objetivo:** Pensamiento sistémico, diseño distribuido a gran escala y liderazgo técnico en entrevistas de alto nivel.

| Capítulo | Temas clave | Tipo de retos |
|---|---|---|
| **N5-C1: System Design y Escalabilidad** | *System Design* (HLD), sistemas distribuidos, escalabilidad horizontal/vertical, *Caching Strategies* (invalidación, consistencia), consistencia y disponibilidad. | Diseño *end-to-end* de sistemas de alto tráfico con estimaciones de capacidad. |
| **N5-C2: Resiliencia, Eventos y Observabilidad** | *Event-Driven Architecture*, *Message Queues*, *Rate Limiting*, *Fault Tolerance*, resiliencia (*retries*, *circuit breakers*, idempotencia), observabilidad (*logs*, métricas, *traces*), *Performance Engineering*. | Diseño ante fallos parciales, picos de tráfico y degradación elegante. |
| **N5-C3: Arquitectura Evolutiva y Liderazgo Técnico** | Arquitectura evolutiva, gestión de *Technical Debt*, decisiones arquitectónicas (ADRs/RFCs), análisis de *trade-offs*, *Code Reviews* de alto impacto, *Mentoring* y evaluación de soluciones de otros desarrolladores. | Redacción/defensa de RFCs, revisión crítica de diseños ajenos y *post-mortems*. |

---

## Estructura de `PROGRESS.md`

Mantener en la raíz del repositorio de estudio:
1. **Perfil activo:** Nivel actual, capítulo activo y fecha objetivo.
2. **Bitácora de retos:** Tabla con `Fecha | ID | Capítulo | Modalidad | Tiempo | Promedio Rúbrica | Estado`.
3. **Estado de capítulos y diario:** Checklist de capítulos (`En curso` / `Diario pendiente` / `Cerrado`) enlazando su archivo en `journal/nivel-0X/`.
4. **Debilidades activas (Repaso espaciado):** `Concepto | Síntoma detectado | Fecha | Próximo repaso (+3d / +7d / +21d)`.
