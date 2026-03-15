# Roadmap (nivel doctorado): de calculo a investigacion publicable en IA

Este roadmap esta pensado para llegar a un nivel en el que puedas:

- Leer papers teoricos (ML/matematicas/fisica) sin perderte en prerequisitos.
- Producir resultados (lemas, proposiciones, bounds, contraejemplos, identifiability) con escritura matematica correcta.
- Especializarte en (1) fisica del aprendizaje y/o (2) knowledge graphs / KB completion, sin perder base comun.

## Como usar este repo

1. Empieza por `index.md` y revisa la lista de fases.
2. Entra a una fase `phases/Pnn-*/syllabus.md` y recorre su `topic-map.md`.
3. Cada topico se materializa como `topics/<topic_slug>.md` usando `templates/topic.md`.

## Convenciones

- Fase: `P01`, `P02`, ...
- Topico: `P01.T01` (fase 1, topico 1) con slug estable (ej: `p01t01-limites`).
- Tracks:
  - Base: comun para todo.
  - PH: fisica del aprendizaje.
  - KG: knowledge graphs / KB completion.
  - Research: rampa a publicar.

## Hitos (criterios de "listo para investigar")

H1 (lectura autonoma):
- Puedes leer un paper teorico y reconstruir las definiciones y el setup formal sin ayuda.
- Puedes verificar cada paso de una prueba (o aislar el gap) y proponer un fix.

H2 (contribucion):
- Puedes formular una pregunta matematica precisa (setup, supuestos, objetivo).
- Puedes producir al menos un resultado nuevo (bound, equivalencia, contraejemplo, teorema de expresividad, identifiability).

H3 (envio):
- Puedes escribir un manuscrito autocontenido (notacion, lemas, pruebas, discusion) y defender el aporte.

## Fases

### Etapa A (fundamentos para rigor) [Base]

- Nota: P01 y P02 son fundamentos paralelos. Si ya dominas algebra lineal (normas, subespacios, espectral basico), puedes saltar P02 y seguir con P03.
- Si no la dominas, idealmente haz P02 antes o en paralelo a P01.

- P01 Calculo universitario: `phases/P01-calculo-uni/syllabus.md`
- P02 Algebra lineal: `phases/P02-algebra-lineal/syllabus.md`
- P03 Analisis real: `phases/P03-analisis-real/syllabus.md`
- P04 Medida e integracion (Lebesgue): `phases/P04-medida-lebesgue/syllabus.md`
- P05 Probabilidad medida-teorica: `phases/P05-probabilidad-medida/syllabus.md`
- P06 Estadistica matematica: `phases/P06-estadistica-matematica/syllabus.md`
- P07 Analisis convexo: `phases/P07-analisis-convexo/syllabus.md`
- P08 Optimizacion (teoria): `phases/P08-optimizacion-teorica/syllabus.md`

### Etapa B (herramientas de investigacion en ML) [Base]

- P09 Concentracion y high-dimensional: `phases/P09-concentracion-high-dim/syllabus.md`
- P10 Teoria de aprendizaje: `phases/P10-teoria-aprendizaje/syllabus.md`
- P11 Informacion: `phases/P11-informacion/syllabus.md`
- P12 Geometria util: `phases/P12-geometria-util/syllabus.md`
- P13 Optimal transport (fuerte/opcional): `phases/P13-optimal-transport/syllabus.md`
- P14 Random matrix / espectral: `phases/P14-random-matrix/syllabus.md`

### Etapa C (especializacion publicable)

- P15 Fisica del aprendizaje [PH]: `phases/P15-fisica-ml/syllabus.md`
- P16 Knowledge Graphs y KB completion [KG]: `phases/P16-kg-kb-completion/syllabus.md`
- P17 Paper-to-problem [Research]: `phases/P17-paper-to-problem/syllabus.md`
