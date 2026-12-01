# Pantalla principal

Es el **menú de inicio** de la aplicación. Desde aquí el paciente decide qué tipo de cita
quiere pedir: con un **médico de cabecera** o con un **especialista**.

![Pantalla principal con los dos botones de acción numerados](assets/03-principal.png)

## Componentes de la pantalla

| # | Componente | Tipo de control | Acción asociada |
| --- | --- | --- | --- |
| — | Logotipo DrClick | `SVGPath` en un `Group` escalado | Decorativo |
| — | Ilustración del médico | `SVGPath` vectorial (`doctor.fxml`) | Decorativo |
| 1 | Botón **Pide cita con un médico** | `Button` | `#pedirMedico` → abre la pantalla de cita en modo *médico* |
| 2 | Botón **Pide cita con un especialista** | `Button` | `#pedirEspecialista` → abre la pantalla de cita en modo *especialista* |

## Diferencia entre los dos botones

El diseño de la pantalla de cita es **el mismo** para ambos casos; lo único que cambia es
el contenido que se carga en ella:

| Elemento | Modo *médico* | Modo *especialista* |
| --- | --- | --- |
| Título | Cita con un médico | Cita con un especialista |
| Texto del selector | Selecciona a un médico | Selecciona a un especialista |
| Texto de ayuda | Médico | Especialista |
| Opciones del desplegable | 4 médicos de cabecera | 6 especialidades |

Este comportamiento se consigue con el enumerado `TipoCita`, que guarda los tres textos de
cada modo (ver [estructura de la interfaz](09-arquitectura.md#modelo-de-datos)).

## Cómo usarla

1. Pulsa el botón que corresponda a la cita que necesitas.
2. La ventana cambia a la pantalla de [pedir cita](05-manual-cita.md).
3. Si quieres volver a este menú después de confirmar una cita, usa el botón
   **Volver a la pantalla principal** de la [pantalla de confirmación](06-manual-confirmacion.md).

{% hint style="info" %}
En esta pantalla **no hay menú de aplicación ni barra de herramientas**: la navegación se
hace siempre con botones grandes y centrados, para que sea cómoda en pantallas táctiles y
con teclado (`Tab` para moverse, `Intro` para pulsar).
{% endhint %}

{% hint style="warning" %}
No existe un botón de **cerrar sesión** en la interfaz: para volver al inicio de sesión
hay que cerrar y volver a abrir la aplicación. Es una mejora prevista (ver
[conclusiones](10-conclusiones.md)).
{% endhint %}
