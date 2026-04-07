---
title: java-visibility
impact: HIGH
tags: visibilidad, encapsulamiento, public, private, package-private, acceso, modularidad
---

## Privado por defecto — exponer solo lo que debe ser visible

La visibilidad en Java no es solo un detalle de estilo: es la primera línea de defensa del encapsulamiento. Cuanto menor sea la visibilidad de un elemento, menor es la superficie de acoplamiento del sistema. Lo que no se expone, no puede romperse desde afuera.

La regla práctica: **empezar siempre con la visibilidad más restrictiva posible y ampliar solo cuando hay una razón concreta.**

```
private → (package-private) → protected → public
   ↑ más restrictivo                  más permisivo ↑
```

---

## Los cuatro modificadores y cuándo usar cada uno

| Modificador | Visible desde | Usar cuando |
|---|---|---|
| `private` | Solo la propia clase | Por defecto para todo — campos, métodos auxiliares |
| *(ninguno)* — package-private | Clases del mismo paquete | Colaboradores internos de un módulo o paquete |
| `protected` | Subclases y mismo paquete | Solo en jerarquías de herencia con extensión real |
| `public` | Cualquier clase | API pública del sistema, contratos de interfaz |

---

## Campos — siempre `private`

Ningún campo de instancia o clase debe ser `public` o `protected` en una clase con lógica de negocio. Los campos son detalles de implementación: exponerlos elimina la capacidad de cambiar la representación interna sin romper el código externo.

### Incorrecto — campos públicos

```java
public class BankAccount {

    public double balance;    // ❌ Cualquiera puede hacer account.balance = -99999
    public String owner;      // ❌ Cualquiera puede reasignar el titular

    public void deposit(double amount) {
        balance += amount;
    }
}

// Desde afuera — el encapsulamiento no existe
account.balance = -500.0;   // válido en compilación, catastrófico en negocio
```

### Correcto — campos `private`, acceso controlado

```java
public class BankAccount {

    private final String owner;
    private double balance;

    public BankAccount(String owner, double initialBalance) {
        Objects.requireNonNull(owner, "El titular no puede ser nulo");
        if (initialBalance < 0) throw new IllegalArgumentException("El saldo inicial no puede ser negativo");
        this.owner   = owner;
        this.balance = initialBalance;
    }

    /**
     * Deposita un monto en la cuenta.
     *
     * @param amount monto a depositar; debe ser positivo
     */
    public void deposit(double amount) {
        if (amount <= 0) throw new IllegalArgumentException("El monto debe ser positivo");
        this.balance += amount;
    }

    /**
     * Retorna el saldo disponible.
     */
    public double getBalance() { return balance; }

    /**
     * Retorna el nombre del titular.
     */
    public String getOwner() { return owner; }
}
```

---

## Métodos — `private` por defecto, `public` solo para la API

Un método que no necesita ser llamado desde fuera de la clase es un detalle de implementación. Hacerlo `public` lo convierte en un contrato que otros pueden depender: cambiarlo en el futuro tiene un costo mayor.

### Incorrecto — métodos auxiliares públicos sin razón

```java
public class InvoiceService {

    public double calculateSubtotal(List<InvoiceItem> items) { ... }   // ❌ detalle interno
    public double applyTaxRate(double subtotal, double rate) { ... }    // ❌ detalle interno
    public String formatCurrency(double amount) { ... }                 // ❌ detalle interno

    public Invoice generate(List<InvoiceItem> items) {
        double subtotal = calculateSubtotal(items);
        double total    = applyTaxRate(subtotal, TAX_RATE);
        return new Invoice(items, total, formatCurrency(total));
    }
}
```

Cualquier llamador externo puede invocar `calculateSubtotal` directamente, creando dependencias en detalles que pueden cambiar.

### Correcto — solo la API pública es `public`

```java
public class InvoiceService {

    private static final double TAX_RATE = 0.16;

    /**
     * Genera una factura a partir de los ítems proporcionados.
     *
     * @param items ítems de la factura
     * @return factura generada con totales calculados
     */
    public Invoice generate(List<InvoiceItem> items) {
        double subtotal = calculateSubtotal(items);
        double total    = applyTaxRate(subtotal);
        return new Invoice(items, total, formatCurrency(total));
    }

    private double calculateSubtotal(List<InvoiceItem> items) {
        return items.stream().mapToDouble(InvoiceItem::getPrice).sum();
    }

    private double applyTaxRate(double subtotal) {
        return subtotal * (1 + TAX_RATE);
    }

    private String formatCurrency(double amount) {
        return String.format("$%.2f", amount);
    }
}
```

---

## Package-private — visibilidad de módulo sin `public`

Cuando dos clases del mismo paquete necesitan colaborar directamente pero esa colaboración no debe ser visible desde fuera del paquete, la visibilidad package-private (sin modificador) es la herramienta correcta.

```java
// En el paquete com.example.payment

// ✅ Visible solo dentro del paquete payment — no forma parte de la API pública
class PaymentValidator {

    boolean isValidCard(String cardNumber) {
        return cardNumber != null && cardNumber.length() == 16;
    }
}

// ✅ Clase pública que usa el validador interno
public class PaymentService {

    private final PaymentValidator validator = new PaymentValidator();

    public void processPayment(String cardNumber, double amount) {
        if (!validator.isValidCard(cardNumber)) {
            throw new InvalidCardException(cardNumber);
        }
        // procesar pago...
    }
}
```

`PaymentValidator` no es parte de la API del paquete `payment`. Nadie fuera del paquete puede instanciarla ni llamarla directamente. Si cambia su implementación, solo afecta a las clases dentro del mismo paquete.

---

## `protected` — solo en jerarquías de herencia reales

`protected` da acceso a subclases y al mismo paquete. Es apropiado cuando una clase abstracta define comportamiento que sus subclases necesitan extender o usar. No es un atajo para "casi público".

```java
// ✅ protected en una clase abstracta con método gancho (template method)
public abstract class ReportGenerator {

    /**
     * Genera el reporte completo.
     */
    public final String generate() {
        String header = buildHeader();
        String body   = buildBody();     // implementado por subclases
        String footer = buildFooter();
        return header + "\n" + body + "\n" + footer;
    }

    /**
     * Construye el cuerpo del reporte. Las subclases definen el contenido específico.
     *
     * @return cuerpo del reporte formateado
     */
    protected abstract String buildBody();

    private String buildHeader() { return "=== REPORTE ==="; }
    private String buildFooter() { return "=== FIN ==="; }
}
```

### No usar `protected` como "private que otros pueden ver"

```java
// ❌ protected para un campo que no necesita ser heredado — usar private
public class BaseEntity {
    protected Long id;        // Cualquier subclase puede leer y modificar id directamente
    protected Instant createdAt;
}

// ✅ private con getter si las subclases solo necesitan leer
public abstract class BaseEntity {
    private Long id;
    private Instant createdAt;

    public Long getId() { return id; }
    public Instant getCreatedAt() { return createdAt; }
}
```

---

## Clases — no todo necesita ser `public`

Una clase auxiliar, un DTO interno o un builder que solo usa una clase específica no necesita ser `public`. Las clases package-private son invisibles fuera del paquete.

```java
// ✅ Clase package-private — detalle de implementación del paquete
class OrderMapper {

    Order fromRequest(OrderRequest request) {
        return Order.builder()
            .total(request.getTotal())
            .customerId(request.getCustomerId())
            .build();
    }
}

// ✅ Clase interna estática — aún más restringida
public class OrderService {

    // Solo OrderService conoce este validador
    private static class OrderValidator {

        private boolean isValid(Order order) {
            return order.getTotal() > 0 && order.getCustomerId() > 0;
        }
    }
}
```

---

## Señales de violación

| Señal | Descripción |
|---|---|
| Campo de instancia `public` | Siempre `private` — exponer con getter si es necesario |
| Método auxiliar `public` que no es parte de la API | Cambiar a `private` |
| `protected` en un campo que las subclases solo leen | Usar `private` con getter |
| Clase utilitaria interna `public` innecesariamente | Evaluar visibilidad package-private |
| `public` como visibilidad por defecto en toda clase nueva | Empezar por `private` y ampliar con razón |
| Interfaz con métodos de implementación (no de contrato) expuestos | Mover a clase concreta como `private` |
