# Integrales impropias y criterios de convergencia (ID: P01.T10)

## Scope

- Incluye: definiciones via limites para integrales en intervalos infinitos y/o con singularidades, convergencia/divergencia, criterios basicos (comparacion, comparacion por limite, p-test), convergencia absoluta vs condicional, un test tipo Dirichlet para oscilatorias (nivel operativo).
- Excluye: teoria de medida (P04) y tecnicas avanzadas de analisis asintotico (se refuerza en P01.T13 y fases posteriores).

## Prereqs

- P01.T09 (FTC e integracion basica).

## Core

### Definiciones (via limites)

1. Intervalo infinito:
   - int_a^{+infty} f(x) dx := lim_{b->+infty} int_a^b f(x) dx, si el limite existe (finito).
   - int_{-infty}^b f(x) dx := lim_{a->-infty} int_a^b f(x) dx.
   - int_{-infty}^{+infty} f := int_{-infty}^c f + int_c^{+infty} f (definicion como suma; ambas deben converger).

2. Singularidad en un extremo:
   - int_a^b f(x) dx con f no acotada cerca de a:
     int_a^b f := lim_{t->a+} int_t^b f, si existe.
   - Analogamente singularidad en b.

3. Singularidad interior c in (a,b):
   - int_a^b f := lim_{t->c-} int_a^t f + lim_{s->c+} int_s^b f, si ambos limites existen (finito).

### Resultados y tests basicos

1. (p-test en infinito) Para p real:
   int_1^{+infty} 1/x^p dx converge <=> p > 1. Diverge si p <= 1.

2. (p-test en 0) Para p real:
   int_0^1 1/x^p dx converge <=> p < 1. Diverge si p >= 1.

3. (Comparacion directa, no-negativas) Si 0 <= f(x) <= g(x) para x suficientemente grande (o cerca de la singularidad), entonces:
   - Si int g converge, entonces int f converge.
   - Si int f diverge a +infty y g(x) >= f(x) >= 0, entonces int g diverge a +infty.
   (En la practica: para divergence usa 0 <= g <= f y "int g diverge" implica "int f diverge".)

4. (Comparacion por limite) Si f,g >= 0 y f(x)/g(x) -> c con 0 < c < +infty, entonces int f y int g convergen o divergen juntos.

5. (Convergencia absoluta) Si int |f| converge, entonces int f converge.

6. (Dirichlet para integrales, version util) Si F(x)=int_a^x f(t) dt es acotada en [a, +infty) y g(x) es monotona con g(x)->0,
   entonces int_a^{+infty} f(x) g(x) dx converge.
   Ejemplo canonico: f(x)=sin x, F(x)=1-cos x (acotada), g(x)=1/x.

## Variants

- V1: Evaluacion explicita via antiderivadas + limites.
- V2: p-test (cambiar a modelo 1/x^p cerca de infinito o 0).
- V3: Comparacion y comparacion por limite con funciones simples.
- V4: Oscilatorias (sin/cos) con 1/x: convergencia condicional.
- V5: Detectar errores comunes: int_{-infty}^{+infty} no se define como lim_{A->infty} int_{-A}^A sin chequear.

## Worked examples (>= 5)

1. (V2) Determinar para que p converge int_1^{+infty} 1/x^p dx y calcularla cuando converge.

   Si p != 1, antiderivada: int x^{-p} dx = x^{1-p}/(1-p).
   int_1^b 1/x^p dx = (b^{1-p} - 1)/(1-p).
   Si p>1, entonces 1-p < 0 y b^{1-p} -> 0, asi el limite es (0 - 1)/(1-p) = 1/(p-1).
   Si p<1, entonces b^{1-p} -> +infty, diverge.
   Si p=1, int_1^b 1/x dx = ln b -> +infty, diverge.

2. (V2) Evaluar int_0^1 1/sqrt(x) dx.

   int x^{-1/2} dx = 2 sqrt(x).
   int_t^1 1/sqrt(x) dx = 2(1 - sqrt(t)).
   Al tomar t->0+, el limite es 2. Converge.

3. (V1) Evaluar int_0^1 ln x dx (impropia en 0).

   Integra: int ln x dx = x ln x - x + C.
   Entonces int_t^1 ln x dx = [x ln x - x]_t^1 = (0 - 1) - (t ln t - t).
   Como t ln t -> 0 cuando t->0+, se obtiene limite -1. Converge.

4. (V3) Convergencia de int_1^{+infty} 1/(x^2+1) dx.

   Para x>=1: 0 <= 1/(x^2+1) <= 1/x^2.
   Como int_1^{+infty} 1/x^2 dx converge (p=2>1), por comparacion converge.
   De hecho, su valor es [arctan x]_1^{+infty} = pi/2 - pi/4 = pi/4.

5. (V4) Convergencia de int_1^{+infty} (sin x)/x dx (convergencia condicional).

   Aplica Dirichlet:
   f(x)=sin x tiene primitiva F(x)=int_1^x sin t dt = cos 1 - cos x, que es acotada.
   g(x)=1/x es monotona y g(x)->0.
   Luego int_1^{+infty} sin x / x dx converge (no absolutamente, porque int |sin x|/x diverge).

6. (V1) Divergencia de int_1^{+infty} 1/x dx.

   int_1^b 1/x dx = ln b -> +infty. Diverge.

## Exercises (15)

1. [A] Determinar si converge int_1^{+infty} 1/x^{3/2} dx y calcular su valor.
2. [A] Determinar si converge int_1^{+infty} 1/sqrt(x) dx.
3. [A] Determinar si converge int_0^1 1/x^{1/3} dx y calcular su valor.
4. [A] Determinar si converge int_0^1 1/x dx.
5. [A] Calcular int_1^{+infty} 1/(1+x^2) dx.
6. [B] Determinar si converge int_0^1 ln x dx y calcularla.
7. [B] Usar comparacion para decidir convergencia de int_1^{+infty} 1/(x^2 + x) dx.
8. [B] Usar comparacion por limite para decidir convergencia de int_1^{+infty} (x+1)/(x^3+2) dx.
9. [B] Determinar si converge int_1^{+infty} (cos x)/x dx.
10. [B] Determinar si converge int_0^1 1/sqrt(1-x) dx.
11. [C] Probar p-test en infinito: int_1^{+infty} 1/x^p converge <=> p>1.
12. [C] Probar p-test en 0: int_0^1 1/x^p converge <=> p<1.
13. [C] Probar: si int_a^{+infty} |f| converge entonces int_a^{+infty} f converge.
14. [C] Dar un ejemplo donde lim_{A->infty} int_{-A}^A f existe pero int_{-infty}^{+infty} f no converge (como suma). Explica.
15. [C] Probar (esquema) el test de Dirichlet para integrales en la version dada.

## Solutions

### 1

p=3/2>1, converge.
Valor: int_1^{+infty} x^{-3/2} dx = [ -2 x^{-1/2} ]_1^{+infty} = 0 - (-2) = 2.

### 2

int_1^{+infty} x^{-1/2} dx tiene p=1/2<=1, diverge (crece como 2 sqrt(b)).

### 3

p=1/3<1, en (0,1) converge.
int_0^1 x^{-1/3} dx = [ (3/2) x^{2/3} ]_0^1 = 3/2.

### 4

int_0^1 1/x dx = lim_{t->0+} int_t^1 1/x dx = lim_{t->0+} (-ln t) = +infty.
Diverge.

### 5

int_1^{+infty} 1/(1+x^2) dx = [arctan x]_1^{+infty} = pi/2 - pi/4 = pi/4.

### 6

Ya visto: int_0^1 ln x dx = -1.

### 7

1/(x^2+x) = 1/(x(x+1)) <= 1/x^2 para x>=1.
Como int_1^{+infty} 1/x^2 converge, por comparacion converge.
De hecho: 1/(x(x+1)) = 1/x - 1/(x+1), asi la integral converge y vale ln((x+1)/x)|_1^{+infty} = ln 2.

### 8

Para x grande, (x+1)/(x^3+2) ~ x/x^3 = 1/x^2.
Mas formal: (x+1)/(x^3+2) / (1/x^2) = (x+1)x^2/(x^3+2) = (x^3+x^2)/(x^3+2) -> 1.
Como int_1^{+infty} 1/x^2 converge, por comparacion por limite converge.

### 9

Converge condicionalmente por Dirichlet: F(x)=int_1^x cos t dt = sin x - sin 1, acotada.
g(x)=1/x monotona a 0. Entonces int_1^{+infty} cos x / x converge.
No converge absolutamente porque int |cos x|/x diverge (comparacion con 1/x en subintervalos donde |cos|>=1/2).

### 10

Sustitucion u=1-x:
int_0^1 1/sqrt(1-x) dx = int_1^0 1/sqrt(u) (-du) = int_0^1 u^{-1/2} du = 2.
Converge.

### 11

Para p>1, la antiderivada produce un limite finito 1/(p-1).
Para p=1, ln b -> +infty diverge.
Para p<1, b^{1-p} -> +infty diverge.
Esto demuestra la equivalencia.

### 12

Para p<1:
int_t^1 x^{-p} dx = [ x^{1-p}/(1-p) ]_t^1 = (1 - t^{1-p})/(1-p) -> 1/(1-p) finito.
Para p=1: int_t^1 1/x dx = -ln t -> +infty.
Para p>1: t^{1-p} -> +infty, asi diverge.

### 13

Si int |f| converge, entonces para cualquier B:
|int_a^B f| <= int_a^B |f|.
Como la integral de |f| tiene limite finito cuando B->infty, se deduce que int_a^B f es Cauchy en B y por tanto converge.
(Formalizacion: usa desigualdad triangular y definicion de convergencia del improper integral.)

### 14

Ejemplo clasico: f(x)=1/x en R \\ {0}.
Se tiene int_{-A}^A 1/x dx = 0 para todo A (por simetria como integral impropia "principal value").
Pero int_{-infty}^0 1/x dx diverge (ln|x| -> +infty) y tambien int_0^{+infty} 1/x dx diverge.
Luego int_{-infty}^{+infty} 1/x no converge como suma, aunque el valor principal existe y es 0.

### 15

Esquema:
Sea I(B)=int_a^B f(x) g(x) dx.
Integra por partes usando F(x)=int_a^x f(t) dt (acotada) y g monotona:
I(B)=F(B)g(B) - F(a)g(a) - int_a^B F(x) g'(x) dx,
interpretando g' como derivada cuando exista o usando integracion por partes para funciones monotones (Stieltjes) a nivel de esquema.
Como F(B)g(B)->0 (F acotada y g(B)->0) y el integral con F(x)g'(x) converge por que g tiene variacion total finita en [a, +infty)
cuando es monotona y tiende a 0, se concluye que I(B) converge cuando B->+infty.

