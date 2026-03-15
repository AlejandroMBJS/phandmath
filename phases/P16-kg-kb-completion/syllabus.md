# P16 Knowledge Graphs y KB completion (Track KG)

## Objetivo

Stack teorico para investigar en Knowledge Graphs / KB completion con foco en:

- formalizacion (triples, semantica, queries)
- modelos de embeddings (KGE) y tensor factorization
- evaluacion (ranking metrics), sesgos (negative sampling, leakage)
- razonamiento (rules/logic) y limites de expresividad/identifiability

## Prereqs

- Base: P02 (algebra lineal), P07/P08 (optimizacion), P10 (teoria de aprendizaje).
- Recomendado: P14 (espectral) si trabajas con grafos aleatorios o GNN theory.

## Subtemas y topicos (lista exhaustiva)

### 1. Formalismos de conocimiento y consultas

- P16.T01 (`p16t01-kg-formalism`): triples (h,r,t), grafos dirigidos etiquetados, vocabulario.
- P16.T02 (`p16t02-rdf-semantics`): semantica (alto nivel), closed-world vs open-world (conceptos).
- P16.T03 (`p16t03-query-answering`): conjunctive queries, path queries (definiciones y ejemplos).
- P16.T04 (`p16t04-complexity`): complejidad de query answering (mapa conceptual, no exhaustivo de clases).

### 2. KGE y factorization

- P16.T05 (`p16t05-bilinear-models`): modelos bilineales (DistMult, RESCAL) como factorization.
- P16.T06 (`p16t06-translational`): modelos translacionales (TransE family) (geometria).
- P16.T07 (`p16t07-complex-rotations`): ComplEx/RotatE (idea), simetrias y relaciones.
- P16.T08 (`p16t08-losses-ranking`): losses (margin, logistic), ranking surrogates, calibration (conceptual).

### 3. Evaluacion y sesgos

- P16.T09 (`p16t09-metrics`): MRR, Hits@k, filtered setting, leakage pitfalls (formalizacion).
- P16.T10 (`p16t10-negative-sampling`): negative sampling, sesgos, alternativas (conceptual).

### 4. Teoria: expresividad e identifiability

- P16.T11 (`p16t11-expressivity`): expresividad de familias KGE, invariancias, equivalencias.
- P16.T12 (`p16t12-identifiability`): identifiability y ambiguedades (setup y ejemplos).
- P16.T13 (`p16t13-generalization`): generalizacion (transductivo/inductivo), sample complexity (segun framework).

### 5. Razonamiento y reglas (puente a logica)

- P16.T14 (`p16t14-rules`): reglas (Horn-like) y closures (conceptos), limites.
- P16.T15 (`p16t15-neurosymbolic`): neuro-symbolic (mapa), donde entra la matematica.

### 6. Fundamentos extra (para nivel doctorado en KG)

- P16.T16 (`p16t16-graph-theory-for-kgs`): teoria de grafos para KGs: grafos dirigidos etiquetados, caminos, SCC, random walks (base).
- P16.T17 (`p16t17-spectral-graph`): Laplaciano, espectral basico, interpretacion (puente a GNNs/regularizacion).
- P16.T18 (`p16t18-description-logics`): description logics / OWL (conceptos), satisfacibilidad e inferencia (mapa).
- P16.T19 (`p16t19-datalog`): Datalog/rule engines (conceptos), complejidad a alto nivel.
- P16.T20 (`p16t20-gnn-expressivity`): message passing y limites de expresividad (Weisfeiler-Lehman como idea), aplicado a grafos relacionales.

## Criterios de salida

- Puedes definir un problema de KB completion formalmente (datos, objetivo, metricas) y detectar leakage.
- Puedes comparar dos familias de KGE por invariancias/expresividad (no solo empirico).
