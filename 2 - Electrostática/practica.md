# Tema 2 — Electrostática: ejercicios resueltos

Ejercicios de la [Guía de ejercicios de Electrostática](Aula%20Virtual/Gu%C3%ADa%20de%20ejercicios%20-%20Electrost%C3%A1tica.pdf). Los enunciados están copiados textualmente de la guía.

Cada ejercicio tiene un botón **Solución** con la respuesta. Adentro hay dos niveles de explicación, uno dentro del otro:

- **Solución paso a paso**: la resolución corta, con las fórmulas y las cuentas. Sirve para repasar o para controlar lo que hiciste.
- **Solución paso a paso desde 0** (dentro del anterior): para alguien que no sabe nada del tema. Arranca con **Qué piden, en palabras** (el enunciado traducido) y **La idea, desde cero** (la teoría necesaria, explicada sobre ese ejercicio), y después resuelve explicando cada paso y deduciendo cada fórmula desde su integral o su ley.

Los ejercicios 13 a 25 están en la [parte 2](practica-2.md) y los 26 a 36 en la [parte 3](practica-3.md): en una sola página GitHub no llega a mostrar todas las fórmulas.

Teoría: [resumen del tema](teoria.md). Constantes: $k_0 = \dfrac{1}{4\pi\varepsilon_0} = 9\times10^9\ \text{N m}^2/\text{C}^2$, $\varepsilon_0 = 8{,}85\times10^{-12}\ \text{C}^2/(\text{N m}^2)$.

| Bloque | Ejercicios |
|---|---|
| Coulomb y cargas puntuales | [1](#ejercicio-1) · [2](#ejercicio-2) · [3](#ejercicio-3) · [4](#ejercicio-4) · [5](#ejercicio-5) |
| Distribuciones continuas | [6](#ejercicio-6) · [7](#ejercicio-7) · [8](#ejercicio-8) · [9](#ejercicio-9) · [10](#ejercicio-10) · [11](#ejercicio-11) · [12](#ejercicio-12) · [13](practica-2.md#ejercicio-13) |
| Planos infinitos | [14](practica-2.md#ejercicio-14) · [15](practica-2.md#ejercicio-15) · [16](practica-2.md#ejercicio-16) · [17](practica-2.md#ejercicio-17) · [18](practica-2.md#ejercicio-18) |
| Flujo y Gauss | [19](practica-2.md#ejercicio-19) · [20](practica-2.md#ejercicio-20) |
| Potencial y trabajo | [21](practica-2.md#ejercicio-21) · [22](practica-2.md#ejercicio-22) · [23](practica-2.md#ejercicio-23) · [24](practica-2.md#ejercicio-24) · [25](practica-2.md#ejercicio-25) · [26](practica-3.md#ejercicio-26) · [27](practica-3.md#ejercicio-27) · [28](practica-3.md#ejercicio-28) · [29](practica-3.md#ejercicio-29) · [30](practica-3.md#ejercicio-30) · [31](practica-3.md#ejercicio-31) · [32](practica-3.md#ejercicio-32) · [33](practica-3.md#ejercicio-33) · [34](practica-3.md#ejercicio-34) |
| Conceptuales | [35](practica-3.md#ejercicio-35) · [36](practica-3.md#ejercicio-36) |

---

### Ejercicio 1

Las tres cargas de la figura están sobre una línea recta, *q<sub>1</sub>* > 0, *q<sub>2</sub>* < 0 y *q<sub>3</sub>* > 0.

a) si las cargas están equiespaciadas, halle el valor de *q<sub>3</sub>*, en términos de *q<sub>2</sub>*, para que la fuerza sobre *q<sub>1</sub>* sea nula;

b) si |*q<sub>1</sub>*| = |3*q<sub>2</sub>*| calcule la posición en la que *q<sub>3</sub>* se halla en equilibrio;

c) justifique si el resultado anterior depende del signo de *q<sub>3</sub>*.

![Figura del ejercicio 1](img/ej-01.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Sistema de referencia.** Eje X sobre la recta, con $q_1$ en $x = 0$, $q_2$ en $x = d$ y (en el ítem a) $q_3$ en $x = 2d$.

**Paso 1 — Fuerzas sobre $q_1$ (ítem a).**

- $q_2 < 0$ **atrae** a $q_1$, hacia $+x$: $F_{12} = \dfrac{k|q_1||q_2|}{d^2}$.
- $q_3 > 0$ **repele** a $q_1$, hacia $-x$: $F_{13} = \dfrac{k\ q_1\ q_3}{(2d)^2}$.

**Paso 2 — Condición de fuerza nula.** Los módulos tienen que ser iguales:

$$\frac{k\ q_1\ |q_2|}{d^2} = \frac{k\ q_1\ q_3}{4d^2} \quad\Rightarrow\quad q_3 = 4\ |q_2|$$

**Paso 3 — Equilibrio de $q_3$ (ítem b).** $q_3$ está en equilibrio donde el **campo** de $q_1$ y $q_2$ se anula. Hay que ver en qué zona puede pasar eso:

- **Entre** $q_1$ y $q_2$: el campo de $q_1$ (positiva) apunta a $+x$, alejándose de ella, y el de $q_2$ (negativa) también apunta a $+x$, hacia ella. Se **suman**, así que no puede anularse.
- **A la izquierda** de $q_1$: $q_1$ está más cerca y es mayor ($3|q_2|$), así que su campo siempre gana. No se anula.
- **A la derecha** de $q_2$ ($x > d$): los campos son opuestos y $q_2$ (la menor) está más cerca, así que pueden compensarse.

**Paso 4 — Planteo en $x > d$.**

$$\frac{k\ |q_1|}{x^2} = \frac{k\ |q_2|}{(x - d)^2} \quad\Rightarrow\quad \frac{3}{x^2} = \frac{1}{(x - d)^2} \quad\Rightarrow\quad \sqrt3\ (x - d) = x$$

$$x = \frac{\sqrt3}{\sqrt3 - 1}\ d$$

**Paso 5 — Cálculo.**

$$x = \frac{1{,}732}{0{,}732}\ d = 2{,}366\ d$$

> La guía también da $x = 0{,}635\ d$. Esa es la otra raíz de $3(x - d)^2 = x^2$, pero cae **entre** las cargas, donde los campos se suman: no es una posición de equilibrio.

**Paso 6 — Ítem c.** La condición del paso 4 es $\vec E = 0$, que **no depende de $q_3$**: si el campo es nulo, la fuerza $q_3\vec E$ es nula para cualquier signo de $q_3$.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Tres cargas sobre una recta: $q_1 > 0$, $q_2 < 0$ y $q_3 > 0$.
- **a)** Con las cargas equiespaciadas, cuánto tiene que valer $q_3$ para que la fuerza sobre $q_1$ sea cero. **b)** Si $\lvert q_1\rvert = 3\lvert q_2\rvert$, dónde queda $q_3$ en equilibrio. **c)** Si eso depende del signo de $q_3$.

**La idea, desde cero.** Dos cargas se ejercen fuerza a lo largo de la recta que las une (**ley de Coulomb**): $F = \frac{k\lvert q_1q_2\rvert}{r^2}$, repulsiva si tienen el mismo signo y atractiva si son opuestas. La fuerza total sobre una carga es la suma vectorial de las de cada una de las otras. El **campo eléctrico** en un punto es la fuerza por unidad de carga que sentiría una carga puesta ahí, $\vec E = \vec F/q$: si el campo es cero, la fuerza es cero para cualquier carga.

**Resolución explicada.**

**Paso 1 — Fuerzas sobre $q_1$ (ítem a).** Con $q_1$ en 0, $q_2$ en $d$ y $q_3$ en $2d$: $q_2$ (negativa) atrae a $q_1$ hacia la derecha; $q_3$ (positiva) la repele hacia la izquierda. Para que se anulen, los módulos tienen que ser iguales:

$$\frac{kq_1\lvert q_2\rvert}{d^2} = \frac{kq_1q_3}{(2d)^2} \quad\Rightarrow\quad q_3 = 4\lvert q_2\rvert$$

$q_3$ está al doble de distancia, y la fuerza cae con el cuadrado: necesita cuatro veces más carga.

**Paso 2 — Dónde puede anularse el campo (ítem b).** El campo de una carga positiva apunta alejándose de ella; el de una negativa, hacia ella.

- Entre $q_1$ y $q_2$, los dos apuntan hacia $q_2$: se suman.
- A la izquierda de $q_1$, la más grande y la más cercana es $q_1$: gana siempre.
- A la derecha de $q_2$ apuntan para lados opuestos, y la más chica ($q_2$) está más cerca: ahí pueden compensarse.

**Paso 3 — Igualar** en $x > d$:

$$\frac{3\lvert q_2\rvert}{x^2} = \frac{\lvert q_2\rvert}{(x - d)^2} \quad\Rightarrow\quad \sqrt3(x - d) = x \quad\Rightarrow\quad x = \frac{\sqrt3}{\sqrt3 - 1}d = 2{,}366\ d$$

**Paso 4 — Ítem c.** Lo que se anuló es el campo, que no depende de $q_3$. Con campo nulo, la fuerza $q_3\vec E$ es nula para cualquier signo.

</details>

</details>

**Respuesta:**

- a) $q_3 = 4\ |q_2|$
- b) $x = 2{,}366\ d$ medido desde $q_1$ hacia la derecha. (La guía agrega $x = 0{,}635\ d$, que es una raíz espuria; ver paso a paso.)
- c) El signo de $q_3$ es irrelevante.

</details>

---

### Ejercicio 2

Los cuerpos puntuales de la figura se hallan suspendidos del mismo punto por hilos de igual longitud ℓ. Ambos cuerpos tienen masa *m* y carga *q*, y puede considerarse nula la masa de los hilos. Si en equilibrio el ángulo entre los hilos es *2θ,* determine la carga *q* de cada uno de los cuerpos en términos de los parámetros propios del problema (*m*, *θ*, *g*, ℓ).

![Figura del ejercicio 2](img/ej-02.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Fuerzas sobre una de las esferas.** Peso $mg$ (hacia abajo), tensión $T$ (a lo largo del hilo) y fuerza eléctrica $F_e$ (horizontal, repulsiva).

**Paso 2 — Equilibrio.** El hilo forma un ángulo $\theta$ con la vertical:

$$\text{horizontal: } T\sin\theta = F_e \qquad \text{vertical: } T\cos\theta = mg$$

Dividiendo: $F_e = mg\tan\theta$.

**Paso 3 — Distancia entre las cargas.** Cada una se aparta $\ell\sin\theta$ de la vertical, así que $d = 2\ell\sin\theta$.

**Paso 4 — Coulomb y despeje.**

$$\frac{k_0\ q^2}{(2\ell\sin\theta)^2} = mg\tan\theta \quad\Rightarrow\quad q = 2\ell\sin\theta\ \sqrt{\frac{mg\tan\theta}{k_0}}$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Dos esferitas iguales (masa $m$, carga $q$) cuelgan del mismo punto con hilos de largo $\ell$. Se repelen y quedan con un ángulo $2\theta$ entre los hilos.
- **Qué piden:** la carga $q$ en función de $m$, $\theta$, $g$ y $\ell$.

**La idea, desde cero.** Cada esfera está quieta, así que la suma de las fuerzas sobre ella es cero. Actúan tres: el peso (abajo), la tensión del hilo (a lo largo del hilo) y la repulsión eléctrica (horizontal, por la **ley de Coulomb**, $F = \frac{kq^2}{d^2}$). Se descompone la tensión en horizontal y vertical.

**Resolución explicada.**

**Paso 1 — Equilibrio.** El hilo forma $\theta$ con la vertical. Vertical: $T\cos\theta = mg$. Horizontal: $T\ \mathrm{sen}\ \theta = F_e$. Dividiendo la segunda por la primera: $F_e = mg\tan\theta$.

**Paso 2 — Distancia entre las cargas.** Cada esfera se separa $\ell\ \mathrm{sen}\ \theta$ de la vertical: $d = 2\ell\ \mathrm{sen}\ \theta$.

**Paso 3 — Coulomb.**

$$\frac{kq^2}{(2\ell\ \mathrm{sen}\ \theta)^2} = mg\tan\theta \quad\Rightarrow\quad q = 2\ell\ \mathrm{sen}\ \theta\sqrt{\frac{mg\tan\theta}{k}}$$

Más carga separa más las esferas: $q$ crece con $\theta$.

</details>

</details>

**Respuesta:** $q = 2\ell\sin\theta\ \left[\dfrac{mg\tan\theta}{k_0}\right]^{1/2}$ con $k_0 = \dfrac{1}{4\pi\varepsilon_0} \approx 9\times10^9\ \text{N m}^2/\text{C}^2$.

</details>

---

### Ejercicio 3

Las dos cargas de la figura se hallan en equilibrio, unidas por un resorte de longitud en reposo ℓ<sub>0</sub> = 0,2m deformado 4cm. Para *q<sub>1</sub>*= 4×10<sup>−6</sup> C y *q<sub>2</sub>*= 2×10<sup>−6</sup> C.

a) calcule el valor de la constante elástica *k<sub>RES</sub>*;

b) justifique si es posible reemplazar el resorte por una carga eléctrica *q<sub>3</sub>* a los efectos de lograr el equilibrio (en caso afirmativo, indique su signo y su posición relativa)

c) halle la relación *q<sub>3</sub>* /ℓ (siendo ℓ la distancia entre *q<sub>3</sub>* y *q<sub>1</sub>*);

![Figura del ejercicio 3](img/ej-03.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — ¿Estirado o comprimido?** Ambas cargas son positivas, así que se **repelen**. Para equilibrarlas, el resorte tiene que **tirar** de ellas hacia adentro: está **estirado** 4 cm. La distancia entre las cargas es $d = \ell_0 + 0{,}04 = 0{,}24\ \text{m}$.

**Paso 2 — Equilibrio (ítem a).** Fuerza elástica = fuerza eléctrica:

$$k_{RES}\ \Delta\ell = \frac{k_0\ q_1\ q_2}{d^2} \quad\Rightarrow\quad k_{RES} = \frac{k_0\ q_1\ q_2}{d^2\ \Delta\ell}$$

**Paso 3 — Cálculo.**

$$k_{RES} = \frac{9\times10^9\cdot4\times10^{-6}\cdot2\times10^{-6}}{(0{,}24)^2\cdot0{,}04}\ \frac{\text{N}}{\text{m}} = \frac{0{,}072}{0{,}002304}\ \frac{\text{N}}{\text{m}} = 31{,}25\ \frac{\text{N}}{\text{m}}$$

**Paso 4 — Reemplazo por una carga (ítem b).** La carga $q_3$ tiene que **atraer** a $q_1$ hacia $q_2$ y a $q_2$ hacia $q_1$, igual que el resorte. Eso se logra con una carga **negativa** ubicada **entre** las dos, es decir, a la izquierda de $q_2$ y a la derecha de $q_1$, manteniendo la separación de 24 cm.

**Paso 5 — Relación pedida (ítem c).** Equilibrio de $q_1$: la atracción de $q_3$ (a distancia $\ell$) compensa la repulsión de $q_2$ (a 0,24 m):

$$\frac{k_0\ q_1\ |q_3|}{\ell^2} = \frac{k_0\ q_1\ q_2}{(0{,}24)^2} \quad\Rightarrow\quad \frac{|q_3|}{\ell^2} = \frac{q_2}{(0{,}24)^2}$$

Para que **también** $q_2$ esté en equilibrio hace falta $\dfrac{|q_3|}{(0{,}24 - \ell)^2} = \dfrac{q_1}{(0{,}24)^2}$. Resolviendo ambas:

$$\ell = 0{,}24\ \frac{\sqrt{q_1}}{\sqrt{q_1} + \sqrt{q_2}} = 0{,}141\ \text{m} \qquad |q_3| = 6{,}86\times10^{-7}\ \text{C}$$

> La guía escribe la relación como $q_3/\ell^2 = q_1/(0{,}24)^2$, que corresponde a medir $\ell$ desde $q_2$ (es la condición de equilibrio de $q_2$). Midiendo $\ell$ desde $q_1$, como dice el enunciado, aparece $q_2$.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Dos cargas positivas (4 μC y 2 μC) unidas por un resorte de largo natural 20 cm, que está deformado 4 cm, en equilibrio.
- **a)** La constante del resorte. **b)** Si se puede reemplazar el resorte por una tercera carga, y cómo. **c)** La relación entre esa carga y su distancia a $q_1$.

**La idea, desde cero.** Dos cargas del mismo signo se repelen con la fuerza de **Coulomb**, $F = \frac{kq_1q_2}{d^2}$. Un resorte estirado una longitud $\Delta\ell$ tira hacia adentro con $F = k_{res}\Delta\ell$ (ley de Hooke). En equilibrio, las dos fuerzas sobre cada carga se compensan. Una carga negativa puesta en el medio atrae a las dos hacia adentro, como un resorte.

**Resolución explicada.**

**Paso 1 — Estirado o comprimido.** Se repelen, así que el resorte tiene que tirarlas hacia adentro: está estirado. Distancia entre cargas: $0{,}20 + 0{,}04 = 0{,}24$ m.

**Paso 2 — Constante (ítem a).**

$$k_{res} = \frac{kq_1q_2}{d^2\ \Delta\ell} = \frac{9\times10^9\cdot4\times10^{-6}\cdot2\times10^{-6}}{0{,}24^2\cdot0{,}04}\ \frac{\text{N}}{\text{m}} = 31{,}25\ \frac{\text{N}}{\text{m}}$$

**Paso 3 — Reemplazo (ítem b).** Hace falta algo que atraiga a cada carga hacia la otra: una carga negativa entre las dos.

**Paso 4 — Relación (ítem c).** Sobre $q_1$: la atracción de $q_3$ (a distancia $\ell$) compensa la repulsión de $q_2$ (a 0,24 m). La carga $q_1$ se simplifica:

$$\frac{\lvert q_3\rvert}{\ell^2} = \frac{q_2}{0{,}24^2}$$

Pidiendo además el equilibrio de $q_2$, $\frac{\lvert q_3\rvert}{(0{,}24 - \ell)^2} = \frac{q_1}{0{,}24^2}$. Dividiendo las dos: $\left(\frac{0{,}24 - \ell}{\ell}\right)^2 = \frac{q_2}{q_1}$, de donde $\ell = 0{,}141$ m y $\lvert q_3\rvert = 6{,}86\times10^{-7}$ C.

</details>

</details>

**Respuesta:**

- a) $k_{RES} = 31{,}25\ \text{N/m}$
- b) Sí. Para provocar la misma separación (24 cm), $q_3$ debe ser negativa y estar a la izquierda de $q_2$ (entre ambas).
- c) $|q_3|/\ell^2 = q_2/(0{,}24)^2$ con $\ell$ medido desde $q_1$ (la guía: $q_3/\ell^2 = q_1/(0{,}24)^2$, midiendo desde $q_2$).

</details>

---

### Ejercicio 4

Se tienen 3 cargas eléctricas equiespaciadas una distancia ℓ, las de los extremos de valor *Q* y la del centro de valor *q’*, como muestra la figura.

a) obtenga la relación entre los valores *Q* y *q’* de manera tal que el campo eléctrico en el punto *P* = (ℓ; 0) sea nulo;

b) suponiendo *q’* = −2*Q,* halle el valor de la fuerza que sentiría una carga de prueba *q* en todo punto del eje *X*>0;

c) con la expresión de la fuerza hallada en el punto (b) calcule el trabajo que realiza la fuerza eléctrica cuando se traslada la carga *q’* desde un punto *x<sub>1</sub>*>*0* a otro punto *x<sub>2</sub>*>*x<sub>1</sub>*.

![Figura del ejercicio 4](img/ej-04.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Posiciones.** $Q$ en $(0; \ell)$ y en $(0; -\ell)$; $q'$ en el origen. Punto genérico del eje: $(x; 0)$.

**Paso 1 — Campo en $(x; 0)$.**

- De $q'$: $\vec E' = \dfrac{k\ q'}{x^2}\ \hat e_x$.
- De la $Q$ de arriba: vector desde la carga al punto $(x; -\ell)$, distancia $\sqrt{x^2 + \ell^2}$. De la de abajo: $(x; \ell)$. Las componentes $y$ se cancelan y las $x$ se suman:

$$\vec E_Q = \frac{2kQ\ x}{(x^2 + \ell^2)^{3/2}}\ \hat e_x$$

**Paso 2 — Ítem a ($x = \ell$).**

$$\frac{kq'}{\ell^2} + \frac{2kQ\ \ell}{(2\ell^2)^{3/2}} = 0 \quad\Rightarrow\quad q' + \frac{2Q}{2\sqrt2} = 0 \quad\Rightarrow\quad q' = -\frac{\sqrt2}{2}\ Q$$

**Paso 3 — Ítem b.** Con $q' = -2Q$, la fuerza sobre $q$ es $q(\vec E' + \vec E_Q)$:

$$\vec F = k\ 2Qq\left(\frac{x}{(x^2 + \ell^2)^{3/2}} - \frac{1}{x^2}\right)\hat e_x$$

**Paso 4 — Ítem c.** El trabajo es la integral de la fuerza a lo largo del eje. Usando $\int \dfrac{x\ dx}{(x^2 + \ell^2)^{3/2}} = -\dfrac{1}{\sqrt{x^2 + \ell^2}}$ y $\int \dfrac{dx}{x^2} = -\dfrac1x$:

$$W = \int_{x_1}^{x_2}\vec F\cdot d\vec x = k\ 2Qq\int_{x_1}^{x_2}\left(\frac{x}{(x^2 + \ell^2)^{3/2}} - \frac{1}{x^2}\right)dx = k\ 2Qq\left(\frac{-1}{\sqrt{x^2 + \ell^2}} + \frac1x\right)\Bigg|_{x_1}^{x_2}$$

(La guía resuelve el ítem c para la carga de prueba $q$ del ítem b.)

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Tres cargas en una recta vertical separadas $\ell$: $Q$ arriba, $q'$ en el centro (origen) y $Q$ abajo.
- **a)** La relación entre $Q$ y $q'$ para que el campo en $(\ell;\ 0)$ sea cero. **b)** Con $q' = -2Q$, la fuerza sobre una carga $q$ en el eje $x > 0$. **c)** El trabajo de esa fuerza entre $x_1$ y $x_2$.

**La idea, desde cero.** El **campo eléctrico** de una carga puntual en un punto es $\vec E = \frac{kq}{r^2}\hat r$, con $\hat r$ apuntando de la carga al punto. El campo total es la suma vectorial. Por simetría, las dos cargas $Q$ dan sobre el eje $x$ componentes verticales opuestas que se cancelan. La fuerza sobre una carga $q$ es $q\vec E$, y el **trabajo** al moverla es $W = \int\vec F\cdot d\vec r$.

**Resolución explicada.**

**Paso 1 — Campo de $q'$** en $(x;\ 0)$: está a distancia $x$, apunta en $\hat e_x$, $\frac{kq'}{x^2}$.

**Paso 2 — Campo de las dos $Q$.** Cada una está a $\sqrt{x^2 + \ell^2}$. Su componente $x$ es el módulo por el coseno $\frac{x}{\sqrt{x^2 + \ell^2}}$; las verticales se cancelan:

$$E_Q = 2\cdot\frac{kQ}{x^2 + \ell^2}\cdot\frac{x}{\sqrt{x^2 + \ell^2}} = \frac{2kQx}{(x^2 + \ell^2)^{3/2}}$$

**Paso 3 — Ítem a ($x = \ell$).** $\frac{kq'}{\ell^2} + \frac{2kQ\ell}{(2\ell^2)^{3/2}} = 0$. Como $(2\ell^2)^{3/2} = 2\sqrt2\ell^3$, queda $q' = -\frac{Q}{\sqrt2} = -\frac{\sqrt2}{2}Q$.

**Paso 4 — Ítem b.** Con $q' = -2Q$, la fuerza es $q$ por la suma de los campos:

$$F_x = 2kQq\left(\frac{x}{(x^2 + \ell^2)^{3/2}} - \frac{1}{x^2}\right)$$

**Paso 5 — Ítem c.** Integrando de $x_1$ a $x_2$; las primitivas son $-\frac{1}{\sqrt{x^2 + \ell^2}}$ (sustitución $u = x^2 + \ell^2$) y $-\frac1x$:

$$W = 2kQq\left[\frac1x - \frac{1}{\sqrt{x^2 + \ell^2}}\right]_{x_1}^{x_2}$$

</details>

</details>

**Respuesta:**

- a) $q' = -\dfrac{\sqrt2}{2}\ Q$
- b) $\vec F = k_0\ 2Qq\left(\dfrac{x}{(x^2 + \ell^2)^{3/2}} - \dfrac{1}{x^2}\right)\hat e_x$
- c) $W = k_0\ 2Qq\left(\dfrac{-1}{\sqrt{x^2 + \ell^2}} + \dfrac1x\right)\Bigg|_{x_1}^{x_2}$

</details>

---

### Ejercicio 5

Las cargas de la figura valen *q<sub>1</sub>= 2×10<sup>-6</sup> C ≡ 2μC; q<sub>2</sub>= −3×10<sup>-6</sup> C ≡ −3μC; q<sub>3</sub>= 1μC.* Calcule:

a) el valor de la fuerza que las cargas *q<sub>1</sub>* y *q<sub>2</sub>* ejercen sobre *q<sub>3</sub>*;

b) el valor del campo eléctrico que las cargas *q<sub>1</sub>* y *q<sub>2</sub>* generan en la posición de la carga *q<sub>3</sub>*.

![Figura del ejercicio 5](img/ej-05.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Posiciones (en m).** $q_1$ en $(0; 0)$, $q_2$ en $(4{,}5; 0)$, $q_3$ en $(3; 2)$.

**Paso 1 — Conviene calcular primero el campo (ítem b)** y después $\vec F = q_3\vec E$. Para cada carga: $\vec E_i = k q_i\ \dfrac{\vec r - \vec r_i}{|\vec r - \vec r_i|^3}$.

**Paso 2 — Vectores y distancias.**

- Desde $q_1$: $\vec r - \vec r_1 = (3; 2)$, $|\cdot| = \sqrt{13} = 3{,}606$ m.
- Desde $q_2$: $\vec r - \vec r_2 = (-1{,}5; 2)$, $|\cdot| = 2{,}5$ m.

**Paso 3 — Campos.**

$$\vec E_1 = \frac{9\times10^9\cdot2\times10^{-6}}{3{,}606^3}\ (3; 2) = 383{,}9\ (3; 2) = (1152; 768)\ \tfrac{\text{N}}{\text{C}}$$

$$\vec E_2 = \frac{9\times10^9\cdot(-3\times10^{-6})}{2{,}5^3}\ (-1{,}5; 2) = -1728\ (-1{,}5; 2) = (2592; -3456)\ \tfrac{\text{N}}{\text{C}}$$

$$\vec E = \vec E_1 + \vec E_2 = (3744; -2688)\ \tfrac{\text{N}}{\text{C}}$$

**Paso 4 — Fuerza (ítem a).**

$$\vec F = q_3\ \vec E = 10^{-6}\cdot(3744; -2688)\ \text{N} = (3{,}74; -2{,}69)\times10^{-3}\ \text{N}$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Tres cargas en un plano: $q_1 = 2$ μC en el origen, $q_2 = -3$ μC en $(4{,}5;\ 0)$ m y $q_3 = 1$ μC en $(3;\ 2)$ m.
- **a)** La fuerza de $q_1$ y $q_2$ sobre $q_3$. **b)** El campo de $q_1$ y $q_2$ donde está $q_3$.

**La idea, desde cero.** El **campo** de una carga puntual es $\vec E = \frac{kq}{r^2}\hat r$, con $\hat r$ el versor desde la carga al punto. Como $\hat r = \frac{\vec r - \vec r_i}{\lvert\vec r - \vec r_i\rvert}$, se puede escribir $\vec E = kq\frac{\vec r - \vec r_i}{\lvert\vec r - \vec r_i\rvert^3}$, cómodo para trabajar con componentes. Los campos se suman como vectores (superposición). La fuerza sobre $q_3$ es $q_3\vec E$.

**Resolución explicada.**

**Paso 1 — Vectores desde cada carga hasta $q_3$.** Desde $q_1$: $(3;\ 2)$, de largo $\sqrt{13} = 3{,}606$ m. Desde $q_2$: $(-1{,}5;\ 2)$, de largo $2{,}5$ m.

**Paso 2 — Campo de $q_1$.** $\frac{kq_1}{r^3} = \frac{18000}{46{,}87} = 383{,}9$; por $(3;\ 2)$: $(1152;\ 768)$ N/C. Apunta alejándose de $q_1$, que es positiva.

**Paso 3 — Campo de $q_2$.** $\frac{kq_2}{r^3} = \frac{-27000}{15{,}625} = -1728$; por $(-1{,}5;\ 2)$: $(2592;\ -3456)$ N/C. Apunta hacia $q_2$, que es negativa.

**Paso 4 — Total (ítem b).** $\vec E = (3744;\ -2688)$ N/C.

**Paso 5 — Fuerza (ítem a).** $\vec F = 10^{-6}\cdot\vec E = (3{,}74;\ -2{,}69)\times10^{-3}$ N.

</details>

</details>

**Respuesta:** a) $\vec F = (3{,}74; -2{,}69)\times10^{-3}\ \text{N}$; b) $\vec E = (3{,}74; -2{,}69)\times10^{3}\ \text{N/C}$

</details>

---

### Ejercicio 6

Reemplace ahora la carga *q<sub>1</sub>* del ejercicio anterior por una varilla de longitud *L=0,25m* cargada con densidad de carga uniforme λ= *8×10<sup>-6</sup> C/m.*

a) demuestre que el valor de la carga total de varilla coincide con el valor de *q<sub>1</sub>* del ejercicio anterior;

b) halle el valor de la fuerza que la varilla y la carga *q<sub>2</sub>* ejercen sobre *q<sub>3</sub>*;

c) discuta por qué difieren los resultados respecto del ejercicio anterior a pesar de tratarse de cargas de idéntico valor.

![Figura del ejercicio 6](img/ej-06.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Carga de la varilla (ítem a).**

$$Q = \int_0^{0{,}25}\lambda\ dx' = \lambda L = 8\times10^{-6}\cdot0{,}25\ \text{C} = 2\times10^{-6}\ \text{C} = q_1 \ ✓$$

**Paso 2 — Campo de la varilla en $(x_0; y_0) = (3; 2)$.** Elemento $\delta q = \lambda\ dx'$ en $(x'; 0)$; vector al punto $(x_0 - x'; y_0)$:

$$\vec E_\lambda = k\lambda\int_0^L\frac{(x_0 - x';\ y_0)}{\left[(x_0 - x')^2 + y_0^2\right]^{3/2}}\ dx'$$

Con $u = x_0 - x'$ (de $u = 3$ a $u = 2{,}75$):

$$E_x = k\lambda\left[\frac{1}{\sqrt{(x_0 - L)^2 + y_0^2}} - \frac{1}{\sqrt{x_0^2 + y_0^2}}\right] \qquad E_y = \frac{k\lambda}{y_0}\left[\frac{x_0}{\sqrt{x_0^2 + y_0^2}} - \frac{x_0 - L}{\sqrt{(x_0 - L)^2 + y_0^2}}\right]$$

**Paso 3 — Cálculo.** $k\lambda = 72000\ \text{N m/C}$.

$$E_x = 72000\left[\frac{1}{3{,}400} - \frac{1}{3{,}606}\right] = 1205\ \tfrac{\text{N}}{\text{C}} \qquad E_y = \frac{72000}{2}\left[\frac{3}{3{,}606} - \frac{2{,}75}{3{,}400}\right] = 839\ \tfrac{\text{N}}{\text{C}}$$

**Paso 4 — Fuerza total.** Se suma el campo de $q_2$ del ejercicio 5, $(2592; -3456)$ N/C, y se multiplica por $q_3$:

$$\vec F = 10^{-6}\cdot(1205 + 2592;\ 839 - 3456)\ \text{N} = (3{,}80; -2{,}62)\times10^{-3}\ \text{N}$$

**Paso 5 — Ítem c.** Aunque la carga total es la misma, está **repartida**: cada elemento de la varilla está a una distancia y en una dirección distintas respecto de $q_3$. La suma (integral) de esas contribuciones no es igual a la de toda la carga concentrada en el origen.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Se reemplaza la carga $q_1$ del ejercicio 5 por una varilla de 0,25 m sobre el eje $x$, desde el origen, con 8 μC por metro.
- **a)** Comprobar que la varilla tiene la misma carga que $q_1$. **b)** La fuerza sobre $q_3$. **c)** Por qué da distinto que con la carga puntual.

**La idea, desde cero.** Una carga repartida se piensa como muchas cargas chiquitas $dq = \lambda\ dx'$, cada una puntual. Cada una produce un campo $d\vec E = k\ dq\frac{\vec r - \vec r'}{\lvert\vec r - \vec r'\rvert^3}$, y el campo total es la suma, o sea la integral a lo largo de la varilla. Como cada pedacito está en otro lugar, el resultado no es el mismo que si toda la carga estuviera en un punto.

**Resolución explicada.**

**Paso 1 — Carga (ítem a).** $Q = \lambda L = 8\times10^{-6}\cdot0{,}25 = 2\times10^{-6}$ C, igual a $q_1$.

**Paso 2 — Campo de un pedacito.** Un elemento en $(x';\ 0)$ produce en $(3;\ 2)$ un campo en la dirección $(3 - x';\ 2)$, a distancia $\sqrt{(3 - x')^2 + 4}$.

**Paso 3 — Integrar.** Con $u = 3 - x'$ las primitivas son las de siempre ($\int\frac{u\ du}{(u^2 + a^2)^{3/2}} = -\frac{1}{\sqrt{u^2 + a^2}}$ y $\int\frac{du}{(u^2 + a^2)^{3/2}} = \frac{u}{a^2\sqrt{u^2 + a^2}}$). Con $k\lambda = 72000$:

$$E_x = 72000\left(\frac{1}{3{,}400} - \frac{1}{3{,}606}\right) = 1205\ \tfrac{\text{N}}{\text{C}} \qquad E_y = 36000\left(\frac{3}{3{,}606} - \frac{2{,}75}{3{,}400}\right) = 839\ \tfrac{\text{N}}{\text{C}}$$

**Paso 4 — Fuerza (ítem b).** Sumando el campo de $q_2$ del ejercicio 5 y multiplicando por $q_3$: $\vec F = (3{,}80;\ -2{,}62)\times10^{-3}$ N.

**Paso 5 — Ítem c.** La carga está repartida: los pedacitos de la derecha están más cerca de $q_3$ y empujan más, y cada uno en otra dirección. La suma no coincide con la de la carga concentrada en el origen (aunque se parece, porque la varilla es corta comparada con la distancia).

</details>

</details>

**Respuesta:**

- a) $Q = \int_0^{0{,}25}\lambda\ dx' = 2\times10^{-6}$ C
- b) $\vec F \approx (3{,}81; -2{,}60)\times10^{-3}$ N (con más decimales: $(3{,}80; -2{,}62)\times10^{-3}$ N)
- c) La distribución de cargas a lo largo de la varilla provoca una distribución de fuerzas sobre la carga $q_3$. Su integral resulta en una fuerza de magnitud diferente respecto del ejercicio anterior.

</details>

---

### Ejercicio 7

La varilla de la figura, de longitud *2L*, posee distribución de carga lineal uniforme λ(*x*)=λ<sub>0</sub> (λ<sub>0</sub>>0) y se halla en vacío.

a) haga un dibujo esquemático de la distribución del campo eléctrico que esta varilla genera en todo punto del eje *Y>0*;

b) halle la expresión del campo eléctrico en todo punto *Y>0*;

c) repita los puntos (a) y (b) suponiendo que la varilla se desplaza horizontalmente de modo tal de tener su extremo izquierdo en *x=0*;

d) en la situación del apartado (c), halle la expresión del campo eléctrico generado por la varilla en todo punto del eje *X>2L*.

![Figura del ejercicio 7](img/ej-07.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Planteo general.** Elemento $\delta q = \lambda_0\ dx'$ en $(x'; 0)$, punto $(0; y)$. Vector del elemento al punto: $(-x'; y)$.

$$\vec E = k\lambda_0\int dx'\ \frac{(-x';\ y)}{(x'^2 + y^2)^{3/2}}$$

Primitivas útiles: $\displaystyle\int\frac{x'\ dx'}{(x'^2 + y^2)^{3/2}} = \frac{-1}{(x'^2 + y^2)^{1/2}}$ y $\displaystyle\int\frac{dx'}{(x'^2 + y^2)^{3/2}} = \frac{x'}{y^2(x'^2 + y^2)^{1/2}}$.

**Paso 2 — Varilla centrada, de $-L$ a $L$ (ítems a y b).** Por simetría, cada elemento en $x'$ tiene un compañero en $-x'$ y las componentes $x$ se cancelan:

$$E_x = -k\lambda_0\left[\frac{-1}{(x'^2 + y^2)^{1/2}}\right]_{-L}^{L} = 0$$

$$E_y = k\lambda_0\ y\left[\frac{x'}{y^2(x'^2 + y^2)^{1/2}}\right]_{-L}^{L} = k\lambda_0\ \frac{2L}{y\sqrt{L^2 + y^2}}$$

El campo es vertical, hacia arriba, y disminuye al alejarse.

**Paso 3 — Varilla de $0$ a $2L$ (ítem c).** Ya no hay simetría y aparece componente $x$. Como toda la carga queda a la derecha del eje Y, el campo apunta hacia arriba y a la **izquierda**:

$$E_x = -k\lambda_0\left[\frac{-1}{(x'^2 + y^2)^{1/2}}\right]_0^{2L} = k\lambda_0\left(\frac{1}{\sqrt{4L^2 + y^2}} - \frac{1}{|y|}\right) \quad(< 0)$$

$$E_y = k\lambda_0\ y\left[\frac{x'}{y^2(x'^2 + y^2)^{1/2}}\right]_0^{2L} = k\lambda_0\ \frac{2L}{y\sqrt{4L^2 + y^2}}$$

**Paso 4 — Eje X, $x > 2L$ (ítem d).** Vector del elemento al punto: $(x - x'; 0)$:

$$\vec E = k\lambda_0\int_0^{2L}\frac{dx'}{(x - x')^2}\ \hat e_x = k\lambda_0\left[\frac{1}{x - x'}\right]_0^{2L}\hat e_x = k\lambda_0\left(\frac{1}{x - 2L} - \frac1x\right)\hat e_x$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Una varilla de largo $2L$ con carga uniforme $\lambda_0 > 0$.
- **a)** y **b)** Dibujo y fórmula del campo en el eje $y > 0$ con la varilla centrada. **c)** Lo mismo con la varilla corrida, de 0 a $2L$. **d)** El campo en el eje $x > 2L$.

**La idea, desde cero.** Se parte la varilla en pedacitos $dq = \lambda_0\ dx'$, cada uno como carga puntual, y se suman (integran) sus campos $d\vec E = k\ dq\frac{\vec r - \vec r'}{\lvert\vec r - \vec r'\rvert^3}$. Antes de integrar conviene mirar la **simetría**: si a cada pedacito le corresponde otro simétrico, las componentes que apuntan para lados opuestos se cancelan.

**Resolución explicada.**

**Paso 1 — Planteo.** Elemento en $(x';\ 0)$, punto en $(0;\ y)$: el vector es $(-x';\ y)$ y la distancia $\sqrt{x'^2 + y^2}$.

**Paso 2 — Varilla centrada (ítems a y b).** El pedacito en $x'$ empuja hacia la izquierda y el de $-x'$ hacia la derecha, con la misma fuerza: $E_x = 0$. Las componentes verticales se suman:

$$E_y = k\lambda_0y\int_{-L}^{L}\frac{dx'}{(x'^2 + y^2)^{3/2}} = k\lambda_0y\left[\frac{x'}{y^2\sqrt{x'^2 + y^2}}\right]_{-L}^{L} = \frac{2k\lambda_0L}{y\sqrt{L^2 + y^2}}$$

Vertical, hacia arriba.

**Paso 3 — Varilla de 0 a $2L$ (ítem c).** Toda la carga queda a la derecha del eje: aparece componente $x$ hacia la izquierda.

$$E_x = -k\lambda_0\int_0^{2L}\frac{x'\ dx'}{(x'^2 + y^2)^{3/2}} = k\lambda_0\left(\frac{1}{\sqrt{4L^2 + y^2}} - \frac1y\right) \qquad E_y = \frac{2k\lambda_0L}{y\sqrt{4L^2 + y^2}}$$

**Paso 4 — Eje $x > 2L$ (ítem d).** Todos los pedacitos empujan hacia $+x$; el de $x'$ está a distancia $x - x'$:

$$E_x = k\lambda_0\int_0^{2L}\frac{dx'}{(x - x')^2} = k\lambda_0\left(\frac{1}{x - 2L} - \frac1x\right)$$

Muy lejos ($x\gg L$) da $\frac{k\lambda_02L}{x^2}$: la varilla parece una carga puntual.

</details>

</details>

**Respuesta:**

- a) Campo vertical hacia arriba sobre el eje Y:

![Campo del ítem a](img/ej-07-respuesta-a.png)

- b) $\vec E = \left(0;\ k_0\lambda_0\dfrac{2L}{y\sqrt{L^2 + y^2}}\right)$
- c) Campo hacia arriba y a la izquierda: $E_x = k_0\lambda_0\left(\dfrac{1}{\sqrt{4L^2 + y^2}} - \dfrac{1}{|y|}\right)$; $E_y = k_0\lambda_0\dfrac{2L}{y\sqrt{4L^2 + y^2}}$

![Campo del ítem c](img/ej-07-respuesta-c.png)

- d) $\vec E = k_0\lambda_0\left(\dfrac{1}{x - 2L} - \dfrac1x\right)\hat e_x$ para $x > 2L$

</details>

---

### Ejercicio 8

La varilla de la figura, de longitud *2L*, se halla en vacío y tiene densidad de carga que varía en la forma λ(*x*) =λ<sub>0</sub> *x* (λ<sub>0</sub>>0).

a) calcule el valor de la carga total de la varilla;

b) dibuje las líneas de campo de la distribución sobre el eje Y;

c) halle la expresión del campo eléctrico en todo punto Y>0 y corrobore que se corresponde con las líneas de campo del inciso (b);

d) discuta cómo cambian los resultados si la densidad de carga fuera de la forma λ(x)=λ<sub>0</sub> x<sup>2</sup>.

![Figura del ejercicio 8](img/ej-08.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Carga total (ítem a).**

$$Q = \int_{-L}^{L}\lambda_0\ x\ dx = \lambda_0\left[\frac{x^2}{2}\right]_{-L}^{L} = 0$$

La mitad derecha es positiva y la izquierda negativa, con igual módulo.

**Paso 2 — Idea cualitativa (ítem b).** Las líneas salen de la mitad positiva (derecha) y van hacia la negativa (izquierda). Sobre el eje Y, por la simetría, el campo es **horizontal y apunta hacia $-x$**.

**Paso 3 — Cálculo (ítem c).**

$$\vec E = k\lambda_0\int_{-L}^{L}x'\ dx'\ \frac{(-x';\ y)}{(x'^2 + y^2)^{3/2}}$$

- Componente $y$: el integrando $x'y/(\dots)^{3/2}$ es **impar** en $x'$, así que la integral es 0.
- Componente $x$: el integrando $-x'^2/(\dots)^{3/2}$ es par y negativo. Usando la primitiva $\int\frac{x'^2\ dx'}{(x'^2 + y^2)^{3/2}} = \ln\left(x' + \sqrt{x'^2 + y^2}\right) - \frac{x'}{\sqrt{x'^2 + y^2}}$:

$$E_x = -2k\lambda_0\left[\ln\left(\frac{L + \sqrt{L^2 + y^2}}{y}\right) - \frac{L}{\sqrt{L^2 + y^2}}\right] \quad(< 0)$$

El resultado coincide con el dibujo: campo horizontal hacia la izquierda.

**Paso 4 — Ítem d.** Con $\lambda = \lambda_0x^2$, la densidad es positiva en toda la varilla y **par**: $Q = \dfrac{2\lambda_0L^3}{3} \ne 0$. Por la simetría par, las componentes $x$ se cancelan y en el eje Y el campo tiene solo componente $y$ (hacia arriba).

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Una varilla de $-L$ a $L$ con densidad $\lambda = \lambda_0x$: positiva a la derecha y negativa a la izquierda.
- **a)** La carga total. **b)** Las líneas de campo sobre el eje Y. **c)** El campo en el eje $y > 0$. **d)** Qué cambia con $\lambda = \lambda_0x^2$.

**La idea, desde cero.** Con densidad variable, la carga de un pedacito es $dq = \lambda(x)\ dx$ y la total es la integral. El campo se obtiene sumando los de cada pedacito, $d\vec E = k\ dq\frac{\vec r - \vec r'}{\lvert\vec r - \vec r'\rvert^3}$. Una función **impar** ($f(-x) = -f(x)$) integrada entre $-L$ y $L$ da cero: lo de un lado cancela lo del otro. Una **par** da el doble de la mitad.

**Resolución explicada.**

**Paso 1 — Carga (ítem a).** $\lambda_0x$ es impar: $Q = \int_{-L}^{L}\lambda_0x\ dx = 0$. Es como un dipolo estirado.

**Paso 2 — Dibujo (ítem b).** Las líneas salen de la mitad positiva y entran en la negativa. Sobre el eje Y, el pedacito positivo en $x'$ empuja hacia arriba a la izquierda y el negativo en $-x'$ atrae hacia abajo a la izquierda: lo vertical se cancela y queda campo horizontal hacia $-x$.

**Paso 3 — Cálculo (ítem c).** Vector del elemento al punto: $(-x';\ y)$.

- Componente $y$: integrando $\frac{x'y}{(x'^2 + y^2)^{3/2}}$, impar: cero.
- Componente $x$: integrando $-\frac{x'^2}{(x'^2 + y^2)^{3/2}}$, par y negativo. Con la primitiva $\ln\left(x' + \sqrt{x'^2 + y^2}\right) - \frac{x'}{\sqrt{x'^2 + y^2}}$:

$$E_x = -2k\lambda_0\left[\ln\frac{L + \sqrt{L^2 + y^2}}{y} - \frac{L}{\sqrt{L^2 + y^2}}\right] < 0$$

**Paso 4 — Ítem d.** Con $\lambda_0x^2$ toda la varilla es positiva y la densidad es par: $Q = \frac23\lambda_0L^3 \ne 0$, y por simetría en el eje Y el campo es vertical.

</details>

</details>

**Respuesta:**

- a) $Q = 0$
- b) Campo horizontal hacia $-x$ sobre el eje Y:

![Líneas de campo del ejercicio 8](img/ej-08-respuesta.png)

- c) $\vec E = k_0\lambda_0\displaystyle\int_{-L}^{L}x'\ dx'\ \frac{(-x';\ y)}{(x'^2 + y^2)^{3/2}}$ (la segunda integral resulta nula) $= \left(-2k_0\lambda_0\left[\ln\dfrac{L + \sqrt{L^2 + y^2}}{y} - \dfrac{L}{\sqrt{L^2 + y^2}}\right];\ 0\right)$
- d) $Q_{TOTAL}$ no sería nula, y el CE sobre el eje Y tendría componente solo paralela al eje Y.

</details>

---

### Ejercicio 9

Un anillo de radio *R* está cargado con densidad lineal uniforme de carga λ > 0 y se halla en el plano horizontal *XY* de un sistema de referencia. En el eje de revolución de la espira (el eje *Z*) se coloca una carga puntual de valor +*q* y masa *m*. La partícula se halla en equilibrio a una altura *z=D* sobre el plano de la espira. Halle la expresión:

a) de la densidad de carga λ del anillo (en función de los parámetros *R, D, q, m*);

b) del campo eléctrico en el centro de la espira (el punto *(0;0;0)*).

![Figura del ejercicio 9](img/ej-09.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Campo del anillo en su eje.** Con $Q = 2\pi R\lambda$ (ver [teoría](teoria.md#anillo-en-su-eje)):

$$E(z) = \frac{kQ\ z}{(R^2 + z^2)^{3/2}} = \frac{2\pi kR\lambda\ z}{(R^2 + z^2)^{3/2}}\quad(\text{hacia } +z)$$

**Paso 2 — Equilibrio en $z = D$ (ítem a).** La fuerza eléctrica hacia arriba compensa el peso:

$$q\ \frac{2\pi kR\lambda\ D}{(R^2 + D^2)^{3/2}} = mg \quad\Rightarrow\quad \lambda = \frac{(R^2 + D^2)^{3/2}\ mg}{2\pi qkRD}$$

**Paso 3 — Campo en el centro (ítem b).** El anillo **no** genera campo en su centro (todas las contribuciones se cancelan por simetría). Solo queda el campo de la carga $+q$, que está a distancia $D$ arriba y apunta alejándose de ella, es decir hacia abajo:

$$\vec E = \frac{kq}{D^2}\ (-\hat e_z)$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Un anillo de radio $R$ con carga uniforme $\lambda > 0$, horizontal. Sobre su eje flota en equilibrio una carga $+q$ de masa $m$, a altura $D$.
- **a)** La densidad $\lambda$. **b)** El campo en el centro del anillo.

**La idea, desde cero.** Se parte el anillo en pedacitos $dq = \lambda\ dl$, todos a la misma distancia $\sqrt{R^2 + z^2}$ de un punto del eje. Por simetría, las componentes horizontales de pedacitos opuestos se cancelan, y quedan las verticales. La carga flota si la fuerza eléctrica hacia arriba, $qE$, iguala al peso.

**Resolución explicada.**

**Deducción del campo en el eje** (atajo: $E = \frac{kQz}{(R^2 + z^2)^{3/2}}$). Cada pedacito aporta $\frac{k\ dq}{R^2 + z^2}$, y su componente vertical es eso por $\frac{z}{\sqrt{R^2 + z^2}}$. Todos los pedacitos dan lo mismo, así que sumar es multiplicar por la carga total $Q = 2\pi R\lambda$:

$$E = \frac{kQz}{(R^2 + z^2)^{3/2}}$$

**Paso 1 — Equilibrio (ítem a).** En $z = D$:

$$q\frac{2\pi kR\lambda D}{(R^2 + D^2)^{3/2}} = mg \quad\Rightarrow\quad \lambda = \frac{mg(R^2 + D^2)^{3/2}}{2\pi kqRD}$$

**Paso 2 — Campo del anillo en el centro.** Con $z = 0$ la fórmula da cero: cada pedacito tiene uno opuesto que lo cancela.

**Paso 3 — Campo total en el centro (ítem b).** Solo queda el de la carga $+q$, a distancia $D$ arriba, que apunta alejándose de ella: $\vec E = \frac{kq}{D^2}(-\hat e_z)$.

</details>

</details>

**Respuesta:** a) $\lambda = \dfrac{(R^2 + D^2)^{3/2}\ mg}{2\pi qkRD}$; b) $\vec E = \dfrac{kq}{D^2}\ (-\hat e_z)$

</details>

---

### Ejercicio 10

Considere una semicircunferencia de radio *R* cargada con distribución de carga cuya densidad lineal es *λ(ϕ)= λ<sub>0</sub> cosϕ* (*λ<sub>0</sub>* > 0). El centro de curvatura de la semicircunferencia es el punto ***P***.

a) indique la dirección y sentido de la fuerza que sentiría una carga positiva ubicada en el punto ***P***.

b) dibuje las líneas de campo en los puntos (0; 0 < y < R) correspondientes a esta distribución.

![Figura del ejercicio 10](img/ej-10.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Signo de la carga.** La semicircunferencia está a la izquierda: $\phi \in [\pi/2;\ 3\pi/2]$. Ahí $\cos\phi \le 0$, así que **toda la carga es negativa** (más intensa cerca de $\phi = \pi$, sobre el eje X, y nula en los extremos).

**Paso 2 — Campo en P.** Elemento en $R(\cos\phi; \sin\phi)$, $\delta q = \lambda_0\cos\phi\ R\ d\phi$, versor del elemento a P: $-(\cos\phi; \sin\phi)$:

$$\vec E = -\frac{k\lambda_0}{R}\int_{\pi/2}^{3\pi/2}\cos\phi\ (\cos\phi;\ \sin\phi)\ d\phi$$

- $\int_{\pi/2}^{3\pi/2}\cos^2\phi\ d\phi = \dfrac{\pi}{2}$
- $\int_{\pi/2}^{3\pi/2}\cos\phi\sin\phi\ d\phi = \left[\dfrac{\sin^2\phi}{2}\right]_{\pi/2}^{3\pi/2} = 0$

$$\vec E = -\frac{\pi k\lambda_0}{2R}\ \hat e_x$$

**Paso 3 — Fuerza sobre una carga positiva (ítem a).** $\vec F = q\vec E$ tiene la dirección del eje X y sentido $-x$: la carga positiva es atraída por la semicircunferencia negativa.

**Paso 4 — Líneas de campo (ítem b).** Las líneas terminan en las cargas negativas del arco, así que en el eje Y apuntan hacia la izquierda, hacia el arco. Cerca de $y = 0$ son casi horizontales; al subir se inclinan hacia la parte superior del arco.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Una semicircunferencia de radio $R$ con centro en P, cargada con $\lambda = \lambda_0\cos\phi$, donde $\phi$ es el ángulo medido desde el eje $x$.
- **a)** Hacia dónde empuja el campo a una carga positiva en P. **b)** Las líneas de campo sobre el eje Y entre P y el arco.

**La idea, desde cero.** Primero hay que ver el **signo** de la carga en cada punto del arco: si $\lambda$ es negativa, atrae a una carga positiva. Después se suma el campo de cada pedacito $dq = \lambda\ R\ d\phi$; todos están a distancia $R$ de P, así que solo cambia la dirección. Las componentes que se compensan de a pares (un pedacito arriba y su espejo abajo) se cancelan.

**Resolución explicada.**

**Paso 1 — Signo.** El arco ocupa la mitad izquierda, $\phi$ entre $90°$ y $270°$. Ahí el coseno es negativo o cero: todo el arco tiene carga negativa, máxima en $\phi = 180°$ (sobre el eje $x$) y nula en los extremos.

**Paso 2 — Simetría.** El pedacito en $\phi$ y el de $360° - \phi$ (su espejo respecto del eje $x$) tienen la misma carga. Atraen a la carga de prueba hacia arriba y hacia abajo por igual: lo vertical se cancela y queda horizontal, hacia la izquierda (hacia el arco negativo).

**Paso 3 — Cuánto vale.** Cada pedacito atrae con $\frac{k\lvert dq\rvert}{R^2}$; su componente $x$ lleva otro factor $\lvert\cos\phi\rvert$:

$$E = \frac{k\lambda_0}{R}\int_{\pi/2}^{3\pi/2}\cos^2\phi\ d\phi = \frac{\pi k\lambda_0}{2R}$$

usando que el promedio de $\cos^2$ es $\frac12$ y el intervalo mide $\pi$.

**Paso 4 — Fuerza (ítem a).** $\vec F = q\vec E$: hacia $-x$, atraída por el arco.

**Paso 5 — Líneas (ítem b).** Las líneas de campo terminan en cargas negativas: en el eje Y apuntan hacia el arco, hacia la izquierda, inclinándose hacia la parte del arco que está más cerca.

</details>

</details>

**Respuesta:**

- a) $\vec F = F_x\ (-\hat e_x)$, con $F_x = \dfrac{\pi k\lambda_0 q}{2R} > 0$.
- b) Líneas de campo de la guía:

![Líneas de campo del ejercicio 10](img/ej-10-respuesta.png)

</details>

---

### Ejercicio 11

Un disco plano, de radio *r<sub>b</sub>*, fijo a un sistema de referencia, está cargado homogéneamente con densidad superficial de carga σ, como muestra la figura. Halle la expresión de la intensidad del campo eléctrico en todo punto del eje de revolución del disco (eje *Z* en la figura).

![Figura del ejercicio 11](img/ej-11.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Dividir el disco en anillos.** Un anillo de radio $r$ y ancho $dr$ tiene carga $dQ = \sigma\ 2\pi r\ dr$ y, en el eje, genera (ver ejercicio 9):

$$dE_z = \frac{k\ dQ\ z}{(r^2 + z^2)^{3/2}} = \frac{2\pi k\sigma z\ r\ dr}{(r^2 + z^2)^{3/2}}$$

**Paso 2 — Integrar de $0$ a $r_b$.** Con $u = r^2 + z^2$:

$$E_z = 2\pi k\sigma z\int_0^{r_b}\frac{r\ dr}{(r^2 + z^2)^{3/2}} = -\left(\frac{2\pi k\sigma z}{(r^2 + z^2)^{1/2}}\right)\Bigg|_0^{r_b} = 2\pi k\sigma z\left[\frac{1}{|z|} - \frac{1}{\sqrt{r_b^2 + z^2}}\right]$$

**Paso 3 — Ordenar.** Con $2\pi k = \dfrac{1}{2\varepsilon_0}$ y $\dfrac{z}{|z|} = \text{sg}(z)$:

$$\vec E = \frac{\sigma}{2\varepsilon_0}\ \text{sg}(z)\left[1 - \frac{1}{\sqrt{1 + r_b^2/z^2}}\right]\hat e_Z$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Un disco de radio $r_b$ con carga uniforme por unidad de área $\sigma$.
- **Qué piden:** el campo en cualquier punto de su eje (eje $Z$).

**La idea, desde cero.** Un disco se puede armar con anillos concéntricos, uno dentro del otro. Del ejercicio 9 ya se sabe el campo de un anillo en su eje: $E = \frac{kQz}{(r^2 + z^2)^{3/2}}$. Se suman (integran) los aportes de todos los anillos, desde radio 0 hasta $r_b$.

**Resolución explicada.**

**Paso 1 — Carga de un anillo.** Un anillo de radio $r$ y ancho $dr$, estirado, es una tira de largo $2\pi r$ y ancho $dr$: área $2\pi r\ dr$ y carga $dQ = \sigma\ 2\pi r\ dr$.

**Paso 2 — Su campo.** $dE_z = \frac{k\ dQ\ z}{(r^2 + z^2)^{3/2}}$, todos en la dirección del eje.

**Paso 3 — Sumar.** Con $u = r^2 + z^2$, $du = 2r\ dr$, la integral de $\frac{r\ dr}{u^{3/2}}$ es $-\frac{1}{\sqrt u}$:

$$E_z = 2\pi k\sigma z\left[\frac{1}{\lvert z\rvert} - \frac{1}{\sqrt{r_b^2 + z^2}}\right]$$

**Paso 4 — Ordenar.** Como $k = \frac{1}{4\pi\varepsilon_0}$, $2\pi k = \frac{1}{2\varepsilon_0}$. El factor $\frac{z}{\lvert z\rvert}$ es el signo de $z$: arriba del disco el campo apunta hacia arriba y abajo hacia abajo.

**Paso 5 — Control.** Muy cerca del disco ($z\to0$) queda $\frac{\sigma}{2\varepsilon_0}$, como un plano infinito. Muy lejos tiende a cero.

</details>

</details>

**Respuesta:** $\vec E = \dfrac{\sigma}{2\varepsilon_0}\ \text{sg}(z)\left[1 - \dfrac{1}{\sqrt{1 + r_b^2/z^2}}\right]\hat e_Z$

</details>

---

### Ejercicio 12

A partir del resultado del ejercicio anterior, halle la expresión del campo generado (en vacío) por:

a) un anillo de radio *r<sub>b</sub>*;

b) una corona de radios interno *r<sub>a</sub>* y externo *r<sub>b</sub>;*

c) un plano infinito.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Anillo (ítem a).** Se integra directamente sobre el anillo (densidad $\lambda_0$): elemento en $(r_b\cos\phi'; r_b\sin\phi'; 0)$, vector al punto $(-r_b\cos\phi'; -r_b\sin\phi'; z)$:

$$\vec E = k_0\lambda_0\int_0^{2\pi}r_b\ d\phi'\ \frac{(-r_b\cos\phi';\ -r_b\sin\phi';\ z)}{(r_b^2 + z^2)^{3/2}}$$

Las integrales de $\cos\phi'$ y $\sin\phi'$ en una vuelta son 0; la de $z$ da $2\pi$:

$$\vec E = \frac{2\pi k_0\lambda_0\ r_b\ z}{(r_b^2 + z^2)^{3/2}}\ \hat e_z$$

**Paso 2 — Corona (ítem b).** Una corona es un disco de radio $r_b$ al que se le quita un disco de radio $r_a$. Por superposición, $\vec E_{corona} = \vec E_{disco}(r_b) - \vec E_{disco}(r_a)$:

$$\vec E = \frac{\sigma}{2\varepsilon_0}\ \text{sg}(z)\left[\frac{1}{\sqrt{1 + r_a^2/z^2}} - \frac{1}{\sqrt{1 + r_b^2/z^2}}\right]\hat e_Z$$

**Paso 3 — Plano infinito (ítem c).** Se hace $r_b \to \infty$ en el disco: el término $1/\sqrt{1 + r_b^2/z^2} \to 0$:

$$\vec E = \frac{\sigma}{2\varepsilon_0}\ \text{sg}(z)\ \hat e_Z$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Usando el disco del ejercicio 11, el campo en el eje de: **a)** un anillo, **b)** una corona (disco con un agujero), **c)** un plano infinito.

**La idea, desde cero.** El campo cumple **superposición**: el de varias cargas juntas es la suma de los de cada una. Una corona es un disco grande menos un disco chico: su campo es la resta. Un plano infinito es un disco de radio infinito. El anillo se calcula sumando sus pedacitos, todos a la misma distancia del punto.

**Resolución explicada.**

**Paso 1 — Anillo (ítem a).** Cada pedacito $dq = \lambda_0r_b\ d\phi$ está a $\sqrt{r_b^2 + z^2}$ del punto. Las componentes horizontales de pedacitos opuestos se cancelan; la vertical de cada uno es $\frac{k\ dq}{r_b^2 + z^2}\cdot\frac{z}{\sqrt{r_b^2 + z^2}}$. Sumando la carga total $2\pi r_b\lambda_0$:

$$E_z = \frac{2\pi k\lambda_0r_bz}{(r_b^2 + z^2)^{3/2}}$$

**Paso 2 — Corona (ítem b).** Disco de radio $r_b$ menos disco de radio $r_a$: en la fórmula del ejercicio 11, el "1" se cancela y quedan los dos términos con raíz.

**Paso 3 — Plano (ítem c).** Con $r_b\to\infty$, el término $\frac{1}{\sqrt{1 + r_b^2/z^2}}$ tiende a cero: $E = \frac{\sigma}{2\varepsilon_0}$, sin depender de la distancia. Tiene sentido: un plano infinito se ve igual desde cualquier altura.

</details>

</details>

**Respuesta:**

- a) $\vec E = \dfrac{2\pi k_0\lambda_0 r_b z}{(r_b^2 + z^2)^{3/2}}\ \hat e_z$
- b) $\vec E = \dfrac{\sigma}{2\varepsilon_0}\ \text{sg}(z)\left[\dfrac{1}{\sqrt{1 + r_a^2/z^2}} - \dfrac{1}{\sqrt{1 + r_b^2/z^2}}\right]\hat e_Z$
- c) $\vec E = \dfrac{\sigma}{2\varepsilon_0}\ \text{sg}(z)\ \hat e_Z$

</details>

---

Continúa en la [parte 2](practica-2.md) (ejercicios 13 a 25) y la [parte 3](practica-3.md) (ejercicios 26 a 36).
