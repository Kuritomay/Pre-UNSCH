# Generar flashcards exportables a Anki

Convierte estas notas en flashcards de recuperación activa.

Genera como máximo 15 tarjetas de alto valor.

## Criterio

Prioriza:

- conceptos fundamentales;
- fórmulas;
- condiciones de uso;
- reconocimiento de problemas;
- procedimientos;
- comparaciones;
- errores frecuentes.

No conviertas cada oración en una tarjeta.

No crees tarjetas sobre contenido marcado como:

`[INCOMPLETO]`

`[ILEGIBLE]`

`[DUDOSO]`

`[CONTEXTO FALTANTE]`

## Diseño

Cada tarjeta debe comprobar principalmente una idea.

El frente debe obligarme a producir la respuesta de memoria.

En Matemática y Física prioriza:

- ¿Qué señales indican qué procedimiento usar?
- ¿Cuándo se aplica esta fórmula?
- ¿Cómo reconstruyes esta fórmula?
- ¿Qué condición debes comprobar?
- ¿Qué error debes evitar?

## MathJax para Anki

IMPORTANTE:

GitHub usa:

`$...$`

Anki debe usar:

`\(...\)`

Para bloque:

`\[...\]`

Convertir correctamente el LaTeX cuando se exporten las tarjetas.

## Salida

Generar primero una vista humana para revisión.

Después generar TSV importable en Anki.

Campos:

```text
Front	Back	Tags	Type	Priority	Source
```

Separar los campos mediante TAB REAL.

Una tarjeta por línea.

No utilizar una tabla Markdown para la exportación.

Si una respuesta necesita varias líneas, usar:

`<br>`

## Tags

Usar jerarquía:

`curso::tema`

y añadir cuando tenga sentido:

`subtema formula concepto procedimiento error`

Ejemplo:

`fisica::cinematica mru formula`

## Reconstrucción global

Después de las tarjetas crear exactamente 3 preguntas grandes que conecten varias ideas.

Estas preguntas NO forman parte automáticamente del TSV.
