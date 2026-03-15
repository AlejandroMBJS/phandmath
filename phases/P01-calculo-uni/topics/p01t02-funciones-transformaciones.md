# Funciones, inversas, monotonia y convexidad basica (ID: P01.T02)

## Scope

- Incluye: definiciones operativas de funcion, dominio/imagen, composicion, inyectiva/sobreyectiva/biyectiva, inversa, monotonia, convexidad basica (sin derivadas).
- Excluye: pruebas avanzadas de convexidad via Hessianos (ver P03/P07) y optimizacion (ver P01.T08 / P07).

## Prereqs

- P01.T01 (reales e inecuaciones).

## Core

### Definiciones

- Funcion: f: D -> R asigna a cada x in D un unico valor f(x).
- Imagen/rango: f(D) = { f(x) : x in D }.
- Composicion: (g o f)(x) = g(f(x)) si f(x) esta en el dominio de g.
- Inyectiva: f(x1) = f(x2) implica x1 = x2.
- Sobreyectiva (sobre su codominio): para todo y en codominio existe x con f(x)=y.
- Biyectiva: inyectiva y sobreyectiva.
- Inversa: si f es biyectiva, existe f^{-1} tal que f^{-1}(f(x))=x y f(f^{-1}(y))=y.
- Monotonia: f es creciente en un intervalo I si x1 < x2 => f(x1) <= f(x2). Estrictamente creciente si "<".
- Convexidad (en intervalo I): f es convexa si para todo x,y in I y todo t in [0,1]:
  f(tx + (1-t)y) <= t f(x) + (1-t) f(y).

### Resultados minimos

1. Si f es estrictamente monotona en I, entonces es inyectiva en I.
2. Si f es biyectiva, su inversa es unica.
3. Si f es estrictamente creciente, entonces preserva desigualdades: x1 < x2 => f(x1) < f(x2).
   Si f es estrictamente decreciente, invierte desigualdades: x1 < x2 => f(x1) > f(x2).
4. Convexidad implica desigualdad del punto medio:
   f((x+y)/2) <= (f(x)+f(y))/2.
5. Para funciones lineales f(x)=ax+b, se tiene igualdad en la definicion de convexidad (son convexas y concavas).

## Variants

- V1: Construir dominio/imagen y describir transformaciones de graficas (desplazar, escalar, reflejar).
- V2: Inyectividad/biyectividad e inversa (algebraica y por argumentos de monotonia).
- V3: Manipular desigualdades aplicando funciones monotona/inversa.
- V4: Convexidad por definicion (incluyendo punto medio) en casos canonicos.
- V5: Composicion y propiedades (p. ej. monotonia de g o f segun monotonia de cada una).

## Worked examples (>= 5)

1. (V1) Para f(x) = (x-2)^2, encuentra dominio e imagen, y describe su grafica desde y=x^2.

   Dominio: R. Imagen: [0, +infty) porque (x-2)^2 >= 0 y vale 0 en x=2.
   Transformacion: y=x^2 desplazada 2 unidades a la derecha.

2. (V2) Sea f(x) = 3x - 5. Encuentra f^{-1}.

   y = 3x - 5  =>  x = (y + 5)/3.
   Luego f^{-1}(y) = (y + 5)/3.

3. (V2) Sea f(x)=x^2 con dominio D=[0, +infty). Probar que f es biyectiva hacia [0,+infty) y hallar inversa.

   En D, f es estrictamente creciente? No: x^2 es creciente en [0,+infty) (se puede justificar sin derivadas usando:
   si 0 <= x < y entonces y^2 - x^2 = (y-x)(y+x) > 0).
   Entonces es inyectiva. Es sobreyectiva sobre [0,+infty) porque para todo y>=0 existe x=sqrt(y) con x^2=y.
   La inversa es f^{-1}(y)=sqrt(y).

4. (V3) Resolver la desigualdad sqrt(x + 1) <= 3.

   La funcion sqrt(.) es creciente en [0,+infty). Requiere x+1 >= 0.
   sqrt(x+1) <= 3  <=>  x + 1 <= 9  <=>  x <= 8, con x >= -1.
   Solucion: [-1, 8].

5. (V4) Probar por definicion que f(x)=x^2 es convexa en R.

   Sea x,y en R y t in [0,1].
   f(tx + (1-t)y) = (tx + (1-t)y)^2
   = t^2 x^2 + (1-t)^2 y^2 + 2t(1-t)xy.
   Por otro lado:
   t f(x) + (1-t) f(y) = t x^2 + (1-t) y^2.
   Restando:
   [t x^2 + (1-t) y^2] - (tx + (1-t)y)^2
   = t(1-t)(x^2 + y^2 - 2xy)
   = t(1-t)(x-y)^2 >= 0.
   Luego (tx + (1-t)y)^2 <= t x^2 + (1-t) y^2, asi f es convexa.

## Exercises (15)

1. [A] Para f(x)=1/(x-1), da dominio e imagen.
2. [A] Sea f(x)=2x+3. Encuentra f^{-1}(x).
3. [A] Sea f(x)=x^2 con dominio R. Es inyectiva? Justifica.
4. [A] Sea f(x)=x^3. Probar que es estrictamente creciente en R sin derivadas.
5. [A] Si f y g son crecientes en I, probar que g o f es creciente en I.
6. [B] Si f es estrictamente creciente e inyectiva en I, probar que f^{-1} (definida en f(I)) es estrictamente creciente.
7. [B] Resolver |x-4| < 2 usando transformaciones (sin partir en casos largos).
8. [B] Sea f(x)=|x|. Probar que f es convexa en R usando la desigualdad triangular.
9. [B] Sea f convexa. Probar la desigualdad del punto medio: f((x+y)/2) <= (f(x)+f(y))/2.
10. [B] Sea f(x)=ax+b. Probar que es convexa y concava.
11. [C] Sea f convexa en I. Probar que para 0<=t<=1: f(tx+(1-t)y) <= t f(x) + (1-t) f(y) (es decir, recuperar la definicion) asumiendo solo la desigualdad del punto medio y continuidad. (Esquema aceptable.)
12. [C] Sea f estrictamente decreciente en I y sea a<b en I. Probar que f(a) > f(b) y deducir como cambia la desigualdad al aplicar f^{-1}.
13. [C] Sea f(x)=x^2 con dominio D=[-1,1]. Encuentra la imagen y decide si tiene inversa sobre su imagen.
14. [C] Sea f convexa. Probar que el conjunto { (x,y): y >= f(x) } (epigrafo) es convexo.
15. [C] Sea S \\subset R no vacio. Define h(a) = sup_{x in S} (a x). Para que valores de a es h(a) finita? Explica en terminos de acotacion de S.

## Solutions

### 1

Dominio: R \\ {1}.
Imagen: R \\ {0}. Porque 1/(x-1) nunca es 0, y para cualquier y != 0, elige x = 1 + 1/y.

### 2

y = 2x + 3  =>  x = (y - 3)/2.
Luego f^{-1}(y) = (y - 3)/2.

### 3

No es inyectiva: f(1)=1 y f(-1)=1 pero 1 != -1.

### 4

Si x < y, entonces y^3 - x^3 = (y-x)(y^2 + xy + x^2).
Como y-x > 0 y y^2+xy+x^2 > 0 para todo x,y, se tiene y^3 - x^3 > 0, es decir x^3 < y^3.
Luego f es estrictamente creciente.

### 5

Si x1 < x2, como f es creciente: f(x1) <= f(x2).
Como g es creciente y f(x1) <= f(x2), entonces g(f(x1)) <= g(f(x2)).
Luego g o f es creciente.

### 6

Sea y1 < y2 en f(I). Entonces existen x1,x2 en I con f(x1)=y1, f(x2)=y2.
Como f es estrictamente creciente, x1 < x2.
Aplicando f^{-1}:
f^{-1}(y1)=x1 < x2 = f^{-1}(y2).
Luego f^{-1} es estrictamente creciente.

### 7

|x-4| < 2  <=>  -2 < x-4 < 2  <=>  2 < x < 6.

### 8

Queremos: |t x + (1-t) y| <= t|x| + (1-t)|y| para t in [0,1].
Por triangular: |t x + (1-t) y| <= |t x| + |(1-t) y| = t|x| + (1-t)|y|.
Luego |x| es convexa.

### 9

Aplica definicion de convexidad con t=1/2:
f((x+y)/2) = f((1/2)x + (1/2)y) <= (1/2)f(x) + (1/2)f(y).

### 10

Sea f(x)=ax+b.
Entonces f(tx+(1-t)y) = a(tx+(1-t)y)+b = t(ax+b) + (1-t)(ay+b) = t f(x) + (1-t) f(y).
Se cumple con igualdad, luego es convexa y concava.

### 11

Idea:
- La desigualdad del punto medio da convexidad para combinaciones con coeficientes dyadicos (m/2^n).
- Por continuidad, se extiende de dyadicos a todo t in [0,1] por aproximacion.
(Esquema aceptable en este nivel; la prueba completa es estandar.)

### 12

Si f es estrictamente decreciente y a<b, por definicion f(a) > f(b).
Si ademas f es biyectiva en I, su inversa f^{-1} tambien es estrictamente decreciente: al aplicar f^{-1} a una desigualdad,
se invierte el signo (igual que con f).

### 13

En D=[-1,1], la imagen de x^2 es [0,1].
No tiene inversa en D porque no es inyectiva: f(1/2)=f(-1/2).
Si restringes a [0,1], entonces si tiene inversa sqrt(y).

### 14

Sea E = { (x,y): y >= f(x) }.
Toma (x1,y1),(x2,y2) en E y t in [0,1].
Entonces y1 >= f(x1), y2 >= f(x2).
Por convexidad de f:
f(tx1+(1-t)x2) <= t f(x1) + (1-t) f(x2) <= t y1 + (1-t) y2.
Luego el punto convexo (t x1+(1-t)x2, t y1+(1-t) y2) cumple y >= f(x), asi pertenece a E.
Entonces E es convexo.

### 15

h(a) = sup_{x in S} (a x).
Si a = 0, h(a) = 0 siempre.
Si a > 0, entonces h(a) es finita si y solo si S esta acotado superiormente.
Si a < 0, entonces h(a) es finita si y solo si S esta acotado inferiormente (porque sup a x = a * inf x cuando a < 0).
