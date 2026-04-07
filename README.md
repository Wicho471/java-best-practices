# java-best-practices

Agent skill para Java — mejores prácticas de diseño, SOLID, Clean Code y patrones del ecosistema Java, optimizadas para agentes de IA.

Funciona con Claude Code, Cursor, Cline, Copilot y cualquier agente compatible con el formato [agent-skills](https://vercel.com/docs/agent-resources/skills).

## Instalación

```bash
npx skills add org.axolotlj/java-best-practices
```

O instalar manualmente: descarga `java-best-practices.zip` y descomprímelo en el directorio de skills de tu agente.

## Qué incluye

34 reglas organizadas por categoría:

| Categoría | Reglas |
|---|---|
| **Clean Code / Design** | `design-clean-code`, `design-single-responsibility`, `design-early-return`, `design-dry`, `design-kiss`, `design-yagni`, `design-composition-over-inheritance`, `design-law-of-demeter`, `design-error-handling` |
| **SOLID** | `solid-ocp`, `solid-dip`, `solid-isp`, `solid-lsp` |
| **Java** | `java-build-tools`, `java-code-language`, `java-collections`, `java-comments`, `java-concurrency`, `java-datetime`, `java-dto-records`, `java-exceptions`, `java-functional-design`, `java-generics`, `java-immutability`, `java-logging`, `java-lombok`, `java-naming-conventions`, `java-object-methods`, `java-project-structure`, `java-resources`, `java-streams-and-lambdas`, `java-strings`, `java-ternary-operator`, `java-visibility` |

Cada regla incluye:

- **Impacto** (`HIGH` / `CRITICAL` / `MEDIUM`)
- Código ❌ incorrecto con explicación del problema
- Código ✅ correcto con explicación del por qué
- Tabla de señales de violación

## Compatibilidad

Java 17+ · Java 21+ para hilos virtuales · framework-agnóstico · Maven / Gradle · cualquier IDE o entorno de texto plano

## Tipos de proyecto soportados

La skill está diseñada para ser agnóstica al tipo de proyecto. Las reglas aplican en:

- Herramientas de consola y utilidades de línea de comandos
- Aplicaciones de escritorio y visuales (Swing, JavaFX)
- Desarrollo web y backend (con o sin framework)
- Procesamiento de datos e infraestructura (ETL, batch, pipelines)
- Librerías y SDKs reutilizables
- Desarrollo móvil (Android con SDK Java)

Las reglas de diseño escalan según el tamaño del proyecto: un ejercicio de consola de 3 clases no recibe el mismo tratamiento que un sistema de 50 clases. Ver `SKILL.md` para la tabla de escala.

## Cómo funciona

El agente lee `SKILL.md` para decidir si la skill es relevante (basado en la descripción y el contexto actual). Si detecta código Java, carga las reglas pertinentes desde `rule/` y las aplica automáticamente sin que el usuario tenga que pedirlo.

```
java-best-practices/
├── SKILL.md          ← orquestador: cuándo activar y qué reglas aplicar
├── AGENTS.md         ← documento compilado con todas las reglas para agentes sin acceso a archivos
├── README.md         ← este archivo
└── rule/
    └── *.md          ← reglas individuales con ejemplos de código
```

## Reglas nuevas en esta versión

| Regla | Descripción |
|---|---|
| `java-functional-design` | Uso correcto de `java.util.function`: `Consumer`, `Supplier`, `Predicate`, `Function`. Cuándo diferir con lazy evaluation y cuándo un método ordinario es más claro. |
| `java-concurrency` | Gestión de concurrencia con `ExecutorService`, `CompletableFuture`, sincronización y colecciones concurrentes. Incluye hilos virtuales de Java 21+ y cuándo usarlos frente a hilos de plataforma. |
