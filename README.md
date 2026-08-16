# java-best-practices

Agent skill para Java — mejores prácticas de diseño, SOLID, Clean Code y patrones del ecosistema Java, optimizadas para agentes de IA.

Funciona con Claude Code, Cursor, Cline, Copilot y cualquier agente compatible con el formato [agent-skills](https://vercel.com/docs/agent-resources/skills).

## Instalación

```bash
npx skills add org.axolotlj/java-best-practices
```

O instalar manualmente: descarga `java-best-practices.zip` y descomprímelo en el directorio de skills de tu agente.

## Qué incluye

37 reglas organizadas por categoría:

| Categoría | Reglas |
|---|---|
| **Clean Code / Design** | `design-clean-code`, `design-single-responsibility`, `design-early-return`, `design-dry`, `design-kiss`, `design-yagni`, `design-composition-over-inheritance`, `design-law-of-demeter`, `design-error-handling` |
| **SOLID** | `solid-ocp`, `solid-dip`, `solid-isp`, `solid-lsp` |
| **Java** | `java-build-tools`, `java-code-language`, `java-collections`, `java-comments`, `java-concurrency`, `java-datetime`, `java-dto-records`, `java-exceptions`, `java-functional-design`, `java-generics`, `java-immutability`, `java-imports`, `java-logging`, `java-lombok`, `java-naming-conventions`, `java-object-methods`, `java-project-structure`, `java-resources`, `java-streams-and-lambdas`, `java-strings`, `java-ternary-operator`, `java-visibility`, `typing-no-var` |
| **Automatización (Maven)** | `java-static-analysis` — Checkstyle, PMD, SpotBugs, formatter-maven-plugin, impsort-maven-plugin |

Cada regla incluye:

- **Impacto** (`HIGH` / `CRITICAL` / `MEDIUM`)
- Código ❌ incorrecto con explicación del problema
- Código ✅ correcto con explicación del por qué
- Tabla de señales de violación

## Compatibilidad

Java 17+ (21+ para hilos virtuales) · framework-agnóstico · Maven / Gradle · cualquier IDE o entorno de texto plano

## Cómo funciona

El agente lee `SKILL.md` para decidir si la skill es relevante (basado en la descripción y el contexto actual). Si detecta código Java, carga las reglas pertinentes desde `rule/` y las aplica automáticamente sin que el usuario tenga que pedirlo.

```
java-best-practices/
├── SKILL.md          ← orquestador: cuándo activar y qué reglas aplicar
├── rule/
│   └── *.md           ← reglas individuales con ejemplos de código
└── config/
    └── *.xml           ← Checkstyle, PMD, SpotBugs, formatter y snippet de pom.xml
                            listos para copiar a un proyecto real (ver java-static-analysis.md)
```
