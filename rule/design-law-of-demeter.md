---
title: design-law-of-demeter
impact: MEDIUM
tags: diseño, ley-de-demeter, acoplamiento, encapsulamiento, conocimiento
---

## Un objeto solo habla con sus colaboradores directos

La Ley de Demeter —también llamada Principio del Menor Conocimiento— establece que un método solo debe invocar métodos de:

1. El propio objeto (`this`)
2. Los parámetros que recibió
3. Los objetos que creó dentro del método
4. Los colaboradores directos que tiene como campos

Lo que **no** debe hacer es navegar a través de un objeto para obtener otro objeto y luego operar sobre él. Las cadenas de llamadas como `a.getB().getC().doSomething()` acoplan la clase a la estructura interna de `B` y de `C`, clases que no son sus colaboradores directos.

---

### Incorrecto — navegar estructuras ajenas

```java
public class OrderProcessor {

    /**
     * Calcula el impuesto de una orden según la dirección fiscal del cliente.
     *
     * @param order orden a procesar
     * @return monto de impuesto calculado
     */
    public double calculateTax(Order order) {
        // ❌ OrderProcessor conoce la estructura interna de Customer y de Address
        String country = order.getCustomer().getAddress().getCountry();
        double taxRate  = order.getCustomer().getAddress().getTaxRate();
        return order.getTotal() * taxRate;
    }
}
```

`OrderProcessor` depende de que `Order` tenga un `Customer`, de que `Customer` tenga un `Address`, y de que `Address` tenga `getCountry()` y `getTaxRate()`. Un cambio en cualquiera de esas tres clases puede romper `OrderProcessor`, que ni siquiera las usa directamente.

---

### Correcto — delegar a los colaboradores directos

Cada clase encapsula lo que sabe y expone lo que otros necesitan en el nivel correcto de abstracción.

```java
/**
 * Representa la dirección fiscal asociada a un cliente.
 */
public class Address {

    private final String country;
    private final double taxRate;

    /**
     * Calcula el impuesto aplicable sobre un monto base.
     *
     * @param amount monto sobre el cual aplicar el impuesto
     * @return monto de impuesto calculado
     */
    public double calculateTaxFor(double amount) {
        return amount * taxRate;
    }
}

/**
 * Representa a un cliente del sistema.
 */
public class Customer {

    private final Address fiscalAddress;

    /**
     * Calcula el impuesto fiscal aplicable sobre un monto.
     *
     * @param amount monto a gravar
     * @return impuesto calculado según la dirección fiscal del cliente
     */
    public double calculateTaxFor(double amount) {
        return fiscalAddress.calculateTaxFor(amount);
    }
}

/**
 * Representa una orden de compra.
 */
public class Order {

    private final Customer customer;
    private final double total;

    /**
     * Calcula el impuesto total de la orden.
     *
     * @return monto de impuesto sobre el total de la orden
     */
    public double calculateTax() {
        return customer.calculateTaxFor(total);
    }
}

/**
 * Procesa órdenes de compra.
 */
public class OrderProcessor {

    /**
     * Calcula el impuesto de una orden.
     *
     * @param order orden a procesar
     * @return monto de impuesto calculado
     */
    public double calculateTax(Order order) {
        // ✅ Solo habla con su colaborador directo: order
        return order.calculateTax();
    }
}
```

`OrderProcessor` solo conoce `Order`. `Order` solo conoce `Customer`. `Customer` solo conoce `Address`. Cada uno habla únicamente con su vecino inmediato.

---

### Incorrecto — acceder a internos para modificar estado

```java
public class ShoppingCart {

    /**
     * Aplica un cupón de descuento al carrito.
     *
     * @param cart   carrito de compras
     * @param coupon cupón a aplicar
     */
    public void applyCoupon(Cart cart, Coupon coupon) {
        // ❌ Navega tres niveles para modificar el precio
        cart.getItems()
            .forEach(item -> item.getProduct().setDiscountedPrice(
                item.getProduct().getPrice() * (1 - coupon.getDiscount())
            ));
    }
}
```

`ShoppingCart` conoce la estructura interna de `Cart`, de `Item` y de `Product` para poder modificar un campo. Cualquier refactor de cualquiera de las tres rompe este método.

---

### Correcto — la responsabilidad de aplicar el descuento vive donde corresponde

```java
/**
 * Representa un ítem dentro del carrito de compras.
 */
public class CartItem {

    private final Product product;
    private double finalPrice;

    /**
     * Aplica un porcentaje de descuento al precio del producto.
     *
     * @param discountRate tasa de descuento entre 0 y 1
     */
    public void applyDiscount(double discountRate) {
        this.finalPrice = product.getPrice() * (1 - discountRate);
    }
}

/**
 * Representa el carrito de compras de un cliente.
 */
public class Cart {

    private final List<CartItem> items;

    /**
     * Aplica un descuento a todos los ítems del carrito.
     *
     * @param discountRate tasa de descuento entre 0 y 1
     */
    public void applyDiscount(double discountRate) {
        items.forEach(item -> item.applyDiscount(discountRate));
    }
}

/**
 * Procesa operaciones sobre el carrito de compras.
 */
public class ShoppingCart {

    /**
     * Aplica un cupón de descuento al carrito.
     *
     * @param cart   carrito de compras
     * @param coupon cupón a aplicar
     */
    public void applyCoupon(Cart cart, Coupon coupon) {
        // ✅ Solo habla con cart, que sabe cómo aplicar el descuento internamente
        cart.applyDiscount(coupon.getDiscount());
    }
}
```

---

### La excepción: objetos de datos sin comportamiento

La Ley de Demeter aplica a objetos con comportamiento. Los objetos de datos puros —records, DTOs, estructuras de solo lectura— pueden ser navegados directamente porque no tienen lógica que encapsular:

```java
// ✅ Navegar un record de datos es aceptable
public record Address(String street, String city, String country) {}
public record CustomerInfo(String name, Address address) {}

// Esto es aceptable: CustomerInfo es un contenedor de datos sin comportamiento
String city = customerInfo.address().city();
```

```java
// ❌ Pero navegar objetos con lógica de negocio no lo es
customer.getAccount().getWallet().deduct(amount);
```

---

### Señales de violación

| Señal | Descripción |
|---|---|
| Cadenas de tres o más llamadas sobre objetos de negocio | `a.getB().getC().doSomething()` |
| Un método importa clases que solo usa a través de otra clase | Acoplamiento transitivo |
| Refactor de una clase interna rompe clases que no la usan directamente | El conocimiento se filtró |
| Métodos `get` que devuelven objetos complejos solo para que el llamador los opere | El comportamiento debería estar en el objeto devuelto |
