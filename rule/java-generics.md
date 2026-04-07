---
title: java-generics
impact: HIGH
tags: generics, raw-types, wildcards, pecs, type-safety, ClassCastException, java
---

## Nunca uses Raw Types — el compilador te advierte, el runtime te cobra

Un **Raw Type** es usar una clase genérica sin su parámetro de tipo (ej. `List` en lugar de `List<String>`). Al hacerlo, le dices al compilador que descarte toda verificación de tipos sobre esa variable. El código compila, pero el error se traslada al runtime en forma de `ClassCastException`.

---

## Por qué ocurre el `ClassCastException`

Internamente, Java borra los parámetros genéricos en tiempo de compilación (**type erasure**). Una `List<String>` y una `List<Integer>` son el mismo `List` en bytecode. El compilador inserta casts automáticos en los puntos de lectura. Si usas Raw Types, esos casts pueden fallar porque el compilador ya no puede garantizar la consistencia.

```java
// ❌ Raw Type — el compilador emite un warning "unchecked", no un error
List numbers = new ArrayList();
numbers.add(42);
numbers.add("no soy un número");   // el compilador lo permite sin queja

for (Object obj : numbers) {
    Integer n = (Integer) obj;      // ✅ primer elemento: ok
                                    // 💥 segundo elemento: ClassCastException en runtime
}
```

```java
// ✅ Con tipo explícito — el error se detecta en compilación, no en runtime
List<Integer> numbers = new ArrayList<>();
numbers.add(42);
numbers.add("no soy un número");   // ❌ error de compilación — detectado antes de ejecutar
```

---

## Raw Types heredados de APIs antiguas

El caso más frecuente en código real: recibir un objeto sin tipo desde una API pre-generics (pre Java 5) o una librería sin soporte genérico.

### Incorrecto — propagar el Raw Type hacia adentro

```java
// ❌ Se pierde la seguridad de tipos al asignar directo
@SuppressWarnings("unchecked")
public List<User> parseUsers(Object rawData) {
    List users = (List) rawData;    // Raw Type — cualquier elemento puede entrar
    return users;                   // retornas List<User> pero podrías tener cualquier cosa adentro
}
```

### Correcto — validar y castear elemento a elemento

```java
// ✅ Verificar antes de confiar — nunca castear la lista entera a un tipo parametrizado
public List<User> parseUsers(Object rawData) {
    if (!(rawData instanceof List<?>)) {
        throw new IllegalArgumentException("Se esperaba una lista, se recibió: " + rawData.getClass());
    }

    List<?> rawList = (List<?>) rawData;
    List<User> result = new ArrayList<>(rawList.size());

    for (Object element : rawList) {
        if (!(element instanceof User user)) {
            throw new IllegalArgumentException("Elemento inválido en la lista: " + element.getClass());
        }
        result.add(user);
    }

    return result;
}
```

> Nunca hagas `(List<User>) rawList` directamente. El cast se compila sin error (por type erasure), pero no valida los elementos. El `ClassCastException` aparecerá después, en el sitio de uso, no aquí.

---

## Raw Types en `instanceof` — excepción válida

El único lugar donde un Raw Type con comodín es correcto e inevitable es en `instanceof`, porque los genéricos no participan en la verificación de tipos en runtime.

```java
// ✅ Correcto y necesario — instanceof no puede verificar parámetros genéricos
if (obj instanceof List<?> list) {
    // list es List<?> — seguro para leer como Object, unsafe para asumir el elemento
}

// ❌ Incorrecto — error de compilación: cannot perform instanceof check against parameterized type
if (obj instanceof List<String> list) { }
```

---

## Regla PECS para comodines `<?>`

Cuando diseñas métodos que trabajan con colecciones genéricas y necesitas flexibilidad de tipo, usa la regla **PECS: Producer Extends, Consumer Super**.

| Rol de la colección | Comodín a usar | Puedes... |
|---|---|---|
| Produce elementos (solo lees de ella) | `? extends T` | leer como `T`, no escribir |
| Consume elementos (solo escribes en ella) | `? super T` | escribir `T`, leer como `Object` |
| Ambos roles o tipo exacto necesario | `T` sin comodín | leer y escribir |

### Producer Extends — lees desde la colección

```java
// ❌ Demasiado restrictivo — solo acepta List<Number>, no List<Integer> ni List<Double>
public double sum(List<Number> numbers) {
    double total = 0;
    for (Number n : numbers) {
        total += n.doubleValue();
    }
    return total;
}

// ✅ Producer Extends — la lista produce Numbers hacia el método
// Acepta List<Number>, List<Integer>, List<Double>, List<Long>...
public double sum(List<? extends Number> numbers) {
    double total = 0;
    for (Number n : numbers) {     // lees como Number — seguro
        total += n.doubleValue();
    }
    return total;
    // numbers.add(1.5);           // ❌ no puedes escribir — el compilador lo impide
}
```

### Consumer Super — escribes hacia la colección

```java
// ✅ Consumer Super — la colección consume Integers desde el método
// Acepta List<Integer>, List<Number>, List<Object>
public void fillWithDefaults(List<? super Integer> target, int count) {
    for (int i = 0; i < count; i++) {
        target.add(0);             // escribes Integer — seguro
    }
    // Integer x = target.get(0); // ❌ no puedes leer como Integer — solo como Object
}
```

### Sin comodín — necesitas leer y escribir

```java
// ✅ Tipo exacto cuando el método lee y escribe en la misma colección
public void swap(List<String> list, int i, int j) {
    String temp = list.get(i);    // lees
    list.set(i, list.get(j));
    list.set(j, temp);            // escribes
}
```

---

## `<?>` vs `<Object>` — no son equivalentes

```java
// List<Object> solo acepta listas declaradas como List<Object>
public void printAll(List<Object> list) { ... }

List<String> strings = List.of("a", "b");
printAll(strings);    // ❌ error de compilación — List<String> no es List<Object>

// List<?> acepta cualquier List parametrizada
public void printAll(List<?> list) {
    for (Object o : list) {       // lees como Object
        System.out.println(o);
    }
}

printAll(strings);    // ✅ funciona
```

> `List<?>` significa "una lista de algún tipo desconocido". Puedes iterar sus elementos como `Object`, pero no puedes agregarle nada (excepto `null`).

---

## Señales de violación

| Señal | Descripción |
|---|---|
| `List`, `Map`, `Set` sin parámetro de tipo | Siempre parametrizar |
| Warning del compilador: `unchecked cast` o `unchecked call` | Resolver, no suprimir con `@SuppressWarnings` sin entender el porqué |
| Cast directo `(List<Foo>) someRawList` | Validar elemento a elemento |
| `List<Object>` como parámetro de método que no escribe | Reemplazar con `List<?>` o `List<? extends T>` |
| `ClassCastException` al leer de una colección | Rastrear el Raw Type que la originó |
