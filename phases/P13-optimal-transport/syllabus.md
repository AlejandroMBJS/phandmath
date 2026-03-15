# P13 Optimal transport (Base opcional-fuerte)

## Objetivo

Optimal transport como herramienta matematica para:

- comparar distribuciones (Wasserstein) mas alla de KL/TV
- analizar limites mean-field y conexiones con PDE/gradient flows
- construir regularizadores y objetivos con interpretacion geometrica

## Prereqs

- P04 (medida), P05 (probabilidad), P07 (convexidad/duality).

## Subtemas y topicos (lista exhaustiva)

### 1. Metricas en el espacio de medidas

- P13.T01 (`p13t01-weak-metrics`): convergencia debil, tightness (idea), Prokhorov (alto nivel).
- P13.T02 (`p13t02-wasserstein`): definicion de W_p, propiedades basicas, ejemplos.

### 2. Problemas Monge/Kantorovich

- P13.T03 (`p13t03-monge`): Monge formulation (concepto), mapas de transporte.
- P13.T04 (`p13t04-kantorovich`): Kantorovich primal, planes, couplings.
- P13.T05 (`p13t05-duality`): dualidad de Kantorovich (enunciado, interpretacion).

### 3. Estructura y variantes

- P13.T06 (`p13t06-kantorovich-rubinstein`): KR duality (W_1) y Lipschitz tests.
- P13.T07 (`p13t07-entropic`): regularizacion entropica, Sinkhorn (concepto, no implementacion).
- P13.T08 (`p13t08-benamou-brenier`): formulacion dinamica (idea) y conexiones con flujo.

### 4. Flujos de gradiente (puente a fisica)

- P13.T09 (`p13t09-otto`): Wasserstein gradient flows (nocion), conexiones con Fokker-Planck.

## Criterios de salida

- Puedes usar dualidad para bounds (KR, Kantorovich) y entender que mide W_p.
- Puedes reconocer cuando OT es el lenguaje correcto (y cuando KL es mejor).

