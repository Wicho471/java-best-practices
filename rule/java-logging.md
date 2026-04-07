---
title: java-logging
impact: CRITICAL
tags: logging, slf4j, log4j, system-out, lombok, slf4j, producción, java
---

## `System.out.println` está prohibido — usa un framework de logging

`System.out.println` es una práctica fatal en cualquier aplicación que va a producción:

| Problema | Consecuencia |
|---|---|
| No tiene niveles de severidad | No puedes silenciar debug en producción sin modificar código |
| No se puede desactivar en runtime | Siempre imprime, aunque el sistema esté bajo carga máxima |
| Sin metadatos | No registra fecha, hora, hilo de ejecución ni clase de origen |
| No es thread-safe garantizado | En concurrencia, las líneas pueden entrelazarse |
| Sin destino configurable | Solo escribe a stdout — sin archivos, sin sistemas centralizados |
| No hay correlación de trazas | Imposible rastrear una operación a través de múltiples llamadas |

Un framework de logging (`SLF4J` + implementación, `Log4j 2`, etc.) resuelve todos estos problemas con configuración externa, sin tocar el código.

---

## Declaración del logger

### Sin Lombok — declaración manual

```java
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

public class OrderService {

    private static final Logger log = LoggerFactory.getLogger(OrderService.class);

    // ...
}
```

### Con Lombok — `@Slf4j` (recomendado)

```java
import lombok.extern.slf4j.Slf4j;

@Slf4j
public class OrderService {
    // Lombok inyecta: private static final Logger log = LoggerFactory.getLogger(OrderService.class);
    // El campo 'log' está disponible directamente
}
```

> `@Slf4j` es la anotación estándar para la fachada SLF4J. Si tu proyecto usa Log4j 2 directamente (sin SLF4J), Lombok tiene `@Log4j2`. Usa siempre la que corresponda a tu stack, pero prefiere SLF4J como fachada porque desacopla el código del logger de la implementación concreta.

---

## Niveles de severidad y cuándo usarlos

| Nivel | Cuándo usarlo |
|---|---|
| `TRACE` | Flujo interno muy detallado — solo en desarrollo local para debugging profundo |
| `DEBUG` | Información útil para diagnosticar problemas — desactivado en producción por defecto |
| `INFO` | Eventos normales del sistema: inicio, fin de operaciones, decisiones de negocio relevantes |
| `WARN` | Situaciones anómalas pero recuperables: reintentos, degradación, valores inesperados no fatales |
| `ERROR` | Errores que impiden completar una operación: excepciones no controladas, fallos de integración |

```java
@Slf4j
@RequiredArgsConstructor
public class OrderProcessor {

    private final OrderRepository orderRepository;
    private final PaymentGateway paymentGateway;

    public Order processOrder(Long orderId) {
        log.debug("Iniciando procesamiento de pedido id={}", orderId);

        Order order = orderRepository.findById(orderId)
            .orElseThrow(() -> {
                log.warn("Pedido no encontrado id={}", orderId);
                return new OrderNotFoundException(orderId);
            });

        try {
            PaymentResult result = paymentGateway.charge(order);
            log.info("Pago procesado exitosamente orderId={} transactionId={}", 
                     orderId, result.getTransactionId());
            return order.markAsPaid(result);

        } catch (PaymentGatewayException e) {
            log.error("Fallo al procesar pago orderId={} motivo={}", orderId, e.getMessage(), e);
            throw new OrderPaymentException(orderId, e);
        }
    }
}
```

---

## Parametrización de mensajes — nunca concatenar strings

La parametrización con `{}` es fundamental: SLF4J **no evalúa** los argumentos si el nivel está desactivado. La concatenación de strings se ejecuta siempre, aunque el mensaje nunca se imprima.

```java
// ❌ Concatenación — el toString() y la concatenación ocurren siempre, incluso si DEBUG está off
log.debug("Procesando pedido: " + order.toString() + " para cliente " + customer.getName());

// ❌ String.format — mismo problema: se evalúa antes de llegar al logger
log.debug(String.format("Pedido %d procesado en %dms", orderId, elapsed));

// ✅ Parametrización — los argumentos solo se evalúan si el nivel está activo
log.debug("Procesando pedido id={} customerId={}", order.getId(), customer.getId());
log.info("Pedido procesado id={} tiempo={}ms", orderId, elapsed);
```

---

## Logging de excepciones

Pasa siempre la excepción como **último argumento** (sin `{}`). SLF4J la detecta automáticamente e imprime el stack trace completo.

```java
try {
    externalService.call();
} catch (ExternalServiceException e) {
    // ✅ Mensaje con contexto + excepción como último argumento
    log.error("Fallo al llamar servicio externo endpoint={} intentos={}", endpoint, attempts, e);
}

// ❌ Solo el mensaje — se pierde el stack trace
log.error("Fallo al llamar servicio externo: " + e.getMessage());

// ❌ e.printStackTrace() — vuelve a los problemas de System.out
e.printStackTrace();
```

---

## Logging con contexto enriquecido — MDC

El `MDC` (Mapped Diagnostic Context) adjunta metadatos al hilo de ejecución actual. Todos los mensajes de log emitidos en ese hilo incluirán esos datos automáticamente, sin pasarlos como argumento en cada llamada.

```java
import org.slf4j.MDC;

// Típico en el punto de entrada de una operación (handler, listener, interceptor, etc.)
public void handleRequest(String requestId, String userId, Runnable operation) {
    MDC.put("requestId", requestId);
    MDC.put("userId", userId);

    try {
        operation.run();
    } finally {
        MDC.clear();    // siempre limpiar al final — evitar fugas en pools de hilos
    }
}

// En cualquier clase del flujo — requestId y userId se adjuntan automáticamente
@Slf4j
public class OrderProcessor {
    public void processOrder(Long orderId) {
        log.info("Procesando pedido id={}", orderId);
        // Output: [requestId=abc123][userId=42] Procesando pedido id=99
    }
}
```

---

## Qué NO loguear

```java
// ❌ Nunca loguear datos sensibles
log.info("Usuario autenticado email={} password={}", email, password);
log.debug("Token generado: {}", jwtToken);
log.info("Tarjeta procesada número={}", cardNumber);

// ✅ Loguear solo identificadores o datos enmascarados
log.info("Usuario autenticado userId={}", userId);
log.debug("Token generado para userId={}", userId);
log.info("Pago procesado últimos4={}", cardNumber.substring(cardNumber.length() - 4));
```

---

## Señales de violación

| Señal | Descripción |
|---|---|
| `System.out.println(...)` en cualquier clase | Reemplazar con `log.info(...)` o el nivel apropiado |
| `System.err.println(...)` | Reemplazar con `log.error(...)` |
| `e.printStackTrace()` | Reemplazar con `log.error("mensaje", e)` |
| Concatenación de strings en `log.debug(...)` | Usar parametrización con `{}` |
| `log.error(e.getMessage())` sin pasar la excepción | Pasar `e` como último argumento |
| Logger declarado como campo de instancia (no `static`) | Debe ser `private static final` (o usar `@Slf4j`) |
| `MDC.put(...)` sin `MDC.clear()` en finally | Fuga de contexto en pools de hilos |
| Datos sensibles en mensajes de log | Enmascarar o reemplazar con identificadores |
