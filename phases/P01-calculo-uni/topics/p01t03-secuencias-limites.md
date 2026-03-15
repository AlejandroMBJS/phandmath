# Secuencias y limites (ID: P01.T03)

## Scope

- Incluye: definicion epsilon-N de limite de una secuencia real, algebra de limites, subsecuencias, acotacion, monotonia, teoremas de "squeeze", criterio de Cauchy (nivel operativo).
- Excluye: topologia general/espacios metricos (ver P03), series (ver P01.T11), convergencia uniforme (ver P03.T04/P03.T05).

## Prereqs

- P01.T01 (reales e inecuaciones).

## Core

### Definiciones

- Secuencia real: (a_n)_{n>=1} con a_n in R.
- Convergencia: a_n -> L si para todo eps > 0 existe N tal que para todo n >= N se cumple |a_n - L| < eps.
- Divergencia: no converge (puede ir a +infty, -infty, oscilar, etc.).
- Acotada: existe M tal que |a_n| <= M para todo n.
- Monotona: creciente si a_{n+1} >= a_n para todo n; decreciente si a_{n+1} <= a_n.
- Subsecuencia: a_{n_k} donde n_k es estrictamente creciente en N.
- Cauchy: para todo eps > 0 existe N tal que para todo m,n >= N: |a_n - a_m| < eps.

### Resultados minimos

1. (Unicidad) Si a_n -> L y a_n -> M, entonces L = M.
2. (Acotacion) Si a_n converge, entonces (a_n) es acotada.
3. (Algebra) Si a_n -> L y b_n -> M, entonces:
   - a_n + b_n -> L + M
   - a_n b_n -> LM
   - si M != 0 y b_n != 0 eventualmente, entonces a_n/b_n -> L/M
4. (Squeeze) Si x_n <= a_n <= y_n y x_n -> L, y_n -> L, entonces a_n -> L.
5. (Monotone convergence theorem en R) Si (a_n) es creciente y acotada superiormente, entonces converge y lim a_n = sup{a_n : n in N}.
   Analogamente, si es decreciente y acotada inferiormente, converge y el limite es el inf.
6. (Criterio de Cauchy en R) (a_n) converge en R si y solo si es Cauchy. (Usa completitud de R.)
7. (Subsecuencias) Si a_n -> L, entonces toda subsecuencia a_{n_k} -> L.

## Variants

- V1: Pruebas epsilon-N (limites basicos y propiedades).
- V2: Calculo de limites por "dominating terms" (polinomios/racionales) y factorizacion.
- V3: Squeeze/bounds (incluye: secuencia por secuencia, usar acotacion de sen/cos, etc.).
- V4: Monotonia + acotacion (incluye recurrencias simples).
- V5: Oscilacion/subsecuencias (no converge pero tiene limites parciales; intro a limsup/liminf).
- V6: Cauchy y completitud (criterio para existencia de limite).

## Worked examples (>= 5)

1. (V1) Probar con epsilon-N que 1/n -> 0.

   Sea eps > 0. Elige N > 1/eps. Si n >= N, entonces 1/n <= 1/N < eps.
   Luego |1/n - 0| < eps para todo n >= N, asi 1/n -> 0.

2. (V2) Calcular lim_{n->infty} (n^2 + 3n + 1)/(2n^2 - 5).

   Divide por n^2:
   (1 + 3/n + 1/n^2)/(2 - 5/n^2) -> (1 + 0 + 0)/(2 - 0) = 1/2.

3. (V3) Probar que sin(n)/n -> 0.

   Para todo n, -1 <= sin(n) <= 1. Dividiendo por n>0:
   -1/n <= sin(n)/n <= 1/n.
   Como 1/n -> 0, por squeeze se tiene sin(n)/n -> 0.

4. (V4) Sea a_n = 1 - 1/n. Probar que converge y hallar el limite.

   Es creciente porque a_{n+1} - a_n = (1 - 1/(n+1)) - (1 - 1/n) = 1/n - 1/(n+1) = 1/(n(n+1)) > 0.
   Esta acotada superiormente por 1 (porque a_n < 1). Por monotonia + acotacion, converge.
   Ademas, 1 - 1/n -> 1, asi lim a_n = 1.

5. (V4) Definir a_1 = 0 y a_{n+1} = sqrt(2 + a_n). Probar que converge y encontrar el limite.

   Primero, 0 <= a_1. Si a_n >= 0, entonces a_{n+1} = sqrt(2 + a_n) >= 0, asi a_n >= 0 para todo n.
   Acotacion superior: si a_n <= 2, entonces a_{n+1} = sqrt(2 + a_n) <= sqrt(4) = 2, asi por induccion a_n <= 2.
   Monotonia: para x in [0,2], se tiene sqrt(2 + x) >= x (porque sqrt(2 + x) >= x  <=>  2 + x >= x^2  <=>  (x-2)(x+1) <= 0).
   Como a_n in [0,2], se cumple a_{n+1} >= a_n; entonces es creciente y acotada, luego converge.
   Si a_n -> L, pasando al limite: L = sqrt(2 + L) => L^2 = 2 + L => L^2 - L - 2 = 0 => (L-2)(L+1)=0.
   Como L >= 0, L = 2.

6. (V5) Mostrar que a_n = (-1)^n no converge, pero tiene dos subsecuencias convergentes.

   La subsecuencia a_{2k} = 1 converge a 1. La subsecuencia a_{2k+1} = -1 converge a -1.
   Como hay dos limites subsecuenciales distintos, la secuencia original no puede converger.

## Exercises (15)

1. [A] Probar con epsilon-N que 1/n^2 -> 0.
2. [A] Calcular lim (5n - 2)/(2n + 7).
3. [A] Decidir si a_n = (-1)^n/n converge y hallar su limite si existe.
4. [A] Si a_n -> L, probar que a_n + c -> L + c para cualquier c in R.
5. [A] Si a_n -> L, probar que |a_n| -> |L|.
6. [B] Probar que si a_n converge entonces es acotada.
7. [B] Probar que si (a_n) es acotada y b_n -> 0, entonces a_n b_n -> 0.
8. [B] Probar usando squeeze que cos(n)/n -> 0.
9. [B] Calcular lim (sqrt(n+1) - sqrt(n)).
10. [B] Sea a_1 = 0 y a_{n+1} = (a_n + 3)/2. Hallar formula cerrada y limite.
11. [C] Probar (esquema con detalles) que si (a_n) es creciente y acotada superiormente, entonces converge y su limite es sup{a_n}.
12. [C] Sea a_1 = 1 y a_{n+1} = 1 + 1/a_n. Probar que a_n converge y encontrar el limite.
13. [C] Dar un ejemplo de secuencia acotada que no converge pero tiene infinitos limites subsecuenciales.
14. [C] Probar que si a_n -> L entonces toda subsecuencia a_{n_k} -> L.
15. [C] Probar que si una secuencia es Cauchy entonces es acotada.

## Solutions

### 1

Sea eps > 0. Elige N > 1/sqrt(eps). Si n >= N, entonces 1/n^2 <= 1/N^2 < eps.
Luego |1/n^2 - 0| < eps para todo n >= N, asi 1/n^2 -> 0.

### 2

Divide por n:
(5 - 2/n)/(2 + 7/n) -> 5/2.

### 3

Se tiene |(-1)^n/n| = 1/n -> 0, asi (-1)^n/n -> 0 por squeeze (o por el hecho: acotada * ->0).

### 4

Sea eps > 0. Como a_n -> L, existe N tal que n >= N implica |a_n - L| < eps.
Entonces |(a_n + c) - (L + c)| = |a_n - L| < eps para n >= N, asi a_n + c -> L + c.

### 5

Usa la desigualdad triangular inversa:
||a_n| - |L|| <= |a_n - L|.
Como |a_n - L| -> 0, por squeeze se tiene ||a_n| - |L|| -> 0, es decir |a_n| -> |L|.

### 6

Si a_n -> L, toma eps = 1. Entonces existe N tal que n >= N => |a_n - L| < 1.
Luego |a_n| <= |L| + |a_n - L| < |L| + 1 para n >= N.
Define M = max(|a_1|, ..., |a_{N-1}|, |L| + 1). Entonces |a_n| <= M para todo n, asi es acotada.

### 7

Como (a_n) es acotada, existe M tal que |a_n| <= M. Sea eps > 0.
Como b_n -> 0, existe N tal que n >= N => |b_n| < eps/M (si M=0 es trivial).
Entonces |a_n b_n| <= M |b_n| < eps para n >= N, asi a_n b_n -> 0.

### 8

-1 <= cos(n) <= 1 => -1/n <= cos(n)/n <= 1/n.
Como 1/n -> 0, por squeeze cos(n)/n -> 0.

### 9

Racionaliza:
sqrt(n+1) - sqrt(n) = ((n+1) - n)/(sqrt(n+1) + sqrt(n)) = 1/(sqrt(n+1) + sqrt(n)) -> 0.

### 10

Recurrencia lineal:
a_{n+1} - 3 = (a_n + 3)/2 - 3 = (a_n - 3)/2.
Entonces a_n - 3 = (a_1 - 3)/2^{n-1} = (-3)/2^{n-1}.
Luego a_n = 3 - 3/2^{n-1} -> 3.

### 11

Sea S = {a_n : n in N}. Como (a_n) esta acotada superiormente, S tiene supremo s = sup S.
Queremos mostrar a_n -> s.
Sea eps > 0. Por propiedad del supremo, existe N tal que a_N > s - eps.
Como (a_n) es creciente, para todo n >= N: a_n >= a_N > s - eps.
Por definicion de supremo, tambien a_n <= s. Entonces para n >= N:
0 <= s - a_n < eps, o sea |a_n - s| < eps. Luego a_n -> s.

### 12

Define T(x) = 1 + 1/x para x > 0. Entonces a_{n+1} = T(a_n).
T es estrictamente decreciente en (0, +infty): si 0 < x < y entonces 1/x > 1/y y por tanto T(x) > T(y).

Considera el mapa de dos pasos S(x) = T(T(x)). Se puede calcular:
S(x) = 1 + 1/(1 + 1/x) = 1 + x/(x+1) = (2x+1)/(x+1).
Entonces a_{n+2} = S(a_n).
Nota: S(x) = 2 - 1/(x+1), asi S es creciente en (0, +infty).

Sea phi = (1 + sqrt(5))/2, que satisface phi = 1 + 1/phi (equivalentemente phi^2 - phi - 1 = 0).
Se verifica que S(phi) = phi.

Paso 1 (subsecuencia impar): define b_k = a_{2k-1}. Entonces b_{k+1} = a_{2k+1} = S(a_{2k-1}) = S(b_k).
Como b_1 = a_1 = 1 <= phi y S es creciente en (0,+infty), para x <= phi se cumple S(x) <= S(phi) = phi.
Ademas, para x <= phi se tiene S(x) >= x porque:
S(x) - x = (2x+1)/(x+1) - x = (-x^2 + x + 1)/(x+1) >= 0  <=>  x^2 - x - 1 <= 0.
Luego (b_k) es creciente y acotada superiormente por phi, por tanto converge a algun L <= phi.

Paso 2 (subsecuencia par): define c_k = a_{2k}. Entonces c_{k+1} = a_{2k+2} = S(a_{2k}) = S(c_k).
Como c_1 = a_2 = 2 >= phi y para x >= phi se cumple S(x) <= x (por el mismo calculo), se deduce que (c_k) es decreciente.
Ademas, como S es creciente y S(phi)=phi, para x >= phi se tiene S(x) >= phi. Luego (c_k) esta acotada inferiormente por phi.
Por tanto (c_k) converge a algun M >= phi.

Paso 3 (igualar limites): como T es continua en (0,+infty), de b_k -> L se sigue T(b_k) -> T(L).
Pero T(b_k) = a_{2k} = c_k -> M, asi M = T(L) = 1 + 1/L.
Analogamente, de c_k -> M se obtiene a_{2k+1} = T(c_k) -> T(M) y por tanto L = T(M) = 1 + 1/M.
Resolviendo el sistema se obtiene L = M = phi.
Luego a_n -> phi = (1 + sqrt(5))/2.

### 13

Ejemplo: a_n = sin(n). Es acotada en [-1,1] y no converge; tiene infinitos limites subsecuenciales (de hecho denso en [-1,1]).

### 14

Sea a_n -> L y sea (a_{n_k}) una subsecuencia. Sea eps > 0.
Existe N tal que n >= N => |a_n - L| < eps.
Como n_k -> infty, existe K tal que k >= K => n_k >= N.
Entonces para k >= K: |a_{n_k} - L| < eps. Luego a_{n_k} -> L.

### 15

Sea (a_n) Cauchy. Toma eps = 1. Entonces existe N tal que m,n >= N => |a_n - a_m| < 1.
En particular, para n >= N: |a_n - a_N| < 1, asi |a_n| <= |a_N| + 1.
Define M = max(|a_1|, ..., |a_{N-1}|, |a_N| + 1). Entonces |a_n| <= M para todo n, asi es acotada.
