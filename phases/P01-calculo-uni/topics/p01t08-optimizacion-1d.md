# Optimizacion 1D: extremos, convexidad, desigualdades (ID: P01.T08)

## Scope

- Incluye: puntos criticos, extremos locales/globales, pruebas de monotonia via signo de f', pruebas de convexidad/concavidad via f'', tests de primera/segunda derivada, optimizacion en intervalos cerrados, uso de derivadas para desigualdades clasicas.
- Excluye: optimizacion multivariable (P02/P03) y optimizacion convexa general (P07/P08).

## Prereqs

- P01.T07 (MVT/Taylor).

## Core

### Definiciones

- Punto critico: a es critico si f'(a)=0 o f' no existe en a (pero f si esta definida).
- Max/min local: f(a) >= f(x) (o <=) para x cerca de a.
- Max/min global en un conjunto D: f(a) >= f(x) para todo x in D.
- Convexa en I: para todo x,y in I y t in [0,1], f(tx+(1-t)y) <= t f(x) + (1-t) f(y).
  En 1D, si f'' existe y f'' >= 0 en I, entonces f es convexa en I.

### Resultados minimos

1. (EVT + derivadas) Si f es continua en [a,b], entonces alcanza max/min en [a,b].
   Si ademas es diferenciable en (a,b), los candidatos son: endpoints y puntos criticos en (a,b).
2. (Test de la primera derivada) Si f' cambia de + a - en a, entonces a es max local. Si cambia de - a +, es min local.
3. (Test de la segunda derivada) Si f'(a)=0 y f''(a)>0, entonces min local. Si f''(a)<0, max local.
4. (Monotonia) Si f'(x) >= 0 en (a,b), entonces f es creciente en [a,b]. Si f'(x) <= 0, decreciente.
5. (Convexidad via segunda derivada) Si f''(x) >= 0 en (a,b), entonces f es convexa; si <=0, concava.
6. (Derivadas para desigualdades) Metodo tipico:
   - define g(x) = (lado izq) - (lado der)
   - prueba g tiene minimo/global via derivadas y evalua en un punto (p. ej. 0)

## Variants

- V1: Optimizacion en intervalos cerrados (criticos + endpoints).
- V2: Clasificar criticos via 1ra/2da derivada.
- V3: Desigualdades via estudiar g y su monotonia/convexidad.
- V4: Usar Taylor para bounds locales mas finos.
- V5: Detectar no diferenciabilidad (|x|) y tratarlo como punto critico.

## Worked examples (>= 5)

1. (V1) Hallar max/min global de f(x)=x^2 - 4x + 1 en [0,5].

   f'(x)=2x-4. Punto critico: x=2.
   Evalua: f(0)=1, f(2)=(4-8+1)=-3, f(5)=6.
   Min global: -3 en x=2. Max global: 6 en x=5.

2. (V2) Clasificar extremos locales de f(x)=x^3 - 3x.

   f'(x)=3x^2 - 3 = 3(x^2-1). Criticos: x=+-1.
   f''(x)=6x. f''(1)=6>0 => min local en x=1.
   f''(-1)=-6<0 => max local en x=-1.

3. (V3) Probar que e^x >= 1 + x para todo x.

   Define g(x)=e^x - 1 - x. Entonces g(0)=0.
   g'(x)=e^x - 1, g''(x)=e^x > 0, asi g es convexa.
   Ademas g'(0)=0. Para una funcion convexa, si g'(0)=0 entonces 0 es minimizador global.
   Luego g(x) >= g(0)=0, asi e^x >= 1 + x.

4. (V3) Probar que ln x <= x - 1 para todo x>0.

   Define h(x)=x - 1 - ln x para x>0. h(1)=0.
   h'(x)=1 - 1/x = (x-1)/x.
   Entonces h'(x) < 0 si 0<x<1 y h'(x) > 0 si x>1. Luego h tiene minimo global en x=1.
   Por tanto h(x) >= h(1)=0, es decir ln x <= x - 1.

5. (V5) Minimizar f(x)=|x| + x^2 en R.

   Trata casos: si x>=0, f(x)=x+x^2 con f'(x)=1+2x>0, asi minimo en x=0 dentro de x>=0.
   Si x<=0, f(x)=-x+x^2 con f'(x)=-1+2x<0 para x<1/2; en x<=0 es siempre <0, asi f decrece al ir a 0.
   En ambos casos, el minimo global ocurre en x=0 con valor 0.

6. (V4) Usar Taylor para bound: demostrar que para |x| <= 1, |e^x - 1 - x| <= (e/2) x^2.

   Taylor de orden 1 en 0:
   e^x = 1 + x + R_2(x), con R_2(x) = e^{xi}/2 * x^2 para algun xi entre 0 y x.
   Si |x|<=1, entonces |e^{xi}| <= e. Luego |R_2(x)| <= e/2 * x^2.

## Exercises (15)

1. [A] Hallar y clasificar los puntos criticos de f(x)=x^4 - 2x^2.
2. [A] Hallar max/min global de f(x)=x(2-x) en [0,2].
3. [A] Usando derivadas, probar que x^2 + 1 >= 2x para todo x (completar cuadrado o derivadas).
4. [A] Probar que para x>0: x + 1/x >= 2.
5. [A] Hallar el minimo de f(x)=(x-3)^2 + 7.
6. [B] Probar que si f'(x) >= 0 en (a,b) entonces f es creciente en [a,b]. (Usa MVT.)
7. [B] Probar que si f''(x) >= 0 en (a,b) entonces f es convexa en [a,b]. (Esquema aceptable.)
8. [B] Probar que si f es convexa y diferenciable, entonces f(y) >= f(x) + f'(x)(y-x) para todo x,y (linea tangente por debajo).
9. [B] Probar que ln(1+x) <= x para x>-1.
10. [B] Probar que para x in R: cos x >= 1 - x^2/2.
11. [C] Probar desigualdad AM-GM para n=2: para a,b>0, (a+b)/2 >= sqrt(ab), usando derivadas.
12. [C] Sea f continua en [a,b] y diferenciable en (a,b). Probar que si f tiene un maximo global en el interior, entonces f'(c)=0. (Fermat.)
13. [C] Probar que si f' es creciente, entonces f es convexa. (Relacion f' monotona <-> convexidad.)
14. [C] Sea f dos veces diferenciable. Probar que si f''(x) <= -m < 0 en (a,b), entonces f es estrictamente concava y tiene a lo mas un maximo global.
15. [C] Probar que si f es convexa en R y lim_{|x|->infty} f(x)=+infty, entonces f tiene un minimizador global (y es unico si es estrictamente convexa).

## Solutions

### 1

f'(x)=4x^3 - 4x = 4x(x^2-1). Criticos: x=0, x=+-1.
f''(x)=12x^2 - 4.
f''(0)=-4<0 => max local en 0.
f''(1)=8>0 y f''(-1)=8>0 => min local en x=+-1.

### 2

f(x)=2x-x^2. f'(x)=2-2x, critico x=1.
Evalua: f(0)=0, f(1)=1, f(2)=0.
Max global 1 en x=1, min global 0 en x=0 y x=2.

### 3

x^2 + 1 - 2x = (x-1)^2 >= 0.
Luego x^2 + 1 >= 2x.

### 4

Sea g(x)=x + 1/x para x>0.
g'(x)=1 - 1/x^2 = (x^2-1)/x^2. Entonces g'(x)=0 en x=1 y cambia de - a +, asi minimo en x=1.
g(1)=2, luego g(x) >= 2.

### 5

f(x)=(x-3)^2 + 7 >= 7 con igualdad en x=3. Minimo 7 en x=3.

### 6

Toma x<y. Por MVT existe c in (x,y) con f(y)-f(x)=f'(c)(y-x).
Como f'(c) >= 0 y y-x>0, se tiene f(y)-f(x) >= 0, asi f(y) >= f(x). Luego f es creciente.

### 7

Esquema:
Para x<y, aplica MVT a f' en [x,y]:
f'(y)-f'(x)=f''(c)(y-x) >= 0, asi f' es creciente.
Una derivada creciente implica convexidad (por ejemplo, las pendientes secantes aumentan).

### 8

Para convexa y diferenciable, la recta tangente queda por debajo:
Define phi(t)=f(x+t(y-x)) en t in [0,1]. phi es convexa en 1D.
La convexidad implica phi(1) >= phi(0) + phi'(0)(1-0).
phi(1)=f(y), phi(0)=f(x), phi'(0)=f'(x)(y-x).
Luego f(y) >= f(x) + f'(x)(y-x).

### 9

Define h(x)=x - ln(1+x) para x>-1.
h'(x)=1 - 1/(1+x) = x/(1+x) >= 0 si x>=0 y <0 si -1<x<0.
h(0)=0 y h tiene minimo en 0, asi h(x) >= 0 y ln(1+x) <= x.

### 10

Define g(x)=cos x - 1 + x^2/2.
g''(x)=1-cos x >= 0, g'(0)=0, asi g tiene minimo global en 0.
g(0)=0, por tanto g(x) >= 0 => cos x >= 1 - x^2/2.

### 11

Fija el producto ab y minimiza a+b. Sea a>0 y b=K/a con K=ab fijo.
Define s(a)=a + K/a para a>0.
s'(a)=1 - K/a^2, asi s'(a)=0 en a=sqrt(K).
s''(a)=2K/a^3>0, luego es minimo.
El minimo es s(sqrt(K)) = sqrt(K) + sqrt(K) = 2sqrt(K) = 2sqrt(ab).
Entonces a+b >= 2sqrt(ab), o (a+b)/2 >= sqrt(ab).

### 12

Si f alcanza maximo global en c in (a,b), entonces para h pequeno:
f(c+h) - f(c) <= 0 y f(c-h) - f(c) <= 0.
Dividiendo por h>0: (f(c+h)-f(c))/h <= 0.
Dividiendo por h>0: (f(c-h)-f(c))/(-h) >= 0.
Al tomar limites h->0+, se obtiene f'(c) <= 0 y f'(c) >= 0, luego f'(c)=0.

### 13

Si f' es creciente, entonces para x<y se tiene:
f(y)-f(x) = f'(c)(y-x) por MVT para algun c in (x,y).
Al variar x,y, se obtiene que las pendientes secantes no disminuyen, que es equivalente a convexidad en 1D.
(Esquema aceptable; una prueba completa usa la caracterizacion de convexidad via pendientes.)

### 14

Si f'' <= -m < 0, entonces f' es estrictamente decreciente (por MVT aplicado a f').
Una derivada estrictamente decreciente implica que f es estrictamente concava.
En una funcion estrictamente concava, cualquier maximo global es unico (si existieran dos, la combinacion convexa daria valor mayor).

### 15

Como f convexa y coerciva (f(x)->+infty cuando |x|->infty), existe R tal que fuera de [-R,R] se cumple f(x) > f(0)+1.
En el compacto [-R,R], por continuidad (convexidad implica continuidad en interior) f alcanza un minimo (EVT).
Ese minimo tambien es minimo global por la eleccion de R. Si f es estrictamente convexa, el minimizador es unico.

