---
title: java-imports
impact: HIGH
tags: imports, fqn, wildcard, fully-qualified-names, espacio-de-nombres, legibilidad, java
---

## Las importaciones van en la cabecera — nunca dentro del cuerpo del código

Hay dos antipatrones de importación que degradan la legibilidad y la robustez del código: los **Fully Qualified Names inline** (escribir el paquete completo dentro del cuerpo de un método) y los **Wildcard Imports** (importar con `*`). Ambos están prohibidos salvo las excepciones indicadas abajo.

---

## Fully Qualified Names (FQN) inline — prohibidos en cuerpo de métodos

Escribir el nombre completo del paquete dentro del cuerpo de un método, constructor o campo introduce ruido que el lector tiene que saltarse mentalmente para entender la lógica.

### Incorrecto — FQN dentro del cuerpo

```java
// ❌ El paquete completo en el cuerpo es ruido que oculta la lógica
public class SceneBuilder {

    public void attachNode(Object raw) {
        if (raw instanceof javafx.scene.Node node) {
            javafx.scene.layout.StackPane root = new javafx.scene.layout.StackPane();
            root.getChildren().add(node);
            javafx.application.Platform.runLater(() -> root.requestLayout());
        }
    }
}
```

### Correcto — importaciones en la cabecera

```java
// ✅ El cuerpo solo contiene lógica; las dependencias están declaradas arriba
import javafx.application.Platform;
import javafx.scene.Node;
import javafx.scene.layout.StackPane;

public class SceneBuilder {

    public void attachNode(Object raw) {
        if (raw instanceof Node node) {
            StackPane root = new StackPane();
            root.getChildren().add(node);
            Platform.runLater(root::requestLayout);
        }
    }
}
```

---

## Única excepción válida para FQN — colisión de nombres

Cuando dos clases de paquetes distintos tienen el mismo nombre simple y ambas son necesarias en el mismo archivo, una se importa normalmente y la otra se referencia con FQN. Es la única situación donde el FQN dentro del cuerpo está justificado.

```java
// ✅ Colisión: java.util.Date y java.sql.Date en el mismo archivo
import java.util.Date;                  // se importa la más usada

public class EventMapper {

    /**
     * Converts a utility date to a SQL date for persistence.
     *
     * @param utilDate source date
     * @return SQL date representation
     */
    public java.sql.Date toSqlDate(Date utilDate) {
        return new java.sql.Date(utilDate.getTime());   // FQN obligatorio aquí
    }
}
```

> La colisión es la única razón válida. Si solo usas una de las dos clases, importa normalmente y elimina el FQN.

---

## Wildcard Imports — prohibidos

`import java.util.*` importa todo el paquete de forma implícita. Está prohibido por tres razones:

**1. Contamina el espacio de nombres.** Si una versión futura de Java o de una librería añade una clase con el mismo nombre que una tuya, el compilador reportará ambigüedad y el código se romperá sin que hayas cambiado nada.

**2. Oculta las dependencias reales.** Con importaciones explícitas, basta mirar las primeras líneas del archivo para saber exactamente de qué depende la clase. Con wildcards, esa información desaparece.

**3. Dificulta el análisis estático.** Las herramientas de refactoring, los linters y los IDEs trabajan mejor con importaciones explícitas — pueden detectar importaciones no usadas, ordenarlas y eliminarlas con precisión.

### Incorrecto — wildcard imports

```java
// ❌ ¿Qué se usa realmente de java.util? ¿De java.io? Imposible saberlo sin leer todo el archivo
import java.util.*;
import java.io.*;
import java.nio.file.*;

public class ConfigLoader {
    ...
}
```

### Correcto — importaciones explícitas

```java
// ✅ Las dependencias son visibles de un vistazo
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.Map;
import java.util.Properties;

public class ConfigLoader {
    ...
}
```

### El riesgo concreto de los wildcards

```java
// Hoy esto compila sin problema:
import java.awt.*;      // contiene una clase 'List' en versiones antiguas de AWT

// Si en el futuro una librería que usas añade:
//   com.example.lib.List
// y tú ya tienes:
//   import com.example.lib.*;
// el compilador no sabrá cuál 'List' usar → error de ambigüedad en código que no tocaste
```

---

## Orden estándar de importaciones

El orden convencional en Java (también el que aplican IntelliJ y el Google Java Style Guide) es:

```
1. java.*          — clases del JDK estándar
2. javax.*         — extensiones estándar
3. (línea en blanco)
4. org.*           — librerías de organizaciones (Apache, JUnit, SLF4J...)
5. com.*           — librerías de empresas (Google Guava, Jackson...)
6. (línea en blanco)
7. imports del propio proyecto
```

```java
// ✅ Ejemplo con orden correcto
import java.io.IOException;
import java.util.List;
import java.util.Map;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import com.fasterxml.jackson.databind.ObjectMapper;

import com.company.app.model.Order;
import com.company.app.model.OrderStatus;
```

> Configura tu IDE para aplicar este orden automáticamente al guardar. En IntelliJ: **Settings → Editor → Code Style → Java → Imports**.

---

## Señales de violación

| Señal | Corrección |
|---|---|
| Paquete completo dentro de un método (`new java.util.ArrayList<>()`) | Mover a importación en cabecera |
| FQN en campo de instancia (`private java.time.Instant createdAt`) | Importar explícitamente |
| `import java.util.*` o cualquier `import ….*` | Reemplazar con importaciones explícitas de cada clase usada |
| Archivo con imports sin ordenar mezclando `java.*` y `com.*` | Reordenar por grupo |
| FQN usado sin colisión real de nombres | Eliminar el paquete y agregar la importación |
