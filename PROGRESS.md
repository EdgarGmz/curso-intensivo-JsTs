# Progreso — Full-Stack TypeScript & JavaScript Technical Interview Academy

> _Archivo mantenido automáticamente por el agente para garantizar un seguimiento objetivo y libre de sesgos. Puedes consultarlo en cualquier momento para revisar tu avance, nivel actual y cola de repaso._

## Perfil Activo

- **Nivel actual:** Nivel 1 — Junior Developer _(calibrado tras evaluación diagnóstica inicial del 2026-12-08)_
- **Tema activo:** Tema 1: Fundamentos de JS y ejecución básica
- **Enfoque:** Full-Stack JS/TS + Frontend moderno (**React primero**, después **Angular**)
- **Objetivo:** Superar pruebas técnicas y entrevistas de ingeniería en JS/TS, consumo de APIs y Frontend

---

## Estado de Temas y Diario de Aprendizaje

| Nivel   | Tema                                                                               | Estado    | Entrada en Diario |
| ------- | ---------------------------------------------------------------------------------- | --------- | ----------------- |
| Nivel 1 | Tema 1: Fundamentos de JS y ejecución básica                                       | En curso  | —                 |
| Nivel 1 | Tema 2: Funciones, Scope y Hoisting                                                | Pendiente | —                 |
| Nivel 1 | Tema 3: Estructuras base, datos crudos e introducción funcional                    | Pendiente | —                 |
| Nivel 1 | Tema 4: Fundamentos de TypeScript                                                  | Pendiente | —                 |
| Nivel 2 | Tema 5: Closures, Contexto y Prototipos                                            | Bloqueado | —                 |
| Nivel 2 | Tema 6: Asincronía y Event Loop                                                    | Bloqueado | —                 |
| Nivel 2 | Tema 7: Programación Funcional e Inmutabilidad                                     | Bloqueado | —                 |
| Nivel 2 | Tema 8: TypeScript Intermedio y Narrowing                                          | Bloqueado | —                 |
| Nivel 2 | Tema 9: Metaprogramación de Tipos Base                                             | Bloqueado | —                 |
| Nivel 2 | Tema 10: Consumo de APIs y Transformación de Datos Crudos (Agnóstico)              | Bloqueado | —                 |
| Nivel 2 | Tema 11: React con TypeScript — Componentes, Estado y Consumo de APIs              | Bloqueado | —                 |
| Nivel 2 | Tema 12: React Avanzado — Patrones, Rendimiento y Estado del Servidor              | Bloqueado | —                 |
| Nivel 3 | Tema 13: Complejidad (Big O) y Patrones Lineales                                   | Bloqueado | —                 |
| Nivel 3 | Tema 14: Hashing, Pilas, Colas y Listas                                            | Bloqueado | —                 |
| Nivel 3 | Tema 15: Árboles, BST y Heaps                                                      | Bloqueado | —                 |
| Nivel 3 | Tema 16: Grafos, Recursión y Backtracking                                          | Bloqueado | —                 |
| Nivel 3 | Tema 17: Greedy y Programación Dinámica                                            | Bloqueado | —                 |
| Nivel 3 | Tema 18: TypeScript Avanzado y APIs Tipadas                                        | Bloqueado | —                 |
| Nivel 3 | Tema 19: Angular con TypeScript — Componentes Standalone, Signals, DI y HttpClient | Bloqueado | —                 |
| Nivel 3 | Tema 20: Angular Avanzado — RxJS, Estado Reactivo y Rendimiento                    | Bloqueado | —                 |
| Nivel 4 | Tema 21: Principios de Diseño y Clean Code                                         | Bloqueado | —                 |
| Nivel 4 | Tema 22: Patrones y Arquitectura Modular (Backend y Frontend)                      | Bloqueado | —                 |
| Nivel 4 | Tema 23: Testing Avanzado y API Design                                             | Bloqueado | —                 |
| Nivel 4 | Tema 24: Rendimiento, Concurrencia y Seguridad (Web y Node)                        | Bloqueado | —                 |
| Nivel 5 | Tema 25: System Design y Escalabilidad (HLD + Frontend System Design)              | Bloqueado | —                 |
| Nivel 5 | Tema 26: Resiliencia, Eventos y Observabilidad                                     | Bloqueado | —                 |
| Nivel 5 | Tema 27: Arquitectura Evolutiva y Liderazgo Técnico                                | Bloqueado | —                 |

---

## Bitácora de Retos y Simulacros

| Fecha      | Referencia          | Tema                             | Modalidad   | Tiempo | Promedio Rúbrica (1–5) | Estado / Veredicto                   |
| ---------- | ------------------- | -------------------------------- | ----------- | ------ | ---------------------- | ------------------------------------ |
| 2026-12-08 | Diagnóstico inicial | Evaluación general (6 preguntas) | Diagnóstico | —      | —                      | Calibrado en Nivel 1 (Tema 1 activo) |

---

## Debilidades Activas (Cola de Repaso Espaciado)

| Concepto                                              | Síntoma detectado                                                                                       | Fecha detección | Próximo repaso (+3d / +7d / +21d)  |
| ----------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | --------------- | ---------------------------------- |
| `let` vs `const` y _Scope_                            | Confusión sobre reasignación con `let` frente a `const` y _block scope_ en bucles                       | 2026-12-08      | 2026-12-11 (+3d — Tema 1 y Tema 2) |
| Referencias en memoria vs copias (`===`)              | Asumió copia por valor al asignar objetos (`b = a`) y comparación por valor en `{ count: 2 } === b`     | 2026-12-08      | 2026-12-11 (+3d — Tema 1 y Tema 3) |
| _Narrowing_ de `unknown` y `noUncheckedIndexedAccess` | Intentó llamar método directo sobre `unknown` y no conocía el tipo `T \| undefined` al indexar arreglos | 2026-12-08      | Al iniciar Tema 4 y Tema 8         |
| _Event Loop_ (síncrono vs micro/macrotasks)           | Orden invertido al predecir `setTimeout` y `Promise.then`                                               | 2026-12-08      | Al iniciar Tema 6                  |
| Complejidad _Big O_ y concurrencia controlada         | Concepto aún no visto (_Big O_) y riesgo de _fan-out_ en `Promise.all`                                  | 2026-12-08      | Al iniciar Tema 6 y Tema 13        |
