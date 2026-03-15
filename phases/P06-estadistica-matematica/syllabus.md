# P06 Estadistica matematica (Base)

## Objetivo

Construir inferencia estadistica con enfoque de decision/bounds, para conectar con teoria de aprendizaje y evaluacion (incluyendo riesgos de leakage/bias en practicas como ranking).

## Prereqs

- P05 (probabilidad), P02 (algebra lineal ayuda).

## Subtemas y topicos (lista exhaustiva)

### 1. Modelos y estimacion

- P06.T01 (`p06t01-modelos-parametricos`): modelos, verosimilitud, familias exponenciales.
- P06.T02 (`p06t02-estimadores`): sesgo/varianza, consistencia, eficiencia.
- P06.T03 (`p06t03-suficiencia`): estadisticos suficientes, teorema de factorizacion.
- P06.T04 (`p06t04-mle-asintotica`): MLE, Fisher information, CRLB, asintotica (nivel usable).

### 2. Tests y decision

- P06.T05 (`p06t05-tests`): hipotesis, NP lemma (idea), p-values, poder.
- P06.T06 (`p06t06-decision-theory`): riesgo, Bayes/minimax, loss functions.
- P06.T07 (`p06t07-multiple-testing`): FDR/FWER (conceptos), ajustes (alto nivel).

### 3. Enfoque no-parametrico (minimo)

- P06.T08 (`p06t08-nonparametric`): kernels/empirical CDF, bootstrap (conceptual), limites.

## Criterios de salida

- Puedes formular y analizar un estimador (consistencia/bound) con supuestos claros.
- Puedes derivar CRLB/Fisher en casos canonicos y entender limitaciones.

