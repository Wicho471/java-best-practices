---
title: typing-no-var
impact: MEDIUM
tags: tipado, legibilidad, java21, estilo
---

## Prohibido `var` — siempre tipado explícito

La palabra clave `var` (inferencia de tipo local, Java 10+) está **prohibida** en todo el proyecto. Toda declaración de variable debe tener su tipo explícito. Esto aplica sin excepción a variables locales, parámetros de lambdas, y bucles `for`.

### Por qué no `var` en este proyecto

`var` sacrifica legibilidad en favor de brevedad. En un proyecto con múltiples capas, entidades JPA, genéricos (`List<RequestCategory>`, `Map<ServiceCategory, List<Service>>`), y colaboradores de distintos niveles, el tipo explícito permite entender el flujo de datos sin necesidad de navegar a la declaración del método que lo devuelve.

### Incorrecto

```java
// ❌ var oculta el tipo de retorno — el lector debe inferirlo del método
var client = clientRepository.findById(dto.clientId())
        .orElseThrow(() -> new ResourceNotFoundException("Cliente no encontrado."));

// ❌ var en colección genérica — ambiguo sin conocer el repositorio
var scenarios = request.getQuoteScenarios();

// ❌ var en un Map con tipos complejos — completamente ilegible
var groupedMap = allServices.stream()
        .collect(Collectors.groupingBy(Service::getCategory));

// ❌ var en bucle foreach
for (var rs : request.getRequestServices()) {
    // ...
}

// ❌ var con BigDecimal — pérdida del tipo numérico exacto
var totalBase = request.getRequestServices().stream()
        .map(rs -> rs.getBasePrice().multiply(new BigDecimal(rs.getQuantity())))
        .reduce(BigDecimal.ZERO, BigDecimal::add);
```

### Correcto

```java
// ✅ Tipo explícito: el lector sabe que es un Client sin consultar el repositorio
Client client = clientRepository.findById(dto.clientId())
        .orElseThrow(() -> new ResourceNotFoundException("Cliente no encontrado."));

// ✅ Tipo explícito en colección
List<QuoteScenario> scenarios = request.getQuoteScenarios();

// ✅ Map con tipos completos — sin ambigüedad
Map<ServiceCategory, List<Service>> groupedMap = allServices.stream()
        .collect(Collectors.groupingBy(Service::getCategory));

// ✅ Tipo explícito en bucle foreach
for (RequestService rs : request.getRequestServices()) {
    WorkService ws = new WorkService();
    ws.setWork(savedWork);
    ws.setService(rs.getService());
}

// ✅ BigDecimal explícito
BigDecimal totalBase = request.getRequestServices().stream()
        .map(rs -> rs.getBasePrice().multiply(new BigDecimal(rs.getQuantity())))
        .reduce(BigDecimal.ZERO, BigDecimal::add);
```

### Contextos donde el tipo explícito es especialmente importante

- Retornos de repositorios JPA (`Optional<T>`, `List<T>`, entidades)
- Streams y colecciones con genéricos anidados
- Operaciones con `BigDecimal`, `LocalDateTime`, `UUID`
- Variables de estado en lógica de negocio (`WorkStatus`, `RequestStatus`)
- Cualquier objeto que luego se pase a otro método — el tipo documenta la intención
