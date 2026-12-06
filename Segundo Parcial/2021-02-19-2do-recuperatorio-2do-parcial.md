# 2º Recuperatorio del 2º Parcial — 19/02/2021

[Enunciado original (PDF)](Aula%20Virtual/2021-02-19%20-%202do%20Recuperatorio%202do%20Parcial.pdf) · Temas: Biot-Savart (hilos y anillo), fuerza sobre una carga, inducción, corriente alterna.

Cada ejercicio tiene un botón **Solución** con la respuesta y, adentro, un botón **Solución paso a paso** con la resolución corta (fórmulas y cuentas). Dentro de ese está **Solución paso a paso desde 0**, que traduce el enunciado, explica la teoría desde cero y deduce cada fórmula. No hay resolución oficial de este examen en el aula virtual: las soluciones son propias.

Volver al [índice de parciales](README.md).

---

### Ejercicio 1

Un hilo muy largo que transporta una corriente I=2 A adopta la forma indicada en la figura. Sabiendo que H=5 cm y D=8 cm, determine el campo magnético en el punto P. **Dato:** μ<sub>0</sub>= 4π x 10<sup>-7</sup> Tm/A.

![Figura del ejercicio 1](img/2021-02-19-ej1.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Ejes.** Origen en la esquina superior izquierda del hilo. X hacia la derecha, Y hacia arriba, Z saliente. P está en $(-D;\ 0)$.

**Paso 1 — Tramo superior** (de $+\infty$ al origen, sobre $y = 0$): P está **sobre su prolongación**, así que no aporta.

**Paso 2 — Tramo vertical** (de $(0;0)$ a $(0;-H)$, corriente hacia abajo). Distancia perpendicular $D$; el pie de la perpendicular es el extremo superior. Los ángulos van de 0 a $\arctan(H/D)$:

$$B_v = \frac{\mu_0 I}{4\pi D}\ \frac{H}{\sqrt{H^2 + D^2}}$$

Sentido: $(-\hat y)\times(-\hat x) = -\hat z$ (**entrante**).

**Paso 3 — Tramo inferior** (de $(0;-H)$ a $+\infty$, corriente hacia la derecha). Distancia perpendicular $H$; el pie de la perpendicular está en $x = -D$, fuera del hilo. Los senos van de $D/\sqrt{D^2 + H^2}$ a 1:

$$B_i = \frac{\mu_0 I}{4\pi H}\left(1 - \frac{D}{\sqrt{H^2 + D^2}}\right)$$

Sentido: $\hat x\times\hat y = \hat z$ (**saliente**).

**Paso 4 — Cálculo.** $\dfrac{\mu_0 I}{4\pi} = 2\times10^{-7}$ T m y $\sqrt{H^2 + D^2} = 9{,}434$ cm:

$$B_v = \frac{2\times10^{-7}}{0{,}08}\cdot0{,}530\ \text{T} = 1{,}325\ \mu\text{T} \qquad B_i = \frac{2\times10^{-7}}{0{,}05}\cdot(1 - 0{,}848)\ \text{T} = 0{,}608\ \mu\text{T}$$

$$B = B_v - B_i = 0{,}72\ \mu\text{T}\quad(\text{entrante})$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Un hilo con 2 A que viene desde la derecha por una recta horizontal, baja 5 cm en vertical y vuelve a irse hacia la derecha. P está a 8 cm a la izquierda de la esquina superior, sobre la recta del tramo de arriba.
- **Qué piden:** el campo magnético en P.

**La idea, desde cero.** Por **Biot-Savart**, cada pedacito de cable aporta $d\vec B = \frac{\mu_0 I}{4\pi}\frac{d\vec l\times\hat r}{r^2}$, y el campo total es la suma. Se parte el cable en tramos rectos y se suman sus aportes con su sentido (todo está en el plano de la hoja: cada aporte es saliente o entrante). Un tramo cuya prolongación pasa por P no aporta, porque $d\vec l$ es paralelo a $\hat r$.

**Resolución explicada.**

**Deducción del tramo recto** (atajo: $B = \frac{\mu_0 I}{4\pi d}(\mathrm{sen}\ \theta_2 - \mathrm{sen}\ \theta_1)$). Con el tramo sobre un eje, P a distancia perpendicular $d$ y el origen en el pie de la perpendicular, un elemento en $x$ aporta $\frac{\mu_0 I}{4\pi}\frac{d\ dx}{(x^2 + d^2)^{3/2}}$. Integrando de $x_1$ a $x_2$ (primitiva con $x = d\tan u$):

$$B = \frac{\mu_0 I}{4\pi d}\left[\frac{x}{\sqrt{x^2 + d^2}}\right]_{x_1}^{x_2}$$

y $\frac{x}{\sqrt{x^2 + d^2}}$ es el seno del ángulo con que se ve el extremo desde P.

**Paso 1 — Ejes.** Origen en la esquina superior, $x$ a la derecha, $y$ arriba, $z$ saliente. P está en $(-D;\ 0)$.

**Paso 2 — Tramo superior.** Va por $y = 0$, la misma recta de P: no aporta.

**Paso 3 — Tramo vertical.** Va de $(0;\ 0)$ a $(0;\ -H)$, corriente hacia abajo. Distancia perpendicular desde P: $D$. El pie de la perpendicular es el extremo superior, así que $x$ va de 0 a $H$:

$$B_v = \frac{\mu_0 I}{4\pi D}\cdot\frac{H}{\sqrt{H^2 + D^2}}$$

Sentido: $d\vec l$ hacia $-\hat y$ y P a la izquierda ($\hat r$ hacia $-\hat x$): $(-\hat y)\times(-\hat x) = -\hat z$, entrante.

**Paso 4 — Tramo inferior.** Va de $(0;\ -H)$ hacia $+\infty$, corriente hacia la derecha. Distancia perpendicular: $H$. El pie de la perpendicular está en $x = -D$; medido desde ahí, el tramo va de $D$ a $\infty$:

$$B_i = \frac{\mu_0 I}{4\pi H}\left(1 - \frac{D}{\sqrt{H^2 + D^2}}\right)$$

Sentido: corriente hacia $+\hat x$ con P arriba: $\hat x\times\hat y = \hat z$, saliente.

**Paso 5 — Números.** $\frac{\mu_0 I}{4\pi} = 2\times10^{-7}$ T m y $\sqrt{H^2 + D^2} = 9{,}434$ cm:

$$B_v = \frac{2\times10^{-7}}{0{,}08}\cdot0{,}530\ \text{T} = 1{,}325\ \mu\text{T} \qquad B_i = \frac{2\times10^{-7}}{0{,}05}\cdot0{,}152\ \text{T} = 0{,}608\ \mu\text{T}$$

**Paso 6 — Total.** Sentidos opuestos, gana el vertical: $B = 1{,}325 - 0{,}608 = 0{,}72\ \mu\text{T}$, entrante.

</details>

</details>

**Respuesta:** $\vec B(P) \approx 0{,}72\ \mu\text{T}$ $(-\hat z)$, entrante a la hoja.

</details>

---

### Ejercicio 2

Un anillo de radio R=8 cm, cuyo eje coincide con el eje de las Z y cuyo centro es el punto z=0, transporta una corriente I=2 A. Un hilo muy largo perpendicular al eje de las Z y que lo intersecta en el punto z<sub>2</sub>=18 cm, transporta la misma corriente I. **a)** Determine el campo magnético en el punto z<sub>1</sub>=10 cm. **b)** En un instante dado, una carga q=6 μC pasa por el punto z<sub>1</sub> con velocidad **v**=5 x 10<sup>4</sup> m/s **k**. Determinar la fuerza magnética sobre la carga, en ese instante. **Dato:** μ<sub>0</sub>= 4π x 10<sup>-7</sup> Tm/A.

![Figura del ejercicio 2](img/2021-02-19-ej2.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Ejes.** Z hacia arriba, X hacia la derecha (sentido de la corriente del hilo) e Y hacia adentro de la hoja, formando una terna derecha. En la figura, el anillo circula en sentido antihorario visto desde arriba.

**Paso 1 — Campo del anillo en el eje:**

$$\vec B_a = \frac{\mu_0 IR^2}{2(R^2 + z_1^2)^{3/2}}\ \hat k$$

**Paso 2 — Campo del hilo** (a distancia $z_2 - z_1$ por debajo de él). Corriente $\hat\imath$ y vector del hilo al punto $-\hat k$: $\hat\imath\times(-\hat k) = \hat\jmath$:

$$\vec B_h = \frac{\mu_0 I}{2\pi(z_2 - z_1)}\ \hat\jmath$$

**Paso 3 — Cálculo.**

$$B_a = \frac{4\pi\times10^{-7}\cdot2\cdot0{,}0064}{2\cdot(0{,}0164)^{3/2}}\ \text{T} = 3{,}83\ \mu\text{T} \qquad B_h = \frac{2\times10^{-7}\cdot2}{0{,}08}\ \text{T} = 5\ \mu\text{T}$$

$$\vec B(z_1) = (5\ \hat\jmath + 3{,}83\ \hat k)\ \mu\text{T}$$

**Paso 4 — Fuerza (ítem b).** $\vec F = q\ \vec v\times\vec B$. La parte de $\vec B$ paralela a $\vec v$ (la del anillo) no aporta:

$$\vec F = q\ v\ B_h\ (\hat k\times\hat\jmath) = -q\ v\ B_h\ \hat\imath = -6\times10^{-6}\cdot5\times10^4\cdot5\times10^{-6}\ \text{N}\ \hat\imath = -1{,}5\times10^{-6}\ \text{N}\ \hat\imath$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Anillo de radio 8 cm, en un plano horizontal y centrado en el origen, con 2 A. Su eje es el eje $z$.
- Un hilo horizontal muy largo cruza el eje $z$ a 18 cm de altura, también con 2 A.
- **a)** Campo total en el punto del eje que está a 10 cm de altura. Es la suma del campo del anillo (vertical) y el del hilo (horizontal).
- **b)** Una carga de 6 μC pasa por ese punto subiendo, con velocidad en $+\hat k$. Calcular la fuerza magnética como vector.

**La idea, desde cero.** Acá los campos no están todos en la misma dirección, así que no alcanza con sumar módulos: hay que escribir cada campo como un vector con componentes $(x, y, z)$ y sumar componente a componente.

- Un **anillo** (espira circular) con corriente produce sobre su eje un campo dirigido a lo largo del eje, que se debilita al alejarse del anillo.
- Un **hilo** produce un campo que da vueltas alrededor de él.
- Una **carga** que se mueve dentro de un campo siente la fuerza $q\ \vec v\times\vec B$. Esa fuerza es perpendicular a la velocidad y al campo, y vale cero si la carga se mueve paralela al campo.

**La idea, aplicada a este ejercicio.**

El anillo está acostado en el plano horizontal, así que su campo sobre el eje es vertical ($\hat k$). El hilo es horizontal y pasa por encima del punto, así que su campo, que da vueltas alrededor del hilo, en el punto es horizontal y perpendicular al hilo ($\hat\jmath$). Los dos campos son perpendiculares: no se suman sus módulos, se arma el vector con las dos componentes.

La carga sube por el eje, paralela al campo del anillo, y esa parte del campo no le hace nada. Solo la empuja el campo del hilo, y la fuerza sale perpendicular a los dos ($\hat\imath$).

Ejes: $\hat k$ hacia arriba (eje del anillo), $\hat\imath$ en el sentido de la corriente del hilo, $\hat\jmath = \hat k\times\hat\imath$. El anillo circula en sentido antihorario visto desde arriba.

**Deducción del campo del anillo en su eje** (atajo: $B = \dfrac{\mu_0 IR^2}{2(R^2 + z^2)^{3/2}}$). Biot-Savart: cada elemento $d\vec l$ del anillo está a distancia $r = \sqrt{R^2 + z^2}$ del punto y es perpendicular a $\vec r$, así que $\lvert d\vec B\rvert = \dfrac{\mu_0 I\ dl}{4\pi r^2}$. El elemento diametralmente opuesto da un $d\vec B$ con la misma componente sobre el eje y la componente perpendicular al eje opuesta: estas se cancelan de a pares. La componente axial es $dB\cdot\dfrac Rr$ (el ángulo entre $d\vec B$ y el eje es el mismo que entre $\vec r$ y el plano del anillo). Integrando sobre el anillo, $\displaystyle\oint dl = 2\pi R$:

$$B = \frac{\mu_0 I}{4\pi r^2}\cdot\frac Rr\cdot2\pi R = \frac{\mu_0 IR^2}{2r^3} = \frac{\mu_0 IR^2}{2(R^2 + z^2)^{3/2}}$$

#### Ítem a)

*Anillo* (en $z_1 = 0{,}10$ m, apunta en $+\hat k$ por la mano derecha):

$$B_a = \frac{4\pi\times10^{-7}\cdot2\cdot0{,}08^2}{2\ (0{,}08^2 + 0{,}10^2)^{3/2}}\ \text{T} = \frac{1{,}608\times10^{-8}}{2\cdot0{,}0021}\ \text{T} = 3{,}83\ \mu\text{T}$$

*Hilo* (está en $z_2$, a $d = 8$ cm por encima del punto). Módulo $\dfrac{\mu_0 I}{2\pi d}$, de la circulación de Ampère sobre una circunferencia de radio $d$ ($B\cdot2\pi d = \mu_0 I$, ver [tipo 2](guia-de-resolucion-5-magnetostatica.md#2-hilos-paralelos-campo-en-un-punto-y-punto-de-campo-nulo)). Dirección: la de $d\vec l\times\hat r$ de Biot-Savart, con $d\vec l\parallel\hat\imath$ y, del hilo al punto, $\hat u = -\hat k$. Queda $\hat\imath\times(-\hat k) = \hat\jmath$:

$$B_h = \frac{2\times10^{-7}\cdot2}{0{,}08}\ \text{T} = 5\ \mu\text{T}$$

$$\vec B(z_1) = (5\ \hat\jmath + 3{,}83\ \hat k)\ \mu\text{T}$$

#### Ítem b)

$\vec v = v\hat k$. La parte $\hat k$ del campo (la del anillo) es paralela a $\vec v$ y no aporta:

$$\vec F = q\ v\ B_h\ (\hat k\times\hat\jmath) = -qvB_h\ \hat\imath = -6\times10^{-6}\cdot5\times10^4\cdot5\times10^{-6}\ \text{N}\ \hat\imath = -1{,}5\ \mu\text{N}\ \hat\imath$$

</details>

</details>

**Respuesta:** a) $\vec B = (5\ \hat\jmath + 3{,}83\ \hat k)\ \mu\text{T}$ (el signo de cada componente depende de los sentidos de la figura); b) $|\vec F| = 1{,}5\ \mu\text{N}$, en la dirección del hilo ($-\hat\imath$ con los ejes elegidos).

</details>

---

### Ejercicio 3

En la figura el hilo es muy largo, y la corriente por el mismo varía en el tiempo según la ley I(t) = I<sub>0</sub> sen (ωt). **a)** Determine la fem inducida en la espira. **b)** Suponga ahora que la corriente en el hilo se mantiene constante en el tiempo con valor I<sub>0</sub>, y que la espira parte de la posición inicial anterior y se aleja del hilo con velocidad constante de módulo 5 cm/s. Determinar la fem inducida en la espira. **c)** Suponga que la espira es conductora, con resistencia 3Ω. Determinar, para el caso del ítem anterior, la corriente inducida en la espira, indicando el sentido de circulación. **Datos:** L<sub>1</sub>=12 cm, L<sub>2</sub>=20 cm, L<sub>3</sub>=15 cm, I<sub>0</sub>=3 A, ω=5π 1/s, μ<sub>0</sub>=4π x 10<sup>-7</sup> Tm/A.

![Figura del ejercicio 3](img/2021-02-19-ej3.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Flujo.** La espira tiene lado paralelo al hilo $L_3$ y se extiende desde $L_1$ hasta $L_2$:

$$\phi = \frac{\mu_0 I L_3}{2\pi}\ln\frac{L_2}{L_1}$$

**Paso 2 — Ítem a.** Solo varía la corriente:

$$|\mathcal E| = \frac{\mu_0 L_3}{2\pi}\ln\frac{L_2}{L_1}\ \frac{dI}{dt} = \frac{\mu_0 L_3}{2\pi}\ln\frac{L_2}{L_1}\ I_0\omega\cos(\omega t)$$

$$|\mathcal E| = 2\times10^{-7}\cdot0{,}15\cdot\ln\frac{20}{12}\cdot3\cdot5\pi\cos(5\pi t)\ \text{V} = 7{,}2\times10^{-7}\cos(5\pi t)\ \text{V}$$

**Paso 3 — Ítem b.** Con $b = L_2 - L_1 = 8$ cm y la distancia al lado cercano $x(t) = L_1 + vt$:

$$\phi(x) = \frac{\mu_0 I_0L_3}{2\pi}\ln\frac{x + b}{x} \quad\Rightarrow\quad |\mathcal E| = \frac{\mu_0 I_0L_3}{2\pi}\ \frac{b\ v}{x(x + b)}$$

En el instante inicial ($x = L_1$):

$$|\mathcal E| = 2\times10^{-7}\cdot3\cdot0{,}15\cdot\frac{0{,}08\cdot0{,}05}{0{,}12\cdot0{,}20}\ \text{V} = 1{,}5\times10^{-8}\ \text{V}$$

**Paso 4 — Ítem c.** $I = \mathcal E/R = 5\times10^{-9}$ A (en el instante inicial). Sentido: a la derecha del hilo (corriente hacia arriba) el campo es **entrante**; al alejarse, el flujo entrante **disminuye**. La corriente inducida lo refuerza: sentido **horario**.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Hilo vertical. A su derecha, en el mismo plano, una espira rectangular. Su lado cercano está a $L_1 = 12$ cm del hilo, el lejano a $L_2 = 20$ cm, y los lados paralelos al hilo miden $L_3 = 15$ cm.
- **a)** La corriente del hilo oscila, $I(t) = 3\ \mathrm{sen}\ (5\pi t)$, y la espira está quieta: fem en la espira.
- **b)** La corriente es fija, 3 A, pero la espira se aleja del hilo a 5 cm/s: fem en el instante inicial.
- **c)** Para el caso b), con una espira de 3 Ω: corriente y su sentido (horario o antihorario).

**La idea, desde cero.** Igual que en el tipo anterior, un flujo que cambia induce una fem. La diferencia es que el campo del hilo no es el mismo en toda la espira: es más fuerte cerca del hilo. Por eso el flujo no es "$B$ por el área" sino una integral. El flujo puede cambiar de dos formas:

- cambia la corriente del hilo, y con ella el campo;
- la espira se aleja del hilo y pasa a una zona de campo más débil.

**La idea, aplicada a este ejercicio.**

El hilo produce a su derecha un campo entrante, más fuerte cerca del hilo (a 12 cm) que lejos (a 20 cm). Para el flujo se corta la espira en franjas verticales muy finas, en cada una de las cuales el campo es parejo. Sumar (integrar) las franjas da un logaritmo.

- **a)** Si la corriente oscila, el campo y el flujo oscilan con ella, y la fem es la derivada.
- **b)** Si la espira se aleja, pasa a zonas de campo más débil, el flujo baja y también hay fem.
- **c)** Lenz: el flujo entrante baja, así que la corriente inducida trata de "reponerlo" generando campo entrante dentro de la espira. Eso es sentido horario.

La espira va de $x = L_1$ a $x = L_2$, con lado paralelo $L_3$.

**Paso 1 — Flujo φ** (atajo: $\phi = \dfrac{\mu_0 Ic}{2\pi}\ln\dfrac{x_2}{x_1}$). El **flujo** mide cuánto campo atraviesa la superficie de la espira: si el campo fuera uniforme y perpendicular, sería campo por área. El campo del hilo a distancia $x$ es $B(x) = \dfrac{\mu_0 I}{2\pi x}$ (Ampère sobre una circunferencia de radio $x$: $B\cdot2\pi x = \mu_0 I$) y es perpendicular al plano de la espira. No es uniforme, pero es constante a lo largo de cada franja paralela al hilo. Se toma como elemento de área una franja de largo $L_3$ y ancho $dx$, $dA = L_3\ dx$, y la integral de superficie queda simple:

$$\phi = \iint\vec B\cdot d\vec A = \int_{L_1}^{L_2}\frac{\mu_0 I}{2\pi x}\ L_3\ dx = \frac{\mu_0 IL_3}{2\pi}\ln\frac{L_2}{L_1}$$

#### Ítem a)

**Paso 2 — Flujo en función del tiempo.** La espira está quieta, así que solo varía $I(t) = I_0\ \mathrm{sen}\ (\omega t)$:

$$\phi(t) = \frac{\mu_0L_3}{2\pi}\ln\frac{L_2}{L_1}\ I_0\ \mathrm{sen}\ (\omega t) = 2\times10^{-7}\cdot0{,}15\cdot\ln\frac{20}{12}\cdot3\ \mathrm{sen}\ (5\pi t)\ \text{Wb} = 4{,}6\times10^{-8}\ \mathrm{sen}\ (5\pi t)\ \text{Wb}$$

**Paso 3 — Fem.** Faraday, $\lvert\mathcal E\rvert = \left\lvert\dfrac{d\phi}{dt}\right\rvert$, con la geometría fija y $\dfrac{dI}{dt} = I_0\omega\cos(\omega t)$:

$$\lvert\mathcal E\rvert = \frac{\mu_0L_3}{2\pi}\ln\frac{L_2}{L_1}\ I_0\omega\cos(\omega t) = 2\times10^{-7}\cdot0{,}15\cdot0{,}511\cdot3\cdot5\pi\cos(5\pi t)\ \text{V} = 7{,}2\times10^{-7}\cos(5\pi t)\ \text{V}$$

#### Ítem b)

**Paso 4 — Flujo y fem con la espira en movimiento.** Ahora $I = I_0$ fija y se mueve la espira. Con $b = L_2 - L_1 = 0{,}08$ m y $x(t) = L_1 + vt$ (posición del lado cercano), el flujo es la misma integral del Paso 1, entre $x$ y $x + b$. Por Faraday, la fem es su derivada, que se saca con la regla de la cadena, usando $\dfrac{d}{dt}\ln\dfrac{x + b}{x} = \left(\dfrac{1}{x + b} - \dfrac1x\right)\dfrac{dx}{dt}$:

$$\phi = \frac{\mu_0 I_0L_3}{2\pi}\ln\frac{x + b}{x} \quad\Rightarrow\quad \lvert\mathcal E\rvert = \frac{\mu_0 I_0L_3}{2\pi}\left(\frac{1}{x} - \frac{1}{x + b}\right)v = \frac{\mu_0 I_0L_3}{2\pi}\ \frac{bv}{x(x + b)}$$

En $t = 0$: $\lvert\mathcal E\rvert = 2\times10^{-7}\cdot3\cdot0{,}15\cdot\dfrac{0{,}08\cdot0{,}05}{0{,}12\cdot0{,}20}\ \text{V} = 1{,}5\times10^{-8}$ V.

#### Ítem c)

**Paso 5 — Corriente y sentido.** $I = \mathcal E/R = 5\times10^{-9}$ A. Sentido: a la derecha del hilo (corriente hacia arriba) el campo es entrante; al alejarse, el flujo entrante disminuye; la corriente inducida lo refuerza → **horario**.

</details>

</details>

**Respuesta:**

- a) $\mathcal E(t) = 7{,}2\times10^{-7}\cos(5\pi t)$ V (en módulo)
- b) $\mathcal E(t) = \dfrac{\mu_0 I_0L_3}{2\pi}\dfrac{bv}{x(x + b)}$ con $x = L_1 + vt$; inicialmente $1{,}5\times10^{-8}$ V
- c) $I = 5\times10^{-9}$ A (inicial), en sentido horario.

</details>

---

### Ejercicio 4

**a)** Un circuito RLC serie con generador de alterna y resistencia R=3Ω opera a una frecuencia por debajo de la de resonancia. La corriente eficaz es 2 A, con una potencia aparente de 20 VA. Entonces, si la reactancia inductiva es de 6Ω, determine la reactancia capacitiva. **b)** ¿Se puede resolver el ítem anterior suponiendo que el circuito opera a una frecuencia por encima de la de resonancia? En caso afirmativo, hágalo. En caso negativo, justifique.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Impedancia.** $S = I_{EF}^2Z$, así que $Z = \dfrac{S}{I_{EF}^2} = \dfrac{20}{4} = 5\ \Omega$.

**Paso 2 — Reactancia neta.** $|X_L - X_C| = \sqrt{Z^2 - R^2} = \sqrt{25 - 9} = 4\ \Omega$.

**Paso 3 — Ítem a.** Por debajo de la resonancia es capacitivo ($X_C > X_L$):

$$X_C = X_L + 4\ \Omega = 10\ \Omega$$

**Paso 4 — Ítem b.** Por encima es inductivo ($X_L > X_C$): $X_C = X_L - 4\ \Omega = 2\ \Omega$. Es posible, porque el resultado es positivo.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Un RLC serie con $R = 3\ \Omega$ que trabaja por debajo de la resonancia. Corriente eficaz 2 A, potencia aparente 20 VA, $X_L = 6\ \Omega$.
- **a)** La reactancia capacitiva. **b)** Si se podría resolver suponiendo que trabaja por encima de la resonancia.

**La idea, desde cero.** En serie, $R$ y la reactancia neta $X_L - X_C$ son los catetos de un triángulo rectángulo cuya hipotenusa es la impedancia $Z$. $X_L = \omega L$ crece con la frecuencia y $X_C = 1/\omega C$ baja. En la resonancia son iguales; por debajo manda el capacitor ($X_C > X_L$, capacitivo) y por encima la bobina ($X_L > X_C$, inductivo). La potencia aparente es $S = V_{EF}I_{EF}$.

**Resolución explicada.**

**Paso 1 — Impedancia.** Con $V_{EF} = ZI_{EF}$, la aparente queda $S = ZI_{EF}^2$:

$$Z = \frac{S}{I_{EF}^2} = \frac{20}{4}\ \Omega = 5\ \Omega$$

**Paso 2 — Reactancia neta.** Pitágoras en el triángulo: $\lvert X_L - X_C\rvert = \sqrt{Z^2 - R^2} = \sqrt{25 - 9} = 4\ \Omega$.

**Paso 3 — Ítem a.** Por debajo de la resonancia gana el capacitor: $X_C - X_L = 4\ \Omega$, así que $X_C = 6 + 4 = 10\ \Omega$.

**Paso 4 — Ítem b.** Por encima gana la bobina: $X_L - X_C = 4\ \Omega$, así que $X_C = 6 - 4 = 2\ \Omega$. Es positivo, así que es posible.

</details>

</details>

**Respuesta:** a) $X_C = 10\ \Omega$; b) sí: $X_C = 2\ \Omega$

</details>

---

### Ejercicio 5

Considere las siguientes tres afirmaciones:

**Afirmación 1:** Por encima de la frecuencia de resonancia, un circuito RLC serie con generador de alterna es capacitivo.

**Afirmación 2:** Dado un circuito RLC serie con generador de alterna, si el circuito es inductivo, entonces aumentando progresivamente el valor de C podemos llegar a tornarlo capacitivo.

**Afirmación 3:** Una bobina con resistencia interna se conecta con un generador de alterna, obteniéndose un factor de potencia menor a 0,9 a una cierta frecuencia. Entonces, existen exactamente dos valores posibles de capacitancia C que pueden ser agregadas en serie al circuito, de modo de llevar el factor de potencia hasta 0,9.

**Indique cuál de las siguientes opciones es la correcta:**

- a) Solo una de las afirmaciones es verdadera.
- b) Solo una de las afirmaciones es falsa
- c) Todas las afirmaciones son verdaderas.
- d) Todas las afirmaciones son falsas.
- e) La verdad o falsedad de las afirmaciones depende del valor de la resistencia conectada al circuito.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Afirmación 1 — falsa.** Por encima de la resonancia, $X_L > X_C$: el circuito es **inductivo**.

**Afirmación 2 — falsa.** Si es inductivo, $X_L > X_C$. Aumentar $C$ **disminuye** $X_C = 1/(\omega C)$, así que el circuito se vuelve **más** inductivo, nunca capacitivo. (Habría que **disminuir** $C$.)

**Afirmación 3 — verdadera.** Con la bobina sola, $\cos\phi = R/\sqrt{R^2 + X_L^2} < 0{,}9$, es decir $X_L > R\tan(\arccos0{,}9) = 0{,}484R$. Para llegar a FP = 0,9 hace falta $|X_L - X_C| = 0{,}484R$:

$$X_C = X_L - 0{,}484R \qquad\text{o}\qquad X_C = X_L + 0{,}484R$$

Ambas son positivas (porque $X_L > 0{,}484R$): hay exactamente **dos** capacitores posibles.

Hay una sola afirmación verdadera.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Hay tres afirmaciones y hay que decidir cuáles son verdaderas:
  - **1:** si un RLC es capacitivo por encima de la resonancia;
  - **2:** si aumentar C puede volver capacitivo a un circuito inductivo;
  - **3:** si hay exactamente dos capacitores que llevan a 0,9 el factor de potencia de una bobina.

**La idea, desde cero.** Este tipo no tiene cuentas: hay que razonar cómo cambia la impedancia cuando cambian la frecuencia o el capacitor.

- La **bobina** se opone más a las frecuencias altas, porque la corriente cambia más rápido.
- El **capacitor** se opone más a las frecuencias bajas, porque tiene tiempo de cargarse y frenar la corriente. También se opone más cuanto más chico es.
- Por debajo de la resonancia manda el capacitor; por encima, la bobina.

**La idea, aplicada a este ejercicio.**

- **Afirmación 1.** Por encima de la resonancia la frecuencia es alta: la bobina se opone mucho y el capacitor poco, así que manda la bobina.
- **Afirmación 2.** Aumentar C hace que el capacitor se oponga menos, porque un capacitor grande casi no llega a llenarse. El circuito se vuelve más inductivo, no menos.
- **Afirmación 3.** Es el tipo 17: si la bobina sola tiene un factor de potencia peor que 0,9, hay dos capacitores que lo llevan a 0,9, uno que compensa poco y otro que compensa de más.

Todo sale de la parte imaginaria de $Z$, $X(\omega, C) = \omega L - \dfrac{1}{\omega C}$, que es positiva para un circuito inductivo y negativa para uno capacitivo.

- **1 — Falsa.** $X$ es creciente en $\omega$ (derivada $L + \dfrac{1}{\omega^2C} > 0$) y vale 0 en $\omega_0$. Entonces por encima de la resonancia $X > 0$: inductivo.
- **2 — Falsa.** $\dfrac{\partial X}{\partial C} = \dfrac{1}{\omega C^2} > 0$: aumentar C **aumenta** $X$ (achica $X_C$) y lo vuelve todavía más inductivo. Habría que **disminuir** C.
- **3 — Verdadera.** El factor de potencia es $\cos\varphi = R/\sqrt{R^2 + X^2}$, así que $\cos\varphi = 0{,}9$ equivale a $\lvert X\rvert = R\tan(\arccos0{,}9) = 0{,}484R$. La bobina sola tiene $X = X_L$; si su $\cos\varphi < 0{,}9$, entonces $X_L > 0{,}484R$. Con el capacitor, $X = X_L - X_C = \pm0{,}484R$ da $X_C = X_L\mp0{,}484R$, y las dos son positivas: hay exactamente dos valores de C.

Respuesta: **solo una es verdadera**.

</details>

</details>

**Respuesta:** a) Solo una de las afirmaciones es verdadera (la 3).

</details>
