---
title: design-clean-code
impact: HIGH
tags: diseño, clean-code, naming, legibilidad, expresividad
---

## El código se lee más veces de las que se escribe

Clean Code es el conjunto de prácticas que hacen que un programa sea fácil de leer, entender y modificar por cualquier persona, incluyendo quien lo escribió seis meses después. No es un conjunto de reglas estéticas: es una disciplina que reduce el costo de mantener software.

Esta regla cubre los pilares de Clean Code que no tienen archivo propio en esta skill: nombres expresivos, funciones pequeñas y ausencia de ruido. Las prácticas de retorno temprano y responsabilidad única tienen sus propias reglas; esta las complementa.

---

## Nombres que expresan intención

El nombre de cualquier identificador —variable, método, clase, parámetro— debe responder a tres preguntas sin necesitar un comentario: **qué es**, **para qué existe** y **cómo se usa**.

### Incorrecto — nombres crípticos o sin contexto

```java
int d;
int[] arr;
String s2;
boolean flag;

public List<int[]> getThem(List<int[]> l) {
    List<int[]> list = new ArrayList<>();
    for (int[] x : l) {
        if (x[0] == 4) list.add(x);
    }
    return list;
}
```

Ningún nombre comunica nada. El lector debe inferir el dominio leyendo la lógica.

### Correcto — nombres que describen el dominio

```java
int elapsedDays;
int[] studentGrades;
String confirmedEmail;
boolean isPaymentApproved;

private static final int STATUS_INDEX = 0;
private static final int FLAGGED      = 4;

public List<int[]> getFlaggedCells(List<int[]> gameBoard) {
    List<int[]> flaggedCells = new ArrayList<>();
    for (int[] cell : gameBoard) {
        if (cell[STATUS_INDEX] == FLAGGED) flaggedCells.add(cell);
    }
    return flaggedCells;
}
```

---

### Nombres de métodos: verbos que describen la acción

Los métodos hacen cosas. Su nombre debe ser un verbo o frase verbal que describa exactamente qué hacen, no cómo están implementados.

| Nombre problemático | Nombre correcto | Razón |
|---|---|---|
| `data()` | `fetchUserProfile()` | Los métodos hacen acciones |
| `process()` | `calculateMonthlyInterest()` | "process" no dice qué se procesa |
| `doStuff()` | `validateAndFormatAddress()` | Aunque este revela dos acciones — señal de SRP |
| `check()` | `hasEnoughBalance()` | Los booleanos usan prefijos `is`, `has`, `can` |
| `manager()` | `resolvePaymentMethod()` | "manager" es un sustantivo vacío |

```java
// ❌ Nombres vagos
public void handle(Order order) { ... }
public boolean verify(String input) { ... }
public Object get(int id) { ... }

// ✅ Nombres que describen la acción y el dominio
public void processShippingLabel(Order order) { ... }
public boolean isValidEmailFormat(String email) { ... }
public Product findProductById(int productId) { ... }
```

---

### Nombres de booleanos: prefijos que expresan condición

Las variables y métodos booleanos deben leerse como una pregunta cuya respuesta es sí o no.

```java
// ❌ Sin prefijo — ambiguo al leer condiciones
if (active) { ... }
if (paidOrder) { ... }
if (emailSent) { ... }

// ✅ Con prefijo — se leen como afirmaciones
if (isActive) { ... }
if (isOrderPaid) { ... }
if (wasEmailSent) { ... }

// ✅ Métodos booleanos
public boolean hasActiveSubscription(User user) { ... }
public boolean canProcessRefund(Order order) { ... }
public boolean isEmpty(List<?> items) { ... }
```

---

## No usar `var` salvo cuando el tipo es obvio

`var` reduce la verbosidad, pero oculta el tipo y dificulta la lectura cuando el lado derecho no lo revela claramente.

```java
// ❌ El tipo no es obvio — el lector debe buscar la firma de createReport()
var result = reportService.createReport(params);
result.export();

// ✅ El tipo es explícito
SalesReport report = reportService.createReport(params);
report.export();

// ✅ var es aceptable cuando el tipo ya aparece en la misma línea
var users = new ArrayList<User>();
var entry = Map.entry("key", 42);
```

---

## Funciones pequeñas con un único nivel de abstracción

Una función debe hacer una sola cosa y hacerla bien. El indicador más confiable de que una función hace demasiado es que sus líneas operan en niveles de abstracción distintos: algunas coordinan pasos de alto nivel y otras implementan detalles de bajo nivel en el mismo cuerpo.

### Incorrecto — mezcla de niveles de abstracción

```java
/**
 * Genera el reporte mensual de ventas.
 *
 * @param month mes a reportar
 * @return reporte formateado
 */
public String generateMonthlySalesReport(int month) {
    List<Sale> sales = salesRepository.findByMonth(month);

    double total = 0;
    for (Sale sale : sales) {
        total += sale.getAmount();
    }

    String header = "=== REPORTE MES " + month + " ===";
    StringBuilder body = new StringBuilder();
    for (Sale sale : sales) {
        body.append(sale.getDate())
            .append(" - ")
            .append(sale.getProduct())
            .append(": $")
            .append(sale.getAmount())
            .append("\n");
    }
    String footer = "TOTAL: $" + total;

    return header + "\n" + body + footer;
}
```

El método mezcla consulta de datos, cálculo de totales, formateo de líneas y ensamblado del reporte. Usa concatenación con `+` dentro de un bucle — patrón de rendimiento deficiente.

### Correcto — un nivel de abstracción por función

```java
/**
 * Genera el reporte mensual de ventas.
 *
 * @param month mes a reportar
 * @return reporte formateado como texto
 */
public String generateMonthlySalesReport(int month) {
    List<Sale> sales = salesRepository.findByMonth(month);
    double total = calculateTotal(sales);
    return buildReport(month, sales, total);
}

/**
 * Calcula el total acumulado de una lista de ventas.
 *
 * @param sales lista de ventas
 * @return suma de los montos
 */
private double calculateTotal(List<Sale> sales) {
    return sales.stream()
                .mapToDouble(Sale::getAmount)
                .sum();
}

/**
 * Ensambla el texto del reporte con encabezado, detalle y total.
 *
 * @param month mes del reporte
 * @param sales ventas del periodo
 * @param total total calculado
 * @return reporte completo como cadena de texto
 */
private String buildReport(int month, List<Sale> sales, double total) {
    return "=== REPORTE MES " + month + " ===\n"
         + formatSaleLines(sales)
         + "TOTAL: $" + total;
}

/**
 * Formatea cada venta como una línea de texto.
 *
 * @param sales lista de ventas a formatear
 * @return bloque de texto con una venta por línea
 */
private String formatSaleLines(List<Sale> sales) {
    StringBuilder lines = new StringBuilder();
    for (Sale sale : sales) {
        lines.append(sale.getDate())
             .append(" - ")
             .append(sale.getProduct())
             .append(": $")
             .append(sale.getAmount())
             .append("\n");
    }
    return lines.toString();
}
```

`generateMonthlySalesReport` ahora solo coordina. Cada colaborador privado opera en un único nivel de detalle. El cálculo del total usa streams — más expresivo y sin acumulador mutable.

---

## Ausencia de ruido

El código limpio no tiene elementos que no aporten información. El ruido obliga al lector a procesar texto sin obtener contexto nuevo.

### Incorrecto — nombres redundantes con el tipo o el contexto

```java
String nameString;
int countInt;
List<User> userList;
Map<String, Integer> dataMap;

public class UserManager {
    public User getUserObject(int userId) { ... }
    public List<User> getAllUsersList() { ... }
}
```

El sufijo `String`, `Int`, `List`, `Map` y `Object` repite lo que el tipo ya dice.

### Correcto — sin redundancia

```java
String name;
int count;
List<User> users;
Map<String, Integer> scoresByName;

public class UserRepository {
    public User findById(int userId) { ... }
    public List<User> findAll() { ... }
}
```

---

### Incorrecto — parámetros como flags booleanos

Un parámetro booleano anuncia que la función hace dos cosas distintas según su valor. Es una violación de SRP encubierta en la firma del método.

```java
// ❌ ¿Qué hace true? ¿Y false? Solo se entiende leyendo el cuerpo
renderReport(data, true);
createUser(dto, false);

public void renderReport(ReportData data, boolean isDetailed) {
    if (isDetailed) {
        renderFullReport(data);
    } else {
        renderSummary(data);
    }
}
```

### Correcto — dos métodos con nombres explícitos

```java
renderDetailedReport(data);
renderReportSummary(data);

public void renderDetailedReport(ReportData data) {
    renderFullReport(data);
}

public void renderReportSummary(ReportData data) {
    renderSummary(data);
}
```

---

## Números y cadenas con nombre

Todo valor literal que aparezca en la lógica debe tener un nombre que explique su significado. Los únicos literales aceptables en el código de negocio son `0`, `1` y cadenas en mensajes de log o excepciones.

```java
// ❌ ¿Qué significan 90, 0.1 y "GOLD"?
if (customer.getPurchases() > 90) {
    customer.setDiscount(0.1);
    customer.setTier("GOLD");
}

// ✅ Constantes con nombre en una clase utilitaria o enum
if (customer.getPurchases() > LoyaltyThresholds.GOLD_TIER_PURCHASES) {
    customer.setDiscount(LoyaltyThresholds.GOLD_DISCOUNT_RATE);
    customer.setTier(CustomerTier.GOLD);
}
```

Los valores mágicos únicamente se permiten dentro de mensajes de log y en mensajes de excepción o throw.

---

## Simetría en el diseño

Las operaciones relacionadas deben tener nombres, firmas y comportamientos paralelos. La asimetría entre métodos que hacen lo opuesto o que pertenecen al mismo concepto genera confusión.

```java
// ❌ Asimétrico — uno recibe id, el otro recibe objeto; uno retorna, el otro imprime
public User loadUser(int id) { ... }
public void printUserData(User user) { ... }

// ✅ Simétrico — mismo nivel de abstracción, misma forma
public void saveOrder(Order order) { ... }
public Order loadOrder(int orderId) { ... }

public void enableAccount(int accountId) { ... }
public void disableAccount(int accountId) { ... }
```

---

## Comentarios: cuándo sí y cuándo no

El buen código no necesita comentarios inline para explicarse. Un comentario que parafrasea lo que el código ya dice es ruido.

```java
// ❌ El comentario repite el código
// Incrementa el contador
counter++;

// ❌ El comentario explica lógica que el nombre del método debería aclarar
// Si el usuario tiene más de 2 años de membresía, aplicar 15% de descuento
if (user.getMembershipYears() >= 2) {
    price *= 0.85;
}
```

```java
// ✅ El código se explica solo
counter++;

// ✅ El nombre del método elimina la necesidad del comentario
if (hasLongTermMembership(user)) {
    price = applyLoyaltyDiscount(price);
}
```

Los comentarios sí son apropiados para:
- **Javadoc** en métodos públicos de APIs y librerías
- **Razones no obvias** de una decisión de diseño (`// RFC 3986 §3.3 exige este encoding`)
- **Advertencias** sobre efectos secundarios conocidos
