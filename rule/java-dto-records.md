---
title: java-dto-records
impact: HIGH
tags: dto, record, jakarta, validation, inmutabilidad, java
---

## Usa `record` para DTOs inmutables; clases solo si necesitas mutabilidad

Un DTO (Data Transfer Object) transporta datos entre capas sin lógica de negocio. En Java 16+, `record` es la herramienta natural para esto: genera automáticamente constructor canónico, `equals`, `hashCode`, `toString` y accessors, todo de forma inmutable.

---

## `record` como DTO de entrada y salida

```java
// ✅ DTO de entrada — inmutable, sin boilerplate
public record CreateOrderRequest(
    Long customerId,
    List<Long> productIds,
    String deliveryAddress
) {}

// ✅ DTO de salida
public record OrderResponse(
    Long id,
    String status,
    BigDecimal total,
    LocalDateTime createdAt
) {}
```

```java
// ❌ Clase con getters/setters para algo que no necesita mutabilidad
public class CreateOrderRequest {
    private Long customerId;
    private List<Long> productIds;
    private String deliveryAddress;

    // constructor, getters, setters, equals, hashCode, toString...
}
```

---

## Cuándo usar clase en lugar de `record`

| Situación | Usar |
|---|---|
| DTO sin lógica, inmutable | `record` |
| DTO que necesita herencia de otra clase | clase |
| DTO que necesita campos opcionales con builder complejo | clase + Lombok `@Builder` |
| Objeto que requiere constructor vacío (frameworks de reflexión) | clase |
| DTO con lógica de transformación interna | clase |

---

## Validación con Jakarta Validation

Agrega restricciones directamente en los campos del `record` o de la clase. La validación puede ejecutarse con el `Validator` de la API estándar, o activarse automáticamente mediante integración con el framework que uses (Spring, Quarkus, Micronaut, etc.).

### Anotaciones más comunes

| Anotación | Aplica a | Descripción |
|---|---|---|
| `@NotNull` | cualquier tipo | el campo no puede ser `null` |
| `@NotBlank` | `String` | no nulo, no vacío, no solo espacios |
| `@NotEmpty` | `String`, colecciones | no nulo y no vacío |
| `@Size(min, max)` | `String`, colecciones | longitud dentro del rango |
| `@Min(value)` / `@Max(value)` | numéricos | valor mínimo / máximo |
| `@Email` | `String` | formato de email válido |
| `@Pattern(regexp)` | `String` | coincide con expresión regular |
| `@Positive` / `@PositiveOrZero` | numéricos | mayor a cero / mayor o igual a cero |
| `@Past` / `@Future` | fechas | fecha en el pasado / futuro |
| `@Valid` | objetos anidados | propaga validación al objeto interno |

### `record` con validaciones

```java
public record CreateOrderRequest(

    @NotNull(message = "El cliente es obligatorio")
    Long customerId,

    @NotEmpty(message = "Debe incluir al menos un producto")
    @Size(max = 50, message = "No se pueden incluir más de 50 productos por pedido")
    List<@NotNull Long> productIds,

    @NotBlank(message = "La dirección de entrega es obligatoria")
    @Size(max = 255)
    String deliveryAddress,

    @Valid                                // propaga validación al objeto anidado
    @NotNull
    PaymentInfoRequest paymentInfo

) {}
```

### Clase con validaciones (cuando `record` no aplica)

```java
@Builder
public class CreateUserRequest {

    @NotBlank(message = "El nombre es obligatorio")
    @Size(min = 2, max = 100)
    private final String name;

    @NotBlank
    @Email(message = "Formato de email inválido")
    private final String email;

    @NotNull
    @Min(value = 18, message = "El usuario debe ser mayor de edad")
    private final Integer age;

    @Pattern(regexp = "^\\+?[1-9]\\d{7,14}$", message = "Formato de teléfono inválido")
    private final String phone;    // opcional — sin @NotNull
}
```

### Activar validación — API estándar (sin framework)

```java
// Validación manual con la API estándar de Jakarta Validation
ValidatorFactory factory = Validation.buildDefaultValidatorFactory();
Validator validator = factory.getValidator();

CreateOrderRequest request = new CreateOrderRequest(null, List.of(), "");
Set<ConstraintViolation<CreateOrderRequest>> violations = validator.validate(request);

if (!violations.isEmpty()) {
    violations.forEach(v ->
        System.err.println(v.getPropertyPath() + ": " + v.getMessage())
    );
    throw new IllegalArgumentException("Solicitud inválida: " + violations.size() + " violaciones");
}
```

> Si usas un framework que integra Jakarta Validation (Spring, Quarkus, Micronaut), la validación se activa automáticamente en los puntos de entrada anotados con `@Valid`. La definición de las restricciones en el DTO es idéntica en ambos casos — solo cambia el mecanismo de disparo.

---

## Grupos de validación — distintas reglas para crear vs. actualizar

```java
public interface OnCreate {}
public interface OnUpdate {}

public record UserRequest(

    @Null(groups = OnCreate.class, message = "El id debe ser nulo al crear")
    @NotNull(groups = OnUpdate.class, message = "El id es obligatorio al actualizar")
    Long id,

    @NotBlank(groups = {OnCreate.class, OnUpdate.class})
    String name

) {}

// Activar el grupo correcto al validar
Validator validator = Validation.buildDefaultValidatorFactory().getValidator();

Set<ConstraintViolation<UserRequest>> createViolations =
    validator.validate(request, OnCreate.class);

Set<ConstraintViolation<UserRequest>> updateViolations =
    validator.validate(request, OnUpdate.class);
```

---

## Validación personalizada

Cuando las anotaciones estándar no son suficientes, crea una restricción propia.

```java
// 1. Definir la anotación
@Target({ElementType.FIELD, ElementType.PARAMETER})
@Retention(RetentionPolicy.RUNTIME)
@Constraint(validatedBy = CurrencyCodeValidator.class)
public @interface ValidCurrencyCode {
    String message() default "Código de moneda inválido (ej: MXN, USD, EUR)";
    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
}

// 2. Implementar la lógica
public class CurrencyCodeValidator implements ConstraintValidator<ValidCurrencyCode, String> {

    private static final Set<String> VALID_CODES = Set.of("MXN", "USD", "EUR", "GBP");

    @Override
    public boolean isValid(String value, ConstraintValidatorContext context) {
        return value != null && VALID_CODES.contains(value.toUpperCase());
    }
}

// 3. Usar en el record o clase
public record PaymentRequest(
    @NotNull BigDecimal amount,
    @NotBlank @ValidCurrencyCode String currency
) {}
```

---

## Señales de violación

| Señal | Descripción |
|---|---|
| Clase DTO con solo campos, getters/setters y sin lógica | Reemplazar con `record` |
| DTO sin anotaciones de restricción en campos con invariantes conocidas | Agregar anotaciones Jakarta |
| Validación manual con `if (x == null)` dispersa en métodos | Centralizar en el DTO con anotaciones |
| `record` en contextos que requieren constructor vacío (reflexión de framework) | Usar clase |
