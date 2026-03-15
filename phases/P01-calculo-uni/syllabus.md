# P01 Calculo universitario (Base)

## Objetivo

Construir calculo 1D con rigor operativo (no solo recetas) y herramientas de series/asintotica que se reutilizan en analisis, probabilidad y optimizacion.

## Prereqs

- Ninguno (si vienes desde "precalculo", usa este curso como base y rellena huecos segun necesidad).

## Subtemas y topicos (lista exhaustiva)

### 1. Fundamentos

- P01.T01 ([`p01t01-reales-inecuaciones`](topics/p01t01-reales-inecuaciones.md)): reales, desigualdades, valor absoluto, supremos.
- P01.T02 ([`p01t02-funciones-transformaciones`](topics/p01t02-funciones-transformaciones.md)): funciones, inversas, composicion, monotonia, convexidad basica.
- P01.T03 ([`p01t03-secuencias-limites`](topics/p01t03-secuencias-limites.md)): secuencias, limites, definicion epsilon-N, operaciones con limites.

### 2. Limites y continuidad

- P01.T04 ([`p01t04-limites-epsilon-delta`](topics/p01t04-limites-epsilon-delta.md)): limites de funciones, epsilon-delta, limites laterales.
- P01.T05 ([`p01t05-continuidad`](topics/p01t05-continuidad.md)): continuidad, compactos en R, teoremas IVT/EVT.

### 3. Derivacion

- P01.T06 ([`p01t06-derivada-definicion`](topics/p01t06-derivada-definicion.md)): derivada, interpretacion, reglas, derivadas de orden superior.
- P01.T07 ([`p01t07-mvt-taylor`](topics/p01t07-mvt-taylor.md)): MVT, Taylor con resto (formas), control de error.
- P01.T08 ([`p01t08-optimizacion-1d`](topics/p01t08-optimizacion-1d.md)): extremos, convexidad/concavidad, desigualdades via derivadas.

### 4. Integracion

- P01.T09 ([`p01t09-riemann-ftc`](topics/p01t09-riemann-ftc.md)): integral de Riemann, FTC, integracion por partes/sustitucion.
- P01.T10 ([`p01t10-integrales-impropias`](topics/p01t10-integrales-impropias.md)): integrales impropias, criterios de convergencia.

### 5. Series y asintotica

- P01.T11 ([`p01t11-series-convergencia`](topics/p01t11-series-convergencia.md)): series, pruebas (comparacion, razon, raiz, Leibniz).
- P01.T12 ([`p01t12-series-potencia-taylor`](topics/p01t12-series-potencia-taylor.md)): series de potencia, radio de convergencia, Taylor/Maclaurin.
- P01.T13 ([`p01t13-asintotica`](topics/p01t13-asintotica.md)): O(), o(), expansiones, aproximaciones y bounds.

## Criterios de salida

- Puedes hacer pruebas epsilon-delta en casos canonicos (limites, continuidad).
- Puedes usar Taylor con resto para bounds (no solo aproximar).
- Puedes justificar convergencia/divergencia de series e integrales impropias.

## Errores tipicos

- Confundir "limite existe" con "funcion esta definida" o "es continua".
- Usar Taylor sin controlar resto (error no acotado).
- Aplicar tests de series fuera de hipotesis (p. ej. alternantes sin monotonia).
