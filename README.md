# paper-summarizer

Skill para resumir papers académicos y técnicos —ciencia actuarial, reserving no vida (ASTIN, CAS, Variance, SOA, IAA) y ML/IA (arXiv)— en un documento por niveles:

1. **Referencia y TL;DR** — el problema, qué hacen y el resultado principal en tres frases.
2. **Ideas clave y veredicto** — qué recordar y si merece la pena leerlo entero.
3. **Detalle técnico** — motivación, método con las ecuaciones clave y sus supuestos, datos y resultados citando tabla o sección.
4. **Valoración crítica** — limitaciones que reconocen los autores, separadas de una valoración propia con preguntas específicas de reserving y de ML.
5. **Cómo replicarlo** — datos, código, pasos, detalles no especificados en el paper y esfuerzo estimado.

El resumen se escribe en el idioma del paper. Las cifras se toman del propio paper y lo que no aparece se marca como no especificado.

## Uso

La carpeta raíz del repositorio es la skill (`SKILL.md`). Para instalarla, descarga el repositorio como ZIP o cópialo en tu carpeta de skills.

Ejemplos de petición:

- `Resúmeme este paper: https://arxiv.org/abs/1804.09253`
- `¿Me haces un resumen del paper de Mack de 1993 sobre el error estándar del chain ladder?`
- `Léete este PDF y dime si merece la pena`
