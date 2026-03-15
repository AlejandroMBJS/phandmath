# Continuidad, IVT/EVT y compactos en R (ID: P01.T05)

## Scope

- Incluye: definicion de continuidad (epsilon-delta y via limites), continuidad lateral, tipos basicos de discontinuidad, algebra/composicion de funciones continuas, compactos en R (Heine-Borel en el caso de intervalos), teorema del valor intermedio (IVT) y teorema del valor extremo (EVT) con aplicaciones.
- Excluye: continuidad uniforme y resultados generales en espacios metricos (ver P03), diferenciabilidad (P01.T06).

## Prereqs

- P01.T04 (limites de funciones).

## Core

### Definiciones

- Continuidad en a: f es continua en a si lim_{x->a} f(x) existe y es f(a).
  Equivalente epsilon-delta: para todo eps > 0 existe delta > 0 tal que |x-a| < delta => |f(x) - f(a)| < eps.
- Continuidad lateral: f es continua por la derecha en a si lim_{x->a+} f(x) = f(a), y por la izquierda analogamente.
- Discontinuidad removible: existe lim_{x->a} f(x) pero f(a) no esta definida o f(a) != ese limite.
- Discontinuidad de salto: existen limites laterales finitos pero distintos.
- Discontinuidad infinita: alguno de los limites laterales es infinito.
- (En R) Un conjunto K es compacto si es cerrado y acotado. En particular, todo intervalo [a,b] es compacto.

### Resultados minimos

1. (Secuencial) f es continua en a si y solo si para toda secuencia x_n -> a se cumple f(x_n) -> f(a).
2. (Algebra) Si f y g son continuas en a, entonces f+g, fg son continuas en a. Si ademas g(a) != 0, entonces f/g es continua en a.
3. (Composicion) Si f es continua en a y g es continua en f(a), entonces g o f es continua en a.
4. (IVT) Si f es continua en [a,b] y y esta entre f(a) y f(b), entonces existe c in [a,b] tal que f(c)=y.
   Corolario: si f(a) f(b) < 0, entonces existe c con f(c)=0.
5. (EVT) Si f es continua en [a,b], entonces alcanza un maximo y un minimo en [a,b].
6. (Inversa) Si f es continua y estrictamente monotona en un intervalo I, entonces f^{-1} existe en f(I) y es continua.

## Variants

- V1: Verificar continuidad via limites y/o epsilon-delta en puntos aislados.
- V2: Clasificar discontinuidades (removible/salto/infinita/oscilatoria).
- V3: Usar IVT para existencia (raices, puntos fijos, intersecciones).
- V4: Usar EVT para extremos globales en intervalos cerrados.
- V5: Continuidad de inversas (monotonia + continuidad).

## Worked examples (>= 5)

1. (V2) Removible: definir f(x) = (x^2 - 1)/(x - 1) si x != 1, y f(1)=2. Mostrar que f es continua en x=1.

   Para x != 1, f(x)=x+1. Por P01.T04, lim_{x->1} f(x) = lim_{x->1} (x+1) = 2.
   Como f(1)=2, se cumple lim_{x->1} f(x) = f(1), asi f es continua en 1.

2. (V2) Salto: g(x) = 0 si x <= 0, y g(x)=1 si x>0. Clasificar continuidad en 0.

   lim_{x->0-} g(x) = 0, lim_{x->0+} g(x) = 1. Son distintos, asi el limite bilateral no existe.
   g no es continua en 0 y tiene discontinuidad de salto.

3. (V3) IVT para una raiz: h(x) = x^3 - x - 1. Probar que existe c in (1,2) con h(c)=0.

   h es polinomio, por tanto continua en [1,2].
   h(1)=1-1-1=-1 < 0 y h(2)=8-2-1=5 > 0, asi h(1)h(2)<0.
   Por el corolario del IVT, existe c in (1,2) con h(c)=0.

4. (V4) EVT para max/min: f(x) = x(1-x) en [0,1]. Hallar maximo y minimo.

   f es polinomio, continua en [0,1], asi por EVT alcanza max y min.
   Observa: f(x) = x - x^2 = - (x - 1/2)^2 + 1/4.
   Entonces f(x) <= 1/4 con igualdad en x=1/2. El maximo es 1/4 en x=1/2.
   El minimo en [0,1] es 0 (en x=0 y x=1).

5. (V5) Inversa: mostrar que la funcion f(x)=x^3 tiene inversa continua.

   f es polinomio, por tanto continua. Ademas, es estrictamente creciente: si x<y entonces y^3-x^3=(y-x)(y^2+xy+x^2)>0.
   Luego es biyectiva R->R, tiene inversa f^{-1}(y)=cuberoot(y).
   Por el resultado de inversa (continuidad + monotonia), f^{-1} es continua.

6. (V3) Biseccion (idea): aproximar una raiz de h(x)=x^3-x-1 en [1,2].

   Como h(1)<0<h(2), define m=(1+2)/2=1.5. Evalua h(m).
   Si h(m)=0 ya terminaste. Si h(m)>0, la raiz esta en [1,m]. Si h(m)<0, esta en [m,2].
   Repite. Los intervalos se encogen y por continuidad el limite del proceso es una raiz.

## Exercises (15)

1. [A] Decide si f(x)=x^4 - 3x + 2 es continua en R. Justifica.
2. [A] Decide donde es continua f(x)=1/(x^2-1). Indica puntos de discontinuidad.
3. [A] Sea f(x)=|x-1|. Probar que es continua en x=1 usando epsilon-delta.
4. [A] Sea f(x)=x^2 si x<=1 y f(x)=2x-1 si x>1. Es continua en x=1?
5. [A] Sea f(x)=0 si x<0, f(0)=2, f(x)=0 si x>0. Clasifica la discontinuidad en 0.
6. [B] Probar: si f,g son continuas en a, entonces f+g es continua en a (epsilon-delta).
7. [B] Probar: si f es continua en a y g es continua en f(a), entonces g o f es continua en a (epsilon-delta).
8. [B] Usando IVT, demostrar que existe c in (1,2) con c^2 = 2.
9. [B] Usando EVT, encontrar max y min de f(x)=x^2 - 4x + 1 en [0,5].
10. [B] Probar: si f es continua y estrictamente creciente en un intervalo I, entonces f tiene a lo mas una raiz en I.
11. [C] Probar unicidad del valor f(a) si se quiere hacer una discontinuidad removible: si existe lim_{x->a} f(x)=L, entonces la unica forma de hacer continua a f en a es definir f(a)=L.
12. [C] Probar el corolario del IVT: si f continua en [a,b] y f(a)f(b)<0, entonces existe c con f(c)=0.
13. [C] Probar que si f es continua y estrictamente monotona en I, entonces f^{-1} es continua en f(I).
14. [C] Probar la equivalencia: f continua en a <=> para toda secuencia x_n->a se cumple f(x_n)->f(a).
15. [C] (Biseccion) Sea f continua en [a,b] con f(a)f(b)<0. Define intervalos [a_n,b_n] por biseccion. Probar que existe un punto c tal que a_n->c y b_n->c y f(c)=0.

## Solutions

### 1

Si f es un polinomio, es continua en todo R (se construye con sumas y productos de x y constantes).
Luego x^4 - 3x + 2 es continua en R.

### 2

Racionales son continuas donde el denominador no es 0.
x^2 - 1 = 0 en x = 1 y x = -1.
Luego f es continua en R \\ {-1, 1} y tiene discontinuidad infinita en x = +-1.

### 3

Sea eps > 0. Elige delta = eps. Si |x-1| < delta, entonces
|f(x) - f(1)| = ||x-1| - 0| = |x-1| < eps.
Luego f es continua en 1.

### 4

f(1)=1^2=1.
lim_{x->1-} f(x) = lim_{x->1-} x^2 = 1.
lim_{x->1+} f(x) = lim_{x->1+} (2x-1) = 1.
Como ambos limites laterales son 1 y coinciden con f(1), f es continua en 1.

### 5

Para x != 0, f(x)=0. Entonces lim_{x->0} f(x)=0 pero f(0)=2.
Es discontinuidad removible (el limite existe, pero el valor no coincide). Para hacerla continua, bastaria definir f(0)=0.

### 6

Sea eps > 0. Como f es continua en a, existe delta1 tal que |x-a|<delta1 => |f(x)-f(a)| < eps/2.
Como g es continua en a, existe delta2 tal que |x-a|<delta2 => |g(x)-g(a)| < eps/2.
Con delta = min(delta1,delta2):
|(f+g)(x) - (f+g)(a)| <= |f(x)-f(a)| + |g(x)-g(a)| < eps/2 + eps/2 = eps.
Luego f+g es continua en a.

### 7

Sea eps > 0. Como g es continua en f(a), existe eta > 0 tal que |u - f(a)| < eta => |g(u) - g(f(a))| < eps.
Como f es continua en a, existe delta > 0 tal que |x-a|<delta => |f(x) - f(a)| < eta.
Entonces si |x-a|<delta, se cumple |g(f(x)) - g(f(a))| < eps. Luego g o f es continua en a.

### 8

Sea f(x)=x^2 - 2. Es continua en [1,2].
f(1)=-1 < 0 y f(2)=2 > 0, asi f(1)f(2)<0.
Por IVT, existe c in (1,2) con f(c)=0, es decir c^2=2.

### 9

Completar cuadrado:
f(x)=x^2 - 4x + 1 = (x-2)^2 - 3.
En [0,5], el minimo ocurre en x=2 con valor -3.
Para maximo, basta revisar extremos del intervalo (parabola abre hacia arriba):
f(0)=1, f(5)=25-20+1=6. Entonces maximo 6 en x=5 y minimo -3 en x=2.

### 10

Supongamos que existen c1 < c2 en I con f(c1)=0 y f(c2)=0.
Como f es estrictamente creciente, de c1 < c2 se sigue f(c1) < f(c2), es decir 0 < 0, contradiccion.
Luego hay a lo mas una raiz.

### 11

Si lim_{x->a} f(x) = L y quieres que f sea continua en a, necesitas que lim_{x->a} f(x) = f(a).
Como el limite ya esta fijado y es unico, necesariamente f(a) = L.
Asi, la definicion f(a)=L es la unica que hace continua a f en a.

### 12

Si f(a)f(b) < 0, entonces f(a) y f(b) tienen signos opuestos.
Supongamos f(a) < 0 < f(b) (el otro caso es analogo). Como 0 esta entre f(a) y f(b),
por IVT existe c in [a,b] tal que f(c)=0.
Ademas, no puede ser c=a ni c=b por el signo, asi c in (a,b).

### 13

Sea y0 in f(I) y sea x0 = f^{-1}(y0) (existe por monotonia).
Queremos probar continuidad de f^{-1} en y0.

Sea eps > 0. Considera el intervalo (x0-eps, x0+eps) intersectado con I.
Como f es estrictamente monotona y continua, las imagenes de los extremos quedan separadas:
define y- = f(x0 - eps) y y+ = f(x0 + eps) (si esos puntos no estan en I, usa el extremo mas cercano dentro de I).
Entonces y- < y0 < y+ si f es creciente (o y+ < y0 < y- si decreciente).
Toma delta = min(y0 - y-, y+ - y0) en el caso creciente (valor positivo).
Si |y - y0| < delta, entonces y queda entre y- y y+, y por monotonia se deduce que f^{-1}(y) queda entre x0-eps y x0+eps.
Por tanto |f^{-1}(y) - x0| < eps. Esto prueba continuidad.

### 14

(=>) Supongamos f continua en a. Sea x_n->a. Para eps>0, existe delta tal que |x-a|<delta => |f(x)-f(a)|<eps.
Como x_n->a, existe N tal que n>=N => |x_n-a|<delta. Entonces |f(x_n)-f(a)|<eps para n>=N, asi f(x_n)->f(a).

(<=) Supongamos que para toda secuencia x_n->a se cumple f(x_n)->f(a). Si f no fuera continua, existiria eps0>0 tal que para todo delta>0
existe x con |x-a|<delta pero |f(x)-f(a)|>=eps0. Eligiendo delta=1/n, construyes una secuencia x_n->a con |f(x_n)-f(a)|>=eps0,
contradiccion. Luego f es continua.

### 15

Define m_n = (a_n + b_n)/2.
Por construccion, [a_{n+1}, b_{n+1}] es o bien [a_n, m_n] o [m_n, b_n], y siempre se mantiene f(a_n)f(b_n) < 0.
Ademas, la longitud se reduce: b_n - a_n = (b-a)/2^{n-1}, asi a_n es creciente y b_n decreciente y ambas acotadas, luego convergen.
Sea c = lim a_n y tambien = lim b_n (porque b_n - a_n -> 0).
Por continuidad, f(a_n)->f(c) y f(b_n)->f(c). Como f(a_n) <= 0 <= f(b_n) (o viceversa) para todo n, al pasar al limite se obtiene f(c)=0.

