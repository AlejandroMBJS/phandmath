# Series de potencia, radio de convergencia y Taylor/Maclaurin (ID: P01.T12)

## Scope

- Incluye: series de potencia, radio/intervalo de convergencia, tests ratio/root para encontrar R, chequeo de endpoints, derivar/integrar termino a termino dentro del radio, series de Maclaurin/Taylor para funciones canonicas (e^x, sin, cos) y series derivadas (geometrica, log, arctan) con control de error cuando sea posible.
- Excluye: analiticidad general (no toda funcion C^infty coincide con su Taylor), y teoria avanzada de convergencia uniforme (se retoma en fases posteriores).

## Prereqs

- P01.T11 (series y tests).
- P01.T07 (Taylor con resto).
- P01.T09 (integracion) ayuda para derivar series como ln/arctan.

## Core

### Definiciones

- Serie de potencia centrada en x0:
  sum_{n=0}^\infty a_n (x - x0)^n.

- Radio de convergencia R in [0, +infty]:
  existe R tal que la serie converge absolutamente para |x-x0| < R y diverge para |x-x0| > R.
  En |x-x0| = R hay que chequear caso por caso (endpoints).

### Hechos minimos

1. (Formula por limsup) Para la serie sum a_n (x-x0)^n:
   1/R = limsup_{n->infty} |a_n|^{1/n}, con la convencion 1/0=+infty y 1/+infty=0.
   (Equivalente: root test aplicado a los terminos.)

2. (Ratio test para R) Si existe L = lim_{n->infty} |a_{n+1}/a_n|, entonces R = 1/L (con R=+infty si L=0, R=0 si L=+infty).

3. (Derivar e integrar termino a termino) Si sum a_n (x-x0)^n tiene radio R>0, entonces para |x-x0|<R:
   - d/dx [ sum_{n=0}^\infty a_n (x-x0)^n ] = sum_{n=1}^\infty n a_n (x-x0)^{n-1}
   - int [ sum_{n=0}^\infty a_n (x-x0)^n ] dx = C + sum_{n=0}^\infty a_n (x-x0)^{n+1}/(n+1)
   y ambas series tienen el mismo radio R.

4. (Serie geometrica) Para |x|<1:
   1/(1-x) = sum_{n=0}^\infty x^n, con resto exacto:
   1/(1-x) - sum_{n=0}^N x^n = x^{N+1}/(1-x).

5. (Maclaurin de e^x) Para todo x:
   e^x = sum_{n=0}^\infty x^n/n!.
   (Se justifica con Taylor + resto y que el resto -> 0.)

6. (Maclaurin de sin/cos) Para todo x:
   sin x = sum_{n=0}^\infty (-1)^n x^{2n+1}/(2n+1)!,
   cos x = sum_{n=0}^\infty (-1)^n x^{2n}/(2n)!.

7. (Series derivadas via integracion/diferenciacion) En |x|<1:
   - -ln(1-x) = sum_{n=1}^\infty x^n/n
   - ln(1+x) = sum_{n=1}^\infty (-1)^{n+1} x^n/n
   - arctan x = sum_{n=0}^\infty (-1)^n x^{2n+1}/(2n+1)  (para |x|<1; endpoints se chequean aparte)

## Variants

- V1: Encontrar R con ratio/root y luego chequear endpoints.
- V2: Calcular sumas en puntos especificos usando identidades (geometrica, log, arctan).
- V3: Aproximar valores con truncamientos + bound de error (Taylor remainder o alternante).
- V4: Derivar/integrar series para obtener nuevas series (p. ej. 1/(1-x)^2, ln, arctan).

## Worked examples (>= 5)

1. (V1) Encontrar el radio de convergencia de sum_{n=0}^\infty (x-2)^n/n!.

   a_n = 1/n!. Ratio: a_{n+1}/a_n = 1/(n+1) -> 0.
   Entonces R=+infty. Converge para todo x.

2. (V1) Encontrar el radio de convergencia de sum_{n=1}^\infty n x^n.

   a_n = n. Considera el termino n x^n. Root test:
   |n x^n|^{1/n} = n^{1/n} |x| -> 1*|x| = |x|.
   Converge si |x|<1 y diverge si |x|>1. Entonces R=1.
   Endpoints: x=1 => sum n diverge; x=-1 => sum (-1)^n n diverge (terminos no ->0). No converge en endpoints.

3. (V2) Derivar serie para 1/(1-x)^2 y usarla para sumar sum_{n=1}^\infty n/2^n.

   Para |x|<1: 1/(1-x)=sum_{n=0}^\infty x^n.
   Deriva:
   1/(1-x)^2 = sum_{n=1}^\infty n x^{n-1}.
   Multiplica por x:
   x/(1-x)^2 = sum_{n=1}^\infty n x^n.
   En x=1/2:
   sum_{n=1}^\infty n/2^n = (1/2)/(1-1/2)^2 = (1/2)/(1/4) = 2.

4. (V2) Derivar ln(1+x) como serie y calcular sum_{n=1}^\infty (-1)^{n+1}/n.

   Para |x|<1:
   1/(1+x) = sum_{n=0}^\infty (-1)^n x^n (geometrica con -x).
   Integra de 0 a x:
   int_0^x 1/(1+t) dt = sum_{n=0}^\infty (-1)^n int_0^x t^n dt
   => ln(1+x) = sum_{n=0}^\infty (-1)^n x^{n+1}/(n+1)
   => ln(1+x) = sum_{n=1}^\infty (-1)^{n+1} x^n/n.
   En x=1/2:
   ln(3/2) = sum_{n=1}^\infty (-1)^{n+1} (1/2)^n / n.
   En x=1, el limite da ln 2 (convergencia condicional en el endpoint).

5. (V3) Aproximar e^{0.1} con Taylor de orden 2 y dar bound de error.

   e^x = 1 + x + x^2/2 + R_3(x) con |R_3(x)| <= e^{|x|} |x|^3/6 (por resto de Lagrange).
   Para x=0.1:
   Aproximacion: 1 + 0.1 + 0.1^2/2 = 1.105.
   Error: |R_3(0.1)| <= e^{0.1} * 0.001/6 < 1.11 * 0.0001667 < 0.000185.

6. (V2/V3) Usar arctan para sumar una serie alternante:

   Para |x|<1: arctan x = sum_{n=0}^\infty (-1)^n x^{2n+1}/(2n+1).
   En x=1 (endpoint), la serie se vuelve sum (-1)^n/(2n+1), que converge por Leibniz y su suma es arctan(1)=pi/4.
   El error al truncar despues de N terminos es <= 1/(2N+3).

## Exercises (15)

1. [A] Hallar el radio de convergencia de sum_{n=0}^\infty x^n.
2. [A] Calcular sum_{n=0}^\infty (1/4)^n.
3. [A] Hallar el radio de convergencia de sum_{n=0}^\infty (x-1)^n/3^n.
4. [A] Hallar el radio de convergencia de sum_{n=0}^\infty n! x^n.
5. [A] Determinar el intervalo de convergencia de sum_{n=1}^\infty x^n/n.
6. [B] Derivar una expresion cerrada para sum_{n=1}^\infty n x^n (|x|<1).
7. [B] Usar (6) para calcular sum_{n=1}^\infty n/3^n.
8. [B] Derivar la serie de ln(1+x) para |x|<1.
9. [B] Usar la serie de ln(1+x) para calcular sum_{n=1}^\infty (-1)^{n+1}/n.
10. [B] Aproximar e^{0.1} con 1 + x + x^2/2 + x^3/6 y dar un bound del error (resto de orden 4).
11. [C] Probar (esquema) que derivar termino a termino dentro del radio es valido y no cambia el radio.
12. [C] Derivar la serie de arctan x y hallar su radio de convergencia.
13. [C] Usar la serie de arctan(1) para aproximar pi con error <= 10^{-3}. Indica cuantas terms bastan.
14. [C] Probar con ratio test que las series de e^x, sin x, cos x tienen radio infinito.
15. [C] Probar: si una serie de potencia converge en un punto x con x!=x0, entonces converge absolutamente en todo y con |y-x0| < |x-x0|.

## Solutions

### 1

Es geometrica: converge si |x|<1 y diverge si |x|>=1. Radio R=1.

### 2

Geometrica con r=1/4: suma = 1/(1-1/4)=4/3.

### 3

sum ((x-1)/3)^n es geometrica. Converge si |(x-1)/3| < 1, es decir |x-1|<3.
Radio R=3.

### 4

a_n = n!. Ratio para el termino a_n x^n:
|a_{n+1} x^{n+1}|/|a_n x^n| = (n+1)|x|.
Si x != 0, el cociente -> +infty, asi los terminos no van a 0 y diverge.
Si x=0, la serie vale 1. Entonces R=0.

### 5

La serie sum x^n/n tiene radio R=1 (por root o ratio con a_n=1/n).
Endpoints:
- x=1: sum 1/n diverge.
- x=-1: sum (-1)^n/n converge por Leibniz.
Entonces el intervalo de convergencia es [-1, 1).

### 6

Para |x|<1:
1/(1-x)=sum_{n=0}^\infty x^n.
Deriva:
1/(1-x)^2 = sum_{n=1}^\infty n x^{n-1}.
Multiplica por x:
sum_{n=1}^\infty n x^n = x/(1-x)^2.

### 7

Usa la formula: con x=1/3:
sum_{n=1}^\infty n/3^n = (1/3)/(1-1/3)^2 = (1/3)/(4/9) = 3/4.

### 8

Para |x|<1:
1/(1+x) = sum_{n=0}^\infty (-1)^n x^n.
Integra de 0 a x:
ln(1+x) = int_0^x 1/(1+t) dt = sum_{n=0}^\infty (-1)^n x^{n+1}/(n+1)
        = sum_{n=1}^\infty (-1)^{n+1} x^n/n.

### 9

Evalua en x=1 (endpoint): ln 2 = sum_{n=1}^\infty (-1)^{n+1}/n.
Converge por Leibniz.

### 10

Taylor de orden 3:
e^x = 1 + x + x^2/2 + x^3/6 + R_4(x), con
R_4(x) = e^{xi} x^4/4! para algun xi entre 0 y x.
Para x=0.1: |R_4(0.1)| <= e^{0.1} * 0.1^4/24 < 1.11 * 1e-4/24 < 4.7e-6.

### 11

Esquema:
Sea S(x)=sum a_n (x-x0)^n con radio R.
Fija r<R. En |x-x0|<=r, la serie converge absolutamente y los terminos satisfacen un bound tipo M_n = |a_n| r^n con sum M_n convergente.
Entonces por un argumento de convergencia uniforme (Weierstrass M-test), se puede intercambiar limite con derivada en ese compacto,
obteniendo S'(x)=sum n a_n (x-x0)^{n-1}. El radio no cambia porque el limsup de |n a_n|^{1/n} es el mismo que el de |a_n|^{1/n}.

### 12

Para |x|<1:
1/(1+x^2) = 1/(1-(-x^2)) = sum_{n=0}^\infty (-1)^n x^{2n}.
Integra:
arctan x = int_0^x 1/(1+t^2) dt = sum_{n=0}^\infty (-1)^n x^{2n+1}/(2n+1).
Radio: la serie para 1/(1+x^2) tiene R=1, y al integrar mantiene R=1.

### 13

pi/4 = arctan(1) = sum_{n=0}^\infty (-1)^n/(2n+1).
Es alternante con terminos decrecientes a 0, error <= siguiente termino:
|error despues de N terminos| <= 1/(2N+3).
Queremos 1/(2N+3) <= 1e-3 => 2N+3 >= 1000 => N >= 499.
Con N=499 terminos (hasta 1/(999)), el error es <= 1/1001 < 1e-3.

### 14

Para e^x:
a_n = x^n/n!. Ratio:
|a_{n+1}/a_n| = |x|/(n+1) -> 0, converge para todo x, R=+infty.
Para sin/cos, similar porque los factoriales dominan y el ratio tambien ->0 para todo x.

### 15

Sea sum a_n (x-x0)^n y supongamos que converge en algun x con r=|x-x0|>0.
Entonces u_n := a_n (x-x0)^n -> 0, por lo tanto (u_n) es acotada: existe M con |u_n| <= M para todo n.
Para cualquier y con |y-x0| = rho < r:
|a_n (y-x0)^n| = |u_n| (rho/r)^n <= M (rho/r)^n.
Como sum M (rho/r)^n es geometrica convergente, por comparacion se obtiene que la serie en y converge absolutamente.
