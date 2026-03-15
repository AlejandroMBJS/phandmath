# P03 Analisis real (Base)

## Objetivo

Subir el nivel de rigor: definiciones y pruebas en R^n que luego se reutilizan en convexidad, probabilidad y teoria de aprendizaje.

## Prereqs

- P01.
- Recomendado: P02 (normas y algebra lineal basica).

## Subtemas y topicos (lista exhaustiva)

### 1. Topologia basica en R^n

- P03.T01 ([`p03t01-espacios-metricos`](topics/p03t01-espacios-metricos.md)): espacios metricos, bolas, abiertos/cerrados.
- P03.T02 (`p03t02-compactos-completitud`): compacidad, completitud, Heine-Borel.
- P03.T03 (`p03t03-continuidad-uniforme`): continuidad uniforme, Lipschitz.

### 2. Sucesiones y series de funciones

- P03.T04 (`p03t04-convergencia-funciones`): puntual vs uniforme, Cauchy, ejemplos.
- P03.T05 (`p03t05-intercambio-limites`): criterios para intercambiar limites/derivadas/integrales (cuando aplica).

### 3. Diferenciacion en R^n

- P03.T06 (`p03t06-derivada-frechet`): derivada Frechet, Jacobiano, reglas.
- P03.T07 (`p03t07-teoremas-inversa-implicita`): teorema de la funcion inversa e implicita.
- P03.T08 (`p03t08-taylor-multivariable`): Taylor multivariable, Hessiano, control de error.

### 4. Integracion y medida (puente a P04)

- P03.T09 (`p03t09-integracion-riemann-n`): integracion en R^n (Riemann) y limites.
- P03.T10 (`p03t10-compactness-arguments`): argumentos de compacidad en optimizacion (existencia).

## Criterios de salida

- Puedes escribir pruebas cortas sin saltos grandes (topologia/continuidad).
- Puedes usar IFT/implicit function theorem como herramienta (y saber hipotesis).
