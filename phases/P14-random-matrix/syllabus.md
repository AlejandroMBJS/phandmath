# P14 Random matrix / espectral (Base)

## Objetivo

Random matrix theory y concentracion matricial para analizar:

- espectros/normas de matrices aleatorias (y de adyacencias de grafos)
- fenomenos high-dimensional en ML (NTK, overparametrizacion, etc. a nivel teorico)
- bounds no-asintoticos (matrix Bernstein, etc.)

## Prereqs

- P02 (espectral/SVD), P09 (concentracion), P05 (probabilidad).

## Subtemas y topicos (lista exhaustiva)

### 1. Herramientas no-asintoticas

- P14.T01 (`p14t01-matrix-norms`): normas espectrales, trazas, variational characterizations.
- P14.T02 (`p14t02-matrix-concentration`): matrix Bernstein/Hoeffding (esquemas, condiciones).
- P14.T03 (`p14t03-trace-method`): trace method (idea), moment bounds.

### 2. Leyes limite (asintoticas) (opcional-fuerte)

- P14.T04 (`p14t04-wigner`): Wigner semicircle (idea), condiciones tipicas.
- P14.T05 (`p14t05-mp`): Marchenko-Pastur (idea), covarianzas.

### 3. Random graphs (puente a KGs)

- P14.T06 (`p14t06-random-graphs-spectral`): espectro de Erdos-Renyi, concentracion de adyacencia (alto nivel).

### 4. Puentes a ML (segun interes)

- P14.T07 (`p14t07-ntk-spectral`): kernels/NTK y espectro (concepto), limites.

## Criterios de salida

- Puedes obtener bounds razonables para ||A|| con A aleatoria bajo supuestos claros.
- Puedes conectar espectro con estabilidad/condicionamiento (p. ej. en least squares o kernels).

