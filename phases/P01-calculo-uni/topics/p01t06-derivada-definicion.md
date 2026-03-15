# Derivada: definicion, reglas y derivadas de orden superior (ID: P01.T06)

## Scope

- Incluye: definicion de derivada como limite de cociente incremental, interpretacion geometrica (pendiente) y como mejor aproximacion lineal, reglas basicas (suma, producto, cociente, cadena), derivadas de orden superior, diferenciabilidad vs continuidad, ejemplos tipicos de no-diferenciabilidad.
- Excluye: teoremas globales (MVT, Taylor con resto, convexidad avanzada) que van en P01.T07/P01.T08.

## Prereqs

- P01.T04 (limites).
- Recomendado: P01.T05 (continuidad).

## Core

### Definiciones

- Derivada en a:
  f'(a) = lim_{h->0} (f(a+h) - f(a))/h, si el limite existe.
  Equivalente: f'(a) = lim_{x->a} (f(x) - f(a))/(x-a).
- Diferenciable en a: f tiene derivada finita en a.
- Derivadas de orden superior: f''(a) = (f')'(a), etc, si existen.
- Aproximacion lineal (si f es diferenciable en a):
  f(a+h) = f(a) + f'(a) h + o(h) cuando h->0.

### Resultados minimos

1. Si f es diferenciable en a, entonces f es continua en a.
2. Reglas (si f,g diferenciables en a):
   - (f+g)'(a) = f'(a) + g'(a)
   - (cf)'(a) = c f'(a)
   - (fg)'(a) = f'(a)g(a) + f(a)g'(a)
   - Si g(a) != 0, (f/g)'(a) = (f'(a)g(a) - f(a)g'(a))/g(a)^2
3. Regla de la cadena: si f es diferenciable en a y g es diferenciable en f(a), entonces (g o f)'(a) = g'(f(a)) f'(a).
4. No-diferenciabilidad tipica: puntos con "cuspide" o "esquina" (ej: |x| en 0) o funciones con oscilacion fuerte.

Nota: Derivadas de sin/cos/exp/log se pueden incluir como formulas estandar si ya aceptas los limites base (p. ej. lim_{h->0} sin(h)/h = 1).
En este topico nos enfocamos en polinomios/racionales y ejemplos por definicion.

## Variants

- V1: Derivada por definicion (cociente incremental).
- V2: Reglas de derivacion (producto/cociente/cadena).
- V3: Interpretacion: recta tangente y aproximacion lineal.
- V4: Derivadas de orden superior y concavidad local (sin teoremas globales aun).
- V5: No-diferenciabilidad (por limites laterales del cociente incremental).

## Worked examples (>= 5)

1. (V1) Calcular f'(a) para f(x)=x^2 usando definicion.

   f'(a) = lim_{h->0} ((a+h)^2 - a^2)/h
         = lim_{h->0} (2ah + h^2)/h
         = lim_{h->0} (2a + h)
         = 2a.

2. (V1) Calcular f'(a) para f(x)=1/x (a != 0) usando definicion.

   f'(a) = lim_{h->0} (1/(a+h) - 1/a)/h
         = lim_{h->0} ((a - (a+h)) / (a(a+h))) / h
         = lim_{h->0} (-h / (a(a+h))) / h
         = lim_{h->0} -1/(a(a+h))
         = -1/a^2.

3. (V3) Tangente: halla la recta tangente a f(x)=x^2 en x=3.

   f(3)=9 y f'(x)=2x, asi f'(3)=6.
   Recta tangente: y = f(3) + f'(3)(x-3) = 9 + 6(x-3) = 6x - 9.

4. (V5) Mostrar que f(x)=|x| no es diferenciable en 0.

   Cociente incremental en 0:
   (f(0+h)-f(0))/h = |h|/h.
   Si h->0+ entonces |h|/h = 1.
   Si h->0- entonces |h|/h = -1.
   Como los limites laterales son distintos, el limite h->0 no existe. Luego f'(0) no existe.

5. (V2) Usar reglas: derivar f(x) = (x^2 + 1)/(x - 1) (x != 1).

   Sea u(x)=x^2+1 y v(x)=x-1.
   u'(x)=2x, v'(x)=1.
   Entonces f'(x) = (u'v - u v')/v^2 = (2x(x-1) - (x^2+1)*1)/(x-1)^2
            = (2x^2 - 2x - x^2 - 1)/(x-1)^2
            = (x^2 - 2x - 1)/(x-1)^2.

6. (V2) Cadena: derivar f(x) = (3x-2)^5.

   Sea g(x)=3x-2 y p(t)=t^5. Entonces f=p o g.
   p'(t)=5t^4 y g'(x)=3.
   Por cadena: f'(x)=p'(g(x)) g'(x) = 5(3x-2)^4 * 3 = 15(3x-2)^4.

## Exercises (15)

1. [A] Usa definicion para hallar la derivada de f(x)=x^3 en a.
2. [A] Usa definicion para hallar la derivada de f(x)=c (constante).
3. [A] Hallar la derivada de f(x)=x^2 + 3x - 1.
4. [A] Hallar la derivada de f(x)=1/x^2 (x != 0).
5. [A] Hallar la recta tangente a f(x)=x^3 en x=1.
6. [B] Probar que si f es diferenciable en a, entonces es continua en a.
7. [B] Hallar la derivada de f(x)=(x^2+1)(x-1) usando producto.
8. [B] Hallar la derivada de f(x)=(x^2-4)/(x-2) para x != 2 y simplificar.
9. [B] Decide si f(x)=|x-2| es diferenciable en x=2.
10. [B] Hallar f''(x) para f(x)=x^4 - 2x^2.
11. [C] Probar la regla del producto a partir de la definicion de derivada.
12. [C] Probar la regla del cociente (asumiendo la del producto y derivada de 1/g).
13. [C] Probar la regla de la cadena (esquema aceptable, con hipotesis claras).
14. [C] Sea f(x)=x|x|. Probar que es diferenciable en 0 y calcular f'(0).
15. [C] Sea f(x)=|x|. Probar que f es continua en 0 pero no diferenciable en 0.

## Solutions

### 1

f'(a)=lim_{h->0} ((a+h)^3 - a^3)/h
     = lim_{h->0} (3a^2 h + 3a h^2 + h^3)/h
     = lim_{h->0} (3a^2 + 3a h + h^2)
     = 3a^2.

### 2

Si f(x)=c, entonces (f(a+h)-f(a))/h = (c-c)/h = 0.
Luego f'(a)=0.

### 3

Deriva termino a termino: (x^2)'=2x, (3x)'=3, (-1)'=0.
Luego f'(x)=2x+3.

### 4

f(x)=x^{-2}. Entonces f'(x) = -2 x^{-3} = -2/x^3 (x != 0).

### 5

f(1)=1 y f'(x)=3x^2, asi f'(1)=3.
Tangente: y = 1 + 3(x-1) = 3x - 2.

### 6

Si f es diferenciable en a, existe L=f'(a) tal que:
lim_{h->0} (f(a+h)-f(a))/h = L.
Entonces:
f(a+h)-f(a) = h * (f(a+h)-f(a))/h.
Tomando limites cuando h->0:
lim_{h->0} (f(a+h)-f(a)) = lim_{h->0} h * (f(a+h)-f(a))/h = 0 * L = 0,
usando que h->0 y el cociente -> L.
Luego lim_{x->a} f(x) = f(a), es decir f es continua en a.

### 7

f(x)=(x^2+1)(x-1).
u=x^2+1, u'=2x; v=x-1, v'=1.
Por producto: f' = u'v + uv' = 2x(x-1) + (x^2+1)*1 = 2x^2 - 2x + x^2 + 1 = 3x^2 - 2x + 1.

### 8

Para x != 2, (x^2-4)/(x-2) = (x-2)(x+2)/(x-2) = x+2.
Luego f'(x)=1 para x != 2.

### 9

f(x)=|x-2|. Por el mismo argumento que |x| en 0, no es diferenciable en x=2:
el cociente incremental desde la derecha da 1 y desde la izquierda da -1.

### 10

f(x)=x^4 - 2x^2.
f'(x)=4x^3 - 4x.
f''(x)=12x^2 - 4.

### 11

Sea h(x)=f(x)g(x). Entonces:
h'(a)=lim_{t->0} (f(a+t)g(a+t) - f(a)g(a))/t.
Suma y resta f(a+t)g(a):
Numerador = f(a+t)g(a+t) - f(a+t)g(a) + f(a+t)g(a) - f(a)g(a)
         = f(a+t)(g(a+t)-g(a)) + g(a)(f(a+t)-f(a)).
Divide por t:
h'(a)=lim_{t->0} f(a+t) * (g(a+t)-g(a))/t + g(a) * (f(a+t)-f(a))/t.
Como f es diferenciable, es continua, asi f(a+t)->f(a).
Entonces el limite es f(a)g'(a) + g(a)f'(a).

### 12

Si q(x)=f(x)/g(x) y g(a)!=0, entonces q = f * (1/g).
Basta derivar r(x)=1/g(x): r' = -(g')/g^2 (se obtiene del producto: g*r=1 => (g*r)'=0).
Luego q' = f'*(1/g) + f*r' = f'/g - f g'/g^2 = (f'g - f g')/g^2.

### 13

Esquema:
Sea F = g o f. Considera:
[F(a+h) - F(a)]/h = [g(f(a+h)) - g(f(a))]/(f(a+h)-f(a)) * [f(a+h)-f(a)]/h.
Si f'(a) existe, entonces f(a+h)-f(a) -> 0, y el segundo factor -> f'(a).
Si g es diferenciable en f(a), el primer factor -> g'(f(a)).
Entonces el producto -> g'(f(a)) f'(a).
Hipotesis clave: f(a+h) != f(a) para h pequenos, o tratar el caso cuando coincide como limite.

### 14

f(x)=x|x|.
Para x>0, f(x)=x^2. Para x<0, f(x)=-x^2.
Entonces:
f'(0)=lim_{h->0} (f(h)-f(0))/h = lim_{h->0} (h|h|)/h = lim_{h->0} |h| = 0.
Luego es diferenciable en 0 y f'(0)=0.

### 15

Continuidad en 0: lim_{x->0} |x| = 0 = f(0).
No diferenciabilidad en 0: el cociente |h|/h tiende a 1 por derecha y -1 por izquierda, asi no existe el limite.

