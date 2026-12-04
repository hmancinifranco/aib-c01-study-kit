# AIB-C01 Quick Ramp-up · AWS Certified AI Business Strategist

Kit de estudio **no oficial** para el examen **AWS Certified AI Business Strategist (AIB-C01)**. Reúne en un solo lugar una app web de estudio, una guía visual en PDF, 147 flashcards, 18 escenarios de práctica y un podcast corto en inglés.

> *Unofficial study kit for the AWS Certified AI Business Strategist (AIB-C01) exam. Study material is in Spanish; the audio episodes are in plain English.*

## Cómo usarlo

- **En línea**: si el repositorio tiene GitHub Pages activo, abre la página del repositorio.
- **Sin conexión**: descarga el repositorio y abre `index.html` en tu navegador. No hay que instalar nada.

La app guarda tu progreso en tu navegador: rutas, tarjetas y práctica. Para continuar en otro equipo, usa *Exportar progreso* en la sección Recursos.

## Qué incluye

| Recurso | Para qué sirve |
|---|---|
| [App de estudio](index.html) | Seis secciones: Ruta, Frameworks, Flashcards, Práctica, Día del examen y Recursos. |
| [Guía visual y flashcards (PDF)](pdf/aib-c01-guia-visual-y-flashcards.pdf) | 14 páginas horizontales para imprimir: el examen en una hoja, cómo leer las preguntas, frameworks, tarjetas por dominio y 20 reglas. |
| [Podcast en inglés](audio/) | 4 episodios cortos (unos 23 minutos en total) en inglés sencillo, con preguntas de repaso activo. |
| [Datos abiertos](data/) | Tarjetas, escenarios y rutas en JSON, para importarlos en Anki u otra herramienta. |

### Secciones de la app

1. **Ruta**: dos rutas de estudio con pasos que marcas a medida que avanzas, más las cifras del examen y el peso de cada dominio.
2. **Frameworks**: CAF-AI (6 perspectivas, 4 capacidades nuevas, fases con sus señales, flywheel), Well-Architected Generative AI Lens y Machine Learning Lens (ciclos de vida, escalera de personalización, RAG o fine-tuning), las 8 dimensiones de Responsible AI, servicios a nivel negocio y build, buy o partner.
3. **Flashcards**: 147 tarjetas con repaso espaciado de 5 niveles, orden inteligente (primero lo que menos sabes y lo que más pesa), filtros por mazo y tipo, atajos de teclado y búsqueda.
4. **Práctica**: 18 escenarios originales con corrección inmediata, explicación de cada opción y puntaje por dominio.
5. **Día del examen**: método de lectura en 4 pasos, calificadores (FIRST, MOST, BEST), 7 tipos de distractor, 20 reglas, logística y el podcast.
6. **Recursos**: descargas, fuentes oficiales y exportación del progreso.

## Dos rutas de estudio

### Ruta rápida con este kit (3 días + día del examen)

1. **Día 1**: el examen en una hoja, CAF-AI, lenses y Responsible AI; flashcards del Dominio 2.
2. **Día 2**: flashcards de los Dominios 1, 3 y 4, y los 18 escenarios de práctica.
3. **Día 3**: [Official Pretest de AWS Skill Builder](https://skillbuilder.aws/learn/4RWJPR43TB/official-pretest-aws-certified-ai-business-strategist-aibc01--english/95NK9BHSXT) como si fuera el examen, revisión de sus explicaciones y repaso de las tarjetas que fallaste.
4. **Día del examen**: episodios 2 y 4 del podcast, las 20 reglas e identificaciones listas.

### Ruta oficial: Exam Prep Plan de AWS Skill Builder

El [Exam Prep Plan oficial para AIB-C01](https://skillbuilder.aws/learning-plan/B8J6KKJ45C/exam-prep-plan--aws-certified-ai-business-strategist-aibc01--english/KQ8WMK8CTE) organiza la preparación por dominio. En esta ruta el kit funciona como complemento:

1. **Diagnóstico**: inscribirte en el plan, leer la [guía oficial del examen](https://docs.aws.amazon.com/aws-certification/latest/ai-business-strategist-01/ai-business-strategist-01.html) y hacer el Official Practice Question Set (20 preguntas).
2. **Estudiar por dominio**: recorrer el material de revisión del plan para cada dominio, fijarlo con las flashcards del kit y repasar los frameworks.
3. **Practicar**: reforzar en el plan los dominios donde fallaste y resolver los escenarios del kit.
4. **Validar y rendir**: [Official Pretest](https://skillbuilder.aws/learn/4RWJPR43TB/official-pretest-aws-certified-ai-business-strategist-aibc01--english/95NK9BHSXT), repaso en modo revisión, extensión ESL +30 si aplica y la sección Día del examen.

Necesitas una cuenta de AWS Skill Builder; parte del contenido del plan puede requerir una suscripción paga.

## Datos del examen

- **85 preguntas**: multiple choice (1 correcta y 3 distractores) y multiple response (2 o más correctas entre 5 o más opciones, sin crédito parcial).
- **Duración de la cita: 170 minutos.**
- **Extensión ESL +30**: 30 minutos más si el inglés no es tu lengua materna y rindes en inglés. Se pide **una sola vez y antes de reservar**, y aplica a todos tus exámenes futuros:
  1. Entra a [aws.training/Certification](https://aws.training/Certification).
  2. *Go to your Account* → *Request Exam Accommodations* → *Request Accommodation*.
  3. En *Accommodation Type* elige **ESL +30 MINUTES** y selecciona *Create*.
- **Puntaje**: escala de 100 a 1.000; se aprueba con 700. El modelo es compensatorio: se aprueba por el total, no por dominio. No hay penalización por adivinar.
- **Pesos**: D1 24 %, D2 28 %, D3 24 %, D4 24 %.

## Cómo leer las preguntas

- **Lee primero la última oración.** Ahí está el calificador: *FIRST*, *MOST cost-effective*, *BEST*, *Select TWO*.
- **Busca la restricción que decide**: presupuesto, plazo, falta de skills, regulación, datos sin preparar o alto impacto.
- **Elimina los distractores** antes de comparar. Los más comunes: la respuesta del ingeniero, el orden equivocado, una opción verdadera que no responde la pregunta, la inacción, el sunk cost, la solución sobredimensionada y la gobernanza al final.
- **Fases del CAF-AI**: ubica la fase por la evidencia del escenario. Si una unidad de negocio tiene un caso en producción con gobernanza y las demás están en POC, la organización está en **Launch**, no en Scale.

## Contenido

### Episodios de audio

| Episodio | Duración | Guion |
|---|---|---|
| [Domain 1 · AI Fundamentals and Literacy](audio/01-domain1-ai-fundamentals.mp3) | 4:19 | [guion](audio/scripts/01-domain1-ai-fundamentals.md) |
| [Domain 2 · AI Strategy and Business Value Creation](audio/02-domain2-strategy-business-value.mp3) | 6:15 | [guion](audio/scripts/02-domain2-strategy-business-value.md) |
| [Domain 3 · AI Governance and Responsible AI Leadership](audio/03-domain3-governance-responsible-ai.mp3) | 5:05 | [guion](audio/scripts/03-domain3-governance-responsible-ai.md) |
| [Domain 4 · Readiness, Transformation and CAF-AI](audio/04-domain4-readiness-transformation-caf-ai.mp3) | 7:01 | [guion](audio/scripts/04-domain4-readiness-transformation-caf-ai.md) |

### Tarjetas por mazo

| Mazo | Tarjetas |
|---|---|
| Formato y estrategia de examen | 14 |
| D1 · AI Fundamentals and Literacy | 21 |
| D2 · AI Strategy and Business Value | 26 |
| D3 · AI Governance and Responsible AI | 16 |
| D4 · Readiness, Leadership and Transformation | 17 |
| AWS CAF for AI | 24 |
| Well-Architected GenAI y ML Lens | 12 |
| Responsible AI (dimensiones y controles) | 9 |
| Servicios AWS a nivel negocio | 8 |

## Estructura del repositorio

```
.
├── index.html            app de estudio (funciona sin conexión)
├── LICENSE               MIT No Attribution
├── pdf/                  guía visual y flashcards para imprimir
├── audio/                4 episodios MP3 y sus guiones
└── data/
    ├── flashcards.json   tarjetas con su fuente
    ├── practice.json     escenarios con la explicación de cada opción
    └── study-paths.json  las dos rutas de estudio
```

### Publicar con GitHub Pages

En el repositorio: *Settings* → *Pages* → *Build and deployment* → *Deploy from a branch*, rama `main`, carpeta `/ (root)`. El archivo `.nojekyll` ya está incluido.

## Fuentes

El contenido se basa en documentación pública de AWS:

- [Guía oficial del examen AIB-C01](https://docs.aws.amazon.com/aws-certification/latest/ai-business-strategist-01/ai-business-strategist-01.html) y [página de la certificación](https://aws.amazon.com/certification/certified-ai-business-strategist/)
- [Exam Prep Plan AIB-C01](https://skillbuilder.aws/learning-plan/B8J6KKJ45C/exam-prep-plan--aws-certified-ai-business-strategist-aibc01--english/KQ8WMK8CTE) y [Official Pretest](https://skillbuilder.aws/learn/4RWJPR43TB/official-pretest-aws-certified-ai-business-strategist-aibc01--english/95NK9BHSXT) en AWS Skill Builder
- [AWS Cloud Adoption Framework for AI, ML, and Generative AI](https://docs.aws.amazon.com/whitepapers/latest/aws-caf-for-ai/aws-caf-for-ai.html)
- [Well-Architected Generative AI Lens](https://docs.aws.amazon.com/wellarchitected/latest/generative-ai-lens/generative-ai-lens.html) y [Machine Learning Lens](https://docs.aws.amazon.com/wellarchitected/latest/machine-learning-lens/machine-learning-lens.html)
- [AWS Responsible AI](https://aws.amazon.com/ai/responsible-ai/)
- [Políticas antes del examen](https://aws.amazon.com/certification/policies/before-testing/) y [del día del examen](https://aws.amazon.com/certification/policies/during-testing/)

Algunas reglas de negocio vienen de experiencias de candidatos publicadas en AWS Builders. Cada tarjeta indica su fuente. Los pesos de los Dominios 2 a 4 provienen de fuentes secundarias.

## Aviso

Este material **no es oficial**: no está afiliado a Amazon Web Services ni avalado por AWS. **No contiene preguntas reales del examen**; los escenarios son de práctica y están escritos a partir de la documentación pública. AWS, Amazon Bedrock, Amazon SageMaker y los demás nombres de servicios son marcas de Amazon.com, Inc. o sus afiliadas. Los audios se generaron con voces sintéticas.

Este es un proyecto personal del autor, realizado a título individual. Las opiniones y el contenido son propios y no representan la posición de Amazon Web Services ni de Amazon.com, Inc.; el autor no habla en nombre de AWS. No incluye información confidencial ni interna de AWS. Para información oficial y vigente, consulta la [guía del examen](https://docs.aws.amazon.com/aws-certification/latest/ai-business-strategist-01/ai-business-strategist-01.html) y la documentación de AWS.

*Personal project by the author, in an individual capacity. Views and content are the author's own and do not represent AWS or Amazon.com, Inc. Not an official AWS spokesperson. No confidential or internal AWS information is included.*

## Autor

Hugo Mancini · AWS Certified AI Business Strategist

## Licencia

[MIT No Attribution (MIT-0)](LICENSE). Puedes usar, copiar, modificar y redistribuir el kit sin necesidad de dar crédito.

La licencia cubre el contenido propio del kit (app, textos, tarjetas, escenarios, guiones, audios y PDF). No se extiende a las marcas de AWS ni a la documentación de AWS enlazada, que siguen sujetas a sus propios términos.
