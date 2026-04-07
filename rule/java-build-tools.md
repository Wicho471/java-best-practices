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
