---
title: design-kiss
impact: HIGH
tags: diseño, kiss, simplicidad, clean-code, sobreingeniería
---

## Keep It Simple — no añadas complejidad que el problema no exige

El principio KISS (*Keep It Simple, Stupid*) establece que la solución más simple que resuelve el problema correctamente es siempre preferible. La complejidad solo se justifica cuando el problema la exige, no para anticipar requisitos futuros imaginarios.

La sobreingeniería es tan dañina como el código deficiente: incrementa el tiempo de lectura, la superficie de errores y el costo de cambios futuros.

---

### Señales de violación

| Señal | Descripción |
|---|---|
| Abstracción sin beneficio real | Interfaz con una sola implementación que nunca cambiará |
| Patrones de diseño aplicados sin necesidad | Factory, Strategy o Builder para objetos simples |
| Métodos de un solo uso extraídos solo para "organizar" | Fragmenta el flujo sin mejorar la legibilidad |
| Genéricos innecesarios | `Container<T>` cuando siempre se usa con `String` |
| Estructura de paquetes para proyectos de 3 clases | `com.example.app.core.domain.model.entity` para un ejercicio escolar |

---

### Incorrecto — abstracción innecesaria para un cálculo simple

```java
public interface AreaCalculationStrategy {
    double calculate(double base, double height);
}

public class TriangleAreaStrategy implements AreaCalculationStrategy {
    @Override
    public double calculate(double base, double height) {
        return (base * height) / 2;
    }
}

public class AreaCalculatorContext {
    private final AreaCalculationStrategy strategy;

    public AreaCalculatorContext(AreaCalculationStrategy strategy) {
        this.strategy = strategy;
    }

    public double execute(double base, double height) {
        return strategy.calculate(base, height);
    }
}

public class Main {
    public static void main(String[] args) {
        AreaCalculatorContext ctx = new AreaCalculatorContext(new TriangleAreaStrategy());
        System.out.println(ctx.execute(5, 3));
    }
}
```

Cuatro clases para una multiplicación y una división. Si el problema es calcular el área de un triángulo, la solución es una función.

---

### Correcto — tan simple como el problema lo requiere

```java
/**
 * Calcula el área de un triángulo dados su base y altura.
 *
 * @param base   longitud de la base
 * @param height altura perpendicular
 * @return área del triángulo
 */
public double calculateTriangleArea(double base, double height) {
    return (base * height) / 2;
}
```

---

### Incorrecto — Builder manual para un objeto con dos campos

```java
public class Point {
    private final int x;
    private final int y;

    private Point(Builder builder) {
        this.x = builder.x;
        this.y = builder.y;
    }

    public static class Builder {
        private int x;
        private int y;

        public Builder x(int x) { this.x = x; return this; }
        public Builder y(int y) { this.y = y; return this; }
        public Point build() { return new Point(this); }
    }
}

Point p = new Point.Builder().x(3).y(7).build();
```

Un Builder manual para dos campos es más código que problema resuelve.

---

### Correcto — constructor directo o record (Java 16+)

```java
/**
 * Representa un punto en el plano cartesiano.
 *
 * @param x coordenada horizontal
 * @param y coordenada vertical
 */
public record Point(int x, int y) {}

Point p = new Point(3, 7);
```

Usa `@Builder` de Lombok solo cuando el objeto tiene muchos campos opcionales (5+) o el orden de construcción importa y no quieres exponer todos los parámetros en el constructor.

---

### Incorrecto — lógica condicional fragmentada en exceso

```java
private boolean isNotNull(Object obj) {
    return obj != null;
}

private boolean isPositive(double value) {
    return value > 0;
}

private boolean hasStock(Product product) {
    return product.getStock() > 0;
}

public boolean canSell(Product product) {
    return isNotNull(product) && isPositive(product.getPrice()) && hasStock(product);
}
```

Extraer métodos de una sola expresión trivial no mejora la legibilidad, la fragmenta.

---

### Correcto — condición directa cuando es legible por sí sola

```java
/**
 * Determina si un producto puede ser vendido.
 *
 * @param product producto a evaluar
 * @return {@code true} si el producto es válido, tiene precio positivo y stock disponible
 */
public boolean canSell(Product product) {
    return product != null && product.getPrice() > 0 && product.getStock() > 0;
}
```

Extrae a método privado solo cuando la condición es compleja, tiene un nombre de dominio significativo, o se reutiliza en al menos dos lugares.

---

### Incorrecto — streams cuando un bucle simple es más claro

No todo loop debe convertirse en stream. Los streams ganan cuando el pipeline es declarativo y se encadena bien; pierden cuando añaden más ruido del que eliminan.

```java
// ❌ Stream innecesariamente complejo para una suma simple
double total = sales.stream()
    .map(sale -> sale.getAmount())
    .reduce(0.0, (acc, amount) -> acc + amount);

// ✅ Más directo con mapToDouble + sum
double total = sales.stream()
    .mapToDouble(Sale::getAmount)
    .sum();

// ✅ O con un bucle si el contexto no usa streams en ningún otro lado
double total = 0;
for (Sale sale : sales) {
    total += sale.getAmount();
}
```

---

### Cuándo sí justifica la complejidad adicional

KISS no significa evitar toda abstracción. La complejidad se justifica cuando:

| Situación | Justificación |
|---|---|
| La lógica cambia por configuración o contexto | Strategy, Factory tienen sentido |
| El objeto tiene 6+ campos con valores opcionales | `@Builder` de Lombok es apropiado |
| La misma lógica se repite en 3+ lugares | Extraer a método o clase compartida |
| El dominio del problema es inherentemente complejo | La complejidad del código refleja la del problema |
| Se necesita testear en aislamiento | Una interfaz para DIP tiene valor aunque haya una sola implementación |

La pregunta a hacerse antes de añadir una capa de abstracción es: **¿qué problema concreto y presente resuelve esto?** Si la respuesta es "por si acaso en el futuro...", no lo añadas.
