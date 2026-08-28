# Academia de Admisión — Learning Docs

Repositorio de estudio para transformar clases de academia de admisión en documentación académica comprensible, práctica y recuperable.

## Objetivo

Cada material debe ayudar a desarrollar tres capacidades:

1. Entender el contenido.
2. Resolver problemas sin ayuda.
3. Recuperar rápidamente lo aprendido semanas después.

El flujo de aprendizaje es:

Clase → comprensión → práctica → resolución → Anki → recuperación → repaso → conexión del conocimiento

Este repositorio no almacena simples transcripciones. Organiza el conocimiento para **orientar, entender, conectar, resolver y recuperar**.

## Arquitectura

```text
.
├── README.md
├── PROJECT_PROMPT.md
├── STYLE_GUIDE.md
├── prompts/
├── templates/
└── cursos/
```

Todos los cursos viven dentro de `cursos/` y mantienen la misma estructura:

```text
cursos/[curso]/
├── README.md
├── clases/
├── practica/
├── repasos/
└── anki/
```

- `clases/`: notas finales organizadas por semana y tema.
- `practica/`: ejercicios destinados a aplicar lo aprendido y resolver sin ayuda.
- `repasos/`: materiales breves para reconstruir y conectar conocimientos.
- `anki/`: archivos TSV importables en Anki, normalmente uno por semana.

## Cómo agregar una clase

1. Identificar el curso, la semana y el tema.
2. Extraer fielmente el contenido con `prompts/01-extraer-clase-google.md`.
3. Crear la nota con `prompts/02-crear-notas.md` y `templates/clase.md`.
4. Guardarla como `cursos/[curso]/clases/semana-[NN]/[NN]-nombre-del-tema.md`.
5. Actualizar el índice `README.md` del curso.
6. Añadir práctica, repaso o Anki cuando corresponda.

## Flujo de trabajo

Video, pizarra o transcripción
↓
Google/Gemini extrae la información presentada
↓
Learning Docs crea la documentación académica
↓
Nota de clase + práctica + repaso
↓
Anki y recuperación activa

Consulta [`STYLE_GUIDE.md`](STYLE_GUIDE.md) antes de redactar contenido y [`PROJECT_PROMPT.md`](PROJECT_PROMPT.md) para conocer las reglas permanentes del proyecto.
