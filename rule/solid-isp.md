---
title: solid-isp
impact: HIGH
tags: solid, isp, interfaces, segregacion, contratos
---

## Ninguna clase debe depender de métodos que no usa

Una interfaz debe describir un contrato cohesivo y mínimo. Cuando una interfaz agrupa operaciones de dominios distintos, obliga a cada implementador a conocer y declarar comportamiento que no le corresponde, aunque sea solo para dejarlo vacío o lanzar una excepción.

La señal más clara de violación ISP es una implementación con métodos que lanzan `UnsupportedOperationException` o que tienen cuerpo vacío `{}` porque "no aplican" para esa clase.

---

### Incorrecto — interfaz que agrupa responsabilidades distintas

```java
public interface Animal {

    /**
     * Emite el sonido del animal.
     */
    void makeSound();

    /**
     * Hace volar al animal.
     */
    void fly();

    /**
     * Hace nadar al animal.
     */
    void swim();

    /**
     * Hace correr al animal.
     */
    void run();
}

public class Dog implements Animal {

    @Override
    public void makeSound() {
        System.out.println("Guau");
    }

    @Override
    public void fly() {
        // ❌ Los perros no vuelan — implementación forzada
    }

    @Override
    public void swim() {
        System.out.println("Nadando");
    }

    @Override
    public void run() {
        System.out.println("Corriendo");
    }
}

public class Eagle implements Animal {

    @Override
    public void makeSound() {
        System.out.println("Chillido");
    }

    @Override
    public void fly() {
        System.out.println("Volando");
    }

    @Override
    public void swim() {
        // ❌ Las águilas no nadan — implementación forzada
    }

    @Override
    public void run() {
        // ❌ Las águilas no corren — implementación forzada
    }
}
```

Cada implementador carga con métodos que no son suyos.

---

### Correcto — interfaces pequeñas y específicas

> **Nota**: `java.lang.Runnable` ya existe en la JDK con un significado distinto (ejecución en hilos).
> Para evitar conflictos y confusión, usa nombres de dominio específicos como `Walkable` o `Landable`.

```java
/**
 * Contrato para animales que emiten sonido.
 */
public interface Soundable {

    /**
     * Emite el sonido característico del animal.
     */
    void makeSound();
}

/**
 * Contrato para animales capaces de volar.
 */
public interface Flyable {

    /**
     * Ejecuta el comportamiento de vuelo.
     */
    void fly();
}

/**
 * Contrato para animales capaces de nadar.
 */
public interface Swimmable {

    /**
     * Ejecuta el comportamiento de nado.
     */
    void swim();
}

/**
 * Contrato para animales capaces de caminar o correr en tierra.
 */
public interface Walkable {

    /**
     * Ejecuta el comportamiento de desplazamiento terrestre.
     */
    void walk();
}

/**
 * Perro: camina, nada y emite sonido. No vuela.
 */
public class Dog implements Soundable, Swimmable, Walkable {

    @Override
    public void makeSound() { System.out.println("Guau"); }

    @Override
    public void swim() { System.out.println("Nadando"); }

    @Override
    public void walk() { System.out.println("Corriendo"); }
}

/**
 * Águila: vuela y emite sonido. No corre ni nada.
 */
public class Eagle implements Soundable, Flyable {

    @Override
    public void makeSound() { System.out.println("Chillido"); }

    @Override
    public void fly() { System.out.println("Volando"); }
}

/**
 * Pato: vuela, nada, camina y emite sonido.
 */
public class Duck implements Soundable, Flyable, Swimmable, Walkable {

    @Override
    public void makeSound() { System.out.println("Cuac"); }

    @Override
    public void fly() { System.out.println("Volando bajo"); }

    @Override
    public void swim() { System.out.println("Nadando"); }

    @Override
    public void walk() { System.out.println("Caminando torpe"); }
}
```

Cada clase implementa exactamente los contratos que le corresponden. Ninguna carga con comportamiento ajeno.

---

### ISP en capas de servicio

El mismo principio aplica al diseñar servicios. Una interfaz de servicio que agrupa operaciones de dominios distintos fuerza a sus implementadores y a sus consumidores a depender de más de lo que necesitan.

```java
// ❌ Interfaz de servicio con responsabilidades mezcladas
public interface UserService {
    User findById(int id);
    void createUser(User user);
    void deleteUser(int id);
    void sendWelcomeEmail(int userId);      // ← dominio de notificaciones
    byte[] exportUsersToCsv();             // ← dominio de reportes
    void resetPassword(String email);      // ← dominio de autenticación
}

// ✅ Contratos separados por dominio
public interface UserQueryService {
    User findById(int id);
}

public interface UserManagementService {
    void createUser(User user);
    void deleteUser(int id);
}

public interface UserNotificationService {
    void sendWelcomeEmail(int userId);
    void resetPassword(String email);
}

public interface UserReportService {
    byte[] exportUsersToCsv();
}
```

Un controlador que solo consulta usuarios depende únicamente de `UserQueryService`. Un proceso batch que exporta datos depende solo de `UserReportService`. Ninguno arrastra dependencias que no usa.

---

### Cuidado con nombres que colisionan con la JDK

Al definir interfaces propias, verificar que el nombre no colisione con tipos de `java.lang`, `java.util` o `java.util.function`:

| Nombre a evitar | Tipo en la JDK | Alternativa de dominio |
|---|---|---|
| `Runnable` | `java.lang.Runnable` | `Executable`, `Walkable`, `Landable` |
| `Callable` | `java.util.concurrent.Callable` | `Invocable`, `Processable` |
| `Comparable` | `java.lang.Comparable` | Extender directamente `Comparable<T>` |
| `Iterable` | `java.lang.Iterable` | Extender directamente `Iterable<T>` |

---

### Señales de violación

| Señal | Descripción |
|---|---|
| Método con cuerpo `{}` vacío en una implementación | El contrato no aplica para esa clase |
| Método que lanza `UnsupportedOperationException` | La interfaz obliga a declararlo aunque no se use |
| Interfaz con más de 5-6 métodos de dominios distintos | Probable candidata a ser dividida |
| Consumidor que inyecta una interfaz y solo llama 1 de 8 métodos | Está dependiendo de más de lo que necesita |
