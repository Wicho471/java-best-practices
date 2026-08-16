---
title: java-static-analysis
impact: HIGH
tags: checkstyle, pmd, spotbugs, formatter-maven-plugin, impsort-maven-plugin, calidad, automatización, maven, ci
---

## El agente aplica las reglas al escribir; el build las hace innegociables

Todas las reglas de esta skill dependen de que el agente (o la persona) las recuerde y las aplique en cada archivo. Un pipeline de Maven que verifica mecánicamente el código no depende de la memoria de nadie: falla el build si una regla se rompe, sin excepción y sin importar quién escribió el código.

Este archivo documenta el stack de cuatro plugins de Maven que automatiza la aplicación de las reglas de esta skill, y qué regla concreta refuerza cada uno. Los archivos de configuración de referencia viven en `config/` dentro de esta skill, listos para copiarse a un proyecto real.

---

## Dos tipos de plugin: los que corrigen y los que solo verifican

| Tipo | Plugins | Fase de Maven | Comportamiento |
|---|---|---|---|
| **Autocorrección** | `impsort-maven-plugin`, `formatter-maven-plugin` | `process-sources` (antes de compilar) | Reescriben el archivo `.java` directamente. No fallan el build. |
| **Verificación (gate)** | `maven-checkstyle-plugin`, `maven-pmd-plugin`, `spotbugs-maven-plugin` | `verify` (después de compilar y testear) | Solo reportan y **rompen el build**. Nunca modifican código. |

El orden importa: si el formateo y el orden de imports se corrigen automáticamente antes de compilar, cuando Checkstyle/PMD/SpotBugs corren en `verify` ya no quedan violaciones triviales de estilo — solo quedan violaciones de diseño o de lógica que sí requieren una decisión humana (o del agente).

El bloque completo `<build><plugins>` con las 5 herramientas configuradas, en el orden correcto, está en `config/pom-plugins-snippet.xml`.

---

## Capa 1 — `impsort-maven-plugin`: orden de imports

Ordena los imports por grupo (`java.` → `javax.` → `jakarta.` → `org.` → `com.`) y **elimina imports no usados** automáticamente, sin intervención manual.

```xml
<groups>java.,javax.,jakarta.,org.,com.</groups>
<staticGroups>java,*</staticGroups>
<removeUnused>true</removeUnused>
```

Refuerza directamente `rule/java-imports.md`. Como este plugin ya corrige el orden antes de compilar, la regla `ImportOrder` de Checkstyle (ver más abajo) se configura como `warning` en vez de `error`: es una red de seguridad, no la primera línea de defensa.

---

## Capa 2 — `formatter-maven-plugin`: formato consistente

Aplica el perfil `config/eclipse-formatter.xml` a cada archivo antes de compilar. Los ajustes clave del perfil:

| Ajuste | Valor |
|---|---|
| Indentación | Tabs (`tabulation.char = tab`), ancho visual 4 |
| Longitud de línea | 120 columnas (`lineSplit`) |
| Posición de llaves | Misma línea de apertura — estilo K&R (`brace_position = end_of_line`) |

Con este plugin activo, nunca se discute manualmente indentación, llaves o longitud de línea — ni en revisión de código ni en lo que el agente genera. Es la base física sobre la que se aplican `design-clean-code.md` y `java-comments.md`.

---

## Capa 3 — Checkstyle: sintaxis y convenciones

Primer gate de verificación. Opera sobre el árbol de tokens del archivo fuente — no entiende tipos ni flujo de datos, solo estructura y texto. `severity=error` a nivel global: cualquier violación rompe el build salvo que se indique lo contrario por módulo.

| Módulo de `config/checkstyle.xml` | Refuerza |
|---|---|
| `AvoidStarImport`, `RedundantImport`, `UnusedImports` | `rule/java-imports.md` |
| `IllegalImport` (`Date`, `Calendar`, `SimpleDateFormat`, `Thread`, `Vector`, `Hashtable`...) | `rule/java-datetime.md`, `rule/java-concurrency.md` |
| `RegexpSinglelineJava` (prohíbe FQN inline) | `rule/java-imports.md` |
| `VisibilityModifier` (`packageAllowed=false`) | `rule/java-visibility.md` |
| `EqualsHashCode`, `CovariantEquals`, `StringLiteralEquality` | `rule/java-object-methods.md` |
| `CyclomaticComplexity` (máx. 10), `MethodLength` (máx. 40, sin contar líneas vacías) | `rule/design-single-responsibility.md` — convierte "un método hace una sola cosa" en un número verificable |
| `NestedIfDepth` (máx. 3), `NestedTryDepth` (máx. 1) | `rule/design-early-return.md` |
| `HideUtilityClassConstructor` | `rule/design-clean-code.md` |

`ImportOrder` está declarado con `severity="warning"` a propósito: `impsort-maven-plugin` ya corrigió el orden en `process-sources`, así que si Checkstyle lo detecta en `verify` es señal de que algo se ejecutó fuera de orden, no un error de diseño que deba romper el build.

### Supresiones — la excepción debe justificarse, no ocultarse

`config/checkstyle-suppressions.xml` excluye archivos completos de un check puntual, y los comentarios `CHECKSTYLE:OFF: ReglaX` / `CHECKSTYLE:ON` suprimen tramos específicos dentro de un archivo. Ambos mecanismos son legítimos, pero cada supresión debe llevar un comentario explicando **por qué** es un falso positivo — la misma disciplina que exige `rule/java-comments.md` para cualquier comentario que sobreviva en el código.

```xml
<!-- ❌ Supresión sin justificación — invita a abusar del mecanismo -->
<suppress files="LegacyMapper\.java" checks="CyclomaticComplexity" />

<!-- ✅ Supresión justificada -->
<!-- Ignorar falsos positivos de casteos genéricos en logs de validación -->
<suppress files="ExtraSchemaValidator\.java" checks="RegexpSinglelineJava" />
```

---

## Capa 4 — PMD: diseño y semántica estática

PMD analiza el AST (árbol de sintaxis) con contexto semántico, no solo tokens: entiende tipos, herencia y flujo de control. `config/pmd-ruleset.xml` clasifica cada regla en 5 prioridades; `minimumPriority=3` en el plugin significa que **solo las prioridades 1–3 rompen el build**, y 4–5 quedan como reporte informativo.

| Prioridad | Regla destacada | Refuerza |
|---|---|---|
| 1 — Crítico | `UseExplicitTypes` | **`rule/typing-no-var.md`** — esta es la aplicación mecánica real de la prohibición de `var` |
| 1 — Crítico | `AvoidFullyQualifiedNames` (XPath propia del proyecto) | `rule/java-imports.md` |
| 1 — Crítico | `CloseResource` | `rule/java-resources.md` |
| 1 — Crítico | `AvoidCatchingNPE`, `EqualsNull`, `NullAssignment` | `rule/design-error-handling.md` |
| 2 — Alto | `UseTryWithResources` | `rule/java-resources.md` |
| 2 — Alto | `AvoidThrowingRawExceptionTypes`, `AvoidRethrowingException` | `rule/java-exceptions.md` |
| 3 — Medio | `TooManyMethods` (>15), `ExcessiveParameterList` (>5) | `rule/design-single-responsibility.md` |
| 3 — Medio | `AvoidDuplicateLiterals` (>3) | `rule/design-dry.md` |
| 4 — Bajo (solo reporte) | `GodClass`, `TooManyFields` (>10) | `rule/design-single-responsibility.md` |

Si `typing-no-var.md` alguna vez parece "solo una preferencia de estilo", `UseExplicitTypes` en prioridad 1 es la prueba de que este proyecto la trata como un defecto que rompe el build, al mismo nivel que un recurso sin cerrar.

---

## Capa 5 — SpotBugs: lo que Checkstyle y PMD no pueden ver

SpotBugs analiza **bytecode compilado** con seguimiento de flujo de datos. Es la única capa que detecta condiciones de carrera, rutas donde una variable *es* `null` (no solo *podría* serlo), y ciertos patrones de seguridad — nada de esto es visible en el árbol de sintaxis fuente que usan Checkstyle y PMD.

`config/spotbugs-include.xml` sigue un modelo de **lista blanca**: solo se reportan los patrones declarados explícitamente, organizados en bloques:

| Bloque | Patrones ejemplo | Refuerza |
|---|---|---|
| Concurrencia (`MT_CORRECTNESS`) | `IS2_INCONSISTENT_SYNC`, `DC_DOUBLECHECK`, `DL_SYNCHRONIZATION_ON_BOOLEAN` | `rule/java-concurrency.md` |
| Null pointer (`CORRECTNESS`) | `NP_NULL_ON_SOME_PATH`, `NP_ALWAYS_NULL` | `rule/design-error-handling.md` |
| Seguridad (`SECURITY`) | `HRS_REQUEST_PARAMETER_TO_HTTP_HEADER`, `PT_RELATIVE_PATH_TRAVERSAL`, `DMI_CONSTANT_DB_PASSWORD` | Sin regla dedicada todavía en esta skill — ver nota abajo |
| Rendimiento (`PERFORMANCE`) | `SBSC_USE_STRINGBUFFER_CONCATENATION` | `rule/java-strings.md` |

> **Nota**: el bloque de seguridad de `spotbugs-include.xml` es, hoy, la única cobertura de seguridad en toda la skill — no existe un `rule/java-security.md`. Si el proyecto maneja autenticación, entrada de usuario o secretos, vale la pena evaluar si esta skill necesita esa regla dedicada en vez de depender solo del filtro de SpotBugs.

`config/spotbugs-exclude.xml` complementa el include con exclusiones de falsos positivos conocidos (entidades JPA con campos mutables, DTOs con `equals`/`hashCode` generados por Lombok, clases de test). Igual que con Checkstyle, cada exclusión debe tener un comentario que explique por qué es un falso positivo y no una violación real ignorada.

---

## Assets de esta skill — `config/`

| Archivo | Se copia a (ruta esperada por `pom-plugins-snippet.xml`) |
|---|---|
| `pom-plugins-snippet.xml` | Bloque `<build><plugins>` — pegar en el `pom.xml` del proyecto |
| `checkstyle.xml` | `src/main/resources/verification/checkstyle.xml` |
| `checkstyle-suppressions.xml` | `src/main/resources/verification/checkstyle-suppressions.xml` |
| `pmd-ruleset.xml` | `src/main/resources/verification/pmd-ruleset.xml` |
| `spotbugs-include.xml` | `src/main/resources/verification/spotbugs-include.xml` |
| `spotbugs-exclude.xml` | `src/main/resources/verification/spotbugs-exclude.xml` |
| `eclipse-formatter.xml` | `src/main/resources/eclipse-formatter.xml` |

---

## Cuándo aplicar esta regla

- **Ejercicio o programa de consola (1–5 clases)**: no aplica — el costo de configurar 5 plugins no se justifica.
- **Proyecto mediano (6–30 clases)**: aplicar en cuanto el proyecto adopta Maven (ver `rule/java-build-tools.md`). Es el punto natural para instalar el stack completo.
- **Proyecto grande (30+ clases)**: obligatorio. En este tamaño, depender solo de que el agente "recuerde" las reglas ya no es viable.

---

## Señales de violación

| Señal | Problema |
|---|---|
| `mvn verify` pasa pero el código tiene `var`, imports desordenados o `System.out.println` | El stack no está realmente instalado o algún plugin falta en el `pom.xml` |
| Checkstyle/PMD/SpotBugs corren pero nunca rompen el build | Faltan las `<executions>` con `<phase>verify</phase>` y el `<goal>check</goal>` |
| El formateo se discute en revisiones de código | `formatter-maven-plugin` no está en el pipeline, o no se ejecuta antes de entregar el código |
| Un archivo tiene `@SuppressWarnings`, `CHECKSTYLE:OFF` o entradas en `spotbugs-exclude.xml` sin comentario que explique por qué | Supresión no justificada — riesgo de ocultar una violación real |
| `minimumPriority` de PMD se relajó de 3 a un número mayor sin razón documentada | Se está bajando la exigencia del gate en vez de corregir el código |
| Un método está bien nombrado pero excede 40 líneas o complejidad ciclomática 10 | `design-single-responsibility.md` no se aplicó a nivel de método, aunque el nombre sea correcto |
