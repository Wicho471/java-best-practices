---
title: java-collections
impact: HIGH
tags: colecciones, list, set, map, inmutabilidad, encapsulamiento, java
---

## Elige la colección que expresa la intención, no la más familiar

`ArrayList` no es la respuesta correcta a todo. Elegir la colección equivocada comunica una intención incorrecta, permite operaciones que no deberían existir y crea bugs difíciles de detectar.

---

## Guía de selección

| Si necesitas... | Usa |
|---|---|
| Orden de inserción y acceso por índice | `List<T>` → `ArrayList` |
| Sin duplicados, sin orden importa | `Set<T>` → `HashSet` |
| Sin duplicados, con orden de inserción | `Set<T>` → `LinkedHashSet` |
| Sin duplicados, ordenado naturalmente | `Set<T>` → `TreeSet` |
| Pares clave-valor, acceso rápido por clave | `Map<K,V>` → `HashMap` |
| Pares clave-valor, con orden de inserción | `Map<K,V>` → `LinkedHashMap` |
| Pares clave-valor, ordenados por clave | `Map<K,V>` → `TreeMap` |
| Cola FIFO | `Queue<T>` → `ArrayDeque` |
| Pila LIFO | `Deque<T>` → `ArrayDeque` |

---

### Incorrecto — usar `List` cuando la semántica es "sin duplicados"

```java
// ❌ Lista de roles: ¿puede un usuario tener el mismo rol dos veces?
public class User {
    private List<String> roles = new ArrayList<>();

    public void addRole(String role) {
        roles.add(role);    // "ADMIN" puede agregarse múltiples veces
    }
}
```

### Correcto — `Set` cuando los duplicados no tienen sentido

```java
public class User {

    private final Set<String> roles = new HashSet<>();

    /**
     * Asigna un rol al usuario. Si el rol ya existe, no tiene efecto.
     *
     * @param role rol a asignar
     */
    public void addRole(String role) {
        roles.add(role);    // sin duplicados por diseño
    }

    /**
     * Retorna los roles del usuario como una vista no modificable.
     *
     * @return roles asignados
     */
    public Set<String> getRoles() {
        return Collections.unmodifiableSet(roles);
    }
}
```

---

## No exponer colecciones mutables desde getters

Retornar la referencia interna de una colección rompe el encapsulamiento: el llamador puede modificar el estado interno del objeto sin que la clase lo sepa.

### Incorrecto — retornar la referencia interna

```java
public class ShoppingCart {

    private final List<CartItem> items = new ArrayList<>();

    // ❌ El llamador puede hacer items.clear() o items.add(...) directamente
    public List<CartItem> getItems() {
        return items;
    }
}

// Fuera de ShoppingCart:
cart.getItems().clear();    // modifica el estado interno sin pasar por la clase
```

### Correcto — retornar una vista no modificable o una copia

```java
public class ShoppingCart {

    private final List<CartItem> items = new ArrayList<>();

    /**
     * Retorna los ítems del carrito como una vista de solo lectura.
     *
     * @return lista no modificable de ítems
     */
    public List<CartItem> getItems() {
        return Collections.unmodifiableList(items);
    }

    /**
     * Agrega un ítem al carrito.
     *
     * @param item ítem a agregar
     */
    public void addItem(CartItem item) {
        Objects.requireNonNull(item, "El ítem no puede ser nulo");
        items.add(item);
    }
}
```

---

## Colecciones inmutables con factory methods (Java 9+)

Para colecciones que se crean una vez y no cambian, los factory methods son más expresivos y seguros que `new ArrayList<>()` seguido de `add()`.

```java
// ❌ Verboso y mutable cuando no debería serlo
List<String> countries = new ArrayList<>();
countries.add("México");
countries.add("Argentina");
countries.add("Colombia");

// ✅ Inmutable desde su creación — intención clara
List<String> countries = List.of("México", "Argentina", "Colombia");
Set<String> currencies  = Set.of("MXN", "ARS", "COP");
Map<String, Integer> codes = Map.of("MX", 52, "AR", 54, "CO", 57);
```

> `List.of()`, `Set.of()` y `Map.of()` lanzan `UnsupportedOperationException` si se intenta modificarlos. Son inmutables, no solo no-modificables.

### Cuándo usar `List.copyOf()` en lugar de `List.of()`

```java
// Si recibes una lista del exterior y quieres una copia inmutable:
public class Report {

    private final List<String> lines;

    public Report(List<String> lines) {
        this.lines = List.copyOf(lines);    // copia inmutable — no depende de la original
    }

    public List<String> getLines() {
        return lines;    // ya es inmutable, no necesita unmodifiableList
    }
}
```

---

## Inicializar con tipo de interfaz, no de implementación

Declarar con la interfaz permite cambiar la implementación sin afectar al código que usa la variable.

```java
// ❌ Acoplado a la implementación concreta
ArrayList<User> users = new ArrayList<>();
HashMap<String, Integer> scores = new HashMap<>();

// ✅ Declara con la interfaz — implementación como detalle
List<User> users       = new ArrayList<>();
Map<String, Integer> scores = new HashMap<>();
```

---

## Operaciones comunes sin antipatrones

### Incorrecto — verificar existencia con `indexOf`

```java
// ❌ indexOf retorna -1 si no existe — intención poco clara
if (users.indexOf(user) != -1) { ... }
```

### Correcto

```java
// ✅
if (users.contains(user)) { ... }
```

---

### Incorrecto — iterar con índice cuando no se necesita el índice

```java
// ❌ Verboso y propenso a errores de índice
for (int i = 0; i < items.size(); i++) {
    process(items.get(i));
}
```

### Correcto

```java
// ✅ For-each cuando no se usa el índice
for (CartItem item : items) {
    process(item);
}

// ✅ Stream cuando se encadena con filtros o transformaciones
items.stream()
     .filter(CartItem::isAvailable)
     .forEach(this::process);
```

---

### Incorrecto — usar `HashMap` para contar sin `getOrDefault`

```java
// ❌ Lanzará NullPointerException si la clave no existe
Map<String, Integer> counts = new HashMap<>();
for (String word : words) {
    counts.put(word, counts.get(word) + 1);
}
```

### Correcto

```java
Map<String, Integer> counts = new HashMap<>();
for (String word : words) {
    counts.put(word, counts.getOrDefault(word, 0) + 1);
}

// ✅ O con merge — más expresivo
for (String word : words) {
    counts.merge(word, 1, Integer::sum);
}
```

---

## Señales de violación

| Señal | Descripción |
|---|---|
| `List` donde los duplicados no tienen sentido | Usar `Set` |
| Getter que retorna la referencia interna de una colección | Retornar `unmodifiableList` o copia |
| `new ArrayList<>()` para una colección que no cambiará | Usar `List.of()` |
| Variable declarada como `ArrayList` en vez de `List` | Declarar con la interfaz |
| `indexOf(x) != -1` para verificar existencia | Usar `contains(x)` |
| `map.get(key)` sin verificar nulo | Usar `getOrDefault` o `computeIfAbsent` |
