# Validaciones y mensajes de error

DrClick valida los datos **antes** de cambiar de pantalla. Todos los avisos aparecen en
rojo, en la misma pantalla, sin abrir ventanas emergentes, para que el usuario pueda
corregirlos sin perder el contexto.

![Aviso de validación en la pantalla de cita](assets/06-error-validacion.png)

## Tabla completa de mensajes

| Pantalla | Mensaje | Cuándo aparece | Cómo solucionarlo |
| --- | --- | --- | --- |
| Inicio de sesión | *Introduce tu nombre de usuario.* | Se pulsa **Acceder** con el usuario vacío o solo con espacios | Escribe un usuario |
| Inicio de sesión | *Introduce tu contraseña.* | Hay usuario pero la contraseña está vacía | Escribe la contraseña |
| Pedir cita | *Selecciona a un especialista para continuar.* | Se pulsa **Confirmar cita** sin elegir especialista | Abre el desplegable y elige uno |
| Pedir cita | *Selecciona a un médico para continuar.* | Igual, pero en modo *médico* | Abre el desplegable y elige un médico |
| Pedir cita | *Introduce una hora válida.* | Los campos de hora o minutos están vacíos o no son numéricos | Escribe dos cifras, por ejemplo `09` y `30` |
| Pedir cita | *La hora debe estar entre 00 y 23.* | La hora introducida es mayor que 23 | Corrige la hora a un valor de 00 a 23 |
| Pedir cita | *Los minutos deben estar entre 00 y 59.* | Los minutos introducidos son mayores que 59 | Corrige los minutos a un valor de 00 a 59 |

{% hint style="info" %}
El orden de comprobación es siempre el mismo: **primero el profesional**, después los
campos vacíos y por último los rangos numéricos. Por eso, si no has elegido especialista,
el primer aviso siempre será el de la especialidad.
{% endhint %}

## Validaciones que no muestran mensaje (y por qué)

Además de los mensajes en rojo, hay controles que **evitan** el error antes de que se
produzca:

| Control | Qué impide |
| --- | --- |
| `TextFormatter` en hora y minutos | No deja escribir letras ni símbolos, y limita el campo a 2 caracteres |
| Normalización al perder el foco | Convierte `9` en `09` y un campo vacío en `00` |
| Campos usuario/contraseña recortados | El usuario se compara con `trim()`, así que los espacios sobrantes no cuentan |
| Botones ✕ de los campos | Permiten borrar sin seleccionar texto con el ratón |

## Comportamiento del mensaje de error

* **Aparece debajo del botón de acción**, centrado, con la clase CSS `error-label`
  (12 px, color `#C94A4A` en la pantalla de cita y `#D32F2F` en el inicio de sesión).
* **Se oculta automáticamente** en cuanto el usuario corrige los datos:
  * en el inicio de sesión, al escribir en cualquiera de los dos campos;
  * en la pantalla de cita, al cambiar la hora, los minutos, la fecha o el profesional.
* **No bloquea la ventana**: no es un `Alert` modal, es un `Label` oculto que se hace
  visible (`errorLabel.setVisible(true)`).

## Ejemplo real de uso

1. Abre la pantalla de cita y pulsa **Confirmar cita** sin seleccionar especialista.
2. Aparece el aviso *"Selecciona a un especialista para continuar."*
3. Elige **Cardiología** en el desplegable → el aviso desaparece.
4. Escribe `99` en la hora y confirma → aparece *"La hora debe estar entre 00 y 23."* y el
   cursor se coloca en la caja de la hora.
5. Corrige a `09` y confirma → se abre la
   [pantalla de confirmación](06-manual-confirmacion.md).
