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
