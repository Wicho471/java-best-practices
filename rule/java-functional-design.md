---
title: java-functional-design
impact: MEDIUM
tags: funcional, java.util.function, lazy-evaluation, consumer, supplier, predicate, function, legibilidad
---

## `java.util.function` existe para diferir y componer comportamiento, no para reemplazar métodos

Las interfaces funcionales de `java.util.function` —`Consumer`, `Supplier`, `Predicate`, `Function`, `BiFunction` y sus variantes— permiten dos cosas fundamentales: **diferir la ejecución** (lazy evaluation) y **pasar comportamiento como parámetro**. Su uso correcto emerge de una necesidad real: ejecutar algo más tarde, en otro lugar, o solo si hace falta. Usarlas sin esa necesidad complica el código sin aportar nada.

La pregunta correcta antes de introducir una interfaz funcional: **¿necesito diferir esta lógica, pasarla como argumento o componerla con otra?** Si la respuesta es no, un método ordinario es más claro.

---

## `Supplier<T>` — diferir la creación o el cálculo costoso

`Supplier<T>` representa una fuente de valor que aún no se ha evaluado. Su razón de existir es la **evaluación perezosa**: no calcular algo hasta que sea necesario, o no calcularlo si al final no va a usarse.

### Incorrecto — calcular el valor antes de saber si se necesita

```java
// ❌ El mensaje de error se construye siempre, aunque la condición no se cumpla
public void validate(User user) {
    String errorMessage = buildDetailedErrorReport(user); // costoso
    if (!user.isActive()) {
        throw new IllegalStateException(errorMessage);
    }
}
```

### Correcto — diferir la construcción del valor hasta que sea necesario

```java
// ✅ El mensaje solo se construye si la validación falla
public void validate(User user) {
    if (!user.isActive()) {
        throw new IllegalStateException(buildDetailedErrorReport(user));
    }
}

// ✅ Cuando el llamador controla el contexto de construcción
public void validate(User user, Supplier<String> errorMessageSupplier) {
    if (!user.isActive()) {
        throw new IllegalStateException(errorMessageSupplier.get());
    }
}
```

`Supplier` en parámetros es útil en métodos de utilidad o librerías que no conocen de antemano cómo construir el valor. En código de dominio propio, diferir con un método privado directo suele ser más claro.

### Señales de uso correcto de `Supplier`

| Situación | ¿Usar `Supplier`? |
|---|---|
| Valor costoso que puede no usarse nunca | ✅ Sí |
| Inicialización diferida de un campo | ✅ Sí, con `Supplier` o referencia a método |
| Valor que siempre se necesita y es barato de calcular | ❌ No — calcular directamente |
| Sustituir un método privado sin pasar el método como parámetro | ❌ No — el método privado es más claro |

---

## `Consumer<T>` — ejecutar un efecto sobre un valor

`Consumer<T>` representa una acción que recibe un valor y produce un efecto secundario sin retornar nada. Es el tipo funcional adecuado cuando el llamador quiere decidir **qué hacer** con cada elemento, no qué transformar.

### Incorrecto — `Consumer` que esconde decisiones de control de flujo

```java
// ❌ El consumer recibe responsabilidad de negocio que no le corresponde
public void processOrders(List<Order> orders, Consumer<Order> handler) {
    orders.forEach(order -> {
        if (order.isValid()) handler.accept(order);
        else log.warn("Skipping invalid order: {}", order.getId());
    });
}

// El llamador pasa un consumer que además valida — roles mezclados
processOrders(orders, order -> {
    order.markAsProcessed();
    repository.save(order);
    emailService.notify(order.getCustomer());
});
```

### Correcto — `Consumer` para un único efecto bien delimitado

```java
// ✅ El consumer hace exactamente una cosa
public void processEachOrder(List<Order> validOrders, Consumer<Order> onProcess) {
    validOrders.forEach(onProcess);
}

// El llamador decide el efecto; la validación ocurre antes, en otro lugar
List<Order> validOrders = orders.stream().filter(Order::isValid).toList();
processEachOrder(validOrders, order -> repository.save(order));
```

`Consumer` no está pensado para contener lógica de negocio, validaciones ni decisiones de flujo. Cuando el cuerpo del consumer supera dos líneas o contiene `if`, extraer a un método privado con nombre descriptivo y pasar la referencia al método.

```java
// ❌ Lambda larga que oculta la intención
orders.forEach(order -> {
    order.setStatus(Status.PROCESSED);
    order.setUpdatedAt(Instant.now());
    repository.save(order);
    auditLog.record(order.getId(), "processed");
});

// ✅ Referencia a método con nombre que describe el efecto
orders.forEach(this::markAndPersistOrder);

private void markAndPersistOrder(Order order) {
    order.setStatus(Status.PROCESSED);
    order.setUpdatedAt(Instant.now());
    repository.save(order);
    auditLog.record(order.getId(), "processed");
}
```

---

## `Predicate<T>` — encapsular una condición reutilizable o componible

`Predicate<T>` es adecuado cuando una condición va a **reutilizarse en varios lugares**, **componerse con otras condiciones** (`and`, `or`, `negate`), o **pasarse como parámetro** a un método genérico de filtrado.

### Incorrecto — `Predicate` para una condición de un solo uso

```java
// ❌ Sobre-ingeniería: el Predicate no se reutiliza ni compone
Predicate<User> isActive = user -> user.getStatus() == UserStatus.ACTIVE;
List<User> active = users.stream().filter(isActive).toList();

// Más claro sin el Predicate intermedio
List<User> active = users.stream()
    .filter(user -> user.getStatus() == UserStatus.ACTIVE)
    .toList();

// O mejor aún, con referencia a método si la clase User tiene el método
List<User> active = users.stream().filter(User::isActive).toList();
```

### Correcto — `Predicate` para condiciones reutilizables o compuestas

```java
// ✅ Los predicados se combinan para construir filtros más específicos
public final class UserPredicates {

    private UserPredicates() {}

    public static Predicate<User> isActive() {
        return user -> user.getStatus() == UserStatus.ACTIVE;
    }

    public static Predicate<User> hasVerifiedEmail() {
        return user -> user.getEmail() != null && user.isEmailVerified();
    }

    public static Predicate<User> hasRole(Role role) {
        return user -> user.getRoles().contains(role);
    }
}

// El llamador combina según necesidad
List<User> eligibleAdmins = users.stream()
    .filter(isActive().and(hasVerifiedEmail()).and(hasRole(Role.ADMIN)))
    .toList();
```

---

## `Function<T, R>` y `BiFunction<T, U, R>` — transformar valores

`Function<T, R>` describe una transformación pura: dado un valor, producir otro. Es adecuado cuando la transformación **varía según el contexto** y el llamador necesita pasarla como argumento.

### Incorrecto — `Function` donde un método ordinario es más claro

```java
// ❌ Complejidad innecesaria: la función no varía, siempre es la misma
Function<User, String> toDisplayName = user ->
    user.getFirstName() + " " + user.getLastName();

List<String> names = users.stream().map(toDisplayName).toList();

// Más simple y más claro
List<String> names = users.stream().map(User::toDisplayName).toList();
```

### Correcto — `Function` cuando el comportamiento de transformación es intercambiable

```java
// ✅ El llamador decide la estrategia de serialización
public <R> List<R> exportUsers(List<User> users, Function<User, R> serializer) {
    return users.stream().map(serializer).toList();
}

// Distintas llamadas usan distintas transformaciones
List<UserDto> dtos = exportUsers(users, UserDto::from);
List<String> csvRows = exportUsers(users, CsvFormatter::format);
List<JsonNode> json = exportUsers(users, JsonSerializer::toNode);
```

### Composición de funciones

`Function` permite componer transformaciones con `andThen` y `compose`. Solo usar cuando la composición clarifica el flujo; si el resultado es menos legible que un método privado encadenado, elegir el método privado.

```java
// ✅ Composición cuando los pasos son intercambiables o configurables externamente
Function<String, String> normalize = String::trim;
Function<String, String> toUpperCase = String::toUpperCase;
Function<String, String> normalizeAndUpperCase = normalize.andThen(toUpperCase);

// ❌ Composición cuando un método privado con nombre sería más claro
Function<Order, Invoice> pipeline = enrichOrder.andThen(calculateTax).andThen(generateInvoice);
// → Preferir un método privado: Invoice buildInvoice(Order order) { ... }
```

---

## Lazy evaluation — principios generales

La evaluación perezosa consiste en no ejecutar código hasta que su resultado sea necesario. `java.util.function` la habilita, pero no es la única herramienta.

### Cuándo la evaluación perezosa es valiosa

| Situación | Técnica recomendada |
|---|---|
| Cálculo costoso que puede no usarse | `Supplier<T>` o método diferido |
| Colección grande donde solo se necesitan algunos elementos | `Stream` con operaciones intermedias perezosas |
| Inicialización costosa de campo no siempre accedido | Inicialización perezosa con `Supplier` o campo nulo + inicialización en getter |
| Log con interpolación costosa | `log.debug(() -> "Estado: " + buildExpensiveState())` |

### Streams y evaluación perezosa

Las operaciones intermedias de un stream (`filter`, `map`, `flatMap`) son perezosas: no se ejecutan hasta que una operación terminal (`collect`, `findFirst`, `count`) lo solicita. Esto es evaluación perezosa integrada en la plataforma.

```java
// ✅ Solo se procesan los primeros 10 elementos que pasan el filtro
// No se filtra ni transforma la colección completa
List<Invoice> sample = allInvoices.stream()
    .filter(Invoice::isPending)
    .map(invoiceService::enrich)  // costoso — solo se llama para los que pasen el filtro
    .limit(10)
    .toList();
```

---

## Cuándo no usar interfaces funcionales de `java.util.function`

| Situación | Por qué no usarlas |
|---|---|
| La lógica no varía entre llamadas | Un método privado expresa mejor la intención |
| El cuerpo supera 2–3 líneas | Extraer a método con nombre; la lambda pierde claridad |
| Hay efectos secundarios complejos | Un método con nombre documenta mejor el efecto |
| Se encadenan más de 2–3 funciones | La composición se vuelve difícil de depurar |
| Se necesita lanzar checked exceptions | Las interfaces funcionales no las declaran; el casting es ruido |

### El caso de las checked exceptions

Las interfaces de `java.util.function` no declaran checked exceptions. Forzarlas produce castings feos o interfaces funcionales propias que pocas veces valen la pena.

```java
// ❌ Feo — checked exception envuelta en unchecked solo para satisfacer la firma
Function<Path, String> readFile = path -> {
    try {
        return Files.readString(path);
    } catch (IOException e) {
        throw new UncheckedIOException(e);
    }
};

// ✅ Método privado con la firma correcta
private String readFile(Path path) throws IOException {
    return Files.readString(path);
}
```

---

## Señales de violación

| Señal | Descripción |
|---|---|
| `Consumer` con más de 2–3 líneas de cuerpo | Extraer a método privado y pasar referencia |
| `Supplier` para un valor siempre necesario y barato | Calcular directamente; no hay nada que diferir |
| `Predicate` de un solo uso sin composición | Usar lambda inline o referencia a método |
| `Function` que nunca varía entre llamadas | Reemplazar por método privado |
| Composición de más de 3 funciones con `andThen`/`compose` | Extraer a método privado con nombre descriptivo |
| Checked exception envuelta en `RuntimeException` dentro de una lambda | Usar método privado con la firma correcta |
| `BiFunction` con lógica de negocio extensa | Extraer a clase de dominio con método propio |
