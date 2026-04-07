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
