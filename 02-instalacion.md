# Guía de instalación y primer arranque

DrClick no necesita instalador: es un **único ejecutable** (`DrClick.exe`) que se puede
copiar a cualquier carpeta y ejecutar con doble clic. Esta página explica las dos formas
de ponerlo en marcha y qué hacer si Windows muestra un aviso de seguridad.

{% hint style="info" string="true">**Resumen rápido (3 pasos)**

1. Copia `DrClick.exe` en una carpeta local (por ejemplo `C:\DrClick`).
2. Comprueba que tienes Java 21 o superior instalado.
3. Doble clic en `DrClick.exe` y, si aparece SmartScreen, pulsa **Más información → Ejecutar de todas formas**.{% endhint %}

## Opción A · Ejecutar el programa empaquetado (.exe)

1. **Descarga** el archivo `DrClick.exe` (y, si se entrega en `.zip`, descomprímelo antes
   de ejecutarlo).
2. **Crea una carpeta** de instalación, por ejemplo:

   ```text
   C:\DrClick\DrClick.exe
   ```

3. **Doble clic** en `DrClick.exe`.

### Advertencias habituales de Windows

| Aviso | Por qué aparece | Qué hacer |
| --- | --- | --- |
| *"Windows protegió tu PC"* (SmartScreen) | El ejecutable no tiene firma digital de un editor reconocido | Pulsa **Más información** → **Ejecutar de todas formas** |
| *"El editor de esta aplicación no se puede verificar"* | Mismo motivo: falta el certificado de firma | **Sí**, continuar |
| El antivirus bloquea el archivo | Falso positivo típico de ejecutables nuevos sin firmar | Añade la carpeta a las exclusiones del antivirus |
| *"No se encuentra java.dll"* o *"This application requires a Java Runtime Environment"* | No hay Java instalado o es anterior a la versión 21 | Instala un JDK/JRE 21+ (ver [requisitos](01-requisitos.md)) |

{% hint style="warning" %}
Si has descargado el `.exe` desde un correo o un chat, Windows puede bloquearlo además con
el **Atributo «Bloqueado»**. En ese caso: clic derecho sobre el archivo → **Propiedades** →
marca **Desbloquear** → **Aplicar**.
{% endhint %}

## Opción B · Ejecutar desde el código con Maven

Útil si quieres ver el proyecto, cambiar textos o modificar los estilos.

```bash
# 1. Sitúate en la carpeta del proyecto
cd C:\ruta\al\proyecto\DrClick

# 2. Indica dónde está tu JDK (ejemplo en Windows)
set JAVA_HOME=C:\Program Files\Java\jdk-24

# 3. Compila y ejecuta la aplicación
mvnw.cmd clean javafx:run
```

La primera vez Maven descargará JavaFX 21.0.6 (unos 40 MB), por lo que puede tardar un
poco. Cuando termine verás la ventana de DrClick.

Para generar el `.jar` ejecutable del proyecto:

```bash
mvnw.cmd clean package
```

El archivo se crea en `target\DrClick-1.0-SNAPSHOT.jar`.

{% hint style="tip" %}
El `.exe` de distribución se genera envolviendo ese `.jar` con **Launch4j**, indicando el
icono personalizado (`DrClick.ico`), la versión de JRE mínima (1.8/21) y el tamaño de
pila. Los detalles del empaquetado se explican en la memoria de la actividad.
{% endhint %}

## Primer arranque

Al abrir DrClick aparece directamente la **pantalla de inicio de sesión** (ventana de
412 × 892 píxeles, centrada en pantalla y no redimensionable).

1. Escribe un **usuario** y una **contraseña**.
2. Pulsa **Acceder** (o la tecla `Intro`).
3. Se abre la pantalla principal, desde la que ya puedes pedir la cita.

![Pantalla de inicio de sesión con los campos numerados](assets/01-login.png)

| Elemento | Descripción |
| --- | --- |
| 1 | Campo **Usuario** (se puede vaciar con la ✕ de la derecha) |
| 2 | Campo **Contraseña** (los caracteres se ocultan, también tiene ✕) |
| 3 | Botón **Acceder**, que valida los campos y abre la pantalla principal |

{% hint style="success" %}
**Credenciales de prueba:** `paciente` / `1234`. En esta versión académica cualquier
usuario y contraseña **no vacíos** son aceptados: el objetivo es validar el flujo de la
interfaz, no la seguridad. Puedes leer más en las
[preguntas frecuentes](08-faq.md#la-aplicacion-acepta-cualquier-usuario-y-contrasena).
{% endhint %}

## Desinstalación

1. Cierra la aplicación.
2. Borra la carpeta donde copiaste `DrClick.exe`.
3. No se crean claves de registro ni archivos ocultos en el sistema.
