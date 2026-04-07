---
name: java-best-practices
description: >
  Aplica mejores prácticas de programación Java en cualquier contexto: desde ejercicios
  de consola hasta aplicaciones de escritorio, librerías o sistemas distribuidos.
  Usa esta skill siempre que el usuario escriba, revise, refactorice o diseñe código
  Java — incluso si no lo pide explícitamente. Cubre principios SOLID, Clean Code,
  DRY, KISS, YAGNI, composición, Ley de Demeter, Early Return y Fail Fast,
  diseño funcional con java.util.function y concurrencia con Executors, CompletableFuture
  e hilos virtuales (Java 21+). Actívala ante cualquier clase, método, interfaz o
  entidad en Java, independientemente del tamaño o framework del proyecto.
compatibility: Java 17+, framework-agnóstico
---

# Java Best Practices — Orquestador

Esta skill garantiza que **todo código Java generado, revisado o refactorizado** cumpla
con las mejores prácticas del ecosistema Java, sin importar si el contexto es un
ejercicio académico, una librería, una aplicación de consola, una aplicación de escritorio,
una herramienta de procesamiento de datos o un sistema distribuido.

---

## Cuándo y cómo aplicar esta skill

Antes de escribir o revisar cualquier código Java, Claude debe:

1. **Identificar el contexto** (ejercicio simple, librería, aplicación de consola, escritorio, backend, procesamiento de datos, móvil, etc.)
2. **Aplicar SIEMPRE las reglas universales** (sección siguiente)
3. **Escalar las reglas de diseño** según el tamaño del proyecto (tabla de contexto)
4. **Consultar los archivos de reglas** para ejemplos concretos de cada principio

---

## Reglas universales — aplican en todo proyecto Java

Estas reglas no tienen excepción: deben cumplirse en un ejercicio de 20 líneas y en
una API con 200 clases.

| Regla | Archivo de referencia |
|---|---|
| Todo el código fuente en inglés — identificadores, Javadoc, logs y excepciones | `rule/java-code-language.md` |
| Convenciones de nomenclatura estándar de Java — PascalCase, camelCase, UPPER_SNAKE_CASE | `rule/java-naming-conventions.md` |
| Nunca usar Raw Types (`List` → `List<T>`); regla PECS para comodines | `rule/java-generics.md` |
| Sin comentarios `//` en cuerpo de métodos; Javadoc solo donde aporte contrato | `rule/java-comments.md` |
| `System.out.println` prohibido; usar SLF4J/Log4j con niveles y parametrización | `rule/java-logging.md` |
| DTOs con `record`; validaciones con Jakarta Validation cuando el proyecto lo requiera | `rule/java-dto-records.md` |
| Reducir boilerplate con Lombok; `@Data` prohibido, anotaciones específicas | `rule/java-lombok.md` |
| Operador ternario para decisiones simples de una expresión; nunca ternarios anidados | `rule/java-ternary-operator.md` |
| Nombres expresivos, verbos en métodos, prefijos booleanos | `rule/design-clean-code.md` |
| Una clase, una razón para cambiar (SRP) | `rule/design-single-responsibility.md` |
| Guardas al inicio, sin `else` tras `return` (Early Return / Fail Fast) | `rule/design-early-return.md` |
| Sin lógica duplicada (DRY) | `rule/design-dry.md` |
| Tan simple como el problema lo requiere (KISS) | `rule/design-kiss.md` |
| Solo lo que se necesita hoy (YAGNI) | `rule/design-yagni.md` |
| `Optional`, excepciones de dominio, separar flujo del error del flujo principal | `rule/design-error-handling.md` |
| Elegir la colección correcta; nunca exponer colecciones mutables desde getters | `rule/java-collections.md` |
| `java.time.*` obligatorio; prohibidos `Date`, `Calendar` y `SimpleDateFormat` | `rule/java-datetime.md` |
| Checked vs unchecked, jerarquía de excepciones de dominio, antipatrones | `rule/java-exceptions.md` |
| `final` por defecto; `record` para objetos de valor; colecciones inmutables | `rule/java-immutability.md` |
| `equals`/`hashCode` siempre juntos; `==` solo para primitivos y enums | `rule/java-object-methods.md` |
| `try-with-resources` para todo `AutoCloseable`; nunca cerrar en `finally` manual | `rule/java-resources.md` |
| Streams para transformaciones encadenadas; bucles para lógica con efectos | `rule/java-streams-and-lambdas.md` |
| `StringBuilder` en bucles; prohibido `String` concatenado con `+` en iteraciones | `rule/java-strings.md` |
| `private` por defecto; visibilidad mínima necesaria en cada miembro | `rule/java-visibility.md` |
| `java.util.function` solo para diferir o pasar comportamiento; no como sustituto de métodos | `rule/java-functional-design.md` |
| No crear hilos directamente; usar ExecutorService o hilos virtuales (Java 21+) | `rule/java-concurrency.md` |

---

## Reglas de diseño — escalar según contexto

### Ejercicio o programa de consola (1–5 clases)

Aplicar siempre las reglas universales. Además:

- SRP a nivel de **método**: cada método hace una sola cosa
- No usar `var` para tipos no obvios
- Constantes con nombre para literales de negocio
- Javadoc en métodos públicos si el proyecto tiene más de una clase

### Proyecto mediano (6–30 clases, sin framework)

Además de lo anterior:

| Regla | Archivo de referencia |
|---|---|
| Estructura de paquetes que refleje los conceptos del dominio | `rule/java-project-structure.md` |
| Maven o Gradle para gestión de dependencias y ciclo de build | `rule/java-build-tools.md` |
| Composición sobre herencia | `rule/design-composition-over-inheritance.md` |
| Ley de Demeter (no encadenar llamadas sobre objetos de negocio) | `rule/design-law-of-demeter.md` |
| Abierto para extensión, cerrado para modificación (OCP) | `rule/solid-ocp.md` |
| Depender de abstracciones, no de concretos (DIP) | `rule/solid-dip.md` |
| Interfaces mínimas y cohesivas (ISP) | `rule/solid-isp.md` |
| Sustitución sin sorpresas (LSP) | `rule/solid-lsp.md` |

### Proyecto grande (30+ clases)

Además de todo lo anterior, aplicar con rigor:

- **DIP + inyección por constructor**: nunca `new ConcreteClass()` dentro de una clase que tiene dependencias; pasar las dependencias desde afuera
- **Separación por capas**: cada capa conoce solo la abstracción de la siguiente, nunca su implementación concreta
- **ISP en interfaces de dominio**: interfaces segregadas por responsabilidad, no una interfaz `UserManager` que también gestiona notificaciones y reportes
- **OCP en casos de uso**: nuevas reglas de negocio = nuevas clases, no modificaciones a las existentes
- **LSP en jerarquías de dominio**: si hay herencia, respetar contratos sin sorpresas
- **Ley de Demeter**: nunca `order.getCustomer().getAddress().getCountry()` en una clase de orquestación; delegar en métodos del dominio
- **Concurrencia solo donde el dominio la exige**: identificar qué partes son realmente I/O-bound o CPU-bound antes de introducir ExecutorService o hilos virtuales

---

## Checklist de revisión de código

Antes de entregar cualquier fragmento de código Java, verificar:

- [ ] ¿Hay identificadores, Javadoc o mensajes de excepción que no estén en inglés?
- [ ] ¿Algún identificador viola las convenciones de nomenclatura (PascalCase, camelCase, UPPER_SNAKE_CASE)?
- [ ] ¿Hay `if-else` que solo asigna o retorna un valor y podría ser un ternario?
- [ ] ¿Hay ternarios anidados con más de dos ramas?
- [ ] ¿Hay `System.out.println` o `e.printStackTrace()` en lugar de un logger?
- [ ] ¿Se concatenan strings en llamadas a `log.debug()`/`log.info()` en lugar de usar `{}`?
- [ ] ¿Los DTOs usan `record` cuando no necesitan mutabilidad?
- [ ] ¿Se usa `@Data` de Lombok en lugar de anotaciones específicas?
- [ ] ¿Hay Javadoc en getters/setters triviales o `@Override` sin contrato adicional?
- [ ] ¿Hay Raw Types (`List`, `Map`) sin parámetro de tipo?
- [ ] ¿Cada método tiene un nombre que describe **exactamente** lo que hace?
- [ ] ¿Los booleanos usan prefijos `is`, `has`, `can`, `was`?
- [ ] ¿Hay literales mágicos fuera de logs/excepciones?
- [ ] ¿El camino feliz es plano (sin anidación defensiva)?
- [ ] ¿Se validan nulos e invariantes al inicio del método?
- [ ] ¿Hay lógica duplicada que pueda centralizarse?
- [ ] ¿La clase tiene más de una razón para cambiar?
- [ ] ¿Se usa `new ConcreteClass()` donde debería haber inyección?
- [ ] ¿La interfaz agrupa operaciones de dominios distintos?
- [ ] ¿Hay herencia donde la composición sería más adecuada?
- [ ] ¿Se usa `Consumer`/`Supplier`/`Function` donde un método privado sería más claro?
- [ ] ¿El cuerpo de una lambda supera 2–3 líneas sin extraerse a un método con nombre?
- [ ] ¿Se crean hilos con `new Thread()` en lugar de un `ExecutorService`?
- [ ] ¿El `ExecutorService` se cierra correctamente (try-with-resources o shutdown explícito)?
- [ ] ¿Se captura `InterruptedException` sin restaurar el flag de interrupción?
- [ ] ¿Se usa `synchronized` en métodos que hacen I/O en Java 21+? (potencial pinning)
- [ ] ¿Se usa `newVirtualThreadPerTaskExecutor()` para tareas CPU-bound?

---

## Archivos de reglas disponibles

Consultar el archivo correspondiente para ver ejemplos correctos e incorrectos
con código Java real:

```
rule/
├── design-clean-code.md                   → Nombres, funciones pequeñas, ausencia de ruido, var, comentarios
├── design-single-responsibility.md        → SRP: una clase, una razón para cambiar
├── design-early-return.md                 → Guard clauses, Fail Fast, sin else tras return, Optional
├── design-dry.md                          → No repetir lógica ni conocimiento
├── design-kiss.md                         → Sin abstracciones que el problema no exige
├── design-yagni.md                        → Sin código para requisitos futuros imaginados
├── design-composition-over-inheritance.md → Composición vs herencia
├── design-law-of-demeter.md               → No navegar estructuras ajenas
├── design-error-handling.md               → Optional, excepciones de dominio, separar flujo del error
├── solid-ocp.md                           → Abierto/cerrado mediante polimorfismo
├── solid-dip.md                           → Depender de abstracciones
├── solid-isp.md                           → Interfaces mínimas y específicas
├── solid-lsp.md                           → Sustitución sin sorpresas
├── java-build-tools.md                    → Maven vs Gradle, estructura de carpetas, dependencias, multi-módulo
├── java-code-language.md                  → Todo el código en inglés; literales al usuario según idioma del producto
├── java-collections.md                    → Elegir la colección correcta, inmutabilidad, encapsulamiento
├── java-comments.md                       → Sin // en métodos; Javadoc solo donde aporte contrato real
├── java-concurrency.md                    → Executors, CompletableFuture, sincronización, hilos virtuales (Java 21+)
├── java-datetime.md                       → java.time.*, prohibir Date/Calendar, LocalDate/Instant
├── java-dto-records.md                    → DTOs con record, validaciones Jakarta, grupos, validadores propios
├── java-exceptions.md                     → Checked vs unchecked, excepciones de dominio, antipatrones
├── java-functional-design.md              → java.util.function, lazy evaluation, Consumer/Supplier/Predicate/Function
├── java-generics.md                       → Raw Types y ClassCastException, comodines, regla PECS
├── java-immutability.md                   → final, record, objetos de valor, colecciones inmutables
├── java-logging.md                        → SLF4J/Log4j, niveles, parametrización, MDC, prohibir System.out
├── java-lombok.md                         → @Builder, @Slf4j, @RequiredArgsConstructor; prohibir @Data
├── java-naming-conventions.md             → PascalCase, camelCase, UPPER_SNAKE_CASE, paquetes, sufijos
├── java-object-methods.md                 → equals/hashCode juntos, == vs .equals(), toString, Comparable
├── java-project-structure.md              → Paquetes por concepto, 3 niveles de escala, carpeta shared
├── java-resources.md                      → try-with-resources, AutoCloseable, fugas de conexiones
├── java-streams-and-lambdas.md            → Streams vs bucles, lambdas expresivas, Optional en streams
├── java-strings.md                        → StringBuilder en bucles, Stringly Typed, text blocks
├── java-ternary-operator.md               → Ternario para decisiones simples; prohibir ternarios anidados
└── java-visibility.md                     → private por defecto, package-private, protected, public
```

---

## Instrucción de comportamiento

Cuando Claude genera o revisa código Java con esta skill activa:

1. **No esperar a que el usuario pida** aplicar buenas prácticas — aplicarlas por defecto
2. **Señalar violaciones** con el nombre de la regla y una explicación breve
3. **Proponer la corrección** con código Java real, no solo descripción
4. **Adaptar el nivel de detalle** al contexto: un ejercicio de 3 clases no necesita
   la misma explicación arquitectónica que un sistema con 30+ clases
5. **No sobreingeniería**: aplicar KISS y YAGNI también al elegir qué reglas
   aplicar — un `main()` de demostración no necesita interfaces ni DIP
6. **Concurrencia solo cuando hay necesidad real**: no introducir ExecutorService,
   CompletableFuture ni hilos virtuales en código que no tiene paralelismo genuino
7. **Funcional solo cuando difiere o compone**: no sustituir métodos ordinarios por
   lambdas o interfaces funcionales sin una razón clara de lazy evaluation o composición
