# Empaquetado y distribución (.jar y .exe)

Esta página documenta cómo se convierte el proyecto **DrClick** en un ejecutable de Windows listo para distribuir: primero se genera un **JAR ejecutable** (*Fat-JAR*, con las librerías de JavaFX y los recursos —FXML, CSS, SVG— dentro) y después se envuelve en un **`.exe` nativo** con **Launch4j**.

| Pieza | Herramienta | Resultado |
| ----- | ----------- | --------- |
| Fat-JAR | IDE / Maven / `_empaquetar.py` | `DrClick-1.0-SNAPSHOT.jar` (≈ 9 MB) |
| Icono | Editor de imagen | `DrClick.ico` (16, 24, 32, 48, 64, 128 y 256 px) |
| `.exe` nativo | Launch4j 3.50 | `DrClick.exe` (el JAR queda embebido) |
| Configuración | Launch4j | `drclick-launch4j.xml` |

## 1 · Generar el JAR ejecutable

### Opción A · Desde el IDE (recomendada para el vídeo)

1. **File → Project Structure → Artifacts → + → JAR → From modules with dependencies**.
2. *Main Class*: `dam.bartosz.karallus.drclick.Launcher` (clase sencilla que lanza `HelloApplication`; evita el error *«JavaFX runtime components are missing»*).
3. En el contenido del artefacto, añade los JAR de **JavaFX 21.0.6 para Windows** (`javafx-base`, `javafx-graphics`, `javafx-controls`, `javafx-fxml` con clasificador `-win`) y deja que se **extraigan** en el JAR.
4. **Build → Build Artifacts → Build** y copia el `.jar` a la carpeta de entrega.

### Opción B · Script de empaquetado

```bash
python _empaquetar.py
```

El script toma las clases compiladas (`target/classes`) y los JAR de JavaFX del repositorio local de Maven, descarta los `module-info.class` y las firmas, y escribe el manifiesto con `Main-Class`. Después comprueba que dentro del JAR están las clases, los `.fxml`, el CSS y las DLL nativas (`glass.dll`, `prism_sw.dll`).

### Comprobar el JAR

```bash
java -jar DrClick-1.0-SNAPSHOT.jar
```

Si aparece la pantalla de inicio de sesión, el Fat-JAR es correcto.

{% hint style="success" %}
Un *Fat-JAR* de JavaFX solo funciona si las **DLL nativas** están en la raíz del JAR. Si al ejecutarlo aparece `NoClassDefFoundError` o un error de *runtime components*, faltan las dependencias con clasificador `win` o no se han extraído al empaquetar.
{% endhint %}

## 2 · Configurar Launch4j

Se abre `drclick-launch4j.xml` con **File → Load configuration…** y se revisan estas pestañas:

| Pestaña | Campo | Valor |
| ------- | ----- | ----- |
| Basic | Output file | `…\empaquetado\DrClick.exe` |
| Basic | Jar | `…\empaquetado\DrClick-1.0-SNAPSHOT.jar` |
| Basic | Icon | `…\empaquetado\DrClick.ico` |
| Basic | Header type | **GUI** (sin consola de fondo) |
| Basic | Don't wrap the JAR | Desmarcado (el JAR va embebido) |
| JRE | Min JRE version | `21.0.0` |
| JRE | Runtime bits | `64-bit` |
| JRE | Bundled JRE path | Vacío (se usa el Java del sistema) |
| Version info | Product name / File description | `DrClick` / `DrClick - Pedir cita médica` |

{% hint style="info" %}
La versión mínima es **21** y no 17 porque el proyecto se compila con `<release>21</release>` y usa **JavaFX 21.0.6**. Launch4j muestra un aviso con enlace de descarga si el equipo no tiene un JRE compatible.
{% endhint %}

## 3 · Compilar el `.exe`

1. Pulsa el botón del **engranaje** (*Build wrapper*) en la barra superior de Launch4j.
2. La consola inferior debe terminar con `Successfully created …\DrClick.exe`.
3. Guarda la configuración (`File → Save`) para entregar el `.xml`.

## 4 · Probar el ejecutable

1. Doble clic en **`DrClick.exe`**: la ventana de login aparece **sin consola** detrás.
2. La primera vez Windows puede mostrar *«Windows protegió tu PC»* (SmartScreen): **Más información → Ejecutar de todas formas**. Es normal en ejecutables sin firma digital.
3. Entra con `paciente` / `1234`, pide una cita y comprueba que se llega a la pantalla de confirmación.
4. El icono de la barra de título, de la barra de tareas y del acceso directo debe ser el logo de DrClick.

## 5 · Contenido del paquete de entrega

| Fichero | Descripción |
| ------- | ----------- |
| `DrClick.exe` | Ejecutable nativo de Windows generado con Launch4j |
| `DrClick-1.0-SNAPSHOT.jar` | JAR ejecutable original (Fat-JAR) |
| `drclick-launch4j.xml` | Configuración de Launch4j utilizada |
| `DrClick.ico` | Icono multilamania del ejecutable |
| `DrClick-demo.mp4` | Vídeo demostrativo del proceso (2–3 minutos) |

## 6 · Distribución, firma y desinstalación

* **Distribución:** DrClick es una aplicación **portable**: basta con copiar `DrClick.exe` a cualquier carpeta o recurso compartido. No requiere instalador ni escribe en el registro de Windows.
* **Requisito en el equipo destino:** un **JRE/JDK 21 o superior** (Adoptium Temurin). Si falta, Launch4j muestra un diálogo con el enlace de descarga.
* **Ejecución desatendida:** al no haber instalador, la distribución automática consiste en copiar la carpeta y lanzar `DrClick.exe` desde un script (por ejemplo `Start-Process .\DrClick.exe`).
* **Firma digital (opcional):** un ejecutable sin firmar provoca avisos de SmartScreen y falsos positivos de antivirus. Con un certificado de código se firmaría con `signtool sign /fd SHA256 /f cert.pfx /p <clave> DrClick.exe`.
* **Desinstalación:** cerrar la aplicación y borrar la carpeta donde se copió el ejecutable; no quedan ficheros ocultos ni claves de registro.

{% hint style="warning" %}
Guarda el `.ico` y el `.xml` junto al `.exe`: si más adelante hay que republicar el binario, Launch4j necesita ambos para reproducir exactamente el mismo ejecutable.
{% endhint %}

## 7 · Comprobación de los criterios de empaquetado

| Criterio | Dónde se cumple |
| -------- | --------------- |
| CE 7.1 · Empaqueta los componentes | Fat-JAR con clases, FXML, CSS, SVG y JavaFX |
| CE 7.2 · Personaliza la asistencia de la instalación | Diálogo de Launch4j con versión mínima de JRE y URL de descarga |
| CE 7.3 · Paquetes con el entorno de desarrollo | Artefacto JAR generado desde el IDE |
| CE 7.4 · Paquetes con herramientas externas | `DrClick.exe` generado con Launch4j |
| CE 7.5 · Firma digital | Procedimiento documentado con `signtool` (no se dispone de certificado) |
| CE 7.6 · Instalación desatendida | Distribución portable por copia + script de arranque |
| CE 7.7 · Desinstalación correcta | Borrado de la carpeta; sin residuos en el registro |
| CE 7.8 · Canales de distribución | Ejecutable portable, JAR ejecutable y documentación publicada en GitBook |

