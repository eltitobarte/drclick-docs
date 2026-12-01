# Pantalla de confirmación

Última pantalla del flujo. Informa al usuario de que **la cita se ha registrado
correctamente** y le permite volver al menú de inicio.

![Pantalla de confirmación con sus tres componentes numerados](assets/08-confirmacion.png)

## Componentes de la pantalla

| # | Componente | Tipo de control | Descripción |
| --- | --- | --- | --- |
| 1 | Icono de **pulgar hacia arriba** | `SVGPath` (`confirm-icon`) | Refuerzo visual con el color principal y trazo grueso |
| 2 | Mensaje **"Tu cita se ha confirmado correctamente"** | `Label` (`confirm-message`) | Texto de 20 px, centrado y con salto de línea |
| 3 | Botón **Volver a la pantalla principal** | `Button` | Regresa al menú y permite pedir otra cita |

## Qué ocurre al llegar aquí

1. La pantalla de cita construye un objeto `Cita` con los datos elegidos.
2. `Navegacion.irAConfirmacion(...)` carga `confirmacion.fxml` y le pasa la cita con
   `setCita(cita)`.
3. El controlador guarda la cita y describe su contenido en el **texto accesible** del
   mensaje, para que un lector de pantalla pueda anunciarlo:

```java
mensajeLabel.setAccessibleText(
        "Cita confirmada con " + cita.profesional()
                + " el " + cita.fecha()
                + " a las " + String.format("%02d:%02d", cita.hora(), cita.minuto())
);
```

{% hint style="warning" %}
En esta versión el **resumen de la cita** (profesional, fecha y hora) **no se muestra como
texto visible** en la pantalla: se almacena en el objeto `Cita` y en el texto accesible.
Mostrarlo en un bloque de resumen es la primera mejora de la lista de
[conclusiones](10-conclusiones.md).
{% endhint %}

## Volver a empezar

Pulsa **Volver a la pantalla principal**. La aplicación vuelve al
[menú principal](04-manual-principal.md), donde se puede pedir otra cita; la pantalla de
cita se carga de nuevo con los valores por defecto (fecha de hoy y hora `20:00`).

{% hint style="success" %}
**Flujo completo:** Inicio de sesión → Pantalla principal → Pedir cita → Confirmación.
Puedes repetirlo tantas veces como quieras sin reiniciar el programa.
{% endhint %}
