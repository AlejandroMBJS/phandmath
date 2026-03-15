# P02 Algebra lineal (Base)

## Objetivo

Dominar algebra lineal con foco en: (i) geometria de subespacios, (ii) teoria espectral (SVD/eigen), (iii) herramientas que aparecen en ML (normas, condicionamiento, factorizaciones, tensores).

## Prereqs

- P01 (especialmente limites/asintotica ayuda, pero no bloquea).

## Subtemas y topicos (lista exhaustiva)

### 1. Espacios vectoriales y mapas lineales

- P02.T01 (`p02t01-espacios-subespacios`): espacios vectoriales, subespacios, suma directa.
- P02.T02 (`p02t02-mapas-lineales`): transformaciones lineales, matrices, composicion.
- P02.T03 (`p02t03-rango-nulidad`): rango, nulidad, teorema rango-nulidad.
- P02.T04 (`p02t04-bases-coordenadas`): bases, cambio de base, matrices de cambio.

### 2. Producto interno y proyecciones

- P02.T05 (`p02t05-producto-interno`): espacios con producto interno, ortogonalidad.
- P02.T06 (`p02t06-proyecciones-lsq`): proyecciones, minimos cuadrados, pseudoinversa.

### 3. Espectral y descomposiciones

- P02.T07 (`p02t07-eigen-basico`): eigenvalores/eigenvectores, polinomio caracteristico.
- P02.T08 (`p02t08-teorema-espectral`): matrices simetricas, diagonalizacion ortogonal, PSD.
- P02.T09 (`p02t09-svd`): SVD, relacion con LSQ, low-rank approximation.
- P02.T10 (`p02t10-factorizaciones`): LU/QR/Cholesky (conceptual), cuando existen.

### 4. Normas, condicionamiento y tensores

- P02.T11 (`p02t11-normas-matriz`): normas vector/matriz, subordinadas, desigualdades.
- P02.T12 (`p02t12-condicionamiento`): numero de condicion, perturbaciones, estabilidad.
- P02.T13 (`p02t13-kronecker-tensores`): producto de Kronecker, tensores, notacion multilineal.
- P02.T14 (`p02t14-calculo-matricial`): derivadas con matrices (gradientes basicos).

## Criterios de salida

- Puedes derivar y usar SVD/teorema espectral para bounds y aproximaciones.
- Puedes razonar sobre condicionamiento y sensibilidad de problemas lineales.
- Puedes expresar modelos bilineales/tensoriales en notacion clara (preparacion para KGs).

