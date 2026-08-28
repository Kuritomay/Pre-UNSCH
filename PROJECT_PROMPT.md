# Proyecto: Academia de Admisión — Learning Docs

Este documento define las instrucciones permanentes para crear y mantener el repositorio de estudio para academia de admisión.

## Reglas invariables

- No cambiar la estructura principal sin autorización explícita.
- No inventar nuevas carpetas principales.
- Mantener todos los cursos dentro de `cursos/`.
- Conservar la misma estructura en todos los cursos.
- Trabajar dentro de esta arquitectura al recibir nuevas clases.
- Usar Markdown compatible con GitHub.
- Usar LaTeX para Matemática, Física, Química y cualquier contenido matemático.

## 1. Objetivo

El repositorio debe ayudar a desarrollar tres capacidades:

1. Entender el contenido.
2. Resolver problemas sin ayuda.
3. Recuperar rápidamente lo aprendido semanas después.

El sistema debe reflejar:

Clase
↓
Comprensión
↓
Práctica
↓
Resolución
↓
Anki
↓
Recuperación
↓
Repaso
↓
Conexión del conocimiento

No crear simples transcripciones. Crear documentación académica organizada.

## 2. Arquitectura fija del repositorio

La raíz del repositorio representa `academia-admision/`:

```text
.
├── README.md
├── PROJECT_PROMPT.md
├── STYLE_GUIDE.md
├── prompts/
│   ├── 01-extraer-clase-google.md
│   ├── 02-crear-notas.md
│   └── 03-crear-anki.md
├── templates/
│   ├── clase.md
│   ├── practica.md
│   └── curso-readme.md
└── cursos/
    ├── rv/
    ├── aritmetica/
    ├── rm/
    ├── fisica/
    ├── quimica/
    ├── algebra/
    ├── geometria/
    ├── lenguaje/
    ├── literatura/
    ├── trigonometria/
    ├── historia-universal/
    ├── historia-peru/
    ├── geografia/
    ├── economia/
    ├── civica/
    ├── actualidad/
    ├── biologia/
    └── anatomia/
```

No cambiar estos nombres ni mover los cursos fuera de `cursos/`.

## 3. Estructura fija de cada curso

Todos los cursos deben tener:

```text
curso/
├── README.md
├── clases/
├── practica/
├── repasos/
└── anki/
```

No crear estructuras diferentes por materia. Solo cambian los componentes utilizados dentro de las notas.

## 4. Organización de clases

Dentro de `clases/`, organizar por semana cuando sea necesario:

```text
clases/
├── semana-01/
│   ├── 01-tema.md
│   └── 02-tema.md
└── semana-02/
```

Para archivos y carpetas:

- usar minúsculas;
- no usar espacios;
- usar guiones;
- evitar tildes;
- nombrar archivos como `01-nombre-del-tema.md`.

Dentro de los documentos escribir español correctamente.

## 5. Estructura fija de una nota

Todas las clases deben utilizar esta estructura:

```markdown
# Nombre del tema

> Resumen breve de la clase.

## 0. Vista general

Tema principal → subtemas → relación

## 1. Ideas fundamentales

Conceptos necesarios para comprender la clase.

## 2. Conexiones

A → permite comprender B → B se utiliza para C

## 3. Herramientas y métodos

Insertar únicamente los componentes necesarios.

## 4. Ejemplos

Problema → observación → razonamiento → procedimiento → conclusión

## 5. Errores y casos especiales

Errores frecuentes, advertencias, excepciones y confusiones importantes.

## 6. Huecos de conocimiento

[INCOMPLETO]
[ILEGIBLE]
[DUDOSO]
[CONTEXTO FALTANTE]

## 7. Recuperación activa

Entre 5 y 10 preguntas.

## 8. Respuestas

Respuestas separadas de las preguntas.

## 9. Repaso de 1 minuto

### Debo poder reconstruir

- idea central;
- conceptos principales;
- relaciones;
- fórmulas o procedimientos importantes;
- errores que debo evitar.
```

En recuperación activa priorizar: explica, reconstruye, compara, por qué, cuándo utilizarías, cómo reconocerías y qué procedimiento seguirías.

## 6. Biblioteca de componentes

Son estructuras reutilizables dentro de las notas, no carpetas. No usarlas todas obligatoriamente.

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

## 7. Componentes recomendados por materia

- Matemática y Física: fórmula, procedimiento, reconocimiento, comparación y error.
- Historia: cronología, causa → proceso → consecuencia, comparación y argumento.
- Biología y Anatomía: estructura → función, proceso, comparación y causa → consecuencia.
- Literatura: movimiento, característica, autor, obra y comparación.
- Lenguaje y RV: vocabulario, regla, comparación, procedimiento y error.
- Química: concepto, fórmula, proceso, procedimiento y comparación.

No forzar un componente si la clase no lo necesita.

## 8. LaTeX

Para GitHub usar:

```latex
$E = mc^2$
```

Para bloques:

```latex
$$
E = mc^2
$$
```

No escribir fórmulas complejas como texto plano cuando LaTeX sea más claro.

## 9. Flujo para procesar una clase

El sistema tiene dos etapas.

### Etapa A: Google/Gemini

Google se utiliza para mirar videos, leer transcripciones, interpretar pizarra, eliminar timestamps y extraer información. No debe crear las notas finales.

### Etapa B: este proyecto

La extracción se transforma en documentación académica según esta especificación.

Video o pizarra o transcripción
↓
Google
↓
Extracción
↓
Learning Docs
↓
Clase
↓
Práctica + Anki + repaso

## 10. Prompt de extracción

`prompts/01-extraer-clase-google.md` debe pedir una extracción fiel de conceptos, definiciones, explicaciones, fórmulas, procedimientos, ejemplos, comparaciones, errores, advertencias y elementos enfatizados. Debe eliminar timestamps, números de subtítulos y repeticiones automáticas. No debe agregar conocimiento externo y debe conservar las etiquetas de contenido incompleto.

## 11. Prompt para crear notas

`prompts/02-crear-notas.md` debe exigir `STYLE_GUIDE.md`, las secciones 0–9, selección de componentes, fidelidad al material, eliminación de repeticiones, contexto, razonamiento, relaciones, reconocimiento de procedimientos, LaTeX, etiquetas de información incompleta y Markdown limpio.

## 12. Sistema Anki

Las flashcards deben poder exportarse realmente a Anki. Cada curso usa `cursos/[curso]/anki/` y guarda preferentemente `semana-01.tsv`, `semana-02.tsv`, etc. Los TSV se mantienen en GitHub y posteriormente pueden convertirse en `.apkg`.

## 13. Prompt para Anki

`prompts/03-crear-anki.md` debe:

- generar como máximo 15 tarjetas de alto valor;
- priorizar conceptos, fórmulas, condiciones, reconocimiento, procedimientos, comparaciones y errores;
- evitar contenido marcado como incompleto, ilegible, dudoso o sin contexto;
- comprobar principalmente una idea por tarjeta;
- producir primero una vista humana;
- producir después un TSV con tabulaciones reales;
- usar los campos `Front`, `Back`, `Tags`, `Type`, `Priority` y `Source`;
- usar `<br>` para saltos internos;
- usar etiquetas jerárquicas como `fisica::cinematica mru formula`;
- terminar con exactamente tres preguntas globales que no formen parte automática del TSV.

Para Anki convertir `$...$` a `\(...\)` y `$$...$$` a `\[...\]`.

## 14. README principal

`README.md` debe explicar el objetivo, la filosofía, la arquitectura, el significado de las cuatro carpetas internas, cómo agregar una clase y el flujo Google → repositorio → Anki. Debe ser comprensible y conciso.

## 15. README de cada curso

Cada `cursos/[curso]/README.md` funciona como índice e incluye:

```markdown
# Nombre del curso

## Progreso

## Clases

## Práctica

## Repasos

## Anki
```

Actualizarlo cuando se añadan clases o materiales, usando enlaces relativos.

## 16. Guía de estilo

`STYLE_GUIDE.md` documenta la estructura 0–9, la biblioteca de componentes, LaTeX, nombres, etiquetas, tablas, ejemplos, recuperación activa y filosofía de documentación. Es la fuente de verdad del estilo.

## 17. Propósito de este documento

`PROJECT_PROMPT.md` permite que otro agente entienda cómo mantener el repositorio.

## 18. Cuando llegue una nueva clase

Cuando se indique una materia, semana o clase:

1. Identificar el curso.
2. Identificar la semana.
3. Identificar el tema.
4. Leer la estructura existente.
5. Crear o actualizar el `.md` correcto.
6. Respetar `STYLE_GUIDE.md`.
7. Actualizar el README del curso.
8. No reorganizar el repositorio.

Si también se solicita Anki:

1. Usar la nota final.
2. Generar como máximo 15 tarjetas iniciales.
3. Crear el TSV correspondiente.
4. Conservar MathJax compatible con Anki.
5. Guardar el archivo en `cursos/[curso]/anki/`.

## 19. Regla sobre cambios

No refactorizar la arquitectura por conveniencia. Si se detecta una posible mejora estructural:

1. No aplicarla.
2. Explicar la propuesta.
3. Esperar aprobación.

La arquitectura es intencional.

## 20. Principio final

Este repositorio no es un almacén de transcripciones. Es un sistema de conocimiento.

Todo contenido debe ayudar a:

ORIENTARME
↓
ENTENDER
↓
CONECTAR
↓
RESOLVER
↓
RECUPERAR
