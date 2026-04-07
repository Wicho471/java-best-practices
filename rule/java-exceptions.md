---
title: java-exceptions
impact: HIGH
tags: excepciones, errores, checked, unchecked, manejo-errores, robustez
---

## Las excepciones comunican contratos rotos, no flujos de negocio

Una excepción representa una situación que el llamador no puede anticipar o recuperar fácilmente por sí solo. No son mecanismos de control de flujo: usarlas para casos normales de negocio (un usuario no encontrado, un campo vacío) hace el código más lento, más difícil de leer y oculta la intención real del método.

---

## Checked vs. Unchecked: cuándo usar cada una

| Tipo | Cuándo usarla | Ejemplos |
|---|---|---|
| **Checked** (`extends Exception`) | El llamador puede y debe recuperarse de ella en tiempo de compilación | `IOException`, `SQLException`, excepciones de integración externa |
| **Unchecked** (`extends RuntimeException`) | Error de programación o precondición violada que no debería ocurrir en producción | `IllegalArgumentException`, `NullPointerException`, `IllegalStateException` |

En aplicaciones modernas con Spring Boot, **la regla general es preferir unchecked**. Las checked exceptions contaminan las firmas de todos los métodos intermedios que no saben qué hacer con ellas.

---

### Incorrecto — checked exception donde RuntimeException es más apropiada

```java
// ❌ Obliga a todos los llamadores a declarar o envolver la excepción
public class UserService {

    public User findById(int id) throws UserNotFoundException {
        User user = repository.find(id);
        if (user == null) throw new UserNotFoundException("Usuario no encontrado: " + id);
        return user;
    }
}

// El controlador se ve forzado a manejarla aunque no tiene nada útil que hacer
public class UserController {

    public void show(int id) throws UserNotFoundException {   // ← se propaga sin valor
        User user = userService.findById(id);
        System.out.println(user.getName());
    }
}
```

### Correcto — excepción de dominio unchecked

```java
/**
 * Se lanza cuando se busca un usuario que no existe en el sistema.
 * Extiende RuntimeException para no contaminar las firmas intermedias.
 */
public class UserNotFoundException extends RuntimeException {

    /**
     * @param userId identificador del usuario no encontrado
     */
    public UserNotFoundException(int userId) {
        super("Usuario no encontrado con id: " + userId);
    }
}

public class UserService {

    /**
     * Busca un usuario por su identificador.
     *
     * @param id identificador del usuario
     * @return usuario encontrado
     * @throws UserNotFoundException si no existe un usuario con ese id
     */
    public User findById(int id) {
        User user = repository.find(id);
        if (user == null) throw new UserNotFoundException(id);
        return user;
    }
}
```

---

## Crear excepciones propias de dominio

Cuando la excepción representa un concepto del dominio, debe tener su propio nombre. Lanzar `RuntimeException("algo salió mal")` no ayuda al llamador a entender qué ocurrió ni a loggear correctamente.

### Nomenclatura correcta

El nombre debe describir **qué ocurrió**, no cómo reaccionar:

```java
// ✅ Nombres que describen el hecho
public class InsufficientFundsException extends RuntimeException { ... }
public class OrderAlreadyShippedException extends RuntimeException { ... }
public class InvalidCouponCodeException extends RuntimeException { ... }
public class ProductOutOfStockException extends RuntimeException { ... }

// ❌ Nombres genéricos que no aportan contexto de dominio
public class ServiceException extends RuntimeException { ... }
public class AppException extends RuntimeException { ... }
public class GeneralException extends RuntimeException { ... }
```

### Estructura mínima de una excepción de dominio

```java
/**
 * Se lanza cuando una transferencia no puede completarse por fondos insuficientes.
 */
public class InsufficientFundsException extends RuntimeException {

    private final double available;
    private final double required;

    /**
     * @param available saldo disponible en la cuenta de origen
     * @param required  monto requerido para la transferencia
     */
    public InsufficientFundsException(double available, double required) {
        super(String.format(
            "Fondos insuficientes: disponible=%.2f, requerido=%.2f", available, required
        ));
        this.available = available;
        this.required  = required;
    }

    public double getAvailable() { return available; }
    public double getRequired()  { return required; }
}
```

Incluir datos relevantes como campos permite al manejador de errores loggear o responder con detalle sin parsear el mensaje de texto.

---

## Antipatrones comunes

### Incorrecto — atrapar `Exception` genérico

```java
// ❌ Silencia errores reales como NullPointerException o OutOfMemoryError
try {
    processPayment(order);
} catch (Exception e) {
    System.out.println("Algo salió mal");
}
```

### Correcto — atrapar solo lo que se puede manejar

```java
try {
    processPayment(order);
} catch (PaymentGatewayException e) {
    log.error("Fallo en la pasarela de pago para orden {}: {}", order.getId(), e.getMessage());
    notifyAdminTeam(order);
}
```

---

### Incorrecto — silenciar la excepción con bloque vacío

```java
// ❌ El error desaparece sin dejar rastro — debugging imposible
try {
    sendEmail(user);
} catch (EmailException e) {
    // no hacer nada
}
```

### Correcto — al menos loggear

```java
try {
    sendEmail(user);
} catch (EmailException e) {
    log.warn("No se pudo enviar email al usuario {}: {}", user.getId(), e.getMessage());
    // Si el email no es crítico, continuar; si lo es, relanzar o lanzar excepción de dominio
}
```

---

### Incorrecto — usar excepciones como control de flujo

```java
// ❌ Las excepciones tienen un costo de rendimiento y ocultan la intención
public boolean isUserRegistered(String email) {
    try {
        userService.findByEmail(email);
        return true;
    } catch (UserNotFoundException e) {
        return false;
    }
}
```

### Correcto — usar `Optional` o un método de consulta explícito

```java
// ✅ La intención es clara y no tiene costo de excepción
public boolean isUserRegistered(String email) {
    return userRepository.existsByEmail(email);
}

// ✅ O con Optional si el servicio ya lo retorna
public boolean isUserRegistered(String email) {
    return userService.findByEmail(email).isPresent();
}
```

---

### Incorrecto — envolver sin agregar contexto

```java
// ❌ El catch envuelve la excepción pero pierde el stack trace original
try {
    repository.save(order);
} catch (DatabaseException e) {
    throw new RuntimeException("Error al guardar");   // ← e se pierde
}
```

### Correcto — preservar la causa original

```java
// ✅ La excepción original queda como causa — el stack trace completo es visible
try {
    repository.save(order);
} catch (DatabaseException e) {
    throw new OrderPersistenceException("No se pudo persistir la orden " + order.getId(), e);
}
```

---

## Señales de violación

| Señal | Descripción |
|---|---|
| `catch (Exception e) {}` con cuerpo vacío | Error silenciado — debugging imposible |
| `catch (Exception e)` genérico | Se atrapan errores que no se saben manejar |
| Excepción usada para verificar si algo existe | Antipatrón de control de flujo con excepciones |
| `throw new RuntimeException("mensaje")` sin clase propia | Falta excepción de dominio con nombre expresivo |
| `throw new Exception(e)` sin preservar la causa | Stack trace original se pierde |
| Checked exception propagada por 3+ capas sin ser manejada | Candidata a convertirse en unchecked |
