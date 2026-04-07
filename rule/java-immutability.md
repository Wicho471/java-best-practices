---
title: java-immutability
impact: HIGH
tags: inmutabilidad, final, record, value-object, encapsulamiento, concurrencia
---

## Los objetos que no cambian son más seguros, simples y predecibles

Un objeto inmutable es aquel cuyo estado no puede cambiar después de su construcción. No necesita sincronización para ser seguro en entornos concurrentes, no puede ser corrompido por código externo, y es más fácil de razonar porque su estado es siempre el que tenía al crearse.

La regla práctica: **todo debería ser inmutable por defecto. Hacer mutable solo lo que tenga una razón explícita para serlo.**

---

## `final` en campos: señal de intención, no solo de compilador

Declarar un campo `final` comunica que su referencia no cambiará después de la construcción. El compilador lo garantiza. Sin `final`, cualquier método de la clase puede reasignar el campo — el lector debe leer todo el código para saber si ocurre.

### Incorrecto — campos mutables sin razón

```java
public class Money {

    private double amount;       // ❌ ¿Por qué puede cambiar?
    private String currency;     // ❌ ¿Por qué puede cambiar?

    public Money(double amount, String currency) {
        this.amount   = amount;
        this.currency = currency;
    }

    // Ahora cualquier método puede hacer: this.amount = 0;
}
```

### Correcto — campos `final` que expresan inmutabilidad

```java
/**
 * Representa un monto monetario con su moneda.
 * Inmutable: el valor y la moneda no cambian tras la construcción.
 */
public class Money {

    private final double amount;
    private final String currency;

    /**
     * @param amount   monto en la moneda indicada; debe ser positivo
     * @param currency código ISO 4217 de la moneda
     */
    public Money(double amount, String currency) {
        if (amount < 0) throw new IllegalArgumentException("El monto no puede ser negativo");
        Objects.requireNonNull(currency, "La moneda no puede ser nula");
        this.amount   = amount;
        this.currency = currency;
    }

    public double getAmount()   { return amount; }
    public String getCurrency() { return currency; }

    /**
     * Retorna un nuevo Money con el monto sumado.
     * El objeto original no se modifica.
     *
     * @param other monto a sumar; debe tener la misma moneda
     * @return nuevo Money con la suma
     */
    public Money add(Money other) {
        if (!this.currency.equals(other.currency)) {
            throw new IllegalArgumentException("No se pueden sumar monedas distintas");
        }
        return new Money(this.amount + other.amount, this.currency);
    }
}
```

Las operaciones que "modifican" el valor retornan un objeto nuevo, igual que `String` en Java.

---

## `record` para objetos de valor (Java 16+)

`record` genera automáticamente constructor, getters, `equals`, `hashCode` y `toString`. Es la forma más expresiva de crear objetos de valor inmutables.

### Incorrecto — clase de valor con boilerplate manual

```java
public class Coordinates {

    private final double latitude;
    private final double longitude;

    public Coordinates(double latitude, double longitude) {
        this.latitude  = latitude;
        this.longitude = longitude;
    }

    public double getLatitude()  { return latitude; }
    public double getLongitude() { return longitude; }

    @Override
    public boolean equals(Object o) { ... }    // 10+ líneas

    @Override
    public int hashCode() { ... }

    @Override
    public String toString() { ... }
}
```

### Correcto — `record` cuando el objeto es solo datos inmutables

```java
/**
 * Par de coordenadas geográficas.
 *
 * @param latitude  latitud en grados decimales
 * @param longitude longitud en grados decimales
 */
public record Coordinates(double latitude, double longitude) {

    // Validación compacta en el constructor canónico
    public Coordinates {
        if (latitude < -90 || latitude > 90)
            throw new IllegalArgumentException("Latitud fuera de rango: " + latitude);
        if (longitude < -180 || longitude > 180)
            throw new IllegalArgumentException("Longitud fuera de rango: " + longitude);
    }
}

// Uso
Coordinates origin = new Coordinates(19.4326, -99.1332);
System.out.println(origin.latitude());    // getter generado
```

### Cuándo usar `record` vs clase tradicional

| Situación | Usar |
|---|---|
| Solo transporta datos, sin comportamiento complejo | `record` |
| Objeto de valor del dominio (coordenadas, dinero, rango) | `record` |
| Necesita herencia de clase | Clase tradicional (records no pueden extender clases) |
| Tiene estado mutable como parte de su diseño | Clase tradicional |
| Entidad JPA/Hibernate | Clase tradicional (JPA requiere constructor vacío y campos mutables) |

---

## `final` en parámetros de método

Declarar parámetros como `final` previene la reasignación accidental dentro del método. En métodos largos o con lógica compleja, comunica que el parámetro no cambia de referencia a lo largo del cuerpo.

```java
// ✅ final en parámetros — el compilador avisa si se intenta reasignar
public void registerOrder(final Order order, final Customer customer) {
    Objects.requireNonNull(order, "La orden no puede ser nula");
    Objects.requireNonNull(customer, "El cliente no puede ser nulo");

    // order = new Order(); ← error de compilación — previene bugs accidentales
    order.assignTo(customer);
    repository.save(order);
}
```

> En métodos cortos y simples, `final` en parámetros es opcional. Aporta más valor en métodos más largos o cuando el nombre del parámetro podría confundirse con una variable local.

---

## Colecciones en objetos inmutables

Un campo `final` que apunta a una colección **no hace inmutable el contenido** de esa colección. La referencia no puede reasignarse, pero la colección puede modificarse.

### Incorrecto — campo final pero colección mutable filtrable al exterior

```java
public class Course {

    private final List<String> students = new ArrayList<>();

    public List<String> getStudents() {
        return students;    // ❌ El llamador puede hacer students.clear()
    }
}
```

### Correcto — proteger el contenido de la colección

```java
public class Course {

    private final List<String> students;

    public Course(List<String> students) {
        this.students = List.copyOf(students);    // copia inmutable
    }

    /**
     * @return vista no modificable de los estudiantes inscritos
     */
    public List<String> getStudents() {
        return students;    // ya es inmutable — List.copyOf garantiza esto
    }

    /**
     * Retorna un nuevo Course con el estudiante adicional.
     *
     * @param studentName nombre del estudiante a inscribir
     * @return nuevo Course con la inscripción
     */
    public Course enroll(String studentName) {
        List<String> updated = new ArrayList<>(students);
        updated.add(studentName);
        return new Course(updated);
    }
}
```

---

## Señales de violación

| Señal | Descripción |
|---|---|
| Campo sin `final` que nunca se reasigna | Añadir `final` para comunicar la intención |
| Getter que retorna colección interna mutable | Retornar `unmodifiableList` o `List.copyOf` |
| Clase de solo datos con getters/setters y boilerplate manual | Candidata a `record` |
| Setters en objetos que representan valores de dominio | Los valores de dominio no deben mutar |
| `new ArrayList<>(existingList)` sin `List.copyOf` | `List.copyOf` es más expresivo y garantiza inmutabilidad |
