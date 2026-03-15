# Reales e inecuaciones (ID: P01.T01)

## Scope

- Incluye: propiedades basicas de R como conjunto ordenado, valor absoluto, desigualdades utiles, supremo/infimo.
- Excluye: construccion formal de R, teoria completa de espacios metricos (ver P03).

## Prereqs

- Ninguno.

## Core

### Definiciones

- Orden: para a, b en R, se cumple exactamente una de {a < b, a = b, a > b}.
- Intervalos: (a,b), [a,b], etc.
- Valor absoluto: |x| = x si x >= 0; |x| = -x si x < 0.
- Acotacion: S \\subset R esta acotado superiormente si existe M tal que s <= M para todo s en S.
- Supremo: sup S es el menor cota superior de S (si existe). Analogamente inf S.

### Resultados minimos

1. (Triangular) |x + y| <= |x| + |y|.
2. (Triangular inversa) ||x| - |y|| <= |x - y|.
3. |x| <= a  <=>  -a <= x <= a (para a >= 0).
4. Si S no es vacio y esta acotado superiormente, entonces existe sup S en R (completitud).
5. Propiedades de sup:
   - Si c es cota superior de S, entonces sup S <= c.
   - Para todo eps > 0 existe s in S tal que sup S - eps < s <= sup S.

## Variants

- V1: Inecuaciones con valor absoluto (convertir a dobles desigualdades).
- V2: Bounds con triangular y triangular inversa.
- V3: Sup/inf en conjuntos definidos por desigualdades.
- V4: Inecuaciones clasicas (AM-GM, Bernoulli) como herramientas de bounds.
- V5: Inecuaciones en forma "cuadratica" (completar cuadrado / discriminante) para bounds.

## Worked examples (>= 5)

1. (V1) Resolver |2x - 3| <= 5.

   |2x - 3| <= 5  <=>  -5 <= 2x - 3 <= 5
   <=>  -2 <= 2x <= 8
   <=>  -1 <= x <= 4.

2. (V2) Probar que para todo x en R: |x| - 1 <= |x - 1| <= |x| + 1.

   Por triangular: |x - 1| = |x + (-1)| <= |x| + 1.

   Por triangular inversa: ||x| - |1|| <= |x - 1|, o sea | |x| - 1 | <= |x - 1|.
   En particular, |x| - 1 <= |x - 1|.

3. (V3) Calcular sup S para S = { x en R : x^2 < 2 }.

   S = (-sqrt(2), sqrt(2)).
   Cotas superiores: cualquier M >= sqrt(2) es cota superior. El menor es sqrt(2).
   Por lo tanto sup S = sqrt(2) e inf S = -sqrt(2).

4. (V4) Probar que para x >= 0: 1 + x <= e^x y dar un bound simple para e^x - 1.

   (Bernoulli / convexidad) La funcion e^x es convexa y su recta tangente en 0 es 1 + x, asi que
   e^x >= 1 + x para todo x.

   Luego e^x - 1 >= x. Para un bound superior simple en [0,1], usa la serie:
   e^x = 1 + x + x^2/2! + ... <= 1 + x + x^2 * (1/2 + 1/6 + 1/24 + ...) <= 1 + x + x^2
   asi que e^x - 1 <= x + x^2 para x en [0,1].

5. (V5) Encontrar el minimo de f(x) = x^2 - 6x + 10 y un bound inferior global.

   Completar cuadrado:
   f(x) = (x^2 - 6x + 9) + 1 = (x - 3)^2 + 1.
   Como (x - 3)^2 >= 0, se tiene f(x) >= 1 para todo x, y el minimo es 1 en x = 3.

## Exercises (15)

1. [A] Resuelve |3x + 1| < 7.
2. [A] Probar que ||x| - |y|| <= |x - y| para todo x,y en R.
3. [A] Si |x - 2| <= 0.1, da un intervalo que contenga a x.
4. [A] Sea S = {1 - 1/n : n en N}. Encuentra sup S e inf S.
5. [A] Sea S = {x en R : x < 1}. Encuentra sup S (en R) e indica si pertenece a S.
6. [B] Sea S = {x in R : x^2 <= 5}. Calcula sup S e inf S.
7. [B] Probar que si a <= b entonces |a| - |b| <= |a - b|.
8. [B] Probar que para todo x: |x| <= 1 + x^2.
9. [B] Probar que si 0 <= x <= 1 entonces 1/(1+x) >= 1 - x.
10. [B] Probar que para x >= 0 se cumple sqrt(1 + x) <= 1 + x/2.
11. [C] Sea S no vacio y acotado superiormente. Probar que sup(S + c) = sup(S) + c, donde S + c = {s + c : s in S}.
12. [C] Sea S no vacio y acotado superiormente. Probar que sup(aS) = a sup(S) si a >= 0, donde aS = {as : s in S}.
13. [C] Construye un conjunto S acotado superiormente cuyo supremo no pertenece a S.
14. [C] Sea S = { x in R : x^2 < 2 }. Probar usando la propiedad epsilon del supremo que sup S = sqrt(2).
15. [C] Sea f(x) = (x - 1)^2 + (x + 2)^2. Encuentra el minimo y un bound inferior global.

## Solutions

### 1

|3x + 1| < 7  <=>  -7 < 3x + 1 < 7
<=>  -8 < 3x < 6
<=>  -8/3 < x < 2.

### 2

Por triangular:
|x| = |(x - y) + y| <= |x - y| + |y|  =>  |x| - |y| <= |x - y|.
Intercambiando x,y:
|y| - |x| <= |y - x| = |x - y|.
Luego -|x - y| <= |x| - |y| <= |x - y|, y por tanto ||x| - |y|| <= |x - y|.

### 3

|x - 2| <= 0.1  <=>  -0.1 <= x - 2 <= 0.1  <=>  1.9 <= x <= 2.1.

### 4

S = {1 - 1/n}. Como 1 - 1/n < 1 para todo n, 1 es cota superior.
Ademas, dado eps > 0, elige n > 1/eps, entonces 1 - 1/n > 1 - eps.
Luego sup S = 1.
El menor valor ocurre en n=1: 1 - 1 = 0, asi que inf S = 0 y pertenece a S.

### 5

S = (-infty, 1). 1 es cota superior y es la menor (si c < 1 entonces no es cota superior).
Luego sup S = 1. No pertenece a S porque S requiere x < 1.

### 6

x^2 <= 5  <=>  -sqrt(5) <= x <= sqrt(5).
Luego sup S = sqrt(5), inf S = -sqrt(5).

### 7

Si a <= b, entonces b = a + (b - a) con (b - a) >= 0.
Aplicando la desigualdad de (2) con x = b y y = a:
||b| - |a|| <= |b - a| = b - a.
En particular, |a| - |b| <= b - a = |a - b|.

### 8

Si |x| <= 1, entonces |x| <= 1 <= 1 + x^2.
Si |x| > 1, entonces x^2 > |x|, asi que |x| < x^2 <= 1 + x^2.
En ambos casos, |x| <= 1 + x^2.

### 9

Para 0 <= x <= 1:
1/(1+x) >= 1 - x  <=>  1 >= (1 - x)(1 + x) = 1 - x^2,
lo cual es cierto porque x^2 >= 0.

### 10

Para x >= 0:
sqrt(1 + x) <= 1 + x/2.
Como ambos lados son >= 0, se puede elevar al cuadrado:
1 + x <= (1 + x/2)^2 = 1 + x + x^2/4,
que es cierto porque x^2/4 >= 0.

### 11

Sea m = sup S.
Primero, m + c es cota superior de S + c: para todo s in S, s <= m => s + c <= m + c.
Si u es otra cota superior de S + c, entonces para todo s in S, s + c <= u => s <= u - c,
asi u - c es cota superior de S, luego m <= u - c, es decir m + c <= u.
Por definicion, sup(S + c) = m + c.

### 12

Sea m = sup S y a >= 0.
Para todo s in S, s <= m => as <= am, asi am es cota superior de aS.
Si u es cota superior de aS, entonces as <= u para todo s, y si a > 0 entonces s <= u/a,
asi u/a es cota superior de S, luego m <= u/a, es decir am <= u.
Por definicion, sup(aS) = am.
Si a = 0, entonces aS = {0} y sup(aS) = 0 = a sup(S).

### 13

Ejemplo: S = (0,1) es acotado superiormente y sup S = 1, pero 1 no pertenece a S.

### 14

Sea S = {x : x^2 < 2}. Primero, sqrt(2) es cota superior porque si x^2 < 2 entonces |x| < sqrt(2) y por tanto x < sqrt(2).
Ahora sea eps > 0. Queremos un s in S con sqrt(2) - eps < s <= sqrt(2).

Caso 1: eps >= 2*sqrt(2). Toma s = 0. Entonces s in S (porque 0^2 < 2) y sqrt(2) - eps <= -sqrt(2) < 0 = s.

Caso 2: 0 < eps < 2*sqrt(2). Toma s = sqrt(2) - eps/2. Entonces s > sqrt(2) - eps.
Ademas:
s^2 = (sqrt(2) - eps/2)^2 = 2 - eps*sqrt(2) + eps^2/4 = 2 - eps*(sqrt(2) - eps/4) < 2,
porque sqrt(2) - eps/4 > 0 en este caso.
Luego s in S y cumple sqrt(2) - eps < s <= sqrt(2).

Por la caracterizacion epsilon del supremo, sup S = sqrt(2).

### 15

f(x) = (x - 1)^2 + (x + 2)^2
     = (x^2 - 2x + 1) + (x^2 + 4x + 4)
     = 2x^2 + 2x + 5
     = 2(x^2 + x) + 5
     = 2((x + 1/2)^2 - 1/4) + 5
     = 2(x + 1/2)^2 + 9/2.
Luego f(x) >= 9/2, con igualdad en x = -1/2. El minimo es 9/2.
