---
title: design-yagni
impact: MEDIUM
tags: yagni, simplicidad, sobreingenieria, diseño, requisitos
---

## Implementa lo que el problema de hoy exige, no el de mañana imaginado

YAGNI (*You Aren't Gonna Need It*) establece que no se debe escribir código para funcionalidades que no están en los requisitos actuales. El código especulativo —escrito "por si acaso se necesita en el futuro"— tiene un costo real e inmediato: hay que leerlo, mantenerlo, testearlo y trabajar alrededor de él, aunque nunca se use.

El futuro imaginado raramente coincide con el futuro real. Cuando llegue ese requisito, el contexto habrá cambiado y probablemente el código especulativo necesite ser reescrito de todas formas.

---

### Incorrecto — abstracciones para requisitos que no existen

El requisito actual es calcular el precio de un producto con descuento fijo del 10%.

```java
// ❌ Se anticipa que habrá múltiples estrategias de descuento
public interface DiscountStrategy {
    double apply(double price);
}

public class FixedDiscountStrategy implements DiscountStrategy {
    private final double percentage;

    public FixedDiscountStrategy(double percentage) {
        this.percentage = percentage;
    }

    @Override
    public double apply(double price) {
        return price * (1 - percentage);
    }
}

public class DiscountStrategyFactory {
    public DiscountStrategy create(String type) {
        if (type.equals("FIXED")) return new FixedDiscountStrategy(0.10);
        throw new IllegalArgumentException("Tipo desconocido: " + type);
    }
}

public class PriceCalculator {
    private final DiscountStrategyFactory factory;

    public double calculate(double price, String discountType) {
        return factory.create(discountType).apply(price);
    }
}
```

Cuatro clases para un descuento fijo del 10%. El requisito era una multiplicación.

---

### Correcto — solo lo que el problema actual exige

```java
/**
 * Calcula el precio final de un producto aplicando el descuento estándar.
 *
 * @param price precio base del producto
 * @return precio con el 10% de descuento aplicado
 */
public double calculateDiscountedPrice(double price) {
    return price * 0.90;
}
```

Cuando llegue el requisito de múltiples tipos de descuento, se refactoriza con contexto real. Ese momento nunca llega si solo hay un tipo.

---

### Incorrecto — parámetros para casos que no se usan

```java
/**
 * Busca usuarios según los filtros proporcionados.
 *
 * @param name      nombre a buscar, puede ser nulo
 * @param email     email a buscar, puede ser nulo
 * @param role      rol a filtrar, puede ser nulo
 * @param startDate fecha de inicio, puede ser nula
 * @param endDate   fecha de fin, puede ser nula
 * @param isActive  estado activo, puede ser nulo
 * @param sortBy    campo de ordenamiento, puede ser nulo
 * @param sortDir   dirección de ordenamiento, puede ser nula
 */
public List<User> findUsers(String name, String email, String role,
                            LocalDate startDate, LocalDate endDate,
                            Boolean isActive, String sortBy, String sortDir) {
    // El requisito actual solo usa name e isActive.
    // Los demás parámetros se agregaron "para cuando se necesiten".
}
```

La firma creció por anticipación. Hoy solo se usan dos parámetros. Los otros seis deben mantenerse, documentarse y considerarse en los tests.

---

### Correcto — firma que refleja el requisito actual

```java
/**
 * Busca usuarios por nombre con filtro de estado activo.
 *
 * @param name     nombre parcial a buscar
 * @param isActive si es {@code true}, retorna solo usuarios activos
 * @return lista de usuarios que coinciden con los criterios
 */
public List<User> findUsers(String name, boolean isActive) {
    // implementación directa del requisito actual
}
```

Cuando el requisito de filtrar por fecha llegue, se agrega. Con contexto real, la firma correcta será más clara que cualquier suposición de hoy.

---

### Incorrecto — campos en entidades para datos futuros

```java
public class Product {

    private String name;
    private double price;

    // ❌ Campos agregados "por si acaso se necesitan"
    private String barcode;
    private String qrCode;
    private String supplier;
    private String warehouseLocation;
    private Integer reorderPoint;
    private Boolean isFeatured;
    private String seoTitle;
    private String seoDescription;
}
```

### Correcto — la entidad modela solo lo que el sistema actual gestiona

```java
/**
 * Representa un producto del catálogo.
 */
public class Product {

    private String name;
    private double price;
    private String category;
}
```

---

### La línea entre YAGNI y diseño responsable

YAGNI no significa ignorar el diseño. Significa no implementar funcionalidad. Hay una diferencia entre los dos:

| Acción | ¿Es YAGNI? |
|---|---|
| Crear una interfaz para un servicio aunque hoy solo hay una implementación | No — facilita tests y cumple DIP |
| Crear una segunda implementación que nadie usa | Sí — es funcionalidad especulativa |
| Escribir un método `exportToPdf()` que nadie pidió | Sí |
| Diseñar la clase para que sea fácil agregar `exportToPdf()` después | No — es buen diseño, no código extra |
| Agregar un campo `futureReserved` en una entidad | Sí |

La estructura del código puede estar preparada para crecer. El código en sí debe existir solo cuando hay un requisito que lo justifica.
