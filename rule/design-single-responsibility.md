---
title: design-single-responsibility
impact: HIGH
tags: diseño, srp, responsabilidad, clean-code, arquitectura
---

## Una clase, una razón para cambiar

Cada clase y cada método debe tener **una única responsabilidad**. Si puedes describir lo que hace una clase usando la palabra "y", hay dos responsabilidades mezcladas que deben separarse.

Esta regla aplica en cualquier contexto: desde un programa de consola escolar hasta una API REST con múltiples capas.

### Señales de violación

| Señal | Ejemplo problemático |
|---|---|
| Nombre con "And", "Or", "Manager", "Helper" | `ValidatorAndSender`, `DataManagerHelper` |
| Clase con más de ~150 líneas de lógica real | `UserProcessor` con 300 líneas |
| Un método que calcula **y** guarda **y** notifica | `processAndSaveAndNotify()` |
| Un bloque `try-catch` que atrapa errores de dominios distintos | Parseo + escritura en archivo en el mismo `catch` |
| Múltiples imports de capas incompatibles en la misma clase | Un servicio que importa `Scanner` y `FileWriter` |

---

### Incorrecto — clase que mezcla responsabilidades

```java
public class StudentProcessor {

    /**
     * Procesa al estudiante: valida, calcula promedio y lo imprime.
     */
    public void process(String name, int[] grades) {
        if (name == null || name.isBlank()) {
            System.out.println("Nombre inválido");
            return;
        }

        int sum = 0;
        for (int g : grades) {
            sum += g;
        }
        double average = (double) sum / grades.length;

        System.out.println("Estudiante: " + name + " | Promedio: " + average);
    }
}
```

Esta clase valida datos, calcula el promedio e imprime el resultado. Tres responsabilidades en una sola clase.

---

### Correcto — una responsabilidad por clase

```java
/**
 * Valida que los datos de un estudiante sean aceptables antes de procesarlos.
 */
public class StudentValidator {

    /**
     * Verifica que el nombre no sea nulo ni vacío.
     *
     * @param name nombre del estudiante
     * @return {@code true} si el nombre es válido
     */
    public boolean isValidName(String name) {
        return name != null && !name.isBlank();
    }
}

/**
 * Realiza cálculos académicos sobre las calificaciones de un estudiante.
 */
public class GradeCalculator {

    /**
     * Calcula el promedio de un arreglo de calificaciones.
     *
     * @param grades arreglo de calificaciones enteras
     * @return promedio como valor decimal
     */
    public double calculateAverage(int[] grades) {
        int sum = 0;
        for (int g : grades) {
            sum += g;
        }
        return (double) sum / grades.length;
    }
}

/**
 * Presenta la información de un estudiante en la salida estándar.
 */
public class StudentPrinter {

    /**
     * Imprime el nombre y promedio del estudiante.
     *
     * @param name    nombre del estudiante
     * @param average promedio calculado
     */
    public void print(String name, double average) {
        System.out.println("Estudiante: " + name + " | Promedio: " + average);
    }
}
```

Ahora cada clase tiene una sola razón para cambiar: si cambia el formato de salida, solo se toca `StudentPrinter`. Si cambia la fórmula de promedio, solo se toca `GradeCalculator`.

---

### Cómo nombrar según responsabilidad única

El nombre de la clase debe completar esta frase sin usar "y" ni "o":

> *"Esta clase es responsable de ___."*

| Nombre problemático | División sugerida |
|---|---|
| `UserValidatorSender` | `UserValidator` + `NotificationSender` |
| `ReportBuilderExporter` | `ReportBuilder` + `ReportExporter` |
| `FileReaderProcessor` | `FileReader` + `DataProcessor` |
| `OrderCalculatorPersistor` | `OrderCalculator` + `OrderRepository` |

---

### Correcto — método que orquesta sin implementar

Cuando un método coordina pasos, debe delegar cada paso a un colaborador. No implementa y orquesta al mismo tiempo:

```java
/**
 * Orquesta el flujo completo de registro de un estudiante.
 */
public class StudentRegistrationFlow {

    private final StudentValidator validator;
    private final GradeCalculator calculator;
    private final StudentPrinter printer;

    /**
     * Ejecuta el flujo de registro: valida, calcula e imprime.
     *
     * @param name   nombre del estudiante
     * @param grades calificaciones del estudiante
     */
    public void register(String name, int[] grades) {
        if (!validator.isValidName(name)) {
            System.out.println("Nombre inválido");
            return;
        }
        double average = calculator.calculateAverage(grades);
        printer.print(name, average);
    }
}
```

El método `register` solo conoce el flujo, no la implementación de ningún paso.
