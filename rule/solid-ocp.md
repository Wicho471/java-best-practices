---
title: solid-ocp
impact: HIGH
tags: solid, ocp, extensibilidad, polimorfismo, diseño
---

## Abierto para extensión, cerrado para modificación

Una clase debe poder incorporar nuevo comportamiento sin que su código existente cambie. Cuando agregar una funcionalidad obliga a modificar una clase que ya funciona, se está violando OCP y se pone en riesgo todo lo que dependía de ella.

La herramienta principal para cumplir OCP en Java es el **polimorfismo**: definir un contrato mediante una interfaz o clase abstracta y agregar comportamiento nuevo creando implementaciones nuevas, no editando las existentes.

---

### Incorrecto — agregar comportamiento modifica la clase existente

Cada vez que se incorpora un nuevo tipo de descuento, hay que abrir `DiscountCalculator` y añadir un bloque más al condicional.

```java
public class DiscountCalculator {

    /**
     * Calcula el descuento según el tipo de cliente.
     *
     * @param customerType tipo de cliente
     * @param price        precio base
     * @return precio con descuento aplicado
     */
    public double calculate(String customerType, double price) {
        if (customerType.equals("REGULAR")) return price * 0.95;
        if (customerType.equals("PREMIUM")) return price * 0.85;
        if (customerType.equals("VIP"))     return price * 0.70;
        return price;
    }
}
```

Agregar un tipo `EMPLOYEE` requiere editar este método. Cada edición es una oportunidad de romper los casos que ya funcionaban.

---

### Correcto — extensión sin modificación

Se define el contrato una vez. Cada nueva regla de negocio es una clase nueva, no una modificación.

```java
/**
 * Contrato para el cálculo de descuentos por tipo de cliente.
 */
public interface DiscountPolicy {

    /**
     * Aplica la política de descuento sobre el precio base.
     *
     * @param price precio original
     * @return precio con el descuento aplicado
     */
    double apply(double price);
}

/**
 * Descuento estándar para clientes regulares.
 */
public class RegularDiscount implements DiscountPolicy {

    @Override
    public double apply(double price) {
        return price * 0.95;
    }
}

/**
 * Descuento para clientes con membresía premium.
 */
public class PremiumDiscount implements DiscountPolicy {

    @Override
    public double apply(double price) {
        return price * 0.85;
    }
}

/**
 * Descuento para clientes VIP con acceso prioritario.
 */
public class VipDiscount implements DiscountPolicy {

    @Override
    public double apply(double price) {
        return price * 0.70;
    }
}

/**
 * Calculadora de precios que delega la política a la abstracción inyectada.
 */
public class PriceCalculator {

    private final DiscountPolicy discountPolicy;

    /**
     * Construye la calculadora con la política de descuento a aplicar.
     *
     * @param discountPolicy política de descuento activa
     */
    public PriceCalculator(DiscountPolicy discountPolicy) {
        this.discountPolicy = discountPolicy;
    }

    /**
     * Calcula el precio final aplicando la política configurada.
     *
     * @param price precio base
     * @return precio con descuento
     */
    public double calculateFinalPrice(double price) {
        return discountPolicy.apply(price);
    }
}
```

Agregar un descuento para empleados es crear `EmployeeDiscount implements DiscountPolicy`. `PriceCalculator` no se toca.

---

### Señales de violación

| Señal | Descripción |
|---|---|
| `if/else` o `switch` sobre un tipo para elegir comportamiento | Cada nuevo tipo requiere modificar el condicional |
| Método con más de dos ramas de comportamiento por "tipo" | La lógica de extensión está dentro de la clase |
| Comentarios como `// agregar aquí el nuevo caso` | El diseño anticipa que la clase será modificada |
| Tests que se rompen al agregar funcionalidad nueva | La extensión afectó código existente |

---

### OCP con enums cuando el comportamiento es fijo y acotado

OCP no exige interfaces para todo. Si el conjunto de variantes es cerrado y conocido de antemano, un enum con comportamiento abstracto es más simple y correcto:

```java
/**
 * Operaciones aritméticas básicas con su comportamiento encapsulado.
 */
public enum MathOperation {

    ADD {
        @Override
        public double apply(double a, double b) { return a + b; }
    },
    SUBTRACT {
        @Override
        public double apply(double a, double b) { return a - b; }
    },
    MULTIPLY {
        @Override
        public double apply(double a, double b) { return a * b; }
    };

    /**
     * Aplica la operación sobre dos operandos.
     *
     * @param a primer operando
     * @param b segundo operando
     * @return resultado de la operación
     */
    public abstract double apply(double a, double b);
}
```

Usa interfaz cuando las variantes crecerán en el tiempo o provienen de módulos distintos. Usa enum cuando son un conjunto fijo y centralizado.
