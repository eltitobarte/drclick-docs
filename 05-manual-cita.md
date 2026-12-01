# Pedir cita con un especialista

Es la pantalla central de DrClick. Aquí se eligen **la fecha**, **la hora** y **el
profesional**, y se envía la cita. Es la misma pantalla para el modo *médico* y el modo
*especialista*; en las capturas se muestra el modo especialista.

![Pantalla de pedir cita con sus siete componentes numerados](assets/04-cita.png)

## Componentes de la pantalla

| # | Componente | Tipo de control JavaFX | Para qué sirve |
| --- | --- | --- | --- |
| 1 | Navegación de **mes** (◀ Dic ▶) | `HBox` con dos `Button` y un `Label` | Cambia el mes que se muestra en el calendario |
| 2 | Navegación de **año** (◀ 2026 ▶) | `HBox` con dos `Button` y un `Label` | Cambia el año mostrado |
| 3 | **Calendario** mensual | `GridPane` de 7 × 7 celdas generadas por código | Seleccionar el día de la cita |
| 4 | Caja de **hora** | `TextField` con `TextFormatter` | Escribir la hora (00–23) |
| 5 | Caja de **minutos** | `TextField` con `TextFormatter` | Escribir los minutos (00–59) |
| 6 | **Selector de profesional** | `HBox` + `Label` + menú `ContextMenu` | Abrir la lista de especialidades o médicos |
| 7 | Botón **Confirmar cita** | `Button` | Validar los datos y pasar a la confirmación |

## Paso 1 · Elegir la fecha

El calendario se genera dinámicamente al abrir la pantalla, con el **día actual ya
seleccionado** (celda azul rellena).

* Las flechas **◀ ▶** del bloque del mes (componente **1**) avanzan o retroceden un mes.
* Las flechas del bloque del año (componente **2**) avanzan o retroceden un año.
* Los **días de otro mes** se muestran en gris claro; si se pulsan, el calendario salta
  automáticamente al mes al que pertenecen.
* El día seleccionado se resalta con el **color principal** de la aplicación y texto
  blanco en negrita.
* Al pasar el ratón por una celda, el fondo cambia ligeramente para indicar que es
  pulsable.

{% hint style="info" %}
El calendario **no bloquea** fechas pasadas: cualquier día mostrado se puede seleccionar.
Se trata de una decisión de diseño de esta primera versión (ver
[conclusiones](10-conclusiones.md)).
{% endhint %}

## Paso 2 · Escribir la hora

Las dos cajas de tiempo son campos de texto con **formato controlado**:

| Campo | Valor inicial | Reglas |
| --- | --- | --- |
| **Hora** | `20` | Solo dígitos, máximo 2. Rango válido `00`–`23` |
| **Minuto** | `00` | Solo dígitos, máximo 2. Rango válido `00`–`59` |

Detalles del comportamiento:

1. No se pueden escribir letras ni símbolos: el `TextFormatter` **rechaza** cualquier
   carácter que no sea un dígito (máximo dos).
2. Al salir del campo, el valor se **normaliza a dos cifras**: si escribes `9` se
   convierte en `09`; si lo dejas vacío se convierte en `00`.
3. Si el valor está fuera de rango, al pulsar **Confirmar cita** aparece un mensaje de
   error (ver [validaciones](07-validaciones.md)).

## Paso 3 · Seleccionar al profesional

El selector (componente **6**) es una fila con un texto y un chevron **›**. Al pulsarla se
despliega un menú con las opciones disponibles.

![Menú desplegable con las seis especialidades disponibles](assets/05-cita-desplegable.png)

**Especialidades disponibles en modo *especialista*:**

| Especialidad | Especialidad | Especialidad |
| --- | --- | --- |
| Cardiología | Dermatología | Medicina interna |
| Neurología | Pediatría | Traumatología |

**Médicos disponibles en modo *médico*:**

* Dr. Alejandro García
* Dra. Lucía Fernández
* Dr. Pablo Martín
* Dra. Marta Sánchez

Si el número de opciones es mayor que cuatro, el menú se abre **hacia arriba** para que no
se salga de la ventana; si son cuatro o menos, se abre hacia abajo.

{% hint style="tip" %}
El selector también funciona **con el teclado**: llega hasta él con `Tab` y pulsa `Intro`
o la barra espaciadora para abrir la lista. Dentro del menú muévete con las flechas ↑ ↓ y
confirma con `Intro`.
{% endhint %}

Al elegir una opción, su nombre sustituye al texto de ayuda y el color del texto cambia a
negro (deja de ser un *placeholder*):

![Profesional ya seleccionado: Dermatología](assets/07-cita-seleccion.png)

## Paso 4 · Confirmar la cita

Pulsa el botón **Confirmar cita** (componente **7**). La aplicación comprueba, en este
orden:

1. Que haya un **profesional seleccionado**.
2. Que la hora y los minutos tengan un valor **no vacío** y numérico.
3. Que la hora esté entre **00 y 23** y los minutos entre **00 y 59**.

Si todo es correcto se crea el objeto `Cita` con el tipo, la fecha, la hora, los minutos y
el profesional, y se navega a la [pantalla de confirmación](06-manual-confirmacion.md).

![Aviso de error al intentar confirmar sin elegir profesional](assets/06-error-validacion.png)

{% hint style="warning" %}
El aviso **solo comprueba el profesional**: si falta seleccionarlo, la aplicación no valida
la hora todavía. Selecciona primero al profesional y pulsa de nuevo **Confirmar cita**.
{% endhint %}
