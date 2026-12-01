# Estructura de la interfaz y de la información

Esta página está dirigida a quien quiera **mantener o ampliar** la aplicación: describe
cómo están organizados los ficheros, cómo se comunican las pantallas y qué información
maneja DrClick.

## Estructura del proyecto

```text
DrClick/
├── pom.xml                        → configuración Maven y dependencias JavaFX 21.0.6
├── mvnw.cmd / mvnw                → Maven Wrapper (no requiere instalar Maven)
└── src/main/
    ├── java/dam/bartosz/karallus/drclick/
    │   ├── Launcher.java              → main() que arranca JavaFX
    │   ├── HelloApplication.java      → Application: crea la escena inicial (login)
    │   ├── Navegacion.java            → cambio de escena entre pantallas
    │   ├── LoginController.java       → lógica del inicio de sesión
    │   ├── PrincipalController.java   → lógica del menú principal
    │   ├── CitaController.java        → calendario, hora y selector de profesional
    │   ├── ConfirmacionController.java→ mensaje final de confirmación
    │   ├── DoctorController.java      → carga la ilustración SVG del médico
    │   ├── SvgLoader.java             → utilidad para leer ficheros SVG
    │   ├── Cita.java                  → record con los datos de la cita
    │   ├── TipoCita.java              → enum MEDICO / ESPECIALISTA
    │   └── Sesion.java                → usuario de la sesión actual
    └── resources/dam/bartosz/karallus/drclick/
        ├── login.fxml               + login.css
        ├── pantallaPrincipal.fxml   + app.css
        ├── cita.fxml                + app.css
        ├── confirmacion.fxml        + app.css
        ├── doctor.fxml              → ilustración vectorial
        ├── logoDrClick.fxml         → logotipo vectorial
        ├── app.css                  → hoja de estilos común
        └── drawable/*.svg           → recursos vectoriales
```

## Patrón MVC con FXML

La aplicación sigue el esquema **MVC** que propone JavaFX:

| Capa | Elemento | Responsabilidad |
| --- | --- | --- |
| **Modelo** | `Cita`, `TipoCita`, `Sesion` | Guardar los datos de la cita y del usuario |
| **Vista** | `*.fxml` + `*.css` | Definir la estructura y el aspecto de cada pantalla |
| **Controlador** | `*Controller.java` | Gestionar eventos, validar y navegar |

Correspondencia entre pantallas y código:

| Pantalla | Vista | Controlador | Hoja de estilos |
| --- | --- | --- | --- |
| Inicio de sesión | `login.fxml` | `LoginController` | `login.css` |
| Pantalla principal | `pantallaPrincipal.fxml` | `PrincipalController` | `app.css` |
| Pedir cita | `cita.fxml` | `CitaController` | `app.css` |
| Confirmación | `confirmacion.fxml` | `ConfirmacionController` | `app.css` |

## Navegación entre pantallas

Toda la navegación pasa por la clase `Navegacion`, que centraliza la carga de los FXML y
el cambio de escena en el `Stage`:

```java
public static final double ANCHO = 412;
public static final double ALTO  = 892;

public static void irAPrincipal(Node origen)           { cambiarEscena(origen, "pantallaPrincipal.fxml"); }
public static void irACita(Node origen, TipoCita tipo)  { /* carga cita.fxml y llama a setTipo(tipo) */ }
public static void irAConfirmacion(Node origen, Cita c) { /* carga confirmacion.fxml y llama a setCita(c) */ }
public static void irALogin(Node origen)                { Sesion.cerrar(); cambiarEscena(origen, "login.fxml"); }
```

Ventajas de este enfoque:

* **Una sola ventana** (`Stage`): no se abren ventanas nuevas, se sustituye la escena.
* **Tamaño uniforme**: 412 × 892 píxeles y `setResizable(false)` en todas las pantallas.
* **Tratamiento de errores común**: si un recurso no se encuentra, se muestra un `Alert`
  con el texto *"No se ha podido cargar la pantalla"*.

## Modelo de datos

```java
public record Cita(TipoCita tipo, LocalDate fecha, int hora, int minuto, String profesional) { }
```

| Dato | Tipo | Ejemplo |
| --- | --- | --- |
| `tipo` | `TipoCita` | `ESPECIALISTA` |
| `fecha` | `LocalDate` | `2026-12-01` |
| `hora` | `int` | `20` |
| `minuto` | `int` | `0` |
| `profesional` | `String` | `Dermatología` |

El enumerado `TipoCita` concentra los textos de cada modo, de forma que la vista no
contiene cadenas duplicadas:

```java
MEDICO("Cita con un médico", "Selecciona a un médico", "Médico"),
ESPECIALISTA("Cita con un especialista", "Selecciona a un especialista", "Especialista");
```

{% hint style="warning" %}
**Información persistente:** esta versión **no persiste datos**. `Cita` vive en memoria y
`Sesion` es una clase estática con el nombre del usuario. Si se quiere guardar un historial
de citas habría que añadir un repositorio (JSON, SQLite o H2) y una carpeta de datos de
usuario (`%APPDATA%\DrClick`).
{% endhint %}


## Diseño y estilos CSS

El aspecto visual se define en dos hojas de estilo con **propiedades reutilizables**
(`-fx-main-color`, `-fx-card-color`…), de modo que cambiar el color corporativo supone
editar **una sola línea**.

Paleta principal:

| Variable | Color | Uso |
| --- | --- | --- |
| `-fx-main-color` | `#748DEC` | Botones, día seleccionado, iconos |
| `-fx-main-dark` | `#5E77DB` | Estado *hover* de los botones |
| `-fx-field-color` | `#E1E7FB` | Fondo de los campos de login |
| `-fx-card-color` | `#F4F6FF` | Fondo de tarjetas (calendario, hora) |
| `-fx-ink-color` | `#211F24` | Texto principal |
| `-fx-muted-color` | `#6F7480` | Texto secundario (etiquetas Hora/Minuto) |
| Error | `#C94A4A` | Mensajes de validación |

Clases CSS más importantes:

| Clase | Aplica a |
| --- | --- |
| `.action-button` | Botones principales (Acceder, Confirmar cita, Volver) |
| `.calendar-card`, `.calendar-nav-button`, `.calendar-day-*` | Calendario y su navegación |
| `.time-card`, `.time-box`, `.time-input` | Selector de hora y minutos |
| `.specialist-row`, `.chevron-icon` | Fila desplegable de profesionales |
| `.error-label` | Mensajes de error |
| `.confirm-icon`, `.confirm-message` | Pantalla de confirmación |
| `.login-field`, `.field-input`, `.clear-button` | Campos y botones ✕ del inicio de sesión |

## Accesibilidad

| Recurso | Dónde se aplica |
| --- | --- |
| `accessibleText` | Botones ✕ del login y mensaje de confirmación |
| `focusTraversable` | Selector de profesional (se abre con `Intro` o espacio) |
| `Platform.runLater(usuarioField::requestFocus)` | El foco empieza en el campo Usuario |
| Textos de ayuda (`promptText`) | *Usuario*, *Contraseña*, *Especialista* |
| Tamaños de texto | 11 px solo en etiquetas secundarias; el resto entre 13 y 30 px |
