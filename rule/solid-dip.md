---
title: solid-dip
impact: HIGH
tags: solid, dip, inyeccion-dependencias, abstracciones, acoplamiento
---

## Depender de abstracciones, no de implementaciones concretas

Las clases de alto nivel —las que contienen la lógica de negocio— no deben conocer ni instanciar directamente las clases de bajo nivel —las que hacen el trabajo técnico como persistencia, envío de emails o llamadas a APIs externas—. Ambas deben depender de una abstracción (interfaz) que las desacopla.

Cuando una clase construye sus propias dependencias con `new`, está acoplada a una implementación específica. Cambiar esa implementación obliga a modificar la clase de negocio, que no debería importarle cómo se hace el trabajo técnico.

---

### Incorrecto — la clase de negocio instancia su dependencia

```java
public class OrderService {

    // ❌ Acoplado a la implementación concreta: si cambia la BD, cambia OrderService
    private final MySqlOrderRepository repository = new MySqlOrderRepository();

    /**
     * Guarda una orden en el sistema.
     *
     * @param order la orden a persistir
     */
    public void placeOrder(Order order) {
        repository.save(order);
    }
}
```

`OrderService` sabe que existe `MySqlOrderRepository`. Si mañana se migra a PostgreSQL o se necesita un repositorio en memoria para tests, hay que modificar `OrderService`.

---

### Correcto — depender de la abstracción

```java
/**
 * Contrato de persistencia para órdenes.
 */
public interface OrderRepository {

    /**
     * Persiste una orden en el almacenamiento configurado.
     *
     * @param order orden a guardar
     */
    void save(Order order);

    /**
     * Busca una orden por su identificador.
     *
     * @param id identificador de la orden
     * @return la orden encontrada, o vacío si no existe
     */
    Optional<Order> findById(int id);
}

/**
 * Implementación de persistencia con base de datos relacional.
 */
public class SqlOrderRepository implements OrderRepository {

    @Override
    public void save(Order order) {
        System.out.println("Guardando en BD: " + order);
    }

    @Override
    public Optional<Order> findById(int id) {
        return Optional.empty();
    }
}

/**
 * Gestiona el ciclo de vida de las órdenes de compra.
 */
public class OrderService {

    private final OrderRepository repository;

    /**
     * Construye el servicio con el repositorio a utilizar.
     *
     * @param repository implementación de persistencia de órdenes
     */
    public OrderService(OrderRepository repository) {
        this.repository = repository;
    }

    /**
     * Registra una nueva orden en el sistema.
     *
     * @param order orden a registrar
     */
    public void placeOrder(Order order) {
        repository.save(order);
    }
}
```

`OrderService` solo conoce `OrderRepository`. La implementación concreta se inyecta desde afuera. Cambiar de `SqlOrderRepository` a cualquier otra implementación no toca `OrderService`.

---

### DIP en tests — la abstracción habilita el mock

El beneficio más tangible de DIP en el día a día es la capacidad de reemplazar implementaciones reales por mocks en los tests sin modificar nada en la clase bajo prueba:

```java
// ✅ En tests: se inyecta un repositorio en memoria, no la BD real
public class InMemoryOrderRepository implements OrderRepository {

    private final List<Order> store = new ArrayList<>();

    @Override
    public void save(Order order) {
        store.add(order);
    }

    @Override
    public Optional<Order> findById(int id) {
        return store.stream()
                .filter(o -> o.getId() == id)
                .findFirst();
    }
}

// El servicio se prueba con la implementación en memoria, sin BD
OrderRepository repository = new InMemoryOrderRepository();
OrderService service = new OrderService(repository);
service.placeOrder(new Order(1, "Laptop"));
```

---

### DIP en múltiples capas

DIP aplica en cada frontera entre capas. No solo entre servicio y repositorio:

```java
/**
 * Contrato para el envío de notificaciones.
 */
public interface NotificationSender {

    /**
     * Envía una notificación al destinatario indicado.
     *
     * @param recipient destinatario
     * @param message   contenido del mensaje
     */
    void send(String recipient, String message);
}

// Implementación real
public class EmailNotificationSender implements NotificationSender {
    @Override
    public void send(String recipient, String message) {
        System.out.println("Email a " + recipient + ": " + message);
    }
}

// Implementación alternativa sin cambiar el servicio
public class SmsNotificationSender implements NotificationSender {
    @Override
    public void send(String recipient, String message) {
        System.out.println("SMS a " + recipient + ": " + message);
    }
}

/**
 * Procesa el registro de nuevos usuarios.
 */
public class UserRegistrationService {

    private final UserRepository userRepository;
    private final NotificationSender notificationSender;

    /**
     * Construye el servicio con sus dependencias.
     *
     * @param userRepository      repositorio de usuarios
     * @param notificationSender  canal de notificación a usar
     */
    public UserRegistrationService(UserRepository userRepository,
                                   NotificationSender notificationSender) {
        this.userRepository      = userRepository;
        this.notificationSender  = notificationSender;
    }

    /**
     * Registra un usuario y le envía una notificación de bienvenida.
     *
     * @param user usuario a registrar
     */
    public void register(User user) {
        userRepository.save(user);
        notificationSender.send(user.getEmail(), "Bienvenido al sistema");
    }
}
```

---

### Señales de violación

| Señal | Descripción |
|---|---|
| `new ConcreteClass()` dentro de una clase de negocio | La clase construye su propia dependencia |
| `import` de una clase concreta de infraestructura en una clase de dominio | Acoplamiento directo entre capas |
| Imposible escribir un test sin levantar una BD o un servidor | Las dependencias no son sustituibles |
| Cambiar la tecnología de persistencia requiere editar servicios | La lógica de negocio conoce los detalles técnicos |
