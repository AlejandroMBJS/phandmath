# Series: convergencia y tests (ID: P01.T11)

## Scope

- Incluye: definicion de serie, sumas parciales, convergencia/divergencia, convergencia absoluta vs condicional, series geometricas y p-series, tests de comparacion, razon (ratio), raiz (root), alternantes (Leibniz), telescopicas, integral test (puente con P01.T10).
- Excluye: series de potencia y Taylor (P01.T12) y resultados avanzados (reordenamientos, sumacion de Cesaro, etc.).

## Prereqs

- P01.T03 (limites).
- Recomendado: P01.T10 (integrales impropias) para integral test.

## Core

### Definiciones

- Serie: sum_{n=1}^\infty a_n, donde (a_n) es una sucesion real.
- Sumas parciales: s_N = sum_{n=1}^N a_n.
- Convergencia: la serie converge si s_N -> S (finito). Entonces sum a_n = S.
- Divergencia: s_N no converge (puede ir a +infty, -infty u oscilar).
- Convergencia absoluta: sum |a_n| converge.
- Convergencia condicional: sum a_n converge pero sum |a_n| diverge.

### Hechos y tests minimos

1. (Condicion necesaria) Si sum a_n converge, entonces a_n -> 0.

2. (Geometrica) Para |r| < 1:
   sum_{n=0}^\infty r^n = 1/(1-r).
   Si |r| >= 1, diverge.

3. (p-serie) sum_{n=1}^\infty 1/n^p converge <=> p>1.

4. (Comparacion directa) Si 0 <= a_n <= b_n para n grandes y sum b_n converge, entonces sum a_n converge.
   Si 0 <= b_n <= a_n para n grandes y sum b_n diverge, entonces sum a_n diverge.

5. (Comparacion por limite) Si a_n, b_n >= 0 y a_n/b_n -> c con 0 < c < +infty, entonces sum a_n y sum b_n convergen o divergen juntos.

6. (Razon / d'Alembert) Si a_n != 0 eventualmente y L = lim_{n->infty} |a_{n+1}/a_n| existe:
   - si L < 1, sum a_n converge absolutamente
   - si L > 1 (o = +infty), diverge
   - si L = 1, inconcluso

7. (Raiz / Cauchy) Si L = limsup_{n->infty} |a_n|^{1/n}:
   - si L < 1, converge absolutamente
   - si L > 1, diverge
   - si L = 1, inconcluso

8. (Alternante / Leibniz) Si a_n es decreciente y a_n -> 0, entonces sum_{n=1}^\infty (-1)^{n+1} a_n converge.
   Ademas, el error del truncamiento satisface |S - s_N| <= a_{N+1}.

9. (Telescopica) Si a_n = u_n - u_{n+1}, entonces sum_{n=1}^N a_n = u_1 - u_{N+1}.
   Converge si u_{N} tiene limite finito.

10. (Integral test, esquema) Si f es positiva, continua y decreciente en [1,+infty) y a_n = f(n),
    entonces sum a_n converge <=> int_1^{+infty} f(x) dx converge.

## Variants

- V1: Identificar una serie modelo (geometrica/p) y reducir por comparacion.
- V2: Ratio/root para factoriales y exponenciales.
- V3: Alternantes y error de aproximacion.
- V4: Telescopicas y descomposicion en fracciones parciales simples.
- V5: Integral test para series tipo 1/(n (ln n)^p) (mas adelante) y p-series.

## Worked examples (>= 5)

1. (V1) Calcular sum_{n=0}^\infty (1/2)^n.

   Es geometrica con r=1/2, asi suma = 1/(1-1/2) = 2.

2. (V1) Determinar convergencia de sum_{n=1}^\infty 1/(n^2+1).

   Para n>=1: 0 <= 1/(n^2+1) <= 1/n^2.
   Como sum 1/n^2 converge (p=2>1), por comparacion converge.

3. (V4) Calcular sum_{n=1}^\infty 1/(n(n+1)).

   Descompone: 1/(n(n+1)) = 1/n - 1/(n+1).
   Entonces la suma parcial:
   s_N = sum_{n=1}^N (1/n - 1/(n+1)) = 1 - 1/(N+1).
   Al tomar N->infty, s_N -> 1. La serie converge a 1.

4. (V3) Convergencia de la serie alternante armonica sum_{n=1}^\infty (-1)^{n+1}/n.

   Aqui a_n=1/n es decreciente y a_n->0, asi por Leibniz converge.
   No converge absolutamente porque sum 1/n diverge. Es convergencia condicional.

5. (V2) Convergencia de sum_{n=0}^\infty 3^n/n!.

   Ratio test:
   a_n = 3^n/n!, entonces a_{n+1}/a_n = 3/(n+1).
   |a_{n+1}/a_n| -> 0 < 1, asi converge absolutamente.

6. (V2) Divergencia de sum_{n=1}^\infty n!/3^n.

   a_n = n!/3^n. Entonces a_{n+1}/a_n = (n+1)/3 -> +infty.
   En particular, el cociente > 1 para n grande, asi a_n no tiende a 0. La serie diverge.

## Exercises (15)

1. [A] Calcular sum_{n=0}^\infty (3/5)^n.
2. [A] Determinar si converge sum_{n=1}^\infty 1/n^2.
3. [A] Probar que sum_{n=1}^\infty 1/n diverge.
4. [A] Calcular sum_{n=1}^\infty 1/(n(n+1)).
5. [A] Determinar si converge sum_{n=1}^\infty (-1)^{n+1}/n y si es absoluta o condicional.
6. [B] Determinar convergencia de sum_{n=1}^\infty (n+1)/2^n.
7. [B] Determinar convergencia de sum_{n=1}^\infty n/3^n.
8. [B] Usar ratio test para decidir convergencia de sum_{n=1}^\infty n!/3^n.
9. [B] Usar ratio test para decidir convergencia de sum_{n=0}^\infty 3^n/n!.
10. [B] Usar root test para decidir convergencia de sum_{n=1}^\infty (2/3)^n.
11. [C] Probar: si sum a_n converge, entonces a_n -> 0.
12. [C] Probar: si sum |a_n| converge entonces sum a_n converge.
13. [C] Probar Leibniz: si a_n decrece a 0, entonces sum (-1)^{n+1} a_n converge.
14. [C] Probar que sum_{n=1}^\infty 1/n diverge usando el integral test.
15. [C] Dar un ejemplo de una serie que diverge aunque a_n -> 0, y explicar por que no contradice la condicion necesaria.

## Solutions

### 1

Geometrica con r=3/5:
sum_{n=0}^\infty (3/5)^n = 1/(1-3/5) = 1/(2/5) = 5/2.

### 2

Es p-serie con p=2>1, converge.

### 3

Una prueba clasica por agrupacion:
1 + 1/2 + (1/3+1/4) + (1/5+...+1/8) + ...
En el bloque de 2^{k-1} terminos desde n=2^{k-1}+1 hasta 2^k, cada termino >= 1/2^k.
Entonces la suma del bloque >= 2^{k-1} * (1/2^k) = 1/2.
Como hay infinitos bloques con contribucion >= 1/2, la serie diverge a +infty.

### 4

Telescopica:
1/(n(n+1)) = 1/n - 1/(n+1).
Suma parcial s_N = 1 - 1/(N+1) -> 1.

### 5

a_n=1/n decrece y a_n->0, entonces por Leibniz converge.
No es absoluta porque sum |(-1)^{n+1}/n| = sum 1/n diverge. Es condicional.

### 6

Para n>=1, (n+1)/2^n <= 2n/2^n = n/2^{n-1}.
Se sabe (por ratio o por comparar con una geometrica) que sum n/2^n converge.
Por ejemplo ratio:
a_n = (n+1)/2^n, entonces a_{n+1}/a_n = (n+2)/(2(n+1)) -> 1/2 < 1.
Luego converge absolutamente.

### 7

a_n = n/3^n. Ratio:
a_{n+1}/a_n = (n+1)/3^{n+1} * 3^n/n = (n+1)/(3n) -> 1/3 < 1.
Converge.

### 8

Ya visto: a_{n+1}/a_n = (n+1)/3 -> +infty, luego a_n no -> 0 y la serie diverge.

### 9

a_n = 3^n/n!. Ratio:
a_{n+1}/a_n = 3/(n+1) -> 0 < 1. Converge absolutamente.

### 10

Es geometrica con r=2/3, converge (|r|<1).
Root test: |a_n|^{1/n} = 2/3 < 1, converge.

### 11

Si sum a_n converge, entonces s_N -> S.
Pero a_{N} = s_N - s_{N-1}. Como s_N -> S y s_{N-1} -> S, se tiene a_N -> S - S = 0.

### 12

Si sum |a_n| converge, entonces las sumas parciales de |a_n| son Cauchy.
Para m>n:
|sum_{k=n+1}^m a_k| <= sum_{k=n+1}^m |a_k|.
Como el lado derecho -> 0 cuando n,m->infty, se concluye que las sumas parciales de a_n son Cauchy y por tanto convergen.

### 13

Sea s_N = sum_{n=1}^N (-1)^{n+1} a_n con a_n decreciente a 0.
Observa las sumas pares e impares:
s_{2m} = (a_1-a_2) + ... + (a_{2m-1}-a_{2m}) >= 0 y es creciente (porque agregas un termino no negativo).
s_{2m+1} = s_{2m} + a_{2m+1} es decreciente y acotada inferiormente por s_{2m}.
Ademas, s_{2m+1} - s_{2m} = a_{2m+1} -> 0.
Entonces ambas subsecuencias convergen al mismo limite S, y por tanto s_N -> S. La serie converge.
El bound del resto se obtiene porque S esta entre s_N y s_{N+1}.

### 14

Integral test con f(x)=1/x, positiva y decreciente:
int_1^{+infty} 1/x dx = ln x |_1^{+infty} = +infty.
Luego sum_{n=1}^\infty 1/n diverge.

### 15

Ejemplo: a_n = 1/n. Se tiene a_n -> 0 pero la serie sum 1/n diverge (armonica).
No contradice la condicion necesaria porque "a_n -> 0" no es suficiente para convergencia; es solo necesaria.

