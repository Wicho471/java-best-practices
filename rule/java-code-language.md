---
title: java-code-language
impact: HIGH
tags: idioma, inglés, nomenclatura, legibilidad, estándar, convenciones, java
---

## Todo el código fuente se escribe en inglés

El inglés es el idioma estándar del desarrollo de software. Los identificadores en inglés son consistentes con el ecosistema Java (JDK, librerías, frameworks), se integran sin fricción con equipos internacionales y evitan problemas de codificación con caracteres especiales como tildes o la `ñ`.

Esta regla aplica a **todo identificador que el programador define**: clases, interfaces, métodos, variables, constantes, parámetros, enums, paquetes y comentarios de código. El idioma de la conversación con el agente no debe influir en el idioma del código generado.

---

## Qué debe ir en inglés

| Elemento | Aplica |
|---|---|
| Nombres de clases e interfaces | ✅ Siempre |
| Nombres de métodos | ✅ Siempre |
| Nombres de variables y parámetros | ✅ Siempre |
| Constantes (`static final`) y valores de enum | ✅ Siempre |
| Nombres de paquetes | ✅ Siempre |
| Comentarios Javadoc y comentarios inline | ✅ Siempre |
| Mensajes de excepción y logs técnicos | ✅ Siempre |
| Literales de String visibles al usuario final | ⚠️ Según el idioma del producto |

> **Única excepción**: los literales de texto que el usuario final ve en pantalla (etiquetas de UI, mensajes de error al usuario, contenido generado) siguen el idioma del producto, no esta regla.

---

### Incorrecto — identificadores en español

```java
// ❌ Clase, métodos y variables en español
public class ReproductorDeAudio {

    private List<Pista> pistasCargadas = new ArrayList<>();

    /**
     * Agrega una pista a la lista de reproducción.
     *
     * @param pista la pista a agregar
     */
    public void agregarPista(Pista pista) {
        if (pista == null) throw new IllegalArgumentException("La pista no puede ser nula");
        pistasCargadas.add(pista);
    }

    /**
     * Calcula la duración total de todas las pistas.
     *
     * @return duración en segundos
     */
    public double calcularDuracionTotal() {
        double total = 0;
        for (Pista p : pistasCargadas) {
            total += p.getDuracion();
        }
        return total;
    }
}
```

Los nombres en español crean una mezcla con el API de Java (`List`, `ArrayList`, `IllegalArgumentException`) que dificulta la lectura y rompe la uniformidad del código.

---

### Correcto — todos los identificadores en inglés

```java
// ✅ Clase, métodos y variables en inglés
public class AudioPlayer {

    private List<Track> loadedTracks = new ArrayList<>();

    /**
     * Adds a track to the playlist.
     *
     * @param track the track to add
     * @throws IllegalArgumentException if the track is null
     */
    public void addTrack(Track track) {
        if (track == null) throw new IllegalArgumentException("Track must not be null");
        loadedTracks.add(track);
    }

    /**
     * Calculates the total duration of all loaded tracks.
     *
     * @return total duration in seconds
     */
    public double calculateTotalDuration() {
        double total = 0;
        for (Track track : loadedTracks) {
            total += track.getDuration();
        }
        return total;
    }
}
```

---

### Incorrecto — enum y constantes en español

```java
// ❌ Valores de enum y constantes en español
public enum EstadoConexion {
    CONECTANDO,
    CONECTADO,
    DESCONECTADO,
    ERROR
}

public class ConfiguracionRed {
    public static final int INTENTOS_MAXIMOS = 5;
    public static final int TIEMPO_ESPERA_MS = 3000;
}
```

---

### Correcto — enum y constantes en inglés

```java
// ✅ Valores de enum y constantes en inglés
public enum ConnectionState {
    CONNECTING,
    CONNECTED,
    DISCONNECTED,
    ERROR
}

public class NetworkConfig {
    public static final int MAX_RETRIES = 5;
    public static final int TIMEOUT_MS = 3000;
}
```

---

### Incorrecto — mezcla de idiomas en el mismo método

```java
// ❌ Mezcla de inglés y español en el mismo método
public void processFrame(Frame cuadro) {
    double factorEscala = cuadro.getWidth() / (double) cuadro.getHeight();
    boolean esValido = cuadro.getPixels() != null && factorEscala > 0;

    if (!esValido) {
        throw new IllegalStateException("Frame inválido");
    }

    renderer.draw(cuadro);
}
```

La mezcla de idiomas dentro de un mismo método obliga al lector a cambiar de registro mental en cada línea.

---

### Correcto — inglés consistente en todo el método

```java
// ✅ Inglés en todos los identificadores
public void processFrame(Frame frame) {
    double aspectRatio = frame.getWidth() / (double) frame.getHeight();
    boolean isValid = frame.getPixels() != null && aspectRatio > 0;

    if (!isValid) {
        throw new IllegalStateException("Frame is invalid: missing pixels or non-positive aspect ratio");
    }

    renderer.draw(frame);
}
```

---

### Javadoc y comentarios también en inglés

```java
// ❌ Javadoc en español
/**
 * Busca un nodo por su identificador único.
 *
 * @param identificador el id del nodo a buscar
 * @return el nodo encontrado, o vacío si no existe
 */
public Optional<Node> buscarPorId(String identificador) { ... }

// ✅ Javadoc en inglés
/**
 * Finds a node by its unique identifier.
 *
 * @param id the identifier of the node to find
 * @return the matching node, or empty if not found
 */
public Optional<Node> findById(String id) { ... }
```

---

### Resumen

| Situación | Acción |
|---|---|
| Nombre de clase, método o variable en otro idioma | Renombrar al equivalente en inglés |
| Comentario Javadoc en otro idioma | Reescribir en inglés |
| Mensaje de excepción o log en otro idioma | Reescribir en inglés |
| Literal de String visible al usuario final | Respetar el idioma del producto |
| Mezcla de idiomas en el mismo archivo | Unificar todo a inglés |
