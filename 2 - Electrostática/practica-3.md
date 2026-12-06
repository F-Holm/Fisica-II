# Tema 2 — Electrostática: ejercicios resueltos (parte 3)

Ejercicios 26 a 36. [← Parte 2](practica-2.md) (ejercicios 13 a 25) · [Parte 1](practica.md) (ejercicios 1 a 12, con la introducción y el índice de ejercicios).

---

### Ejercicio 26

Se coloca una carga puntual *Q>0* en el centro de una cáscara metálica esférica de radios interno *r<sub>INT</sub>* y externo *r<sub>EXT</sub>*. Suponiendo que la cáscara esférica tiene carga *q>0*,

a) halle la expresión del campo eléctrico y del potencial electrostático en las regiones *r* < *r<sub>INT</sub>*, *r<sub>INT</sub>* < *r* < *r<sub>EXT</sub>*, *r*> *r<sub>EXT</sub>*;

b) grafique la función campo eléctrico suponiendo $1 + \frac{q}{Q} > \left(\frac{r_{EXT}}{r_{INT}}\right)^2$

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Distribución de cargas.** Dentro del metal $E = 0$. Una esfera gaussiana dentro del metal tiene que encerrar carga nula, así que en la superficie interna ($r_{INT}$) se induce $-Q$. Como la cáscara tiene carga total $q$, en la superficie externa queda $q + Q$.

**Paso 2 — Campos por Gauss** (esferas concéntricas, $E\cdot4\pi r^2 = Q_{enc}/\varepsilon_0$):

- $r < r_{INT}$: $Q_{enc} = Q$, entonces $\vec E = \dfrac{Q}{4\pi\varepsilon_0r^2}\hat e_r$.
- $r_{INT} < r < r_{EXT}$ (metal): $E = 0$.
- $r > r_{EXT}$: $Q_{enc} = Q + q$, entonces $\vec E = \dfrac{q + Q}{4\pi\varepsilon_0r^2}\hat e_r$.

**Paso 3 — Potenciales.** Se integra desde afuera hacia adentro (cero en el infinito) y se pide continuidad:

- $r > r_{EXT}$: $V(r) = \dfrac{q + Q}{4\pi\varepsilon_0r}$.
- En el metal el potencial es constante e igual al de su superficie externa: $V = \dfrac{q + Q}{4\pi\varepsilon_0r_{EXT}}$.
- $r < r_{INT}$: $V(r) = V(r_{INT}) - \displaystyle\int_{r_{INT}}^{r}E\ dr = V(r_{INT}) + \dfrac{Q}{4\pi\varepsilon_0}\left(\dfrac1r - \dfrac{1}{r_{INT}}\right)$.

**Paso 4 — Gráfico (ítem b).** El campo decrece como $1/r^2$ hasta $r_{INT}$ (donde vale $kQ/r_{INT}^2$), es nulo dentro del metal y salta en $r_{EXT}$ a $k(Q + q)/r_{EXT}^2$. La condición del enunciado equivale a $\dfrac{k(Q + q)}{r_{EXT}^2} > \dfrac{kQ}{r_{INT}^2}$: el valor justo afuera de la cáscara es **mayor** que el valor justo antes de entrar.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Una carga $Q > 0$ en el centro de una cáscara esférica de metal (radios $r_{INT}$ y $r_{EXT}$) que tiene carga $q > 0$.
- **a)** El campo y el potencial adentro, en el metal y afuera. **b)** El gráfico del campo.

**La idea, desde cero.** En un **conductor** en equilibrio el campo adentro del metal es cero (si no, sus cargas libres se moverían). Con eso y la **ley de Gauss** ($E\cdot4\pi r^2 = \frac{Q_{enc}}{\varepsilon_0}$ para una esfera concéntrica) se sabe dónde se acomodan las cargas. El potencial se obtiene integrando el campo desde el infinito, $V(r) = -\int_\infty^rE\ dr$, y es continuo.

**Resolución explicada.**

**Paso 1 — Dónde está la carga.** Una esfera gaussiana dentro del metal tiene $E = 0$, así que encierra carga cero. Para compensar la $Q$ del centro, en la superficie interna aparece $-Q$. La cáscara tiene $q$ en total, así que en la externa queda $q + Q$.

**Paso 2 — Campos.** Adentro ($r < r_{INT}$) se encierra solo $Q$: $E = \frac{kQ}{r^2}$. En el metal, cero. Afuera se encierra $Q + q$: $E = \frac{k(Q + q)}{r^2}$.

**Paso 3 — Potencial afuera.** Integrando desde el infinito, como para una carga puntual: $V = \frac{k(Q + q)}{r}$.

**Paso 4 — En el metal.** Sin campo, el potencial no cambia: vale lo mismo que en $r_{EXT}$.

**Paso 5 — Adentro.** Se parte de $V(r_{INT})$ y se suma lo que aporta el campo de $Q$ al acercarse: $V(r) = V(r_{INT}) + kQ\left(\frac1r - \frac{1}{r_{INT}}\right)$.

**Paso 6 — Gráfico (ítem b).** Cae como $\frac{1}{r^2}$, se anula en el metal y reaparece en $r_{EXT}$ con un salto. La condición del enunciado dice que el valor justo afuera, $\frac{k(Q + q)}{r_{EXT}^2}$, es mayor que el de justo antes del metal, $\frac{kQ}{r_{INT}^2}$.

</details>

</details>

**Respuesta:**

- $0 < r < r_{INT}$: $\vec E = \dfrac{Q}{4\pi\varepsilon_0r^2}\hat e_r$; $V(r) = V(r_{INT}) + \dfrac{Q}{4\pi\varepsilon_0}\left(\dfrac1r - \dfrac{1}{r_{INT}}\right)$, con $V(r_{INT}) = \dfrac{q + Q}{4\pi\varepsilon_0r_{EXT}}$
- $r_{INT} < r < r_{EXT}$: $E = 0$; $V(r) = \dfrac{q + Q}{4\pi\varepsilon_0r_{EXT}}$
- $r > r_{EXT}$: $\vec E = \dfrac{q + Q}{4\pi\varepsilon_0r^2}\hat e_r$; $V(r) = \dfrac{q + Q}{4\pi\varepsilon_0r}$
- b) Gráfico de la guía:

![Gráfico E(r) del ejercicio 26](img/ej-26-respuesta.png)

</details>

---

### Ejercicio 27

Dos esferas huecas concéntricas de radios *r<sub>a</sub>* y *r<sub>b</sub>>r<sub>a</sub>*, están cargadas con cargas *Q<sub>a</sub>* > 0 y *Q<sub>b</sub>* < 0, respectivamente. Se transporta una carga negativa desde la esfera exterior a la interior. Justifique e indique claramente:

a) la dirección y el sentido del campo eléctrico de la configuración en la región interna;

b) la dirección y el sentido de la fuerza eléctrica sobre la carga *q* < 0;

c) la dirección y sentido del gradiente de potencial;

d) el signo del trabajo que debemos realizar en contra de la fuerza eléctrica para transportar la carga a velocidad constante.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Región entre esferas ($r_a < r < r_b$).** Por Gauss, solo cuenta la carga encerrada $Q_a > 0$: $\vec E = \dfrac{kQ_a}{r^2}\hat e_r$, **radial saliente** (va de la esfera positiva a la negativa).

**Paso 2 — Fuerza sobre $q < 0$.** $\vec F = q\vec E$ es opuesta a $\vec E$: **radial entrante** (la carga negativa es atraída por la esfera interior positiva).

**Paso 3 — Gradiente.** $\nabla V = -\vec E$: **radial entrante** (el potencial crece hacia la esfera positiva).

**Paso 4 — Trabajo externo.** La carga va de afuera hacia adentro, en el mismo sentido que $\vec F$. Para ir a velocidad constante, nuestra fuerza tiene que ser opuesta a $\vec F$ (saliente) mientras el desplazamiento es entrante, así que el trabajo es **negativo**.

Otra forma de verlo: $W_{ext} = q\ (V_a - V_b)$, con $q < 0$ y $V_a > V_b$, da $W_{ext} < 0$.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Dos cáscaras esféricas concéntricas: la interior (radio $r_a$) con carga positiva y la exterior ($r_b$) con negativa. Se lleva una carga $q < 0$ de la exterior a la interior.
- **Qué piden:** el sentido del campo entre ellas, de la fuerza sobre $q$, del gradiente de potencial, y el signo del trabajo externo.

**La idea, desde cero.** Por la **ley de Gauss**, entre las cáscaras solo cuenta la carga encerrada, la de la interior. La fuerza sobre una carga es $q\vec E$: si $q$ es negativa, va al revés del campo. El **gradiente** del potencial apunta hacia donde $V$ crece más rápido, y $\vec E = -\nabla V$: el campo va de potencial alto a bajo. El trabajo de una fuerza es positivo si empuja en el sentido del movimiento y negativo si se opone.

**Resolución explicada.**

**Paso 1 — Campo.** Encierra $Q_a > 0$: $E = \frac{kQ_a}{r^2}$, radial hacia afuera.

**Paso 2 — Fuerza.** $q < 0$: hacia adentro. La interior positiva atrae a la carga negativa.

**Paso 3 — Gradiente.** Opuesto al campo: hacia adentro. El potencial es mayor cerca de la cáscara positiva.

**Paso 4 — Trabajo.** La carga va hacia adentro, empujada por el campo. Para que no acelere hay que frenarla con una fuerza hacia afuera: se opone al movimiento, trabajo negativo. Con potenciales: $W_{ext} = q(V_a - V_b)$, con $q < 0$ y $V_a > V_b$, negativo.

</details>

</details>

**Respuesta:**

- a) $\vec E$ tiene dirección radial saliente, pues se dirige de la esfera con carga positiva a la de carga negativa.
- b) $\vec F$ es un vector opuesto a $\vec E$ porque la carga es negativa (la fuerza es radial y entrante).
- c) El gradiente de potencial es radial y entrante, porque siempre es un vector opuesto a $\vec E$.
- d) El trabajo es negativo porque ejercemos fuerza en sentido contrario al desplazamiento.

</details>

---

### Ejercicio 28

Regrese al ejercicio 4, y suponiendo *q’ = −2Q*, halle la expresión del potencial que origina la configuración en todo punto del eje *X / x≠0*. Calcule la expresión del trabajo que realiza el campo eléctrico si se transporta la carga *q’* entre dos puntos *x<sub>1</sub>>0* y *x<sub>2</sub>*>x<sub>1</sub> en presencia de las cargas *Q*. Compare con el valor hallado en el inciso (c) del problema 4.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Potencial en $(x; 0)$.** Las dos $Q$ están a $\sqrt{x^2 + \ell^2}$ y $q' = -2Q$ está a $|x|$:

$$V(x) = \frac{2kQ}{\sqrt{x^2 + \ell^2}} + \frac{kq'}{|x|} = 2kQ\left(\frac{1}{\sqrt{x^2 + \ell^2}} - \frac{1}{|x|}\right)$$

**Paso 2 — Trabajo sobre $q'$.** Si se mueve $q'$, solo la afectan las $Q$ (una carga no interactúa con su propio campo). El potencial de las $Q$ es $V_Q = \dfrac{2kQ}{\sqrt{x^2 + \ell^2}}$:

$$W = -q'\ [V_Q(x_2) - V_Q(x_1)] = -2kQq'\left(\frac{1}{\sqrt{x_2^2 + \ell^2}} - \frac{1}{\sqrt{x_1^2 + \ell^2}}\right)$$

**Paso 3 — Comparación con el 4c.** En el 4c la carga que se mueve es una carga de prueba que siente el campo de **las tres** cargas; acá $q'$ siente solo el de las dos $Q$. Por eso las expresiones difieren (falta el término $1/x$).

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Las cargas del ejercicio 4 con $q' = -2Q$: $Q$ en $(0;\ \pm\ell)$ y $q'$ en el origen.
- **Qué piden:** el potencial en el eje $x$; el trabajo del campo al mover $q'$ de $x_1$ a $x_2$ en presencia de las $Q$; y compararlo con el 4c.

**La idea, desde cero.** El potencial de varias cargas puntuales es la suma con signo de $\frac{kq_i}{r_i}$. El trabajo que hace el campo sobre una carga que se mueve es $W = -q\Delta V$, donde $V$ es el potencial de **las otras** cargas: una carga no se empuja a sí misma.

**Resolución explicada.**

**Paso 1 — Distancias.** Desde $(x;\ 0)$, cada $Q$ está a $\sqrt{x^2 + \ell^2}$ y $q'$ a $\lvert x\rvert$.

**Paso 2 — Potencial.** $V = \frac{2kQ}{\sqrt{x^2 + \ell^2}} - \frac{2kQ}{\lvert x\rvert}$.

**Paso 3 — Trabajo sobre $q'$.** Si se mueve $q'$, su propio término no cuenta; solo el de las $Q$:

$$W = -q'\left[V_Q(x_2) - V_Q(x_1)\right] = -2kQq'\left(\frac{1}{\sqrt{x_2^2 + \ell^2}} - \frac{1}{\sqrt{x_1^2 + \ell^2}}\right)$$

**Paso 4 — Comparación.** En el 4c la carga que se movía era otra, $q$, y sentía a las tres cargas: aparecía además el término $\frac1x$ de $q'$. Acá ese término no está.

</details>

</details>

**Respuesta:** $V(x) = 2kQ\left(\dfrac{1}{\sqrt{x^2 + \ell^2}} - \dfrac1x\right)$ (para $x > 0$); $W = -2kQq'\left(\dfrac{1}{\sqrt{x_2^2 + \ell^2}} - \dfrac{1}{\sqrt{x_1^2 + \ell^2}}\right)$

</details>

---

### Ejercicio 29

Las cargas *q<sub>1</sub>* = 2μC y *q<sub>2</sub>* = −3μC de la figura, ubicadas en los puntos A y B, respectivamente, se hallan separadas una distancia AB=2m. Desde el punto C, ubicado un metro por debajo del punto medio del segmento AB, se lleva una carga *q<sub>3</sub>* = 5μC al punto D, 30 cm a la derecha de *q<sub>1</sub>*.

a) calcule el trabajo realizado para transportar la carga *q<sub>3</sub>* desde C hasta D por los siguientes caminos

a1) por la recta CD

a2) CH +HD (H es el punto medio del segmento AB) ;

a3) CC’+C´D (C’ es el punto situado 2m por encima de C);

b) calcule la fuerza necesaria para mantener a la carga *q<sub>3</sub>* en equilibrio en el punto D;

c) discuta y justifique si el trabajo necesario para llevar la carga *q<sub>3</sub>* a 30 cm a la izquierda de *q<sub>2</sub>* es mayor, menor o igual que el calculado en el punto (a);

d) discuta y justifique cómo cambiarían cualitativamente los resultados de los puntos (a) y (b) si la carga *q<sub>3</sub>* fuera negativa.

![Figura del ejercicio 29](img/ej-29.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Coordenadas (m).** A $(-1; 0)$, B $(1; 0)$, H $(0; 0)$, C $(0; -1)$, D $(-0{,}7; 0)$.

**Paso 1 — El camino no importa.** El campo electrostático es conservativo: el trabajo depende solo de los extremos. Los tres caminos (a1, a2, a3) dan el mismo resultado:

$$W_{ext} = q_3\ (V_D - V_C)$$

**Paso 2 — Potenciales.**

$$V_C = \frac{k q_1}{\sqrt2} + \frac{k q_2}{\sqrt2} = \frac{18000 - 27000}{1{,}414}\ \text{V} = -6364\ \text{V}$$

$$V_D = \frac{kq_1}{0{,}3} + \frac{kq_2}{1{,}7} = (60000 - 15882)\ \text{V} = 44118\ \text{V}$$

**Paso 3 — Trabajo (ítem a).**

$$W = 5\times10^{-6}\cdot(44118 + 6364)\ \text{J} = 0{,}25\ \text{J}$$

**Paso 4 — Fuerza en D (ítem b).** D está sobre la recta AB, así que todas las fuerzas son horizontales:

- $q_1$ (positiva, a 0,3 m a la izquierda) repele a $q_3$ hacia $+x$: $\dfrac{kq_1q_3}{0{,}3^2} = 1{,}0\ \text{N}$.
- $q_2$ (negativa, a 1,7 m a la derecha) atrae a $q_3$ hacia $+x$: $\dfrac{k|q_2|q_3}{1{,}7^2} = 0{,}047\ \text{N}$.

La fuerza eléctrica total es $1{,}047$ N hacia $+x$. La fuerza necesaria para el equilibrio es la opuesta: $\vec F = (-1{,}047; 0)$ N.

**Paso 5 — Ítem c.** Punto E $(0{,}7; 0)$: $V_E = \dfrac{18000}{1{,}7} - \dfrac{27000}{0{,}3} = -79412$ V, entonces

$$W = q_3\ (V_E - V_C) = 5\times10^{-6}\ (-79412 + 6364)\ \text{J} = -0{,}365\ \text{J}$$

Su **módulo** es mayor que el de (a).

**Paso 6 — Ítem d.** Si $q_3$ fuera negativa, $W = q_3\Delta V$ y $\vec F = q_3\vec E$ cambian de signo, con el mismo módulo.

> La guía da $W = 0{,}22$ J en (a) y $\vec F = -(79{,}5; 15{,}9)\times10^{-3}$ N en (b). Ese vector es la fuerza calculada en el punto **C**, no en D (en D no puede haber componente $y$, porque D está sobre la recta AB). Con las posiciones del enunciado, $W = 0{,}25$ J.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- $q_1 = 2$ μC en A y $q_2 = -3$ μC en B, a 2 m. Se lleva $q_3 = 5$ μC desde C (1 m debajo del punto medio) hasta D (30 cm a la derecha de $q_1$).
- **a)** El trabajo por tres caminos distintos. **b)** La fuerza para sostener $q_3$ en D. **c)** Si llevarla a 30 cm de $q_2$ cuesta más o menos. **d)** Qué cambia si $q_3$ es negativa.

**La idea, desde cero.** La fuerza eléctrica es **conservativa**: su trabajo depende solo de dónde empieza y dónde termina el camino, no de por dónde va. Por eso se usa el potencial: el trabajo externo a velocidad constante es $W = q(V_f - V_i)$, con $V = \sum\frac{kq_i}{r_i}$. Para sostener una carga quieta hay que hacer una fuerza igual y opuesta a la eléctrica.

**Resolución explicada.**

**Paso 1 — Ubicar.** A en $(-1;\ 0)$, B en $(1;\ 0)$, C en $(0;\ -1)$, D en $(-0{,}7;\ 0)$.

**Paso 2 — Potencial en C.** Está a $\sqrt2$ m de las dos: $V_C = \frac{18000 - 27000}{1{,}414} = -6364$ V.

**Paso 3 — Potencial en D.** A 0,3 m de $q_1$ y a 1,7 m de $q_2$: $V_D = 60000 - 15882 = 44118$ V.

**Paso 4 — Trabajo (ítem a).** $W = 5\times10^{-6}\cdot50482$ J $= 0{,}25$ J, igual por los tres caminos.

**Paso 5 — Fuerza en D (ítem b).** D está en la recta AB: todo es horizontal. $q_1$ repele a $q_3$ hacia la derecha con 1,0 N; $q_2$ la atrae hacia la derecha con 0,047 N. Hay que empujar con 1,05 N hacia la izquierda.

**Paso 6 — Ítem c.** Cerca de $q_2$ el potencial es muy negativo ($-79412$ V): $W = -0{,}365$ J, mayor en módulo.

**Paso 7 — Ítem d.** Con $q_3$ negativa, tanto $W = q_3\Delta V$ como $\vec F = q_3\vec E$ cambian de signo.

</details>

</details>

**Respuesta:**

- a) $W = 0{,}25$ J por cualquiera de los tres caminos (la guía: 0,22 J).
- b) En D: $\vec F = (-1{,}05; 0)$ N (la guía da $-(79{,}5; 15{,}9)\times10^{-3}$ N, que corresponde al punto C).
- c) El módulo del trabajo es mayor: $W = -0{,}36$ J.
- d) Ambos cambiarían de signo.

</details>

---

### Ejercicio 30

Un anillo de radio *R<sub>a</sub>*=3m, tiene densidad de carga uniforme λ=2×10<sup>−8</sup>C/m y se halla sobre el plano XY. Calcule el trabajo que realiza el campo eléctrico para transportar a velocidad constante una carga puntual *q*= 10 μC desde el centro del anillo hasta la posición *z*=4m.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Potencial del anillo en su eje.** Con $Q = 2\pi R_a\lambda$:

$$V(z) = \frac{2\pi k\lambda R_a}{\sqrt{R_a^2 + z^2}}$$

**Paso 2 — Trabajo del campo.**

$$W = -q\ [V(4) - V(0)] = -2\pi k\lambda q R_a\left(\frac{1}{\sqrt{R_a^2 + z^2}}\right)\Bigg|_0^{4}$$

**Paso 3 — Cálculo.** $2\pi k\lambda R_a = 2\pi\cdot9\times10^9\cdot2\times10^{-8}\cdot3 = 3393\ \text{V m}$:

$$W = -10^{-5}\cdot3393\cdot\left(\frac15 - \frac13\right)\ \text{J} = 4{,}52\times10^{-3}\ \text{J}$$

Es positivo: el campo del anillo empuja a la carga positiva a lo largo del eje, alejándola.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Un anillo de radio 3 m con $\lambda = 2\times10^{-8}$ C/m.
- **Qué piden:** el trabajo del campo al llevar una carga de 10 μC desde el centro hasta $z = 4$ m sobre el eje.

**La idea, desde cero.** El potencial de una carga repartida es la suma de los potenciales de sus pedacitos, $dV = \frac{k\ dq}{r}$. Sobre el eje del anillo, todos los pedacitos están a la misma distancia $\sqrt{R^2 + z^2}$. El trabajo del campo es $W = -q\Delta V$.

**Resolución explicada.**

**Deducción del potencial en el eje** (atajo: $V = \frac{kQ}{\sqrt{R^2 + z^2}}$). Como la distancia es la misma para todos los pedacitos, sumar es multiplicar por la carga total $Q = 2\pi R\lambda$.

**Paso 1 — Valores.** $kQ = 9\times10^9\cdot2\pi\cdot3\cdot2\times10^{-8} = 3393$ V m. En el centro, $V = \frac{3393}{3} = 1131$ V. En $z = 4$, $V = \frac{3393}{5} = 678{,}6$ V.

**Paso 2 — Trabajo.** $W = -10^{-5}(678{,}6 - 1131)$ J $= 4{,}52\times10^{-3}$ J. Positivo: el anillo empuja a la carga positiva hacia afuera por el eje.

</details>

</details>

**Respuesta:** $W = -2\pi k_0\lambda qR_a\left(\dfrac{1}{\sqrt{R_a^2 + z^2}}\right)\Big|_0^{z=4} = 4{,}52\times10^{-3}$ J

</details>

---

### Ejercicio 31

Un conductor esférico de radio *r<sub>1</sub>* tiene carga *q>0*. Se encuentra en el interior de una cáscara esférica conductora de radios interno *r<sub>2</sub>* y externo *r<sub>3</sub>*. Las esferas son concéntricas y la externa se halla conectada a una pila de potencial *V<sub>1</sub>*. Halle la expresión

a) de la cantidad de carga neta *Q* sobre la esfera de radio *r<sub>3</sub>*;

b) del campo eléctrico y el potencial generado por esta distribución en todo punto del espacio;

c) justifique si para esta distribución de cargas puede considerar nulo el potencial de infinito;

d) justifique si para esta distribución de cargas puede considerar nulo el potencial en el origen.

![Figura del ejercicio 31](img/ej-31.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Distribución de cargas.** $q$ en la superficie $r_1$; $-q$ inducida en $r_2$; en $r_3$ una carga $Q$ que fija la pila.

**Paso 2 — Campos por Gauss.**

- $r < r_1$ (conductor): $E = 0$.
- $r_1 < r < r_2$: $\vec E = \dfrac{q}{4\pi\varepsilon_0r^2}\hat e_r$.
- $r_2 < r < r_3$ (conductor): $E = 0$.
- $r > r_3$: encierra $q - q + Q = Q$, así que $\vec E = \dfrac{Q}{4\pi\varepsilon_0r^2}\hat e_r$.

**Paso 3 — Potencial.** La cáscara está a potencial $V_1$. Se integra hacia afuera y hacia adentro desde ella:

- $r > r_3$: $V(r) = V_1 + \dfrac{Q}{4\pi\varepsilon_0}\left(\dfrac1r - \dfrac{1}{r_3}\right)$.
- $r_2 < r < r_3$: $V = V_1$.
- $r_1 < r < r_2$: $V(r) = V_1 + \dfrac{q}{4\pi\varepsilon_0}\left(\dfrac1r - \dfrac{1}{r_2}\right)$.
- $r < r_1$: $V = V_1 + \dfrac{q}{4\pi\varepsilon_0}\left(\dfrac{1}{r_1} - \dfrac{1}{r_2}\right)$.

**Paso 4 — Carga Q (ítem a).** La pila está referida a tierra, que se toma como $V(\infty) = 0$. Pidiendo $V(r \to \infty) = 0$ en la región exterior:

$$V_1 - \frac{Q}{4\pi\varepsilon_0r_3} = 0 \quad\Rightarrow\quad Q = 4\pi\varepsilon_0V_1r_3$$

**Paso 5 — Ítems c y d.** El cero se puede poner en cualquier lugar donde no haya cargas. La distribución es finita (no hay cargas en el infinito) y en el origen tampoco hay cargas: ambas elecciones son posibles.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Una esfera conductora de radio $r_1$ con carga $q$, dentro de una cáscara conductora (radios $r_2$ y $r_3$) conectada a una pila que la mantiene a potencial $V_1$.
- **a)** La carga en la superficie externa. **b)** El campo y el potencial en todo el espacio. **c)** y **d)** Si se puede tomar el cero del potencial en el infinito o en el origen.

**La idea, desde cero.** En un conductor el campo interior es cero y todo el metal tiene el mismo potencial. Con la **ley de Gauss** ($E\cdot4\pi r^2 = \frac{Q_{enc}}{\varepsilon_0}$) se ve dónde se acomodan las cargas. La pila fija el potencial de la cáscara, no su carga: la carga que tenga es la necesaria para ese potencial. El potencial se obtiene integrando el campo, $V(b) - V(a) = -\int_a^bE\ dr$.

**Resolución explicada.**

**Paso 1 — Cargas.** $q$ en la superficie de la esfera. En $r_2$, $-q$ (para que el campo en el metal de la cáscara sea cero). En $r_3$, una carga $Q$ desconocida.

**Paso 2 — Campos.** Cero en los metales. Entre $r_1$ y $r_2$, $\frac{kq}{r^2}$. Afuera de $r_3$ se encierra $q - q + Q = Q$: $\frac{kQ}{r^2}$.

**Paso 3 — Potenciales.** Se parte de la cáscara, que vale $V_1$, y se integra hacia afuera y hacia adentro. Afuera: $V_1 + kQ\left(\frac1r - \frac{1}{r_3}\right)$. Entre esferas: $V_1 + kq\left(\frac1r - \frac{1}{r_2}\right)$. En la esfera interior, el valor de su superficie.

**Paso 4 — Carga $Q$ (ítem a).** La pila mide desde tierra, que es el cero en el infinito. Pidiendo $V\to0$ lejos: $V_1 - \frac{kQ}{r_3} = 0$, entonces $Q = 4\pi\varepsilon_0V_1r_3$.

**Paso 5 — Ítems c y d.** El cero se puede poner en cualquier punto donde no haya carga. Ni en el infinito ni en el origen hay carga: las dos elecciones son válidas.

</details>

</details>

**Respuesta:**

- a) $Q = 4\pi\varepsilon_0V_1r_3$
- b)

| Región | $\vec E$ | $V(r)$ |
|---|---|---|
| $r < r_1$ | $0$ | $V_1 + \dfrac{q}{4\pi\varepsilon_0}\left(\dfrac{1}{r_1} - \dfrac{1}{r_2}\right)$ |
| $r_1 < r < r_2$ | $\dfrac{q}{4\pi\varepsilon_0r^2}\hat e_r$ | $V_1 + \dfrac{q}{4\pi\varepsilon_0}\left(\dfrac1r - \dfrac{1}{r_2}\right)$ |
| $r_2 < r < r_3$ | $0$ | $V_1$ |
| $r > r_3$ | $\dfrac{Q}{4\pi\varepsilon_0r^2}\hat e_r$ | $V_1 + \dfrac{Q}{4\pi\varepsilon_0}\left(\dfrac1r - \dfrac{1}{r_3}\right)$ |

- c) Sí, porque en el infinito no hay cargas de esta distribución.
- d) Sí, porque esta distribución no tiene cargas en el origen.

</details>

---

### Ejercicio 32

Considere un alambre recto de longitud infinita, en vacío, cargado con densidad uniforme de carga λ>0.

a) halle la expresión del campo eléctrico generado por esta distribución;

b) halle la expresión del potencial electrostático para esta distribución de cargas;

c) justifique si en este caso puede considerar nulo el potencial de infinito;

d) justifique si para esta distribución de cargas puede considerar nulo el potencial sobre el alambre;

e) suponga que se cambia la densidad uniforme de carga por otra variable, digamos, la mitad superior de valor λ<sub>1</sub> y la mitad inferior de valor λ<sub>2</sub>. Discuta y justifique cuáles son las simetrías que se conservan.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Simetría.** El alambre es igual si se lo traslada a lo largo de su eje o si se lo rota alrededor de él. Entonces $\vec E = E(R)\ \hat e_R$, radial y dependiente solo de la distancia $R$.

**Paso 2 — Gauss (ítem a).** Cilindro coaxial de radio $R$ y altura $h$; solo la cara lateral tiene flujo:

$$E\cdot2\pi Rh = \frac{\lambda h}{\varepsilon_0} \quad\Rightarrow\quad \vec E = \frac{\lambda}{2\pi\varepsilon_0R}\ \hat e_R$$

**Paso 3 — Potencial (ítem b).** Integrando desde un radio de referencia $R_0$:

$$V(R) - V(R_0) = -\int_{R_0}^{R}\frac{\lambda}{2\pi\varepsilon_0R'}\ dR' \quad\Rightarrow\quad V(R) = V(R_0) - \frac{\lambda}{2\pi\varepsilon_0}\ln\left(\frac{R}{R_0}\right)$$

**Paso 4 — Ítems c y d.** Si $R_0 \to \infty$ o $R_0 \to 0$, el logaritmo diverge. No se puede poner el cero en el infinito (hay carga allí, porque el alambre es infinito) ni sobre el alambre (hay carga). Hay que elegir $0 < R_0 < \infty$.

**Paso 5 — Ítem e.** Si las mitades tienen densidades distintas, ya no es igual trasladar el alambre a lo largo del eje: se pierde la simetría de **traslación**. Sigue valiendo la de **rotación** alrededor del eje. El campo deja de ser cilíndricamente simétrico (puede tener componente a lo largo del eje y depender de la altura).

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Un alambre recto infinito con carga uniforme $\lambda > 0$.
- **a)** Su campo. **b)** Su potencial. **c)** y **d)** Si se puede tomar el cero en el infinito o sobre el alambre. **e)** Qué simetrías quedan si cada mitad tiene distinta densidad.

**La idea, desde cero.** La **ley de Gauss** dice que el flujo por una superficie cerrada es $\frac{Q_{enc}}{\varepsilon_0}$. Sirve para despejar $E$ cuando la simetría indica su dirección y que es constante sobre la superficie. Para un alambre infinito, la superficie que sirve es un cilindro alrededor de él. El potencial sale de integrar el campo; el cero no se puede poner en un lugar donde la integral diverge.

**Resolución explicada.**

**Paso 1 — Simetría.** El alambre se ve igual si se lo corre a lo largo o se lo gira: el campo es radial y depende solo de la distancia $R$.

**Paso 2 — Gauss (ítem a).** Cilindro de radio $R$ y altura $h$. Por las tapas no pasa flujo (el campo es paralelo a ellas). Por la cara lateral, de área $2\pi Rh$: $E\cdot2\pi Rh = \frac{\lambda h}{\varepsilon_0}$, de donde $E = \frac{\lambda}{2\pi\varepsilon_0R}$.

**Paso 3 — Potencial (ítem b).** $V(R) - V(R_0) = -\int_{R_0}^{R}\frac{\lambda}{2\pi\varepsilon_0R'}dR' = -\frac{\lambda}{2\pi\varepsilon_0}\ln\frac{R}{R_0}$.

**Paso 4 — Ítems c y d.** Con $R_0\to\infty$ o $R_0\to0$ el logaritmo se va a infinito. El alambre tiene carga hasta el infinito y sobre sí mismo: el cero tiene que ir a una distancia finita y no nula.

**Paso 5 — Ítem e.** Con mitades distintas, correr el alambre a lo largo ya no lo deja igual: se pierde la traslación. Girarlo sí: queda la rotación alrededor del eje.

</details>

</details>

**Respuesta:**

- a) $\vec E(R) = \dfrac{\lambda}{2\pi\varepsilon_0R}\hat e_R$
- b) $V(R) = V(R_0) - \dfrac{\lambda}{2\pi\varepsilon_0}\ln\left(\dfrac{R}{R_0}\right)$, con $0 < R_0 < \infty$
- c) No, porque esta distribución tiene carga en el infinito.
- d) No, porque sobre el alambre hay cargas.
- e) Solo se conserva la simetría de rotación; se pierde la de traslación y el campo y el potencial dejan de ser cilíndricamente simétricos.

</details>

---

### Ejercicio 33

El anillo de la figura, de radio *R*, tiene densidad de carga lineal λ=λ<sub>0</sub> cos ϕ (λ<sub>0</sub>>0). En el centro del anillo se aloja una carga puntual de valor *q* (*q*>0). Halle la expresión:

a) de la fuerza que la carga *q* ejerce sobre el sector del anillo comprendido entre ϕ=π/6 y ϕ=π/2;

b) el trabajo que realiza el campo para transportar a velocidad constante una carga *q* idéntica a la del centro del anillo desde *z* = *z<sub>1</sub>* > 0 hasta *z* = *z<sub>2</sub>*>*z<sub>1</sub>* en presencia del anillo y de la carga del centro. Indique el signo de este trabajo.

![Figura del ejercicio 33](img/ej-33.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Fuerza sobre un elemento del anillo (ítem a).** El elemento en $\phi$ tiene carga $\delta q = \lambda_0\cos\phi\ R\ d\phi$. La carga $q$ está en el centro, a distancia $R$, y lo empuja radialmente hacia afuera, en la dirección $(\cos\phi; \sin\phi)$:

$$d\vec F = \frac{kq\ \lambda_0\cos\phi\ R\ d\phi}{R^2}(\cos\phi;\ \sin\phi)$$

**Paso 2 — Integrar de $\pi/6$ a $\pi/2$.**

$$F_x = \frac{kq\lambda_0}{R}\int_{\pi/6}^{\pi/2}\cos^2\phi\ d\phi = \frac{kq\lambda_0}{R}\left[\frac\phi2 + \frac{\sin2\phi}{4}\right]_{\pi/6}^{\pi/2} = \frac{kq\lambda_0}{R}\left(\frac\pi6 - \frac{\sqrt3}{8}\right) = 0{,}307\ \frac{kq\lambda_0}{R}$$

$$F_y = \frac{kq\lambda_0}{R}\int_{\pi/6}^{\pi/2}\cos\phi\sin\phi\ d\phi = \frac{kq\lambda_0}{R}\left[\frac{\sin^2\phi}{2}\right]_{\pi/6}^{\pi/2} = \frac{kq\lambda_0}{R}\cdot\frac38 = 0{,}375\ \frac{kq\lambda_0}{R}$$

> La guía da $(kq\lambda_0/R)(-0{,}5\ \hat e_x; -0{,}867\ \hat e_y)$. Esos números ($\int\cos\phi = 0{,}5$, $\int\sin\phi = 0{,}866$) corresponden a una densidad **uniforme** $\lambda_0$ y a la fuerza **sobre q**. Con $\lambda = \lambda_0\cos\phi$ sale el resultado de arriba (la fuerza sobre $q$ es la opuesta).

**Paso 3 — Potencial del anillo en el eje (ítem b).** Todos los puntos del anillo están a la misma distancia $\sqrt{R^2 + z^2}$ del punto, así que el potencial es proporcional a la carga total del anillo:

$$Q_{anillo} = \int_0^{2\pi}\lambda_0\cos\phi\ R\ d\phi = 0 \quad\Rightarrow\quad V_{anillo}(z) = 0$$

El anillo no aporta trabajo; solo cuenta la carga del centro.

**Paso 4 — Trabajo del campo.**

$$W = -q\ [V(z_2) - V(z_1)] = -kq^2\left[\frac{1}{z_2} - \frac{1}{z_1}\right]$$

Como $z_2 > z_1$, el corchete es negativo y $W > 0$: la repulsión empuja a la carga hacia afuera.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Un anillo de radio $R$ con $\lambda = \lambda_0\cos\phi$ y una carga $q > 0$ en su centro.
- **a)** La fuerza que hace $q$ sobre el tramo del anillo entre $30°$ y $90°$. **b)** El trabajo del campo al llevar otra carga $q$ por el eje, de $z_1$ a $z_2$, y su signo.

**La idea, desde cero.** La fuerza sobre un trozo de carga repartida es la suma de las fuerzas de **Coulomb** sobre sus pedacitos, $d\vec F = \frac{kq\ dq}{R^2}\hat r$. Todos están a distancia $R$ del centro; cambia la dirección. Para el trabajo se usa el potencial: el de un anillo en su eje es $\frac{kQ_{anillo}}{\sqrt{R^2 + z^2}}$, porque todos los pedacitos están a la misma distancia del punto.

**Resolución explicada.**

**Paso 1 — Fuerza sobre un pedacito.** $dq = \lambda_0\cos\phi\ R\ d\phi$ (positiva en este tramo). $q$ la repele hacia afuera, en la dirección $(\cos\phi;\ \mathrm{sen}\ \phi)$.

**Paso 2 — Sumar (ítem a).** Componente $x$: $\frac{kq\lambda_0}{R}\int\cos^2\phi\ d\phi = \frac{kq\lambda_0}{R}\left(\frac\pi6 - \frac{\sqrt3}{8}\right)$. Componente $y$: $\frac{kq\lambda_0}{R}\int\cos\phi\ \mathrm{sen}\ \phi\ d\phi = \frac{kq\lambda_0}{R}\cdot\frac38$.

**Paso 3 — Carga del anillo.** $\int_0^{2\pi}\lambda_0\cos\phi\ R\ d\phi = 0$: el anillo tiene tanta carga positiva como negativa.

**Paso 4 — Potencial en el eje.** Como todos los pedacitos están a la misma distancia, el potencial del anillo es proporcional a su carga total: cero. Solo cuenta la carga del centro, $V = \frac{kq}{z}$.

**Paso 5 — Trabajo (ítem b).** $W = -q(V_2 - V_1) = -kq^2\left(\frac{1}{z_2} - \frac{1}{z_1}\right) > 0$: la carga central repele a la otra y la ayuda a alejarse.

</details>

</details>

**Respuesta:**

- a) $\vec F_{sobre\ sector} = \dfrac{kq\lambda_0}{R}\left(\dfrac\pi6 - \dfrac{\sqrt3}{8};\ \dfrac38\right) = \dfrac{kq\lambda_0}{R}(0{,}307\ \hat e_x + 0{,}375\ \hat e_y)$. (La guía da $\dfrac{kq\lambda_0}{R}(-0{,}5\ \hat e_x; -0{,}867\ \hat e_y)$; ver la nota del paso a paso.)
- b) $W = -kq^2\left[\dfrac{1}{z_2} - \dfrac{1}{z_1}\right] > 0$ (el CE del anillo es perpendicular al eje Z y su potencial en el eje es nulo).

</details>

---

### Ejercicio 34

Dos placas metálicas de longitud *d*, separadas una distancia *b*, se hallan a potencial *V*. Entre estas placas se inyecta con velocidad *v<sub>0</sub>* un haz de partículas α (núcleos de Helio, ${}^4_2He$) que consisten en dos protones y dos neutrones (en total 4 nucleones, de manera tal que la masa de esta partícula es *m<sub>α</sub>* = 4 *m<sub>p</sub>* = 6,68×10<sup>−27</sup> kg y su carga vale *q<sub>α</sub>* =2 *q<sub>p</sub>* = 3,2×10<sup>−19</sup> C, donde *m<sub>p</sub>* y *q<sub>p</sub>* representan la masa y la carga eléctrica del protón, respectivamente). Escriba la ecuación de la trayectoria, *y=f(x),* del haz de partículas cuando se mueve entre las placas.

![Figura del ejercicio 34](img/ej-34.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Campo entre las placas.** Es un capacitor plano: campo uniforme vertical de módulo $E = V/b$. Con la placa superior a mayor potencial, apunta hacia $-y$.

**Paso 2 — Aceleración.** La partícula α es positiva:

$$a_y = -\frac{q_\alpha E}{m_\alpha} = -\frac{q_\alpha V}{m_\alpha b} \qquad a_x = 0$$

(Se desprecia el peso frente a la fuerza eléctrica.)

**Paso 3 — Ecuaciones horarias.** Es como un tiro horizontal:

$$x = v_0 t \qquad y = \frac12 a_y t^2$$

**Paso 4 — Eliminar $t$.** De la primera, $t = x/v_0$:

$$y = -\frac{q_\alpha V}{2m_\alpha b\ v_0^2}\ x^2 \qquad (x < d)$$

Es una **parábola**, igual que un tiro horizontal en un campo gravitatorio.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Dos placas de largo $d$, separadas $b$, con diferencia de potencial $V$. Entra entre ellas un haz de partículas alfa (carga $2q_p$, masa $4m_p$) con velocidad horizontal $v_0$.
- **Qué piden:** la trayectoria $y(x)$ entre las placas.

**La idea, desde cero.** Entre dos placas paralelas cargadas el campo es uniforme, perpendicular a ellas, y vale $E = \frac{V}{b}$: como $\Delta V = -\int\vec E\cdot d\vec l$ y $E$ es constante, $V = Eb$. La fuerza $qE$ es constante, igual que el peso en un tiro horizontal: la partícula sigue una parábola.

**Resolución explicada.**

**Paso 1 — Fuerza.** Con la placa de arriba a mayor potencial, el campo apunta hacia abajo y empuja a la partícula (positiva) hacia abajo: $a_y = -\frac{q_\alpha V}{m_\alpha b}$. El peso es despreciable.

**Paso 2 — Movimiento.** En $x$ no hay fuerza: $x = v_0t$. En $y$, aceleración constante desde $v_y = 0$: $y = \frac12a_yt^2$.

**Paso 3 — Trayectoria.** Reemplazando $t = \frac{x}{v_0}$: $y = -\frac{q_\alpha V}{2m_\alpha bv_0^2}x^2$, mientras esté entre las placas ($x < d$).

</details>

</details>

**Respuesta:** $y = -\dfrac{q_\alpha V}{2m_\alpha b\ v_0^2}\ x^2$, para $x < d$

</details>

---

### Ejercicio 35

Del siguiente conjunto de afirmaciones sólo dos son verdaderas. Indique cuáles son

- El potencial de una configuración de cargas es nulo si la carga total de la configuración es nula.
- El campo electrostático es tangente a la superficie de un conductor.
- El flujo de campo eléctrico se duplica si se duplica el área de la superficie que encierra las cargas.
- El CE en la superficie de un conductor en equilibrio electrostático es perpendicular a esa superficie.
- El potencial electrostático crece en el sentido del CE.
- El potencial de infinito siempre puede tomarse igual a cero cualquiera sea la configuración de cargas.
- Flujo de campo nulo implica campo eléctrico nulo.
- El potencial de una configuración de cargas crece en sentido opuesto al CE.
- Si la carga total de una configuración es cero, el CE que genera es nulo.
- El teorema de Gauss es válido sólo si la configuración de cargas posee muy alta simetría.
- El potencial de una configuración de cargas crece en sentido perpendicular al CE.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

- "Potencial nulo si la carga total es nula": **falso**. Por ejemplo, cerca de la $+q$ de un dipolo $V > 0$.
- "Campo tangente a la superficie de un conductor": **falso**. Es perpendicular.
- "El flujo se duplica si se duplica el área": **falso**. Depende solo de $Q_{enc}$.
- "CE perpendicular a la superficie de un conductor en equilibrio": **verdadero**. Si tuviera componente tangencial, las cargas se moverían.
- "El potencial crece en el sentido del CE": **falso**. Disminuye ($\vec E = -\nabla V$).
- "El potencial de infinito siempre puede tomarse igual a cero": **falso**. No para distribuciones infinitas (hilo, plano).
- "Flujo nulo implica campo nulo": **falso**. Por ejemplo, una superficie sin carga dentro de un campo uniforme.
- "El potencial crece en sentido opuesto al CE": **verdadero**.
- "Carga total cero implica CE nulo": **falso** (dipolo).
- "Gauss vale solo con alta simetría": **falso**. Vale siempre; la simetría solo hace falta para despejar $E$.
- "El potencial crece perpendicular al CE": **falso**. Perpendicular al campo, $V$ es constante.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Una lista de afirmaciones sobre campo, potencial, flujo y conductores. Solo dos son verdaderas.
- **Qué piden:** cuáles.

**La idea, desde cero.** Las ideas que se ponen a prueba:

- **Campo y potencial**: $\vec E = -\nabla V$. El campo apunta hacia donde el potencial baja; perpendicular al campo, $V$ no cambia.
- **Gauss**: el flujo por una superficie cerrada es $\frac{Q_{enc}}{\varepsilon_0}$ siempre. La simetría solo hace falta para despejar $E$. Flujo nulo dice que entra tanto como sale, no que el campo sea cero.
- **Conductores en equilibrio**: si el campo tuviera componente a lo largo de la superficie, movería las cargas libres; por eso es perpendicular.
- **Carga total cero** no implica campo ni potencial cero (un dipolo tiene campo).
- **Cero en el infinito**: no sirve para distribuciones infinitas.

**Resolución explicada.**

**Paso 1 — Verdaderas.** "El CE en la superficie de un conductor en equilibrio es perpendicular a ella", por el argumento de las cargas libres. "El potencial crece en sentido opuesto al CE", por $\vec E = -\nabla V$.

**Paso 2 — Las demás.** Cada una contradice alguna de las ideas de arriba: el campo de un conductor no es tangente, el flujo no depende del área, el potencial no crece con el campo ni perpendicular a él, Gauss vale siempre, y un dipolo tiene carga total cero pero campo no nulo.

</details>

</details>

**Respuesta:**

- El CE en la superficie de un conductor en equilibrio electrostático es perpendicular a esa superficie.
- El potencial de una configuración de cargas crece en sentido opuesto al CE.

</details>

---

### Ejercicio 36

Del siguiente conjunto de afirmaciones sólo dos son verdaderas. Indique cuáles son

- El potencial de una configuración de cargas es una función siempre decreciente con la distancia.
- El campo eléctrico es un vector siempre paralelo (igual dirección y sentido) a la fuerza eléctrica.
- En un campo eléctrico no nulo una carga en reposo puede mantenerse en reposo.
- El valor del potencial electrostático en un punto queda definido siempre de manera absoluta.
- El potencial de infinito de una configuración finita de cargas debe ser nulo.
- Una carga cualquiera puede permanecer en reposo entre dos cargas q<sub>1</sub> y q<sub>2</sub> sólo si sg(q<sub>1</sub>)=− sg(q<sub>2</sub>)
- Dadas dos cargas iguales no existe ningún punto en el que se anule su CE.
- Dadas dos cargas iguales existe un punto no infinito en el que se anula su potencial electrostático.
- El teorema de Gauss es válido sólo para superficies con simetría definida.
- El potencial electrostático es una medida del trabajo de la fuerza eléctrica por unidad de carga.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

- "Potencial siempre decreciente con la distancia": **falso**. Para cargas negativas crece (de $-\infty$ hacia 0).
- "$\vec E$ siempre con el mismo sentido que $\vec F$": **falso**. Para $q < 0$ son opuestos.
- "En un campo no nulo una carga en reposo puede mantenerse en reposo": **falso** (sin otras fuerzas). $\vec F = q\vec E \ne 0$ la acelera.
- "Potencial definido de manera absoluta": **falso**. Depende de la elección del cero.
- "El potencial de infinito debe ser nulo": **falso**. *Puede* tomarse nulo, pero no está obligado.
- "Una carga puede quedar en reposo entre $q_1$ y $q_2$ solo si sg($q_1$) = −sg($q_2$)": la guía la marca como **verdadera**, pero **así escrita es falsa**. Entre dos cargas de signo **opuesto** los campos se suman y nunca se anulan; entre dos cargas del **mismo** signo sí hay un punto con $E = 0$. Seguramente se quiso escribir sg($q_1$) = sg($q_2$) (el signo menos sería un error de tipeo).
- "Dadas dos cargas iguales no existe punto con CE nulo": **falso**. En el punto medio $E = 0$.
- "Dadas dos cargas iguales existe un punto no infinito con $V = 0$": **falso**. Ambos términos tienen el mismo signo.
- "Gauss vale solo con simetría definida": **falso**.
- "El potencial es una medida del trabajo por unidad de carga": **verdadero**. $\Delta V = -W_{campo}/q$.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Otra lista de afirmaciones, de las que la guía marca dos como verdaderas.
- **Qué piden:** cuáles.

**La idea, desde cero.** Las ideas que se ponen a prueba:

- **Potencial**: está definido salvo una constante (hay que elegir dónde vale cero). Mide el trabajo por unidad de carga: $\Delta V = -\frac{W_{campo}}{q}$.
- **Fuerza y campo**: $\vec F = q\vec E$. Si $q < 0$, tienen sentidos opuestos.
- **Equilibrio entre dos cargas**: una tercera carga queda quieta donde el campo es cero. Entre cargas del mismo signo los campos se oponen y hay un punto con $E = 0$. Entre cargas opuestas se suman y no lo hay.
- **Dos cargas iguales**: en el medio el campo se anula, pero el potencial (suma de dos términos del mismo signo) nunca.

**Resolución explicada.**

**Paso 1 — "El potencial mide el trabajo por unidad de carga".** Verdadera: es su definición.

**Paso 2 — "Una carga puede quedar en reposo entre $q_1$ y $q_2$ solo si tienen signos opuestos".** La guía la da como verdadera. Por la idea de arriba es al revés: el punto de equilibrio entre las dos existe cuando tienen el **mismo** signo. Seguramente es un error de tipeo en el signo.

**Paso 3 — Las demás.** Cada una contradice alguna idea de arriba: el potencial de una carga negativa crece con la distancia, una carga en un campo no nulo se acelera, el cero del potencial se elige, y Gauss vale para cualquier superficie cerrada.

</details>

</details>

**Respuesta (según la guía):**

- Una carga cualquiera puede permanecer en reposo entre dos cargas $q_1$ y $q_2$ solo si sg($q_1$) = −sg($q_2$). (Ojo: como está escrita es falsa; es verdadera con sg($q_1$) = sg($q_2$).)
- El potencial electrostático es una medida del trabajo de la fuerza eléctrica por unidad de carga.

</details>

---

[← Parte 2](practica-2.md) (ejercicios 13 a 25) · [Parte 1](practica.md) (ejercicios 1 a 12, con la introducción y el índice de ejercicios).
