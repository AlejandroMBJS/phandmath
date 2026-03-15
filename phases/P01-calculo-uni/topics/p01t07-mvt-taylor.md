# Teoremas de Rolle/MVT y Taylor con resto (ID: P01.T07)

## Scope

- Incluye: teorema de Rolle, teorema del valor medio (MVT), MVT de Cauchy (opcional), consecuencias tipicas (monotonia, Lipschitz via cota de derivada), teorema de Taylor con resto (forma de Lagrange y bound de error).
- Excluye: series infinitas (P01.T11/P01.T12), metodos avanzados de limites (p. ej. L'Hospital) como herramienta sistematica.

## Prereqs

- P01.T06 (derivada).
- Recomendado: P01.T05 (continuidad).

## Core

### Teoremas (enunciados)

1. (Rolle) Si f es continua en [a,b], diferenciable en (a,b) y f(a)=f(b), entonces existe c in (a,b) tal que f'(c)=0.

2. (MVT) Si f es continua en [a,b] y diferenciable en (a,b), entonces existe c in (a,b) tal que
   f'(c) = (f(b)-f(a))/(b-a).

3. (MVT de Cauchy) Si f,g son continuas en [a,b], diferenciables en (a,b) y g'(x) != 0 en (a,b),
   entonces existe c in (a,b) tal que
   (f'(c))/(g'(c)) = (f(b)-f(a))/(g(b)-g(a)).

4. (Taylor con resto, orden n) Si f tiene derivadas hasta orden n+1 en un intervalo que contiene a y x,
   entonces existe xi entre a y x tal que
   f(x) = sum_{k=0}^n f^{(k)}(a)/k! * (x-a)^k + R_{n+1}(x),
   con resto en forma de Lagrange:
   R_{n+1}(x) = f^{(n+1)}(xi)/(n+1)! * (x-a)^{n+1}.

### Consecuencias utiles

1. Si f'(x)=0 para todo x en (a,b) y f es continua en [a,b], entonces f es constante en [a,b].
2. Si f'(x) >= 0 en (a,b), entonces f es creciente en [a,b] (y si >0 entonces estrictamente).
3. (Lipschitz via derivada acotada) Si |f'(x)| <= M en (a,b), entonces para todo x,y en [a,b]:
   |f(x)-f(y)| <= M |x-y|.
4. (Error Taylor) Si |f^{(n+1)}(t)| <= K para todo t entre a y x, entonces
   |R_{n+1}(x)| <= K/(n+1)! * |x-a|^{n+1}.

## Variants

- V1: Aplicar Rolle para existencia de puntos criticos.
- V2: Aplicar MVT para monotonia y Lipschitz bounds.
- V3: Aplicar MVT para desigualdades (log/exp/potencias) sin series.
- V4: Taylor para aproximacion local con cota de error.
- V5: Taylor para limites y cancelaciones (p. ej. (e^x-1-x)/x^2).
- V6: Cauchy MVT para razones (cuando la estructura es f/g).

## Worked examples (>= 5)

1. (V1) (Rolle) Probar que la ecuacion x^2 - 1 = 0 tiene sus raices separadas por un punto donde la derivada se anula.

   f(x)=x^2-1 tiene f(-1)=0 y f(1)=0. Es continua en [-1,1] y diferenciable en (-1,1).
   Por Rolle existe c in (-1,1) tal que f'(c)=0.
   Como f'(x)=2x, se obtiene c=0.

2. (V2) (Lipschitz) Probar que |sin x - sin y| <= |x-y| para todo x,y.

   Sea f(t)=sin t. Para cualquier x,y, por MVT existe c entre x e y tal que:
   sin x - sin y = f'(c)(x-y) = cos(c)(x-y).
   Tomando valores absolutos: |sin x - sin y| = |cos c| |x-y| <= 1 * |x-y|.

3. (V3) Probar que ln(1+x) <= x para todo x > -1.

   Considera f(t)=ln(1+t) en el intervalo entre 0 y x (si x<0, es [x,0]).
   f es continua y diferenciable para t>-1. Por MVT existe c entre 0 y x tal que:
   ln(1+x) - ln(1+0) = f'(c)(x-0) = (1/(1+c)) x.
   Si x>0, entonces c in (0,x) => 1+c > 1 => x/(1+c) < x.
   Si -1 < x < 0, entonces c in (x,0) => 0 < 1+c < 1 y x<0 => x/(1+c) <= x.
   En ambos casos, ln(1+x) <= x.

4. (V4) Taylor de orden 2 para e^x alrededor de 0 y bound del error para |x| <= 1.

   Como e^x tiene derivadas de todo orden y f^{(3)}(t)=e^t, Taylor con n=2 da:
   e^x = 1 + x + x^2/2 + R_3(x),
   con R_3(x) = e^{xi}/3! * x^3 para algun xi entre 0 y x.
   Si |x| <= 1, entonces xi esta entre -1 y 1, asi |e^{xi}| <= e.
   Entonces |R_3(x)| <= e/6 * |x|^3.

5. (V5) Calcular lim_{x->0} (e^x - 1 - x)/x^2 usando Taylor.

   Por el ejemplo anterior:
   e^x - 1 - x = x^2/2 + R_3(x), con |R_3(x)| <= e/6 |x|^3 para |x| small.
   Divide por x^2 (x!=0):
   (e^x - 1 - x)/x^2 = 1/2 + R_3(x)/x^2.
   Como |R_3(x)/x^2| <= (e/6)|x| -> 0, el limite es 1/2.

6. (V4) Taylor para sin(x) y bound de error:

   f(x)=sin x. Alrededor de 0, con n=3:
   sin x = x - x^3/3! + R_5(x),
   con R_5(x) = f^{(5)}(xi)/5! * x^5 para algun xi entre 0 y x.
   Como f^{(5)} = cos y |cos| <= 1:
   |R_5(x)| <= |x|^5/120.

## Exercises (15)

1. [A] (MVT) Probar que si f'(x)=0 para todo x en (a,b) entonces f es constante en [a,b].
2. [A] (MVT) Probar que si |f'(x)| <= M en (a,b), entonces |f(x)-f(y)| <= M|x-y| para todo x,y en [a,b].
3. [A] Probar que |e^x - e^y| <= e^{max(x,y)} |x-y| para todo x,y.
4. [A] Usando MVT, probar que para x>0: ln x <= x - 1.
5. [A] Usando MVT, probar que para x>-1: |ln(1+x)| <= |x|/(1+min(x,0)).
6. [B] (Rolle) Probar que un polinomio de grado n tiene a lo mas n raices reales distintas.
7. [B] Usando Taylor, calcular lim_{x->0} (sin x - x)/x^3.
8. [B] Probar que cos x >= 1 - x^2/2 para todo x (sugerencia: estudia g(x)=cos x - 1 + x^2/2).
9. [B] (MVT) Probar que para x,y >= m > 0: |sqrt{x} - sqrt{y}| <= |x-y|/(2sqrt{m}).
10. [B] (Cauchy MVT) Probar que si f'/g' es constante en (a,b) y g(b)!=g(a), entonces (f(b)-f(a))/(g(b)-g(a)) = f'/g'. (Formaliza.)
11. [C] Usando MVT, probar que si f' es continua y f'(x) > 0 en (a,b), entonces f es estrictamente creciente en [a,b].
12. [C] Usando Taylor con resto, dar un bound para |sqrt{1+x} - (1 + x/2)| cuando |x| <= 1/2.
13. [C] Usando Taylor, derivar una cota para |sin x| en terminos de |x| (por ejemplo, |sin x| <= |x|).
14. [C] Probar que si f es dos veces diferenciable y f''(x) >= 0 en (a,b), entonces f es convexa en [a,b]. (Esquema aceptable usando MVT.)
15. [C] Sea f diferenciable y sea a<b. Probar que existe c in (a,b) tal que f(b) = f(a) + f'(c)(b-a). (Es MVT; pero pide que lo presentes como consecuencia de Rolle.)

## Solutions

### 1

Toma x<y en [a,b]. Aplica MVT a f en [x,y]:
existe c in (x,y) con f'(c) = (f(y)-f(x))/(y-x).
Como f'(c)=0, se obtiene f(y)=f(x). Como x,y eran arbitrarios, f es constante.

### 2

Sea x,y en [a,b], x!=y. Por MVT existe c entre x e y tal que:
f(x)-f(y) = f'(c)(x-y).
Entonces |f(x)-f(y)| = |f'(c)| |x-y| <= M|x-y|.

### 3

Aplica MVT a f(t)=e^t entre x e y. Existe c entre x e y con:
e^x - e^y = e^c (x-y).
Entonces |e^x - e^y| = e^c |x-y| <= e^{max(x,y)} |x-y|.

### 4

Sea f(t)=ln t en [1,x] si x>=1, o [x,1] si 0<x<1. Por MVT existe c entre 1 y x:
ln x - ln 1 = f'(c)(x-1) = (1/c)(x-1).
Si x>=1 entonces c in [1,x] => 1/c <= 1, asi ln x <= x-1.
Si 0<x<1 entonces c in [x,1] => 1/c >= 1 y (x-1)<0, asi (1/c)(x-1) <= (x-1). Luego ln x <= x-1.

### 5

Por MVT aplicado a ln(1+t) entre 0 y x (o x y 0), existe c entre 0 y x tal que:
ln(1+x) = x/(1+c).
Tomando absoluto:
|ln(1+x)| = |x|/(1+c).
Si x>=0, entonces c in [0,x] => 1+c >= 1, asi |ln(1+x)| <= |x|.
Si -1<x<0, entonces c in [x,0] => 1+c >= 1+x > 0, asi |ln(1+x)| <= |x|/(1+x).
Esto equivale a la cota dada porque 1+min(x,0) = 1 si x>=0 y = 1+x si x<0.

### 6

Sea p un polinomio de grado n. Si tuviera n+1 raices reales distintas r1<...<r_{n+1},
entonces aplicando Rolle a p en cada [r_i, r_{i+1}] se obtiene que p' tiene al menos n raices distintas.
Repitiendo el argumento, p^{(n)} tendria al menos 1 raiz real.
Pero p^{(n)} es constante no nula (n! * coeficiente lider), contradiccion.
Luego p no puede tener mas de n raices reales distintas.

### 7

Taylor:
sin x = x - x^3/6 + R_5(x) con R_5(x)=O(x^5).
Entonces sin x - x = -x^3/6 + R_5(x).
Divide por x^3:
(sin x - x)/x^3 = -1/6 + R_5(x)/x^3.
Como |R_5(x)| <= |x|^5/120, se tiene |R_5(x)/x^3| <= |x|^2/120 -> 0.
Luego el limite es -1/6.

### 8

Define g(x) = cos x - 1 + x^2/2.
Entonces g(0)=0 y g'(x) = -sin x + x, asi g'(0)=0.
Derivando otra vez: g''(x) = -cos x + 1 = 1 - cos x >= 0 para todo x (porque cos x <= 1).
Luego g es convexa en R. Una funcion convexa con derivada 0 en un punto tiene ahi un minimo global, asi g(x) >= g(0)=0.
Por tanto cos x - 1 + x^2/2 >= 0, es decir cos x >= 1 - x^2/2 para todo x.

### 9

Sea f(t)=sqrt(t) en [m, +infty). Entonces f es diferenciable y f'(t)=1/(2sqrt(t)).
Para x,y >= m, por MVT existe c entre x e y tal que:
sqrt(x) - sqrt(y) = f'(c)(x-y) = (x-y)/(2sqrt(c)).
Como c >= m, se tiene 1/(2sqrt(c)) <= 1/(2sqrt(m)).
Tomando absoluto:
|sqrt(x) - sqrt(y)| <= |x-y|/(2sqrt(m)).

### 10

Si f'/g' = K constante, entonces por integrar "diferenciales" o por Cauchy MVT:
Por Cauchy MVT existe c con (f(b)-f(a))/(g(b)-g(a)) = f'(c)/g'(c) = K.
Esto prueba la igualdad.

### 11

Toma x<y. Por MVT existe c in (x,y) con f(y)-f(x) = f'(c)(y-x).
Si f'(c)>0 y y-x>0, entonces f(y)-f(x)>0, asi f(y)>f(x). Luego f es estrictamente creciente.

### 12

Usa Taylor de sqrt{1+x} en 0: f(x)=(1+x)^{1/2}.
f(0)=1, f'(x)=1/(2sqrt{1+x}), f'(0)=1/2.
El resto de orden 2: f(x) = 1 + x/2 + R_2(x), con
R_2(x) = f''(xi)/2 * x^2 para algun xi entre 0 y x.
Se calcula f''(t) = -(1)/(4(1+t)^{3/2}).
Si |x|<=1/2, entonces 1+xi >= 1/2, asi |f''(xi)| <= 1/(4*(1/2)^{3/2}) = 1/(4*(sqrt(1/8))) = 1/(4*(1/(2sqrt(2)))) = sqrt(2)/2.
Entonces |R_2(x)| <= (|f''(xi)|/2) x^2 <= (sqrt(2)/4) x^2.

### 13

Por MVT ya vimos |sin x - sin 0| <= |x-0|, o sea |sin x| <= |x|.
Alternativamente, Taylor: sin x = x + O(x^3), pero MVT da la cota global.

### 14

Esquema:
Para x<y, aplica MVT a f' en [x,y]:
existe c in (x,y) con f'(y)-f'(x) = f''(c)(y-x) >= 0, asi f' es creciente.
Una funcion con derivada creciente es convexa (se puede demostrar con la caracterizacion de convexidad via pendientes secantes).

### 15

Define g(x) = f(x) - [(f(b)-f(a))/(b-a)](x-a).
Entonces g(a)=f(a), g(b)=f(b) - (f(b)-f(a)) = f(a), asi g(a)=g(b).
Por Rolle existe c in (a,b) con g'(c)=0.
Pero g'(x)=f'(x) - (f(b)-f(a))/(b-a). Entonces f'(c)=(f(b)-f(a))/(b-a),
equivalentemente f(b)=f(a)+f'(c)(b-a).
