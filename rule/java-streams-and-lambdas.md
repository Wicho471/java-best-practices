---
title: java-streams-and-lambdas
impact: MEDIUM
tags: streams, lambdas, funcional, colecciones, legibilidad, java
---

## Los streams mejoran la legibilidad cuando el pipeline es declarativo

Los streams permiten expresar transformaciones de colecciones de forma declarativa: qué se quiere obtener, no cómo iterar para obtenerlo. Su valor está en la legibilidad del pipeline. Cuando el pipeline es complejo, forzado o tiene efectos secundarios, un bucle tradicional es más claro.

La pregunta correcta antes de usar un stream: **¿hace este código más fácil de leer o más difícil?**

---

## Cuándo usar streams vs. bucles

| Situación | Usar |
|---|---|
| Filtrar, transformar y recolectar | Stream — es su caso ideal |
| Calcular un agregado (suma, máximo, conteo) | Stream con operación terminal |
| Encontrar el primer elemento que cumple condición | Stream con `findFirst()` |
| Múltiples efectos secundarios por elemento | Bucle `for-each` |
| Lógica con `break` o `continue` | Bucle — no hay equivalente directo en streams |
| Modificar elementos durante la iteración | Bucle — los streams no deben mutar su fuente |
| Pipeline de un solo paso sin transformación | Bucle — un stream de una línea no aporta legibilidad |

---

### Incorrecto — stream con efecto secundario en `forEach`

```java
// ❌ forEach con lógica de negocio — difícil de razonar y testear
orders.stream()
    .forEach(order -> {
        order.setStatus("PROCESSED");
        repository.save(order);
        emailService.send(order.getCustomer(), "Tu orden fue procesada");
    });
```

### Correcto — forEach para efectos simples; bucle para lógica compleja

```java
// ✅ Si el forEach es un solo paso simple
orders.forEach(this::notifyCustomer);

// ✅ Bucle cuando hay múltiples efectos secundarios
for (Order order : orders) {
    order.markAsProcessed();
    repository.save(order);
    emailService.sendConfirmation(order);
}
```

---

## Extraer lambdas largas a métodos con referencia

Una lambda de más de dos líneas en el medio de un pipeline oculta la intención del flujo. Extraerla a un método privado con nombre descriptivo devuelve la claridad.

### Incorrecto — lambda larga que interrumpe el pipeline

```java
List<String> result = orders.stream()
    .filter(order -> {
        if (order.getStatus() == null) return false;
        if (order.getTotal() <= 0) return false;
        return order.getCustomer() != null && order.getCustomer().isActive();
    })
    .map(order -> order.getCustomer().getEmail().toLowerCase().trim())
    .collect(Collectors.toList());
```

### Correcto — lambdas cortas o referencias a métodos con nombre

```java
List<String> activeCustomerEmails = orders.stream()
    .filter(this::isEligibleForProcessing)
    .map(this::extractNormalizedEmail)
    .collect(Collectors.toList());

/**
 * Verifica que una orden esté lista para ser procesada.
 */
private boolean isEligibleForProcessing(Order order) {
    return order.getStatus() != null
        && order.getTotal() > 0
        && order.getCustomer() != null
        && order.getCustomer().isActive();
}

/**
 * Extrae el email del cliente de una orden, normalizado a minúsculas.
 */
private String extractNormalizedEmail(Order order) {
    return order.getCustomer().getEmail().toLowerCase().trim();
}
```

---

## Operaciones terminales correctas

### Incorrecto — `collect(Collectors.toList())` cuando hay alternativa más clara

```java
// Verbose — Java 16+
List<String> names = users.stream()
    .map(User::getName)
    .collect(Collectors.toList());
```

### Correcto — `.toList()` en Java 16+

```java
// ✅ Más conciso e inmutable
List<String> names = users.stream()
    .map(User::getName)
    .toList();
```

---

### Incorrecto — `collect` para un booleano de existencia

```java
// ❌ Crea una lista solo para preguntar si está vacía
boolean hasActiveUsers = users.stream()
    .filter(User::isActive)
    .collect(Collectors.toList())
    .isEmpty() == false;
```

### Correcto — operación terminal especializada

```java
// ✅
boolean hasActiveUsers = users.stream().anyMatch(User::isActive);
```

---

### Tabla de operaciones terminales por intención

| Intención | Operación correcta |
|---|---|
| ¿Existe alguno que cumpla? | `anyMatch(predicate)` |
| ¿Todos cumplen? | `allMatch(predicate)` |
| ¿Ninguno cumple? | `noneMatch(predicate)` |
| Primer elemento que cumple | `filter(...).findFirst()` → `Optional` |
| Contar cuántos cumplen | `filter(...).count()` |
| Sumar un campo numérico | `mapToDouble(...).sum()` |
| Promedio de un campo numérico | `mapToInt(...).average()` → `OptionalDouble` |
| Máximo o mínimo | `max(comparator)` / `min(comparator)` → `Optional` |
| Agrupar por un campo | `collect(Collectors.groupingBy(...))` |

---

## `Optional` en streams — no usar `get()` directo

`findFirst()` y `max()` retornan `Optional`. Llamar `.get()` sin verificar es tan peligroso como acceder a un nulo sin verificar.

### Incorrecto

```java
// ❌ NoSuchElementException si el stream está vacío
User topUser = users.stream()
    .max(Comparator.comparing(User::getScore))
    .get();
```

### Correcto

```java
// ✅ Con valor por defecto
User topUser = users.stream()
    .max(Comparator.comparing(User::getScore))
    .orElseThrow(() -> new IllegalStateException("No hay usuarios en el sistema"));

// ✅ O si la ausencia es un caso válido
Optional<User> topUser = users.stream()
    .max(Comparator.comparing(User::getScore));

topUser.ifPresent(user -> dashboard.highlight(user));
```

---

## Streams paralelos: no por defecto

`parallelStream()` no es siempre más rápido. El overhead de dividir y reunir el trabajo supera el beneficio para colecciones pequeñas o medianas. Solo tiene sentido para operaciones CPU-intensivas sobre colecciones grandes (miles de elementos).

```java
// ❌ parallelStream() por defecto en lógica de negocio común
List<String> emails = users.parallelStream()
    .map(User::getEmail)
    .toList();

// ✅ stream() secuencial para la mayoría de casos
List<String> emails = users.stream()
    .map(User::getEmail)
    .toList();

// ✅ parallelStream() solo cuando hay evidencia de que mejora el rendimiento
// y la operación no tiene efectos secundarios ni dependencias de orden
```

---

## Señales de violación

| Señal | Descripción |
|---|---|
| Lambda de más de 2 líneas en el pipeline | Extraer a método privado con nombre |
| `forEach` con múltiples efectos secundarios | Usar bucle `for-each` |
| `.collect(...).isEmpty()` para verificar existencia | Usar `anyMatch` o `noneMatch` |
| `.collect(Collectors.toList())` en Java 16+ | Usar `.toList()` |
| `findFirst().get()` sin manejo de ausencia | Usar `orElse`, `orElseGet` o `orElseThrow` |
| `parallelStream()` sin medición de rendimiento | Usar `stream()` por defecto |
| Stream de un solo `map` sin filtro ni agregación | Evaluar si un bucle es más claro |
