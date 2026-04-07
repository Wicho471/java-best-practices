---
title: java-lombok
impact: HIGH
tags: lombok, boilerplate, builder, getter, setter, constructores, java
---

## Lombok elimina boilerplate — úsalo con criterio, no por defecto

Lombok genera código en tiempo de compilación mediante anotaciones. El objetivo es eliminar código mecánico repetitivo, no ocultar lógica de negocio. Cada anotación que uses debe tener una razón explícita.

---

## Anotaciones permitidas y cuándo usarlas

### `@Getter` / `@Setter` — acceso a campos

Aplica a nivel de clase para generar todos los accessors, o a nivel de campo para control fino.

```java
// ✅ A nivel de clase — todos los campos necesitan getter
@Getter
public class Product {
    private final Long id;
    private final String name;
    private final BigDecimal price;
}

// ✅ A nivel de campo — solo algunos campos son mutables
@Getter
public class Order {
    private final Long id;

    @Getter
    @Setter                         // solo este campo es mutable
    private OrderStatus status;
}
```

> No agregues `@Setter` en clases que deben ser inmutables. Si todos los campos son `final`, `@Setter` no tiene sentido.

---

### `@Builder` — construcción con parámetros opcionales

Usa `@Builder` cuando la clase tiene varios campos opcionales y un constructor con todos los parámetros sería confuso o frágil.

```java
// ✅ @Builder justificado — muchos campos opcionales
@Getter
@Builder
public class NotificationConfig {
    private final String recipientEmail;
    private final String recipientPhone;
    private final boolean sendEmail;
    private final boolean sendSms;
    private final int retryAttempts;
    private final Duration retryDelay;
}

// Uso — legible, sin depender del orden de parámetros
NotificationConfig config = NotificationConfig.builder()
    .recipientEmail("user@example.com")
    .sendEmail(true)
    .retryAttempts(3)
    .retryDelay(Duration.ofSeconds(30))
    .build();
```

```java
// ❌ @Builder innecesario — 2 campos, constructor es más claro
@Builder
public class Coordinates {
    private final double lat;
    private final double lng;
}

// ✅ Constructor directo cuando los parámetros son pocos y obvios
public record Coordinates(double lat, double lng) {}
```

#### `@Builder.Default` — valores por defecto en builders

```java
@Getter
@Builder
public class PaginationRequest {

    @Builder.Default
    private final int page = 0;

    @Builder.Default
    private final int size = 20;

    @Builder.Default
    private final String sortBy = "createdAt";
}
```

#### `toBuilder()` — copiar y modificar una instancia inmutable

```java
@Getter
@Builder(toBuilder = true)
public class OrderConfig {
    private final int maxRetries;
    private final Duration timeout;
    private final boolean notifyOnFailure;
}

// Copiar cambiando solo un campo — sin mutar el original
OrderConfig extended = baseConfig.toBuilder()
    .maxRetries(5)
    .build();
```

---

### `@RequiredArgsConstructor` — inyección por constructor

Genera un constructor con todos los campos `final`. Elimina el boilerplate del constructor de inyección, manteniendo la inyección por constructor como práctica — que es independiente de cualquier framework.

```java
// ✅ Inyección por constructor con Lombok — sin framework
@RequiredArgsConstructor
public class OrderProcessor {

    private final OrderRepository orderRepository;
    private final PaymentGateway paymentGateway;
    private final NotificationSender notificationSender;
}

// ❌ Equivalente manual — innecesario con Lombok
public class OrderProcessor {

    private final OrderRepository orderRepository;
    private final PaymentGateway paymentGateway;
    private final NotificationSender notificationSender;

    public OrderProcessor(OrderRepository orderRepository,
                          PaymentGateway paymentGateway,
                          NotificationSender notificationSender) {
        this.orderRepository = orderRepository;
        this.paymentGateway = paymentGateway;
        this.notificationSender = notificationSender;
    }
}
```

> `@RequiredArgsConstructor` solo incluye campos `final` y campos marcados con `@NonNull`. Los campos opcionales mutables quedan fuera.

---

### `@NoArgsConstructor` / `@AllArgsConstructor`

```java
// @NoArgsConstructor — requerido por frameworks de serialización (Jackson, etc.)
// y otros que instancian objetos vía reflexión
@Getter
@NoArgsConstructor
@AllArgsConstructor
public class UserSnapshot {
    private Long id;
    private String name;
    private String email;
}
```

> Cuando uses `@NoArgsConstructor` junto con `@AllArgsConstructor` en una clase con campos `final`, necesitas `@AllArgsConstructor` para que Lombok pueda construir instancias válidas — `@NoArgsConstructor` solo no puede inicializar campos `final`.

---

### `@ToString` — representación legible

```java
@Getter
@ToString
public class ApiError {
    private final int status;
    private final String message;
    private final Instant timestamp;
}

// Excluir campos sensibles del toString
@Getter
@ToString
public class UserCredentials {
    private final String username;

    @ToString.Exclude          // nunca imprimir contraseñas ni tokens
    private final String passwordHash;

    @ToString.Exclude
    private final String apiKey;
}
```

---

### `@EqualsAndHashCode` — igualdad y hash

```java
// Incluir solo los campos que definen identidad, no todos
@Getter
@EqualsAndHashCode(onlyExplicitlyIncluded = true)
public class Product {

    @EqualsAndHashCode.Include
    private final String sku;          // identidad basada en SKU

    private final String name;
    private final BigDecimal price;    // estos no participan en equals/hashCode
}
```

> En objetos de dominio con identidad basada en un identificador de negocio (como un `sku` o `taxId`), usa `onlyExplicitlyIncluded = true` y marca solo ese campo con `@EqualsAndHashCode.Include`. Así `equals`/`hashCode` son estables incluso si otros campos cambian.

---

### `@Slf4j` — logger declarativo (ver `rule/java-logging.md`)

```java
// ✅ Logger inyectado por Lombok — sin boilerplate de declaración
@Slf4j
@RequiredArgsConstructor
public class OrderProcessor {

    private final OrderRepository orderRepository;

    public Order findById(Long id) {
        log.info("Buscando pedido con id={}", id);
        return orderRepository.findById(id)
            .orElseThrow(() -> new OrderNotFoundException(id));
    }
}
```

---

## Anotaciones a evitar

| Anotación | Razón |
|---|---|
| `@Data` | Genera `@Getter` + `@Setter` + `@ToString` + `@EqualsAndHashCode` + `@RequiredArgsConstructor` todo junto — demasiado implícito, propenso a errores en objetos de dominio y clases con identidad basada en clave de negocio |
| `@Value` | Equivalente inmutable de `@Data` — tiene los mismos problemas de opacidad |
| `@SneakyThrows` | Oculta checked exceptions convirtiéndolas en unchecked sin declararlas — rompe el contrato del método y engaña al compilador |
| `@Cleanup` | Sustituible con `try-with-resources`, que es estándar Java y más legible |
| `@Delegate` | Introduce delegación implícita difícil de seguir; preferir composición explícita |

---

## Señales de violación

| Señal | Descripción |
|---|---|
| `@Data` en una clase de dominio o entidad | Reemplazar con anotaciones específicas (`@Getter`, `@Builder`, etc.) |
| `@AllArgsConstructor` en un servicio con dependencias | Reemplazar con `@RequiredArgsConstructor` y campos `final` |
| `@Builder` en una clase de 2 campos | Usar constructor o `record` directo |
| `@Setter` en campos que deberían ser inmutables | Remover y hacer el campo `final` |
| `@SneakyThrows` en cualquier contexto | Manejar o declarar la excepción explícitamente |
| `@ToString` sin `@ToString.Exclude` en campos sensibles | Excluir contraseñas, tokens, PII |
