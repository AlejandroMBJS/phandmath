# Glosario y notacion

Este glosario define notacion consistente para todo el roadmap. Se amplia con el tiempo.

## Conjuntos y algebra lineal

- R, R^n: reales y n-dimensional.
- N, Z, Q: naturales, enteros, racionales.
- x, y, z: vectores (por defecto en R^d).
- A, B: matrices.
- <x, y>: producto interno (por defecto euclideo).
- ||x||_2: norma euclidea; ||x||_p: norma p.
- I: identidad.
- A^T: transpuesta; A^{-1}: inversa (si existe).
- eig(A): espectro de A.
- A >= 0: A es PSD (simetrica semidefinida positiva).
- tr(A): traza; det(A): determinante.
- rank(A): rango.

## Calculo/analisis

- grad f(x) o \nabla f(x): gradiente.
- Hess f(x) o \nabla^2 f(x): Hessiano.
- Df(x): derivada (Jacobiano) en sentido Frechet cuando aplique.
- o(1), O(1), O(n): notacion asintotica.
- (X, d): espacio metrico.

## Medida/probabilidad

- (Omega, F, P): espacio de probabilidad.
- E[X]: esperanza; Var(X): varianza.
- P(A): probabilidad de evento A.
- X ~ mu: X distribuida segun mu.
- E[X | G]: esperanza condicional respecto a sub-sigma-algebra G.
- TV(mu, nu): distancia de variacion total.
- W_p(mu, nu): distancia de Wasserstein de orden p.

## Optimizacion

- argmin_x f(x): conjunto de minimizadores.
- f^*: valor optimo.
- L(x, lambda): Lagrangiano.
- \partial f(x): subdiferencial.
- prox_{lambda f}(v): operador proximal.

## Aprendizaje (teoria)

- L(theta; z): loss/perdida en ejemplo z.
- R(theta): riesgo poblacional; \hat R(theta): riesgo empirico.
- Generalizacion: R(theta) - \hat R(theta).
- Reg: regularizacion.

## Grafos y Knowledge Graphs

- G = (V, E): grafo.
- A: matriz de adyacencia.
- KG como triples (h, r, t) con entidad cabeza h, relacion r, entidad cola t.
- f_theta(h, r, t): funcion de score (KGE).
- Negative sampling: generacion de triples negativos para entrenar.
- MRR, Hits@k: metricas de ranking para evaluacion.
