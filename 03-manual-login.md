# Inicio de sesión

Es la primera pantalla que aparece al abrir DrClick. Su función es **identificar al
usuario** antes de permitirle pedir una cita.

![Pantalla de inicio de sesión con los tres componentes principales numerados](assets/01-login.png)

## Componentes de la pantalla

| # | Componente | Tipo de control JavaFX | Comportamiento |
| --- | --- | --- | --- |
| 1 | Campo **Usuario** | `TextField` | Acepta texto libre; se enfoca automáticamente al abrir la pantalla |
| 2 | Campo **Contraseña** | `PasswordField` | Muestra puntos en lugar de los caracteres |
| 3 | Botón **Acceder** | `Button` | Valida los campos y navega a la pantalla principal |
| — | Logotipo DrClick | `SVGPath` (logo vectorial) | Decorativo, no interactivo |
| — | Botones ✕ de cada campo | `Button` con icono `SVGPath` | Borran el contenido del campo y devuelven el foco a él |

## Cómo iniciar sesión (paso a paso)

1. **Escribe el usuario** en el primer campo (por ejemplo `paciente`). El cursor ya está
   colocado ahí al abrir la ventana.
2. Pulsa `Tab` o haz clic en el segundo campo y **escribe la contraseña** (por ejemplo
   `1234`).
3. Pulsa el botón **Acceder** o la tecla `Intro`.

![Los dos campos ya rellenos, listos para pulsar Acceder](assets/02-login-relleno.png)

Si los datos son correctos, la ventana cambia a la
[pantalla principal](04-manual-principal.md). Si algún campo está vacío, aparece un
mensaje rojo justo debajo del botón y **el foco vuelve al campo que falta**.

{% hint style="success" %}
**Credenciales de prueba:** `paciente` / `1234`.
{% endhint %}

## Detalles de usabilidad incluidos

* **Foco automático:** al cargar la pantalla el cursor se coloca en el campo Usuario, así
  se puede escribir directamente sin usar el ratón.
* **`Intro` = Acceder:** los dos campos tienen la acción `#acceder` asociada, de modo que
  pulsar `Intro` en cualquiera de ellos envía el formulario.
* **Borrado rápido:** los botones ✕ limpian el campo correspondiente y devuelven el foco,
  evitando tener que seleccionar el texto con el ratón.
* **El error se oculta solo:** en cuanto el usuario vuelve a escribir en cualquier campo,
  el mensaje rojo desaparece.
* **Accesibilidad:** los botones ✕ tienen texto accesible (*"Borrar usuario"*,
  *"Borrar contraseña"*) para que un lector de pantalla los identifique.

## Errores posibles en esta pantalla

| Situación | Mensaje que aparece |
| --- | --- |
| Usuario vacío | *Introduce tu nombre de usuario.* |
| Contraseña vacía | *Introduce tu contraseña.* |

Ambos mensajes se muestran en rojo, centrados y con tamaño reducido para no romper el
diseño. En la página de [validaciones](07-validaciones.md) se explican todos los avisos
de la aplicación en una sola tabla.
