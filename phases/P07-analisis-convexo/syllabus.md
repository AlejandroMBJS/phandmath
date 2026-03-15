# P07 Analisis convexo (Base)

## Objetivo

Dominar convexidad y dualidad al nivel necesario para: (i) probar tasas de convergencia, (ii) formular min-max/regularizacion correctamente, (iii) conectar con optimal transport, info-geometry y bounds en teoria de aprendizaje.

## Prereqs

- P02 (normas, PSD), P03 (continuidad/diferenciacion en R^n).

## Subtemas y topicos (lista exhaustiva)

### 1. Convexidad basica

- P07.T01 (`p07t01-convex-sets`): conjuntos convexos, hulls, poliedros, conos.
- P07.T02 (`p07t02-convex-functions`): funciones convexas, epigrafos, Jensen, ejemplos.
- P07.T03 (`p07t03-separation`): hiperplanos de soporte, separacion (enunciados y uso).

### 2. Subgradientes y dualidad

- P07.T04 (`p07t04-subgradients`): subgradiente, subdiferencial, reglas de calculo.
- P07.T05 (`p07t05-conjugates`): conjugada de Fenchel, biconjugada, dualidad Fenchel.
- P07.T06 (`p07t06-lagrange-kkt`): dualidad Lagrangiana, condiciones KKT (convexo).

### 3. Estructura (suavidad, fuerte convexidad)

- P07.T07 (`p07t07-smooth-strong`): Lipschitz, smoothness, strong convexity, PL condition (conceptual).
- P07.T08 (`p07t08-prox-moreau`): operador proximal, Moreau envelope, proyecciones.
- P07.T09 (`p07t09-bregman-mirror`): divergencias de Bregman, mirror maps (puente a mirror descent).

### 4. Operadores monotonos (opcional-fuerte)

- P07.T10 (`p07t10-monotone-operators`): monotonicidad, cocoercividad, resolventes (alto nivel).

## Criterios de salida

- Puedes derivar un dual (Fenchel o Lagrangiano) y verificar strong duality en casos canonicos.
- Puedes usar subgradientes/prox para analizar metodos de primer orden.

