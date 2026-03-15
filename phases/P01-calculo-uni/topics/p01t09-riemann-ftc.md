# Integral de Riemann y teorema fundamental (FTC) (ID: P01.T09)

## Scope

- Incluye: integral definida de Riemann (particiones, sumas), propiedades basicas, teorema fundamental del calculo (partes I y II), integracion por sustitucion y por partes como consecuencias de la regla de la cadena y del producto.
- Excluye: integral de Lebesgue (P04), integrales impropias (P01.T10).

## Prereqs

- P01.T05 (continuidad, EVT/IVT).
- P01.T06 (derivada y reglas).

## Core

### Definiciones

- Particion de [a,b]: P = {a = x_0 < x_1 < ... < x_n = b}.
- Norma de la particion: ||P|| = max_i (x_i - x_{i-1}).
- Suma de Riemann (con tags c_i in [x_{i-1}, x_i]):
  S(f,P,c) = sum_{i=1}^n f(c_i) (x_i - x_{i-1}).
- f es integrable de Riemann en [a,b] si existe I tal que para toda sucesion de particiones P_k con ||P_k||->0
  (y cualquier eleccion de tags), se cumple S(f,P_k,c^{(k)}) -> I. Entonces definimos I = int_a^b f(x) dx.

Nota: equivalente clasico (via sums superiores/inferiores) se puede introducir si lo necesitas para pruebas.

### Teoremas (enunciados)

1. (Integrabilidad de continuas) Si f es continua en [a,b], entonces es Riemann-integrable en [a,b].
2. (Linealidad) int (af + bg) = a int f + b int g.
3. (Aditividad) int_a^b f = int_a^c f + int_c^b f para a<c<b.
4. (Comparacion) Si f(x) <= g(x) en [a,b], entonces int_a^b f <= int_a^b g.
5. (FTC I) Si f es integrable en [a,b] y definimos F(x) = int_a^x f(t) dt, entonces F es continua en [a,b].
   Si ademas f es continua en x0, entonces F es diferenciable en x0 y F'(x0)=f(x0).
6. (FTC II) Si f es continua en [a,b] y G es cualquier antiderivada (G'=f) en (a,b), entonces:
   int_a^b f(x) dx = G(b) - G(a).
7. (Sustitucion) Si u es diferenciable y f es continua, entonces:
   int_a^b f(u(x)) u'(x) dx = int_{u(a)}^{u(b)} f(t) dt.
8. (Por partes) Si u,v son diferenciables, entonces:
   int_a^b u(x) v'(x) dx = [u(x)v(x)]_a^b - int_a^b u'(x) v(x) dx.

## Variants

- V1: Calculo de integrales definidas via antiderivadas (FTC II).
- V2: Sustitucion para "deshacer" composiciones.
- V3: Integracion por partes para productos y logaritmos.
- V4: Uso de comparacion/squeeze para bounds de integrales.
- V5: Interpretaciones geometricas (area signed; promedio).
- V6: Construir funciones via F(x)=int_a^x f y derivarlas (FTC I).

## Worked examples (>= 5)

1. (V1) Calcular int_0^1 x^2 dx.

   Una antiderivada es G(x)=x^3/3. Por FTC II:
   int_0^1 x^2 dx = G(1)-G(0)=1/3.

2. (V1) Calcular int_0^{pi/2} cos x dx.

   Antiderivada: sin x. Entonces:
   int_0^{pi/2} cos x dx = sin(pi/2) - sin(0) = 1.

3. (V2) Calcular int_0^1 (2x)/(1+x^2) dx.

   Sustitucion t = 1 + x^2 => dt = 2x dx.
   Cuando x=0, t=1. Cuando x=1, t=2.
   Entonces int_0^1 2x/(1+x^2) dx = int_1^2 1/t dt = ln t |_1^2 = ln 2.

4. (V3) Calcular int_0^1 x e^x dx.

   Por partes: toma u=x (u'=1), dv=e^x dx (v=e^x).
   int_0^1 x e^x dx = [x e^x]_0^1 - int_0^1 1 * e^x dx
                    = (1*e - 0) - (e^x |_0^1)
                    = e - (e - 1)
                    = 1.

5. (V6) Sea F(x)=int_0^x (t^2+1) dt. Calcular F'(x) y F(2).

   Como f(t)=t^2+1 es continua, por FTC I:
   F'(x)=x^2+1.
   Para F(2), usa FTC II: antiderivada de t^2+1 es t^3/3 + t.
   F(2)= (8/3 + 2) - 0 = 14/3.

6. (V4) Bound: probar que para todo x en [0,1], int_0^1 x^2 dx <= int_0^1 x dx.

   En [0,1], se tiene x^2 <= x. Por comparacion:
   int_0^1 x^2 dx <= int_0^1 x dx.
   (De hecho 1/3 <= 1/2.)

## Exercises (15)

1. [A] Calcular int_0^2 3x^2 dx.
2. [A] Calcular int_1^e (1/x) dx.
3. [A] Calcular int_0^{pi/2} sin x dx.
4. [A] Calcular int_0^1 (1/(1+x^2)) dx.
5. [A] Calcular int_{-1}^1 |x| dx.
6. [B] Calcular int_0^1 (x^2+1) dx.
7. [B] Usar sustitucion para calcular int_0^1 2x/(1+x^2) dx.
8. [B] Usar sustitucion para calcular int_0^{pi} sin x dx.
9. [B] Usar partes para calcular int_0^1 x ln(1+x) dx.
10. [B] Sea F(x)=int_1^x (1/t) dt para x>0. Hallar F'(x) y F(e^2).
11. [C] Probar linealidad: int (af+bg) = a int f + b int g (asumiendo integrabilidad).
12. [C] Probar comparacion: si f<=g en [a,b], entonces int f <= int g.
13. [C] Derivar la formula de integracion por partes a partir de la regla del producto.
14. [C] Derivar la formula de sustitucion a partir de la regla de la cadena (esquema aceptable).
15. [C] (Integrabilidad) Mostrar que la funcion de Dirichlet f(x)=1 si x es racional y 0 si x es irracional no es Riemann-integrable en [0,1].

## Solutions

### 1

Antiderivada: x^3. Entonces int_0^2 3x^2 dx = x^3 |_0^2 = 8.

### 2

Antiderivada: ln x. int_1^e (1/x) dx = ln x |_1^e = 1 - 0 = 1.

### 3

Antiderivada: -cos x. Entonces:
int_0^{pi/2} sin x dx = [-cos x]_0^{pi/2} = (-cos(pi/2)) - (-cos 0) = 0 - (-1) = 1.

### 4

Antiderivada: arctan x. Entonces:
int_0^1 1/(1+x^2) dx = arctan(1) - arctan(0) = pi/4.

### 5

|x| es par, asi:
int_{-1}^1 |x| dx = 2 int_0^1 x dx = 2 * [x^2/2]_0^1 = 1.

### 6

int_0^1 (x^2+1) dx = [x^3/3 + x]_0^1 = 1/3 + 1 = 4/3.

### 7

Ya hecho en ejemplos: sustitucion t=1+x^2 da el valor ln 2.

### 8

int_0^{pi} sin x dx = [-cos x]_0^{pi} = (-cos pi) - (-cos 0) = -(-1) - (-(1)) = 2.

### 9

I = int_0^1 x ln(1+x) dx.
Por partes: u = ln(1+x), dv = x dx.
Entonces du = 1/(1+x) dx y v = x^2/2.
I = [ (x^2/2) ln(1+x) ]_0^1 - int_0^1 (x^2/2) * (1/(1+x)) dx
  = (1/2) ln 2 - (1/2) int_0^1 x^2/(1+x) dx.
Ahora divide: x^2/(1+x) = x - 1 + 1/(1+x).
Entonces:
int_0^1 x^2/(1+x) dx = int_0^1 (x - 1) dx + int_0^1 1/(1+x) dx
                      = [x^2/2 - x]_0^1 + [ln(1+x)]_0^1
                      = (1/2 - 1) + ln 2
                      = -1/2 + ln 2.
Sustituyendo:
I = (1/2) ln 2 - (1/2)(-1/2 + ln 2) = (1/2) ln 2 + 1/4 - (1/2) ln 2 = 1/4.

### 10

F(x)=int_1^x (1/t) dt = ln x (por FTC II).
Entonces F'(x)=1/x (por FTC I o derivada de ln).
F(e^2)=ln(e^2)=2.

### 11

Sea I_f = int_a^b f, I_g = int_a^b g.
Por definicion via sumas de Riemann:
S(af+bg,P,c) = sum (a f(c_i) + b g(c_i)) Delta x_i
             = a sum f(c_i) Delta x_i + b sum g(c_i) Delta x_i
             = a S(f,P,c) + b S(g,P,c).
Si S(f,P_k,.) -> I_f y S(g,P_k,.) -> I_g cuando ||P_k||->0, entonces por continuidad del limite:
S(af+bg,P_k,.) -> a I_f + b I_g. Luego int (af+bg) = a int f + b int g.

### 12

Si f(x) <= g(x) en [a,b], entonces para cualquier particion y tags:
S(f,P,c) <= S(g,P,c) porque cada termino f(c_i) Delta x_i <= g(c_i) Delta x_i.
Al tomar limites cuando ||P||->0, se obtiene int f <= int g.

### 13

Regla del producto: (u v)' = u' v + u v'.
Integra en [a,b] y aplica FTC II:
int_a^b (u v)' dx = (u v)(b) - (u v)(a).
Pero int_a^b (u v)' dx = int_a^b u'v dx + int_a^b u v' dx.
Reordena:
int_a^b u v' dx = (u v)(b) - (u v)(a) - int_a^b u' v dx.

### 14

Sea u diferenciable y f continua. Considera F(t)=int_{t0}^t f(s) ds, asi F'=f (FTC I).
Entonces (F o u)'(x)=F'(u(x)) u'(x) = f(u(x)) u'(x) por regla de la cadena.
Integra ambos lados en [a,b] y usa FTC II:
int_a^b f(u(x)) u'(x) dx = int_a^b (F o u)'(x) dx = F(u(b)) - F(u(a)) = int_{u(a)}^{u(b)} f(t) dt.

### 15

En cualquier subintervalo de [0,1], hay racionales e irracionales.
Si tomas una particion P, en cada subintervalo [x_{i-1}, x_i] se cumple:
inf f = 0 (por irracionales) y sup f = 1 (por racionales).
Entonces la suma inferior L(P)=0*(b-a)=0 y la suma superior U(P)=1*(b-a)=1.
Como esto ocurre para toda particion, sup_P L(P)=0 y inf_P U(P)=1, no coinciden.
Por el criterio clasico de integrabilidad, f no es Riemann-integrable en [0,1].
