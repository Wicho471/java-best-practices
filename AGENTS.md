# Java Best Practices — AGENTS.md

> Documento compilado. Generado desde `rule/*.md` + `SKILL.md`.
> Para la versión modular instalable: `npx skills add org.axolotlj/java-best-practices`

---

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

---

---
title: design-composition-over-inheritance
impact: HIGH
tags: diseño, composicion, herencia, acoplamiento, flexibilidad
---

## "Tiene un" es más flexible que "Es un"

La herencia de clases crea una de las formas más fuertes de acoplamiento en orientación a objetos: la subclase depende de los detalles internos de su padre, hereda todo su comportamiento —lo necesite o no— y cualquier cambio en la clase base impacta a todas sus hijas.

La composición construye comportamiento complejo ensamblando objetos más simples. En lugar de que una clase *sea* algo, *tiene* los colaboradores que necesita para hacer su trabajo.

La regla práctica: **usa herencia solo cuando la relación "es un" es genuina e invariable**. Cuando la relación es "actúa como", "puede hacer" o "usa", usa composición o interfaces.

---

### Incorrecto — herencia para reutilizar código

El objetivo es reutilizar la lógica de logging y persistencia. Se usa herencia como atajo.

```java
public class BaseService {

    protected void log(String message) {
        System.out.println("[LOG] " + message);
    }

    protected void save(Object entity) {
        System.out.println("Guardando: " + entity);
    }
}

public class UserService extends BaseService {

    public void createUser(String name) {
        log("Creando usuario: " + name);
        save(new User(name));
    }
}

public class OrderService extends BaseService {

    public void createOrder(String product) {
        log("Creando orden: " + product);
        save(new Order(product));
    }
}
```

`UserService` y `OrderService` no *son* `BaseService`. Heredan de ella solo para reutilizar dos métodos. Si `BaseService` agrega un método o cambia de comportamiento, ambas subclases se ven afectadas aunque no lo necesiten.

---

### Correcto — composición con colaboradores inyectados

```java
/**
 * Registra eventos del sistema.
 */
public class Logger {

    /**
     * Emite un mensaje informativo.
     *
     * @param message mensaje a registrar
     */
    public void log(String message) {
        System.out.println("[LOG] " + message);
    }
}

/**
 * Persiste entidades en el almacenamiento configurado.
 */
public class Repository {

    /**
     * Guarda una entidad.
     *
     * @param entity entidad a persistir
     */
    public void save(Object entity) {
        System.out.println("Guardando: " + entity);
    }
}

/**
 * Gestiona la creación y ciclo de vida de usuarios.
 */
public class UserService {

    private final Logger logger;
    private final Repository repository;

    /**
     * Construye el servicio con sus colaboradores.
     *
     * @param logger     registrador de eventos
     * @param repository repositorio de persistencia
     */
    public UserService(Logger logger, Repository repository) {
        this.logger     = logger;
        this.repository = repository;
    }

    /**
     * Crea un nuevo usuario en el sistema.
     *
     * @param name nombre del usuario
     */
    public void createUser(String name) {
        logger.log("Creando usuario: " + name);
        repository.save(new User(name));
    }
}
```

`UserService` *tiene* un logger y un repositorio. No *es* ninguno de los dos. Cada colaborador puede cambiar, ser reemplazado o mockeado de forma independiente.

---

### Incorrecto — herencia que rompe encapsulamiento

La herencia expone los internos de la clase padre a la hija. Las subclases frecuentemente dependen de detalles de implementación que se suponen privados.

```java
public class Stack<T> extends ArrayList<T> {

    /**
     * Apila un elemento.
     *
     * @param element elemento a apilar
     */
    public void push(T element) {
        add(element);
    }

    /**
     * Desapila el elemento superior.
     *
     * @return elemento removido
     */
    public T pop() {
        return remove(size() - 1);
    }
}
```

`Stack` hereda de `ArrayList` para reutilizar almacenamiento, pero un `Stack` no *es* una `ArrayList`. El problema: como `Stack` extiende `ArrayList`, quien tenga una referencia de tipo `ArrayList` puede llamar `add()`, `remove(0)` o `clear()` directamente, rompiendo las invariantes de la pila.

---

### Correcto — composición que protege las invariantes

```java
/**
 * Estructura de datos que opera bajo el principio LIFO.
 *
 * @param <T> tipo de elementos almacenados
 */
public class Stack<T> {

    private final List<T> elements = new ArrayList<>();

    /**
     * Apila un elemento en la cima.
     *
     * @param element elemento a agregar
     */
    public void push(T element) {
        elements.add(element);
    }

    /**
     * Retira y retorna el elemento en la cima.
     *
     * @return elemento superior
     * @throws NoSuchElementException si la pila está vacía
     */
    public T pop() {
        if (elements.isEmpty()) throw new NoSuchElementException("La pila está vacía");
        return elements.remove(elements.size() - 1);
    }

    /**
     * Retorna el elemento en la cima sin retirarlo.
     *
     * @return elemento superior
     * @throws NoSuchElementException si la pila está vacía
     */
    public T peek() {
        if (elements.isEmpty()) throw new NoSuchElementException("La pila está vacía");
        return elements.get(elements.size() - 1);
    }

    /**
     * Indica si la pila no contiene elementos.
     *
     * @return {@code true} si está vacía
     */
    public boolean isEmpty() {
        return elements.isEmpty();
    }
}
```

`ArrayList` es un detalle de implementación interno. Nadie puede violarlo desde afuera.

---

### Cuándo sí usar herencia

La herencia es apropiada cuando la relación "es un" es genuina, estable y el comportamiento heredado es realmente compartido:

| Situación | Herencia apropiada |
|---|---|
| `Circle` y `Rectangle` extienden `Shape` | ✅ Ambos *son* formas geométricas |
| `Dog` y `Cat` extienden `Animal` | ✅ Ambos *son* animales con comportamiento común real |
| `AdminUser` extiende `User` para reutilizar campos | ⚠️ Evaluar: ¿los roles no serían un campo? |
| `EmailService` extiende `BaseService` para logging | ❌ No es un `BaseService`; usa composición |
| `Stack` extiende `ArrayList` para almacenamiento | ❌ No es una lista; usa composición |

---

### Señales de que la herencia es incorrecta

| Señal | Descripción |
|---|---|
| La subclase sobreescribe y vacía métodos del padre | El comportamiento heredado no aplica |
| Se hereda solo para reutilizar un par de métodos | El motivo es conveniencia, no relación conceptual |
| La jerarquía tiene más de 2-3 niveles de profundidad | Indica rigidez creciente |
| Cambiar la clase base rompe subclases que no usan lo cambiado | El acoplamiento es demasiado fuerte |

---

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

---

---
title: design-early-return
impact: HIGH
tags: diseño, early-return, guard-clause, fail-fast, legibilidad
---

## Falla rápido y retorna temprano

Estas dos ideas son la misma estrategia aplicada en distintos contextos:

- **Fail Fast**: si una condición es inválida, detén la ejecución de inmediato y de forma visible. No dejes que el error viaje silencioso hasta manifestarse como un `NullPointerException` o un resultado incorrecto cien líneas después.
- **Early Return**: aplica Fail Fast mediante cláusulas de guarda al inicio del método. Valida las precondiciones primero, retorna o lanza de inmediato si no se cumplen, y deja que el camino principal del método corra sin anidación.

Juntas eliminan la anidación defensiva y hacen que los errores sean detectables en el punto exacto donde ocurren.

---

### Incorrecto — anidación profunda en lugar de guardas

```java
/**
 * Calcula el descuento aplicable a un precio dado.
 *
 * @param price    precio base
 * @param customer cliente que realiza la compra
 * @return precio con descuento aplicado
 */
public double applyDiscount(double price, Customer customer) {
    if (price > 0) {
        if (customer != null) {
            if (customer.isActive()) {
                if (customer.getMembershipYears() >= 2) {
                    return price * 0.85;
                } else {
                    return price * 0.95;
                }
            } else {
                return price;
            }
        } else {
            return price;
        }
    } else {
        return 0;
    }
}
```

Cuatro niveles de anidación para lógica que puede leerse de forma plana. El camino feliz está enterrado en el centro.

---

### Correcto — guardas al inicio, camino principal sin anidación

```java
/**
 * Calcula el descuento aplicable a un precio dado.
 *
 * @param price    precio base; si es cero o negativo, retorna 0
 * @param customer cliente que realiza la compra; si es nulo o inactivo, no aplica descuento
 * @return precio con descuento aplicado
 */
public double applyDiscount(double price, Customer customer) {
    if (price <= 0)                              return 0;
    if (customer == null || !customer.isActive()) return price;
    if (customer.getMembershipYears() >= 2)      return price * 0.85;
    return price * 0.95;
}
```

Las guardas descartan los casos inválidos primero. El lector llega al camino principal sin haber acumulado contexto de condiciones anteriores.

---

### Incorrecto — validación tardía que llega demasiado tarde

```java
/**
 * Registra un producto en el inventario.
 *
 * @param product producto a registrar
 */
public void registerProduct(Product product) {
    String code       = generateCode(product.getName());     // NullPointerException aquí
    double taxedPrice = product.getPrice() * 1.16;
    String category   = resolveCategory(product.getType());

    if (product == null) {
        System.out.println("Producto nulo");
    } else {
        inventory.add(new ProductEntry(code, taxedPrice, category));
    }
}
```

La validación del nulo llega después de tres operaciones que ya habrían lanzado `NullPointerException`. El programa falla de forma oscura antes de llegar al `if`.

---

### Correcto — Fail Fast: la validación ocurre antes de cualquier operación

```java
/**
 * Registra un producto en el inventario.
 *
 * @param product producto a registrar
 */
public void registerProduct(Product product) {
    if (product == null) {
        System.out.println("Producto nulo, registro cancelado");
        return;
    }

    String code       = generateCode(product.getName());
    double taxedPrice = product.getPrice() * 1.16;
    String category   = resolveCategory(product.getType());

    inventory.add(new ProductEntry(code, taxedPrice, category));
}
```

---

### Fail Fast con excepción cuando el argumento nulo es un bug

Retornar silenciosamente solo es correcto cuando un valor ausente es un caso legítimo de negocio. Cuando un nulo indica un error de programación —nunca debería llegar nulo aquí— la forma correcta es lanzar de inmediato con `Objects.requireNonNull()`:

```java
/**
 * Transfiere saldo entre dos cuentas.
 *
 * @param origin      cuenta de origen
 * @param destination cuenta de destino
 * @param amount      monto a transferir
 * @throws NullPointerException     si alguna cuenta es nula
 * @throws IllegalArgumentException si el monto no es positivo
 */
public void transfer(Account origin, Account destination, double amount) {
    Objects.requireNonNull(origin,      "La cuenta de origen no puede ser nula");
    Objects.requireNonNull(destination, "La cuenta de destino no puede ser nula");
    if (amount <= 0) throw new IllegalArgumentException("El monto debe ser positivo: " + amount);

    origin.debit(amount);
    destination.credit(amount);
}
```

| Situación | Técnica correcta |
|---|---|
| Valor ausente es un caso de negocio válido | `return` o `return valorPorDefecto` |
| Argumento nulo indica un bug del llamador | `Objects.requireNonNull()` |
| Precondición de negocio violada | `throw new IllegalArgumentException(...)` |
| Método `void` con condición que cancela la operación | `return;` sin valor |

---

### Incorrecto — `else` redundante tras `return`

```java
/**
 * Devuelve el nivel académico de una calificación.
 *
 * @param grade calificación numérica de 0 a 10
 * @return descripción del nivel
 */
public String getGradeLevel(int grade) {
    if (grade >= 9) {
        return "Excelente";
    } else {
        if (grade >= 7) {
            return "Aprobado";
        } else {
            return "Reprobado";
        }
    }
}
```

Cuando un bloque `if` termina en `return`, el `else` es ruido. Añade sangría sin aportar información nueva.

---

### Correcto — sin `else` tras `return`

```java
/**
 * Devuelve el nivel académico de una calificación.
 *
 * @param grade calificación numérica de 0 a 10
 * @return descripción del nivel
 */
public String getGradeLevel(int grade) {
    if (grade >= 9) return "Excelente";
    if (grade >= 7) return "Aprobado";
    return "Reprobado";
}
```

---

### Optional como alternativa a nulos en valores de retorno

Cuando un método puede no encontrar un resultado (no es un error, sino un caso válido), `Optional<T>` expresa esa posibilidad de forma explícita en la firma, eliminando la necesidad de documentar y verificar nulos manualmente.

```java
// ❌ El llamador puede olvidar verificar el nulo
public User findByEmail(String email) {
    // retorna null si no existe
}

// ✅ El contrato es explícito: puede o no haber un usuario
public Optional<User> findByEmail(String email) {
    return users.stream()
                .filter(u -> u.getEmail().equals(email))
                .findFirst();
}

// Uso correcto de Optional — sin get() directo
findByEmail("ana@example.com")
    .ifPresent(user -> notificationSender.send(user, "Bienvenida"));
```

> **Regla**: usar `Optional` solo en valores de retorno. No como parámetro de método ni como campo de clase.

---

---
title: design-error-handling
impact: HIGH
tags: errores, manejo-errores, optional, result, excepciones, flujo, diseño
---

## El manejo de errores no debe contaminar el flujo principal

El manejo de errores es una responsabilidad separada de la lógica de negocio. Cuando ambas coexisten en el mismo bloque de código, el resultado es un método que hace demasiado: implementa la lógica Y gestiona sus fallos.

La estrategia correcta depende de qué representa el "error": ¿es un caso de negocio válido, un bug del llamador o una falla de infraestructura?

---

## Tres situaciones, tres estrategias

| Situación | Estrategia |
|---|---|
| El valor puede o no existir — ambos casos son válidos | `Optional<T>` en el retorno |
| El argumento viola una precondición — es un bug | `throw` inmediato (`IllegalArgumentException`, `requireNonNull`) |
| La operación falló por razones externas (BD, red, etc.) | Excepción de dominio unchecked |

---

## Separar el manejo de errores del flujo de negocio

### Incorrecto — lógica y manejo de error entrelazados

```java
public class OrderService {

    /**
     * Procesa una orden de compra.
     */
    public String processOrder(int orderId, int customerId) {
        Order order = orderRepository.findById(orderId);
        if (order == null) {
            log.warn("Orden {} no encontrada", orderId);
            return "ERROR: orden no encontrada";
        }

        Customer customer = customerRepository.findById(customerId);
        if (customer == null) {
            log.warn("Cliente {} no encontrado", customerId);
            return "ERROR: cliente no encontrado";
        }

        if (!customer.isActive()) {
            return "ERROR: cliente inactivo";
        }

        try {
            paymentGateway.charge(customer, order.getTotal());
        } catch (Exception e) {
            log.error("Fallo al cobrar la orden {}", orderId, e);
            return "ERROR: fallo en el pago";
        }

        order.markAsProcessed();
        orderRepository.save(order);
        return "OK";
    }
}
```

El método mezcla búsqueda, validación, pago y persistencia con su propio manejo de errores. Retorna `String` para comunicar errores — el llamador debe parsear el string para saber qué ocurrió.

---

### Correcto — flujo limpio con excepciones de dominio

```java
public class OrderService {

    /**
     * Procesa una orden de compra.
     *
     * @param orderId    identificador de la orden
     * @param customerId identificador del cliente
     * @throws OrderNotFoundException    si la orden no existe
     * @throws CustomerNotFoundException si el cliente no existe
     * @throws InactiveCustomerException si el cliente no está activo
     * @throws PaymentFailedException    si el cobro no pudo completarse
     */
    public void processOrder(int orderId, int customerId) {
        Order    order    = findOrderOrThrow(orderId);
        Customer customer = findActiveCustomerOrThrow(customerId);

        chargeCustomer(customer, order);
        finalizeOrder(order);
    }

    private Order findOrderOrThrow(int orderId) {
        return orderRepository.findById(orderId)
            .orElseThrow(() -> new OrderNotFoundException(orderId));
    }

    private Customer findActiveCustomerOrThrow(int customerId) {
        Customer customer = customerRepository.findById(customerId)
            .orElseThrow(() -> new CustomerNotFoundException(customerId));

        if (!customer.isActive()) throw new InactiveCustomerException(customerId);
        return customer;
    }

    private void chargeCustomer(Customer customer, Order order) {
        try {
            paymentGateway.charge(customer, order.getTotal());
        } catch (GatewayException e) {
            throw new PaymentFailedException(order.getId(), e);
        }
    }

    private void finalizeOrder(Order order) {
        order.markAsProcessed();
        orderRepository.save(order);
    }
}
```

El método principal lee como una secuencia de pasos de negocio. Los errores se gestionan en los colaboradores privados y se propagan como excepciones con nombre. El llamador (controlador) decide cómo presentarlos.

---

## `Optional` para ausencias legítimas en retornos

Cuando un método puede no encontrar un resultado y eso **no es un error**, `Optional<T>` comunica esa posibilidad en la firma.

### Incorrecto — retornar `null` para ausencia

```java
// ❌ El llamador no sabe que puede recibir null sin leer el Javadoc
public User findByEmail(String email) {
    return userRepository.findByEmail(email);   // puede ser null
}

// El llamador olvida verificar:
User user = userService.findByEmail("ana@example.com");
user.getName();   // NullPointerException
```

### Correcto — `Optional` hace la posibilidad de ausencia explícita

```java
/**
 * Busca un usuario por su dirección de correo.
 *
 * @param email dirección de correo a buscar
 * @return el usuario encontrado, o vacío si no existe
 */
public Optional<User> findByEmail(String email) {
    return userRepository.findByEmail(email);
}

// El llamador está obligado por la API a manejar la ausencia:
userService.findByEmail("ana@example.com")
    .ifPresent(user -> dashboard.show(user));

// O con valor por defecto:
User user = userService.findByEmail("ana@example.com")
    .orElse(User.guest());

// O lanzando si la ausencia es inesperada en ese contexto:
User user = userService.findByEmail("ana@example.com")
    .orElseThrow(() -> new UserNotFoundException("ana@example.com"));
```

> **Regla**: `Optional` solo en **valores de retorno**. No como parámetro de método ni como campo de clase — en esos casos hay mejores alternativas.

---

## No usar `Optional` como parámetro

```java
// ❌ Optional como parámetro obliga al llamador a envolver su valor
public void createReport(Optional<String> title) { ... }

// El llamador:
createReport(Optional.of("Reporte mensual"));
createReport(Optional.empty());    // raro — ¿por qué no pasar null directamente?

// ✅ Sobrecargar el método o usar un valor por defecto
public void createReport() {
    createReport("Reporte sin título");
}

public void createReport(String title) {
    Objects.requireNonNull(title, "El título no puede ser nulo");
    // ...
}
```

---

## No mezclar niveles de error en el mismo `catch`

Un bloque `catch` debe manejar **un tipo de falla**. Agrupar errores de distintos dominios en el mismo `catch` obliga a tomar la misma acción para problemas que tienen distintas causas y soluciones.

```java
// ❌ Un solo catch para errores de parseo y de escritura — acción uniforme imposible
try {
    String content = parseFile(path);
    writeToDatabase(content);
} catch (Exception e) {
    log.error("Algo falló: " + e.getMessage());
}

// ✅ Cada tipo de error con su manejo específico
try {
    String content = parseFile(path);
    writeToDatabase(content);
} catch (FileParseException e) {
    log.error("Formato de archivo inválido en {}: {}", path, e.getMessage());
    notifyDataTeam(path, e);
} catch (DatabaseWriteException e) {
    log.error("No se pudo persistir el contenido de {}: {}", path, e.getMessage());
    scheduleRetry(path);
}
```

---

## Señales de violación

| Señal | Descripción |
|---|---|
| Método retorna `String` o código de error en vez de lanzar | Usar excepciones de dominio |
| `null` como señal de "no encontrado" en retornos | Usar `Optional<T>` |
| `Optional` como parámetro de método | Sobrecargar o usar valor por defecto |
| `catch (Exception e)` que mezcla errores de distintos dominios | Separar en bloques catch específicos |
| Lógica de negocio y manejo de error en el mismo método largo | Extraer el manejo a métodos colaboradores |
| `if (result == null)` después de llamar a un servicio | El servicio debería retornar `Optional` o lanzar |

---

---
title: design-kiss
impact: HIGH
tags: diseño, kiss, simplicidad, clean-code, sobreingeniería
---

## Keep It Simple — no añadas complejidad que el problema no exige

El principio KISS (*Keep It Simple, Stupid*) establece que la solución más simple que resuelve el problema correctamente es siempre preferible. La complejidad solo se justifica cuando el problema la exige, no para anticipar requisitos futuros imaginarios.

La sobreingeniería es tan dañina como el código deficiente: incrementa el tiempo de lectura, la superficie de errores y el costo de cambios futuros.

---

### Señales de violación

| Señal | Descripción |
|---|---|
| Abstracción sin beneficio real | Interfaz con una sola implementación que nunca cambiará |
| Patrones de diseño aplicados sin necesidad | Factory, Strategy o Builder para objetos simples |
| Métodos de un solo uso extraídos solo para "organizar" | Fragmenta el flujo sin mejorar la legibilidad |
| Genéricos innecesarios | `Container<T>` cuando siempre se usa con `String` |
| Estructura de paquetes para proyectos de 3 clases | `com.example.app.core.domain.model.entity` para un ejercicio escolar |

---

### Incorrecto — abstracción innecesaria para un cálculo simple

```java
public interface AreaCalculationStrategy {
    double calculate(double base, double height);
}

public class TriangleAreaStrategy implements AreaCalculationStrategy {
    @Override
    public double calculate(double base, double height) {
        return (base * height) / 2;
    }
}

public class AreaCalculatorContext {
    private final AreaCalculationStrategy strategy;

    public AreaCalculatorContext(AreaCalculationStrategy strategy) {
        this.strategy = strategy;
    }

    public double execute(double base, double height) {
        return strategy.calculate(base, height);
    }
}

public class Main {
    public static void main(String[] args) {
        AreaCalculatorContext ctx = new AreaCalculatorContext(new TriangleAreaStrategy());
        System.out.println(ctx.execute(5, 3));
    }
}
```

Cuatro clases para una multiplicación y una división. Si el problema es calcular el área de un triángulo, la solución es una función.

---

### Correcto — tan simple como el problema lo requiere

```java
/**
 * Calcula el área de un triángulo dados su base y altura.
 *
 * @param base   longitud de la base
 * @param height altura perpendicular
 * @return área del triángulo
 */
public double calculateTriangleArea(double base, double height) {
    return (base * height) / 2;
}
```

---

### Incorrecto — Builder manual para un objeto con dos campos

```java
public class Point {
    private final int x;
    private final int y;

    private Point(Builder builder) {
        this.x = builder.x;
        this.y = builder.y;
    }

    public static class Builder {
        private int x;
        private int y;

        public Builder x(int x) { this.x = x; return this; }
        public Builder y(int y) { this.y = y; return this; }
        public Point build() { return new Point(this); }
    }
}

Point p = new Point.Builder().x(3).y(7).build();
```

Un Builder manual para dos campos es más código que problema resuelve.

---

### Correcto — constructor directo o record (Java 16+)

```java
/**
 * Representa un punto en el plano cartesiano.
 *
 * @param x coordenada horizontal
 * @param y coordenada vertical
 */
public record Point(int x, int y) {}

Point p = new Point(3, 7);
```

Usa `@Builder` de Lombok solo cuando el objeto tiene muchos campos opcionales (5+) o el orden de construcción importa y no quieres exponer todos los parámetros en el constructor.

---

### Incorrecto — lógica condicional fragmentada en exceso

```java
private boolean isNotNull(Object obj) {
    return obj != null;
}

private boolean isPositive(double value) {
    return value > 0;
}

private boolean hasStock(Product product) {
    return product.getStock() > 0;
}

public boolean canSell(Product product) {
    return isNotNull(product) && isPositive(product.getPrice()) && hasStock(product);
}
```

Extraer métodos de una sola expresión trivial no mejora la legibilidad, la fragmenta.

---

### Correcto — condición directa cuando es legible por sí sola

```java
/**
 * Determina si un producto puede ser vendido.
 *
 * @param product producto a evaluar
 * @return {@code true} si el producto es válido, tiene precio positivo y stock disponible
 */
public boolean canSell(Product product) {
    return product != null && product.getPrice() > 0 && product.getStock() > 0;
}
```

Extrae a método privado solo cuando la condición es compleja, tiene un nombre de dominio significativo, o se reutiliza en al menos dos lugares.

---

### Incorrecto — streams cuando un bucle simple es más claro

No todo loop debe convertirse en stream. Los streams ganan cuando el pipeline es declarativo y se encadena bien; pierden cuando añaden más ruido del que eliminan.

```java
// ❌ Stream innecesariamente complejo para una suma simple
double total = sales.stream()
    .map(sale -> sale.getAmount())
    .reduce(0.0, (acc, amount) -> acc + amount);

// ✅ Más directo con mapToDouble + sum
double total = sales.stream()
    .mapToDouble(Sale::getAmount)
    .sum();

// ✅ O con un bucle si el contexto no usa streams en ningún otro lado
double total = 0;
for (Sale sale : sales) {
    total += sale.getAmount();
}
```

---

### Cuándo sí justifica la complejidad adicional

KISS no significa evitar toda abstracción. La complejidad se justifica cuando:

| Situación | Justificación |
|---|---|
| La lógica cambia por configuración o contexto | Strategy, Factory tienen sentido |
| El objeto tiene 6+ campos con valores opcionales | `@Builder` de Lombok es apropiado |
| La misma lógica se repite en 3+ lugares | Extraer a método o clase compartida |
| El dominio del problema es inherentemente complejo | La complejidad del código refleja la del problema |
| Se necesita testear en aislamiento | Una interfaz para DIP tiene valor aunque haya una sola implementación |

La pregunta a hacerse antes de añadir una capa de abstracción es: **¿qué problema concreto y presente resuelve esto?** Si la respuesta es "por si acaso en el futuro...", no lo añadas.

---

---
title: design-law-of-demeter
impact: MEDIUM
tags: diseño, ley-de-demeter, acoplamiento, encapsulamiento, conocimiento
---

## Un objeto solo habla con sus colaboradores directos

La Ley de Demeter —también llamada Principio del Menor Conocimiento— establece que un método solo debe invocar métodos de:

1. El propio objeto (`this`)
2. Los parámetros que recibió
3. Los objetos que creó dentro del método
4. Los colaboradores directos que tiene como campos

Lo que **no** debe hacer es navegar a través de un objeto para obtener otro objeto y luego operar sobre él. Las cadenas de llamadas como `a.getB().getC().doSomething()` acoplan la clase a la estructura interna de `B` y de `C`, clases que no son sus colaboradores directos.

---

### Incorrecto — navegar estructuras ajenas

```java
public class OrderProcessor {

    /**
     * Calcula el impuesto de una orden según la dirección fiscal del cliente.
     *
     * @param order orden a procesar
     * @return monto de impuesto calculado
     */
    public double calculateTax(Order order) {
        // ❌ OrderProcessor conoce la estructura interna de Customer y de Address
        String country = order.getCustomer().getAddress().getCountry();
        double taxRate  = order.getCustomer().getAddress().getTaxRate();
        return order.getTotal() * taxRate;
    }
}
```

`OrderProcessor` depende de que `Order` tenga un `Customer`, de que `Customer` tenga un `Address`, y de que `Address` tenga `getCountry()` y `getTaxRate()`. Un cambio en cualquiera de esas tres clases puede romper `OrderProcessor`, que ni siquiera las usa directamente.

---

### Correcto — delegar a los colaboradores directos

Cada clase encapsula lo que sabe y expone lo que otros necesitan en el nivel correcto de abstracción.

```java
/**
 * Representa la dirección fiscal asociada a un cliente.
 */
public class Address {

    private final String country;
    private final double taxRate;

    /**
     * Calcula el impuesto aplicable sobre un monto base.
     *
     * @param amount monto sobre el cual aplicar el impuesto
     * @return monto de impuesto calculado
     */
    public double calculateTaxFor(double amount) {
        return amount * taxRate;
    }
}

/**
 * Representa a un cliente del sistema.
 */
public class Customer {

    private final Address fiscalAddress;

    /**
     * Calcula el impuesto fiscal aplicable sobre un monto.
     *
     * @param amount monto a gravar
     * @return impuesto calculado según la dirección fiscal del cliente
     */
    public double calculateTaxFor(double amount) {
        return fiscalAddress.calculateTaxFor(amount);
    }
}

/**
 * Representa una orden de compra.
 */
public class Order {

    private final Customer customer;
    private final double total;

    /**
     * Calcula el impuesto total de la orden.
     *
     * @return monto de impuesto sobre el total de la orden
     */
    public double calculateTax() {
        return customer.calculateTaxFor(total);
    }
}

/**
 * Procesa órdenes de compra.
 */
public class OrderProcessor {

    /**
     * Calcula el impuesto de una orden.
     *
     * @param order orden a procesar
     * @return monto de impuesto calculado
     */
    public double calculateTax(Order order) {
        // ✅ Solo habla con su colaborador directo: order
        return order.calculateTax();
    }
}
```

`OrderProcessor` solo conoce `Order`. `Order` solo conoce `Customer`. `Customer` solo conoce `Address`. Cada uno habla únicamente con su vecino inmediato.

---

### Incorrecto — acceder a internos para modificar estado

```java
public class ShoppingCart {

    /**
     * Aplica un cupón de descuento al carrito.
     *
     * @param cart   carrito de compras
     * @param coupon cupón a aplicar
     */
    public void applyCoupon(Cart cart, Coupon coupon) {
        // ❌ Navega tres niveles para modificar el precio
        cart.getItems()
            .forEach(item -> item.getProduct().setDiscountedPrice(
                item.getProduct().getPrice() * (1 - coupon.getDiscount())
            ));
    }
}
```

`ShoppingCart` conoce la estructura interna de `Cart`, de `Item` y de `Product` para poder modificar un campo. Cualquier refactor de cualquiera de las tres rompe este método.

---

### Correcto — la responsabilidad de aplicar el descuento vive donde corresponde

```java
/**
 * Representa un ítem dentro del carrito de compras.
 */
public class CartItem {

    private final Product product;
    private double finalPrice;

    /**
     * Aplica un porcentaje de descuento al precio del producto.
     *
     * @param discountRate tasa de descuento entre 0 y 1
     */
    public void applyDiscount(double discountRate) {
        this.finalPrice = product.getPrice() * (1 - discountRate);
    }
}

/**
 * Representa el carrito de compras de un cliente.
 */
public class Cart {

    private final List<CartItem> items;

    /**
     * Aplica un descuento a todos los ítems del carrito.
     *
     * @param discountRate tasa de descuento entre 0 y 1
     */
    public void applyDiscount(double discountRate) {
        items.forEach(item -> item.applyDiscount(discountRate));
    }
}

/**
 * Procesa operaciones sobre el carrito de compras.
 */
public class ShoppingCart {

    /**
     * Aplica un cupón de descuento al carrito.
     *
     * @param cart   carrito de compras
     * @param coupon cupón a aplicar
     */
    public void applyCoupon(Cart cart, Coupon coupon) {
        // ✅ Solo habla con cart, que sabe cómo aplicar el descuento internamente
        cart.applyDiscount(coupon.getDiscount());
    }
}
```

---

### La excepción: objetos de datos sin comportamiento

La Ley de Demeter aplica a objetos con comportamiento. Los objetos de datos puros —records, DTOs, estructuras de solo lectura— pueden ser navegados directamente porque no tienen lógica que encapsular:

```java
// ✅ Navegar un record de datos es aceptable
public record Address(String street, String city, String country) {}
public record CustomerInfo(String name, Address address) {}

// Esto es aceptable: CustomerInfo es un contenedor de datos sin comportamiento
String city = customerInfo.address().city();
```

```java
// ❌ Pero navegar objetos con lógica de negocio no lo es
customer.getAccount().getWallet().deduct(amount);
```

---

### Señales de violación

| Señal | Descripción |
|---|---|
| Cadenas de tres o más llamadas sobre objetos de negocio | `a.getB().getC().doSomething()` |
| Un método importa clases que solo usa a través de otra clase | Acoplamiento transitivo |
| Refactor de una clase interna rompe clases que no la usan directamente | El conocimiento se filtró |
| Métodos `get` que devuelven objetos complejos solo para que el llamador los opere | El comportamiento debería estar en el objeto devuelto |

---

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

---

---
title: design-yagni
impact: MEDIUM
tags: yagni, simplicidad, sobreingenieria, diseño, requisitos
---

## Implementa lo que el problema de hoy exige, no el de mañana imaginado

YAGNI (*You Aren't Gonna Need It*) establece que no se debe escribir código para funcionalidades que no están en los requisitos actuales. El código especulativo —escrito "por si acaso se necesita en el futuro"— tiene un costo real e inmediato: hay que leerlo, mantenerlo, testearlo y trabajar alrededor de él, aunque nunca se use.

El futuro imaginado raramente coincide con el futuro real. Cuando llegue ese requisito, el contexto habrá cambiado y probablemente el código especulativo necesite ser reescrito de todas formas.

---

### Incorrecto — abstracciones para requisitos que no existen

El requisito actual es calcular el precio de un producto con descuento fijo del 10%.

```java
// ❌ Se anticipa que habrá múltiples estrategias de descuento
public interface DiscountStrategy {
    double apply(double price);
}

public class FixedDiscountStrategy implements DiscountStrategy {
    private final double percentage;

    public FixedDiscountStrategy(double percentage) {
        this.percentage = percentage;
    }

    @Override
    public double apply(double price) {
        return price * (1 - percentage);
    }
}

public class DiscountStrategyFactory {
    public DiscountStrategy create(String type) {
        if (type.equals("FIXED")) return new FixedDiscountStrategy(0.10);
        throw new IllegalArgumentException("Tipo desconocido: " + type);
    }
}

public class PriceCalculator {
    private final DiscountStrategyFactory factory;

    public double calculate(double price, String discountType) {
        return factory.create(discountType).apply(price);
    }
}
```

Cuatro clases para un descuento fijo del 10%. El requisito era una multiplicación.

---

### Correcto — solo lo que el problema actual exige

```java
/**
 * Calcula el precio final de un producto aplicando el descuento estándar.
 *
 * @param price precio base del producto
 * @return precio con el 10% de descuento aplicado
 */
public double calculateDiscountedPrice(double price) {
    return price * 0.90;
}
```

Cuando llegue el requisito de múltiples tipos de descuento, se refactoriza con contexto real. Ese momento nunca llega si solo hay un tipo.

---

### Incorrecto — parámetros para casos que no se usan

```java
/**
 * Busca usuarios según los filtros proporcionados.
 *
 * @param name      nombre a buscar, puede ser nulo
 * @param email     email a buscar, puede ser nulo
 * @param role      rol a filtrar, puede ser nulo
 * @param startDate fecha de inicio, puede ser nula
 * @param endDate   fecha de fin, puede ser nula
 * @param isActive  estado activo, puede ser nulo
 * @param sortBy    campo de ordenamiento, puede ser nulo
 * @param sortDir   dirección de ordenamiento, puede ser nula
 */
public List<User> findUsers(String name, String email, String role,
                            LocalDate startDate, LocalDate endDate,
                            Boolean isActive, String sortBy, String sortDir) {
    // El requisito actual solo usa name e isActive.
    // Los demás parámetros se agregaron "para cuando se necesiten".
}
```

La firma creció por anticipación. Hoy solo se usan dos parámetros. Los otros seis deben mantenerse, documentarse y considerarse en los tests.

---

### Correcto — firma que refleja el requisito actual

```java
/**
 * Busca usuarios por nombre con filtro de estado activo.
 *
 * @param name     nombre parcial a buscar
 * @param isActive si es {@code true}, retorna solo usuarios activos
 * @return lista de usuarios que coinciden con los criterios
 */
public List<User> findUsers(String name, boolean isActive) {
    // implementación directa del requisito actual
}
```

Cuando el requisito de filtrar por fecha llegue, se agrega. Con contexto real, la firma correcta será más clara que cualquier suposición de hoy.

---

### Incorrecto — campos en entidades para datos futuros

```java
public class Product {

    private String name;
    private double price;

    // ❌ Campos agregados "por si acaso se necesitan"
    private String barcode;
    private String qrCode;
    private String supplier;
    private String warehouseLocation;
    private Integer reorderPoint;
    private Boolean isFeatured;
    private String seoTitle;
    private String seoDescription;
}
```

### Correcto — la entidad modela solo lo que el sistema actual gestiona

```java
/**
 * Representa un producto del catálogo.
 */
public class Product {

    private String name;
    private double price;
    private String category;
}
```

---

### La línea entre YAGNI y diseño responsable

YAGNI no significa ignorar el diseño. Significa no implementar funcionalidad. Hay una diferencia entre los dos:

| Acción | ¿Es YAGNI? |
|---|---|
| Crear una interfaz para un servicio aunque hoy solo hay una implementación | No — facilita tests y cumple DIP |
| Crear una segunda implementación que nadie usa | Sí — es funcionalidad especulativa |
| Escribir un método `exportToPdf()` que nadie pidió | Sí |
| Diseñar la clase para que sea fácil agregar `exportToPdf()` después | No — es buen diseño, no código extra |
| Agregar un campo `futureReserved` en una entidad | Sí |

La estructura del código puede estar preparada para crecer. El código en sí debe existir solo cuando hay un requisito que lo justifica.

---

---
title: java-build-tools
impact: MEDIUM
tags: maven, gradle, dependencias, build, pom, paquetería, gestor-de-proyectos, java
---

## Maven y Gradle resuelven el mismo problema con distinta sintaxis

Ambas herramientas gestionan tres cosas: la **estructura del proyecto**, las **dependencias externas** y el **ciclo de vida del build** (compilar, testear, empaquetar). La estructura de carpetas que usan es idéntica — es la convención estándar de Java, no exclusiva de ninguno de los dos.

Cuando el usuario no especifica cuál usar, pregunta. Si el proyecto ya tiene un `pom.xml` usa Maven; si tiene `build.gradle` usa Gradle. No mezcles los dos en el mismo proyecto.

---

## Estructura de carpetas estándar — igual para ambos

Esta estructura aplica a cualquier tipo de proyecto Java: una herramienta de consola, una aplicación de escritorio, una librería o un juego.

```
project-root/
├── src/
│   ├── main/
│   │   ├── java/          ← código fuente principal
│   │   └── resources/     ← archivos de configuración, assets, plantillas
│   └── test/
│       ├── java/          ← clases de prueba
│       └── resources/     ← recursos usados solo durante los tests
├── pom.xml                ← si usa Maven
└── build.gradle           ← si usa Gradle (o build.gradle.kts para Kotlin DSL)
```

El código fuente siempre vive en `src/main/java`. Los tests siempre en `src/test/java`. Esta convención no cambia sin importar la herramienta ni el tipo de proyecto.

---

## Archivo de configuración base

### Maven — `pom.xml`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
                             http://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>

    <groupId>com.company</groupId>
    <artifactId>project-name</artifactId>
    <version>1.0.0</version>
    <packaging>jar</packaging>

    <properties>
        <java.version>21</java.version>
        <maven.compiler.source>${java.version}</maven.compiler.source>
        <maven.compiler.target>${java.version}</maven.compiler.target>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>

    <dependencies>
        <!-- dependencias aquí -->
    </dependencies>

</project>
```

### Gradle — `build.gradle` (Groovy DSL)

```groovy
plugins {
    id 'java'
}

group   = 'com.company'
version = '1.0.0'

java {
    sourceCompatibility = JavaVersion.VERSION_21
    targetCompatibility = JavaVersion.VERSION_21
}

repositories {
    mavenCentral()
}

dependencies {
    // dependencias aquí
}
```

### Gradle — `build.gradle.kts` (Kotlin DSL — preferido en proyectos nuevos)

```kotlin
plugins {
    java
}

group   = "com.company"
version = "1.0.0"

java {
    sourceCompatibility = JavaVersion.VERSION_21
    targetCompatibility = JavaVersion.VERSION_21
}

repositories {
    mavenCentral()
}

dependencies {
    // dependencias aquí
}
```

---

## Declarar dependencias

Las dependencias se obtienen de repositorios públicos (principalmente [Maven Central](https://central.sonatype.com)). Cada dependencia se identifica con tres coordenadas: `groupId`, `artifactId` y `version`.

### Alcances — cuándo está disponible la dependencia

| Alcance | Maven | Gradle | Cuándo usarlo |
|---|---|---|---|
| Compilación y runtime | `compile` (default) | `implementation` | Librería que el código usa directamente |
| Solo tests | `test` | `testImplementation` | JUnit, Mockito y cualquier librería de testing |
| Solo compilación | `provided` | `compileOnly` | API disponible en el entorno de ejecución — no empaquetar |
| Solo runtime | `runtime` | `runtimeOnly` | Implementación que no se referencia directamente en código |

### Ejemplo — dependencias comunes para cualquier proyecto Java

#### Maven
```xml
<dependencies>

    <!-- Librería de uso general en compilación y runtime -->
    <dependency>
        <groupId>com.google.guava</groupId>
        <artifactId>guava</artifactId>
        <version>33.2.1-jre</version>
    </dependency>

    <!-- Tests — no se empaquetan en el JAR final -->
    <dependency>
        <groupId>org.junit.jupiter</groupId>
        <artifactId>junit-jupiter</artifactId>
        <version>5.11.0</version>
        <scope>test</scope>
    </dependency>

    <dependency>
        <groupId>org.mockito</groupId>
        <artifactId>mockito-core</artifactId>
        <version>5.12.0</version>
        <scope>test</scope>
    </dependency>

</dependencies>
```

#### Gradle
```groovy
dependencies {
    implementation 'com.google.guava:guava:33.2.1-jre'

    testImplementation 'org.junit.jupiter:junit-jupiter:5.11.0'
    testImplementation 'org.mockito:mockito-core:5.12.0'
}
```

---

## Proyecto multi-módulo

Cuando el proyecto escala al nivel 3 de estructura (ver `java-project-structure`), cada módulo tiene su propio archivo de build. El módulo raíz los agrupa y coordina.

### Maven

El `pom.xml` raíz declara los módulos hijos con `<packaging>pom</packaging>`:

```xml
<project>
    <groupId>com.company</groupId>
    <artifactId>appname</artifactId>
    <version>1.0.0</version>
    <packaging>pom</packaging>

    <modules>
        <module>appname-core</module>
        <module>appname-ui</module>
        <module>appname-shared</module>
    </modules>
</project>
```

Cada módulo hijo referencia al padre y puede depender de otros módulos internos:

```xml
<!-- appname-core/pom.xml -->
<project>
    <parent>
        <groupId>com.company</groupId>
        <artifactId>appname</artifactId>
        <version>1.0.0</version>
    </parent>

    <artifactId>appname-core</artifactId>

    <dependencies>
        <dependency>
            <groupId>com.company</groupId>
            <artifactId>appname-shared</artifactId>
            <version>${project.version}</version>
        </dependency>
    </dependencies>
</project>
```

### Gradle

El archivo `settings.gradle` en la raíz registra todos los módulos:

```groovy
rootProject.name = 'appname'

include 'appname-core'
include 'appname-ui'
include 'appname-shared'
```

Cada módulo hijo referencia a otros módulos internos con `project()`:

```groovy
// appname-core/build.gradle
dependencies {
    implementation project(':appname-shared')
}
```

---

## Comandos esenciales

| Acción | Maven | Gradle |
|---|---|---|
| Compilar | `mvn compile` | `./gradlew compileJava` |
| Ejecutar tests | `mvn test` | `./gradlew test` |
| Empaquetar en JAR | `mvn package` | `./gradlew jar` |
| Limpiar build anterior | `mvn clean` | `./gradlew clean` |
| Compilar + test + empaquetar | `mvn clean install` | `./gradlew clean build` |
| Ver árbol de dependencias | `mvn dependency:tree` | `./gradlew dependencies` |

---

## Señales de mal uso

| Señal | Corrección |
|---|---|
| Versiones de dependencias repetidas en cada módulo | Centralizar en `<properties>` (Maven) o `libs.versions.toml` (Gradle) |
| Dependencia de test sin scope `test` / `testImplementation` | Añadir el scope correcto — no empaquetar librerías de test en producción |
| Módulos que se dependen circularmente entre sí | Extraer lo compartido a un módulo `shared` sin dependencias internas |
| `pom.xml` o `build.gradle` con dependencias que el código no usa | Limpiar — el build se vuelve más lento y el JAR más pesado innecesariamente |

---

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

---

---
title: java-collections
impact: HIGH
tags: colecciones, list, set, map, inmutabilidad, encapsulamiento, java
---

## Elige la colección que expresa la intención, no la más familiar

`ArrayList` no es la respuesta correcta a todo. Elegir la colección equivocada comunica una intención incorrecta, permite operaciones que no deberían existir y crea bugs difíciles de detectar.

---

## Guía de selección

| Si necesitas... | Usa |
|---|---|
| Orden de inserción y acceso por índice | `List<T>` → `ArrayList` |
| Sin duplicados, sin orden importa | `Set<T>` → `HashSet` |
| Sin duplicados, con orden de inserción | `Set<T>` → `LinkedHashSet` |
| Sin duplicados, ordenado naturalmente | `Set<T>` → `TreeSet` |
| Pares clave-valor, acceso rápido por clave | `Map<K,V>` → `HashMap` |
| Pares clave-valor, con orden de inserción | `Map<K,V>` → `LinkedHashMap` |
| Pares clave-valor, ordenados por clave | `Map<K,V>` → `TreeMap` |
| Cola FIFO | `Queue<T>` → `ArrayDeque` |
| Pila LIFO | `Deque<T>` → `ArrayDeque` |

---

### Incorrecto — usar `List` cuando la semántica es "sin duplicados"

```java
// ❌ Lista de roles: ¿puede un usuario tener el mismo rol dos veces?
public class User {
    private List<String> roles = new ArrayList<>();

    public void addRole(String role) {
        roles.add(role);    // "ADMIN" puede agregarse múltiples veces
    }
}
```

### Correcto — `Set` cuando los duplicados no tienen sentido

```java
public class User {

    private final Set<String> roles = new HashSet<>();

    /**
     * Asigna un rol al usuario. Si el rol ya existe, no tiene efecto.
     *
     * @param role rol a asignar
     */
    public void addRole(String role) {
        roles.add(role);    // sin duplicados por diseño
    }

    /**
     * Retorna los roles del usuario como una vista no modificable.
     *
     * @return roles asignados
     */
    public Set<String> getRoles() {
        return Collections.unmodifiableSet(roles);
    }
}
```

---

## No exponer colecciones mutables desde getters

Retornar la referencia interna de una colección rompe el encapsulamiento: el llamador puede modificar el estado interno del objeto sin que la clase lo sepa.

### Incorrecto — retornar la referencia interna

```java
public class ShoppingCart {

    private final List<CartItem> items = new ArrayList<>();

    // ❌ El llamador puede hacer items.clear() o items.add(...) directamente
    public List<CartItem> getItems() {
        return items;
    }
}

// Fuera de ShoppingCart:
cart.getItems().clear();    // modifica el estado interno sin pasar por la clase
```

### Correcto — retornar una vista no modificable o una copia

```java
public class ShoppingCart {

    private final List<CartItem> items = new ArrayList<>();

    /**
     * Retorna los ítems del carrito como una vista de solo lectura.
     *
     * @return lista no modificable de ítems
     */
    public List<CartItem> getItems() {
        return Collections.unmodifiableList(items);
    }

    /**
     * Agrega un ítem al carrito.
     *
     * @param item ítem a agregar
     */
    public void addItem(CartItem item) {
        Objects.requireNonNull(item, "El ítem no puede ser nulo");
        items.add(item);
    }
}
```

---

## Colecciones inmutables con factory methods (Java 9+)

Para colecciones que se crean una vez y no cambian, los factory methods son más expresivos y seguros que `new ArrayList<>()` seguido de `add()`.

```java
// ❌ Verboso y mutable cuando no debería serlo
List<String> countries = new ArrayList<>();
countries.add("México");
countries.add("Argentina");
countries.add("Colombia");

// ✅ Inmutable desde su creación — intención clara
List<String> countries = List.of("México", "Argentina", "Colombia");
Set<String> currencies  = Set.of("MXN", "ARS", "COP");
Map<String, Integer> codes = Map.of("MX", 52, "AR", 54, "CO", 57);
```

> `List.of()`, `Set.of()` y `Map.of()` lanzan `UnsupportedOperationException` si se intenta modificarlos. Son inmutables, no solo no-modificables.

### Cuándo usar `List.copyOf()` en lugar de `List.of()`

```java
// Si recibes una lista del exterior y quieres una copia inmutable:
public class Report {

    private final List<String> lines;

    public Report(List<String> lines) {
        this.lines = List.copyOf(lines);    // copia inmutable — no depende de la original
    }

    public List<String> getLines() {
        return lines;    // ya es inmutable, no necesita unmodifiableList
    }
}
```

---

## Inicializar con tipo de interfaz, no de implementación

Declarar con la interfaz permite cambiar la implementación sin afectar al código que usa la variable.

```java
// ❌ Acoplado a la implementación concreta
ArrayList<User> users = new ArrayList<>();
HashMap<String, Integer> scores = new HashMap<>();

// ✅ Declara con la interfaz — implementación como detalle
List<User> users       = new ArrayList<>();
Map<String, Integer> scores = new HashMap<>();
```

---

## Operaciones comunes sin antipatrones

### Incorrecto — verificar existencia con `indexOf`

```java
// ❌ indexOf retorna -1 si no existe — intención poco clara
if (users.indexOf(user) != -1) { ... }
```

### Correcto

```java
// ✅
if (users.contains(user)) { ... }
```

---

### Incorrecto — iterar con índice cuando no se necesita el índice

```java
// ❌ Verboso y propenso a errores de índice
for (int i = 0; i < items.size(); i++) {
    process(items.get(i));
}
```

### Correcto

```java
// ✅ For-each cuando no se usa el índice
for (CartItem item : items) {
    process(item);
}

// ✅ Stream cuando se encadena con filtros o transformaciones
items.stream()
     .filter(CartItem::isAvailable)
     .forEach(this::process);
```

---

### Incorrecto — usar `HashMap` para contar sin `getOrDefault`

```java
// ❌ Lanzará NullPointerException si la clave no existe
Map<String, Integer> counts = new HashMap<>();
for (String word : words) {
    counts.put(word, counts.get(word) + 1);
}
```

### Correcto

```java
Map<String, Integer> counts = new HashMap<>();
for (String word : words) {
    counts.put(word, counts.getOrDefault(word, 0) + 1);
}

// ✅ O con merge — más expresivo
for (String word : words) {
    counts.merge(word, 1, Integer::sum);
}
```

---

## Señales de violación

| Señal | Descripción |
|---|---|
| `List` donde los duplicados no tienen sentido | Usar `Set` |
| Getter que retorna la referencia interna de una colección | Retornar `unmodifiableList` o copia |
| `new ArrayList<>()` para una colección que no cambiará | Usar `List.of()` |
| Variable declarada como `ArrayList` en vez de `List` | Declarar con la interfaz |
| `indexOf(x) != -1` para verificar existencia | Usar `contains(x)` |
| `map.get(key)` sin verificar nulo | Usar `getOrDefault` o `computeIfAbsent` |

---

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

---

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

---

---
title: java-datetime
impact: HIGH
tags: fechas, tiempo, localdate, localdatetime, instant, java-time, calendar, date
---

## `java.util.Date` y `Calendar` están obsoletos — usar `java.time.*`

La API de fechas original de Java (`java.util.Date`, `java.util.Calendar`, `SimpleDateFormat`) tiene tres problemas graves: es **mutable**, **no es thread-safe** y tiene una API confusa con índices que empiezan en 0 para los meses. `java.time`, introducida en Java 8, resuelve los tres problemas.

---

## Prohibir `java.util.Date` y `java.util.Calendar`

```java
// ❌ java.util.Date — mutable, no thread-safe, API confusa
Date now = new Date();
date.setTime(0);    // cualquiera puede mutar el objeto desde afuera

// ❌ Calendar — meses indexados desde 0
Calendar cal = Calendar.getInstance();
cal.set(2024, 0, 15);     // ¿Qué mes es 0? Enero. ¿Por qué? Sin razón aparente.
cal.set(2024, Calendar.JANUARY, 15);   // Mejor, pero aún es mutable y feo

// ❌ SimpleDateFormat — no es thread-safe; compartir en un campo estático causa bugs
private static final SimpleDateFormat SDF = new SimpleDateFormat("yyyy-MM-dd");
// En entornos multihilo, dos hilos que usen SDF al mismo tiempo corrompen el estado interno
```

---

## La familia `java.time` — cuándo usar cada clase

| Clase | Qué representa | Ejemplo de uso |
|---|---|---|
| `LocalDate` | Fecha sin hora ni zona horaria | Fecha de nacimiento, fecha de vencimiento |
| `LocalTime` | Hora sin fecha ni zona horaria | Horario de apertura de una tienda |
| `LocalDateTime` | Fecha y hora, sin zona horaria | Timestamp de un evento en un sistema local |
| `ZonedDateTime` | Fecha, hora y zona horaria explícita | Reunión entre participantes de distintos países |
| `Instant` | Marca de tiempo exacta (UTC) | Registro de auditoría, created_at en BD |
| `Duration` | Diferencia en tiempo (horas, minutos, segundos) | Duración de un proceso |
| `Period` | Diferencia en calendario (días, meses, años) | Edad de una persona, plazo de un contrato |

---

## `LocalDate` — fechas sin hora

```java
// ✅ Crear fechas
LocalDate today    = LocalDate.now();
LocalDate birthday = LocalDate.of(1990, Month.MARCH, 15);   // Month enum — sin índice 0
LocalDate parsed   = LocalDate.parse("2024-01-15");         // ISO 8601 por defecto

// ✅ Operaciones inmutables — retornan un objeto nuevo
LocalDate nextWeek    = today.plusDays(7);
LocalDate lastMonth   = today.minusMonths(1);
LocalDate startOfYear = today.withDayOfYear(1);

// ✅ Comparaciones
boolean isExpired = expirationDate.isBefore(LocalDate.now());
boolean isValid   = !contractDate.isAfter(LocalDate.now());

// ✅ Calcular diferencia entre fechas
Period age = Period.between(birthday, LocalDate.now());
System.out.println("Edad: " + age.getYears() + " años");
```

### Incorrecto — fecha de nacimiento con `Date`

```java
// ❌ Mutable, sin semántica de "solo fecha"
private Date birthDate;

public int calculateAge() {
    long diffMillis = new Date().getTime() - birthDate.getTime();
    return (int) (diffMillis / (1000L * 60 * 60 * 24 * 365));  // impreciso por años bisiestos
}
```

### Correcto — fecha de nacimiento con `LocalDate`

```java
private final LocalDate birthDate;

/**
 * Calcula la edad completa en años a la fecha actual.
 *
 * @return edad en años
 */
public int calculateAge() {
    return Period.between(birthDate, LocalDate.now()).getYears();
}
```

---

## `LocalDateTime` — fecha y hora sin zona horaria

Usar cuando el sistema opera en una sola zona horaria o cuando la zona horaria es irrelevante para la lógica (sistemas internos, timestamps de base de datos en UTC implícito).

```java
// ✅ Crear
LocalDateTime now     = LocalDateTime.now();
LocalDateTime meeting = LocalDateTime.of(2024, Month.JUNE, 15, 10, 30);
LocalDateTime parsed  = LocalDateTime.parse("2024-06-15T10:30:00");

// ✅ Formatear con DateTimeFormatter — thread-safe, a diferencia de SimpleDateFormat
DateTimeFormatter formatter = DateTimeFormatter.ofPattern("dd/MM/yyyy HH:mm");
String formatted = now.format(formatter);

// ✅ Parsear con formato específico
LocalDateTime event = LocalDateTime.parse("15/06/2024 10:30", formatter);
```

---

## `Instant` — marcas de tiempo exactas

`Instant` representa un punto en el tiempo universal (UTC). Es la elección correcta para campos `created_at`, `updated_at` y registros de auditoría.

```java
// ✅ Capturar el momento exacto actual
Instant createdAt = Instant.now();

// ✅ Persistir como epoch millis (compatible con bases de datos)
long millis = createdAt.toEpochMilli();
Instant restored = Instant.ofEpochMilli(millis);

// ✅ Calcular duración entre dos momentos
Instant start = Instant.now();
processPayment(order);
Instant end   = Instant.now();
Duration elapsed = Duration.between(start, end);
log.info("Pago procesado en {} ms", elapsed.toMillis());
```

### `Instant` para timestamps de auditoría — patrón puro Java

```java
// ✅ Objeto de valor inmutable con timestamps de auditoría — sin framework
public final class AuditInfo {

    private final Instant createdAt;
    private final Instant updatedAt;

    private AuditInfo(Instant createdAt, Instant updatedAt) {
        this.createdAt = createdAt;
        this.updatedAt = updatedAt;
    }

    /**
     * Crea un nuevo registro de auditoría con el momento actual como creación.
     *
     * @return instancia de auditoría inicializada
     */
    public static AuditInfo create() {
        Instant now = Instant.now();
        return new AuditInfo(now, now);
    }

    /**
     * Retorna una nueva instancia con {@code updatedAt} actualizado al momento actual.
     *
     * @return instancia con timestamp de actualización renovado
     */
    public AuditInfo touch() {
        return new AuditInfo(this.createdAt, Instant.now());
    }

    public Instant getCreatedAt() { return createdAt; }
    public Instant getUpdatedAt() { return updatedAt; }
}

// Uso en una clase de dominio
public final class Order {

    private final Long id;
    private OrderStatus status;
    private final AuditInfo audit;

    public Order(Long id) {
        this.id = id;
        this.status = OrderStatus.PENDING;
        this.audit = AuditInfo.create();
    }

    public Order confirm() {
        this.status = OrderStatus.CONFIRMED;
        return new Order(this.id, this.status, this.audit.touch());
    }
}
```

---

## `ZonedDateTime` — cuando la zona horaria importa

Usar solo cuando el sistema interactúa con usuarios de distintas zonas horarias o cuando la zona horaria es parte del dominio (notificaciones programadas, reuniones internacionales).

```java
// ✅ Crear con zona horaria explícita
ZonedDateTime meetingCDMX  = ZonedDateTime.of(
    LocalDateTime.of(2024, Month.JUNE, 15, 10, 0),
    ZoneId.of("America/Mexico_City")
);

// ✅ Convertir a otra zona horaria
ZonedDateTime meetingMadrid = meetingCDMX.withZoneSameInstant(ZoneId.of("Europe/Madrid"));

// ✅ Obtener la hora local en cada zona
System.out.println("CDMX:   " + meetingCDMX.toLocalTime());    // 10:00
System.out.println("Madrid: " + meetingMadrid.toLocalTime());  // 17:00
```

---

## Interoperabilidad con APIs antiguas

Cuando una librería o framework aún recibe `java.util.Date`, convertir desde `java.time`:

```java
// ✅ LocalDate → Date (para APIs legadas)
Date legacyDate = Date.from(localDate.atStartOfDay(ZoneId.systemDefault()).toInstant());

// ✅ Date → LocalDate (al recibir de APIs legadas)
LocalDate modern = legacyDate.toInstant()
    .atZone(ZoneId.systemDefault())
    .toLocalDate();

// ✅ Instant → Date
Date fromInstant = Date.from(instant);

// ✅ Date → Instant
Instant fromDate = legacyDate.toInstant();
```

---

## Señales de violación

| Señal | Descripción |
|---|---|
| `import java.util.Date` en código nuevo | Reemplazar con la clase `java.time` apropiada |
| `import java.util.Calendar` | Reemplazar con `LocalDate` o `LocalDateTime` |
| `new SimpleDateFormat(...)` como campo estático | `SimpleDateFormat` no es thread-safe — usar `DateTimeFormatter` (sí lo es) |
| Cálculo de edad con milisegundos | Usar `Period.between(birthDate, LocalDate.now()).getYears()` |
| `cal.set(2024, 0, 15)` con índice de mes numérico | Usar `Month.JANUARY` o `LocalDate.of(2024, 1, 15)` |
| `created_at` / `updated_at` como `Long` (epoch millis raw) | Encapsular en `Instant` con un objeto de valor `AuditInfo` |
| `LocalDateTime` para timestamps de auditoría | Usar `Instant` — `LocalDateTime` no representa un punto absoluto en el tiempo |

---

---
title: java-dto-records
impact: HIGH
tags: dto, record, jakarta, validation, inmutabilidad, java
---

## Usa `record` para DTOs inmutables; clases solo si necesitas mutabilidad

Un DTO (Data Transfer Object) transporta datos entre capas sin lógica de negocio. En Java 16+, `record` es la herramienta natural para esto: genera automáticamente constructor canónico, `equals`, `hashCode`, `toString` y accessors, todo de forma inmutable.

---

## `record` como DTO de entrada y salida

```java
// ✅ DTO de entrada — inmutable, sin boilerplate
public record CreateOrderRequest(
    Long customerId,
    List<Long> productIds,
    String deliveryAddress
) {}

// ✅ DTO de salida
public record OrderResponse(
    Long id,
    String status,
    BigDecimal total,
    LocalDateTime createdAt
) {}
```

```java
// ❌ Clase con getters/setters para algo que no necesita mutabilidad
public class CreateOrderRequest {
    private Long customerId;
    private List<Long> productIds;
    private String deliveryAddress;

    // constructor, getters, setters, equals, hashCode, toString...
}
```

---

## Cuándo usar clase en lugar de `record`

| Situación | Usar |
|---|---|
| DTO sin lógica, inmutable | `record` |
| DTO que necesita herencia de otra clase | clase |
| DTO que necesita campos opcionales con builder complejo | clase + Lombok `@Builder` |
| Objeto que requiere constructor vacío (frameworks de reflexión) | clase |
| DTO con lógica de transformación interna | clase |

---

## Validación con Jakarta Validation

Agrega restricciones directamente en los campos del `record` o de la clase. La validación puede ejecutarse con el `Validator` de la API estándar, o activarse automáticamente mediante integración con el framework que uses (Spring, Quarkus, Micronaut, etc.).

### Anotaciones más comunes

| Anotación | Aplica a | Descripción |
|---|---|---|
| `@NotNull` | cualquier tipo | el campo no puede ser `null` |
| `@NotBlank` | `String` | no nulo, no vacío, no solo espacios |
| `@NotEmpty` | `String`, colecciones | no nulo y no vacío |
| `@Size(min, max)` | `String`, colecciones | longitud dentro del rango |
| `@Min(value)` / `@Max(value)` | numéricos | valor mínimo / máximo |
| `@Email` | `String` | formato de email válido |
| `@Pattern(regexp)` | `String` | coincide con expresión regular |
| `@Positive` / `@PositiveOrZero` | numéricos | mayor a cero / mayor o igual a cero |
| `@Past` / `@Future` | fechas | fecha en el pasado / futuro |
| `@Valid` | objetos anidados | propaga validación al objeto interno |

### `record` con validaciones

```java
public record CreateOrderRequest(

    @NotNull(message = "El cliente es obligatorio")
    Long customerId,

    @NotEmpty(message = "Debe incluir al menos un producto")
    @Size(max = 50, message = "No se pueden incluir más de 50 productos por pedido")
    List<@NotNull Long> productIds,

    @NotBlank(message = "La dirección de entrega es obligatoria")
    @Size(max = 255)
    String deliveryAddress,

    @Valid                                // propaga validación al objeto anidado
    @NotNull
    PaymentInfoRequest paymentInfo

) {}
```

### Clase con validaciones (cuando `record` no aplica)

```java
@Builder
public class CreateUserRequest {

    @NotBlank(message = "El nombre es obligatorio")
    @Size(min = 2, max = 100)
    private final String name;

    @NotBlank
    @Email(message = "Formato de email inválido")
    private final String email;

    @NotNull
    @Min(value = 18, message = "El usuario debe ser mayor de edad")
    private final Integer age;

    @Pattern(regexp = "^\\+?[1-9]\\d{7,14}$", message = "Formato de teléfono inválido")
    private final String phone;    // opcional — sin @NotNull
}
```

### Activar validación — API estándar (sin framework)

```java
// Validación manual con la API estándar de Jakarta Validation
ValidatorFactory factory = Validation.buildDefaultValidatorFactory();
Validator validator = factory.getValidator();

CreateOrderRequest request = new CreateOrderRequest(null, List.of(), "");
Set<ConstraintViolation<CreateOrderRequest>> violations = validator.validate(request);

if (!violations.isEmpty()) {
    violations.forEach(v ->
        System.err.println(v.getPropertyPath() + ": " + v.getMessage())
    );
    throw new IllegalArgumentException("Solicitud inválida: " + violations.size() + " violaciones");
}
```

> Si usas un framework que integra Jakarta Validation (Spring, Quarkus, Micronaut), la validación se activa automáticamente en los puntos de entrada anotados con `@Valid`. La definición de las restricciones en el DTO es idéntica en ambos casos — solo cambia el mecanismo de disparo.

---

## Grupos de validación — distintas reglas para crear vs. actualizar

```java
public interface OnCreate {}
public interface OnUpdate {}

public record UserRequest(

    @Null(groups = OnCreate.class, message = "El id debe ser nulo al crear")
    @NotNull(groups = OnUpdate.class, message = "El id es obligatorio al actualizar")
    Long id,

    @NotBlank(groups = {OnCreate.class, OnUpdate.class})
    String name

) {}

// Activar el grupo correcto al validar
Validator validator = Validation.buildDefaultValidatorFactory().getValidator();

Set<ConstraintViolation<UserRequest>> createViolations =
    validator.validate(request, OnCreate.class);

Set<ConstraintViolation<UserRequest>> updateViolations =
    validator.validate(request, OnUpdate.class);
```

---

## Validación personalizada

Cuando las anotaciones estándar no son suficientes, crea una restricción propia.

```java
// 1. Definir la anotación
@Target({ElementType.FIELD, ElementType.PARAMETER})
@Retention(RetentionPolicy.RUNTIME)
@Constraint(validatedBy = CurrencyCodeValidator.class)
public @interface ValidCurrencyCode {
    String message() default "Código de moneda inválido (ej: MXN, USD, EUR)";
    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
}

// 2. Implementar la lógica
public class CurrencyCodeValidator implements ConstraintValidator<ValidCurrencyCode, String> {

    private static final Set<String> VALID_CODES = Set.of("MXN", "USD", "EUR", "GBP");

    @Override
    public boolean isValid(String value, ConstraintValidatorContext context) {
        return value != null && VALID_CODES.contains(value.toUpperCase());
    }
}

// 3. Usar en el record o clase
public record PaymentRequest(
    @NotNull BigDecimal amount,
    @NotBlank @ValidCurrencyCode String currency
) {}
```

---

## Señales de violación

| Señal | Descripción |
|---|---|
| Clase DTO con solo campos, getters/setters y sin lógica | Reemplazar con `record` |
| DTO sin anotaciones de restricción en campos con invariantes conocidas | Agregar anotaciones Jakarta |
| Validación manual con `if (x == null)` dispersa en métodos | Centralizar en el DTO con anotaciones |
| `record` en contextos que requieren constructor vacío (reflexión de framework) | Usar clase |

---

---
title: java-exceptions
impact: HIGH
tags: excepciones, errores, checked, unchecked, manejo-errores, robustez
---

## Las excepciones comunican contratos rotos, no flujos de negocio

Una excepción representa una situación que el llamador no puede anticipar o recuperar fácilmente por sí solo. No son mecanismos de control de flujo: usarlas para casos normales de negocio (un usuario no encontrado, un campo vacío) hace el código más lento, más difícil de leer y oculta la intención real del método.

---

## Checked vs. Unchecked: cuándo usar cada una

| Tipo | Cuándo usarla | Ejemplos |
|---|---|---|
| **Checked** (`extends Exception`) | El llamador puede y debe recuperarse de ella en tiempo de compilación | `IOException`, `SQLException`, excepciones de integración externa |
| **Unchecked** (`extends RuntimeException`) | Error de programación o precondición violada que no debería ocurrir en producción | `IllegalArgumentException`, `NullPointerException`, `IllegalStateException` |

En aplicaciones modernas con Spring Boot, **la regla general es preferir unchecked**. Las checked exceptions contaminan las firmas de todos los métodos intermedios que no saben qué hacer con ellas.

---

### Incorrecto — checked exception donde RuntimeException es más apropiada

```java
// ❌ Obliga a todos los llamadores a declarar o envolver la excepción
public class UserService {

    public User findById(int id) throws UserNotFoundException {
        User user = repository.find(id);
        if (user == null) throw new UserNotFoundException("Usuario no encontrado: " + id);
        return user;
    }
}

// El controlador se ve forzado a manejarla aunque no tiene nada útil que hacer
public class UserController {

    public void show(int id) throws UserNotFoundException {   // ← se propaga sin valor
        User user = userService.findById(id);
        System.out.println(user.getName());
    }
}
```

### Correcto — excepción de dominio unchecked

```java
/**
 * Se lanza cuando se busca un usuario que no existe en el sistema.
 * Extiende RuntimeException para no contaminar las firmas intermedias.
 */
public class UserNotFoundException extends RuntimeException {

    /**
     * @param userId identificador del usuario no encontrado
     */
    public UserNotFoundException(int userId) {
        super("Usuario no encontrado con id: " + userId);
    }
}

public class UserService {

    /**
     * Busca un usuario por su identificador.
     *
     * @param id identificador del usuario
     * @return usuario encontrado
     * @throws UserNotFoundException si no existe un usuario con ese id
     */
    public User findById(int id) {
        User user = repository.find(id);
        if (user == null) throw new UserNotFoundException(id);
        return user;
    }
}
```

---

## Crear excepciones propias de dominio

Cuando la excepción representa un concepto del dominio, debe tener su propio nombre. Lanzar `RuntimeException("algo salió mal")` no ayuda al llamador a entender qué ocurrió ni a loggear correctamente.

### Nomenclatura correcta

El nombre debe describir **qué ocurrió**, no cómo reaccionar:

```java
// ✅ Nombres que describen el hecho
public class InsufficientFundsException extends RuntimeException { ... }
public class OrderAlreadyShippedException extends RuntimeException { ... }
public class InvalidCouponCodeException extends RuntimeException { ... }
public class ProductOutOfStockException extends RuntimeException { ... }

// ❌ Nombres genéricos que no aportan contexto de dominio
public class ServiceException extends RuntimeException { ... }
public class AppException extends RuntimeException { ... }
public class GeneralException extends RuntimeException { ... }
```

### Estructura mínima de una excepción de dominio

```java
/**
 * Se lanza cuando una transferencia no puede completarse por fondos insuficientes.
 */
public class InsufficientFundsException extends RuntimeException {

    private final double available;
    private final double required;

    /**
     * @param available saldo disponible en la cuenta de origen
     * @param required  monto requerido para la transferencia
     */
    public InsufficientFundsException(double available, double required) {
        super(String.format(
            "Fondos insuficientes: disponible=%.2f, requerido=%.2f", available, required
        ));
        this.available = available;
        this.required  = required;
    }

    public double getAvailable() { return available; }
    public double getRequired()  { return required; }
}
```

Incluir datos relevantes como campos permite al manejador de errores loggear o responder con detalle sin parsear el mensaje de texto.

---

## Antipatrones comunes

### Incorrecto — atrapar `Exception` genérico

```java
// ❌ Silencia errores reales como NullPointerException o OutOfMemoryError
try {
    processPayment(order);
} catch (Exception e) {
    System.out.println("Algo salió mal");
}
```

### Correcto — atrapar solo lo que se puede manejar

```java
try {
    processPayment(order);
} catch (PaymentGatewayException e) {
    log.error("Fallo en la pasarela de pago para orden {}: {}", order.getId(), e.getMessage());
    notifyAdminTeam(order);
}
```

---

### Incorrecto — silenciar la excepción con bloque vacío

```java
// ❌ El error desaparece sin dejar rastro — debugging imposible
try {
    sendEmail(user);
} catch (EmailException e) {
    // no hacer nada
}
```

### Correcto — al menos loggear

```java
try {
    sendEmail(user);
} catch (EmailException e) {
    log.warn("No se pudo enviar email al usuario {}: {}", user.getId(), e.getMessage());
    // Si el email no es crítico, continuar; si lo es, relanzar o lanzar excepción de dominio
}
```

---

### Incorrecto — usar excepciones como control de flujo

```java
// ❌ Las excepciones tienen un costo de rendimiento y ocultan la intención
public boolean isUserRegistered(String email) {
    try {
        userService.findByEmail(email);
        return true;
    } catch (UserNotFoundException e) {
        return false;
    }
}
```

### Correcto — usar `Optional` o un método de consulta explícito

```java
// ✅ La intención es clara y no tiene costo de excepción
public boolean isUserRegistered(String email) {
    return userRepository.existsByEmail(email);
}

// ✅ O con Optional si el servicio ya lo retorna
public boolean isUserRegistered(String email) {
    return userService.findByEmail(email).isPresent();
}
```

---

### Incorrecto — envolver sin agregar contexto

```java
// ❌ El catch envuelve la excepción pero pierde el stack trace original
try {
    repository.save(order);
} catch (DatabaseException e) {
    throw new RuntimeException("Error al guardar");   // ← e se pierde
}
```

### Correcto — preservar la causa original

```java
// ✅ La excepción original queda como causa — el stack trace completo es visible
try {
    repository.save(order);
} catch (DatabaseException e) {
    throw new OrderPersistenceException("No se pudo persistir la orden " + order.getId(), e);
}
```

---

## Señales de violación

| Señal | Descripción |
|---|---|
| `catch (Exception e) {}` con cuerpo vacío | Error silenciado — debugging imposible |
| `catch (Exception e)` genérico | Se atrapan errores que no se saben manejar |
| Excepción usada para verificar si algo existe | Antipatrón de control de flujo con excepciones |
| `throw new RuntimeException("mensaje")` sin clase propia | Falta excepción de dominio con nombre expresivo |
| `throw new Exception(e)` sin preservar la causa | Stack trace original se pierde |
| Checked exception propagada por 3+ capas sin ser manejada | Candidata a convertirse en unchecked |

---

---
title: java-functional-design
impact: MEDIUM
tags: funcional, java.util.function, lazy-evaluation, consumer, supplier, predicate, function, legibilidad
---

## `java.util.function` existe para diferir y componer comportamiento, no para reemplazar métodos

Las interfaces funcionales de `java.util.function` —`Consumer`, `Supplier`, `Predicate`, `Function`, `BiFunction` y sus variantes— permiten dos cosas fundamentales: **diferir la ejecución** (lazy evaluation) y **pasar comportamiento como parámetro**. Su uso correcto emerge de una necesidad real: ejecutar algo más tarde, en otro lugar, o solo si hace falta. Usarlas sin esa necesidad complica el código sin aportar nada.

La pregunta correcta antes de introducir una interfaz funcional: **¿necesito diferir esta lógica, pasarla como argumento o componerla con otra?** Si la respuesta es no, un método ordinario es más claro.

---

## `Supplier<T>` — diferir la creación o el cálculo costoso

`Supplier<T>` representa una fuente de valor que aún no se ha evaluado. Su razón de existir es la **evaluación perezosa**: no calcular algo hasta que sea necesario, o no calcularlo si al final no va a usarse.

### Incorrecto — calcular el valor antes de saber si se necesita

```java
// ❌ El mensaje de error se construye siempre, aunque la condición no se cumpla
public void validate(User user) {
    String errorMessage = buildDetailedErrorReport(user); // costoso
    if (!user.isActive()) {
        throw new IllegalStateException(errorMessage);
    }
}
```

### Correcto — diferir la construcción del valor hasta que sea necesario

```java
// ✅ El mensaje solo se construye si la validación falla
public void validate(User user) {
    if (!user.isActive()) {
        throw new IllegalStateException(buildDetailedErrorReport(user));
    }
}

// ✅ Cuando el llamador controla el contexto de construcción
public void validate(User user, Supplier<String> errorMessageSupplier) {
    if (!user.isActive()) {
        throw new IllegalStateException(errorMessageSupplier.get());
    }
}
```

`Supplier` en parámetros es útil en métodos de utilidad o librerías que no conocen de antemano cómo construir el valor. En código de dominio propio, diferir con un método privado directo suele ser más claro.

### Señales de uso correcto de `Supplier`

| Situación | ¿Usar `Supplier`? |
|---|---|
| Valor costoso que puede no usarse nunca | ✅ Sí |
| Inicialización diferida de un campo | ✅ Sí, con `Supplier` o referencia a método |
| Valor que siempre se necesita y es barato de calcular | ❌ No — calcular directamente |
| Sustituir un método privado sin pasar el método como parámetro | ❌ No — el método privado es más claro |

---

## `Consumer<T>` — ejecutar un efecto sobre un valor

`Consumer<T>` representa una acción que recibe un valor y produce un efecto secundario sin retornar nada. Es el tipo funcional adecuado cuando el llamador quiere decidir **qué hacer** con cada elemento, no qué transformar.

### Incorrecto — `Consumer` que esconde decisiones de control de flujo

```java
// ❌ El consumer recibe responsabilidad de negocio que no le corresponde
public void processOrders(List<Order> orders, Consumer<Order> handler) {
    orders.forEach(order -> {
        if (order.isValid()) handler.accept(order);
        else log.warn("Skipping invalid order: {}", order.getId());
    });
}

// El llamador pasa un consumer que además valida — roles mezclados
processOrders(orders, order -> {
    order.markAsProcessed();
    repository.save(order);
    emailService.notify(order.getCustomer());
});
```

### Correcto — `Consumer` para un único efecto bien delimitado

```java
// ✅ El consumer hace exactamente una cosa
public void processEachOrder(List<Order> validOrders, Consumer<Order> onProcess) {
    validOrders.forEach(onProcess);
}

// El llamador decide el efecto; la validación ocurre antes, en otro lugar
List<Order> validOrders = orders.stream().filter(Order::isValid).toList();
processEachOrder(validOrders, order -> repository.save(order));
```

`Consumer` no está pensado para contener lógica de negocio, validaciones ni decisiones de flujo. Cuando el cuerpo del consumer supera dos líneas o contiene `if`, extraer a un método privado con nombre descriptivo y pasar la referencia al método.

```java
// ❌ Lambda larga que oculta la intención
orders.forEach(order -> {
    order.setStatus(Status.PROCESSED);
    order.setUpdatedAt(Instant.now());
    repository.save(order);
    auditLog.record(order.getId(), "processed");
});

// ✅ Referencia a método con nombre que describe el efecto
orders.forEach(this::markAndPersistOrder);

private void markAndPersistOrder(Order order) {
    order.setStatus(Status.PROCESSED);
    order.setUpdatedAt(Instant.now());
    repository.save(order);
    auditLog.record(order.getId(), "processed");
}
```

---

## `Predicate<T>` — encapsular una condición reutilizable o componible

`Predicate<T>` es adecuado cuando una condición va a **reutilizarse en varios lugares**, **componerse con otras condiciones** (`and`, `or`, `negate`), o **pasarse como parámetro** a un método genérico de filtrado.

### Incorrecto — `Predicate` para una condición de un solo uso

```java
// ❌ Sobre-ingeniería: el Predicate no se reutiliza ni compone
Predicate<User> isActive = user -> user.getStatus() == UserStatus.ACTIVE;
List<User> active = users.stream().filter(isActive).toList();

// Más claro sin el Predicate intermedio
List<User> active = users.stream()
    .filter(user -> user.getStatus() == UserStatus.ACTIVE)
    .toList();

// O mejor aún, con referencia a método si la clase User tiene el método
List<User> active = users.stream().filter(User::isActive).toList();
```

### Correcto — `Predicate` para condiciones reutilizables o compuestas

```java
// ✅ Los predicados se combinan para construir filtros más específicos
public final class UserPredicates {

    private UserPredicates() {}

    public static Predicate<User> isActive() {
        return user -> user.getStatus() == UserStatus.ACTIVE;
    }

    public static Predicate<User> hasVerifiedEmail() {
        return user -> user.getEmail() != null && user.isEmailVerified();
    }

    public static Predicate<User> hasRole(Role role) {
        return user -> user.getRoles().contains(role);
    }
}

// El llamador combina según necesidad
List<User> eligibleAdmins = users.stream()
    .filter(isActive().and(hasVerifiedEmail()).and(hasRole(Role.ADMIN)))
    .toList();
```

---

## `Function<T, R>` y `BiFunction<T, U, R>` — transformar valores

`Function<T, R>` describe una transformación pura: dado un valor, producir otro. Es adecuado cuando la transformación **varía según el contexto** y el llamador necesita pasarla como argumento.

### Incorrecto — `Function` donde un método ordinario es más claro

```java
// ❌ Complejidad innecesaria: la función no varía, siempre es la misma
Function<User, String> toDisplayName = user ->
    user.getFirstName() + " " + user.getLastName();

List<String> names = users.stream().map(toDisplayName).toList();

// Más simple y más claro
List<String> names = users.stream().map(User::toDisplayName).toList();
```

### Correcto — `Function` cuando el comportamiento de transformación es intercambiable

```java
// ✅ El llamador decide la estrategia de serialización
public <R> List<R> exportUsers(List<User> users, Function<User, R> serializer) {
    return users.stream().map(serializer).toList();
}

// Distintas llamadas usan distintas transformaciones
List<UserDto> dtos = exportUsers(users, UserDto::from);
List<String> csvRows = exportUsers(users, CsvFormatter::format);
List<JsonNode> json = exportUsers(users, JsonSerializer::toNode);
```

### Composición de funciones

`Function` permite componer transformaciones con `andThen` y `compose`. Solo usar cuando la composición clarifica el flujo; si el resultado es menos legible que un método privado encadenado, elegir el método privado.

```java
// ✅ Composición cuando los pasos son intercambiables o configurables externamente
Function<String, String> normalize = String::trim;
Function<String, String> toUpperCase = String::toUpperCase;
Function<String, String> normalizeAndUpperCase = normalize.andThen(toUpperCase);

// ❌ Composición cuando un método privado con nombre sería más claro
Function<Order, Invoice> pipeline = enrichOrder.andThen(calculateTax).andThen(generateInvoice);
// → Preferir un método privado: Invoice buildInvoice(Order order) { ... }
```

---

## Lazy evaluation — principios generales

La evaluación perezosa consiste en no ejecutar código hasta que su resultado sea necesario. `java.util.function` la habilita, pero no es la única herramienta.

### Cuándo la evaluación perezosa es valiosa

| Situación | Técnica recomendada |
|---|---|
| Cálculo costoso que puede no usarse | `Supplier<T>` o método diferido |
| Colección grande donde solo se necesitan algunos elementos | `Stream` con operaciones intermedias perezosas |
| Inicialización costosa de campo no siempre accedido | Inicialización perezosa con `Supplier` o campo nulo + inicialización en getter |
| Log con interpolación costosa | `log.debug(() -> "Estado: " + buildExpensiveState())` |

### Streams y evaluación perezosa

Las operaciones intermedias de un stream (`filter`, `map`, `flatMap`) son perezosas: no se ejecutan hasta que una operación terminal (`collect`, `findFirst`, `count`) lo solicita. Esto es evaluación perezosa integrada en la plataforma.

```java
// ✅ Solo se procesan los primeros 10 elementos que pasan el filtro
// No se filtra ni transforma la colección completa
List<Invoice> sample = allInvoices.stream()
    .filter(Invoice::isPending)
    .map(invoiceService::enrich)  // costoso — solo se llama para los que pasen el filtro
    .limit(10)
    .toList();
```

---

## Cuándo no usar interfaces funcionales de `java.util.function`

| Situación | Por qué no usarlas |
|---|---|
| La lógica no varía entre llamadas | Un método privado expresa mejor la intención |
| El cuerpo supera 2–3 líneas | Extraer a método con nombre; la lambda pierde claridad |
| Hay efectos secundarios complejos | Un método con nombre documenta mejor el efecto |
| Se encadenan más de 2–3 funciones | La composición se vuelve difícil de depurar |
| Se necesita lanzar checked exceptions | Las interfaces funcionales no las declaran; el casting es ruido |

### El caso de las checked exceptions

Las interfaces de `java.util.function` no declaran checked exceptions. Forzarlas produce castings feos o interfaces funcionales propias que pocas veces valen la pena.

```java
// ❌ Feo — checked exception envuelta en unchecked solo para satisfacer la firma
Function<Path, String> readFile = path -> {
    try {
        return Files.readString(path);
    } catch (IOException e) {
        throw new UncheckedIOException(e);
    }
};

// ✅ Método privado con la firma correcta
private String readFile(Path path) throws IOException {
    return Files.readString(path);
}
```

---

## Señales de violación

| Señal | Descripción |
|---|---|
| `Consumer` con más de 2–3 líneas de cuerpo | Extraer a método privado y pasar referencia |
| `Supplier` para un valor siempre necesario y barato | Calcular directamente; no hay nada que diferir |
| `Predicate` de un solo uso sin composición | Usar lambda inline o referencia a método |
| `Function` que nunca varía entre llamadas | Reemplazar por método privado |
| Composición de más de 3 funciones con `andThen`/`compose` | Extraer a método privado con nombre descriptivo |
| Checked exception envuelta en `RuntimeException` dentro de una lambda | Usar método privado con la firma correcta |
| `BiFunction` con lógica de negocio extensa | Extraer a clase de dominio con método propio |

---

---
title: java-generics
impact: HIGH
tags: generics, raw-types, wildcards, pecs, type-safety, ClassCastException, java
---

## Nunca uses Raw Types — el compilador te advierte, el runtime te cobra

Un **Raw Type** es usar una clase genérica sin su parámetro de tipo (ej. `List` en lugar de `List<String>`). Al hacerlo, le dices al compilador que descarte toda verificación de tipos sobre esa variable. El código compila, pero el error se traslada al runtime en forma de `ClassCastException`.

---

## Por qué ocurre el `ClassCastException`

Internamente, Java borra los parámetros genéricos en tiempo de compilación (**type erasure**). Una `List<String>` y una `List<Integer>` son el mismo `List` en bytecode. El compilador inserta casts automáticos en los puntos de lectura. Si usas Raw Types, esos casts pueden fallar porque el compilador ya no puede garantizar la consistencia.

```java
// ❌ Raw Type — el compilador emite un warning "unchecked", no un error
List numbers = new ArrayList();
numbers.add(42);
numbers.add("no soy un número");   // el compilador lo permite sin queja

for (Object obj : numbers) {
    Integer n = (Integer) obj;      // ✅ primer elemento: ok
                                    // 💥 segundo elemento: ClassCastException en runtime
}
```

```java
// ✅ Con tipo explícito — el error se detecta en compilación, no en runtime
List<Integer> numbers = new ArrayList<>();
numbers.add(42);
numbers.add("no soy un número");   // ❌ error de compilación — detectado antes de ejecutar
```

---

## Raw Types heredados de APIs antiguas

El caso más frecuente en código real: recibir un objeto sin tipo desde una API pre-generics (pre Java 5) o una librería sin soporte genérico.

### Incorrecto — propagar el Raw Type hacia adentro

```java
// ❌ Se pierde la seguridad de tipos al asignar directo
@SuppressWarnings("unchecked")
public List<User> parseUsers(Object rawData) {
    List users = (List) rawData;    // Raw Type — cualquier elemento puede entrar
    return users;                   // retornas List<User> pero podrías tener cualquier cosa adentro
}
```

### Correcto — validar y castear elemento a elemento

```java
// ✅ Verificar antes de confiar — nunca castear la lista entera a un tipo parametrizado
public List<User> parseUsers(Object rawData) {
    if (!(rawData instanceof List<?>)) {
        throw new IllegalArgumentException("Se esperaba una lista, se recibió: " + rawData.getClass());
    }

    List<?> rawList = (List<?>) rawData;
    List<User> result = new ArrayList<>(rawList.size());

    for (Object element : rawList) {
        if (!(element instanceof User user)) {
            throw new IllegalArgumentException("Elemento inválido en la lista: " + element.getClass());
        }
        result.add(user);
    }

    return result;
}
```

> Nunca hagas `(List<User>) rawList` directamente. El cast se compila sin error (por type erasure), pero no valida los elementos. El `ClassCastException` aparecerá después, en el sitio de uso, no aquí.

---

## Raw Types en `instanceof` — excepción válida

El único lugar donde un Raw Type con comodín es correcto e inevitable es en `instanceof`, porque los genéricos no participan en la verificación de tipos en runtime.

```java
// ✅ Correcto y necesario — instanceof no puede verificar parámetros genéricos
if (obj instanceof List<?> list) {
    // list es List<?> — seguro para leer como Object, unsafe para asumir el elemento
}

// ❌ Incorrecto — error de compilación: cannot perform instanceof check against parameterized type
if (obj instanceof List<String> list) { }
```

---

## Regla PECS para comodines `<?>`

Cuando diseñas métodos que trabajan con colecciones genéricas y necesitas flexibilidad de tipo, usa la regla **PECS: Producer Extends, Consumer Super**.

| Rol de la colección | Comodín a usar | Puedes... |
|---|---|---|
| Produce elementos (solo lees de ella) | `? extends T` | leer como `T`, no escribir |
| Consume elementos (solo escribes en ella) | `? super T` | escribir `T`, leer como `Object` |
| Ambos roles o tipo exacto necesario | `T` sin comodín | leer y escribir |

### Producer Extends — lees desde la colección

```java
// ❌ Demasiado restrictivo — solo acepta List<Number>, no List<Integer> ni List<Double>
public double sum(List<Number> numbers) {
    double total = 0;
    for (Number n : numbers) {
        total += n.doubleValue();
    }
    return total;
}

// ✅ Producer Extends — la lista produce Numbers hacia el método
// Acepta List<Number>, List<Integer>, List<Double>, List<Long>...
public double sum(List<? extends Number> numbers) {
    double total = 0;
    for (Number n : numbers) {     // lees como Number — seguro
        total += n.doubleValue();
    }
    return total;
    // numbers.add(1.5);           // ❌ no puedes escribir — el compilador lo impide
}
```

### Consumer Super — escribes hacia la colección

```java
// ✅ Consumer Super — la colección consume Integers desde el método
// Acepta List<Integer>, List<Number>, List<Object>
public void fillWithDefaults(List<? super Integer> target, int count) {
    for (int i = 0; i < count; i++) {
        target.add(0);             // escribes Integer — seguro
    }
    // Integer x = target.get(0); // ❌ no puedes leer como Integer — solo como Object
}
```

### Sin comodín — necesitas leer y escribir

```java
// ✅ Tipo exacto cuando el método lee y escribe en la misma colección
public void swap(List<String> list, int i, int j) {
    String temp = list.get(i);    // lees
    list.set(i, list.get(j));
    list.set(j, temp);            // escribes
}
```

---

## `<?>` vs `<Object>` — no son equivalentes

```java
// List<Object> solo acepta listas declaradas como List<Object>
public void printAll(List<Object> list) { ... }

List<String> strings = List.of("a", "b");
printAll(strings);    // ❌ error de compilación — List<String> no es List<Object>

// List<?> acepta cualquier List parametrizada
public void printAll(List<?> list) {
    for (Object o : list) {       // lees como Object
        System.out.println(o);
    }
}

printAll(strings);    // ✅ funciona
```

> `List<?>` significa "una lista de algún tipo desconocido". Puedes iterar sus elementos como `Object`, pero no puedes agregarle nada (excepto `null`).

---

## Señales de violación

| Señal | Descripción |
|---|---|
| `List`, `Map`, `Set` sin parámetro de tipo | Siempre parametrizar |
| Warning del compilador: `unchecked cast` o `unchecked call` | Resolver, no suprimir con `@SuppressWarnings` sin entender el porqué |
| Cast directo `(List<Foo>) someRawList` | Validar elemento a elemento |
| `List<Object>` como parámetro de método que no escribe | Reemplazar con `List<?>` o `List<? extends T>` |
| `ClassCastException` al leer de una colección | Rastrear el Raw Type que la originó |

---

---
title: java-immutability
impact: HIGH
tags: inmutabilidad, final, record, value-object, encapsulamiento, concurrencia
---

## Los objetos que no cambian son más seguros, simples y predecibles

Un objeto inmutable es aquel cuyo estado no puede cambiar después de su construcción. No necesita sincronización para ser seguro en entornos concurrentes, no puede ser corrompido por código externo, y es más fácil de razonar porque su estado es siempre el que tenía al crearse.

La regla práctica: **todo debería ser inmutable por defecto. Hacer mutable solo lo que tenga una razón explícita para serlo.**

---

## `final` en campos: señal de intención, no solo de compilador

Declarar un campo `final` comunica que su referencia no cambiará después de la construcción. El compilador lo garantiza. Sin `final`, cualquier método de la clase puede reasignar el campo — el lector debe leer todo el código para saber si ocurre.

### Incorrecto — campos mutables sin razón

```java
public class Money {

    private double amount;       // ❌ ¿Por qué puede cambiar?
    private String currency;     // ❌ ¿Por qué puede cambiar?

    public Money(double amount, String currency) {
        this.amount   = amount;
        this.currency = currency;
    }

    // Ahora cualquier método puede hacer: this.amount = 0;
}
```

### Correcto — campos `final` que expresan inmutabilidad

```java
/**
 * Representa un monto monetario con su moneda.
 * Inmutable: el valor y la moneda no cambian tras la construcción.
 */
public class Money {

    private final double amount;
    private final String currency;

    /**
     * @param amount   monto en la moneda indicada; debe ser positivo
     * @param currency código ISO 4217 de la moneda
     */
    public Money(double amount, String currency) {
        if (amount < 0) throw new IllegalArgumentException("El monto no puede ser negativo");
        Objects.requireNonNull(currency, "La moneda no puede ser nula");
        this.amount   = amount;
        this.currency = currency;
    }

    public double getAmount()   { return amount; }
    public String getCurrency() { return currency; }

    /**
     * Retorna un nuevo Money con el monto sumado.
     * El objeto original no se modifica.
     *
     * @param other monto a sumar; debe tener la misma moneda
     * @return nuevo Money con la suma
     */
    public Money add(Money other) {
        if (!this.currency.equals(other.currency)) {
            throw new IllegalArgumentException("No se pueden sumar monedas distintas");
        }
        return new Money(this.amount + other.amount, this.currency);
    }
}
```

Las operaciones que "modifican" el valor retornan un objeto nuevo, igual que `String` en Java.

---

## `record` para objetos de valor (Java 16+)

`record` genera automáticamente constructor, getters, `equals`, `hashCode` y `toString`. Es la forma más expresiva de crear objetos de valor inmutables.

### Incorrecto — clase de valor con boilerplate manual

```java
public class Coordinates {

    private final double latitude;
    private final double longitude;

    public Coordinates(double latitude, double longitude) {
        this.latitude  = latitude;
        this.longitude = longitude;
    }

    public double getLatitude()  { return latitude; }
    public double getLongitude() { return longitude; }

    @Override
    public boolean equals(Object o) { ... }    // 10+ líneas

    @Override
    public int hashCode() { ... }

    @Override
    public String toString() { ... }
}
```

### Correcto — `record` cuando el objeto es solo datos inmutables

```java
/**
 * Par de coordenadas geográficas.
 *
 * @param latitude  latitud en grados decimales
 * @param longitude longitud en grados decimales
 */
public record Coordinates(double latitude, double longitude) {

    // Validación compacta en el constructor canónico
    public Coordinates {
        if (latitude < -90 || latitude > 90)
            throw new IllegalArgumentException("Latitud fuera de rango: " + latitude);
        if (longitude < -180 || longitude > 180)
            throw new IllegalArgumentException("Longitud fuera de rango: " + longitude);
    }
}

// Uso
Coordinates origin = new Coordinates(19.4326, -99.1332);
System.out.println(origin.latitude());    // getter generado
```

### Cuándo usar `record` vs clase tradicional

| Situación | Usar |
|---|---|
| Solo transporta datos, sin comportamiento complejo | `record` |
| Objeto de valor del dominio (coordenadas, dinero, rango) | `record` |
| Necesita herencia de clase | Clase tradicional (records no pueden extender clases) |
| Tiene estado mutable como parte de su diseño | Clase tradicional |
| Entidad JPA/Hibernate | Clase tradicional (JPA requiere constructor vacío y campos mutables) |

---

## `final` en parámetros de método

Declarar parámetros como `final` previene la reasignación accidental dentro del método. En métodos largos o con lógica compleja, comunica que el parámetro no cambia de referencia a lo largo del cuerpo.

```java
// ✅ final en parámetros — el compilador avisa si se intenta reasignar
public void registerOrder(final Order order, final Customer customer) {
    Objects.requireNonNull(order, "La orden no puede ser nula");
    Objects.requireNonNull(customer, "El cliente no puede ser nulo");

    // order = new Order(); ← error de compilación — previene bugs accidentales
    order.assignTo(customer);
    repository.save(order);
}
```

> En métodos cortos y simples, `final` en parámetros es opcional. Aporta más valor en métodos más largos o cuando el nombre del parámetro podría confundirse con una variable local.

---

## Colecciones en objetos inmutables

Un campo `final` que apunta a una colección **no hace inmutable el contenido** de esa colección. La referencia no puede reasignarse, pero la colección puede modificarse.

### Incorrecto — campo final pero colección mutable filtrable al exterior

```java
public class Course {

    private final List<String> students = new ArrayList<>();

    public List<String> getStudents() {
        return students;    // ❌ El llamador puede hacer students.clear()
    }
}
```

### Correcto — proteger el contenido de la colección

```java
public class Course {

    private final List<String> students;

    public Course(List<String> students) {
        this.students = List.copyOf(students);    // copia inmutable
    }

    /**
     * @return vista no modificable de los estudiantes inscritos
     */
    public List<String> getStudents() {
        return students;    // ya es inmutable — List.copyOf garantiza esto
    }

    /**
     * Retorna un nuevo Course con el estudiante adicional.
     *
     * @param studentName nombre del estudiante a inscribir
     * @return nuevo Course con la inscripción
     */
    public Course enroll(String studentName) {
        List<String> updated = new ArrayList<>(students);
        updated.add(studentName);
        return new Course(updated);
    }
}
```

---

## Señales de violación

| Señal | Descripción |
|---|---|
| Campo sin `final` que nunca se reasigna | Añadir `final` para comunicar la intención |
| Getter que retorna colección interna mutable | Retornar `unmodifiableList` o `List.copyOf` |
| Clase de solo datos con getters/setters y boilerplate manual | Candidata a `record` |
| Setters en objetos que representan valores de dominio | Los valores de dominio no deben mutar |
| `new ArrayList<>(existingList)` sin `List.copyOf` | `List.copyOf` es más expresivo y garantiza inmutabilidad |

---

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

---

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

---

---
title: java-lombok
impact: HIGH
tags: lombok, boilerplate, builder, getter, setter, constructores, java
---

## Lombok elimina boilerplate — úsalo con criterio, no por defecto

Lombok genera código en tiempo de compilación mediante anotaciones. El objetivo es eliminar código mecánico repetitivo, no ocultar lógica de negocio. Cada anotación que uses debe tener una razón explícita.

---

## Anotaciones permitidas y cuándo usarlas

### `@Getter` / `@Setter` — acceso a campos

Aplica a nivel de clase para generar todos los accessors, o a nivel de campo para control fino.

```java
// ✅ A nivel de clase — todos los campos necesitan getter
@Getter
public class Product {
    private final Long id;
    private final String name;
    private final BigDecimal price;
}

// ✅ A nivel de campo — solo algunos campos son mutables
@Getter
public class Order {
    private final Long id;

    @Getter
    @Setter                         // solo este campo es mutable
    private OrderStatus status;
}
```

> No agregues `@Setter` en clases que deben ser inmutables. Si todos los campos son `final`, `@Setter` no tiene sentido.

---

### `@Builder` — construcción con parámetros opcionales

Usa `@Builder` cuando la clase tiene varios campos opcionales y un constructor con todos los parámetros sería confuso o frágil.

```java
// ✅ @Builder justificado — muchos campos opcionales
@Getter
@Builder
public class NotificationConfig {
    private final String recipientEmail;
    private final String recipientPhone;
    private final boolean sendEmail;
    private final boolean sendSms;
    private final int retryAttempts;
    private final Duration retryDelay;
}

// Uso — legible, sin depender del orden de parámetros
NotificationConfig config = NotificationConfig.builder()
    .recipientEmail("user@example.com")
    .sendEmail(true)
    .retryAttempts(3)
    .retryDelay(Duration.ofSeconds(30))
    .build();
```

```java
// ❌ @Builder innecesario — 2 campos, constructor es más claro
@Builder
public class Coordinates {
    private final double lat;
    private final double lng;
}

// ✅ Constructor directo cuando los parámetros son pocos y obvios
public record Coordinates(double lat, double lng) {}
```

#### `@Builder.Default` — valores por defecto en builders

```java
@Getter
@Builder
public class PaginationRequest {

    @Builder.Default
    private final int page = 0;

    @Builder.Default
    private final int size = 20;

    @Builder.Default
    private final String sortBy = "createdAt";
}
```

#### `toBuilder()` — copiar y modificar una instancia inmutable

```java
@Getter
@Builder(toBuilder = true)
public class OrderConfig {
    private final int maxRetries;
    private final Duration timeout;
    private final boolean notifyOnFailure;
}

// Copiar cambiando solo un campo — sin mutar el original
OrderConfig extended = baseConfig.toBuilder()
    .maxRetries(5)
    .build();
```

---

### `@RequiredArgsConstructor` — inyección por constructor

Genera un constructor con todos los campos `final`. Elimina el boilerplate del constructor de inyección, manteniendo la inyección por constructor como práctica — que es independiente de cualquier framework.

```java
// ✅ Inyección por constructor con Lombok — sin framework
@RequiredArgsConstructor
public class OrderProcessor {

    private final OrderRepository orderRepository;
    private final PaymentGateway paymentGateway;
    private final NotificationSender notificationSender;
}

// ❌ Equivalente manual — innecesario con Lombok
public class OrderProcessor {

    private final OrderRepository orderRepository;
    private final PaymentGateway paymentGateway;
    private final NotificationSender notificationSender;

    public OrderProcessor(OrderRepository orderRepository,
                          PaymentGateway paymentGateway,
                          NotificationSender notificationSender) {
        this.orderRepository = orderRepository;
        this.paymentGateway = paymentGateway;
        this.notificationSender = notificationSender;
    }
}
```

> `@RequiredArgsConstructor` solo incluye campos `final` y campos marcados con `@NonNull`. Los campos opcionales mutables quedan fuera.

---

### `@NoArgsConstructor` / `@AllArgsConstructor`

```java
// @NoArgsConstructor — requerido por frameworks de serialización (Jackson, etc.)
// y otros que instancian objetos vía reflexión
@Getter
@NoArgsConstructor
@AllArgsConstructor
public class UserSnapshot {
    private Long id;
    private String name;
    private String email;
}
```

> Cuando uses `@NoArgsConstructor` junto con `@AllArgsConstructor` en una clase con campos `final`, necesitas `@AllArgsConstructor` para que Lombok pueda construir instancias válidas — `@NoArgsConstructor` solo no puede inicializar campos `final`.

---

### `@ToString` — representación legible

```java
@Getter
@ToString
public class ApiError {
    private final int status;
    private final String message;
    private final Instant timestamp;
}

// Excluir campos sensibles del toString
@Getter
@ToString
public class UserCredentials {
    private final String username;

    @ToString.Exclude          // nunca imprimir contraseñas ni tokens
    private final String passwordHash;

    @ToString.Exclude
    private final String apiKey;
}
```

---

### `@EqualsAndHashCode` — igualdad y hash

```java
// Incluir solo los campos que definen identidad, no todos
@Getter
@EqualsAndHashCode(onlyExplicitlyIncluded = true)
public class Product {

    @EqualsAndHashCode.Include
    private final String sku;          // identidad basada en SKU

    private final String name;
    private final BigDecimal price;    // estos no participan en equals/hashCode
}
```

> En objetos de dominio con identidad basada en un identificador de negocio (como un `sku` o `taxId`), usa `onlyExplicitlyIncluded = true` y marca solo ese campo con `@EqualsAndHashCode.Include`. Así `equals`/`hashCode` son estables incluso si otros campos cambian.

---

### `@Slf4j` — logger declarativo (ver `rule/java-logging.md`)

```java
// ✅ Logger inyectado por Lombok — sin boilerplate de declaración
@Slf4j
@RequiredArgsConstructor
public class OrderProcessor {

    private final OrderRepository orderRepository;

    public Order findById(Long id) {
        log.info("Buscando pedido con id={}", id);
        return orderRepository.findById(id)
            .orElseThrow(() -> new OrderNotFoundException(id));
    }
}
```

---

## Anotaciones a evitar

| Anotación | Razón |
|---|---|
| `@Data` | Genera `@Getter` + `@Setter` + `@ToString` + `@EqualsAndHashCode` + `@RequiredArgsConstructor` todo junto — demasiado implícito, propenso a errores en objetos de dominio y clases con identidad basada en clave de negocio |
| `@Value` | Equivalente inmutable de `@Data` — tiene los mismos problemas de opacidad |
| `@SneakyThrows` | Oculta checked exceptions convirtiéndolas en unchecked sin declararlas — rompe el contrato del método y engaña al compilador |
| `@Cleanup` | Sustituible con `try-with-resources`, que es estándar Java y más legible |
| `@Delegate` | Introduce delegación implícita difícil de seguir; preferir composición explícita |

---

## Señales de violación

| Señal | Descripción |
|---|---|
| `@Data` en una clase de dominio o entidad | Reemplazar con anotaciones específicas (`@Getter`, `@Builder`, etc.) |
| `@AllArgsConstructor` en un servicio con dependencias | Reemplazar con `@RequiredArgsConstructor` y campos `final` |
| `@Builder` en una clase de 2 campos | Usar constructor o `record` directo |
| `@Setter` en campos que deberían ser inmutables | Remover y hacer el campo `final` |
| `@SneakyThrows` en cualquier contexto | Manejar o declarar la excepción explícitamente |
| `@ToString` sin `@ToString.Exclude` en campos sensibles | Excluir contraseñas, tokens, PII |

---

---
title: java-naming-conventions
impact: HIGH
tags: nomenclatura, naming, camelcase, pascalcase, paquetes, clases, métodos, variables, constantes, convenciones, java
---

## Los nombres siguen las convenciones estándar de Java sin excepción

Las convenciones de nomenclatura de Java no son preferencias de estilo: son el contrato de legibilidad del ecosistema. Un identificador mal capitalizado rompe la expectativa del lector antes de que procese su significado. El compilador no las exige, pero cualquier equipo y cualquier herramienta de análisis estático sí lo hacen.

---

## Tabla de referencia rápida

| Elemento | Formato | Ejemplo |
|---|---|---|
| Paquete | `lowercase.separado.por.puntos` | `com.company.geometry.shapes` |
| Clase / Interface / Record | `PascalCase` | `AudioMixer`, `Drawable` |
| Enum (tipo) | `PascalCase` | `ConnectionState` |
| Valor de enum | `UPPER_SNAKE_CASE` | `PENDING`, `IN_PROGRESS` |
| Método | `camelCase` — verbo o verbo + sustantivo | `calculateArea()`, `readNextLine()` |
| Variable local / parámetro | `camelCase` — sustantivo o adjetivo + sustantivo | `elapsedTime`, `isVisible` |
| Campo de instancia | `camelCase` | `bufferSize`, `retryCount` |
| Constante (`static final`) | `UPPER_SNAKE_CASE` | `MAX_RETRIES`, `DEFAULT_TIMEOUT_MS` |
| Variable de tipo genérico | Una sola letra mayúscula | `T`, `E`, `K`, `V` |
| Anotación | `PascalCase` | `@Override`, `@FunctionalInterface` |

---

## Paquetes — todo en minúsculas, sin guiones ni mayúsculas

Los paquetes usan solo letras minúsculas y puntos. Nunca guiones, guiones bajos ni mayúsculas.

```java
// ❌ Incorrecto
package com.company.AudioEngine;
package com.company.audio_engine;
package com.company.audioEngine;

// ✅ Correcto
package com.company.audio.engine;
```

La estructura estándar sigue el dominio invertido más el módulo funcional:

```
com.company.modulename
│             └── geometry, physics, audio, rendering, storage...
└── com.acme, org.example, io.myapp...
```

---

## Clases, interfaces, records y enums — PascalCase, siempre

Cada palabra del nombre empieza con mayúscula. Sin guiones bajos, sin minúscula inicial.

```java
// ❌ Incorrecto
public class audioMixer { }
public class Audio_Mixer { }
public interface drawable { }
public record point2d() { }
public enum connection_state { }

// ✅ Correcto
public class AudioMixer { }
public interface Drawable { }
public record Point2D(double x, double y) { }
public enum ConnectionState { }
```

### Sufijos que indican rol — úsalos consistentemente

Los sufijos comunican la responsabilidad de la clase dentro del proyecto. Estos son los más comunes en cualquier tipo de proyecto Java:

| Sufijo | Cuándo usarlo | Ejemplo |
|---|---|---|
| `Reader` / `Writer` | Lee o escribe datos de una fuente | `CsvReader`, `BinaryWriter` |
| `Parser` | Transforma texto o bytes en objetos | `JsonParser`, `CommandParser` |
| `Formatter` | Convierte objetos a representación textual | `DateFormatter`, `TableFormatter` |
| `Converter` | Transforma un tipo en otro | `UnitConverter`, `ColorConverter` |
| `Validator` | Verifica que un valor cumple reglas | `InputValidator`, `RangeValidator` |
| `Builder` | Construye objetos complejos paso a paso | `QueryBuilder`, `ReportBuilder` |
| `Handler` | Responde a un evento o condición | `ErrorHandler`, `KeyboardHandler` |
| `Listener` | Observa y reacciona a cambios de estado | `WindowListener`, `ProgressListener` |
| `Util` / `Utils` | Métodos estáticos utilitarios sin estado | `MathUtils`, `StringUtils` |
| `Exception` | Excepción personalizada del dominio | `ParseException`, `OutOfBoundsException` |

---

## Métodos — camelCase, inician con verbo

El primer token es siempre un verbo que describe la acción. El nombre debe responder a la pregunta: *¿qué hace este método?*

```java
// ❌ Incorrecto — sin verbo, PascalCase o con guiones bajos
public double CircleArea() { }
public void render_frame() { }
public boolean visible() { }    // ambiguo: ¿verifica? ¿cambia visibilidad?

// ✅ Correcto
public double calculateCircleArea() { }
public void renderFrame() { }
public boolean isVisible() { }
```

### Prefijos de verbo por convención

| Prefijo | Uso |
|---|---|
| `get` | Devuelve el valor de un campo — `getWidth()` |
| `set` | Asigna un valor a un campo — `setVolume()` |
| `is` / `has` / `can` | Devuelve `boolean` — `isRunning()`, `hasNext()`, `canResize()` |
| `find` | Búsqueda que puede no encontrar resultado — `findById()` |
| `calculate` / `compute` | Deriva un valor a partir de otros — `calculateDistance()` |
| `build` / `create` | Construye y retorna un nuevo objeto — `buildQuery()` |
| `read` / `write` | Entrada y salida de datos — `readLine()`, `writeBytes()` |
| `parse` | Interpreta texto o bytes como objeto — `parseConfig()` |
| `validate` / `check` | Verifica una condición — `validateInput()` |
| `process` / `handle` | Ejecuta lógica sobre una entidad o evento — `processFrame()` |
| `render` / `draw` | Produce salida visual — `renderScene()`, `drawGrid()` |

---

## Variables locales y parámetros — camelCase, sustantivos descriptivos

Nunca una sola letra salvo contadores en bucles cortos. El nombre debe revelar la intención, no el tipo.

```java
// ❌ Incorrecto — nombres sin significado o con el tipo en el nombre
int x;
String strLabel;
List<Node> nodeList;    // el tipo ya dice que es una lista
double d;

// ✅ Correcto
int frameCount;
String windowTitle;
List<Node> visibleNodes;
double aspectRatio;
```

### Contadores en bucles — `i`, `j`, `k` son aceptables en bucles cortos

```java
// ✅ Aceptable — bucle corto sin semántica adicional en el índice
for (int i = 0; i < MAX_RETRIES; i++) { ... }

// ✅ Preferible cuando el índice tiene significado propio
for (int rowIndex = 0; rowIndex < totalRows; rowIndex++) { ... }
```

---

## Campos de instancia — camelCase, sin prefijos húngaros

No usar prefijos como `m`, `_`, `s_` ni el nombre del tipo como parte del identificador.

```java
// ❌ Incorrecto
private String mTitle;
private int _frameCount;
private List<Layer> layerList;

// ✅ Correcto
private String title;
private int frameCount;
private List<Layer> activeLayers;
```

---

## Constantes — UPPER_SNAKE_CASE para todo `static final`

```java
// ❌ Incorrecto
public static final int maxRetries = 3;
public static final double defaultSpeed = 1.5;

// ✅ Correcto
public static final int MAX_RETRIES = 3;
public static final double DEFAULT_SPEED = 1.5;
public static final Duration READ_TIMEOUT = Duration.ofSeconds(30);
```

---

## Valores de enum — UPPER_SNAKE_CASE

```java
// ❌ Incorrecto
public enum ConnectionState {
    connecting,
    connected,
    Disconnected,
    WAITING_for_retry
}

// ✅ Correcto
public enum ConnectionState {
    CONNECTING,
    CONNECTED,
    DISCONNECTED,
    WAITING_FOR_RETRY
}
```

---

## Singular vs. plural

| Elemento | Regla | Ejemplo |
|---|---|---|
| Clase que modela una entidad o concepto | Singular | `Node`, `AudioClip`, `Color` |
| Campo o variable que agrupa varios elementos | Plural | `activeNodes`, `loadedClips` |
| Clase con responsabilidad única sobre un concepto | Singular | `FileParser`, `ImageConverter` |
| Paquete que agrupa varias clases del mismo tipo | Plural | `parsers`, `listeners`, `filters` |
| Enum | Singular — representa un estado, no una lista | `ConnectionState`, `RenderMode` |
| Excepción | Singular — representa un evento puntual | `ParseException`, `ReadTimeoutException` |

```java
// ❌ Incorrecto
public class Nodes { }                    // clase de entidad en plural
List<AudioClip> clip = new ArrayList<>(); // colección en singular

// ✅ Correcto
public class Node { }
List<AudioClip> loadedClips = new ArrayList<>();
```

---

## Señales de violación

| Señal | Corrección |
|---|---|
| Clase con minúscula inicial (`audioMixer`) | Renombrar a `PascalCase`: `AudioMixer` |
| Método sin verbo inicial (`circleArea()`) | Agregar verbo: `calculateCircleArea()` |
| Constante en `camelCase` (`maxRetries`) | Renombrar a `UPPER_SNAKE_CASE`: `MAX_RETRIES` |
| Variable con prefijo húngaro (`mTitle`, `_count`) | Eliminar el prefijo |
| Paquete con mayúsculas o guiones (`com.Company.Audio`) | Pasar todo a minúsculas |
| Campo de colección en singular (`private List<Node> node`) | Renombrar al plural: `nodes` |
| Valor de enum en `camelCase` (`waitingForRetry`) | Renombrar a `WAITING_FOR_RETRY` |

---

---
title: java-object-methods
impact: HIGH
tags: equals, hashCode, toString, object, contratos, colecciones, identidad
---

## Todo objeto en Java hereda un contrato que hay que respetar

`Object` es la clase raíz de toda jerarquía en Java. Sus métodos —`equals`, `hashCode` y `toString`— tienen contratos que, si se violan, producen bugs silenciosos y difíciles de rastrear, especialmente dentro de colecciones.

---

## La regla de oro: `equals` y `hashCode` siempre juntos

**Si dos objetos son iguales según `equals()`, su `hashCode()` debe ser idéntico.**

Este contrato existe porque `HashMap`, `HashSet`, `LinkedHashMap` y todas las colecciones basadas en hash usan `hashCode()` para ubicar el bucket donde buscarán el objeto, y luego `equals()` para confirmarlo. Si rompes el contrato, el objeto existe en la colección pero es imposible encontrarlo.

### Incorrecto — `equals` sin `hashCode`

```java
public class Product {

    private final String sku;
    private final String name;

    public Product(String sku, String name) {
        this.sku  = sku;
        this.name = name;
    }

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof Product other)) return false;
        return Objects.equals(sku, other.sku);
    }

    // ❌ hashCode() no sobrescrito — hereda el de Object (basado en referencia)
}
```

```java
// El bug silencioso:
Set<Product> catalog = new HashSet<>();
Product p1 = new Product("SKU-001", "Laptop");
Product p2 = new Product("SKU-001", "Laptop");

System.out.println(p1.equals(p2));     // true  — equals dice que son iguales
catalog.add(p1);
System.out.println(catalog.contains(p2)); // false — hashCode distinto, el Set no lo encuentra
catalog.add(p2);
System.out.println(catalog.size());    // 2     — el Set tiene el mismo producto duplicado
```

### Correcto — `equals` y `hashCode` coherentes

```java
public class Product {

    private final String sku;
    private final String name;

    public Product(String sku, String name) {
        Objects.requireNonNull(sku,  "El SKU no puede ser nulo");
        Objects.requireNonNull(name, "El nombre no puede ser nulo");
        this.sku  = sku;
        this.name = name;
    }

    /**
     * Dos productos son iguales si tienen el mismo SKU, independientemente del nombre.
     */
    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof Product other)) return false;
        return Objects.equals(sku, other.sku);
    }

    /**
     * Consistente con equals: solo usa el campo SKU.
     */
    @Override
    public int hashCode() {
        return Objects.hash(sku);
    }
}
```

> **Regla**: los campos usados en `equals` deben ser exactamente los mismos que los usados en `hashCode`. Ni más, ni menos.

---

## `record` genera `equals` y `hashCode` automáticamente

Para objetos de valor, `record` implementa ambos métodos usando todos los campos del registro. No hay que sobrescribir nada.

```java
// ✅ equals y hashCode generados automáticamente — usan sku y name
public record Product(String sku, String name) {}

Product p1 = new Product("SKU-001", "Laptop");
Product p2 = new Product("SKU-001", "Laptop");
System.out.println(p1.equals(p2));   // true
System.out.println(p1.hashCode() == p2.hashCode()); // true
```

Si el criterio de igualdad de un `record` no es "todos los campos", deberás usar una clase tradicional y sobrescribir manualmente.

---

## `==` vs `.equals()` — comparar referencias vs. contenido

`==` compara referencias en memoria: pregunta si dos variables apuntan al mismo objeto. `.equals()` compara contenido: pregunta si dos objetos representan el mismo valor.

### Incorrecto — `==` para comparar Strings

```java
String a = new String("activo");
String b = new String("activo");

System.out.println(a == b);        // false — objetos distintos en memoria
System.out.println(a.equals(b));   // true  — mismo contenido
```

### El caso del String pool — por qué a veces `==` parece funcionar

```java
String x = "activo";
String y = "activo";

System.out.println(x == y);    // true — ambas apuntan al mismo literal del pool
```

Los literales de `String` son internados (*interned*) por la JVM. Este comportamiento es un detalle de implementación, no un contrato: **no hay que depender de él**. El código que funciona hoy puede fallar mañana con `new String(...)`, con un valor que viene de un API externa o con una versión de JVM distinta.

```java
// ✅ Siempre .equals() para comparar Strings
if (status.equals("ACTIVE")) { ... }

// ✅ Si status puede ser nulo, poner la constante primero (Yoda condition)
if ("ACTIVE".equals(status)) { ... }

// ✅ O usar Objects.equals para nulos de ambos lados
if (Objects.equals(status, other.status)) { ... }
```

### `==` sí es correcto para primitivos y enums

```java
int a = 5;
int b = 5;
System.out.println(a == b);   // ✅ correcto — primitivos se comparan con ==

OrderStatus s1 = OrderStatus.ACTIVE;
OrderStatus s2 = OrderStatus.ACTIVE;
System.out.println(s1 == s2); // ✅ correcto — los enum son singletons garantizados
```

### La trampa del autoboxing con `Integer`

```java
Integer x = 127;
Integer y = 127;
System.out.println(x == y);    // true  — la JVM cachea -128..127

Integer a = 128;
Integer b = 128;
System.out.println(a == b);    // false — fuera del rango cacheado, son objetos distintos
System.out.println(a.equals(b)); // true — siempre usar .equals() con Integer, Long, Double
```

---

## `toString` — para logging y debugging, no para lógica de negocio

`toString` debe describir el objeto de forma legible para un desarrollador. No debe ser parseado ni usado como fuente de datos en la lógica de la aplicación.

### Incorrecto — `toString` por defecto (hereda de Object)

```java
Product product = new Product("SKU-001", "Laptop");
System.out.println(product);   // com.example.Product@1b6d3586 — inútil en logs
```

### Correcto — `toString` descriptivo

```java
@Override
public String toString() {
    return "Product{sku='" + sku + "', name='" + name + "'}";
}

// O con Lombok
@ToString
public class Product { ... }

// Los record lo generan automáticamente:
// Product[sku=SKU-001, name=Laptop]
```

### Incorrecto — parsear `toString` en lógica de negocio

```java
// ❌ toString es para humanos, no para máquinas
String raw = product.toString();
String sku = raw.split("sku='")[1].split("'")[0];   // frágil y equivocado
```

---

## Cuándo implementar `Comparable`

`Comparable<T>` debe implementarse cuando la clase tiene un orden natural (fechas, precios, calificaciones). Sin él, `Collections.sort()` y `TreeSet` fallan en tiempo de ejecución.

```java
/**
 * Representa una calificación académica ordenable de menor a mayor.
 */
public class Grade implements Comparable<Grade> {

    private final double value;

    public Grade(double value) {
        if (value < 0 || value > 10)
            throw new IllegalArgumentException("Calificación fuera de rango: " + value);
        this.value = value;
    }

    @Override
    public int compareTo(Grade other) {
        return Double.compare(this.value, other.value);
    }

    @Override
    public boolean equals(Object o) {
        if (!(o instanceof Grade other)) return false;
        return Double.compare(value, other.value) == 0;
    }

    @Override
    public int hashCode() {
        return Double.hashCode(value);
    }
}
```

> `compareTo` debe ser consistente con `equals`: si `a.compareTo(b) == 0`, entonces `a.equals(b)` debe ser `true`. Si no lo son, `TreeSet` y `TreeMap` se comportan de forma inesperada.

---

## Señales de violación

| Señal | Descripción |
|---|---|
| `equals` sobrescrito sin `hashCode` | Rompe el contrato con todas las colecciones hash |
| `==` para comparar `String`, `Integer`, `Long` u objetos de valor | Usar `.equals()` o `Objects.equals()` |
| `toString` heredado de `Object` en clases de dominio | Inútil en logs — implementar o usar `@ToString` |
| `compareTo` inconsistente con `equals` | `TreeSet`/`TreeMap` se comportan de forma inesperada |
| Parsear el resultado de `toString` en lógica de negocio | `toString` es para humanos, no para máquinas |
| `hashCode` que usa más campos que `equals` | Dos objetos iguales tendrían hashCodes distintos |

---

---
title: java-project-structure
impact: HIGH
tags: estructura, paquetes, carpetas, escalado, organización, principios, java
---

## La estructura de paquetes refleja cómo el sistema está organizado conceptualmente

Un paquete no es una carpeta técnica — es una declaración de que las clases que contiene pertenecen al mismo concepto y cambian por las mismas razones. La estructura correcta depende del tipo de proyecto, su tamaño y su dominio, no de una plantilla fija.

La pregunta que guía cada decisión: **¿qué tienen en común estas clases?**

---

## Principios de decisión

### 1. Un paquete agrupa clases que cambian juntas

Si modificar una funcionalidad implica tocar clases de varios paquetes constantemente, los límites están mal trazados. Las clases que evolucionan juntas deben vivir juntas.

### 2. El nombre describe qué son las clases adentro, no cómo funcionan

```java
// ❌ El nombre describe tecnología o rol técnico sin contexto de dominio
com.company.app.helpers
com.company.app.managers
com.company.app.handlers
com.company.app.objects

// ✅ El nombre describe el concepto que agrupa las clases
com.company.app.invoice
com.company.app.rendering
com.company.app.export
com.company.app.validation
```

`helpers` y `managers` no dicen nada: son cajones donde termina el código que nadie supo dónde poner.

### 3. Los sub-paquetes se crean cuando hay dos conceptos distintos conviviendo, no por anticipación

No crees estructura vacía esperando que el proyecto crezca. Un paquete con tres clases no necesita sub-paquetes. Cuando un paquete empieza a tener clases que no están relacionadas entre sí, ese es el momento de dividir.

### 4. Plural para agrupaciones del mismo concepto, singular para dominios funcionales

```java
// Plural — múltiples clases que representan variantes del mismo concepto
com.company.app.parsers      // CsvParser, JsonParser, XmlParser
com.company.app.validators   // EmailValidator, RangeValidator
com.company.app.filters      // BlurFilter, ContrastFilter

// Singular — un dominio o módulo funcional con vida propia
com.company.app.billing
com.company.app.rendering
com.company.app.audio
```

---

## Los tres niveles de escala

### Nivel 1 — Un solo dominio, pocas clases

La organización es plana. Los paquetes reflejan los conceptos principales del problema que resuelve el proyecto.

**Cuándo**: proyectos con menos de ~20 clases, un solo propósito claro.

Los nombres de los paquetes cambian completamente según el tipo de proyecto — lo que se mantiene es el principio de que cada paquete describe un concepto del dominio:

```
// Herramienta de línea de comandos — convierte archivos entre formatos
com.company.converter
├── parsers/       ← lee distintos formatos de entrada
├── writers/       ← escribe distintos formatos de salida
├── model/         ← representación interna del documento
└── Main.java

// Librería de utilidades matemáticas
com.company.mathlib
├── geometry/      ← figuras, áreas, perímetros
├── statistics/    ← media, desviación, distribuciones
└── matrix/        ← operaciones matriciales

// Aplicación de escritorio JavaFX — gestor de tareas
com.company.taskapp
├── model/         ← Task, Category, Priority
├── view/          ← pantallas y componentes visuales
├── viewmodel/     ← estado y lógica de presentación
└── storage/       ← lectura y escritura de datos locales
```

Tres tipos de proyecto radicalmente distintos, el mismo principio aplicado.

---

### Nivel 2 — Múltiples dominios funcionales

Cuando el sistema cubre varios dominios independientes, cada dominio se convierte en un paquete raíz con su propia organización interna. Los dominios se comunican a través de interfaces, no importando clases internas entre sí.

**Cuándo migrar de nivel 1 a nivel 2**: cuando aparece un segundo dominio con sus propias clases sin relación con el primero, o cuando el paquete raíz empieza a mezclar conceptos que no tienen nada que ver entre sí.

```
// Motor de videojuego 2D
com.company.engine
├── physics/
│   ├── Body.java
│   ├── Collision.java
│   └── World.java
├── rendering/
│   ├── Renderer.java
│   ├── Sprite.java
│   └── Camera.java
├── audio/
│   ├── AudioClip.java
│   └── AudioMixer.java
├── input/
│   ├── Keyboard.java
│   └── Mouse.java
└── shared/        ← solo lo genuinamente transversal: Vector2D, Rectangle, Color

// Aplicación de escritorio con múltiples módulos funcionales
com.company.financeapp
├── budget/
│   ├── model/
│   └── view/
├── expenses/
│   ├── model/
│   └── view/
├── reports/
│   ├── model/
│   └── export/
└── shared/        ← Money, DateRange, Currency
```

---

### Nivel 3 — Módulos independientes

Cuando un dominio es suficientemente grande para tener su propio ciclo de desarrollo o equipo, se separa en un módulo con su propio archivo de build. Cada módulo es un proyecto Java independiente que puede compilarse y versionarse por separado.

**Cuándo migrar de nivel 2 a nivel 3**: cuando un dominio supera ~30 clases, cuando equipos distintos trabajan en dominios distintos, o cuando un dominio necesita ser reutilizado como librería por otros proyectos.

```
engine/                        ← proyecto raíz
├── engine-physics/
│   └── src/main/java/com/company/engine/physics/
├── engine-rendering/
│   └── src/main/java/com/company/engine/rendering/
├── engine-audio/
│   └── src/main/java/com/company/engine/audio/
└── engine-shared/             ← del que los demás módulos dependen
    └── src/main/java/com/company/engine/shared/
```

---

## La carpeta `shared` — úsala con disciplina

`shared` es para código que múltiples dominios usan y que no pertenece a ninguno en particular. El riesgo es que se convierta en un cajón de sastre.

```java
// ✅ Pertenece en shared — lo usan varios dominios, no tiene dueño claro
package com.company.app.shared;   // Vector2D, Money, DateRange, Result<T>

// ❌ No pertenece en shared — tiene un dueño claro
// InvoiceFormatter  → va en billing
// SpriteLoader      → va en rendering
// BudgetCalculator  → va en budget
```

**Regla**: si una clase en `shared` solo la usa un dominio, muévela a ese dominio.

---

## Señales de que la estructura necesita reorganizarse

| Señal | Acción |
|---|---|
| Un paquete tiene más de 15–20 clases sin sub-paquetes | Identificar si hay dos conceptos distintos y dividir |
| Modificar una funcionalidad implica tocar clases en 4+ paquetes | Los límites están mal trazados — reagrupar por concepto |
| `shared` tiene más clases que cualquier dominio | Auditar y mover cada clase a su dominio real |
| Dos dominios importan clases internas entre sí | Extraer lo compartido a `shared` o redefinir los límites |
| Hay paquetes vacíos o con una sola clase | Eliminar — no crear estructura por anticipación |
| El nombre del paquete no describe el concepto sino el rol técnico | Renombrar para que refleje qué son las clases adentro |

---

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

---

---
title: java-static-analysis
impact: HIGH
tags: checkstyle, pmd, spotbugs, formatter-maven-plugin, impsort-maven-plugin, calidad, automatización, maven, ci
---

## El agente aplica las reglas al escribir; el build las hace innegociables

Todas las reglas de esta skill dependen de que el agente (o la persona) las recuerde y las aplique en cada archivo. Un pipeline de Maven que verifica mecánicamente el código no depende de la memoria de nadie: falla el build si una regla se rompe, sin excepción y sin importar quién escribió el código.

Este archivo documenta el stack de cuatro plugins de Maven que automatiza la aplicación de las reglas de esta skill, y qué regla concreta refuerza cada uno. Los archivos de configuración de referencia viven en `config/` dentro de esta skill, listos para copiarse a un proyecto real.

---

## Dos tipos de plugin: los que corrigen y los que solo verifican

| Tipo | Plugins | Fase de Maven | Comportamiento |
|---|---|---|---|
| **Autocorrección** | `impsort-maven-plugin`, `formatter-maven-plugin` | `process-sources` (antes de compilar) | Reescriben el archivo `.java` directamente. No fallan el build. |
| **Verificación (gate)** | `maven-checkstyle-plugin`, `maven-pmd-plugin`, `spotbugs-maven-plugin` | `verify` (después de compilar y testear) | Solo reportan y **rompen el build**. Nunca modifican código. |

El orden importa: si el formateo y el orden de imports se corrigen automáticamente antes de compilar, cuando Checkstyle/PMD/SpotBugs corren en `verify` ya no quedan violaciones triviales de estilo — solo quedan violaciones de diseño o de lógica que sí requieren una decisión humana (o del agente).

El bloque completo `<build><plugins>` con las 5 herramientas configuradas, en el orden correcto, está en `config/pom-plugins-snippet.xml`.

---

## Capa 1 — `impsort-maven-plugin`: orden de imports

Ordena los imports por grupo (`java.` → `javax.` → `jakarta.` → `org.` → `com.`) y **elimina imports no usados** automáticamente, sin intervención manual.

```xml
<groups>java.,javax.,jakarta.,org.,com.</groups>
<staticGroups>java,*</staticGroups>
<removeUnused>true</removeUnused>
```

Refuerza directamente `rule/java-imports.md`. Como este plugin ya corrige el orden antes de compilar, la regla `ImportOrder` de Checkstyle (ver más abajo) se configura como `warning` en vez de `error`: es una red de seguridad, no la primera línea de defensa.

---

## Capa 2 — `formatter-maven-plugin`: formato consistente

Aplica el perfil `config/eclipse-formatter.xml` a cada archivo antes de compilar. Los ajustes clave del perfil:

| Ajuste | Valor |
|---|---|
| Indentación | Tabs (`tabulation.char = tab`), ancho visual 4 |
| Longitud de línea | 120 columnas (`lineSplit`) |
| Posición de llaves | Misma línea de apertura — estilo K&R (`brace_position = end_of_line`) |

Con este plugin activo, nunca se discute manualmente indentación, llaves o longitud de línea — ni en revisión de código ni en lo que el agente genera. Es la base física sobre la que se aplican `design-clean-code.md` y `java-comments.md`.

---

## Capa 3 — Checkstyle: sintaxis y convenciones

Primer gate de verificación. Opera sobre el árbol de tokens del archivo fuente — no entiende tipos ni flujo de datos, solo estructura y texto. `severity=error` a nivel global: cualquier violación rompe el build salvo que se indique lo contrario por módulo.

| Módulo de `config/checkstyle.xml` | Refuerza |
|---|---|
| `AvoidStarImport`, `RedundantImport`, `UnusedImports` | `rule/java-imports.md` |
| `IllegalImport` (`Date`, `Calendar`, `SimpleDateFormat`, `Thread`, `Vector`, `Hashtable`...) | `rule/java-datetime.md`, `rule/java-concurrency.md` |
| `RegexpSinglelineJava` (prohíbe FQN inline) | `rule/java-imports.md` |
| `VisibilityModifier` (`packageAllowed=false`) | `rule/java-visibility.md` |
| `EqualsHashCode`, `CovariantEquals`, `StringLiteralEquality` | `rule/java-object-methods.md` |
| `CyclomaticComplexity` (máx. 10), `MethodLength` (máx. 40, sin contar líneas vacías) | `rule/design-single-responsibility.md` — convierte "un método hace una sola cosa" en un número verificable |
| `NestedIfDepth` (máx. 3), `NestedTryDepth` (máx. 1) | `rule/design-early-return.md` |
| `HideUtilityClassConstructor` | `rule/design-clean-code.md` |

`ImportOrder` está declarado con `severity="warning"` a propósito: `impsort-maven-plugin` ya corrigió el orden en `process-sources`, así que si Checkstyle lo detecta en `verify` es señal de que algo se ejecutó fuera de orden, no un error de diseño que deba romper el build.

### Supresiones — la excepción debe justificarse, no ocultarse

`config/checkstyle-suppressions.xml` excluye archivos completos de un check puntual, y los comentarios `CHECKSTYLE:OFF: ReglaX` / `CHECKSTYLE:ON` suprimen tramos específicos dentro de un archivo. Ambos mecanismos son legítimos, pero cada supresión debe llevar un comentario explicando **por qué** es un falso positivo — la misma disciplina que exige `rule/java-comments.md` para cualquier comentario que sobreviva en el código.

```xml
<!-- ❌ Supresión sin justificación — invita a abusar del mecanismo -->
<suppress files="LegacyMapper\.java" checks="CyclomaticComplexity" />

<!-- ✅ Supresión justificada -->
<!-- Ignorar falsos positivos de casteos genéricos en logs de validación -->
<suppress files="ExtraSchemaValidator\.java" checks="RegexpSinglelineJava" />
```

---

## Capa 4 — PMD: diseño y semántica estática

PMD analiza el AST (árbol de sintaxis) con contexto semántico, no solo tokens: entiende tipos, herencia y flujo de control. `config/pmd-ruleset.xml` clasifica cada regla en 5 prioridades; `minimumPriority=3` en el plugin significa que **solo las prioridades 1–3 rompen el build**, y 4–5 quedan como reporte informativo.

| Prioridad | Regla destacada | Refuerza |
|---|---|---|
| 1 — Crítico | `UseExplicitTypes` | **`rule/typing-no-var.md`** — esta es la aplicación mecánica real de la prohibición de `var` |
| 1 — Crítico | `AvoidFullyQualifiedNames` (XPath propia del proyecto) | `rule/java-imports.md` |
| 1 — Crítico | `CloseResource` | `rule/java-resources.md` |
| 1 — Crítico | `AvoidCatchingNPE`, `EqualsNull`, `NullAssignment` | `rule/design-error-handling.md` |
| 2 — Alto | `UseTryWithResources` | `rule/java-resources.md` |
| 2 — Alto | `AvoidThrowingRawExceptionTypes`, `AvoidRethrowingException` | `rule/java-exceptions.md` |
| 3 — Medio | `TooManyMethods` (>15), `ExcessiveParameterList` (>5) | `rule/design-single-responsibility.md` |
| 3 — Medio | `AvoidDuplicateLiterals` (>3) | `rule/design-dry.md` |
| 4 — Bajo (solo reporte) | `GodClass`, `TooManyFields` (>10) | `rule/design-single-responsibility.md` |

Si `typing-no-var.md` alguna vez parece "solo una preferencia de estilo", `UseExplicitTypes` en prioridad 1 es la prueba de que este proyecto la trata como un defecto que rompe el build, al mismo nivel que un recurso sin cerrar.

---

## Capa 5 — SpotBugs: lo que Checkstyle y PMD no pueden ver

SpotBugs analiza **bytecode compilado** con seguimiento de flujo de datos. Es la única capa que detecta condiciones de carrera, rutas donde una variable *es* `null` (no solo *podría* serlo), y ciertos patrones de seguridad — nada de esto es visible en el árbol de sintaxis fuente que usan Checkstyle y PMD.

`config/spotbugs-include.xml` sigue un modelo de **lista blanca**: solo se reportan los patrones declarados explícitamente, organizados en bloques:

| Bloque | Patrones ejemplo | Refuerza |
|---|---|---|
| Concurrencia (`MT_CORRECTNESS`) | `IS2_INCONSISTENT_SYNC`, `DC_DOUBLECHECK`, `DL_SYNCHRONIZATION_ON_BOOLEAN` | `rule/java-concurrency.md` |
| Null pointer (`CORRECTNESS`) | `NP_NULL_ON_SOME_PATH`, `NP_ALWAYS_NULL` | `rule/design-error-handling.md` |
| Seguridad (`SECURITY`) | `HRS_REQUEST_PARAMETER_TO_HTTP_HEADER`, `PT_RELATIVE_PATH_TRAVERSAL`, `DMI_CONSTANT_DB_PASSWORD` | Sin regla dedicada todavía en esta skill — ver nota abajo |
| Rendimiento (`PERFORMANCE`) | `SBSC_USE_STRINGBUFFER_CONCATENATION` | `rule/java-strings.md` |

> **Nota**: el bloque de seguridad de `spotbugs-include.xml` es, hoy, la única cobertura de seguridad en toda la skill — no existe un `rule/java-security.md`. Si el proyecto maneja autenticación, entrada de usuario o secretos, vale la pena evaluar si esta skill necesita esa regla dedicada en vez de depender solo del filtro de SpotBugs.

`config/spotbugs-exclude.xml` complementa el include con exclusiones de falsos positivos conocidos (entidades JPA con campos mutables, DTOs con `equals`/`hashCode` generados por Lombok, clases de test). Igual que con Checkstyle, cada exclusión debe tener un comentario que explique por qué es un falso positivo y no una violación real ignorada.

---

## Assets de esta skill — `config/`

| Archivo | Se copia a (ruta esperada por `pom-plugins-snippet.xml`) |
|---|---|
| `pom-plugins-snippet.xml` | Bloque `<build><plugins>` — pegar en el `pom.xml` del proyecto |
| `checkstyle.xml` | `src/main/resources/verification/checkstyle.xml` |
| `checkstyle-suppressions.xml` | `src/main/resources/verification/checkstyle-suppressions.xml` |
| `pmd-ruleset.xml` | `src/main/resources/verification/pmd-ruleset.xml` |
| `spotbugs-include.xml` | `src/main/resources/verification/spotbugs-include.xml` |
| `spotbugs-exclude.xml` | `src/main/resources/verification/spotbugs-exclude.xml` |
| `eclipse-formatter.xml` | `src/main/resources/eclipse-formatter.xml` |

---

## Cuándo aplicar esta regla

- **Ejercicio o programa de consola (1–5 clases)**: no aplica — el costo de configurar 5 plugins no se justifica.
- **Proyecto mediano (6–30 clases)**: aplicar en cuanto el proyecto adopta Maven (ver `rule/java-build-tools.md`). Es el punto natural para instalar el stack completo.
- **Proyecto grande (30+ clases)**: obligatorio. En este tamaño, depender solo de que el agente "recuerde" las reglas ya no es viable.

---

## Señales de violación

| Señal | Problema |
|---|---|
| `mvn verify` pasa pero el código tiene `var`, imports desordenados o `System.out.println` | El stack no está realmente instalado o algún plugin falta en el `pom.xml` |
| Checkstyle/PMD/SpotBugs corren pero nunca rompen el build | Faltan las `<executions>` con `<phase>verify</phase>` y el `<goal>check</goal>` |
| El formateo se discute en revisiones de código | `formatter-maven-plugin` no está en el pipeline, o no se ejecuta antes de entregar el código |
| Un archivo tiene `@SuppressWarnings`, `CHECKSTYLE:OFF` o entradas en `spotbugs-exclude.xml` sin comentario que explique por qué | Supresión no justificada — riesgo de ocultar una violación real |
| `minimumPriority` de PMD se relajó de 3 a un número mayor sin razón documentada | Se está bajando la exigencia del gate en vez de corregir el código |
| Un método está bien nombrado pero excede 40 líneas o complejidad ciclomática 10 | `design-single-responsibility.md` no se aplicó a nivel de método, aunque el nombre sea correcto |

---

---
title: java-streams-and-lambdas
impact: MEDIUM
tags: streams, lambdas, funcional, colecciones, legibilidad, java
---

## Los streams mejoran la legibilidad cuando el pipeline es declarativo

Los streams permiten expresar transformaciones de colecciones de forma declarativa: qué se quiere obtener, no cómo iterar para obtenerlo. Su valor está en la legibilidad del pipeline. Cuando el pipeline es complejo, forzado o tiene efectos secundarios, un bucle tradicional es más claro.

La pregunta correcta antes de usar un stream: **¿hace este código más fácil de leer o más difícil?**

---

## Cuándo usar streams vs. bucles

| Situación | Usar |
|---|---|
| Filtrar, transformar y recolectar | Stream — es su caso ideal |
| Calcular un agregado (suma, máximo, conteo) | Stream con operación terminal |
| Encontrar el primer elemento que cumple condición | Stream con `findFirst()` |
| Múltiples efectos secundarios por elemento | Bucle `for-each` |
| Lógica con `break` o `continue` | Bucle — no hay equivalente directo en streams |
| Modificar elementos durante la iteración | Bucle — los streams no deben mutar su fuente |
| Pipeline de un solo paso sin transformación | Bucle — un stream de una línea no aporta legibilidad |

---

### Incorrecto — stream con efecto secundario en `forEach`

```java
// ❌ forEach con lógica de negocio — difícil de razonar y testear
orders.stream()
    .forEach(order -> {
        order.setStatus("PROCESSED");
        repository.save(order);
        emailService.send(order.getCustomer(), "Tu orden fue procesada");
    });
```

### Correcto — forEach para efectos simples; bucle para lógica compleja

```java
// ✅ Si el forEach es un solo paso simple
orders.forEach(this::notifyCustomer);

// ✅ Bucle cuando hay múltiples efectos secundarios
for (Order order : orders) {
    order.markAsProcessed();
    repository.save(order);
    emailService.sendConfirmation(order);
}
```

---

## Extraer lambdas largas a métodos con referencia

Una lambda de más de dos líneas en el medio de un pipeline oculta la intención del flujo. Extraerla a un método privado con nombre descriptivo devuelve la claridad.

### Incorrecto — lambda larga que interrumpe el pipeline

```java
List<String> result = orders.stream()
    .filter(order -> {
        if (order.getStatus() == null) return false;
        if (order.getTotal() <= 0) return false;
        return order.getCustomer() != null && order.getCustomer().isActive();
    })
    .map(order -> order.getCustomer().getEmail().toLowerCase().trim())
    .collect(Collectors.toList());
```

### Correcto — lambdas cortas o referencias a métodos con nombre

```java
List<String> activeCustomerEmails = orders.stream()
    .filter(this::isEligibleForProcessing)
    .map(this::extractNormalizedEmail)
    .collect(Collectors.toList());

/**
 * Verifica que una orden esté lista para ser procesada.
 */
private boolean isEligibleForProcessing(Order order) {
    return order.getStatus() != null
        && order.getTotal() > 0
        && order.getCustomer() != null
        && order.getCustomer().isActive();
}

/**
 * Extrae el email del cliente de una orden, normalizado a minúsculas.
 */
private String extractNormalizedEmail(Order order) {
    return order.getCustomer().getEmail().toLowerCase().trim();
}
```

---

## Operaciones terminales correctas

### Incorrecto — `collect(Collectors.toList())` cuando hay alternativa más clara

```java
// Verbose — Java 16+
List<String> names = users.stream()
    .map(User::getName)
    .collect(Collectors.toList());
```

### Correcto — `.toList()` en Java 16+

```java
// ✅ Más conciso e inmutable
List<String> names = users.stream()
    .map(User::getName)
    .toList();
```

---

### Incorrecto — `collect` para un booleano de existencia

```java
// ❌ Crea una lista solo para preguntar si está vacía
boolean hasActiveUsers = users.stream()
    .filter(User::isActive)
    .collect(Collectors.toList())
    .isEmpty() == false;
```

### Correcto — operación terminal especializada

```java
// ✅
boolean hasActiveUsers = users.stream().anyMatch(User::isActive);
```

---

### Tabla de operaciones terminales por intención

| Intención | Operación correcta |
|---|---|
| ¿Existe alguno que cumpla? | `anyMatch(predicate)` |
| ¿Todos cumplen? | `allMatch(predicate)` |
| ¿Ninguno cumple? | `noneMatch(predicate)` |
| Primer elemento que cumple | `filter(...).findFirst()` → `Optional` |
| Contar cuántos cumplen | `filter(...).count()` |
| Sumar un campo numérico | `mapToDouble(...).sum()` |
| Promedio de un campo numérico | `mapToInt(...).average()` → `OptionalDouble` |
| Máximo o mínimo | `max(comparator)` / `min(comparator)` → `Optional` |
| Agrupar por un campo | `collect(Collectors.groupingBy(...))` |

---

## `Optional` en streams — no usar `get()` directo

`findFirst()` y `max()` retornan `Optional`. Llamar `.get()` sin verificar es tan peligroso como acceder a un nulo sin verificar.

### Incorrecto

```java
// ❌ NoSuchElementException si el stream está vacío
User topUser = users.stream()
    .max(Comparator.comparing(User::getScore))
    .get();
```

### Correcto

```java
// ✅ Con valor por defecto
User topUser = users.stream()
    .max(Comparator.comparing(User::getScore))
    .orElseThrow(() -> new IllegalStateException("No hay usuarios en el sistema"));

// ✅ O si la ausencia es un caso válido
Optional<User> topUser = users.stream()
    .max(Comparator.comparing(User::getScore));

topUser.ifPresent(user -> dashboard.highlight(user));
```

---

## Streams paralelos: no por defecto

`parallelStream()` no es siempre más rápido. El overhead de dividir y reunir el trabajo supera el beneficio para colecciones pequeñas o medianas. Solo tiene sentido para operaciones CPU-intensivas sobre colecciones grandes (miles de elementos).

```java
// ❌ parallelStream() por defecto en lógica de negocio común
List<String> emails = users.parallelStream()
    .map(User::getEmail)
    .toList();

// ✅ stream() secuencial para la mayoría de casos
List<String> emails = users.stream()
    .map(User::getEmail)
    .toList();

// ✅ parallelStream() solo cuando hay evidencia de que mejora el rendimiento
// y la operación no tiene efectos secundarios ni dependencias de orden
```

---

## Señales de violación

| Señal | Descripción |
|---|---|
| Lambda de más de 2 líneas en el pipeline | Extraer a método privado con nombre |
| `forEach` con múltiples efectos secundarios | Usar bucle `for-each` |
| `.collect(...).isEmpty()` para verificar existencia | Usar `anyMatch` o `noneMatch` |
| `.collect(Collectors.toList())` en Java 16+ | Usar `.toList()` |
| `findFirst().get()` sin manejo de ausencia | Usar `orElse`, `orElseGet` o `orElseThrow` |
| `parallelStream()` sin medición de rendimiento | Usar `stream()` por defecto |
| Stream de un solo `map` sin filtro ni agregación | Evaluar si un bucle es más claro |

---

---
title: java-strings
impact: HIGH
tags: strings, stringbuilder, rendimiento, enum, stringly-typed, concatenacion, texto
---

## Los `String` son inmutables — cada concatenación crea un objeto nuevo

En Java, `String` es inmutable por diseño. Cada operación que "modifica" un `String` crea un nuevo objeto en el heap. Esto tiene implicaciones de rendimiento cuando la concatenación ocurre dentro de un bucle.

---

## `StringBuilder` en bucles — de O(n²) a O(n)

El operador `+` entre `String` es azúcar sintáctico que el compilador traduce a `StringBuilder` en expresiones simples de una línea. Pero dentro de un bucle, el compilador crea un `StringBuilder` **nuevo en cada iteración**, lo que degrada el rendimiento de forma cuadrática.

### Por qué `+` en bucle es O(n²)

Supongamos que concatenamos `n` strings de longitud `k` con `+` en un bucle. En cada iteración, Java:
1. Crea un nuevo `StringBuilder`
2. Copia el string acumulado (que crece en cada paso)
3. Agrega el nuevo fragmento
4. Convierte a `String`

En la iteración `i`, copia `i × k` caracteres. El total de copias es `k × (1 + 2 + ... + n) = k × n(n+1)/2` → **O(n²)**.

### Incorrecto — concatenación con `+` dentro del bucle

```java
/**
 * Construye un reporte de ventas concatenando cada línea.
 * ❌ Crea un String nuevo en cada iteración — O(n²) en tiempo y memoria.
 */
public String buildSalesReport(List<Sale> sales) {
    String report = "";
    for (Sale sale : sales) {
        report += sale.getDate() + " - " + sale.getProduct() + ": $" + sale.getAmount() + "\n";
    }
    return report;
}
```

Con 1 000 ventas, este método crea y descarta ~1 000 objetos `String` intermedios. Con 10 000, la diferencia de tiempo es perceptible.

### Correcto — `StringBuilder` reutilizado en todo el bucle

```java
/**
 * Construye un reporte de ventas acumulando cada línea en un StringBuilder.
 * ✅ Un solo objeto de buffer — O(n) en tiempo y memoria.
 *
 * @param sales lista de ventas a reportar
 * @return texto del reporte
 */
public String buildSalesReport(List<Sale> sales) {
    StringBuilder report = new StringBuilder(sales.size() * 60); // capacidad inicial estimada
    for (Sale sale : sales) {
        report.append(sale.getDate())
              .append(" - ")
              .append(sale.getProduct())
              .append(": $")
              .append(sale.getAmount())
              .append('\n');   // char literal, no String — evita un objeto extra
    }
    return report.toString();
}
```

> Inicializar `StringBuilder` con una capacidad estimada (`new StringBuilder(n * avgLineLength)`) evita las expansiones internas del buffer cuando el contenido crece más de lo esperado.

### Cuándo `+` sí es correcto

```java
// ✅ Una sola expresión — el compilador optimiza esto a StringBuilder automáticamente
String message = "Hola, " + user.getName() + ". Tu saldo es: " + account.getBalance();

// ✅ En mensajes de log o excepción — una línea, no un bucle
throw new OrderNotFoundException("Orden no encontrada con id: " + orderId);

// ✅ En Javadoc y strings de configuración estáticos — se evalúan en tiempo de compilación
private static final String PREFIX = "ORDER_" + "2024_";
```

### Alternativa moderna: `String.join` y `Collectors.joining`

```java
// ✅ Para unir una colección de strings con separador
List<String> names = List.of("Ana", "Luis", "Mía");
String result = String.join(", ", names);   // "Ana, Luis, Mía"

// ✅ Con streams — más expresivo cuando hay transformación previa
String emails = users.stream()
    .map(User::getEmail)
    .collect(Collectors.joining(", "));

// ✅ Con prefijo y sufijo
String json = users.stream()
    .map(User::getName)
    .collect(Collectors.joining(", ", "[", "]"));  // "[Ana, Luis, Mía]"
```

---

## Evitar "Stringly Typed Code" — usar `enum` para estados y tipos

*Stringly Typed* es el antipatrón de representar estados, roles, tipos o categorías de dominio con `String`. Los strings no tienen restricción de valores: aceptan cualquier texto, incluyendo errores tipográficos, valores inválidos y `null`.

### Incorrecto — estado como `String`

```java
public class Order {

    private String status;   // ❌ ¿Qué valores son válidos? "active"? "ACTIVE"? "Active"?

    public void updateStatus(String newStatus) {
        this.status = newStatus;    // Acepta "CANCELADO", "cancelado", "cancelled", "typo"
    }

    public boolean isShipped() {
        return status.equals("SHIPPED");   // Una errata aquí nunca lanza excepción en compilación
    }
}

// En el código cliente — ¿cuál es correcto?
order.updateStatus("shipped");
order.updateStatus("SHIPPED");
order.updateStatus("Shipped");
```

### Correcto — `enum` para un conjunto finito y conocido de valores

```java
/**
 * Estados posibles de una orden a lo largo de su ciclo de vida.
 */
public enum OrderStatus {

    PENDING,
    CONFIRMED,
    SHIPPED,
    DELIVERED,
    CANCELLED;

    /**
     * Indica si la orden puede cancelarse en este estado.
     *
     * @return {@code true} si la orden es cancelable
     */
    public boolean isCancellable() {
        return this == PENDING || this == CONFIRMED;
    }
}

public class Order {

    private OrderStatus status = OrderStatus.PENDING;

    /**
     * Actualiza el estado de la orden.
     *
     * @param newStatus nuevo estado; no puede ser nulo
     */
    public void updateStatus(OrderStatus newStatus) {
        Objects.requireNonNull(newStatus, "El estado no puede ser nulo");
        this.status = newStatus;
    }

    /**
     * Indica si la orden ha sido enviada.
     */
    public boolean isShipped() {
        return status == OrderStatus.SHIPPED;   // == es correcto para enums
    }
}

// El compilador garantiza que solo valores válidos llegan aquí
order.updateStatus(OrderStatus.SHIPPED);
// order.updateStatus("shipped"); ← error de compilación
```

### Beneficios adicionales de `enum`

```java
// ✅ switch exhaustivo — el compilador avisa si falta un caso (Java 14+ con switch expression)
double discount = switch (customer.getTier()) {
    case REGULAR  -> 0.05;
    case PREMIUM  -> 0.15;
    case VIP      -> 0.30;
};

// ✅ Iteración sobre todos los valores posibles
for (OrderStatus status : OrderStatus.values()) {
    System.out.println(status.name());
}

// ✅ Serialización segura desde String (por ejemplo, desde JSON o BD)
OrderStatus status = OrderStatus.valueOf("SHIPPED");   // lanza IllegalArgumentException si no existe
```

---

## `String.format` vs. text blocks vs. concatenación

```java
// ❌ Concatenación — difícil de leer con muchos valores
String message = "Orden " + orderId + " del cliente " + customerName + " por $" + total;

// ✅ String.format — más legible para templates simples
String message = String.format("Orden %d del cliente %s por $%.2f", orderId, customerName, total);

// ✅ Text block (Java 15+) — para strings multilínea como JSON, SQL o HTML
String query = """
    SELECT id, name, email
    FROM users
    WHERE status = 'ACTIVE'
      AND created_at > ?
    ORDER BY created_at DESC
    """;

// ✅ formatted() — text block con interpolación (Java 15+)
String body = """
    Hola %s,
    Tu orden %d ha sido confirmada por un total de $%.2f.
    """.formatted(customerName, orderId, total);
```

---

## Comparación de Strings — `equalsIgnoreCase` y `isBlank`

```java
// ✅ Comparar sin importar mayúsculas (ej: valores de headers HTTP)
if (contentType.equalsIgnoreCase("application/json")) { ... }

// ✅ Verificar si un string está vacío o solo tiene espacios (Java 11+)
if (name == null || name.isBlank()) {
    throw new IllegalArgumentException("El nombre no puede estar vacío");
}

// ❌ isEmpty() no detecta strings con solo espacios
if (name.isEmpty()) { ... }   // "   ".isEmpty() es false — name.isBlank() es lo correcto

// ✅ strip() en lugar de trim() para Unicode (Java 11+)
String cleaned = input.strip();     // ✅ reconoce espacios Unicode
String old      = input.trim();     // ⚠️ solo reconoce ASCII whitespace
```

---

## Señales de violación

| Señal | Descripción |
|---|---|
| `String result = ""` seguido de `result +=` dentro de un `for` | Usar `StringBuilder` |
| Campo o parámetro `String` para estado, rol o categoría | Definir un `enum` con los valores válidos |
| `status.equals("ACTIVE")` con literal en el código | El literal debería ser un valor del `enum` |
| `string.isEmpty()` para validar que no esté en blanco | Usar `string.isBlank()` (Java 11+) |
| `string.trim()` para limpiar texto de usuario | Usar `string.strip()` (Java 11+) |
| SQL, JSON o HTML construido con concatenación multilínea | Usar text blocks (Java 15+) |

---

---
title: java-ternary-operator
impact: MEDIUM
tags: ternario, expresiones, legibilidad, reducción-de-código, inline, java
---

## El operador ternario reduce código cuando expresa una decisión simple en una línea

El operador ternario (`condition ? valueIfTrue : valueIfFalse`) es la forma más compacta de asignar un valor basado en una condición booleana. Su ventaja está en la densidad expresiva: elimina un bloque `if-else` de cuatro líneas cuando el único propósito de ese bloque es asignar o retornar un valor.

La pregunta correcta antes de usar un ternario: **¿expresa una decisión simple, o encadena lógica que merece su propio nombre?**

---

## Cuándo usar ternario vs. if-else

| Situación | Usar |
|---|---|
| Asignar uno de dos valores según una condición | Ternario — es su caso ideal |
| Retornar directamente uno de dos valores | Ternario en el `return` |
| Inicializar una variable con un valor condicional | Ternario en la declaración |
| Pasar un valor condicional como argumento | Ternario inline en la llamada |
| Lógica de múltiples ramas (`else if` encadenado) | `if-else` o tabla de decisión |
| Cuerpo de rama con más de una expresión | `if-else` — el ternario solo retorna un valor |
| Efectos secundarios (llamadas a métodos `void`) | `if-else` — el ternario no es para efectos |
| Condición o ramas difíciles de leer en una línea | `if-else` y extraer a método con nombre |

---

### Incorrect — if-else block for a simple assignment

```java
/**
 * Returns the label for a connection state.
 *
 * @param isConnected {@code true} if the connection is active
 * @return state label
 */
public String getStateLabel(boolean isConnected) {
    String label;
    if (isConnected) {
        label = "Online";
    } else {
        label = "Offline";
    }
    return label;
}
```

Four lines to make a binary decision that fits in a single expression. The variable `label` exists only to be assigned and immediately returned.

---

### Correct — ternary in the return eliminates the intermediate variable

```java
/**
 * Returns the label for a connection state.
 *
 * @param isConnected {@code true} if the connection is active
 * @return state label
 */
public String getStateLabel(boolean isConnected) {
    return isConnected ? "Online" : "Offline";
}
```

---

### Incorrect — if-else to initialize a variable

```java
/**
 * Calculates the render scale based on whether high-DPI mode is active.
 *
 * @param width       base width in pixels
 * @param isHighDpi   {@code true} if high-DPI mode is enabled
 * @return scaled width
 */
public int getScaledWidth(int width, boolean isHighDpi) {
    double scaleFactor;
    if (isHighDpi) {
        scaleFactor = 2.0;
    } else {
        scaleFactor = 1.0;
    }
    return (int) (width * scaleFactor);
}
```

The variable `scaleFactor` is declared, filled inside the block, and used exactly once. The `if-else` only serves to pick between two constants.

---

### Correct — ternary in the initialization

```java
/**
 * Calculates the render scale based on whether high-DPI mode is active.
 *
 * @param width       base width in pixels
 * @param isHighDpi   {@code true} if high-DPI mode is enabled
 * @return scaled width
 */
public int getScaledWidth(int width, boolean isHighDpi) {
    double scaleFactor = isHighDpi ? 2.0 : 1.0;
    return (int) (width * scaleFactor);
}
```

Declaration and initialization happen on the same line. The reader sees the value immediately next to the variable name.

---

### Incorrect — if-else to embed a conditional value inside a String

```java
/**
 * Builds a status message for a file processing result.
 *
 * @param totalFiles     total number of files expected
 * @param processedFiles number of files successfully processed
 * @return status message
 */
public String buildStatusMessage(int totalFiles, int processedFiles) {
    String status;
    if (processedFiles == totalFiles) {
        status = "COMPLETE";
    } else {
        status = "PARTIAL";
    }
    return "Processing [" + status + "] — " + processedFiles + "/" + totalFiles + " files";
}
```

---

### Correct — ternary inline as an argument inside the String

```java
/**
 * Builds a status message for a file processing result.
 *
 * @param totalFiles     total number of files expected
 * @param processedFiles number of files successfully processed
 * @return status message
 */
public String buildStatusMessage(int totalFiles, int processedFiles) {
    return "Processing [" + (processedFiles == totalFiles ? "COMPLETE" : "PARTIAL")
            + "] — " + processedFiles + "/" + totalFiles + " files";
}
```

The inline ternary eliminates the `status` variable that only existed to be concatenated.

---

### Ternary with Optional to avoid verbose null checks

Combined with `Optional`, the ternary eliminates repetitive null-check patterns:

```java
// ❌ Verbose — null check in a separate block
public String getDisplayName(Player player) {
    String name;
    if (player.getNickname() != null) {
        name = player.getNickname();
    } else {
        name = player.getUsername();
    }
    return name;
}

// ✅ Ternary — clear inline decision
public String getDisplayName(Player player) {
    return player.getNickname() != null ? player.getNickname() : player.getUsername();
}

// ✅ Alternative with Optional when the value comes from a nullable source
public String getDisplayName(Player player) {
    return Optional.ofNullable(player.getNickname())
                   .orElse(player.getUsername());
}
```

> **Rule**: use `Optional.orElse()` when the value is part of an existing Optional chain; use a ternary when you only need to choose between two expressions in a local context.

---

### Incorrect — nested ternaries that hide the logic

```java
// ❌ Three branches in nested ternaries — unreadable
public String classifyScore(int score) {
    return score >= 90 ? "Excellent" : score >= 70 ? "Pass" : score >= 50 ? "Marginal" : "Fail";
}
```

When there are more than two branches, nested ternaries break the reading flow. The second and third conditions are not visible left-to-right without extra cognitive effort.

---

### Correct — early return with guard clauses for multiple branches

```java
/**
 * Classifies a numeric score into a performance tier.
 *
 * @param score value between 0 and 100
 * @return performance tier label
 */
public String classifyScore(int score) {
    if (score >= 90) return "Excellent";
    if (score >= 70) return "Pass";
    if (score >= 50) return "Marginal";
    return "Fail";
}
```

Each condition reads independently. The reader does not need to track nested parentheses.

---

### Summary

| Pattern | Prefer |
|---|---|
| `if (c) x = a; else x = b;` | `x = c ? a : b;` |
| `if (c) return a; else return b;` | `return c ? a : b;` |
| Temporary variable used once inside a String | Inline ternary as argument |
| Null check followed by fallback assignment | Ternary or `Optional.orElse()` |
| More than two branches in the ternary | `if` with early return |
| Ternary branch calls a `void` method | `if-else` — ternary returns values, it does not execute actions |

---

---
title: java-visibility
impact: HIGH
tags: visibilidad, encapsulamiento, public, private, package-private, acceso, modularidad
---

## Privado por defecto — exponer solo lo que debe ser visible

La visibilidad en Java no es solo un detalle de estilo: es la primera línea de defensa del encapsulamiento. Cuanto menor sea la visibilidad de un elemento, menor es la superficie de acoplamiento del sistema. Lo que no se expone, no puede romperse desde afuera.

La regla práctica: **empezar siempre con la visibilidad más restrictiva posible y ampliar solo cuando hay una razón concreta.**

```
private → (package-private) → protected → public
   ↑ más restrictivo                  más permisivo ↑
```

---

## Los cuatro modificadores y cuándo usar cada uno

| Modificador | Visible desde | Usar cuando |
|---|---|---|
| `private` | Solo la propia clase | Por defecto para todo — campos, métodos auxiliares |
| *(ninguno)* — package-private | Clases del mismo paquete | Colaboradores internos de un módulo o paquete |
| `protected` | Subclases y mismo paquete | Solo en jerarquías de herencia con extensión real |
| `public` | Cualquier clase | API pública del sistema, contratos de interfaz |

---

## Campos — siempre `private`

Ningún campo de instancia o clase debe ser `public` o `protected` en una clase con lógica de negocio. Los campos son detalles de implementación: exponerlos elimina la capacidad de cambiar la representación interna sin romper el código externo.

### Incorrecto — campos públicos

```java
public class BankAccount {

    public double balance;    // ❌ Cualquiera puede hacer account.balance = -99999
    public String owner;      // ❌ Cualquiera puede reasignar el titular

    public void deposit(double amount) {
        balance += amount;
    }
}

// Desde afuera — el encapsulamiento no existe
account.balance = -500.0;   // válido en compilación, catastrófico en negocio
```

### Correcto — campos `private`, acceso controlado

```java
public class BankAccount {

    private final String owner;
    private double balance;

    public BankAccount(String owner, double initialBalance) {
        Objects.requireNonNull(owner, "El titular no puede ser nulo");
        if (initialBalance < 0) throw new IllegalArgumentException("El saldo inicial no puede ser negativo");
        this.owner   = owner;
        this.balance = initialBalance;
    }

    /**
     * Deposita un monto en la cuenta.
     *
     * @param amount monto a depositar; debe ser positivo
     */
    public void deposit(double amount) {
        if (amount <= 0) throw new IllegalArgumentException("El monto debe ser positivo");
        this.balance += amount;
    }

    /**
     * Retorna el saldo disponible.
     */
    public double getBalance() { return balance; }

    /**
     * Retorna el nombre del titular.
     */
    public String getOwner() { return owner; }
}
```

---

## Métodos — `private` por defecto, `public` solo para la API

Un método que no necesita ser llamado desde fuera de la clase es un detalle de implementación. Hacerlo `public` lo convierte en un contrato que otros pueden depender: cambiarlo en el futuro tiene un costo mayor.

### Incorrecto — métodos auxiliares públicos sin razón

```java
public class InvoiceService {

    public double calculateSubtotal(List<InvoiceItem> items) { ... }   // ❌ detalle interno
    public double applyTaxRate(double subtotal, double rate) { ... }    // ❌ detalle interno
    public String formatCurrency(double amount) { ... }                 // ❌ detalle interno

    public Invoice generate(List<InvoiceItem> items) {
        double subtotal = calculateSubtotal(items);
        double total    = applyTaxRate(subtotal, TAX_RATE);
        return new Invoice(items, total, formatCurrency(total));
    }
}
```

Cualquier llamador externo puede invocar `calculateSubtotal` directamente, creando dependencias en detalles que pueden cambiar.

### Correcto — solo la API pública es `public`

```java
public class InvoiceService {

    private static final double TAX_RATE = 0.16;

    /**
     * Genera una factura a partir de los ítems proporcionados.
     *
     * @param items ítems de la factura
     * @return factura generada con totales calculados
     */
    public Invoice generate(List<InvoiceItem> items) {
        double subtotal = calculateSubtotal(items);
        double total    = applyTaxRate(subtotal);
        return new Invoice(items, total, formatCurrency(total));
    }

    private double calculateSubtotal(List<InvoiceItem> items) {
        return items.stream().mapToDouble(InvoiceItem::getPrice).sum();
    }

    private double applyTaxRate(double subtotal) {
        return subtotal * (1 + TAX_RATE);
    }

    private String formatCurrency(double amount) {
        return String.format("$%.2f", amount);
    }
}
```

---

## Package-private — visibilidad de módulo sin `public`

Cuando dos clases del mismo paquete necesitan colaborar directamente pero esa colaboración no debe ser visible desde fuera del paquete, la visibilidad package-private (sin modificador) es la herramienta correcta.

```java
// En el paquete com.example.payment

// ✅ Visible solo dentro del paquete payment — no forma parte de la API pública
class PaymentValidator {

    boolean isValidCard(String cardNumber) {
        return cardNumber != null && cardNumber.length() == 16;
    }
}

// ✅ Clase pública que usa el validador interno
public class PaymentService {

    private final PaymentValidator validator = new PaymentValidator();

    public void processPayment(String cardNumber, double amount) {
        if (!validator.isValidCard(cardNumber)) {
            throw new InvalidCardException(cardNumber);
        }
        // procesar pago...
    }
}
```

`PaymentValidator` no es parte de la API del paquete `payment`. Nadie fuera del paquete puede instanciarla ni llamarla directamente. Si cambia su implementación, solo afecta a las clases dentro del mismo paquete.

---

## `protected` — solo en jerarquías de herencia reales

`protected` da acceso a subclases y al mismo paquete. Es apropiado cuando una clase abstracta define comportamiento que sus subclases necesitan extender o usar. No es un atajo para "casi público".

```java
// ✅ protected en una clase abstracta con método gancho (template method)
public abstract class ReportGenerator {

    /**
     * Genera el reporte completo.
     */
    public final String generate() {
        String header = buildHeader();
        String body   = buildBody();     // implementado por subclases
        String footer = buildFooter();
        return header + "\n" + body + "\n" + footer;
    }

    /**
     * Construye el cuerpo del reporte. Las subclases definen el contenido específico.
     *
     * @return cuerpo del reporte formateado
     */
    protected abstract String buildBody();

    private String buildHeader() { return "=== REPORTE ==="; }
    private String buildFooter() { return "=== FIN ==="; }
}
```

### No usar `protected` como "private que otros pueden ver"

```java
// ❌ protected para un campo que no necesita ser heredado — usar private
public class BaseEntity {
    protected Long id;        // Cualquier subclase puede leer y modificar id directamente
    protected Instant createdAt;
}

// ✅ private con getter si las subclases solo necesitan leer
public abstract class BaseEntity {
    private Long id;
    private Instant createdAt;

    public Long getId() { return id; }
    public Instant getCreatedAt() { return createdAt; }
}
```

---

## Clases — no todo necesita ser `public`

Una clase auxiliar, un DTO interno o un builder que solo usa una clase específica no necesita ser `public`. Las clases package-private son invisibles fuera del paquete.

```java
// ✅ Clase package-private — detalle de implementación del paquete
class OrderMapper {

    Order fromRequest(OrderRequest request) {
        return Order.builder()
            .total(request.getTotal())
            .customerId(request.getCustomerId())
            .build();
    }
}

// ✅ Clase interna estática — aún más restringida
public class OrderService {

    // Solo OrderService conoce este validador
    private static class OrderValidator {

        private boolean isValid(Order order) {
            return order.getTotal() > 0 && order.getCustomerId() > 0;
        }
    }
}
```

---

## Señales de violación

| Señal | Descripción |
|---|---|
| Campo de instancia `public` | Siempre `private` — exponer con getter si es necesario |
| Método auxiliar `public` que no es parte de la API | Cambiar a `private` |
| `protected` en un campo que las subclases solo leen | Usar `private` con getter |
| Clase utilitaria interna `public` innecesariamente | Evaluar visibilidad package-private |
| `public` como visibilidad por defecto en toda clase nueva | Empezar por `private` y ampliar con razón |
| Interfaz con métodos de implementación (no de contrato) expuestos | Mover a clase concreta como `private` |

---

---
title: solid-dip
impact: HIGH
tags: solid, dip, inyeccion-dependencias, abstracciones, acoplamiento
---

## Depender de abstracciones, no de implementaciones concretas

Las clases de alto nivel —las que contienen la lógica de negocio— no deben conocer ni instanciar directamente las clases de bajo nivel —las que hacen el trabajo técnico como persistencia, envío de emails o llamadas a APIs externas—. Ambas deben depender de una abstracción (interfaz) que las desacopla.

Cuando una clase construye sus propias dependencias con `new`, está acoplada a una implementación específica. Cambiar esa implementación obliga a modificar la clase de negocio, que no debería importarle cómo se hace el trabajo técnico.

---

### Incorrecto — la clase de negocio instancia su dependencia

```java
public class OrderService {

    // ❌ Acoplado a la implementación concreta: si cambia la BD, cambia OrderService
    private final MySqlOrderRepository repository = new MySqlOrderRepository();

    /**
     * Guarda una orden en el sistema.
     *
     * @param order la orden a persistir
     */
    public void placeOrder(Order order) {
        repository.save(order);
    }
}
```

`OrderService` sabe que existe `MySqlOrderRepository`. Si mañana se migra a PostgreSQL o se necesita un repositorio en memoria para tests, hay que modificar `OrderService`.

---

### Correcto — depender de la abstracción

```java
/**
 * Contrato de persistencia para órdenes.
 */
public interface OrderRepository {

    /**
     * Persiste una orden en el almacenamiento configurado.
     *
     * @param order orden a guardar
     */
    void save(Order order);

    /**
     * Busca una orden por su identificador.
     *
     * @param id identificador de la orden
     * @return la orden encontrada, o vacío si no existe
     */
    Optional<Order> findById(int id);
}

/**
 * Implementación de persistencia con base de datos relacional.
 */
public class SqlOrderRepository implements OrderRepository {

    @Override
    public void save(Order order) {
        System.out.println("Guardando en BD: " + order);
    }

    @Override
    public Optional<Order> findById(int id) {
        return Optional.empty();
    }
}

/**
 * Gestiona el ciclo de vida de las órdenes de compra.
 */
public class OrderService {

    private final OrderRepository repository;

    /**
     * Construye el servicio con el repositorio a utilizar.
     *
     * @param repository implementación de persistencia de órdenes
     */
    public OrderService(OrderRepository repository) {
        this.repository = repository;
    }

    /**
     * Registra una nueva orden en el sistema.
     *
     * @param order orden a registrar
     */
    public void placeOrder(Order order) {
        repository.save(order);
    }
}
```

`OrderService` solo conoce `OrderRepository`. La implementación concreta se inyecta desde afuera. Cambiar de `SqlOrderRepository` a cualquier otra implementación no toca `OrderService`.

---

### DIP en tests — la abstracción habilita el mock

El beneficio más tangible de DIP en el día a día es la capacidad de reemplazar implementaciones reales por mocks en los tests sin modificar nada en la clase bajo prueba:

```java
// ✅ En tests: se inyecta un repositorio en memoria, no la BD real
public class InMemoryOrderRepository implements OrderRepository {

    private final List<Order> store = new ArrayList<>();

    @Override
    public void save(Order order) {
        store.add(order);
    }

    @Override
    public Optional<Order> findById(int id) {
        return store.stream()
                .filter(o -> o.getId() == id)
                .findFirst();
    }
}

// El servicio se prueba con la implementación en memoria, sin BD
OrderRepository repository = new InMemoryOrderRepository();
OrderService service = new OrderService(repository);
service.placeOrder(new Order(1, "Laptop"));
```

---

### DIP en múltiples capas

DIP aplica en cada frontera entre capas. No solo entre servicio y repositorio:

```java
/**
 * Contrato para el envío de notificaciones.
 */
public interface NotificationSender {

    /**
     * Envía una notificación al destinatario indicado.
     *
     * @param recipient destinatario
     * @param message   contenido del mensaje
     */
    void send(String recipient, String message);
}

// Implementación real
public class EmailNotificationSender implements NotificationSender {
    @Override
    public void send(String recipient, String message) {
        System.out.println("Email a " + recipient + ": " + message);
    }
}

// Implementación alternativa sin cambiar el servicio
public class SmsNotificationSender implements NotificationSender {
    @Override
    public void send(String recipient, String message) {
        System.out.println("SMS a " + recipient + ": " + message);
    }
}

/**
 * Procesa el registro de nuevos usuarios.
 */
public class UserRegistrationService {

    private final UserRepository userRepository;
    private final NotificationSender notificationSender;

    /**
     * Construye el servicio con sus dependencias.
     *
     * @param userRepository      repositorio de usuarios
     * @param notificationSender  canal de notificación a usar
     */
    public UserRegistrationService(UserRepository userRepository,
                                   NotificationSender notificationSender) {
        this.userRepository      = userRepository;
        this.notificationSender  = notificationSender;
    }

    /**
     * Registra un usuario y le envía una notificación de bienvenida.
     *
     * @param user usuario a registrar
     */
    public void register(User user) {
        userRepository.save(user);
        notificationSender.send(user.getEmail(), "Bienvenido al sistema");
    }
}
```

---

### Señales de violación

| Señal | Descripción |
|---|---|
| `new ConcreteClass()` dentro de una clase de negocio | La clase construye su propia dependencia |
| `import` de una clase concreta de infraestructura en una clase de dominio | Acoplamiento directo entre capas |
| Imposible escribir un test sin levantar una BD o un servidor | Las dependencias no son sustituibles |
| Cambiar la tecnología de persistencia requiere editar servicios | La lógica de negocio conoce los detalles técnicos |

---

---
title: solid-isp
impact: HIGH
tags: solid, isp, interfaces, segregacion, contratos
---

## Ninguna clase debe depender de métodos que no usa

Una interfaz debe describir un contrato cohesivo y mínimo. Cuando una interfaz agrupa operaciones de dominios distintos, obliga a cada implementador a conocer y declarar comportamiento que no le corresponde, aunque sea solo para dejarlo vacío o lanzar una excepción.

La señal más clara de violación ISP es una implementación con métodos que lanzan `UnsupportedOperationException` o que tienen cuerpo vacío `{}` porque "no aplican" para esa clase.

---

### Incorrecto — interfaz que agrupa responsabilidades distintas

```java
public interface Animal {

    /**
     * Emite el sonido del animal.
     */
    void makeSound();

    /**
     * Hace volar al animal.
     */
    void fly();

    /**
     * Hace nadar al animal.
     */
    void swim();

    /**
     * Hace correr al animal.
     */
    void run();
}

public class Dog implements Animal {

    @Override
    public void makeSound() {
        System.out.println("Guau");
    }

    @Override
    public void fly() {
        // ❌ Los perros no vuelan — implementación forzada
    }

    @Override
    public void swim() {
        System.out.println("Nadando");
    }

    @Override
    public void run() {
        System.out.println("Corriendo");
    }
}

public class Eagle implements Animal {

    @Override
    public void makeSound() {
        System.out.println("Chillido");
    }

    @Override
    public void fly() {
        System.out.println("Volando");
    }

    @Override
    public void swim() {
        // ❌ Las águilas no nadan — implementación forzada
    }

    @Override
    public void run() {
        // ❌ Las águilas no corren — implementación forzada
    }
}
```

Cada implementador carga con métodos que no son suyos.

---

### Correcto — interfaces pequeñas y específicas

> **Nota**: `java.lang.Runnable` ya existe en la JDK con un significado distinto (ejecución en hilos).
> Para evitar conflictos y confusión, usa nombres de dominio específicos como `Walkable` o `Landable`.

```java
/**
 * Contrato para animales que emiten sonido.
 */
public interface Soundable {

    /**
     * Emite el sonido característico del animal.
     */
    void makeSound();
}

/**
 * Contrato para animales capaces de volar.
 */
public interface Flyable {

    /**
     * Ejecuta el comportamiento de vuelo.
     */
    void fly();
}

/**
 * Contrato para animales capaces de nadar.
 */
public interface Swimmable {

    /**
     * Ejecuta el comportamiento de nado.
     */
    void swim();
}

/**
 * Contrato para animales capaces de caminar o correr en tierra.
 */
public interface Walkable {

    /**
     * Ejecuta el comportamiento de desplazamiento terrestre.
     */
    void walk();
}

/**
 * Perro: camina, nada y emite sonido. No vuela.
 */
public class Dog implements Soundable, Swimmable, Walkable {

    @Override
    public void makeSound() { System.out.println("Guau"); }

    @Override
    public void swim() { System.out.println("Nadando"); }

    @Override
    public void walk() { System.out.println("Corriendo"); }
}

/**
 * Águila: vuela y emite sonido. No corre ni nada.
 */
public class Eagle implements Soundable, Flyable {

    @Override
    public void makeSound() { System.out.println("Chillido"); }

    @Override
    public void fly() { System.out.println("Volando"); }
}

/**
 * Pato: vuela, nada, camina y emite sonido.
 */
public class Duck implements Soundable, Flyable, Swimmable, Walkable {

    @Override
    public void makeSound() { System.out.println("Cuac"); }

    @Override
    public void fly() { System.out.println("Volando bajo"); }

    @Override
    public void swim() { System.out.println("Nadando"); }

    @Override
    public void walk() { System.out.println("Caminando torpe"); }
}
```

Cada clase implementa exactamente los contratos que le corresponden. Ninguna carga con comportamiento ajeno.

---

### ISP en capas de servicio

El mismo principio aplica al diseñar servicios. Una interfaz de servicio que agrupa operaciones de dominios distintos fuerza a sus implementadores y a sus consumidores a depender de más de lo que necesitan.

```java
// ❌ Interfaz de servicio con responsabilidades mezcladas
public interface UserService {
    User findById(int id);
    void createUser(User user);
    void deleteUser(int id);
    void sendWelcomeEmail(int userId);      // ← dominio de notificaciones
    byte[] exportUsersToCsv();             // ← dominio de reportes
    void resetPassword(String email);      // ← dominio de autenticación
}

// ✅ Contratos separados por dominio
public interface UserQueryService {
    User findById(int id);
}

public interface UserManagementService {
    void createUser(User user);
    void deleteUser(int id);
}

public interface UserNotificationService {
    void sendWelcomeEmail(int userId);
    void resetPassword(String email);
}

public interface UserReportService {
    byte[] exportUsersToCsv();
}
```

Un controlador que solo consulta usuarios depende únicamente de `UserQueryService`. Un proceso batch que exporta datos depende solo de `UserReportService`. Ninguno arrastra dependencias que no usa.

---

### Cuidado con nombres que colisionan con la JDK

Al definir interfaces propias, verificar que el nombre no colisione con tipos de `java.lang`, `java.util` o `java.util.function`:

| Nombre a evitar | Tipo en la JDK | Alternativa de dominio |
|---|---|---|
| `Runnable` | `java.lang.Runnable` | `Executable`, `Walkable`, `Landable` |
| `Callable` | `java.util.concurrent.Callable` | `Invocable`, `Processable` |
| `Comparable` | `java.lang.Comparable` | Extender directamente `Comparable<T>` |
| `Iterable` | `java.lang.Iterable` | Extender directamente `Iterable<T>` |

---

### Señales de violación

| Señal | Descripción |
|---|---|
| Método con cuerpo `{}` vacío en una implementación | El contrato no aplica para esa clase |
| Método que lanza `UnsupportedOperationException` | La interfaz obliga a declararlo aunque no se use |
| Interfaz con más de 5-6 métodos de dominios distintos | Probable candidata a ser dividida |
| Consumidor que inyecta una interfaz y solo llama 1 de 8 métodos | Está dependiendo de más de lo que necesita |

---

---
title: solid-lsp
impact: HIGH
tags: solid, lsp, herencia, sustitucion, polimorfismo
---

## Una subclase debe poder reemplazar a su clase base sin sorpresas

Si una clase `B` extiende a `A`, cualquier código que trabaje con `A` debe seguir funcionando correctamente cuando recibe un `B` en su lugar, sin comportamientos inesperados, sin excepciones nuevas y sin resultados distintos a los prometidos por el contrato de `A`.

Violar LSP produce el peor tipo de bug: el programa compila, el IDE no advierte nada, pero el comportamiento en tiempo de ejecución es incorrecto solo en ciertos casos.

---

### Incorrecto — la subclase rompe el contrato de la clase base

El ejemplo clásico: un cuadrado es matemáticamente un rectángulo, pero modelarlo con herencia viola LSP.

```java
public class Rectangle {

    protected int width;
    protected int height;

    /**
     * Asigna el ancho del rectángulo.
     *
     * @param width ancho en píxeles
     */
    public void setWidth(int width) {
        this.width = width;
    }

    /**
     * Asigna el alto del rectángulo.
     *
     * @param height alto en píxeles
     */
    public void setHeight(int height) {
        this.height = height;
    }

    /**
     * Calcula el área del rectángulo.
     *
     * @return área en píxeles cuadrados
     */
    public int calculateArea() {
        return width * height;
    }
}

public class Square extends Rectangle {

    @Override
    public void setWidth(int width) {
        this.width  = width;
        this.height = width;
    }

    @Override
    public void setHeight(int height) {
        this.width  = height;
        this.height = height;
    }
}
```

```java
// Este método funciona perfectamente con Rectangle...
public void resizeWidth(Rectangle rectangle) {
    rectangle.setWidth(10);
    rectangle.setHeight(5);
    // Se espera área = 50
    System.out.println(rectangle.calculateArea()); // Rectangle: 50 ✅
                                                   // Square:    25 ❌ — LSP violado
}
```

`Square` sobreescribió el comportamiento de `setWidth` y `setHeight` de forma que rompe la expectativa establecida por `Rectangle`.

---

### Correcto — modelar por comportamiento, no por taxonomía

Cuando dos conceptos no comparten el mismo contrato de comportamiento, no deben estar en la misma jerarquía aunque compartan atributos.

```java
/**
 * Contrato para cualquier figura que pueda calcular su área.
 */
public interface Shape {

    /**
     * Calcula el área de la figura.
     *
     * @return área en unidades cuadradas
     */
    int calculateArea();
}

/**
 * Rectángulo con ancho y alto independientes.
 */
public class Rectangle implements Shape {

    private final int width;
    private final int height;

    /**
     * Construye un rectángulo con las dimensiones dadas.
     *
     * @param width  ancho
     * @param height alto
     */
    public Rectangle(int width, int height) {
        this.width  = width;
        this.height = height;
    }

    @Override
    public int calculateArea() {
        return width * height;
    }
}

/**
 * Cuadrado definido por un único lado.
 */
public class Square implements Shape {

    private final int side;

    /**
     * Construye un cuadrado con el lado dado.
     *
     * @param side longitud del lado
     */
    public Square(int side) {
        this.side = side;
    }

    @Override
    public int calculateArea() {
        return side * side;
    }
}
```

Ahora `resizeWidth` trabaja con `Shape` y cualquier implementación cumple el contrato sin sorpresas:

```java
public void printArea(Shape shape) {
    System.out.println("Área: " + shape.calculateArea());
}
```

---

### Señales de violación

| Señal | Descripción |
|---|---|
| Subclase lanza excepción en un método que la base no lanza | Rompe el contrato de comportamiento esperado |
| Subclase ignora o vacía un método heredado con `{}` | La herencia fue forzada; el comportamiento no aplica |
| Código que verifica `instanceof` antes de operar | El polimorfismo no está funcionando correctamente |
| Tests de la clase base que fallan con la subclase | Señal directa de violación LSP |

---

### Incorrecto — subclase que vacía métodos heredados

```java
public class Bird {

    /**
     * Hace volar al ave.
     */
    public void fly() {
        System.out.println("Volando...");
    }
}

public class Penguin extends Bird {

    @Override
    public void fly() {
        // ❌ Los pingüinos no vuelan — método vaciado
    }
}
```

```java
// Cualquier código que use Bird espera que fly() haga algo
public void makeFly(Bird bird) {
    bird.fly(); // Silencio cuando es Penguin — comportamiento roto
}
```

### Correcto — jerarquía que refleja el comportamiento real

```java
/**
 * Contrato base para todas las aves.
 */
public abstract class Bird {

    /**
     * Emite el sonido característico del ave.
     */
    public abstract void makeSound();
}

/**
 * Contrato adicional para aves que pueden volar.
 */
public interface Flyable {

    /**
     * Ejecuta el comportamiento de vuelo.
     */
    void fly();
}

/**
 * Ave que puede volar.
 */
public class Sparrow extends Bird implements Flyable {

    @Override
    public void makeSound() {
        System.out.println("Pío pío");
    }

    @Override
    public void fly() {
        System.out.println("Volando rápido");
    }
}

/**
 * Ave que no vuela — no implementa Flyable.
 */
public class Penguin extends Bird {

    @Override
    public void makeSound() {
        System.out.println("Graznido");
    }
}
```

La capacidad de volar es un contrato separado. `Penguin` no lo implementa porque no lo tiene, sin necesidad de vaciar ningún método.

---

---
title: solid-ocp
impact: HIGH
tags: solid, ocp, extensibilidad, polimorfismo, diseño
---

## Abierto para extensión, cerrado para modificación

Una clase debe poder incorporar nuevo comportamiento sin que su código existente cambie. Cuando agregar una funcionalidad obliga a modificar una clase que ya funciona, se está violando OCP y se pone en riesgo todo lo que dependía de ella.

La herramienta principal para cumplir OCP en Java es el **polimorfismo**: definir un contrato mediante una interfaz o clase abstracta y agregar comportamiento nuevo creando implementaciones nuevas, no editando las existentes.

---

### Incorrecto — agregar comportamiento modifica la clase existente

Cada vez que se incorpora un nuevo tipo de descuento, hay que abrir `DiscountCalculator` y añadir un bloque más al condicional.

```java
public class DiscountCalculator {

    /**
     * Calcula el descuento según el tipo de cliente.
     *
     * @param customerType tipo de cliente
     * @param price        precio base
     * @return precio con descuento aplicado
     */
    public double calculate(String customerType, double price) {
        if (customerType.equals("REGULAR")) return price * 0.95;
        if (customerType.equals("PREMIUM")) return price * 0.85;
        if (customerType.equals("VIP"))     return price * 0.70;
        return price;
    }
}
```

Agregar un tipo `EMPLOYEE` requiere editar este método. Cada edición es una oportunidad de romper los casos que ya funcionaban.

---

### Correcto — extensión sin modificación

Se define el contrato una vez. Cada nueva regla de negocio es una clase nueva, no una modificación.

```java
/**
 * Contrato para el cálculo de descuentos por tipo de cliente.
 */
public interface DiscountPolicy {

    /**
     * Aplica la política de descuento sobre el precio base.
     *
     * @param price precio original
     * @return precio con el descuento aplicado
     */
    double apply(double price);
}

/**
 * Descuento estándar para clientes regulares.
 */
public class RegularDiscount implements DiscountPolicy {

    @Override
    public double apply(double price) {
        return price * 0.95;
    }
}

/**
 * Descuento para clientes con membresía premium.
 */
public class PremiumDiscount implements DiscountPolicy {

    @Override
    public double apply(double price) {
        return price * 0.85;
    }
}

/**
 * Descuento para clientes VIP con acceso prioritario.
 */
public class VipDiscount implements DiscountPolicy {

    @Override
    public double apply(double price) {
        return price * 0.70;
    }
}

/**
 * Calculadora de precios que delega la política a la abstracción inyectada.
 */
public class PriceCalculator {

    private final DiscountPolicy discountPolicy;

    /**
     * Construye la calculadora con la política de descuento a aplicar.
     *
     * @param discountPolicy política de descuento activa
     */
    public PriceCalculator(DiscountPolicy discountPolicy) {
        this.discountPolicy = discountPolicy;
    }

    /**
     * Calcula el precio final aplicando la política configurada.
     *
     * @param price precio base
     * @return precio con descuento
     */
    public double calculateFinalPrice(double price) {
        return discountPolicy.apply(price);
    }
}
```

Agregar un descuento para empleados es crear `EmployeeDiscount implements DiscountPolicy`. `PriceCalculator` no se toca.

---

### Señales de violación

| Señal | Descripción |
|---|---|
| `if/else` o `switch` sobre un tipo para elegir comportamiento | Cada nuevo tipo requiere modificar el condicional |
| Método con más de dos ramas de comportamiento por "tipo" | La lógica de extensión está dentro de la clase |
| Comentarios como `// agregar aquí el nuevo caso` | El diseño anticipa que la clase será modificada |
| Tests que se rompen al agregar funcionalidad nueva | La extensión afectó código existente |

---

### OCP con enums cuando el comportamiento es fijo y acotado

OCP no exige interfaces para todo. Si el conjunto de variantes es cerrado y conocido de antemano, un enum con comportamiento abstracto es más simple y correcto:

```java
/**
 * Operaciones aritméticas básicas con su comportamiento encapsulado.
 */
public enum MathOperation {

    ADD {
        @Override
        public double apply(double a, double b) { return a + b; }
    },
    SUBTRACT {
        @Override
        public double apply(double a, double b) { return a - b; }
    },
    MULTIPLY {
        @Override
        public double apply(double a, double b) { return a * b; }
    };

    /**
     * Aplica la operación sobre dos operandos.
     *
     * @param a primer operando
     * @param b segundo operando
     * @return resultado de la operación
     */
    public abstract double apply(double a, double b);
}
```

Usa interfaz cuando las variantes crecerán en el tiempo o provienen de módulos distintos. Usa enum cuando son un conjunto fijo y centralizado.

---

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
