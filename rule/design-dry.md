---
title: design-dry
impact: HIGH
tags: dry, duplicacion, reutilizacion, mantenibilidad, diseño
---

## Cada pieza de lógica debe existir en un único lugar

DRY (*Don't Repeat Yourself*) establece que cualquier conocimiento o lógica del sistema debe tener una sola representación. Cuando la misma lógica aparece en dos lugares, cualquier cambio en esa lógica exige modificar ambos. Cuando aparece en diez, se garantiza que alguno quedará desactualizado.

DRY no es solo "no copiar y pegar código". Es no duplicar **conocimiento**: reglas de negocio, validaciones, fórmulas, formatos y condiciones.

---

### Incorrecto — lógica de validación duplicada

```java
public class UserController {

    public void createUser(String email, String name) {
        if (email == null || !email.contains("@") || email.length() < 5) {
            System.out.println("Email inválido");
            return;
        }
        // crear usuario...
    }
}

public class NewsletterService {

    public void subscribe(String email) {
        if (email == null || !email.contains("@") || email.length() < 5) {
            System.out.println("Email inválido");
            return;
        }
        // suscribir...
    }
}

public class InvitationService {

    public void sendInvite(String email) {
        if (email == null || !email.contains("@") || email.length() < 5) {
            System.out.println("Email inválido");
            return;
        }
        // enviar invitación...
    }
}
```

La regla de validación de email existe tres veces. Si el criterio cambia —por ejemplo, agregar verificación de dominio— hay que encontrar y editar los tres lugares. Siempre se olvida alguno.

---

### Correcto — lógica centralizada en un único lugar

```java
/**
 * Provee validaciones de formato para datos de contacto.
 */
public class ContactValidator {

    /**
     * Verifica que el email tenga un formato básico aceptable.
     *
     * @param email dirección de correo a validar
     * @return {@code true} si el formato es válido
     */
    public boolean isValidEmail(String email) {
        return email != null && email.contains("@") && email.length() >= 5;
    }
}

public class UserController {

    private final ContactValidator validator;

    public void createUser(String email, String name) {
        if (!validator.isValidEmail(email)) {
            System.out.println("Email inválido");
            return;
        }
        // crear usuario...
    }
}

public class NewsletterService {

    private final ContactValidator validator;

    public void subscribe(String email) {
        if (!validator.isValidEmail(email)) {
            System.out.println("Email inválido");
            return;
        }
        // suscribir...
    }
}
```

Ahora la regla vive en un solo lugar. Cambiarla impacta a todos los consumidores automáticamente.

---

### Incorrecto — fórmula de negocio duplicada

```java
public class InvoiceService {

    public double calculateTotal(double subtotal) {
        return subtotal + (subtotal * 0.16);
    }
}

public class QuoteService {

    public double calculateTotal(double subtotal) {
        return subtotal + (subtotal * 0.16);
    }
}

public class ReceiptService {

    public double calculateWithTax(double amount) {
        return amount * 1.16;
    }
}
```

La tasa de impuesto (`0.16`) y la fórmula están triplicadas, incluso con variaciones de forma. Un cambio de tasa requiere buscar en todo el proyecto.

---

### Correcto — fórmula y constante en un único lugar

```java
/**
 * Centraliza los cálculos fiscales del sistema.
 */
public class TaxCalculator {

    private static final double TAX_RATE = 0.16;

    /**
     * Calcula el total de un monto aplicando el impuesto configurado.
     *
     * @param subtotal monto base antes de impuestos
     * @return monto total con impuesto incluido
     */
    public double applyTax(double subtotal) {
        return subtotal * (1 + TAX_RATE);
    }
}
```

---

### DRY vs. duplicación accidental

No toda similitud visual entre dos bloques de código es una violación DRY. Dos piezas de código que **se ven iguales pero responden a conceptos distintos** no deben fusionarse: si sus razones para cambiar son diferentes, unirlas crea un acoplamiento falso.

```java
// ❌ Fusión incorrecta — parecen iguales pero son conceptos distintos
public double calculateArea(double a, double b) {
    return a * b;
}
// Usado tanto para área de rectángulo (base × altura)
// como para precio total (cantidad × precio unitario)

// ✅ Separados porque responden a dominios distintos
public double calculateRectangleArea(double base, double height) {
    return base * height;
}

public double calculateLineTotal(double quantity, double unitPrice) {
    return quantity * unitPrice;
}
```

La pregunta correcta no es "¿se ven igual?" sino "¿cambiarían por la misma razón?".

---

### Señales de violación

| Señal | Descripción |
|---|---|
| Copiar y pegar un bloque con ajustes mínimos | La lógica debería extraerse a un método |
| La misma constante numérica o string en varios archivos | Centralizar en clase de constantes o enum |
| Cambiar una regla de negocio requiere modificar más de una clase | La lógica está duplicada entre clases |
| Tests que prueban la misma lógica en múltiples sitios | Señal de que esa lógica existe en múltiples sitios |
