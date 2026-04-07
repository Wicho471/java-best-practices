---
title: design-composition-over-inheritance
impact: HIGH
tags: diseño, composicion, herencia, acoplamiento, flexibilidad
---

## "Tiene un" es más flexible que "Es un"

La herencia de clases crea una de las formas más fuertes de acoplamiento en orientación a objetos: la subclase depende de los detalles internos de su padre, hereda todo su comportamiento —lo necesite o no— y cualquier cambio en la clase base impacta a todas sus hijas.

La composición construye comportamiento complejo ensamblando objetos más simples. En lugar de que una clase *sea* algo, *tiene* los colaboradores que necesita para hacer su trabajo.

La regla práctica: **usa herencia solo cuando la relación "es un" es genuina e invariable**. Cuando la relación es "actúa como", "puede hacer" o "usa", usa composición o interfaces.

---

### Incorrecto — herencia para reutilizar código

El objetivo es reutilizar la lógica de logging y persistencia. Se usa herencia como atajo.

```java
public class BaseService {

    protected void log(String message) {
        System.out.println("[LOG] " + message);
    }

    protected void save(Object entity) {
        System.out.println("Guardando: " + entity);
    }
}

public class UserService extends BaseService {

    public void createUser(String name) {
        log("Creando usuario: " + name);
        save(new User(name));
    }
}

public class OrderService extends BaseService {

    public void createOrder(String product) {
        log("Creando orden: " + product);
        save(new Order(product));
    }
}
```

`UserService` y `OrderService` no *son* `BaseService`. Heredan de ella solo para reutilizar dos métodos. Si `BaseService` agrega un método o cambia de comportamiento, ambas subclases se ven afectadas aunque no lo necesiten.

---

### Correcto — composición con colaboradores inyectados

```java
/**
 * Registra eventos del sistema.
 */
public class Logger {

    /**
     * Emite un mensaje informativo.
     *
     * @param message mensaje a registrar
     */
    public void log(String message) {
        System.out.println("[LOG] " + message);
    }
}

/**
 * Persiste entidades en el almacenamiento configurado.
 */
public class Repository {

    /**
     * Guarda una entidad.
     *
     * @param entity entidad a persistir
     */
    public void save(Object entity) {
        System.out.println("Guardando: " + entity);
    }
}

/**
 * Gestiona la creación y ciclo de vida de usuarios.
 */
public class UserService {

    private final Logger logger;
    private final Repository repository;

    /**
     * Construye el servicio con sus colaboradores.
     *
     * @param logger     registrador de eventos
     * @param repository repositorio de persistencia
     */
    public UserService(Logger logger, Repository repository) {
        this.logger     = logger;
        this.repository = repository;
    }

    /**
     * Crea un nuevo usuario en el sistema.
     *
     * @param name nombre del usuario
     */
    public void createUser(String name) {
        logger.log("Creando usuario: " + name);
        repository.save(new User(name));
    }
}
```

`UserService` *tiene* un logger y un repositorio. No *es* ninguno de los dos. Cada colaborador puede cambiar, ser reemplazado o mockeado de forma independiente.

---

### Incorrecto — herencia que rompe encapsulamiento

La herencia expone los internos de la clase padre a la hija. Las subclases frecuentemente dependen de detalles de implementación que se suponen privados.

```java
public class Stack<T> extends ArrayList<T> {

    /**
     * Apila un elemento.
     *
     * @param element elemento a apilar
     */
    public void push(T element) {
        add(element);
    }

    /**
     * Desapila el elemento superior.
     *
     * @return elemento removido
     */
    public T pop() {
        return remove(size() - 1);
    }
}
```

`Stack` hereda de `ArrayList` para reutilizar almacenamiento, pero un `Stack` no *es* una `ArrayList`. El problema: como `Stack` extiende `ArrayList`, quien tenga una referencia de tipo `ArrayList` puede llamar `add()`, `remove(0)` o `clear()` directamente, rompiendo las invariantes de la pila.

---

### Correcto — composición que protege las invariantes

```java
/**
 * Estructura de datos que opera bajo el principio LIFO.
 *
 * @param <T> tipo de elementos almacenados
 */
public class Stack<T> {

    private final List<T> elements = new ArrayList<>();

    /**
     * Apila un elemento en la cima.
     *
     * @param element elemento a agregar
     */
    public void push(T element) {
        elements.add(element);
    }

    /**
     * Retira y retorna el elemento en la cima.
     *
     * @return elemento superior
     * @throws NoSuchElementException si la pila está vacía
     */
    public T pop() {
        if (elements.isEmpty()) throw new NoSuchElementException("La pila está vacía");
        return elements.remove(elements.size() - 1);
    }

    /**
     * Retorna el elemento en la cima sin retirarlo.
     *
     * @return elemento superior
     * @throws NoSuchElementException si la pila está vacía
     */
    public T peek() {
        if (elements.isEmpty()) throw new NoSuchElementException("La pila está vacía");
        return elements.get(elements.size() - 1);
    }

    /**
     * Indica si la pila no contiene elementos.
     *
     * @return {@code true} si está vacía
     */
    public boolean isEmpty() {
        return elements.isEmpty();
    }
}
```

`ArrayList` es un detalle de implementación interno. Nadie puede violarlo desde afuera.

---

### Cuándo sí usar herencia

La herencia es apropiada cuando la relación "es un" es genuina, estable y el comportamiento heredado es realmente compartido:

| Situación | Herencia apropiada |
|---|---|
| `Circle` y `Rectangle` extienden `Shape` | ✅ Ambos *son* formas geométricas |
| `Dog` y `Cat` extienden `Animal` | ✅ Ambos *son* animales con comportamiento común real |
| `AdminUser` extiende `User` para reutilizar campos | ⚠️ Evaluar: ¿los roles no serían un campo? |
| `EmailService` extiende `BaseService` para logging | ❌ No es un `BaseService`; usa composición |
| `Stack` extiende `ArrayList` para almacenamiento | ❌ No es una lista; usa composición |

---

### Señales de que la herencia es incorrecta

| Señal | Descripción |
|---|---|
| La subclase sobreescribe y vacía métodos del padre | El comportamiento heredado no aplica |
| Se hereda solo para reutilizar un par de métodos | El motivo es conveniencia, no relación conceptual |
| La jerarquía tiene más de 2-3 niveles de profundidad | Indica rigidez creciente |
| Cambiar la clase base rompe subclases que no usan lo cambiado | El acoplamiento es demasiado fuerte |
