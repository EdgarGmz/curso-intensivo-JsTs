---
name: ts-js-interview-roadmap
description: >-
  Mapa curricular progresivo organizado en Temas y Subtemas de JavaScript, TypeScript,
  Consumo de APIs, Frontend (primero React, después Angular), Estructuras de Datos,
  Algoritmos, Arquitectura y System Design, junto con criterios de promoción y formato
  de PROGRESS.md. Úsese al iniciar una sesión, seleccionar el siguiente tema/subtema
  o evaluar promoción de nivel en PROGRESS.md.
---

# Currículo Progresivo por Temas y Subtemas (TS/JS & Frontend Academy)

## Reglas de Nomenclatura y Progresión

- **Nomenclatura obligatoria al comunicarte con el estudiante:** Usar siempre `Tema X: [Nombre del tema]` y `Subtema X.Y: [Nombre del subtema]`.
- **Visibilidad del nivel:** El nivel (`Nivel 1` a `Nivel 5`) se muestra y actualiza **únicamente en `PROGRESS.md`**, no en los títulos de temas, subtemas ni enunciados de retos.
- **Orden de frameworks Frontend:** Se domina **primero React completo** (`Tema 11` y `Tema 12`) y **después Angular completo** (`Tema 19` y `Tema 20`), evitando mezclar ambas filosofías en paralelo.
- **Cierre de tema:** Al concluir los subtemas/retos de un tema, se activa obligatoriamente el **Cierre con Diario de Aprendizaje** (ver skill `interview-mentor-y-diario`) antes de desbloquear el siguiente tema.
- **Promoción de nivel en `PROGRESS.md`:** Al concluir el bloque de temas de un nivel, el estudiante supera un **Simulacro Integrador** y el agente actualiza su nivel automáticamente en `PROGRESS.md`.

---

## Temario Completo

### Bloque 1 — Fundamentos de JavaScript y TypeScript _(Temas 1 a 4)_

#### Tema 1: Fundamentos de JS y ejecución básica

- **Subtema 1.1:** Variables (`let` vs `const`), reasignación y tipos primitivos.
- **Subtema 1.2:** Coerción implícita/explícita, _truthy_/_falsy_ e igualdad estricta (`===`).
- **Subtema 1.3:** Operadores, condicionales, ciclos y _template literals_.
- **Tipo de retos:** Lógica básica, validaciones de entrada y control de flujo.

#### Tema 2: Funciones, Scope y Hoisting

- **Subtema 2.1:** Declaración, expresión, _arrow functions_ y parámetros por defecto.
- **Subtema 2.2:** _Scope_ léxico, _block scope_ y _hoisting_.
- **Subtema 2.3:** Manejo básico de errores (`try/catch`, `throw`, `Error`).
- **Tipo de retos:** Funciones puras, trazado de salidas y depuración de _scope_.

#### Tema 3: Estructuras base, datos crudos e introducción funcional

- **Subtema 3.1:** Arrays, objetos, referencias en memoria vs copias superficiales.
- **Subtema 3.2:** Métodos nativos (`map`, `filter`, `reduce`, `some`, `every`, `find`).
- **Subtema 3.3:** _Destructuring_, _spread_ (`...`) y _rest_ aplicados a payloads JSON crudos.
- **Tipo de retos:** Limpieza, normalización y transformación de colecciones/objetos simulando respuestas crudas de API sin mutación accidental.

#### Tema 4: Fundamentos de TypeScript

- **Subtema 4.1:** Primitivos, _type annotations_, _type inference_ y `tsconfig.json` estricto (`strict`, `noUncheckedIndexedAccess`).
- **Subtema 4.2:** `interface`, `type` aliases, propiedades opcionales y `readonly`.
- **Subtema 4.3:** _Union_ (`|`), _intersection_ (`&`), literales y `as const` frente a `enum`.
- **Tipo de retos:** Modelado de respuestas de API y dominios sencillos migrando lógica a TS estricto sin `any`.

---

### Bloque 2 — Runtime de JS, TS Intermedio, Consumo de APIs y React _(Temas 5 a 12)_

#### Tema 5: Closures, Contexto y Prototipos

- **Subtema 5.1:** _Execution Context_ y _Closures_ (estado privado y memoización).
- **Subtema 5.2:** `this`, `bind`, `call` y `apply`.
- **Subtema 5.3:** Prototipos, cadena prototipal, _Garbage Collection_ y fugas de memoria comunes.
- **Tipo de retos:** Fábricas con estado privado, memoización y depuración de `this`.

#### Tema 6: Asincronía y Event Loop

- **Subtema 6.1:** _Call Stack_, _Event Loop_, _Microtasks_ y _Macrotasks_.
- **Subtema 6.2:** _Promises_ (`all`, `allSettled`, `race`, `any`) y `async`/`await`.
- **Subtema 6.3:** Manejo avanzado de errores asíncronos, cancelación (`AbortController`) y control de concurrencia.
- **Tipo de retos:** Predicción de _Event Loop_, reintentos con _backoff_, colas con límite de concurrencia y `debounce`/`throttle`.

#### Tema 7: Programación Funcional e Inmutabilidad

- **Subtema 7.1:** _Higher-order functions_ y composición de funciones.
- **Subtema 7.2:** Inmutabilidad práctica en estructuras anidadas y separación de efectos secundarios.
- **Subtema 7.3:** Módulos (`ESM`) y diseño de utilidades puras reutilizables.
- **Tipo de retos:** Pipelines de transformación inmutables y componibles.

#### Tema 8: TypeScript Intermedio y Narrowing

- **Subtema 8.1:** _Generics_ (`<T>`) y _Generic Constraints_ (`extends`).
- **Subtema 8.2:** _Type Narrowing_, `unknown` y _Type Guards_ (`x is T`).
- **Subtema 8.3:** _Discriminated Unions_, tipado de funciones asíncronas y patrón `Result<T, E>`.
- **Tipo de retos:** Validadores seguros en frontera, abstracciones genéricas y contratos de estado sin _casts_ inseguros.

#### Tema 9: Metaprogramación de Tipos Base

- **Subtema 9.1:** _Utility Types_ nativos y propios (`Partial`, `Pick`, `Omit`, `Record`).
- **Subtema 9.2:** `keyof`, `typeof`, _Indexed Access Types_ y _Mapped Types_.
- **Subtema 9.3:** _Conditional Types_, `infer` y _Template Literal Types_.
- **Tipo de retos:** Implementación propia de _Utility Types_ y tipado dinámico de eventos o rutas.

#### Tema 10: Consumo de APIs y Transformación de Datos Crudos (Agnóstico)

- **Subtema 10.1:** `fetch`, manejo de códigos HTTP, _timeouts_, errores de red y `AbortController`.
- **Subtema 10.2:** Capa adaptadora en frontera: validar payload `unknown` (DTO crudo) y mapearlo a un _ViewModel_ limpio para el usuario.
- **Subtema 10.3:** Modelado de estados de vista con _Discriminated Unions_ (`idle | loading | success | error | empty`), formateo, filtrado, búsqueda y paginación.
- **Tipo de retos:** Clientes HTTP tipados y adaptadores que convierten JSON crudo e inconsistente en datos listos para presentar en pantalla.

#### Tema 11: React con TypeScript — Componentes, Estado y Consumo de APIs

- **Subtema 11.1:** Componentes funcionales tipados, `props`, composición y renderizado seguro de listas (`key`).
- **Subtema 11.2:** Estado local y derivado (`useState`), manejo de eventos y formularios tipados.
- **Subtema 11.3:** `useEffect` con limpieza y `AbortController`, _custom hooks_ de _data-fetching_ y renderizado completo de estados (`loading`, `error`, `empty`, `success`).
- **Tipo de retos:** Pantallas y _custom hooks_ en React + TS que consumen APIs reales/mockeadas, transforman datos crudos y muestran resultados claros al usuario.

#### Tema 12: React Avanzado — Patrones, Rendimiento y Estado del Servidor

- **Subtema 12.1:** Prevención de _race conditions_ en búsquedas en vivo (_debounce_ + cancelación) y sincronización de estado servidor vs cliente.
- **Subtema 12.2:** Optimización de renderizado con criterio (`React.memo`, `useMemo`, `useCallback`, división de estado) y caché/revalidación en cliente.
- **Subtema 12.3:** _Optimistic UI_, tablas/listas paginadas o filtrables y pruebas de componentes/hooks centradas en el usuario.
- **Tipo de retos:** Buscadores en vivo sin respuestas desordenadas, tablas interactivas de datos crudos y flujos con actualización optimista.

---

### Bloque 3 — Estructuras de Datos, Algoritmos, TS Avanzado y Angular _(Temas 13 a 20)_

#### Tema 13: Complejidad (Big O) y Patrones Lineales

- **Subtema 13.1:** _Big O Notation_ (tiempo, espacio y costo amortizado).
- **Subtema 13.2:** _Two Pointers_ y _Prefix Sum_ en arreglos y strings.
- **Subtema 13.3:** _Sliding Window_ fijo y dinámico.
- **Tipo de retos:** Optimización de `O(n^2)` a `O(n)` justificando memoria y tiempo.

#### Tema 14: Hashing, Pilas, Colas y Listas

- **Subtema 14.1:** _Hash Maps_ y _Sets_ para búsqueda en `O(1)`.
- **Subtema 14.2:** _Stacks_ (pilas) y _Queues_ (colas / deque).
- **Subtema 14.3:** _Linked Lists_ y manipulación de punteros _in-place_.
- **Tipo de retos:** Caché LRU, validadores de sintaxis y manipulación eficiente de listas.

#### Tema 15: Árboles, BST y Heaps

- **Subtema 15.1:** Árboles binarios y recorridos (DFS pre/in/post-orden y BFS por niveles).
- **Subtema 15.2:** _Binary Search Trees_ (BST) y validación de invariantes.
- **Subtema 15.3:** _Heaps / Priority Queues_, ordenamiento y _Binary Search_ (incluyendo búsqueda sobre espacio de respuestas).
- **Tipo de retos:** Planificación con colas de prioridad, recorridos y búsqueda binaria en optimización.

#### Tema 16: Grafos, Recursión y Backtracking

- **Subtema 16.1:** Representación de grafos, BFS y DFS.
- **Subtema 16.2:** Detección de ciclos, orden topológico y caminos más cortos.
- **Subtema 16.3:** Recursión estructurada y _Backtracking_ con poda.
- **Tipo de retos:** Resolución de dependencias, rutas mínimas y búsqueda combinatoria.

#### Tema 17: Greedy y Programación Dinámica

- **Subtema 17.1:** Estrategias _Greedy_ y demostración de elección óptima local.
- **Subtema 17.2:** _Dynamic Programming_ con _Memoization_ (top-down).
- **Subtema 17.3:** _Dynamic Programming_ con _Tabulation_ (bottom-up) y optimización de espacio.
- **Tipo de retos:** Problemas clásicos y variantes con definición clara de estados y transiciones.

#### Tema 18: TypeScript Avanzado y APIs Tipadas

- **Subtema 18.1:** Tipos recursivos, _deep utility types_ e inferencia avanzada.
- **Subtema 18.2:** _Branded types_ y prevención de estados inválidos en tiempo de compilación.
- **Subtema 18.3:** Diseño de APIs tipadas (_builders_ encadenables, _EventEmitter_ estricto).
- **Tipo de retos:** Librerías y contratos fuertemente tipados con ergonomía de desarrollo.

#### Tema 19: Angular con TypeScript — Componentes Standalone, Signals, DI y HttpClient

- **Subtema 19.1:** Filosofía de Angular frente a React: componentes _standalone_, plantillas (`@if`, `@for`) y entradas/salidas tipadas (`input()`, `output()`).
- **Subtema 19.2:** _Dependency Injection_, servicios HTTP con `HttpClient` y adaptadores DTO → _ViewModel_.
- **Subtema 19.3:** _Signals_ (`signal`, `computed`, `effect`) y _pipes_/formateo para presentar datos crudos con estados de carga, error y vacío.
- **Tipo de retos:** Flujos de consumo de APIs en Angular _standalone_ con servicios tipados y transformación limpia hacia la vista.

#### Tema 20: Angular Avanzado — RxJS, Estado Reactivo y Rendimiento

- **Subtema 20.1:** _Observables_ y operadores clave (`map`, `catchError`, `debounceTime`, `distinctUntilChanged`, `switchMap`, `combineLatest`).
- **Subtema 20.2:** Cancelación automática con `switchMap` para eliminar _race conditions_ e interoperabilidad RxJS ↔ _Signals_.
- **Subtema 20.3:** Detección de cambios (`OnPush`), formularios reactivos tipados y pruebas de servicios/componentes en Angular.
- **Tipo de retos:** Buscador reactivo con `switchMap`, composición de múltiples APIs y vistas optimizadas con `OnPush` + _Signals_.

---

### Bloque 4 — Ingeniería Senior, Arquitectura y Calidad en Producción _(Temas 21 a 24)_

#### Tema 21: Principios de Diseño y Clean Code

- **Subtema 21.1:** Principios SOLID aplicados a TS (Backend y Frontend).
- **Subtema 21.2:** Detección de _code smells_, deuda técnica y _refactoring_ seguro.
- **Tipo de retos:** Refactorización de módulos _legacy_ con pruebas de regresión.

#### Tema 22: Patrones y Arquitectura Modular (Backend y Frontend)

- **Subtema 22.1:** _Clean Architecture_, arquitectura por _features_ y separación Dominio / Adaptadores / UI.
- **Subtema 22.2:** _Dependency Injection_, _Repository_, _Factory_, _Observer_ y _Strategy_.
- **Tipo de retos:** Diseño _Low-Level Design_ (LLD) y desacoplamiento de capas de datos crudos frente a UI (React o Angular).

#### Tema 23: Testing Avanzado y API Design

- **Subtema 23.1:** _Unit Testing_, _Integration Testing_ y dobles de prueba en frontera de red sin probar detalles internos.
- **Subtema 23.2:** Diseño de APIs y contratos estables orientados a consumidores frontend/backend.
- **Tipo de retos:** Contratos estables + suites de pruebas resilientes ante refactorizaciones.

#### Tema 24: Rendimiento, Concurrencia y Seguridad (Web y Node)

- **Subtema 24.1:** Optimización de rendimiento y memoria en Node y navegador (_Web Vitals_, _code splitting_).
- **Subtema 24.2:** Concurrencia, _backpressure_ y control de carga.
- **Subtema 24.3:** Seguridad en JS/TS (_prototype pollution_, XSS, sanitización, validación en frontera y manejo seguro de sesiones).
- **Tipo de retos:** Diagnóstico de cuellos de botella, mitigación de fugas de memoria y auditoría de incidentes simulados.

---

### Bloque 5 — System Design y Liderazgo Técnico _(Temas 25 a 27)_

#### Tema 25: System Design y Escalabilidad (HLD + Frontend System Design)

- **Subtema 25.1:** Sistemas distribuidos, escalabilidad horizontal/vertical, consistencia y disponibilidad.
- **Subtema 25.2:** Estrategias de caché (cliente, CDN, servidor) y patrón BFF (_Backend for Frontend_).
- **Tipo de retos:** Diseño _end-to-end_ de sistemas de alto tráfico incluyendo arquitectura cliente-servidor.

#### Tema 26: Resiliencia, Eventos y Observabilidad

- **Subtema 26.1:** _Event-Driven Architecture_, colas de mensajes, _rate limiting_ e idempotencia.
- **Subtema 26.2:** Tolerancia a fallos (_retries_, _circuit breakers_), degradación elegante y observabilidad (_logs_, métricas, _traces_).
- **Tipo de retos:** Diseño ante fallos parciales, picos de tráfico y sincronización en tiempo real.

#### Tema 27: Arquitectura Evolutiva y Liderazgo Técnico

- **Subtema 27.1:** Gestión de deuda técnica, ADRs/RFCs y análisis de _trade-offs_.
- **Subtema 27.2:** _Code Reviews_ de alto impacto, _mentoring_ y _post-mortems_.
- **Tipo de retos:** Redacción/defensa de RFCs y revisión crítica de arquitecturas ajenas.

---

## Referencia Interna para Mapeo de Niveles en `PROGRESS.md`

_(Uso exclusivo del agente al actualizar `PROGRESS.md`; no mostrar el nivel en nombres de temas ni enunciados de retos)._

| Nivel en `PROGRESS.md`                 | Rango de Temas | Criterio de promoción al siguiente nivel                                                                                                                                                                  |
| -------------------------------------- | -------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Nivel 1 — Junior Developer**         | Temas 1 a 4    | Resolver manipulación de datos (incluyendo JSON crudo) sin `any`, manejar `null`/`undefined` con seguridad, detectar _edge cases_ evidentes y explicar _scope_ y mutabilidad.                             |
| **Nivel 2 — Mid-Level Developer**      | Temas 5 a 12   | Dominar _Event Loop_, asincronía sin _race conditions_, genéricos/_narrowing_ sin _casts_ inseguros, consumo tipado de APIs y construcción sólida de flujos completos en **React**.                       |
| **Nivel 3 — Advanced Developer**       | Temas 13 a 20  | Pasar de fuerza bruta a algoritmos óptimos justificando _Big O_, construir APIs tipadas avanzadas y dominar el flujo completo de **Angular** (_Standalone_, _Signals_, DI y RxJS) sin mezclar filosofías. |
| **Nivel 4 — Senior Developer**         | Temas 21 a 24  | Diseñar sistemas modulares backend/frontend sin sobreingeniería, justificar _trade-offs_, escribir pruebas resilientes y resolver incidentes realistas de producción.                                     |
| **Nivel 5 — Senior+ / Staff Engineer** | Temas 25 a 27  | Conducir _System Design_ (HLD + Frontend System Design), resiliencia distribuida y liderazgo técnico (RFCs, _post-mortems_ y revisiones críticas).                                                        |

---

## Estructura de `PROGRESS.md`

**Archivo administrado automáticamente por el agente** (el estudiante solo lo lee para consultar su avance sin sesgos):

1. **Perfil activo:** Nivel actual (único lugar donde se muestra el nivel), tema activo y objetivo.
2. **Estado de temas y diario:** Tabla con `Nivel | Tema | Estado | Entrada en Diario` (`Bloqueado` / `Pendiente` / `En curso` / `Diario pendiente` / `Cerrado`).
3. **Bitácora de retos y simulacros:** Tabla con `Fecha | Referencia | Tema | Modalidad | Tiempo | Promedio Rúbrica (1–5) | Estado / Veredicto`.
4. **Debilidades activas (Repaso espaciado):** `Concepto | Síntoma detectado | Fecha detección | Próximo repaso (+3d / +7d / +21d)`.
