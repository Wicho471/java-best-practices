---
title: design-early-return
impact: HIGH
tags: diseño, early-return, guard-clause, fail-fast, legibilidad
---

## Falla rápido y retorna temprano

Estas dos ideas son la misma estrategia aplicada en distintos contextos:

- **Fail Fast**: si una condición es inválida, detén la ejecución de inmediato y de forma visible. No dejes que el error viaje silencioso hasta manifestarse como un `NullPointerException` o un resultado incorrecto cien líneas después.
- **Early Return**: aplica Fail Fast mediante cláusulas de guarda al inicio del método. Valida las precondiciones primero, retorna o lanza de inmediato si no se cumplen, y deja que el camino principal del método corra sin anidación.

Juntas eliminan la anidación defensiva y hacen que los errores sean detectables en el punto exacto donde ocurren.

---

### Incorrecto — anidación profunda en lugar de guardas

```java
/**
 * Calcula el descuento aplicable a un precio dado.
 *
 * @param price    precio base
 * @param customer cliente que realiza la compra
 * @return precio con descuento aplicado
 */
public double applyDiscount(double price, Customer customer) {
    if (price > 0) {
        if (customer != null) {
            if (customer.isActive()) {
                if (customer.getMembershipYears() >= 2) {
                    return price * 0.85;
                } else {
                    return price * 0.95;
                }
            } else {
                return price;
            }
        } else {
            return price;
        }
    } else {
        return 0;
    }
}
```

Cuatro niveles de anidación para lógica que puede leerse de forma plana. El camino feliz está enterrado en el centro.

---

### Correcto — guardas al inicio, camino principal sin anidación

```java
/**
 * Calcula el descuento aplicable a un precio dado.
 *
 * @param price    precio base; si es cero o negativo, retorna 0
 * @param customer cliente que realiza la compra; si es nulo o inactivo, no aplica descuento
 * @return precio con descuento aplicado
 */
public double applyDiscount(double price, Customer customer) {
    if (price <= 0)                              return 0;
    if (customer == null || !customer.isActive()) return price;
    if (customer.getMembershipYears() >= 2)      return price * 0.85;
    return price * 0.95;
}
```

Las guardas descartan los casos inválidos primero. El lector llega al camino principal sin haber acumulado contexto de condiciones anteriores.

---

### Incorrecto — validación tardía que llega demasiado tarde

```java
/**
 * Registra un producto en el inventario.
 *
 * @param product producto a registrar
 */
public void registerProduct(Product product) {
    String code       = generateCode(product.getName());     // NullPointerException aquí
    double taxedPrice = product.getPrice() * 1.16;
    String category   = resolveCategory(product.getType());

    if (product == null) {
        System.out.println("Producto nulo");
    } else {
        inventory.add(new ProductEntry(code, taxedPrice, category));
    }
}
```

La validación del nulo llega después de tres operaciones que ya habrían lanzado `NullPointerException`. El programa falla de forma oscura antes de llegar al `if`.

---

### Correcto — Fail Fast: la validación ocurre antes de cualquier operación

```java
/**
 * Registra un producto en el inventario.
 *
 * @param product producto a registrar
 */
public void registerProduct(Product product) {
    if (product == null) {
        System.out.println("Producto nulo, registro cancelado");
        return;
    }

    String code       = generateCode(product.getName());
    double taxedPrice = product.getPrice() * 1.16;
    String category   = resolveCategory(product.getType());

    inventory.add(new ProductEntry(code, taxedPrice, category));
}
```

---

### Fail Fast con excepción cuando el argumento nulo es un bug

Retornar silenciosamente solo es correcto cuando un valor ausente es un caso legítimo de negocio. Cuando un nulo indica un error de programación —nunca debería llegar nulo aquí— la forma correcta es lanzar de inmediato con `Objects.requireNonNull()`:

```java
/**
 * Transfiere saldo entre dos cuentas.
 *
 * @param origin      cuenta de origen
 * @param destination cuenta de destino
 * @param amount      monto a transferir
 * @throws NullPointerException     si alguna cuenta es nula
 * @throws IllegalArgumentException si el monto no es positivo
 */
public void transfer(Account origin, Account destination, double amount) {
    Objects.requireNonNull(origin,      "La cuenta de origen no puede ser nula");
    Objects.requireNonNull(destination, "La cuenta de destino no puede ser nula");
    if (amount <= 0) throw new IllegalArgumentException("El monto debe ser positivo: " + amount);

    origin.debit(amount);
    destination.credit(amount);
}
```

| Situación | Técnica correcta |
|---|---|
| Valor ausente es un caso de negocio válido | `return` o `return valorPorDefecto` |
| Argumento nulo indica un bug del llamador | `Objects.requireNonNull()` |
| Precondición de negocio violada | `throw new IllegalArgumentException(...)` |
| Método `void` con condición que cancela la operación | `return;` sin valor |

---

### Incorrecto — `else` redundante tras `return`

```java
/**
 * Devuelve el nivel académico de una calificación.
 *
 * @param grade calificación numérica de 0 a 10
 * @return descripción del nivel
 */
public String getGradeLevel(int grade) {
    if (grade >= 9) {
        return "Excelente";
    } else {
        if (grade >= 7) {
            return "Aprobado";
        } else {
            return "Reprobado";
        }
    }
}
```

Cuando un bloque `if` termina en `return`, el `else` es ruido. Añade sangría sin aportar información nueva.

---

### Correcto — sin `else` tras `return`

```java
/**
 * Devuelve el nivel académico de una calificación.
 *
 * @param grade calificación numérica de 0 a 10
 * @return descripción del nivel
 */
public String getGradeLevel(int grade) {
    if (grade >= 9) return "Excelente";
    if (grade >= 7) return "Aprobado";
    return "Reprobado";
}
```

---

### Optional como alternativa a nulos en valores de retorno

Cuando un método puede no encontrar un resultado (no es un error, sino un caso válido), `Optional<T>` expresa esa posibilidad de forma explícita en la firma, eliminando la necesidad de documentar y verificar nulos manualmente.

```java
// ❌ El llamador puede olvidar verificar el nulo
public User findByEmail(String email) {
    // retorna null si no existe
}

// ✅ El contrato es explícito: puede o no haber un usuario
public Optional<User> findByEmail(String email) {
    return users.stream()
                .filter(u -> u.getEmail().equals(email))
                .findFirst();
}

// Uso correcto de Optional — sin get() directo
findByEmail("ana@example.com")
    .ifPresent(user -> notificationSender.send(user, "Bienvenida"));
```

> **Regla**: usar `Optional` solo en valores de retorno. No como parámetro de método ni como campo de clase.
