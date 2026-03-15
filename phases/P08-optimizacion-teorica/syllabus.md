# P08 Optimizacion (teoria) (Base)

## Objetivo

Teoria de metodos de optimizacion relevantes para ML: analisis de convergencia, estabilidad, y fenomenos de no-convexidad (saddle points, implicit bias) sin depender de implementacion.

## Prereqs

- P07 (convexidad), P03 (diferenciacion), P05 (probabilidad ayuda para stochastic).

## Subtemas y topicos (lista exhaustiva)

### 1. Unconstrained smooth

- P08.T01 (`p08t01-first-order`): GD, line search (conceptual), tasas en convex/smooth.
- P08.T02 (`p08t02-accelerated`): Nesterov, limites y condiciones (alto nivel).
- P08.T03 (`p08t03-newton`): Newton, cuasi-Newton, condicionamiento (conceptual).

### 2. Non-smooth / constrained

- P08.T04 (`p08t04-subgradient`): subgradient method, tasas tipicas.
- P08.T05 (`p08t05-proximal`): proximal gradient, ISTA/FISTA (idea), composite optimization.
- P08.T06 (`p08t06-constrained`): projected methods, Lagrangian methods, penalty/barrier (conceptual).

### 3. Stochastic optimization

- P08.T07 (`p08t07-sgd`): SGD, ruido, tasas bajo supuestos, step size schedules.
- P08.T08 (`p08t08-variance-reduction`): SVRG/SAGA (concepto), cuando ayudan.
- P08.T09 (`p08t09-adaptive`): Adam/Adagrad/RMSProp (analisis a alto nivel y pitfalls).

### 4. No-convexidad y min-max

- P08.T10 (`p08t10-nonconvex`): puntos criticos, saddle points, strict-saddle, escape.
- P08.T11 (`p08t11-minmax`): saddle problems, descent-ascent, extragradient (conceptual).

### 5. Continuo: ODE/PDE view (puente a fisica)

- P08.T12 (`p08t12-gradient-flow`): gradient flow, implicit bias, estabilidad.

## Criterios de salida

- Puedes demostrar (o al menos reconstruir) un analisis de tasa para un metodo canonico.
- Puedes identificar cuando una suposicion es falsa (p. ej. smoothness, convexidad, bounded variance).

