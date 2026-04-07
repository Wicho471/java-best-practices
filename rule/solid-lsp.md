---
title: solid-lsp
impact: HIGH
tags: solid, lsp, herencia, sustitucion, polimorfismo
---

## Una subclase debe poder reemplazar a su clase base sin sorpresas

Si una clase `B` extiende a `A`, cualquier código que trabaje con `A` debe seguir funcionando correctamente cuando recibe un `B` en su lugar, sin comportamientos inesperados, sin excepciones nuevas y sin resultados distintos a los prometidos por el contrato de `A`.

Violar LSP produce el peor tipo de bug: el programa compila, el IDE no advierte nada, pero el comportamiento en tiempo de ejecución es incorrecto solo en ciertos casos.

---

### Incorrecto — la subclase rompe el contrato de la clase base

El ejemplo clásico: un cuadrado es matemáticamente un rectángulo, pero modelarlo con herencia viola LSP.

```java
public class Rectangle {

    protected int width;
    protected int height;

    /**
     * Asigna el ancho del rectángulo.
     *
     * @param width ancho en píxeles
     */
    public void setWidth(int width) {
        this.width = width;
    }

    /**
     * Asigna el alto del rectángulo.
     *
     * @param height alto en píxeles
     */
    public void setHeight(int height) {
        this.height = height;
    }

    /**
     * Calcula el área del rectángulo.
     *
     * @return área en píxeles cuadrados
     */
    public int calculateArea() {
        return width * height;
    }
}

public class Square extends Rectangle {

    @Override
    public void setWidth(int width) {
        this.width  = width;
        this.height = width;
    }

    @Override
    public void setHeight(int height) {
        this.width  = height;
        this.height = height;
    }
}
```

```java
// Este método funciona perfectamente con Rectangle...
public void resizeWidth(Rectangle rectangle) {
    rectangle.setWidth(10);
    rectangle.setHeight(5);
    // Se espera área = 50
    System.out.println(rectangle.calculateArea()); // Rectangle: 50 ✅
                                                   // Square:    25 ❌ — LSP violado
}
```

`Square` sobreescribió el comportamiento de `setWidth` y `setHeight` de forma que rompe la expectativa establecida por `Rectangle`.

---

### Correcto — modelar por comportamiento, no por taxonomía

Cuando dos conceptos no comparten el mismo contrato de comportamiento, no deben estar en la misma jerarquía aunque compartan atributos.

```java
/**
 * Contrato para cualquier figura que pueda calcular su área.
 */
public interface Shape {

    /**
     * Calcula el área de la figura.
     *
     * @return área en unidades cuadradas
     */
    int calculateArea();
}

/**
 * Rectángulo con ancho y alto independientes.
 */
public class Rectangle implements Shape {

    private final int width;
    private final int height;

    /**
     * Construye un rectángulo con las dimensiones dadas.
     *
     * @param width  ancho
     * @param height alto
     */
    public Rectangle(int width, int height) {
        this.width  = width;
        this.height = height;
    }

    @Override
    public int calculateArea() {
        return width * height;
    }
}

/**
 * Cuadrado definido por un único lado.
 */
public class Square implements Shape {

    private final int side;

    /**
     * Construye un cuadrado con el lado dado.
     *
     * @param side longitud del lado
     */
    public Square(int side) {
        this.side = side;
    }

    @Override
    public int calculateArea() {
        return side * side;
    }
}
```

Ahora `resizeWidth` trabaja con `Shape` y cualquier implementación cumple el contrato sin sorpresas:

```java
public void printArea(Shape shape) {
    System.out.println("Área: " + shape.calculateArea());
}
```

---

### Señales de violación

| Señal | Descripción |
|---|---|
| Subclase lanza excepción en un método que la base no lanza | Rompe el contrato de comportamiento esperado |
| Subclase ignora o vacía un método heredado con `{}` | La herencia fue forzada; el comportamiento no aplica |
| Código que verifica `instanceof` antes de operar | El polimorfismo no está funcionando correctamente |
| Tests de la clase base que fallan con la subclase | Señal directa de violación LSP |

---

### Incorrecto — subclase que vacía métodos heredados

```java
public class Bird {

    /**
     * Hace volar al ave.
     */
    public void fly() {
        System.out.println("Volando...");
    }
}

public class Penguin extends Bird {

    @Override
    public void fly() {
        // ❌ Los pingüinos no vuelan — método vaciado
    }
}
```

```java
// Cualquier código que use Bird espera que fly() haga algo
public void makeFly(Bird bird) {
    bird.fly(); // Silencio cuando es Penguin — comportamiento roto
}
```

### Correcto — jerarquía que refleja el comportamiento real

```java
/**
 * Contrato base para todas las aves.
 */
public abstract class Bird {

    /**
     * Emite el sonido característico del ave.
     */
    public abstract void makeSound();
}

/**
 * Contrato adicional para aves que pueden volar.
 */
public interface Flyable {

    /**
     * Ejecuta el comportamiento de vuelo.
     */
    void fly();
}

/**
 * Ave que puede volar.
 */
public class Sparrow extends Bird implements Flyable {

    @Override
    public void makeSound() {
        System.out.println("Pío pío");
    }

    @Override
    public void fly() {
        System.out.println("Volando rápido");
    }
}

/**
 * Ave que no vuela — no implementa Flyable.
 */
public class Penguin extends Bird {

    @Override
    public void makeSound() {
        System.out.println("Graznido");
    }
}
```

La capacidad de volar es un contrato separado. `Penguin` no lo implementa porque no lo tiene, sin necesidad de vaciar ningún método.
