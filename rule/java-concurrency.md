---
title: java-concurrency
impact: HIGH
tags: concurrencia, threads, executors, virtual-threads, CompletableFuture, sincronización, java21
---

## La concurrencia es complejidad accidental — minimizarla es la primera regla

Antes de introducir hilos, ejecutores o cualquier mecanismo de concurrencia, la pregunta es: **¿es realmente necesario aquí?** La concurrencia tiene un costo permanente en comprensión, depuración y mantenimiento. El modelo más seguro es siempre el código secuencial.

Cuando la concurrencia sí es necesaria —operaciones I/O paralelas, procesamiento de múltiples tareas independientes, reactividad de interfaz, aprovechamiento de múltiples núcleos— Java ofrece herramientas de alto nivel que deben preferirse sobre la gestión manual de hilos.

---

## No crear hilos directamente con `new Thread()`

`Thread` es un recurso del sistema operativo caro de crear y destruir. Crear hilos manualmente mezcla la lógica de negocio con la gestión del ciclo de vida del hilo, impide reutilizar recursos y dificulta el control de errores.

### Incorrecto — gestión manual de hilos

```java
// ❌ Hilo manual: sin pool, sin control de errores, sin límite de concurrencia
public void processReports(List<Report> reports) {
    for (Report report : reports) {
        new Thread(() -> generateReport(report)).start();
    }
}
```

### Correcto — delegar la gestión a un ExecutorService

```java
// ✅ Pool de hilos reutilizable con límite de concurrencia controlado
ExecutorService executor = Executors.newFixedThreadPool(
    Runtime.getRuntime().availableProcessors()
);

public void processReports(List<Report> reports) {
    List<Future<?>> futures = reports.stream()
        .map(report -> executor.submit(() -> generateReport(report)))
        .toList();

    for (Future<?> future : futures) {
        try {
            future.get();
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            throw new RuntimeException("Processing interrupted", e);
        } catch (ExecutionException e) {
            throw new RuntimeException("Report generation failed", e.getCause());
        }
    }
}
```

---

## Elegir el tipo de ExecutorService correcto

No existe un ExecutorService universal. La elección depende de la naturaleza de las tareas.

| Tipo | Cuándo usarlo |
|---|---|
| `newFixedThreadPool(n)` | Tareas CPU-intensivas con concurrencia acotada; `n` = número de núcleos |
| `newCachedThreadPool()` | Tareas I/O cortas y en ráfagas; escala automáticamente — cuidado con explosión de hilos |
| `newSingleThreadExecutor()` | Garantizar ejecución secuencial sin gestionar un hilo manualmente |
| `newScheduledThreadPool(n)` | Tareas periódicas o diferidas en el tiempo |
| `newVirtualThreadPerTaskExecutor()` | Tareas I/O-bound en Java 21+ — ver sección de hilos virtuales |

### Incorrecto — `newCachedThreadPool` para tareas de larga duración

```java
// ❌ Puede crear miles de hilos si las tareas tardan y siguen llegando
ExecutorService executor = Executors.newCachedThreadPool();
```

### Correcto — pool acotado para tareas de larga duración

```java
// ✅ Máximo de hilos controlado; las tareas excedentes esperan en la cola
ExecutorService executor = Executors.newFixedThreadPool(
    Runtime.getRuntime().availableProcessors() * 2
);
```

---

## Ciclo de vida del ExecutorService — siempre cerrarlo

Un `ExecutorService` que no se cierra mantiene sus hilos vivos indefinidamente, impidiendo que la JVM termine.

### Incorrecto — ExecutorService sin cierre

```java
// ❌ Los hilos del pool quedan vivos aunque el trabajo termine
public void runBatch() {
    ExecutorService executor = Executors.newFixedThreadPool(4);
    tasks.forEach(executor::submit);
    // executor nunca se cierra
}
```

### Correcto — cierre ordenado con try-with-resources (Java 19+) o shutdown explícito

```java
// ✅ Java 19+ — ExecutorService implementa AutoCloseable
try (ExecutorService executor = Executors.newFixedThreadPool(4)) {
    tasks.forEach(executor::submit);
} // shutdown() + awaitTermination automáticos al salir del bloque

// ✅ Java 17 y anteriores — cierre explícito con timeout
ExecutorService executor = Executors.newFixedThreadPool(4);
try {
    tasks.forEach(executor::submit);
} finally {
    executor.shutdown();
    try {
        if (!executor.awaitTermination(30, TimeUnit.SECONDS)) {
            executor.shutdownNow();
        }
    } catch (InterruptedException e) {
        executor.shutdownNow();
        Thread.currentThread().interrupt();
    }
}
```

---

## `CompletableFuture` — composición de tareas asíncronas

`CompletableFuture` permite encadenar, combinar y transformar operaciones asíncronas sin bloquear hilos manualmente. Es la alternativa de alto nivel a `Future.get()` bloqueante.

### Incorrecto — bloquear con `Future.get()` en el hilo llamador

```java
// ❌ Bloquea el hilo actual esperando el resultado — elimina el beneficio del async
Future<UserDto> future = executor.submit(() -> fetchUser(userId));
UserDto user = future.get(); // bloquea aquí
```

### Correcto — encadenar con `CompletableFuture`

```java
// ✅ Pipeline asíncrono sin bloquear el hilo llamador
CompletableFuture.supplyAsync(() -> fetchUser(userId), executor)
    .thenApply(user -> enrichWithProfile(user))
    .thenAccept(enrichedUser -> cache.put(enrichedUser.getId(), enrichedUser))
    .exceptionally(ex -> {
        log.error("Failed to fetch user: {}", userId, ex);
        return null;
    });
```

### Combinar múltiples futuros

```java
// ✅ Ejecutar en paralelo y esperar todos los resultados
CompletableFuture<UserDto> userFuture = CompletableFuture.supplyAsync(() -> fetchUser(userId), executor);
CompletableFuture<List<Order>> ordersFuture = CompletableFuture.supplyAsync(() -> fetchOrders(userId), executor);

CompletableFuture.allOf(userFuture, ordersFuture).thenRun(() -> {
    UserDto user = userFuture.join();
    List<Order> orders = ordersFuture.join();
    dashboard.render(user, orders);
});

// ✅ El primero que responda gana (ej. consultar dos réplicas)
CompletableFuture<Data> result = CompletableFuture.anyOf(replicaA, replicaB)
    .thenApply(obj -> (Data) obj);
```

### Siempre especificar el executor en operaciones async

```java
// ❌ Sin executor usa ForkJoinPool.commonPool() — puede saturar el pool global
CompletableFuture.supplyAsync(() -> callExternalService());

// ✅ Pool propio con configuración controlada
CompletableFuture.supplyAsync(() -> callExternalService(), ioExecutor);
```

---

## Sincronización — preferir abstracciones de alto nivel sobre `synchronized`

`synchronized` funciona, pero es opaco: no comunica intención, no tiene timeout, y puede causar deadlocks si se usa descuidadamente. Las clases de `java.util.concurrent` son más expresivas y seguras.

### Incorrecto — `synchronized` para proteger un contador simple

```java
// ❌ Más verboso y lento que las alternativas
private int counter = 0;

public synchronized void increment() {
    counter++;
}
```

### Correcto — `AtomicInteger` para operaciones atómicas simples

```java
// ✅ Sin bloqueos, más rápido, intención clara
private final AtomicInteger counter = new AtomicInteger(0);

public void increment() {
    counter.incrementAndGet();
}
```

### `ReentrantLock` cuando se necesita control fino

```java
// ✅ Lock explícito con intento de adquisición con timeout
private final ReentrantLock lock = new ReentrantLock();

public boolean processIfAvailable(Order order) {
    if (lock.tryLock(500, TimeUnit.MILLISECONDS)) {
        try {
            return processOrder(order);
        } finally {
            lock.unlock(); // siempre en finally
        }
    }
    return false;
}
```

### Colecciones concurrentes — no usar colecciones sincronizadas manualmente

```java
// ❌ Collections.synchronizedMap no es seguro en iteración sin sincronización externa
Map<String, User> users = Collections.synchronizedMap(new HashMap<>());

// ✅ ConcurrentHashMap para acceso concurrente real
Map<String, User> users = new ConcurrentHashMap<>();

// ✅ CopyOnWriteArrayList cuando la lectura supera ampliamente a la escritura
List<EventListener> listeners = new CopyOnWriteArrayList<>();
```

---

## Hilos virtuales — Java 21+

Los hilos virtuales (`Virtual Threads`) son hilos ligeros gestionados por la JVM, no por el sistema operativo. Pueden crearse en millones sin agotar los recursos del sistema, lo que los hace ideales para **cargas de trabajo I/O-bound**: llamadas a bases de datos, HTTP, sistemas de archivos, colas de mensajes.

**No son una mejora general**: para tareas CPU-bound, los hilos de plataforma siguen siendo el modelo correcto.

### Cuándo usar hilos virtuales

| Tipo de tarea | Modelo correcto |
|---|---|
| I/O-bound (JDBC, HTTP, files, sockets) | Hilos virtuales |
| CPU-bound (cálculo, procesamiento, cifrado) | Hilos de plataforma con `fixedThreadPool` |
| Mixta con predominancia I/O | Hilos virtuales |

### Crear hilos virtuales

```java
// ✅ Un hilo virtual por tarea — reemplaza newCachedThreadPool para I/O
try (ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor()) {
    List<Future<Response>> futures = requests.stream()
        .map(req -> executor.submit(() -> httpClient.send(req)))
        .toList();

    for (Future<Response> future : futures) {
        process(future.get());
    }
}

// ✅ Hilo virtual individual para una tarea I/O aislada
Thread.ofVirtual().name("report-generator").start(() -> generateReport(reportId));

// ✅ Factory para integraciones que aceptan ThreadFactory
ThreadFactory virtualFactory = Thread.ofVirtual().factory();
```

### Lo que los hilos virtuales no resuelven

```java
// ❌ Hilos virtuales con código CPU-bound — no hay ganancia; pueden degradar rendimiento
try (ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor()) {
    images.forEach(img -> executor.submit(() -> applyHeavyFilter(img))); // CPU-bound
}

// ✅ CPU-bound sigue necesitando hilos de plataforma acotados
ExecutorService cpuExecutor = Executors.newFixedThreadPool(
    Runtime.getRuntime().availableProcessors()
);
```

### Pinning — evitar bloquear el carrier thread

Un hilo virtual se "pinea" al hilo de plataforma subyacente (carrier thread) cuando ejecuta código `synchronized` nativo o métodos nativos, anulando su beneficio de escalabilidad.

```java
// ❌ synchronized pina el carrier thread mientras el hilo virtual espera I/O
public synchronized String fetchData(String url) {
    return httpClient.get(url); // I/O dentro de synchronized → pinning
}

// ✅ ReentrantLock no causa pinning
private final ReentrantLock lock = new ReentrantLock();

public String fetchData(String url) {
    String data = httpClient.get(url); // I/O fuera del lock
    lock.lock();
    try {
        return process(data);
    } finally {
        lock.unlock();
    }
}
```

### Diagnóstico de pinning en JVM

```bash
# Detectar eventos de pinning durante tests o ejecución
-Djdk.tracePinnedThreads=full
```

---

## Interrupciones — respetar siempre el protocolo

Ignorar `InterruptedException` rompe la capacidad de cancelar tareas de forma cooperativa. La regla es simple: si se captura `InterruptedException`, restaurar el flag antes de salir.

### Incorrecto — tragar la interrupción

```java
// ❌ La interrupción se pierde; los llamadores no pueden cancelar esta tarea
try {
    Thread.sleep(5000);
} catch (InterruptedException e) {
    log.warn("Interrupted"); // flag no restaurado
}
```

### Correcto — restaurar el flag de interrupción

```java
// ✅ El flag se restaura; los llamadores pueden reaccionar
try {
    Thread.sleep(5000);
} catch (InterruptedException e) {
    Thread.currentThread().interrupt(); // restaurar flag
    throw new RuntimeException("Task was interrupted", e);
}
```

---

## Variables compartidas — garantizar visibilidad y atomicidad

### `volatile` — visibilidad sin atomicidad

`volatile` garantiza que los cambios de una variable sean visibles a todos los hilos, pero no hace atómica una operación compuesta como `counter++`.

```java
// ✅ volatile para un flag de control de ciclo de vida
private volatile boolean running = true;

public void stop() {
    running = false; // visible inmediatamente para todos los hilos
}

// ❌ volatile no hace seguro el incremento compuesto
private volatile int counter = 0;
counter++; // no atómico — race condition posible

// ✅ AtomicInteger para operaciones compuestas
private final AtomicInteger counter = new AtomicInteger(0);
counter.incrementAndGet();
```

### Immutabilidad como herramienta de concurrencia

Los objetos inmutables son intrínsecamente seguros para uso concurrente — no necesitan sincronización.

```java
// ✅ record es inmutable por defecto — compartir entre hilos sin sincronización
public record Snapshot(Instant timestamp, BigDecimal balance, List<String> tags) {
    public Snapshot {
        tags = List.copyOf(tags); // defensa adicional
    }
}
```

---

## Señales de violación

| Señal | Descripción |
|---|---|
| `new Thread(runnable).start()` fuera de tests o demos | Usar ExecutorService o hilos virtuales |
| `ExecutorService` sin `shutdown()` o `try-with-resources` | Fuga de hilos — el pool nunca termina |
| `Future.get()` sin timeout ni manejo de `InterruptedException` | Puede bloquear indefinidamente |
| `CompletableFuture.supplyAsync` sin executor explícito | Satura el ForkJoinPool global |
| `synchronized` en un método que hace I/O | Potencial pinning en Java 21+; considerar `ReentrantLock` |
| `catch (InterruptedException e) { log.warn(...); }` sin restaurar flag | Cancela la capacidad de interrupción cooperativa |
| `Collections.synchronizedList/Map` iterado sin bloqueo externo | Race condition en iteración — usar colecciones concurrentes |
| `newVirtualThreadPerTaskExecutor()` para tareas CPU-bound | Los hilos virtuales no aceleran CPU-bound; usar `fixedThreadPool` |
| `volatile` en variable con operaciones compuestas (`++`, `+=`) | Usar `AtomicInteger`, `AtomicLong` o `AtomicReference` |
| `parallelStream()` para lógica I/O | Usa el ForkJoinPool global — preferir `CompletableFuture` con executor propio |
