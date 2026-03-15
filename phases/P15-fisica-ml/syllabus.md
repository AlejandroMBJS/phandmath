# P15 Fisica del aprendizaje (Track PH)

## Objetivo

Construir el stack matematico/fisico para leer y producir trabajos sobre:

- limites de anchura/profundidad, mean-field, dinamicas de entrenamiento
- conexiones con mecanica estadistica (free energy, Gibbs measures)
- fenomenos de fase, escalados, y aproximaciones continuas (ODE/PDE/SDE)

Nota: Este track mezcla resultados rigurosos con herramientas fisicas (algunas heuristicas). En cada topico se distinguen "rigor" vs "heuristica".

## Prereqs

- Base: P08 (optimizacion), P11 (informacion).
- Recomendado: P13 (OT) y P14 (random matrix) segun subtema.

## Subtemas y topicos (lista exhaustiva)

### 1. Lenguaje de mecanica estadistica

- P15.T01 (`p15t01-gibbs-measures`): medidas de Gibbs, particion, free energy (conceptos y propiedades).
- P15.T02 (`p15t02-variational-free-energy`): principios variacionales (tipo Gibbs variational principle).

### 2. Modelos canonicos de aprendizaje

- P15.T03 (`p15t03-perceptron`): perceptron, margenes, conexiones con convexidad.
- P15.T04 (`p15t04-teacher-student`): teacher-student, identifiability (setup), fenomenos tipicos.

### 3. Limites y dinamicas

- P15.T05 (`p15t05-gradient-flow`): gradient flow y escala temporal (puente con P08.T12).
- P15.T06 (`p15t06-sde-fp`): SDE view de SGD, Fokker-Planck (idea, derivaciones tipicas).
- P15.T07 (`p15t07-mean-field`): mean-field limits (McKean-Vlasov, idea), propagation of chaos (alto nivel).
- P15.T08 (`p15t08-pde-limits`): PDEs en limites de redes (continuum limits), interpretaciones.

### 4. Fenomenos de fase y aproximaciones

- P15.T09 (`p15t09-phase-transitions`): transiciones de fase, order parameters (concepto).
- P15.T10 (`p15t10-replica`): replica trick (heuristico), que concluye y que no (alertas).
- P15.T11 (`p15t11-amp`): AMP / state evolution (segun interes), conexiones con RMT (alto nivel).

### 5. Kernel / lazy training (segun interes)

- P15.T12 (`p15t12-ntk`): neural tangent kernel (concepto), limites y criticas.

## Criterios de salida

- Puedes formalizar un limite (que converge, bajo que escalado) y separar afirmaciones heuristicas de demostrables.
- Puedes mapear un resultado a una estructura matematica concreta: OT/PDE, info, RMT, convexidad.

