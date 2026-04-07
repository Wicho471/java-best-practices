---
title: design-error-handling
impact: HIGH
tags: errores, manejo-errores, optional, result, excepciones, flujo, diseño
---

## El manejo de errores no debe contaminar el flujo principal

El manejo de errores es una responsabilidad separada de la lógica de negocio. Cuando ambas coexisten en el mismo bloque de código, el resultado es un método que hace demasiado: implementa la lógica Y gestiona sus fallos.

La estrategia correcta depende de qué representa el "error": ¿es un caso de negocio válido, un bug del llamador o una falla de infraestructura?

---

## Tres situaciones, tres estrategias

| Situación | Estrategia |
|---|---|
| El valor puede o no existir — ambos casos son válidos | `Optional<T>` en el retorno |
| El argumento viola una precondición — es un bug | `throw` inmediato (`IllegalArgumentException`, `requireNonNull`) |
| La operación falló por razones externas (BD, red, etc.) | Excepción de dominio unchecked |

---

## Separar el manejo de errores del flujo de negocio

### Incorrecto — lógica y manejo de error entrelazados

```java
public class OrderService {

    /**
     * Procesa una orden de compra.
     */
    public String processOrder(int orderId, int customerId) {
        Order order = orderRepository.findById(orderId);
        if (order == null) {
            log.warn("Orden {} no encontrada", orderId);
            return "ERROR: orden no encontrada";
        }

        Customer customer = customerRepository.findById(customerId);
        if (customer == null) {
            log.warn("Cliente {} no encontrado", customerId);
            return "ERROR: cliente no encontrado";
        }

        if (!customer.isActive()) {
            return "ERROR: cliente inactivo";
        }

        try {
            paymentGateway.charge(customer, order.getTotal());
        } catch (Exception e) {
            log.error("Fallo al cobrar la orden {}", orderId, e);
            return "ERROR: fallo en el pago";
        }

        order.markAsProcessed();
        orderRepository.save(order);
        return "OK";
    }
}
```

El método mezcla búsqueda, validación, pago y persistencia con su propio manejo de errores. Retorna `String` para comunicar errores — el llamador debe parsear el string para saber qué ocurrió.

---

### Correcto — flujo limpio con excepciones de dominio

```java
public class OrderService {

    /**
     * Procesa una orden de compra.
     *
     * @param orderId    identificador de la orden
     * @param customerId identificador del cliente
     * @throws OrderNotFoundException    si la orden no existe
     * @throws CustomerNotFoundException si el cliente no existe
     * @throws InactiveCustomerException si el cliente no está activo
     * @throws PaymentFailedException    si el cobro no pudo completarse
     */
    public void processOrder(int orderId, int customerId) {
        Order    order    = findOrderOrThrow(orderId);
        Customer customer = findActiveCustomerOrThrow(customerId);

        chargeCustomer(customer, order);
        finalizeOrder(order);
    }

    private Order findOrderOrThrow(int orderId) {
        return orderRepository.findById(orderId)
            .orElseThrow(() -> new OrderNotFoundException(orderId));
    }

    private Customer findActiveCustomerOrThrow(int customerId) {
        Customer customer = customerRepository.findById(customerId)
            .orElseThrow(() -> new CustomerNotFoundException(customerId));

        if (!customer.isActive()) throw new InactiveCustomerException(customerId);
        return customer;
    }

    private void chargeCustomer(Customer customer, Order order) {
        try {
            paymentGateway.charge(customer, order.getTotal());
        } catch (GatewayException e) {
            throw new PaymentFailedException(order.getId(), e);
        }
    }

    private void finalizeOrder(Order order) {
        order.markAsProcessed();
        orderRepository.save(order);
    }
}
```

El método principal lee como una secuencia de pasos de negocio. Los errores se gestionan en los colaboradores privados y se propagan como excepciones con nombre. El llamador (controlador) decide cómo presentarlos.

---

## `Optional` para ausencias legítimas en retornos

Cuando un método puede no encontrar un resultado y eso **no es un error**, `Optional<T>` comunica esa posibilidad en la firma.

### Incorrecto — retornar `null` para ausencia

```java
// ❌ El llamador no sabe que puede recibir null sin leer el Javadoc
public User findByEmail(String email) {
    return userRepository.findByEmail(email);   // puede ser null
}

// El llamador olvida verificar:
User user = userService.findByEmail("ana@example.com");
user.getName();   // NullPointerException
```

### Correcto — `Optional` hace la posibilidad de ausencia explícita

```java
/**
 * Busca un usuario por su dirección de correo.
 *
 * @param email dirección de correo a buscar
 * @return el usuario encontrado, o vacío si no existe
 */
public Optional<User> findByEmail(String email) {
    return userRepository.findByEmail(email);
}

// El llamador está obligado por la API a manejar la ausencia:
userService.findByEmail("ana@example.com")
    .ifPresent(user -> dashboard.show(user));

// O con valor por defecto:
User user = userService.findByEmail("ana@example.com")
    .orElse(User.guest());

// O lanzando si la ausencia es inesperada en ese contexto:
User user = userService.findByEmail("ana@example.com")
    .orElseThrow(() -> new UserNotFoundException("ana@example.com"));
```

> **Regla**: `Optional` solo en **valores de retorno**. No como parámetro de método ni como campo de clase — en esos casos hay mejores alternativas.

---

## No usar `Optional` como parámetro

```java
// ❌ Optional como parámetro obliga al llamador a envolver su valor
public void createReport(Optional<String> title) { ... }

// El llamador:
createReport(Optional.of("Reporte mensual"));
createReport(Optional.empty());    // raro — ¿por qué no pasar null directamente?

// ✅ Sobrecargar el método o usar un valor por defecto
public void createReport() {
    createReport("Reporte sin título");
}

public void createReport(String title) {
    Objects.requireNonNull(title, "El título no puede ser nulo");
    // ...
}
```

---

## No mezclar niveles de error en el mismo `catch`

Un bloque `catch` debe manejar **un tipo de falla**. Agrupar errores de distintos dominios en el mismo `catch` obliga a tomar la misma acción para problemas que tienen distintas causas y soluciones.

```java
// ❌ Un solo catch para errores de parseo y de escritura — acción uniforme imposible
try {
    String content = parseFile(path);
    writeToDatabase(content);
} catch (Exception e) {
    log.error("Algo falló: " + e.getMessage());
}

// ✅ Cada tipo de error con su manejo específico
try {
    String content = parseFile(path);
    writeToDatabase(content);
} catch (FileParseException e) {
    log.error("Formato de archivo inválido en {}: {}", path, e.getMessage());
    notifyDataTeam(path, e);
} catch (DatabaseWriteException e) {
    log.error("No se pudo persistir el contenido de {}: {}", path, e.getMessage());
    scheduleRetry(path);
}
```

---

## Señales de violación

| Señal | Descripción |
|---|---|
| Método retorna `String` o código de error en vez de lanzar | Usar excepciones de dominio |
| `null` como señal de "no encontrado" en retornos | Usar `Optional<T>` |
| `Optional` como parámetro de método | Sobrecargar o usar valor por defecto |
| `catch (Exception e)` que mezcla errores de distintos dominios | Separar en bloques catch específicos |
| Lógica de negocio y manejo de error en el mismo método largo | Extraer el manejo a métodos colaboradores |
| `if (result == null)` después de llamar a un servicio | El servicio debería retornar `Optional` o lanzar |
