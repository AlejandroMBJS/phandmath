# Espacios metricos: bolas, abiertos/cerrados y convergencia (ID: P03.T01)

## Scope

- Incluye: definicion de espacio metrico, bolas abiertas, conjuntos abiertos/cerrados, clausura/interior/frontera, puntos de acumulacion, convergencia de sucesiones y sucesiones de Cauchy (definicion), propiedades secuenciales basicas.
- Excluye: completitud y compacidad (P03.T02), continuidad uniforme (P03.T03).

## Prereqs

- P01.T01 (inecuaciones y valor absoluto).
- P01.T03 (limites de sucesiones).

## Core

### Definiciones

- Espacio metrico: un par (X,d) con d: X x X -> [0,+infty) tal que para todo x,y,z in X:
  1. d(x,y) >= 0
  2. d(x,y) = 0 <=> x=y
  3. d(x,y) = d(y,x)
  4. (Triangular) d(x,z) <= d(x,y) + d(y,z)

- Bola abierta: B(x,r) = { y in X : d(x,y) < r }, con r>0.

- Vecindad de x: cualquier conjunto que contenga una bola B(x,r).

- Abierto: U \\subset X es abierto si para todo x in U existe r>0 tal que B(x,r) \\subset U.

- Cerrado: F \\subset X es cerrado si X\\F es abierto.

- Punto de acumulacion de A \\subset X: x es punto de acumulacion si para todo r>0:
  (B(x,r) \\ {x}) \\cap A no es vacio.

- Clausura: cl(A) es el menor cerrado que contiene A. Equivalentemente:
  x in cl(A) <=> para todo r>0, B(x,r) \\cap A no es vacio.

- Interior: int(A) es el mayor abierto contenido en A.

- Frontera: \\partial A = cl(A) \\setminus int(A).

- Convergencia: x_n -> x si d(x_n,x) -> 0.

- Cauchy: (x_n) es Cauchy si para todo eps>0 existe N tal que m,n>=N => d(x_n,x_m) < eps.

### Resultados minimos

1. (Bolas son abiertas) Para todo x y r>0, B(x,r) es abierto.

2. (Algebra de abiertos) Union arbitraria de abiertos es abierta. Interseccion finita de abiertos es abierta.

3. (Algebra de cerrados) Interseccion arbitraria de cerrados es cerrada. Union finita de cerrados es cerrada.

4. (Hausdorff) Si x!=y, existen abiertos disjuntos U,V con x in U, y in V (por ejemplo bolas de radio d(x,y)/2).

5. (Unicidad del limite) Si x_n -> x y x_n -> y entonces x=y.

6. (Convergente => Cauchy) Si x_n -> x, entonces (x_n) es Cauchy.

7. (Caracterizacion secuencial de cerrado) En un espacio metrico, F es cerrado si y solo si:
   para toda sucesion (x_n) en F con x_n -> x, se cumple x in F.

8. (Caracterizacion secuencial de clausura) x in cl(A) si y solo si existe una sucesion (a_n) en A tal que a_n -> x.

## Variants

- V1: Verificar si una funcion d es una metrica (y encontrar contraejemplos si falla).
- V2: Trabajar con la topologia inducida: identificar abiertos/cerrados y operaciones.
- V3: Convergencia segun la metrica (ej: discreta, truncada).
- V4: Clausura/interior/frontera de conjuntos concretos.
- V5: Usar argumentos secuenciales (caracterizaciones 7-8) para probar cerrado/denso.

## Worked examples (>= 5)

1. (V1) En R, probar que d(x,y)=|x-y| es una metrica y describir B(x,r).

   No negatividad, simetria y d(x,y)=0<=>x=y son inmediatas del valor absoluto.
   Triangular: |x-z| <= |x-y| + |y-z| (desigualdad triangular).
   Bola: B(x,r) = {y: |y-x|<r} = (x-r, x+r).

2. (V1/V3) Metrica discreta en un conjunto X:
   d(x,y)=0 si x=y, y 1 si x!=y. Probar que toda parte de X es abierta.

   Sea A \\subset X y sea x in A. Toma r=1/2.
   Entonces B(x,1/2) = {x} \\subset A. Por definicion, A es abierto.
   Concluye: todo conjunto es abierto (y tambien cerrado).

3. (V1/V3) Metrica truncada en R: d_*(x,y)=min(1,|x-y|). Probar que es metrica y que induce los mismos abiertos que |.|.

   Primero, d_*>=0, simetrica y d_*=0 <=> |x-y|=0 <=> x=y.
   Triangular: por triangular de |.|, |x-z| <= |x-y|+|y-z|.
   Como min(1, t) es creciente:
   d_*(x,z) = min(1,|x-z|) <= min(1,|x-y|+|y-z|).
   Y se verifica que min(1,u+v) <= min(1,u) + min(1,v) para u,v>=0 (casos: si u>=1 o v>=1 es trivial; si ambos <1, entonces u+v <= u+v).
   Luego d_*(x,z) <= d_*(x,y)+d_*(y,z).

   Topologia: si r<1, entonces B_*(x,r) = {y: min(1,|y-x|)<r} = {y: |y-x|<r} = B(x,r).
   Asi, todo abierto en |.| es abierto en d_* y viceversa.

4. (V1) Mostrar que d(x,y)=|x-y|^2 NO es metrica en R.

   Falla triangular: toma x=0, y=1, z=2.
   d(0,2)=|2|^2=4, pero d(0,1)+d(1,2)=|1|^2+|1|^2=2.
   No se cumple 4 <= 2. Luego no es metrica.

5. (V4) En (R,|.|), para A=(0,1) \\cup {2}, calcula int(A), cl(A) y \\partial A.

   int(A) = (0,1) (el punto 2 no tiene bola contenida en A).
   cl(A) = [0,1] \\cup {2}.
   \\partial A = cl(A) \\setminus int(A) = {0,1,2}.

6. (V5) Probar que F=[0,+infty) es cerrado en (R,|.|) usando sucesiones.

   Sea x_n in F con x_n -> x. Si x<0, entonces toma eps = -x/2 > 0.
   Para n grande, |x_n - x| < eps implica x_n < x + eps = x/2 < 0, contradiccion con x_n>=0.
   Luego x>=0 y x in F. Por caracterizacion secuencial, F es cerrado.

## Exercises (15)

1. [A] En R, define d(x,y)=|x-y|/(1+|x-y|). Probar que d es una metrica.
2. [A] Probar que toda bola abierta B(x,r) es un conjunto abierto.
3. [A] En la metrica discreta, describir B(x,r) segun r (casos r<=1, r>1) y deducir que todo conjunto es cerrado.
4. [A] En (R,|.|), decidir si [0,1) es abierto, cerrado, ambos o ninguno.
5. [A] En (R, d_*(x,y)=min(1,|x-y|)), probar que x_n=1/n converge a 0.
6. [B] Probar unicidad del limite en un espacio metrico.
7. [B] Probar que si x_n -> x entonces (x_n) es Cauchy.
8. [B] Probar que F es cerrado <=> X\\F es abierto (es decir, justificar la equivalencia).
9. [B] En (R,|.|), para A=(0,1] \\cup (2,3), calcular int(A), cl(A) y \\partial A.
10. [B] Probar que x in cl(A) <=> para todo r>0, B(x,r) \\cap A != vacio.
11. [C] Probar la caracterizacion secuencial de cerrado: F cerrado <=> (x_n in F y x_n->x) => x in F.
12. [C] Sea X con dos metricas d1,d2 y constantes c1,c2>0 tales que c1 d1 <= d2 <= c2 d1. Probar que inducen los mismos abiertos.
13. [C] Probar que todo espacio metrico es Hausdorff: si x!=y, existen abiertos disjuntos que los separan.
14. [C] Probar que si x_n->x y y_n->y, entonces d(x_n,y_n)->d(x,y).
15. [C] Probar que x es punto de acumulacion de A <=> existe una sucesion (a_n) de puntos distintos en A\\{x} tal que a_n -> x.

## Solutions

### 1

Sea d0(x,y)=|x-y|. Es una metrica.
Define \\varphi(t)=t/(1+t) para t>=0. Observa que \\varphi es creciente y \\varphi(0)=0.
Basta probar subaditividad: \\varphi(u+v) <= \\varphi(u)+\\varphi(v) para u,v>=0.

Escribiendo \\varphi(t)=1 - 1/(1+t), se tiene:
\\varphi(u)+\\varphi(v)-\\varphi(u+v)
= 1 - 1/(1+u) - 1/(1+v) + 1/(1+u+v).
Pon sobre denominador (1+u)(1+v)(1+u+v) o usa el truco:

1/(1+u) + 1/(1+v) - 1 = (1-uv)/((1+u)(1+v)).

Entonces:
\\varphi(u)+\\varphi(v)-\\varphi(u+v) >= 0  <=>  1/(1+u+v) >= (1-uv)/((1+u)(1+v)).

Si uv >= 1, el lado derecho es <=0 y la desigualdad es cierta.
Si uv < 1, multiplica por positivos:
(1+u)(1+v) >= (1-uv)(1+u+v).
Restando RHS a LHS:
(1+u+v+uv) - [(1+u+v) - uv - u^2 v - u v^2] = uv(2+u+v) >= 0.
Luego la desigualdad vale para todo u,v>=0.

Ahora, usando triangular de d0:
d(x,z)=\\varphi(d0(x,z)) <= \\varphi(d0(x,y)+d0(y,z)) <= \\varphi(d0(x,y))+\\varphi(d0(y,z)) = d(x,y)+d(y,z).
Asi d es metrica.

### 2

Sea y in B(x,r). Define \\rho = r - d(x,y) > 0.
Si z in B(y,\\rho), entonces por triangular:
d(x,z) <= d(x,y) + d(y,z) < d(x,y) + \\rho = r,
asi z in B(x,r). Luego B(y,\\rho) \\subset B(x,r), lo que prueba que B(x,r) es abierto.

### 3

Si 0<r<=1, entonces B(x,r) = {x} (porque d(x,y)<r implica d=0).
Si r>1, entonces B(x,r)=X.
Como todo conjunto es abierto, tambien su complemento es abierto, asi todo conjunto es cerrado.

### 4

[0,1) no es abierto: el punto 0 no tiene una bola contenida en [0,1).
No es cerrado: su complemento (-infty,0) \\cup [1,+infty) no es abierto (no contiene una bola alrededor de 1 que quede dentro).
Equivalente: 1 es punto de acumulacion de [0,1) pero 1 no pertenece al conjunto.

### 5

d_*(1/n,0)=min(1,|1/n-0|)=1/n -> 0.
Luego 1/n -> 0 por definicion de convergencia.

### 6

Si x_n->x y x_n->y, entonces por triangular:
d(x,y) <= d(x,x_n) + d(x_n,y).
Tomando n->infty, ambos terminos -> 0, asi d(x,y)=0 y por identidad de la metrica, x=y.

### 7

Sea eps>0. Como x_n->x, existe N tal que n>=N => d(x_n,x) < eps/2.
Entonces para m,n>=N:
d(x_n,x_m) <= d(x_n,x) + d(x,x_m) < eps/2 + eps/2 = eps.
Luego (x_n) es Cauchy.

### 8

Por definicion, F es cerrado si X\\F es abierto. La equivalencia se deduce aplicando la definicion dos veces:
F cerrado <=> X\\F abierto, y (X\\F) cerrado <=> X\\(X\\F)=F abierto.

### 9

A=(0,1] \\cup (2,3).
int(A) = (0,1) \\cup (2,3).
cl(A) = [0,1] \\cup [2,3].
\\partial A = cl(A) \\setminus int(A) = {0,1,2,3}.

### 10

(=>) Si x in cl(A), por definicion de clausura como menor cerrado que contiene A, todo entorno de x debe intersectar A; si existiera r con B(x,r) \\cap A = vacio,
entonces X\\B(x,r) seria cerrado, contiene A, pero no contiene x, contradiciendo x in cl(A).

(<=) Si toda bola alrededor de x intersecta A, entonces x no puede estar en el complemento de la clausura (que es un abierto disjunto de A).
Equivalentemente, esa propiedad caracteriza a cl(A).

### 11

(=>) Si F es cerrado y x_n in F con x_n->x, supon que x notin F. Entonces x in X\\F, que es abierto, asi existe r>0 con B(x,r) \\subset X\\F.
Para n grande, d(x_n,x)<r, asi x_n in B(x,r) \\subset X\\F, contradiccion. Luego x in F.

(<=) Supongamos la propiedad secuencial. Queremos probar que X\\F es abierto.
Sea x in X\\F. Si X\\F no fuera abierto en x, entonces para todo n existe y_n in F con d(y_n,x) < 1/n.
Entonces y_n->x con y_n in F, y por la propiedad secuencial x in F, contradiccion. Luego existe r con B(x,r) \\subset X\\F.
Asi X\\F es abierto, y F es cerrado.

### 12

Sea U abierto en (X,d1). Toma x in U. Existe r>0 con B_{d1}(x,r) \\subset U.
Si y in B_{d2}(x, c1 r), entonces d2(x,y) < c1 r implica c1 d1(x,y) <= d2(x,y) < c1 r, asi d1(x,y) < r,
y por tanto y in B_{d1}(x,r) \\subset U. Luego B_{d2}(x,c1 r) \\subset U y U es abierto en d2.

El otro sentido es igual usando d2 <= c2 d1. Concluye que los abiertos coinciden.

### 13

Sea x!=y y define r = d(x,y)/2 > 0.
Si z in B(x,r) \\cap B(y,r), entonces por triangular:
d(x,y) <= d(x,z) + d(z,y) < r + r = d(x,y),
contradiccion. Luego B(x,r) y B(y,r) son disjuntas y separan x,y.

### 14

Por triangular:
d(x_n,y_n) <= d(x_n,x) + d(x,y) + d(y,y_n),
asi d(x_n,y_n) - d(x,y) <= d(x_n,x) + d(y_n,y).
Intercambiando (x_n,y_n) con (x,y) se obtiene:
d(x,y) <= d(x,x_n) + d(x_n,y_n) + d(y_n,y),
asi d(x,y) - d(x_n,y_n) <= d(x_n,x) + d(y_n,y).
Por tanto:
|d(x_n,y_n) - d(x,y)| <= d(x_n,x) + d(y_n,y) -> 0.

### 15

(=>) Si x es punto de acumulacion, entonces para cada n existe a_n in (A \\cap B(x,1/n)) \\ {x}.
Entonces d(a_n,x) < 1/n, asi a_n->x, y por construccion a_n son distintos de x.

(<=) Si existe a_n in A\\{x} con a_n->x, entonces para todo r>0 existe N con n>=N => d(a_n,x) < r.
En particular, B(x,r) contiene algun a_n in A\\{x}, luego x es punto de acumulacion.

