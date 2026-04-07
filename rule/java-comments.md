---
title: java-comments
impact: HIGH
tags: javadoc, comentarios, documentación, inline-comments, java
---

## Los comentarios documentan el contrato, no la implementación

Un comentario bien puesto responde a **¿por qué?**, no a **¿qué?** ni a **¿cómo?**. Si el código está bien nombrado, la implementación se explica sola. Cuando se necesita comentar *qué* hace algo, generalmente es señal de que el código necesita refactorización, no más comentarios.

Este proyecto usa **exclusivamente Javadoc** (`/** ... */`) como formato de comentario. Los comentarios inline (`//`) y de bloque (`/* ... */`) están prohibidos en código entregado.

---

## Prohibición de comentarios inline `//`

Los comentarios `//` dentro del cuerpo de un método son ruido. Indican una de estas condiciones:

- El nombre del método o variable no es suficientemente expresivo → renombrar
- El bloque es demasiado largo y hace más de una cosa → extraer método
- Se está explicando una decisión de implementación que debería vivir en un commit message o ticket → no en el código

```java
// ❌ Comentario que repite lo que el código ya dice
public void processOrder(Order order) {
    // validar que el pedido no sea nulo
    Objects.requireNonNull(order, "El pedido no puede ser nulo");

    // calcular el total con descuento
    BigDecimal total = order.getSubtotal().multiply(BigDecimal.ONE.subtract(order.getDiscount()));

    // guardar en base de datos
    orderRepository.save(order);
}

// ✅ El código se explica solo — sin comentarios inline
public void processOrder(Order order) {
    Objects.requireNonNull(order, "El pedido no puede ser nulo");
    BigDecimal totalWithDiscount = calculateDiscountedTotal(order);
    orderRepository.save(order.withTotal(totalWithDiscount));
}

private BigDecimal calculateDiscountedTotal(Order order) {
    return order.getSubtotal().multiply(BigDecimal.ONE.subtract(order.getDiscount()));
}
```

### Única excepción: supresiones de warnings

La única forma de `//` o anotaciones inline tolerada es acompañar un `@SuppressWarnings` o un `// NOSONAR` cuando es estrictamente necesario, con una justificación en la misma línea:

```java
@SuppressWarnings("unchecked") // cast seguro: verificado elemento a elemento antes de llegar aquí
List<User> users = (List<User>) rawList;
```

---

## Cuándo sí se requiere Javadoc

El estándar Oracle establece que Javadoc documenta el **contrato público** de una API: qué hace, qué recibe, qué devuelve, qué lanza y bajo qué condiciones. No documenta la implementación.

### Requiere Javadoc obligatoriamente

| Elemento | Razón |
|---|---|
| Toda clase o interfaz `public` | Define un contrato que otros consumen |
| Todo método `public` o `protected` no trivial | Su firma no basta para describir precondiciones ni efectos |
| Todo constructor `public` o `protected` con parámetros | Las precondiciones no son evidentes por el tipo |
| Constantes `public static final` con semántica de negocio | El nombre no siempre explica el valor ni su uso |
| Métodos `@Override` que añaden comportamiento no documentado en el padre | La herencia de Javadoc aplica, pero si hay restricciones nuevas, deben documentarse |

### No requiere Javadoc

| Elemento | Razón |
|---|---|
| Getters y setters triviales (solo acceso a campo) | El nombre ya lo describe completamente |
| Métodos `private` con nombre expresivo | No son API; si son complejos, extraer y renombrar |
| Constructores sin parámetros o con parámetros obvios por el contexto | `new OrderId(UUID.randomUUID())` no necesita documentación |
| `@Override` que no añade restricciones nuevas | Javadoc se hereda automáticamente del padre |
| Clases internas privadas o de implementación | No son contratos públicos |

---

## Formato correcto de Javadoc

La primera oración es la más importante: el Javadoc tool la usa como resumen en índices y tooltips. Debe ser completa y concisa por sí sola.

```java
// ❌ Primera oración débil, @param repite el tipo, @return vago
/**
 * Este método hace el cálculo del descuento.
 *
 * @param subtotal el subtotal
 * @param discountRate la tasa
 * @return el resultado
 */
public BigDecimal applyDiscount(BigDecimal subtotal, BigDecimal discountRate) { ... }

// ✅ Primera oración completa, @param describe restricciones, @throws documenta contratos
/**
 * Aplica una tasa de descuento al subtotal y retorna el monto neto resultante.
 *
 * @param subtotal monto base antes del descuento; debe ser mayor o igual a cero
 * @param discountRate porcentaje de descuento expresado como fracción (0.0–1.0)
 * @return monto después de aplicar el descuento
 * @throws IllegalArgumentException si {@code subtotal} es negativo o {@code discountRate} está fuera del rango [0, 1]
 */
public BigDecimal applyDiscount(BigDecimal subtotal, BigDecimal discountRate) { ... }
```

### Reglas de formato

```java
/**
 * Primera oración: resumen completo que termina en punto.
 *
 * <p>Párrafo adicional si el contrato lo requiere. Usar {@code NombreClase}
 * para referencias a código inline, y {@link OtraClase#metodo} para enlaces.
 *
 * @param nombre     descripción de la restricción o semántica, no del tipo
 * @param otroNombre descripción; indicar explícitamente si puede ser {@code null}
 * @return           descripción del valor retornado y su semántica
 * @throws TipoExcepcion condición exacta que la dispara
 */
```

- No comenzar con "Este método..." ni "Esta clase..." — Oracle lo desaconseja explícitamente; empezar con el verbo en tercera persona singular: "Calcula...", "Retorna...", "Valida..."
- `@param` describe **restricciones y semántica**, no el tipo (el tipo ya está en la firma)
- `@return` describe **qué representa** el valor, no solo su tipo
- `@throws` solo para excepciones que el llamador debe anticipar (generalmente `unchecked` con condición de negocio)
- Omitir `@param`, `@return` o `@throws` si no aportan información más allá de la firma

---

## Javadoc en interfaces vs implementaciones

El contrato se documenta en la **interfaz**. La implementación hereda el Javadoc automáticamente vía `@inheritDoc` o simplemente omitiendo el comentario. Solo se agrega Javadoc en la implementación si introduce restricciones adicionales.

```java
public interface PaymentGateway {

    /**
     * Procesa un cargo y retorna el identificador de la transacción aprobada.
     *
     * @param amount  monto a cobrar; debe ser mayor a cero
     * @param card    datos de la tarjeta; no puede ser {@code null}
     * @return identificador único de la transacción
     * @throws PaymentDeclinedException si el cargo es rechazado por el emisor
     */
    String charge(BigDecimal amount, CardDetails card);
}

// ✅ Sin Javadoc en la implementación — se hereda de la interfaz
public class StripePaymentGateway implements PaymentGateway {

    @Override
    public String charge(BigDecimal amount, CardDetails card) {
        // implementación
    }
}

// ✅ Con Javadoc solo si agrega restricciones nuevas
public class SandboxPaymentGateway implements PaymentGateway {

    /**
     * {@inheritDoc}
     *
     * <p>En entorno sandbox, montos mayores a 9999.99 siempre retornan rechazo
     * para simular límites de crédito.
     */
    @Override
    public String charge(BigDecimal amount, CardDetails card) {
        // implementación
    }
}
```

---

## Señales de violación

| Señal | Descripción |
|---|---|
| Comentario `//` dentro del cuerpo de un método | Eliminar: renombrar, extraer método, o mover al commit message |
| `/* ... */` de bloque dentro de código | Mismo criterio que `//` |
| Javadoc con `@param` que repite el nombre del tipo | Reescribir para describir restricciones o semántica |
| Javadoc que empieza con "Este método..." | Reescribir con verbo en tercera persona: "Calcula...", "Retorna..." |
| Método `public` complejo sin Javadoc | Agregar contrato mínimo: qué hace, qué lanza |
| Getter/setter trivial con Javadoc vacío o redundante | Eliminar el Javadoc |
| Implementación de interfaz con Javadoc duplicado sin agregar nada | Eliminar y dejar que se herede |
