# P10 Teoria de aprendizaje (Base)

## Objetivo

Aprender frameworks para generalizacion, sample complexity y lower bounds, con suficiente rigor para leer papers de "mathematical ML" y producir aportes (bounds, condiciones, contraejemplos).

## Prereqs

- P06 (estadistica), P09 (concentracion), P07/P08 (optimizacion ayuda segun tema).

## Subtemas y topicos (lista exhaustiva)

### 1. Setup y generalizacion

- P10.T01 (`p10t01-erm`): ERM, riesgo empirico vs poblacional, overfitting.
- P10.T02 (`p10t02-uniform-convergence`): uniform convergence, union bounds, composicion.
- P10.T03 (`p10t03-stability`): estabilidad (uniforme/on-average), conexiones con generalizacion.

### 2. Complejidad de clases

- P10.T04 (`p10t04-vc`): VC dimension, Sauer lemma (idea), sample complexity.
- P10.T05 (`p10t05-rademacher`): Rademacher complexity, symmetrization, contraction.
- P10.T06 (`p10t06-covering-numbers`): covering numbers, Dudley (alto nivel) y conexiones.

### 3. Bounds y lower bounds

- P10.T07 (`p10t07-margin-bounds`): margin bounds (clasificacion), regularizacion.
- P10.T08 (`p10t08-pac-bayes`): PAC-Bayes (framework), posterior/prior, interpretacion.
- P10.T09 (`p10t09-fano`): Fano/Le Cam (ideas) para lower bounds (puente con info).

### 4. Online learning (opcional-fuerte)

- P10.T10 (`p10t10-regret`): regret, mirror descent como algoritmo de aprendizaje (alto nivel).

## Criterios de salida

- Puedes derivar un bound de generalizacion con supuestos claros y constantes razonables.
- Puedes demostrar un lower bound con Fano/Le Cam a nivel de esquema completo.

