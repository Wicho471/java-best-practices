---
title: java-strings
impact: HIGH
tags: strings, stringbuilder, rendimiento, enum, stringly-typed, concatenacion, texto
---

## Los `String` son inmutables — cada concatenación crea un objeto nuevo

En Java, `String` es inmutable por diseño. Cada operación que "modifica" un `String` crea un nuevo objeto en el heap. Esto tiene implicaciones de rendimiento cuando la concatenación ocurre dentro de un bucle.

---

## `StringBuilder` en bucles — de O(n²) a O(n)

El operador `+` entre `String` es azúcar sintáctico que el compilador traduce a `StringBuilder` en expresiones simples de una línea. Pero dentro de un bucle, el compilador crea un `StringBuilder` **nuevo en cada iteración**, lo que degrada el rendimiento de forma cuadrática.

### Por qué `+` en bucle es O(n²)

Supongamos que concatenamos `n` strings de longitud `k` con `+` en un bucle. En cada iteración, Java:
1. Crea un nuevo `StringBuilder`
2. Copia el string acumulado (que crece en cada paso)
3. Agrega el nuevo fragmento
4. Convierte a `String`

En la iteración `i`, copia `i × k` caracteres. El total de copias es `k × (1 + 2 + ... + n) = k × n(n+1)/2` → **O(n²)**.

### Incorrecto — concatenación con `+` dentro del bucle

```java
/**
 * Construye un reporte de ventas concatenando cada línea.
 * ❌ Crea un String nuevo en cada iteración — O(n²) en tiempo y memoria.
 */
public String buildSalesReport(List<Sale> sales) {
    String report = "";
    for (Sale sale : sales) {
        report += sale.getDate() + " - " + sale.getProduct() + ": $" + sale.getAmount() + "\n";
    }
    return report;
}
```

Con 1 000 ventas, este método crea y descarta ~1 000 objetos `String` intermedios. Con 10 000, la diferencia de tiempo es perceptible.

### Correcto — `StringBuilder` reutilizado en todo el bucle

```java
/**
 * Construye un reporte de ventas acumulando cada línea en un StringBuilder.
 * ✅ Un solo objeto de buffer — O(n) en tiempo y memoria.
 *
 * @param sales lista de ventas a reportar
 * @return texto del reporte
 */
public String buildSalesReport(List<Sale> sales) {
    StringBuilder report = new StringBuilder(sales.size() * 60); // capacidad inicial estimada
    for (Sale sale : sales) {
        report.append(sale.getDate())
              .append(" - ")
              .append(sale.getProduct())
              .append(": $")
              .append(sale.getAmount())
              .append('\n');   // char literal, no String — evita un objeto extra
    }
    return report.toString();
}
```

> Inicializar `StringBuilder` con una capacidad estimada (`new StringBuilder(n * avgLineLength)`) evita las expansiones internas del buffer cuando el contenido crece más de lo esperado.

### Cuándo `+` sí es correcto

```java
// ✅ Una sola expresión — el compilador optimiza esto a StringBuilder automáticamente
String message = "Hola, " + user.getName() + ". Tu saldo es: " + account.getBalance();

// ✅ En mensajes de log o excepción — una línea, no un bucle
throw new OrderNotFoundException("Orden no encontrada con id: " + orderId);

// ✅ En Javadoc y strings de configuración estáticos — se evalúan en tiempo de compilación
private static final String PREFIX = "ORDER_" + "2024_";
```

### Alternativa moderna: `String.join` y `Collectors.joining`

```java
// ✅ Para unir una colección de strings con separador
List<String> names = List.of("Ana", "Luis", "Mía");
String result = String.join(", ", names);   // "Ana, Luis, Mía"

// ✅ Con streams — más expresivo cuando hay transformación previa
String emails = users.stream()
    .map(User::getEmail)
    .collect(Collectors.joining(", "));

// ✅ Con prefijo y sufijo
String json = users.stream()
    .map(User::getName)
    .collect(Collectors.joining(", ", "[", "]"));  // "[Ana, Luis, Mía]"
```

---

## Evitar "Stringly Typed Code" — usar `enum` para estados y tipos

*Stringly Typed* es el antipatrón de representar estados, roles, tipos o categorías de dominio con `String`. Los strings no tienen restricción de valores: aceptan cualquier texto, incluyendo errores tipográficos, valores inválidos y `null`.

### Incorrecto — estado como `String`

```java
public class Order {

    private String status;   // ❌ ¿Qué valores son válidos? "active"? "ACTIVE"? "Active"?

    public void updateStatus(String newStatus) {
        this.status = newStatus;    // Acepta "CANCELADO", "cancelado", "cancelled", "typo"
    }

    public boolean isShipped() {
        return status.equals("SHIPPED");   // Una errata aquí nunca lanza excepción en compilación
    }
}

// En el código cliente — ¿cuál es correcto?
order.updateStatus("shipped");
order.updateStatus("SHIPPED");
order.updateStatus("Shipped");
```

### Correcto — `enum` para un conjunto finito y conocido de valores

```java
/**
 * Estados posibles de una orden a lo largo de su ciclo de vida.
 */
public enum OrderStatus {

    PENDING,
    CONFIRMED,
    SHIPPED,
    DELIVERED,
    CANCELLED;

    /**
     * Indica si la orden puede cancelarse en este estado.
     *
     * @return {@code true} si la orden es cancelable
     */
    public boolean isCancellable() {
        return this == PENDING || this == CONFIRMED;
    }
}

public class Order {

    private OrderStatus status = OrderStatus.PENDING;

    /**
     * Actualiza el estado de la orden.
     *
     * @param newStatus nuevo estado; no puede ser nulo
     */
    public void updateStatus(OrderStatus newStatus) {
        Objects.requireNonNull(newStatus, "El estado no puede ser nulo");
        this.status = newStatus;
    }

    /**
     * Indica si la orden ha sido enviada.
     */
    public boolean isShipped() {
        return status == OrderStatus.SHIPPED;   // == es correcto para enums
    }
}

// El compilador garantiza que solo valores válidos llegan aquí
order.updateStatus(OrderStatus.SHIPPED);
// order.updateStatus("shipped"); ← error de compilación
```

### Beneficios adicionales de `enum`

```java
// ✅ switch exhaustivo — el compilador avisa si falta un caso (Java 14+ con switch expression)
double discount = switch (customer.getTier()) {
    case REGULAR  -> 0.05;
    case PREMIUM  -> 0.15;
    case VIP      -> 0.30;
};

// ✅ Iteración sobre todos los valores posibles
for (OrderStatus status : OrderStatus.values()) {
    System.out.println(status.name());
}

// ✅ Serialización segura desde String (por ejemplo, desde JSON o BD)
OrderStatus status = OrderStatus.valueOf("SHIPPED");   // lanza IllegalArgumentException si no existe
```

---

## `String.format` vs. text blocks vs. concatenación

```java
// ❌ Concatenación — difícil de leer con muchos valores
String message = "Orden " + orderId + " del cliente " + customerName + " por $" + total;

// ✅ String.format — más legible para templates simples
String message = String.format("Orden %d del cliente %s por $%.2f", orderId, customerName, total);

// ✅ Text block (Java 15+) — para strings multilínea como JSON, SQL o HTML
String query = """
    SELECT id, name, email
    FROM users
    WHERE status = 'ACTIVE'
      AND created_at > ?
    ORDER BY created_at DESC
    """;

// ✅ formatted() — text block con interpolación (Java 15+)
String body = """
    Hola %s,
    Tu orden %d ha sido confirmada por un total de $%.2f.
    """.formatted(customerName, orderId, total);
```

---

## Comparación de Strings — `equalsIgnoreCase` y `isBlank`

```java
// ✅ Comparar sin importar mayúsculas (ej: valores de headers HTTP)
if (contentType.equalsIgnoreCase("application/json")) { ... }

// ✅ Verificar si un string está vacío o solo tiene espacios (Java 11+)
if (name == null || name.isBlank()) {
    throw new IllegalArgumentException("El nombre no puede estar vacío");
}

// ❌ isEmpty() no detecta strings con solo espacios
if (name.isEmpty()) { ... }   // "   ".isEmpty() es false — name.isBlank() es lo correcto

// ✅ strip() en lugar de trim() para Unicode (Java 11+)
String cleaned = input.strip();     // ✅ reconoce espacios Unicode
String old      = input.trim();     // ⚠️ solo reconoce ASCII whitespace
```

---

## Señales de violación

| Señal | Descripción |
|---|---|
| `String result = ""` seguido de `result +=` dentro de un `for` | Usar `StringBuilder` |
| Campo o parámetro `String` para estado, rol o categoría | Definir un `enum` con los valores válidos |
| `status.equals("ACTIVE")` con literal en el código | El literal debería ser un valor del `enum` |
| `string.isEmpty()` para validar que no esté en blanco | Usar `string.isBlank()` (Java 11+) |
| `string.trim()` para limpiar texto de usuario | Usar `string.strip()` (Java 11+) |
| SQL, JSON o HTML construido con concatenación multilínea | Usar text blocks (Java 15+) |
