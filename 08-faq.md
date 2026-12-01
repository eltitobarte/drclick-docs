# Preguntas frecuentes y resolución de incidencias

En esta página se recogen los problemas más habituales al instalar o usar DrClick, con su
causa y su solución. Si el problema no aparece aquí, revisa el log de la consola desde la
que se lanzó la aplicación.

## El programa no arranca o se cierra solo

**Síntoma:** se hace doble clic en `DrClick.exe` y no ocurre nada, o aparece un mensaje
sobre *Java Runtime Environment* / *java.dll*.

**Causa:** no hay ningún JRE instalado, o la versión es anterior a la 21 (la aplicación se
compila con `--release 21`).

**Solución:**

1. Comprueba la versión instalada:

   ```bash
   java -version
   ```

2. Si no aparece nada o la versión es inferior a 21, instala un JDK 21 o superior desde
   [adoptium.net](https://adoptium.net/).
3. Vuelve a ejecutar la aplicación.

{% hint style="tip" %}
Puedes comprobar también la variable de entorno: si `JAVA_HOME` apunta a una carpeta
inexistente, algunas herramientas fallan. En Windows: **Configuración → Sistema → Acerca
de → Configuración avanzada del sistema → Variables de entorno**.
{% endhint %}

## Windows muestra «Windows protegió tu PC» (SmartScreen)

**Causa:** el ejecutable no está firmado digitalmente, por lo que Windows no reconoce al
editor.

**Solución:** pulsa **Más información** y después **Ejecutar de todas formas**. Guía
detallada en la [página de instalación](02-instalacion.md#advertencias-habituales-de-windows).

## La aplicación no se maximiza ni se puede redimensionar

**No es un error.** La ventana tiene tamaño **fijo** de 412 × 892 píxeles y
`stage.setResizable(false)`, porque el diseño está calculado con posiciones absolutas
(`AnchorPane`) pensadas para esa medida.

**Solución:** usa la aplicación con la ventana tal cual aparece. Si tu pantalla es muy
pequeña (menos de 900 px de alto), baja la **escala de Windows** a 100 % en
*Configuración → Pantalla*.

## La ventana aparece cortada o desproporcionada

**Causa:** escalado de pantalla distinto del 100 % (125 %, 150 %) o varias pantallas con
distinta densidad.

**Solución:**

1. Clic derecho en `DrClick.exe` → **Propiedades** → pestaña **Compatibilidad**.
2. Pulsa **Cambiar la configuración de PPP alta**.
3. Marca *"Invalidar el comportamiento de escalado"* y selecciona **Aplicación**.

## El texto se ve con caracteres raros (acentos, «Ã³», «ñ»)

**Causa:** la consola o el sistema no interpreta UTF-8. El proyecto fija
`project.build.sourceEncoding=UTF-8` y todos los textos están en UTF-8.

**Solución:**

* Ejecuta desde una terminal con página de códigos UTF-8:

  ```bash
  chcp 65001
  mvnw.cmd clean javafx:run
  ```

* En el `pom.xml` comprueba que sigue existiendo la propiedad
  `<project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>`.

## Aparece el mensaje «No se ha podido cargar la pantalla»

**Causa:** la aplicación no encuentra un fichero `.fxml` o un recurso del proyecto. La
excepción se lanza desde `Navegacion.crearLoader`:

```java
throw new IllegalStateException("No se ha encontrado el recurso: " + recurso);
```

**Solución:**

1. Verifica que los `.fxml`, `.css` y las imágenes están en
   `src/main/resources/dam/bartosz/karallus/drclick/`.
2. Recompila el proyecto para copiar de nuevo los recursos a `target/classes`:

   ```bash
   mvnw.cmd clean package
   ```

3. Vuelve a ejecutar.

## El menú de especialidades no se abre con el ratón

**Causa:** el selector se implementa con un `ContextMenu` de JavaFX, que en algunos
equipos (o con ciertas configuraciones de pantalla) no se despliega al primer clic porque
la ventana emergente no recibe el foco.

**Solución:** usa el teclado. Llega al selector con `Tab` y pulsa `Intro` o la barra
espaciadora; después, flechas ↑ ↓ y `Intro` para elegir. También puedes volver a pulsar
con el ratón sobre la fila.

## La aplicación acepta cualquier usuario y contraseña

**No es un fallo de seguridad de la instalación:** es el comportamiento de esta versión
académica. `LoginController.acceder()` solo comprueba que los campos **no estén vacíos**
y guarda el nombre en la clase `Sesion`:

```java
if (usuario.isEmpty()) { mostrarError("Introduce tu nombre de usuario."); return; }
if (contrasena.isEmpty()) { mostrarError("Introduce tu contraseña."); return; }
Sesion.iniciar(usuario);
Navegacion.irAPrincipal(usuarioField);
```

No existe base de datos de usuarios, por lo que **no se valida la contraseña**. Las
credenciales `paciente` / `1234` son solo una convención de las pruebas.

## Las citas desaparecen al cerrar el programa

**Causa:** DrClick **no guarda datos en disco**. El objeto `Cita` se pasa de una pantalla a
otra en memoria y se descarta al cerrar la aplicación o al volver al menú principal.

**Solución:** no es un error de instalación. La persistencia (por ejemplo en un fichero
JSON o en una base de datos H2/SQLite) está planteada como mejora futura en las
[conclusiones](10-conclusiones.md).

## El antivirus elimina o bloquea el ejecutable

**Causa:** los ejecutables nuevos, comprimidos y sin firma digital suelen generar falsos
positivos.

**Solución:** añade la carpeta de instalación a las exclusiones del antivirus y, si es
posible, ejecuta el `.jar` original con Java:

```bash
java -jar DrClick-1.0-SNAPSHOT.jar
```

## Cómo desinstalar la aplicación por completo

1. Cierra DrClick.
2. Elimina la carpeta donde copiaste el ejecutable (por ejemplo `C:\DrClick`).
3. Si creaste accesos directos en el escritorio o en el menú Inicio, bórralos también.

La aplicación no escribe en el registro de Windows ni deja archivos de configuración
ocultos.

{% hint style="info" %}
**¿Sigues con problemas?** Anota el mensaje exacto que aparece, la versión de Java
(`java -version`) y el sistema operativo, y adjunta esa información junto con el enlace a
esta documentación al entregar la actividad.
{% endhint %}
