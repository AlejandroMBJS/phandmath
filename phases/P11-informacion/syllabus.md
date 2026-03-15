# P11 Informacion (Base)

## Objetivo

Informacion teorica como herramienta para:

- bounds (Fano, Pinsker, data processing)
- objetivos de aprendizaje (cross-entropy, KL, variational)
- conexiones con fisica (free energy) y con OT (entropic regularization)

## Prereqs

- P05 (probabilidad) y P06 (estadistica) ayudan; P04 (medida) para rigor.

## Subtemas y topicos (lista exhaustiva)

### 1. Cantidades basicas

- P11.T01 (`p11t01-entropy`): entropia (discreta/continua), cross-entropy, surprisal.
- P11.T02 (`p11t02-kl-f-div`): KL, f-divergences, propiedades basicas.
- P11.T03 (`p11t03-mi`): mutual information, chain rules, conditional MI.

### 2. Desigualdades y principios

- P11.T04 (`p11t04-dpi`): data processing inequality, convexidad de KL, Jensen.
- P11.T05 (`p11t05-pinsker`): Pinsker, Bretagnolle-Huber (conceptos), TV vs KL.
- P11.T06 (`p11t06-fano`): Fano inequality, interpretacion como lower bound.

### 3. Variational viewpoints

- P11.T07 (`p11t07-variational-kl`): representaciones variacionales de KL/MI.
- P11.T08 (`p11t08-maxent`): max entropy, dualidad con constraints.

## Criterios de salida

- Puedes reconocer cuando un bound "info-theoretic" es la herramienta correcta.
- Puedes derivar objetivos tipo ELBO/free-energy a partir de identidades.

