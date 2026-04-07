---
title: java-ternary-operator
impact: MEDIUM
tags: ternario, expresiones, legibilidad, reducción-de-código, inline, java
---

## El operador ternario reduce código cuando expresa una decisión simple en una línea

El operador ternario (`condition ? valueIfTrue : valueIfFalse`) es la forma más compacta de asignar un valor basado en una condición booleana. Su ventaja está en la densidad expresiva: elimina un bloque `if-else` de cuatro líneas cuando el único propósito de ese bloque es asignar o retornar un valor.

La pregunta correcta antes de usar un ternario: **¿expresa una decisión simple, o encadena lógica que merece su propio nombre?**

---

## Cuándo usar ternario vs. if-else

| Situación | Usar |
|---|---|
| Asignar uno de dos valores según una condición | Ternario — es su caso ideal |
| Retornar directamente uno de dos valores | Ternario en el `return` |
| Inicializar una variable con un valor condicional | Ternario en la declaración |
| Pasar un valor condicional como argumento | Ternario inline en la llamada |
| Lógica de múltiples ramas (`else if` encadenado) | `if-else` o tabla de decisión |
| Cuerpo de rama con más de una expresión | `if-else` — el ternario solo retorna un valor |
| Efectos secundarios (llamadas a métodos `void`) | `if-else` — el ternario no es para efectos |
| Condición o ramas difíciles de leer en una línea | `if-else` y extraer a método con nombre |

---

### Incorrect — if-else block for a simple assignment

```java
/**
 * Returns the label for a connection state.
 *
 * @param isConnected {@code true} if the connection is active
 * @return state label
 */
public String getStateLabel(boolean isConnected) {
    String label;
    if (isConnected) {
        label = "Online";
    } else {
        label = "Offline";
    }
    return label;
}
```

Four lines to make a binary decision that fits in a single expression. The variable `label` exists only to be assigned and immediately returned.

---

### Correct — ternary in the return eliminates the intermediate variable

```java
/**
 * Returns the label for a connection state.
 *
 * @param isConnected {@code true} if the connection is active
 * @return state label
 */
public String getStateLabel(boolean isConnected) {
    return isConnected ? "Online" : "Offline";
}
```

---

### Incorrect — if-else to initialize a variable

```java
/**
 * Calculates the render scale based on whether high-DPI mode is active.
 *
 * @param width       base width in pixels
 * @param isHighDpi   {@code true} if high-DPI mode is enabled
 * @return scaled width
 */
public int getScaledWidth(int width, boolean isHighDpi) {
    double scaleFactor;
    if (isHighDpi) {
        scaleFactor = 2.0;
    } else {
        scaleFactor = 1.0;
    }
    return (int) (width * scaleFactor);
}
```

The variable `scaleFactor` is declared, filled inside the block, and used exactly once. The `if-else` only serves to pick between two constants.

---

### Correct — ternary in the initialization

```java
/**
 * Calculates the render scale based on whether high-DPI mode is active.
 *
 * @param width       base width in pixels
 * @param isHighDpi   {@code true} if high-DPI mode is enabled
 * @return scaled width
 */
public int getScaledWidth(int width, boolean isHighDpi) {
    double scaleFactor = isHighDpi ? 2.0 : 1.0;
    return (int) (width * scaleFactor);
}
```

Declaration and initialization happen on the same line. The reader sees the value immediately next to the variable name.

---

### Incorrect — if-else to embed a conditional value inside a String

```java
/**
 * Builds a status message for a file processing result.
 *
 * @param totalFiles     total number of files expected
 * @param processedFiles number of files successfully processed
 * @return status message
 */
public String buildStatusMessage(int totalFiles, int processedFiles) {
    String status;
    if (processedFiles == totalFiles) {
        status = "COMPLETE";
    } else {
        status = "PARTIAL";
    }
    return "Processing [" + status + "] — " + processedFiles + "/" + totalFiles + " files";
}
```

---

### Correct — ternary inline as an argument inside the String

```java
/**
 * Builds a status message for a file processing result.
 *
 * @param totalFiles     total number of files expected
 * @param processedFiles number of files successfully processed
 * @return status message
 */
public String buildStatusMessage(int totalFiles, int processedFiles) {
    return "Processing [" + (processedFiles == totalFiles ? "COMPLETE" : "PARTIAL")
            + "] — " + processedFiles + "/" + totalFiles + " files";
}
```

The inline ternary eliminates the `status` variable that only existed to be concatenated.

---

### Ternary with Optional to avoid verbose null checks

Combined with `Optional`, the ternary eliminates repetitive null-check patterns:

```java
// ❌ Verbose — null check in a separate block
public String getDisplayName(Player player) {
    String name;
    if (player.getNickname() != null) {
        name = player.getNickname();
    } else {
        name = player.getUsername();
    }
    return name;
}

// ✅ Ternary — clear inline decision
public String getDisplayName(Player player) {
    return player.getNickname() != null ? player.getNickname() : player.getUsername();
}

// ✅ Alternative with Optional when the value comes from a nullable source
public String getDisplayName(Player player) {
    return Optional.ofNullable(player.getNickname())
                   .orElse(player.getUsername());
}
```

> **Rule**: use `Optional.orElse()` when the value is part of an existing Optional chain; use a ternary when you only need to choose between two expressions in a local context.

---

### Incorrect — nested ternaries that hide the logic

```java
// ❌ Three branches in nested ternaries — unreadable
public String classifyScore(int score) {
    return score >= 90 ? "Excellent" : score >= 70 ? "Pass" : score >= 50 ? "Marginal" : "Fail";
}
```

When there are more than two branches, nested ternaries break the reading flow. The second and third conditions are not visible left-to-right without extra cognitive effort.

---

### Correct — early return with guard clauses for multiple branches

```java
/**
 * Classifies a numeric score into a performance tier.
 *
 * @param score value between 0 and 100
 * @return performance tier label
 */
public String classifyScore(int score) {
    if (score >= 90) return "Excellent";
    if (score >= 70) return "Pass";
    if (score >= 50) return "Marginal";
    return "Fail";
}
```

Each condition reads independently. The reader does not need to track nested parentheses.

---

### Summary

| Pattern | Prefer |
|---|---|
| `if (c) x = a; else x = b;` | `x = c ? a : b;` |
| `if (c) return a; else return b;` | `return c ? a : b;` |
| Temporary variable used once inside a String | Inline ternary as argument |
| Null check followed by fallback assignment | Ternary or `Optional.orElse()` |
| More than two branches in the ternary | `if` with early return |
| Ternary branch calls a `void` method | `if-else` — ternary returns values, it does not execute actions |
