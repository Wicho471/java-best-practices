---
title: java-naming-conventions
impact: HIGH
tags: nomenclatura, naming, camelcase, pascalcase, paquetes, clases, métodos, variables, constantes, convenciones, java
---

## Los nombres siguen las convenciones estándar de Java sin excepción

Las convenciones de nomenclatura de Java no son preferencias de estilo: son el contrato de legibilidad del ecosistema. Un identificador mal capitalizado rompe la expectativa del lector antes de que procese su significado. El compilador no las exige, pero cualquier equipo y cualquier herramienta de análisis estático sí lo hacen.

---

## Tabla de referencia rápida

| Elemento | Formato | Ejemplo |
|---|---|---|
| Paquete | `lowercase.separado.por.puntos` | `com.company.geometry.shapes` |
| Clase / Interface / Record | `PascalCase` | `AudioMixer`, `Drawable` |
| Enum (tipo) | `PascalCase` | `ConnectionState` |
| Valor de enum | `UPPER_SNAKE_CASE` | `PENDING`, `IN_PROGRESS` |
| Método | `camelCase` — verbo o verbo + sustantivo | `calculateArea()`, `readNextLine()` |
| Variable local / parámetro | `camelCase` — sustantivo o adjetivo + sustantivo | `elapsedTime`, `isVisible` |
| Campo de instancia | `camelCase` | `bufferSize`, `retryCount` |
| Constante (`static final`) | `UPPER_SNAKE_CASE` | `MAX_RETRIES`, `DEFAULT_TIMEOUT_MS` |
| Variable de tipo genérico | Una sola letra mayúscula | `T`, `E`, `K`, `V` |
| Anotación | `PascalCase` | `@Override`, `@FunctionalInterface` |

---

## Paquetes — todo en minúsculas, sin guiones ni mayúsculas

Los paquetes usan solo letras minúsculas y puntos. Nunca guiones, guiones bajos ni mayúsculas.

```java
// ❌ Incorrecto
package com.company.AudioEngine;
package com.company.audio_engine;
package com.company.audioEngine;

// ✅ Correcto
package com.company.audio.engine;
```

La estructura estándar sigue el dominio invertido más el módulo funcional:

```
com.company.modulename
│             └── geometry, physics, audio, rendering, storage...
└── com.acme, org.example, io.myapp...
```

---

## Clases, interfaces, records y enums — PascalCase, siempre

Cada palabra del nombre empieza con mayúscula. Sin guiones bajos, sin minúscula inicial.

```java
// ❌ Incorrecto
public class audioMixer { }
public class Audio_Mixer { }
public interface drawable { }
public record point2d() { }
public enum connection_state { }

// ✅ Correcto
public class AudioMixer { }
public interface Drawable { }
public record Point2D(double x, double y) { }
public enum ConnectionState { }
```

### Sufijos que indican rol — úsalos consistentemente

Los sufijos comunican la responsabilidad de la clase dentro del proyecto. Estos son los más comunes en cualquier tipo de proyecto Java:

| Sufijo | Cuándo usarlo | Ejemplo |
|---|---|---|
| `Reader` / `Writer` | Lee o escribe datos de una fuente | `CsvReader`, `BinaryWriter` |
| `Parser` | Transforma texto o bytes en objetos | `JsonParser`, `CommandParser` |
| `Formatter` | Convierte objetos a representación textual | `DateFormatter`, `TableFormatter` |
| `Converter` | Transforma un tipo en otro | `UnitConverter`, `ColorConverter` |
| `Validator` | Verifica que un valor cumple reglas | `InputValidator`, `RangeValidator` |
| `Builder` | Construye objetos complejos paso a paso | `QueryBuilder`, `ReportBuilder` |
| `Handler` | Responde a un evento o condición | `ErrorHandler`, `KeyboardHandler` |
| `Listener` | Observa y reacciona a cambios de estado | `WindowListener`, `ProgressListener` |
| `Util` / `Utils` | Métodos estáticos utilitarios sin estado | `MathUtils`, `StringUtils` |
| `Exception` | Excepción personalizada del dominio | `ParseException`, `OutOfBoundsException` |

---

## Métodos — camelCase, inician con verbo

El primer token es siempre un verbo que describe la acción. El nombre debe responder a la pregunta: *¿qué hace este método?*

```java
// ❌ Incorrecto — sin verbo, PascalCase o con guiones bajos
public double CircleArea() { }
public void render_frame() { }
public boolean visible() { }    // ambiguo: ¿verifica? ¿cambia visibilidad?

// ✅ Correcto
public double calculateCircleArea() { }
public void renderFrame() { }
public boolean isVisible() { }
```

### Prefijos de verbo por convención

| Prefijo | Uso |
|---|---|
| `get` | Devuelve el valor de un campo — `getWidth()` |
| `set` | Asigna un valor a un campo — `setVolume()` |
| `is` / `has` / `can` | Devuelve `boolean` — `isRunning()`, `hasNext()`, `canResize()` |
| `find` | Búsqueda que puede no encontrar resultado — `findById()` |
| `calculate` / `compute` | Deriva un valor a partir de otros — `calculateDistance()` |
| `build` / `create` | Construye y retorna un nuevo objeto — `buildQuery()` |
| `read` / `write` | Entrada y salida de datos — `readLine()`, `writeBytes()` |
| `parse` | Interpreta texto o bytes como objeto — `parseConfig()` |
| `validate` / `check` | Verifica una condición — `validateInput()` |
| `process` / `handle` | Ejecuta lógica sobre una entidad o evento — `processFrame()` |
| `render` / `draw` | Produce salida visual — `renderScene()`, `drawGrid()` |

---

## Variables locales y parámetros — camelCase, sustantivos descriptivos

Nunca una sola letra salvo contadores en bucles cortos. El nombre debe revelar la intención, no el tipo.

```java
// ❌ Incorrecto — nombres sin significado o con el tipo en el nombre
int x;
String strLabel;
List<Node> nodeList;    // el tipo ya dice que es una lista
double d;

// ✅ Correcto
int frameCount;
String windowTitle;
List<Node> visibleNodes;
double aspectRatio;
```

### Contadores en bucles — `i`, `j`, `k` son aceptables en bucles cortos

```java
// ✅ Aceptable — bucle corto sin semántica adicional en el índice
for (int i = 0; i < MAX_RETRIES; i++) { ... }

// ✅ Preferible cuando el índice tiene significado propio
for (int rowIndex = 0; rowIndex < totalRows; rowIndex++) { ... }
```

---

## Campos de instancia — camelCase, sin prefijos húngaros

No usar prefijos como `m`, `_`, `s_` ni el nombre del tipo como parte del identificador.

```java
// ❌ Incorrecto
private String mTitle;
private int _frameCount;
private List<Layer> layerList;

// ✅ Correcto
private String title;
private int frameCount;
private List<Layer> activeLayers;
```

---

## Constantes — UPPER_SNAKE_CASE para todo `static final`

```java
// ❌ Incorrecto
public static final int maxRetries = 3;
public static final double defaultSpeed = 1.5;

// ✅ Correcto
public static final int MAX_RETRIES = 3;
public static final double DEFAULT_SPEED = 1.5;
public static final Duration READ_TIMEOUT = Duration.ofSeconds(30);
```

---

## Valores de enum — UPPER_SNAKE_CASE

```java
// ❌ Incorrecto
public enum ConnectionState {
    connecting,
    connected,
    Disconnected,
    WAITING_for_retry
}

// ✅ Correcto
public enum ConnectionState {
    CONNECTING,
    CONNECTED,
    DISCONNECTED,
    WAITING_FOR_RETRY
}
```

---

## Singular vs. plural

| Elemento | Regla | Ejemplo |
|---|---|---|
| Clase que modela una entidad o concepto | Singular | `Node`, `AudioClip`, `Color` |
| Campo o variable que agrupa varios elementos | Plural | `activeNodes`, `loadedClips` |
| Clase con responsabilidad única sobre un concepto | Singular | `FileParser`, `ImageConverter` |
| Paquete que agrupa varias clases del mismo tipo | Plural | `parsers`, `listeners`, `filters` |
| Enum | Singular — representa un estado, no una lista | `ConnectionState`, `RenderMode` |
| Excepción | Singular — representa un evento puntual | `ParseException`, `ReadTimeoutException` |

```java
// ❌ Incorrecto
public class Nodes { }                    // clase de entidad en plural
List<AudioClip> clip = new ArrayList<>(); // colección en singular

// ✅ Correcto
public class Node { }
List<AudioClip> loadedClips = new ArrayList<>();
```

---

## Señales de violación

| Señal | Corrección |
|---|---|
| Clase con minúscula inicial (`audioMixer`) | Renombrar a `PascalCase`: `AudioMixer` |
| Método sin verbo inicial (`circleArea()`) | Agregar verbo: `calculateCircleArea()` |
| Constante en `camelCase` (`maxRetries`) | Renombrar a `UPPER_SNAKE_CASE`: `MAX_RETRIES` |
| Variable con prefijo húngaro (`mTitle`, `_count`) | Eliminar el prefijo |
| Paquete con mayúsculas o guiones (`com.Company.Audio`) | Pasar todo a minúsculas |
| Campo de colección en singular (`private List<Node> node`) | Renombrar al plural: `nodes` |
| Valor de enum en `camelCase` (`waitingForRetry`) | Renombrar a `WAITING_FOR_RETRY` |
