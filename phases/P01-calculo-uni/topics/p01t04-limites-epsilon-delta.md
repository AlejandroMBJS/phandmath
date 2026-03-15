# Limites de funciones (epsilon-delta, laterales) (ID: P01.T04)

## Scope

- Incluye: definicion epsilon-delta de limite en un punto, limites laterales, limites al infinito (finito e infinito), leyes basicas de limites, squeeze, criterio secuencial (como herramienta).
- Excluye: continuidad (P01.T05), derivadas (P01.T06), tecnicas de limites avanzadas (Taylor: P01.T07).

## Prereqs

- P01.T03 (secuencias y limites).

## Core

### Definiciones

- Limite en un punto: decimos que lim_{x->a} f(x) = L si para todo eps > 0 existe delta > 0 tal que
  0 < |x - a| < delta  implica  |f(x) - L| < eps.
- Limite lateral derecho: lim_{x->a+} f(x) = L si para todo eps > 0 existe delta > 0 tal que
  0 < x - a < delta  implica  |f(x) - L| < eps. Analogamente para a- con 0 < a - x < delta.
- Limite al infinito: lim_{x->+infty} f(x) = L si para todo eps > 0 existe M tal que x > M implica |f(x) - L| < eps.
  Analogamente x->-infty.
- Limite infinito: lim_{x->a} f(x) = +infty si para todo M > 0 existe delta > 0 tal que
  0 < |x-a| < delta implica f(x) > M. (Analogos para -infty, y para x->infty.)

### Resultados minimos

1. (Unicidad) Si lim_{x->a} f(x) = L y tambien = M, entonces L = M.
2. (Acotacion local) Si lim_{x->a} f(x) = L (finito), entonces f es acotada en algun entorno perforado de a:
   existe delta > 0 y K tal que 0 < |x-a| < delta => |f(x)| <= K.
3. (Leyes) Si lim f = L y lim g = M cuando x->a, entonces:
   - lim (f+g) = L+M
   - lim (fg) = LM
   - si M != 0 y g(x) != 0 cerca de a, lim (f/g) = L/M
4. (Squeeze) Si h(x) <= f(x) <= k(x) cerca de a y lim h = lim k = L, entonces lim f = L.
5. (Criterio secuencial) lim_{x->a} f(x) = L si y solo si para toda secuencia x_n -> a con x_n != a,
   se cumple f(x_n) -> L.
6. (Laterales) lim_{x->a} f(x) existe y vale L si y solo si existen ambos limites laterales y son iguales a L.

## Variants

- V1: Pruebas epsilon-delta directas (polinomios, lineales, potencias).
- V2: Racionales y factorizacion (cancelar terminos con cuidado: solo para x != a).
- V3: Squeeze/bounds (|sin|<=1, |cos|<=1, etc.).
- V4: Limites laterales e infinitos (vertical/horizontal behavior).
- V5: No existencia por criterio secuencial (dos subsecuencias con limites distintos).
- V6: Limites al infinito (dominant terms).

## Worked examples (>= 5)

1. (V1) Probar que lim_{x->2} (3x - 1) = 5.

   Sea eps > 0. Queremos |(3x-1) - 5| < eps.
   Observa: |(3x-1) - 5| = |3x - 6| = 3|x-2|.
   Basta imponer 3|x-2| < eps, es decir |x-2| < eps/3.
   Elige delta = eps/3. Entonces 0<|x-2|<delta => |(3x-1)-5|<eps.

2. (V1) Probar que lim_{x->1} x^2 = 1.

   Sea eps > 0. Queremos |x^2 - 1| < eps.
   Factoriza: |x^2 - 1| = |x-1||x+1|.
   Si ademas imponemos |x-1| < 1, entonces x in (0,2) y por tanto |x+1| < 3.
   Entonces |x^2 - 1| <= 3|x-1|.
   Para lograr |x^2 - 1| < eps basta pedir |x-1| < eps/3 junto con |x-1| < 1.
   Elige delta = min(1, eps/3).

3. (V2) Calcular lim_{x->1} (x^2 - 1)/(x - 1).

   Para x != 1, (x^2 - 1)/(x - 1) = (x-1)(x+1)/(x-1) = x+1.
   Entonces el limite es lim_{x->1} (x+1) = 2.
   Prueba epsilon-delta: |(x+1) - 2| = |x-1|, elige delta = eps.

4. (V3) Probar que lim_{x->0} x sin(1/x) = 0.

   Para x != 0: |x sin(1/x)| <= |x| porque |sin(1/x)| <= 1.
   Entonces -|x| <= x sin(1/x) <= |x|.
   Como lim_{x->0} |x| = 0, por squeeze se concluye el limite 0.
   Alternativa epsilon-delta: para eps>0, elige delta=eps y entonces |x|<delta => |x sin(1/x)|<=|x|<eps.

5. (V4) Probar que lim_{x->0+} 1/x = +infty.

   Sea M > 0. Elige delta = 1/M.
   Si 0 < x - 0 < delta, entonces 0 < x < 1/M, asi 1/x > M.
   Por definicion, lim_{x->0+} 1/x = +infty.

6. (V5) Mostrar que lim_{x->0} sin(1/x) no existe.

   Considera las secuencias:
   x_n = 1/(pi/2 + 2pi n)  y  y_n = 1/(3pi/2 + 2pi n).
   Entonces x_n -> 0 y y_n -> 0, y sin(1/x_n) = sin(pi/2 + 2pi n) = 1,
   mientras que sin(1/y_n) = sin(3pi/2 + 2pi n) = -1.
   Si existiera lim_{x->0} sin(1/x) = L, por el criterio secuencial tendriamos sin(1/x_n)->L y sin(1/y_n)->L,
   pero esos limites serian 1 y -1. Contradiccion. Luego el limite no existe.

## Exercises (15)

1. [A] Probar con epsilon-delta que lim_{x->3} (2x + 1) = 7.
2. [A] Calcular lim_{x->2} (x^2 - 4)/(x - 2).
3. [A] Calcular lim_{x->1} (x^3 - 1)/(x - 1).
4. [A] Calcular lim_{x->+infty} (5x^2 + 1)/(2x^2 - x).
5. [A] Probar que lim_{x->0} |x| = 0.
6. [B] Probar con epsilon-delta que lim_{x->0} x^2 = 0.
7. [B] Probar con epsilon-delta que lim_{x->a} x = a (a fijo).
8. [B] Probar usando squeeze que lim_{x->0} x^2 cos(1/x) = 0.
9. [B] Decidir si existe lim_{x->0} (|x|/x). Justifica.
10. [B] Probar que si lim_{x->a} f(x) = L entonces lim_{x->a} |f(x)| = |L|.
11. [C] Probar unicidad del limite: si lim_{x->a} f(x) = L y = M, entonces L=M.
12. [C] Probar (criterio secuencial, direccion "=>"): si lim_{x->a} f(x) = L y x_n -> a con x_n != a, entonces f(x_n) -> L.
13. [C] Probar la ley del producto: si lim f = L y lim g = M, entonces lim (fg) = LM. (Epsilon-delta.)
14. [C] Probar: si f(x) <= g(x) en algun entorno perforado de a y ambos limites existen, entonces lim f <= lim g.
15. [C] Probar: si lim_{x->a} f(x) = 0 y g esta acotada cerca de a, entonces lim_{x->a} f(x) g(x) = 0.

## Solutions

### 1

Sea eps > 0. Queremos |(2x+1) - 7| = |2x - 6| = 2|x-3| < eps.
Basta tomar delta = eps/2. Entonces 0<|x-3|<delta => |(2x+1)-7|<eps.

### 2

Para x != 2:
(x^2 - 4)/(x - 2) = (x-2)(x+2)/(x-2) = x+2.
Luego lim_{x->2} (x^2 - 4)/(x - 2) = lim_{x->2} (x+2) = 4.

### 3

x^3 - 1 = (x-1)(x^2 + x + 1).
Para x != 1: (x^3 - 1)/(x-1) = x^2 + x + 1.
Luego el limite en x->1 es 1 + 1 + 1 = 3.

### 4

Divide numerador y denominador por x^2:
(5 + 1/x^2)/(2 - 1/x) -> 5/2.

### 5

Sea eps > 0. Elige delta = eps. Si 0<|x-0|<delta, entonces | |x| - 0 | = |x| < eps.
Luego lim_{x->0} |x| = 0.

### 6

Sea eps > 0. Queremos |x^2 - 0| < eps, es decir x^2 < eps.
Elige delta = sqrt(eps). Si 0<|x|<delta entonces x^2 < eps.
Luego lim_{x->0} x^2 = 0.

### 7

Sea eps > 0. Queremos |x - a| < eps. Elige delta = eps.
Si 0<|x-a|<delta, entonces |x-a|<eps. Por definicion, lim_{x->a} x = a.

### 8

Para x != 0: |x^2 cos(1/x)| <= x^2 porque |cos(1/x)| <= 1.
Como x^2 -> 0 cuando x->0, por squeeze se concluye lim_{x->0} x^2 cos(1/x) = 0.

### 9

No existe. Si x->0+ entonces |x|/x = 1. Si x->0- entonces |x|/x = -1.
Como los limites laterales son distintos, el limite bilateral no existe.

### 10

Usa la desigualdad triangular inversa:
||f(x)| - |L|| <= |f(x) - L|.
Dado eps > 0, como f(x)->L existe delta tal que 0<|x-a|<delta => |f(x)-L|<eps.
Entonces tambien ||f(x)| - |L|| < eps, asi |f(x)| -> |L|.

### 11

Supongamos L != M. Sea eps = |L-M|/3 > 0.
Por lim f = L, existe delta1 tal que 0<|x-a|<delta1 => |f(x)-L|<eps.
Por lim f = M, existe delta2 tal que 0<|x-a|<delta2 => |f(x)-M|<eps.
Toma delta = min(delta1, delta2) y elige x con 0<|x-a|<delta (existe).
Entonces por triangular:
|L-M| <= |L - f(x)| + |f(x) - M| < eps + eps = 2eps = 2|L-M|/3,
contradiccion. Luego L=M.

### 12

Sea eps > 0. Como lim_{x->a} f(x) = L, existe delta > 0 tal que 0<|x-a|<delta => |f(x)-L|<eps.
Como x_n -> a, existe N tal que n >= N => |x_n - a| < delta.
Ademas x_n != a, asi 0<|x_n-a|<delta para n>=N. Entonces |f(x_n)-L|<eps para n>=N, asi f(x_n)->L.

### 13

Sea eps > 0. Queremos |f(x)g(x) - LM| < eps.
Suma y resta L g(x):
|f g - LM| = |f g - L g + L g - LM| = |(f-L)g + L(g-M)|
<= |f-L||g| + |L||g-M|.

Como g(x) -> M, existe delta0 tal que 0<|x-a|<delta0 => |g(x)-M| < 1.
Entonces |g(x)| <= |M| + 1 en ese entorno.

Ahora elige delta1 tal que 0<|x-a|<delta1 => |f(x)-L| < eps/(2(|M|+1)).
Elige delta2 tal que 0<|x-a|<delta2 => |g(x)-M| < eps/(2(1+|L|)).

Con delta = min(delta0, delta1, delta2) se tiene:
|f g - LM| <= |f-L|(|M|+1) + |L||g-M|
< eps/2 + |L| * eps/(2(1+|L|)) <= eps/2 + eps/2 = eps.
Luego lim (fg) = LM.

### 14

Supongamos por contradiccion que L = lim f > lim g = M.
Toma eps = (L-M)/3 > 0.
Entonces existe delta1 tal que 0<|x-a|<delta1 => f(x) > L - eps.
Y existe delta2 tal que 0<|x-a|<delta2 => g(x) < M + eps.
En el entorno con delta = min(delta1, delta2), se tendria f(x) > L - eps = M + 2eps > M + eps > g(x),
contradiccion con f(x) <= g(x). Luego L <= M.

### 15

Como g esta acotada cerca de a, existe delta0 y K tal que 0<|x-a|<delta0 => |g(x)| <= K.
Sea eps > 0. Como f(x)->0, existe delta1 tal que 0<|x-a|<delta1 => |f(x)| < eps/K (si K=0 es trivial).
Con delta = min(delta0, delta1):
|f(x)g(x)| <= |f(x)| |g(x)| <= (eps/K) * K = eps.
Luego lim f g = 0.

