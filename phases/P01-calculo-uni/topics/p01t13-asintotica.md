# Asintotica: O(), o(), ~ y expansiones (ID: P01.T13)

## Scope

- Incluye: notacion Big-O/little-o, equivalencia asintotica (~), operaciones algebraicas, uso de Taylor para expansions locales, uso de asintotica para calcular limites y comparar crecimiento (x->0 y x->infty, n->infty).
- Excluye: asintotica avanzada (Stirling completo, metodo de Laplace, saddle point) que se ve en fases posteriores.

## Prereqs

- P01.T07 (Taylor con resto).
- P01.T11 (limites y series basicas, para comparar crecimiento).

## Core

### Definiciones

Sea g(x) != 0 cerca del punto de interes.

1. f(x) = O(g(x)) cuando x->a si existe C>0 y delta>0 tal que para 0<|x-a|<delta:
   |f(x)| <= C |g(x)|.

2. f(x) = o(g(x)) cuando x->a si f(x)/g(x) -> 0 cuando x->a.

3. f(x) ~ g(x) cuando x->a si f(x)/g(x) -> 1 cuando x->a.

Se definen analogamente para x->+infty (o n->infty) reemplazando "0<|x-a|<delta" por "x>M".

### Hechos minimos

1. Si f=o(g) entonces f=O(g).
2. Si f~g entonces f=g + o(g).
3. Algebra:
   - O(g)+O(g)=O(g)
   - O(g) * O(h) = O(gh)
   - o(g) + o(g) = o(g)
   - o(g) * O(h) = o(gh)
4. Si f=O(g) y g=O(h), entonces f=O(h).
5. Taylor local (x->0) con resto:
   - e^x = 1 + x + x^2/2 + O(x^3)
   - sin x = x - x^3/6 + O(x^5)
   - cos x = 1 - x^2/2 + O(x^4)
   - ln(1+x) = x - x^2/2 + O(x^3) (para |x|<1)
6. Expansiones se usan para limites: si f(x)=a_k x^k + o(x^k) y a_k != 0, entonces f(x)/x^k -> a_k.

## Variants

- V1: Asintotica en x->0 via Taylor.
- V2: Asintotica en x->infty via dividir por el termino dominante.
- V3: Comparar crecimiento: polinomios vs log vs exponencial.
- V4: Equivalencias utiles: (1+x)^\alpha = 1 + alpha x + O(x^2) (x->0).

## Worked examples (>= 5)

1. (V1) Calcular lim_{x->0} (e^x - 1 - x)/x^2.

   e^x = 1 + x + x^2/2 + O(x^3).
   Entonces e^x - 1 - x = x^2/2 + O(x^3).
   Divide por x^2:
   (e^x - 1 - x)/x^2 = 1/2 + O(x) -> 1/2.

2. (V1) Mostrar que sin x ~ x cuando x->0.

   sin x = x - x^3/6 + O(x^5) = x(1 - x^2/6 + O(x^4)).
   Entonces sin x / x -> 1, asi sin x ~ x.

3. (V2) Calcular lim_{n->infty} (2n^2 + 3n + 1)/(5n^2 - 7).

   Divide por n^2:
   (2 + 3/n + 1/n^2)/(5 - 7/n^2) -> 2/5.

4. (V4) Aproximar ln(1+x) para x pequeno y dar un bound de error.

   ln(1+x) = x - x^2/2 + O(x^3).
   En particular, para |x|<=1/2, existe C tal que |ln(1+x) - (x - x^2/2)| <= C |x|^3.
   (Si quieres un C explicito: usa resto de Taylor con 3ra derivada 2/(1+xi)^3.)

5. (V3) Comparar crecimiento: mostrar que ln n = o(n^a) para cualquier a>0 cuando n->infty.

   Hecho estandar: n^a crece mas rapido que ln n. Una forma:
   considera f(x)=ln x / x^a en x->infty. Deriva y muestra que tiende a 0 (por L'Hospital o analisis de derivada).
   En este nivel, se acepta como resultado base de comparacion de tasas.

6. (V2) Mostrar que (n+1)^2 - n^2 = O(n).

   (n+1)^2 - n^2 = 2n + 1, y |2n+1| <= 3n para n>=1. Luego es O(n).

## Exercises (15)

1. [A] Probar que x^2 = o(x) cuando x->0.
2. [A] Probar que x = o(x^2) cuando x->+infty.
3. [A] Probar que (n+1)/n = 1 + O(1/n) cuando n->infty.
4. [A] Calcular lim_{x->0} (sin x - x)/x^3.
5. [A] Calcular lim_{x->0} (ln(1+x) - x)/x^2.
6. [B] Probar: si f=O(g) y h=O(k), entonces f+h = O(g+k) y f h = O(gk).
7. [B] Probar: si f~g y g~h entonces f~h.
8. [B] Usar Taylor para mostrar que (1+x)^\alpha = 1 + alpha x + O(x^2) cuando x->0 (alpha fijo).
9. [B] Calcular lim_{x->0} (1 - cos x)/x^2.
10. [B] Calcular lim_{x->0} (e^x - 1)/x.
11. [C] Probar: si f=o(g) y g=o(h) entonces f=o(h).
12. [C] Probar: si f=O(g) y g=o(h), entonces f=o(h).
13. [C] Usar asintotica para decidir convergencia de la serie sum_{n>=1} (1/(n^2+n)) comparando con 1/n^2.
14. [C] Usar asintotica para decidir convergencia del integral int_1^{+infty} (1/(x^2+1)) dx comparando con 1/x^2.
15. [C] Probar que ln(1+x) = x + o(x) cuando x->0.

## Solutions

### 1

x^2 = o(x) cuando x->0 porque x^2/x = x -> 0.

### 2

x = o(x^2) cuando x->+infty porque x/x^2 = 1/x -> 0.

### 3

(n+1)/n = 1 + 1/n.
Como 1/n = O(1/n), se tiene (n+1)/n = 1 + O(1/n).

### 4

Taylor: sin x = x - x^3/6 + O(x^5).
Entonces sin x - x = -x^3/6 + O(x^5).
Divide por x^3: (sin x - x)/x^3 = -1/6 + O(x^2) -> -1/6.

### 5

Taylor: ln(1+x) = x - x^2/2 + O(x^3).
Entonces ln(1+x) - x = -x^2/2 + O(x^3).
Divide por x^2: (ln(1+x) - x)/x^2 = -1/2 + O(x) -> -1/2.

### 6

Si |f|<=C|g| y |h|<=D|k| cerca del punto, entonces:
|f+h| <= C|g| + D|k| <= max(C,D)(|g|+|k|), asi f+h = O(g+k).
Y |fh| <= CD |gk|, asi fh = O(gk).

### 7

Si f~g, entonces f/g -> 1. Si g~h, entonces g/h -> 1.
Entonces f/h = (f/g)(g/h) -> 1*1=1, asi f~h.

### 8

Sea f(x)=(1+x)^\alpha, con derivadas:
f(0)=1, f'(x)=alpha(1+x)^{\alpha-1}, asi f'(0)=alpha.
Taylor de orden 1:
f(x)=1 + alpha x + R_2(x), con R_2(x)=f''(xi) x^2/2 para algun xi entre 0 y x.
Como f'' es continua cerca de 0, |f''(xi)| es acotada, asi R_2(x)=O(x^2).

### 9

cos x = 1 - x^2/2 + O(x^4).
Entonces 1 - cos x = x^2/2 + O(x^4).
Divide por x^2: (1-cos x)/x^2 = 1/2 + O(x^2) -> 1/2.

### 10

e^x = 1 + x + O(x^2). Entonces (e^x - 1)/x = 1 + O(x) -> 1.

### 11

Si f/g -> 0 y g/h -> 0, entonces f/h = (f/g)(g/h) -> 0*0 = 0. Luego f=o(h).

### 12

Si f=O(g), existe C con |f|<=C|g|. Si g=o(h), entonces g/h ->0.
Entonces |f/h| <= C|g/h| -> 0, asi f=o(h).

### 13

1/(n^2+n) = 1/(n^2(1+1/n)) ~ 1/n^2.
Como sum 1/n^2 converge, por comparacion (o comparacion por limite) converge.

### 14

Para x>=1: 0 <= 1/(x^2+1) <= 1/x^2.
Como int_1^{+infty} 1/x^2 dx converge, por comparacion converge.

### 15

ln(1+x) = x - x^2/2 + O(x^3).
Entonces ln(1+x) - x = -x^2/2 + O(x^3) = o(x).
Equivalente: (ln(1+x) - x)/x -> 0.

