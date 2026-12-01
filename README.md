# DrClick · Manual de usuario

**DrClick** es una aplicación de escritorio desarrollada en **Java + JavaFX** que permite
**pedir una cita médica** de forma rápida y sencilla: el usuario elige el día en un
calendario, indica la hora y selecciona al profesional con el que quiere hablar.

Esta documentación es la **guía oficial de uso** de la aplicación y ha sido publicada con
**GitBook** como parte de la Actividad 6 (Documentación y Empaquetado) del módulo
*Desarrollo de Interfaces* del Ciclo Formativo de Grado Superior en **DAM**.

![Flujo completo de DrClick: acceso, pantalla principal, pedir cita y confirmación](assets/flujo-completo.png)

## ¿Para qué sirve la aplicación?

| Necesidad del usuario | Cómo la resuelve DrClick |
| --- | --- |
| Pedir una cita médica sin llamar por teléfono | Formulario guiado de 4 pantallas: acceso → inicio → cita → confirmación |
| Elegir día y hora de la cita | Calendario mensual navegable + selector de hora y minutos |
| Elegir un profesional | Selector con las especialidades disponibles (o los médicos de cabecera) |
| Saber que la cita se ha registrado | Pantalla final de confirmación con mensaje claro |

## Público objetivo

* **Pacientes** sin conocimientos técnicos que necesitan pedir una cita desde un ordenador.
* **Personal de recepción** de una consulta que registra citas en nombre del paciente.
* **Alumnado y profesorado** que revisa el proyecto como ejemplo de interfaz JavaFX
  diseñada con FXML y CSS.

{% hint style="info" %}
La interfaz está pensada para usarse **con ratón o con teclado**. Todos los controles
principales se pueden alcanzar con la tecla `Tab` y activar con `Intro` (Enter), y los
mensajes de error indican siempre **qué hay que corregir**.
{% endhint %}

## Las cuatro pantallas

| # | Pantalla | Fichero FXML | Para qué sirve |
| --- | --- | --- | --- |
| 1 | Inicio de sesión | `login.fxml` | Identificarse con usuario y contraseña |
| 2 | Pantalla principal | `pantallaPrincipal.fxml` | Elegir *médico* o *especialista* |
| 3 | Pedir cita | `cita.fxml` | Escoger fecha, hora y profesional |
| 4 | Confirmación | `confirmacion.fxml` | Confirmar que la cita se ha registrado |

## Cómo está organizada esta documentación

1. **[Requisitos del sistema](01-requisitos.md)**: qué versión de Java y de sistema
   operativo necesitas.
2. **[Guía de instalación y primer arranque](02-instalacion.md)**: cómo ejecutar el
   programa por primera vez (incluidas las advertencias de Windows SmartScreen).
3. **[Manual de uso de la interfaz](03-manual-login.md)**: recorrido paso a paso por cada
   pantalla, con capturas anotadas y descripción de sus componentes.
4. **[Validaciones y mensajes de error](07-validaciones.md)**: qué significan los avisos
   en rojo y cómo resolverlos.
5. **[Preguntas frecuentes](08-faq.md)**: solución a los problemas típicos de ejecución.
6. **[Información técnica](09-arquitectura.md)**: estructura de ficheros, patrón MVC,
   estilos CSS y modelo de datos.

{% hint style="warning" %}
**Versión documentada:** DrClick 1.0 (`dam.bartosz.karallus:DrClick:1.0-SNAPSHOT`).
Las capturas de pantalla se han tomado de la aplicación real en ejecución con **JDK 21+
y JavaFX 21.0.6**.
{% endhint %}
