---
title: java-resources
impact: HIGH
tags: recursos, try-with-resources, autocloseable, memory-leak, archivos, conexiones
---

## El Garbage Collector libera memoria, no recursos del sistema operativo

Java gestiona la memoria automáticamente, pero los recursos del sistema operativo —archivos, sockets, conexiones a bases de datos, streams— deben cerrarse explícitamente. Si no se cierran, el sistema operativo agota sus descriptores de archivo o conexiones disponibles, y el programa falla de formas no relacionadas con el código que originó el problema.

Desde Java 7, la única forma correcta de manejar recursos `AutoCloseable` es `try-with-resources`.

---

## `try-with-resources` — la única forma correcta

Cualquier objeto que implemente `AutoCloseable` o `Closeable` debe abrirse en la cabecera del `try`. Java garantiza que `close()` se llamará al salir del bloque, incluso si se lanza una excepción.

### Incorrecto — `try-finally` manual

```java
public String readFirstLine(String path) throws IOException {
    BufferedReader reader = null;
    try {
        reader = new BufferedReader(new FileReader(path));
        return reader.readLine();
    } finally {
        if (reader != null) {
            try {
                reader.close();   // ❌ Si readLine() lanzó excepción Y close() también lanza,
            } catch (IOException e) {  //    la excepción original se pierde
                e.printStackTrace();
            }
        }
    }
}
```

Problemas del patrón manual:
- El bloque `finally` puede suprimir la excepción original si `close()` también lanza
- Es fácil olvidar el `null` check o el `close()` por completo
- Con múltiples recursos, el código se vuelve exponencialmente complejo

### Correcto — `try-with-resources`

```java
/**
 * Lee la primera línea del archivo en la ruta indicada.
 *
 * @param path ruta al archivo
 * @return primera línea del archivo, o vacío si el archivo está vacío
 * @throws IOException si el archivo no puede leerse
 */
public Optional<String> readFirstLine(String path) throws IOException {
    try (BufferedReader reader = new BufferedReader(new FileReader(path))) {
        return Optional.ofNullable(reader.readLine());
    }
    // reader.close() se llama automáticamente aquí, incluso si readLine() lanzó
}
```

---

## Múltiples recursos — orden de cierre garantizado

Cuando se abren varios recursos, se declaran separados por `;` en la cabecera del `try`. Se cierran en **orden inverso** al de apertura, igual que un `finally` anidado correcto pero sin el código espagueti.

### Incorrecto — recursos anidados manualmente

```java
InputStream  input  = null;
OutputStream output = null;
try {
    input  = new FileInputStream(source);
    output = new FileOutputStream(destination);
    // copiar bytes...
} finally {
    if (output != null) try { output.close(); } catch (IOException ignored) {}
    if (input  != null) try { input.close();  } catch (IOException ignored) {}
}
```

### Correcto — múltiples recursos en una sola cabecera

```java
/**
 * Copia el contenido de un archivo origen al destino.
 *
 * @param source      ruta del archivo origen
 * @param destination ruta del archivo destino
 * @throws IOException si alguno de los archivos no puede abrirse o escribirse
 */
public void copyFile(Path source, Path destination) throws IOException {
    try (
        InputStream  input  = Files.newInputStream(source);
        OutputStream output = Files.newOutputStream(destination)
    ) {
        input.transferTo(output);
    }
    // output se cierra primero, luego input — orden inverso garantizado
}
```

---

## Recursos en servicios — conexiones a bases de datos

El caso más crítico en aplicaciones Spring Boot son las conexiones JDBC. Un `Connection` no cerrado bloquea un slot del pool de conexiones. Con suficientes requests concurrentes, el pool se agota y la aplicación deja de responder.

### Incorrecto — conexión JDBC sin `try-with-resources`

```java
public List<String> findActiveUserNames() throws SQLException {
    Connection        conn  = dataSource.getConnection();
    PreparedStatement stmt  = conn.prepareStatement("SELECT name FROM users WHERE active = ?");
    stmt.setBoolean(1, true);
    ResultSet         rs    = stmt.executeQuery();

    List<String> names = new ArrayList<>();
    while (rs.next()) {
        names.add(rs.getString("name"));
    }
    // ❌ Si rs.next() lanza, conn, stmt y rs quedan abiertos indefinidamente
    rs.close();
    stmt.close();
    conn.close();
    return names;
}
```

### Correcto — todos los recursos JDBC en `try-with-resources`

```java
/**
 * Retorna los nombres de todos los usuarios activos.
 *
 * @return lista de nombres
 * @throws SQLException si la consulta falla
 */
public List<String> findActiveUserNames() throws SQLException {
    String sql = "SELECT name FROM users WHERE active = ?";

    try (
        Connection        conn = dataSource.getConnection();
        PreparedStatement stmt = conn.prepareStatement(sql)
    ) {
        stmt.setBoolean(1, true);

        try (ResultSet rs = stmt.executeQuery()) {
            List<String> names = new ArrayList<>();
            while (rs.next()) {
                names.add(rs.getString("name"));
            }
            return names;
        }
    }
}
```

> En Spring Boot con JPA o JdbcTemplate, el framework gestiona las conexiones automáticamente. El patrón JDBC directo con `try-with-resources` aplica cuando se trabaja sin framework o en código de infraestructura de bajo nivel.

---

## Crear recursos propios `AutoCloseable`

Cuando una clase encapsula un recurso que debe cerrarse, debe implementar `AutoCloseable` para que sus consumidores puedan usarla con `try-with-resources`.

```java
/**
 * Cliente de conexión a un sistema externo.
 * Implementa AutoCloseable para garantizar el cierre de la conexión.
 */
public class ExternalApiClient implements AutoCloseable {

    private final HttpClient httpClient;
    private boolean closed = false;

    public ExternalApiClient(String baseUrl) {
        this.httpClient = HttpClient.newHttpClient();
    }

    /**
     * Envía una solicitud al sistema externo.
     *
     * @param endpoint ruta del endpoint
     * @return respuesta como texto
     * @throws IllegalStateException si el cliente ya fue cerrado
     */
    public String get(String endpoint) {
        if (closed) throw new IllegalStateException("El cliente ya fue cerrado");
        // lógica de solicitud HTTP...
        return "";
    }

    @Override
    public void close() {
        closed = true;
        // liberar recursos internos
    }
}

// Uso correcto — el cliente se cierra automáticamente
try (ExternalApiClient client = new ExternalApiClient("https://api.example.com")) {
    String response = client.get("/users");
    processResponse(response);
}
```

---

## `Files` — API moderna para archivos (Java 11+)

Para operaciones comunes con archivos, `java.nio.file.Files` ofrece métodos de una línea que manejan el ciclo de vida del recurso internamente.

```java
// ✅ Leer todas las líneas — Files gestiona el Stream internamente
List<String> lines = Files.readAllLines(Path.of("data.txt"), StandardCharsets.UTF_8);

// ✅ Leer como String completo
String content = Files.readString(Path.of("config.json"), StandardCharsets.UTF_8);

// ✅ Escribir texto a archivo
Files.writeString(Path.of("output.txt"), content, StandardCharsets.UTF_8);

// ✅ Si el archivo es grande — Stream con try-with-resources
try (Stream<String> stream = Files.lines(Path.of("large.csv"), StandardCharsets.UTF_8)) {
    stream.filter(line -> !line.isBlank())
          .forEach(this::processLine);
}
// El Stream de Files.lines encapsula un Reader — debe cerrarse explícitamente
```

> `Files.lines()` retorna un `Stream<String>` que envuelve un `BufferedReader`. Debe usarse con `try-with-resources` aunque parezca un stream normal.

---

## Señales de violación

| Señal | Descripción |
|---|---|
| `finally` con `close()` manual | Reemplazar con `try-with-resources` |
| `new FileReader(...)` fuera de `try-with-resources` | El recurso puede quedar abierto si se lanza antes del `close()` |
| `Connection` / `PreparedStatement` / `ResultSet` sin `try-with-resources` | Fuga de conexiones al pool — crítico en producción |
| Clase que encapsula un recurso sin implementar `AutoCloseable` | Los consumidores no pueden usar `try-with-resources` |
| `Files.lines(...)` sin `try-with-resources` | El `BufferedReader` subyacente no se cierra |
| `catch (IOException ignored) {}` en bloque `finally` | La excepción original puede suprimirse — usar `try-with-resources` en su lugar |
