---
title: java-object-methods
impact: HIGH
tags: equals, hashCode, toString, object, contratos, colecciones, identidad
---

## Todo objeto en Java hereda un contrato que hay que respetar

`Object` es la clase raíz de toda jerarquía en Java. Sus métodos —`equals`, `hashCode` y `toString`— tienen contratos que, si se violan, producen bugs silenciosos y difíciles de rastrear, especialmente dentro de colecciones.

---

## La regla de oro: `equals` y `hashCode` siempre juntos

**Si dos objetos son iguales según `equals()`, su `hashCode()` debe ser idéntico.**

Este contrato existe porque `HashMap`, `HashSet`, `LinkedHashMap` y todas las colecciones basadas en hash usan `hashCode()` para ubicar el bucket donde buscarán el objeto, y luego `equals()` para confirmarlo. Si rompes el contrato, el objeto existe en la colección pero es imposible encontrarlo.

### Incorrecto — `equals` sin `hashCode`

```java
public class Product {

    private final String sku;
    private final String name;

    public Product(String sku, String name) {
        this.sku  = sku;
        this.name = name;
    }

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof Product other)) return false;
        return Objects.equals(sku, other.sku);
    }

    // ❌ hashCode() no sobrescrito — hereda el de Object (basado en referencia)
}
```

```java
// El bug silencioso:
Set<Product> catalog = new HashSet<>();
Product p1 = new Product("SKU-001", "Laptop");
Product p2 = new Product("SKU-001", "Laptop");

System.out.println(p1.equals(p2));     // true  — equals dice que son iguales
catalog.add(p1);
System.out.println(catalog.contains(p2)); // false — hashCode distinto, el Set no lo encuentra
catalog.add(p2);
System.out.println(catalog.size());    // 2     — el Set tiene el mismo producto duplicado
```

### Correcto — `equals` y `hashCode` coherentes

```java
public class Product {

    private final String sku;
    private final String name;

    public Product(String sku, String name) {
        Objects.requireNonNull(sku,  "El SKU no puede ser nulo");
        Objects.requireNonNull(name, "El nombre no puede ser nulo");
        this.sku  = sku;
        this.name = name;
    }

    /**
     * Dos productos son iguales si tienen el mismo SKU, independientemente del nombre.
     */
    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof Product other)) return false;
        return Objects.equals(sku, other.sku);
    }

    /**
     * Consistente con equals: solo usa el campo SKU.
     */
    @Override
    public int hashCode() {
        return Objects.hash(sku);
    }
}
```

> **Regla**: los campos usados en `equals` deben ser exactamente los mismos que los usados en `hashCode`. Ni más, ni menos.

---

## `record` genera `equals` y `hashCode` automáticamente

Para objetos de valor, `record` implementa ambos métodos usando todos los campos del registro. No hay que sobrescribir nada.

```java
// ✅ equals y hashCode generados automáticamente — usan sku y name
public record Product(String sku, String name) {}

Product p1 = new Product("SKU-001", "Laptop");
Product p2 = new Product("SKU-001", "Laptop");
System.out.println(p1.equals(p2));   // true
System.out.println(p1.hashCode() == p2.hashCode()); // true
```

Si el criterio de igualdad de un `record` no es "todos los campos", deberás usar una clase tradicional y sobrescribir manualmente.

---

## `==` vs `.equals()` — comparar referencias vs. contenido

`==` compara referencias en memoria: pregunta si dos variables apuntan al mismo objeto. `.equals()` compara contenido: pregunta si dos objetos representan el mismo valor.

### Incorrecto — `==` para comparar Strings

```java
String a = new String("activo");
String b = new String("activo");

System.out.println(a == b);        // false — objetos distintos en memoria
System.out.println(a.equals(b));   // true  — mismo contenido
```

### El caso del String pool — por qué a veces `==` parece funcionar

```java
String x = "activo";
String y = "activo";

System.out.println(x == y);    // true — ambas apuntan al mismo literal del pool
```

Los literales de `String` son internados (*interned*) por la JVM. Este comportamiento es un detalle de implementación, no un contrato: **no hay que depender de él**. El código que funciona hoy puede fallar mañana con `new String(...)`, con un valor que viene de un API externa o con una versión de JVM distinta.

```java
// ✅ Siempre .equals() para comparar Strings
if (status.equals("ACTIVE")) { ... }

// ✅ Si status puede ser nulo, poner la constante primero (Yoda condition)
if ("ACTIVE".equals(status)) { ... }

// ✅ O usar Objects.equals para nulos de ambos lados
if (Objects.equals(status, other.status)) { ... }
```

### `==` sí es correcto para primitivos y enums

```java
int a = 5;
int b = 5;
System.out.println(a == b);   // ✅ correcto — primitivos se comparan con ==

OrderStatus s1 = OrderStatus.ACTIVE;
OrderStatus s2 = OrderStatus.ACTIVE;
System.out.println(s1 == s2); // ✅ correcto — los enum son singletons garantizados
```

### La trampa del autoboxing con `Integer`

```java
Integer x = 127;
Integer y = 127;
System.out.println(x == y);    // true  — la JVM cachea -128..127

Integer a = 128;
Integer b = 128;
System.out.println(a == b);    // false — fuera del rango cacheado, son objetos distintos
System.out.println(a.equals(b)); // true — siempre usar .equals() con Integer, Long, Double
```

---

## `toString` — para logging y debugging, no para lógica de negocio

`toString` debe describir el objeto de forma legible para un desarrollador. No debe ser parseado ni usado como fuente de datos en la lógica de la aplicación.

### Incorrecto — `toString` por defecto (hereda de Object)

```java
Product product = new Product("SKU-001", "Laptop");
System.out.println(product);   // com.example.Product@1b6d3586 — inútil en logs
```

### Correcto — `toString` descriptivo

```java
@Override
public String toString() {
    return "Product{sku='" + sku + "', name='" + name + "'}";
}

// O con Lombok
@ToString
public class Product { ... }

// Los record lo generan automáticamente:
// Product[sku=SKU-001, name=Laptop]
```

### Incorrecto — parsear `toString` en lógica de negocio

```java
// ❌ toString es para humanos, no para máquinas
String raw = product.toString();
String sku = raw.split("sku='")[1].split("'")[0];   // frágil y equivocado
```

---

## Cuándo implementar `Comparable`

`Comparable<T>` debe implementarse cuando la clase tiene un orden natural (fechas, precios, calificaciones). Sin él, `Collections.sort()` y `TreeSet` fallan en tiempo de ejecución.

```java
/**
 * Representa una calificación académica ordenable de menor a mayor.
 */
public class Grade implements Comparable<Grade> {

    private final double value;

    public Grade(double value) {
        if (value < 0 || value > 10)
            throw new IllegalArgumentException("Calificación fuera de rango: " + value);
        this.value = value;
    }

    @Override
    public int compareTo(Grade other) {
        return Double.compare(this.value, other.value);
    }

    @Override
    public boolean equals(Object o) {
        if (!(o instanceof Grade other)) return false;
        return Double.compare(value, other.value) == 0;
    }

    @Override
    public int hashCode() {
        return Double.hashCode(value);
    }
}
```

> `compareTo` debe ser consistente con `equals`: si `a.compareTo(b) == 0`, entonces `a.equals(b)` debe ser `true`. Si no lo son, `TreeSet` y `TreeMap` se comportan de forma inesperada.

---

## Señales de violación

| Señal | Descripción |
|---|---|
| `equals` sobrescrito sin `hashCode` | Rompe el contrato con todas las colecciones hash |
| `==` para comparar `String`, `Integer`, `Long` u objetos de valor | Usar `.equals()` o `Objects.equals()` |
| `toString` heredado de `Object` en clases de dominio | Inútil en logs — implementar o usar `@ToString` |
| `compareTo` inconsistente con `equals` | `TreeSet`/`TreeMap` se comportan de forma inesperada |
| Parsear el resultado de `toString` en lógica de negocio | `toString` es para humanos, no para máquinas |
| `hashCode` que usa más campos que `equals` | Dos objetos iguales tendrían hashCodes distintos |
