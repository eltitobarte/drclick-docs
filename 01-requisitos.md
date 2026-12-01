# Requisitos del sistema

Antes de ejecutar DrClick comprueba que tu equipo cumple los siguientes requisitos.
La aplicación es **ligera** (un único ejecutable de escritorio), pero necesita un
**entorno de ejecución de Java** instalado.

## 1. Requisitos de hardware y pantalla

| Elemento | Mínimo | Recomendado |
| --- | --- | --- |
| Procesador | 1 GHz (x86-64) | Cualquier CPU de doble núcleo actual |
| Memoria RAM | 2 GB (la app usa ~250 MB) | 4 GB o más |
| Espacio libre en disco | 150 MB | 300 MB |
| Pantalla | 1024 × 768 | 1280 × 800 o superior |
| Ratón / teclado | Necesario | Necesario |

{% hint style="info" %}
La ventana de DrClick tiene un tamaño **fijo de 412 × 892 píxeles** (proporción de
móvil, ver [estructura de la interfaz](09-arquitectura.md)). **No es redimensionable**:
está pensada para mostrarse siempre igual y evitar que el diseño se rompa.
{% endhint %}

## 2. Requisitos de software

| Software | Versión mínima | Notas |
| --- | --- | --- |
| Sistema operativo | Windows 10 (64 bits) | También funciona en Windows 11, Linux y macOS porque JavaFX es multiplataforma |
| Java (JRE/JDK) | **21** | El proyecto se compila con `--release 21`; se ha probado con JDK 21 y JDK 24 |
| JavaFX Runtime | **21.0.6** | Va incluido en el ejecutable empaquetado; no hay que instalarlo aparte |
| Maven (solo desarrollo) | 3.8 | Se usa el *wrapper* `mvnw.cmd`, no hace falta instalarlo |

### ¿Qué versión de Java tengo?

Abre una terminal (`Win + R` → `cmd`) y ejecuta:

```bash
java -version
```

Salida correcta (la cifra debe ser **21 o superior**):

```text
openjdk version "21.0.6" 2025-01-21
OpenJDK Runtime Environment (build 21.0.6+9-LTS)
OpenJDK 64-Bit Server VM (build 21.0.6+9-LTS, mixed mode)
```

Si el comando no existe o la versión es anterior a 21, instala un JDK desde
[Adoptium Temurin](https://adoptium.net/) o [Oracle JDK](https://www.oracle.com/java/technologies/downloads/)
y vuelve a comprobarlo. Encontrarás más ayuda en las
[preguntas frecuentes](08-faq.md#el-programa-no-arranca-o-se-cierra-solo).

## 3. Requisitos para desarrolladores

Si quieres abrir el proyecto, modificar la interfaz y volver a compilarlo necesitas:

| Herramienta | Versión | Comprobación |
| --- | --- | --- |
| JDK | 21 o superior | `java -version` |
| Maven Wrapper | incluido en el repositorio | `mvnw.cmd -v` |
| IDE (opcional) | IntelliJ IDEA / VS Code / NetBeans | — |

Dependencias declaradas en el `pom.xml`:

```xml
<dependency>
    <groupId>org.openjfx</groupId>
    <artifactId>javafx-controls</artifactId>
    <version>21.0.6</version>
</dependency>
<dependency>
    <groupId>org.openjfx</groupId>
    <artifactId>javafx-fxml</artifactId>
    <version>21.0.6</version>
</dependency>
```

{% hint style="warning" %}
**No es necesario** instalar JavaFX por separado: Maven lo descarga automáticamente y el
paquete de distribución (.exe generado con Launch4j) ya lo incorpora.
{% endhint %}
