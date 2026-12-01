# Conclusiones y trabajo futuro

## Qué se ha conseguido

DrClick cubre el flujo completo de **pedir una cita médica** con una interfaz JavaFX
coherente, documentada y lista para distribuir:

* **Cuatro pantallas** con un diseño común (misma paleta, mismos botones, mismo tamaño de
  ventana), construidas con FXML y estilizadas con CSS.
* **Navegación centralizada** en `Navegacion`, sin ventanas adicionales.
* **Validaciones** con mensajes claros en la propia pantalla y controles que impiden
  introducir datos incorrectos.
* **Documentación publicada en GitBook** con capturas anotadas, tablas de componentes,
  guía de instalación y resolución de incidencias.
* **Empaquetado** en un `.jar` y en un `.exe` nativo con icono propio mediante Launch4j.

## Dificultades encontradas y cómo se resolvieron

| Dificultad | Solución aplicada |
| --- | --- |
| Generar un calendario «de verdad» sin usar librerías externas | `GridPane` de 7 columnas construido por código a partir de `YearMonth`, con 42 celdas y desplazamiento del primer día |
| Mantener el diseño idéntico en todas las pantallas | Tamaño fijo 412 × 892, `AnchorPane` con anclajes y una hoja `app.css` compartida |
| Evitar horas imposibles (`999`, `-5`, letras) | `TextFormatter` con expresión regular `\d{0,2}` + validación de rangos al confirmar |
| Selector de especialidades que se saliera de la ventana | `ContextMenu` que se abre hacia arriba cuando hay más de cuatro opciones |
| Mostrar el médico como vectorial sin imágenes pesadas | `SVGPath` y utilidad `SvgLoader` |

## Limitaciones conocidas de esta versión

{% hint style="warning" %}
Estas limitaciones están documentadas a propósito: son el punto de partida de las mejoras.
{% endhint %}

1. **No hay autenticación real**: cualquier usuario y contraseña no vacíos son aceptados.
2. **No hay persistencia**: al cerrar la aplicación se pierden las citas.
3. **La confirmación no muestra el resumen** de la cita (profesional, fecha y hora); solo
   guarda esos datos en el objeto `Cita` y en el texto accesible.
4. **El calendario permite fechas pasadas** y no distingue fines de semana ni festivos.
5. **No hay manera de volver al login** desde la interfaz (falta un botón de cerrar
   sesión).
6. **Ventana no redimensionable**: en pantallas pequeñas puede requerir ajustar la escala.

## Mejoras propuestas

| Mejora | Descripción |
| --- | --- |
| Persistencia | Guardar las citas en JSON o SQLite en `%APPDATA%\DrClick` |
| Resumen de la cita | Mostrar en la pantalla final el profesional, la fecha y la hora elegidos |
| Historial | Pantalla con las citas del usuario y opción de cancelarlas |
| Validación de fechas | Deshabilitar días pasados y festivos |
| Autenticación | Usuarios con contraseña cifrada (hash) y cierre de sesión |
| Responsive | Redimensionar la ventana y usar `BorderPane`/`VBox` en lugar de anclajes fijos |
| Idiomas | Ficheros `ResourceBundle` para traducir la interfaz |
| Accesibilidad | Revisar contraste, añadir `accessibleRole` y probar con lector de pantalla |

## Aprendizajes

* Separar **vista (FXML)**, **estilo (CSS)** y **lógica (controlador)** simplifica mucho
  los cambios: modificar un color o un texto no obliga a tocar el código Java.
* Los **mensajes de error visibles y cercanos** al control que falla mejoran la experiencia
  y evitan que el usuario se sienta perdido.
* Documentar con **capturas anotadas** obliga a recorrer la aplicación como lo haría un
  usuario real y detectar incoherencias de diseño.
* Herramientas como **GitBook** permiten publicar el manual como un sitio web navegable y
  actualizarlo con el mismo repositorio Git del proyecto.

{% hint style="success" %}
**DrClick 1.0** queda documentada y empaquetada como parte de la Actividad 6 del módulo
*Desarrollo de Interfaces* (Ciclo Formativo de Grado Superior en Desarrollo de
Aplicaciones Multiplataforma).
{% endhint %}
