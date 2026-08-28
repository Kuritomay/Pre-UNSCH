# Guía de estilo

Este documento es la fuente de verdad para redactar y mantener el repositorio.

## Filosofía de documentación

Una nota no es una transcripción. Debe ayudar a:

ORIENTARME
↓
ENTENDER
↓
CONECTAR
↓
RESOLVER
↓
RECUPERAR

Eliminar repeticiones sin perder contexto, priorizar el razonamiento y no inventar información ausente.

## Estructura obligatoria de una clase

Todas las notas de clase usan las secciones `0` a `9` en este orden.

### 0. Vista general

Presentar el mapa antes de los detalles:

Tema principal → subtemas → relación

### 1. Ideas fundamentales

Explicar los conceptos necesarios para comprender la clase.

### 2. Conexiones

Mostrar cómo se relacionan las ideas:

A → permite comprender B → B se utiliza para C

### 3. Herramientas y métodos

Incluir únicamente los componentes necesarios de la biblioteca: concepto, fórmula, procedimiento, comparación, causa-proceso-consecuencia, cronología, estructura-función, argumento, vocabulario o error.

### 4. Ejemplos

Desarrollar cada ejemplo con el flujo:

Problema → observación → razonamiento → procedimiento → conclusión

No presentar una respuesta sin explicar cómo se obtiene.

### 5. Errores y casos especiales

Registrar errores frecuentes, advertencias, excepciones y confusiones importantes.

### 6. Huecos de conocimiento

Conservar explícitamente la información faltante. No completarla mediante suposiciones.

### 7. Recuperación activa

Crear entre 5 y 10 preguntas que obliguen a producir la respuesta. Priorizar: explica, reconstruye, compara, por qué, cuándo utilizarías, cómo reconocerías y qué procedimiento seguirías.

### 8. Respuestas

Separar las respuestas de las preguntas. Deben permitir comprobar el razonamiento, no solo el resultado final.

### 9. Repaso de 1 minuto

Incluir `### Debo poder reconstruir` y una lista con:

- idea central;
- conceptos principales;
- relaciones;
- fórmulas o procedimientos importantes;
- errores que debo evitar.

## Biblioteca de componentes

Los componentes son estructuras reutilizables dentro de las notas. No son carpetas y no deben utilizarse todos obligatoriamente.

### Concepto

```markdown
### Nombre

- **Qué es:**
- **Idea intuitiva:**
- **Para qué sirve:**
- **Se relaciona con:**
```

### Fórmula

```markdown
### Nombre

$$
formula
$$

- **Representa:**
- **Variables:**
- **Condiciones:**
- **Cuándo usarla:**
- **Señales del problema:**
- **Relación con otras fórmulas:**
```

### Procedimiento

```markdown
### Nombre

**Reconocer cuando →**

**Pasos →**

1. ...
2. ...
3. ...

**Por qué funciona →**

**Error típico →**
```

### Comparación

```markdown
| Aspecto | A | B |
|---|---|---|
| Definición | | |
| Característica | | |
| Diferencia | | |
```

### Causa → proceso → consecuencia

```markdown
**Causa →**

**Proceso →**

**Consecuencia →**
```

### Cronología

```text
Evento A
↓
Evento B
↓
Evento C
```

### Estructura → función

```markdown
**Estructura →**

**Función →**

**Cómo cumple la función →**

**Relación →**
```

### Argumento

```markdown
**Afirmación →**

**Evidencia →**

**Razonamiento →**

**Conclusión →**
```

### Vocabulario

```markdown
**Término →**

**Significado →**

**Contexto →**

**Contraste →**
```

### Error

```markdown
> **Error frecuente:** ...

**Por qué ocurre:**

**Principio correcto:**

**Cómo detectarlo:**
```

## Componentes recomendados por materia

- Matemática y Física: fórmula, procedimiento, reconocimiento, comparación y error.
- Historia: cronología, causa → proceso → consecuencia, comparación y argumento.
- Biología y Anatomía: estructura → función, proceso, comparación y causa → consecuencia.
- Literatura: movimiento, característica, autor, obra y comparación.
- Lenguaje y RV: vocabulario, regla, comparación, procedimiento y error.
- Química: concepto, fórmula, proceso, procedimiento y comparación.

Estas recomendaciones no cambian la estructura general. No forzar un componente si la clase no lo necesita.

## LaTeX

En GitHub usar `$...$` para expresiones en línea:

```latex
$E = mc^2$
```

Usar `$$...$$` para bloques:

```latex
$$
E = mc^2
$$
```

No escribir fórmulas complejas como texto plano cuando LaTeX sea más claro.

En archivos TSV para Anki convertir las expresiones en línea a `\(...\)` y los bloques a `\[...\]`.

## Convenciones de nombres

- Usar minúsculas.
- No usar espacios; usar guiones.
- Evitar tildes en nombres de archivos y carpetas.
- Nombrar clases como `01-nombre-del-tema.md`.
- Organizar semanas como `semana-01/`, `semana-02/`, etc.
- Escribir el contenido de los documentos en español correcto, con tildes.
- Mantener todos los cursos dentro de `cursos/`.

## Contenido incompleto

Usar exactamente estas etiquetas:

- `[INCOMPLETO]`: el material no contiene toda la información necesaria.
- `[ILEGIBLE]`: una parte visual o escrita no puede interpretarse.
- `[DUDOSO]`: la interpretación no es segura.
- `[CONTEXTO FALTANTE]`: falta información previa o posterior para comprender el fragmento.

No crear preguntas Anki sobre contenido marcado con estas etiquetas.

## Tablas

- Usar tablas solo para comparar información con criterios comunes.
- Mantener encabezados claros y celdas concisas.
- No usar tablas para explicar razonamientos extensos.
- No usar una tabla Markdown como exportación TSV de Anki.

## Ejemplos

- Presentar el problema antes de resolverlo.
- Señalar los datos o rasgos que permiten reconocer el método.
- Explicar el razonamiento y el procedimiento.
- Concluir interpretando el resultado.
- Usar LaTeX cuando exista contenido matemático.

## Recuperación activa

- Crear entre 5 y 10 preguntas por nota.
- Evaluar comprensión, reconstrucción, comparación, reconocimiento y elección de métodos.
- Evitar preguntas que solo copien una oración de la nota.
- Mantener las respuestas en la sección 8.
- Para Anki, generar como máximo 15 tarjetas iniciales de alto valor.
- Cada tarjeta debe comprobar principalmente una idea.
