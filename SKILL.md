---
name: java-best-practices
description: >
  Aplica mejores prácticas de programación Java en cualquier contexto: desde ejercicios
  de consola hasta aplicaciones de escritorio, librerías o sistemas distribuidos.
  Usa esta skill siempre que el usuario escriba, revise, refactorice o diseñe código
  Java — incluso si no lo pide explícitamente. Cubre principios SOLID, Clean Code,
  DRY, KISS, YAGNI, composición, Ley de Demeter, Early Return y Fail Fast, tipado
  explícito, concurrencia (incluyendo hilos virtuales) y el stack de verificación
  automática de Maven (Checkstyle, PMD, SpotBugs, formatter, orden de imports).
  Actívala ante cualquier clase, método, interfaz o entidad en Java, independientemente
  del tamaño o framework del proyecto.
compatibility: Java 17+ (Java 21+ para hilos virtuales), framework-agnóstico
---

# Java Best Practices — Orquestador

Esta skill garantiza que **todo código Java generado, revisado o refactorizado** cumpla
con las mejores prácticas del ecosistema Java, sin importar si el contexto es un
ejercicio académico, una librería, una aplicación de consola o un sistema distribuido.

---

## Cuándo y cómo aplicar esta skill

Antes de escribir o revisar cualquier código Java, Claude debe:

1. **Identificar el contexto** (ejercicio simple, librería, aplicación de consola, sistema distribuido, etc.)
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
| Importaciones explícitas en cabecera; prohibidos FQN inline y wildcard imports | `rule/java-imports.md` |
| Nunca usar Raw Types (`List` → `List<T>`); regla PECS para comodines | `rule/java-generics.md` |
| Prohibido `var`; tipado explícito siempre, sin excepción | `rule/typing-no-var.md` |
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
| Concurrencia con `ExecutorService`/`CompletableFuture`/hilos virtuales, solo cuando el problema lo exige | `rule/java-concurrency.md` |
| `Supplier`/`Consumer`/`Predicate`/`Function` para diferir o componer comportamiento | `rule/java-functional-design.md` |
| Stack de verificación automática — Checkstyle, PMD, SpotBugs, formatter, orden de imports | `rule/java-static-analysis.md` |

### Proyecto grande (30+ clases)

Además de todo lo anterior, aplicar con rigor:

- **DIP + inyección por constructor**: nunca `new ConcreteClass()` dentro de una clase que tiene dependencias; pasar las dependencias desde afuera
- **Separación por capas**: cada capa conoce solo la abstracción de la siguiente, nunca su implementación concreta
- **ISP en interfaces de dominio**: interfaces segregadas por responsabilidad, no una interfaz `UserManager` que también gestiona notificaciones y reportes
- **OCP en casos de uso**: nuevas reglas de negocio = nuevas clases, no modificaciones a las existentes
- **LSP en jerarquías de dominio**: si hay herencia, respetar contratos sin sorpresas
- **Ley de Demeter**: nunca `order.getCustomer().getAddress().getCountry()` en una clase de orquestación; delegar en métodos del dominio

---

## Verificación automatizada — Maven (Checkstyle, PMD, SpotBugs, formatter, imports)

A partir de proyecto mediano, esta skill no depende solo de que el agente recuerde las reglas: incluye un stack de 5 plugins Maven que las aplica mecánicamente. Dos de ellos autocorrigen (`impsort-maven-plugin`, `formatter-maven-plugin`); tres solo verifican y rompen el build (`maven-checkstyle-plugin`, `maven-pmd-plugin`, `spotbugs-maven-plugin`). El detalle completo, incluyendo qué regla de esta skill refuerza cada verificación puntual, está en `rule/java-static-analysis.md`.

Los archivos de configuración de referencia — listos para copiar a un proyecto real — viven en `config/`:

```
config/
├── pom-plugins-snippet.xml     → bloque <build><plugins> completo, en el orden correcto
├── checkstyle.xml              → sintaxis y convenciones
├── checkstyle-suppressions.xml → supresiones justificadas
├── pmd-ruleset.xml             → diseño y semántica estática, por prioridad
├── spotbugs-include.xml        → lista blanca de patrones bytecode/dataflow
├── spotbugs-exclude.xml        → falsos positivos conocidos (Lombok, JPA, tests)
└── eclipse-formatter.xml       → perfil de formato (tabs, 120 columnas, llaves K&R)
```

---

## Checklist de revisión de código

Antes de entregar cualquier fragmento de código Java, verificar:

- [ ] ¿Hay FQN inline (paquete completo dentro de un método) sin colisión de nombres que lo justifique?
- [ ] ¿Hay `import ...*` wildcard imports en lugar de importaciones explícitas?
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
- [ ] ¿Se crean hilos con `new Thread()` en vez de `ExecutorService` o hilos virtuales?
- [ ] ¿Hay una interfaz funcional (`Supplier`, `Consumer`, `Predicate`, `Function`) donde un método ordinario sería más claro?
- [ ] Si el proyecto usa Maven — ¿están configurados `impsort-maven-plugin`, `formatter-maven-plugin`, Checkstyle, PMD y SpotBugs? (`rule/java-static-analysis.md`, assets en `config/`)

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
├── java-concurrency.md                    → ExecutorService, CompletableFuture, hilos virtuales (Java 21+)
├── java-datetime.md                       → java.time.*, prohibir Date/Calendar, LocalDate/Instant
├── java-dto-records.md                    → DTOs con record, validaciones Jakarta, grupos, validadores propios
├── java-exceptions.md                     → Checked vs unchecked, excepciones de dominio, antipatrones
├── java-functional-design.md              → Supplier/Consumer/Predicate/Function, lazy evaluation
├── java-generics.md                       → Raw Types y ClassCastException, comodines, regla PECS
├── java-immutability.md                   → final, record, objetos de valor, colecciones inmutables
├── java-imports.md                        → Prohibir FQN inline y wildcard imports; importaciones explícitas ordenadas
├── java-logging.md                        → SLF4J/Log4j, niveles, parametrización, MDC, prohibir System.out
├── java-lombok.md                         → @Builder, @Slf4j, @RequiredArgsConstructor; prohibir @Data
├── java-naming-conventions.md             → PascalCase, camelCase, UPPER_SNAKE_CASE, paquetes, sufijos
├── java-object-methods.md                 → equals/hashCode juntos, == vs .equals(), toString, Comparable
├── java-project-structure.md              → Paquetes por concepto, 3 niveles de escala, carpeta shared
├── java-resources.md                      → try-with-resources, AutoCloseable, fugas de conexiones
├── java-static-analysis.md                → Checkstyle, PMD, SpotBugs, formatter e impsort — stack completo de Maven
├── java-streams-and-lambdas.md            → Streams vs bucles, lambdas expresivas, Optional en streams
├── java-strings.md                        → StringBuilder en bucles, Stringly Typed, text blocks
├── java-ternary-operator.md               → Ternario para decisiones simples; prohibir ternarios anidados
├── java-visibility.md                     → private por defecto, package-private, protected, public
└── typing-no-var.md                       → Prohibido var; tipado explícito siempre
```

Además, `config/` contiene los archivos de configuración de referencia (Checkstyle, PMD, SpotBugs, formatter, snippet de `pom.xml`) documentados en `rule/java-static-analysis.md`.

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
