# 2º Recuperatorio del 2º Parcial — 18/02/2022

[Enunciado original (PDF)](Aula%20Virtual/2022-02-18%20-%202do%20Recuperatorio%202do%20Parcial.pdf) · Temas: espiras, fuerza magnética, fem de movimiento, autoinductancia, corriente alterna.

Cada ejercicio tiene un botón **Solución** con la respuesta y, adentro, un botón **Solución paso a paso** con la resolución corta (fórmulas y cuentas). Dentro de ese está **Solución paso a paso desde 0**, que traduce el enunciado, explica la teoría desde cero y deduce cada fórmula. No hay resolución oficial de este examen en el aula virtual: las soluciones son propias.

Volver al [índice de parciales](README.md).

**DATO:** μ<sub>0</sub>=4π x 10<sup>-7</sup> Tm/A.

---

### Ejercicio 1

Una espira rectangular de lados L y 4L transporta una corriente de intensidad 1,5 A. **a)** Si L=2 cm, determine la intensidad del campo magnético en el centro de la espira. **b)** Una carga q=40 μC pasa por el centro de la espira con velocidad paralela al plano de la misma y de módulo 4 x 10<sup>5</sup> m/s. Determine el módulo de la fuerza sobre la carga.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Campo en el centro de un rectángulo de lados $a$ y $b$.** Sumando los cuatro lados con la fórmula del hilo finito en la mediatriz:

- Los lados de longitud $b$ están a $a/2$: $B = \dfrac{\mu_0I}{4\pi(a/2)}\cdot\dfrac{2(b/2)}{\sqrt{(a/2)^2 + (b/2)^2}}$ cada uno.
- Lo análogo vale para los otros dos lados.

Sumando todo:

$$B = \frac{2\mu_0I\sqrt{a^2 + b^2}}{\pi\ a\ b}$$

**Paso 2 — Cálculo** con $a = 2$ cm y $b = 8$ cm:

$$B = \frac{2\cdot4\pi\times10^{-7}\cdot1{,}5\cdot\sqrt{0{,}02^2 + 0{,}08^2}}{\pi\cdot0{,}02\cdot0{,}08}\ \text{T} = \frac{9{,}90\times10^{-8}}{1{,}6\times10^{-3}}\ \text{T} = 61{,}8\ \mu\text{T}$$

**Paso 3 — Fuerza (ítem b).** El campo en el centro es perpendicular al plano de la espira y la velocidad es paralela al plano: $\vec v\perp\vec B$.

$$F = qvB = 40\times10^{-6}\cdot4\times10^5\cdot61{,}8\times10^{-6}\ \text{N} = 9{,}9\times10^{-4}\ \text{N}$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Una espira rectangular de lados $L = 2$ cm y $4L = 8$ cm con 1,5 A.
- **a)** El campo en su centro. **b)** La fuerza sobre una carga de 40 μC que pasa por el centro a $4\times10^5$ m/s, moviéndose paralela al plano de la espira.

**La idea, desde cero.** Por **Biot-Savart**, cada pedacito de cable aporta $d\vec B = \frac{\mu_0 I}{4\pi}\frac{d\vec l\times\hat r}{r^2}$. En el centro de una espira todos los aportes son perpendiculares al plano y van en el mismo sentido: se suman. El rectángulo son cuatro tramos rectos. Una carga que se mueve en un campo siente la **fuerza de Lorentz** $\vec F = q\ \vec v\times\vec B$, de módulo $qvB\ \mathrm{sen}\ \theta$.

**Resolución explicada.**

**Deducción del campo de un tramo recto** (atajo: $\frac{\mu_0 I}{4\pi y}\frac{\ell}{\sqrt{(\ell/2)^2 + y^2}}$). Tramo sobre el eje $x$ de $-\ell/2$ a $\ell/2$, punto a distancia $y$ en la mediatriz. Un elemento aporta $\frac{\mu_0 I}{4\pi}\frac{y\ dx}{(x^2 + y^2)^{3/2}}$, y con $x = y\tan u$:

$$B_{lado} = \frac{\mu_0 I}{4\pi y}\left[\frac{x}{\sqrt{x^2 + y^2}}\right]_{-\ell/2}^{\ell/2} = \frac{\mu_0 I}{4\pi y}\cdot\frac{\ell}{\sqrt{(\ell/2)^2 + y^2}}$$

**Paso 1 — Geometría.** Desde el centro, la semidiagonal es $\sqrt{0{,}01^2 + 0{,}04^2} = 0{,}0412$ m, que es la raíz para los cuatro lados.

**Paso 2 — Lados largos** ($\ell = 0{,}08$ m, a $y = 0{,}01$ m):

$$B_{largo} = \frac{10^{-7}\cdot1{,}5}{0{,}01}\cdot\frac{0{,}08}{0{,}0412}\ \text{T} = 29{,}1\ \mu\text{T}$$

**Paso 3 — Lados cortos** ($\ell = 0{,}02$ m, a $y = 0{,}04$ m):

$$B_{corto} = \frac{10^{-7}\cdot1{,}5}{0{,}04}\cdot\frac{0{,}02}{0{,}0412}\ \text{T} = 1{,}82\ \mu\text{T}$$

**Paso 4 — Suma (ítem a).** $B = 2(29{,}1 + 1{,}82) = 61{,}8\ \mu\text{T}$, perpendicular al plano. (Coincide con el atajo $\frac{2\mu_0 I\sqrt{a^2 + b^2}}{\pi ab}$.)

**Paso 5 — Fuerza (ítem b).** La velocidad es paralela al plano y el campo perpendicular: forman 90°, $\mathrm{sen}\ 90^\circ = 1$:

$$F = qvB = 40\times10^{-6}\cdot4\times10^5\cdot61{,}8\times10^{-6}\ \text{N} = 9{,}9\times10^{-4}\ \text{N}$$

</details>

</details>

**Respuesta:** a) $B = 61{,}8\ \mu\text{T}$; b) $F \approx 9{,}9\times10^{-4}$ N

</details>

---

### Ejercicio 2

Una carga puntual q=-14 μC se encuentra pasando por el punto (0; 0; 5 cm) con velocidad **v<sub>0</sub>** = 3 x 10<sup>5</sup> m/s **i**, cuando en t=0 se conecta en la región un campo magnético dependiente de la posición **B**(z) = 0,11 T/m z **j**. Determine el módulo de la velocidad de la carga, en t=0,2 s.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Idea clave.** La fuerza magnética $\vec F = q\vec v\times\vec B$ es **siempre perpendicular a la velocidad**, así que no hace trabajo:

$$dW = \vec F\cdot d\vec r = (q\vec v\times\vec B)\cdot\vec v\ dt = 0$$

**Paso 2 — Conclusión.** La energía cinética, y con ella el **módulo** de la velocidad, se conserva, aunque el campo no sea uniforme y la trayectoria sea complicada. (Solo actúa la fuerza magnética.)

$$|\vec v(0{,}2\ \text{s})| = |\vec v_0| = 3\times10^5\ \text{m/s}$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Una carga de −14 μC pasa por $(0;\ 0;\ 5\ \text{cm})$ a $3\times10^5$ m/s en $x$. En ese instante se enciende un campo que depende de la posición, $\vec B = 0{,}11\ z\ \hat\jmath$ T.
- **Qué piden:** el módulo de la velocidad en $t = 0{,}2$ s.

**La idea, desde cero.** La fuerza magnética sobre una carga es $\vec F = q\ \vec v\times\vec B$. Un producto vectorial es perpendicular a sus dos factores, así que la fuerza es siempre perpendicular a la velocidad: cambia la dirección del movimiento, pero no su rapidez. Una fuerza que empuja de costado no hace trabajo.

**Resolución explicada.**

**Paso 1 — Trabajo de la fuerza magnética.** En un tiempo $dt$ la carga se desplaza $d\vec r = \vec v\ dt$, y el trabajo es

$$dW = \vec F\cdot d\vec r = (q\ \vec v\times\vec B)\cdot\vec v\ dt = 0$$

porque $\vec v\times\vec B$ es perpendicular a $\vec v$.

**Paso 2 — Energía cinética.** Por el teorema del trabajo y la energía, $\Delta E_c = W = 0$. La energía cinética $\tfrac12mv^2$ no cambia, y por lo tanto el módulo de la velocidad tampoco.

**Paso 3 — Conclusión.** No importa que el campo varíe con la posición ni que la trayectoria sea complicada: si solo actúa la fuerza magnética, $\lvert\vec v(0{,}2\ \text{s})\rvert = 3\times10^5$ m/s.

</details>

</details>

**Respuesta:** $|\vec v| = 3\times10^5$ m/s (la fuerza magnética no cambia el módulo de la velocidad).

</details>

---

### Ejercicio 3

La barra conductora de la figura, de longitud 30 cm, se mueve con velocidad constante **v** de módulo 40 m/s y paralela al hilo infinito que transporta una corriente I=10 A. La distancia entre el hilo y el extremo 1 de la barra es de 9 cm. Calcule V<sub>2</sub>-V<sub>1</sub>.

![Figura del ejercicio 3](img/2022-02-18-ej3.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Ejes.** Hilo vertical con la corriente hacia arriba ($+\hat y$). La barra es perpendicular a él y va desde $x = d = 9$ cm (extremo 1) hasta $x = d + \ell = 39$ cm (extremo 2). La velocidad es hacia abajo ($-\hat y$).

**Paso 1 — Campo.** A la derecha del hilo: $\vec B = \dfrac{\mu_0I}{2\pi x}(-\hat z)$ (entrante).

**Paso 2 — $\vec v\times\vec B$.**

$$\vec v\times\vec B = (-v\ \hat y)\times\left(-\frac{\mu_0I}{2\pi x}\hat z\right) = \frac{\mu_0Iv}{2\pi x}\ \hat x$$

Empuja las cargas positivas hacia el extremo 2.

**Paso 3 — Fem de movimiento.**

$$V_2 - V_1 = \int_1^2(\vec v\times\vec B)\cdot d\vec\ell = \frac{\mu_0Iv}{2\pi}\int_d^{d+\ell}\frac{dx}{x} = \frac{\mu_0Iv}{2\pi}\ln\left(1 + \frac\ell d\right)$$

**Paso 4 — Cálculo.**

$$V_2 - V_1 = 2\times10^{-7}\cdot10\cdot40\cdot\ln\left(\frac{39}{9}\right)\ \text{V} = 8\times10^{-5}\cdot1{,}466\ \text{V} = 1{,}17\times10^{-4}\ \text{V}$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Una barra de 30 cm, perpendicular a un hilo con 10 A, con el extremo 1 a 9 cm del hilo. La barra se mueve paralela al hilo a 40 m/s.
- **Qué piden:** la diferencia de potencial $V_2 - V_1$ entre los extremos.

**La idea, desde cero.** Cuando un conductor se mueve en un campo magnético, sus cargas libres se mueven con él y sienten $q\ \vec v\times\vec B$, que las empuja a lo largo del conductor. Se acumulan en un extremo hasta que el campo eléctrico que forman las frena: aparece una diferencia de potencial, la **fem de movimiento**, $\mathcal E = \int(\vec v\times\vec B)\cdot d\vec\ell$. Acá el campo del hilo, $\frac{\mu_0 I}{2\pi x}$, es más fuerte cerca del hilo, así que hay que integrar a lo largo de la barra.

**Resolución explicada.**

**Paso 1 — Ejes.** Hilo vertical con la corriente hacia $+\hat y$. La barra va de $x = 9$ cm (extremo 1) a $x = 39$ cm (extremo 2) y se mueve hacia $-\hat y$.

**Paso 2 — Campo.** Ampère da $B = \frac{\mu_0 I}{2\pi x}$. A la derecha del hilo, con la corriente hacia arriba, es entrante: $\vec B = -\frac{\mu_0 I}{2\pi x}\hat z$.

**Paso 3 — Fuerza por unidad de carga.** Con $\hat y\times\hat z = \hat x$:

$$\vec v\times\vec B = (-v\hat y)\times\left(-\frac{\mu_0 I}{2\pi x}\hat z\right) = \frac{\mu_0 Iv}{2\pi x}\ \hat x$$

Empuja las cargas positivas hacia el extremo 2, que queda a mayor potencial.

**Paso 4 — Integrar a lo largo de la barra.** $d\vec\ell = dx\ \hat x$:

$$V_2 - V_1 = \int_d^{d + \ell}\frac{\mu_0 Iv}{2\pi x}\ dx = \frac{\mu_0 Iv}{2\pi}\ln\frac{d + \ell}{d}$$

**Paso 5 — Números.**

$$V_2 - V_1 = 2\times10^{-7}\cdot10\cdot40\cdot\ln\frac{39}{9}\ \text{V} = 1{,}17\times10^{-4}\ \text{V}$$

</details>

</details>

**Respuesta:** $V_2 - V_1 = \dfrac{\mu_0Iv}{2\pi}\ln\left(1 + \dfrac\ell d\right) \approx 117\ \mu\text{V}$ (el extremo 2 está a mayor potencial).

</details>

---

### Ejercicio 4

Por una bobina de 3 cm de radio y 70 cm de longitud, que tiene arrolladas 3000 vueltas de alambre, circula una corriente I(t)=3 A sen(200 1/s t). Calcule: **a)** el valor del coeficiente de autoinducción L de la bobina; **b)** la fem autoinducida en función del tiempo.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Autoinductancia (ítem a).** Como la bobina es larga frente a su radio, se usa la fórmula del solenoide:

$$L = \mu_0\frac{N^2}{\ell}\pi r^2 = 4\pi\times10^{-7}\cdot\frac{3000^2}{0{,}7}\cdot\pi\cdot(0{,}03)^2\ \text{H} = 45{,}7\ \text{mH}$$

**Paso 2 — Fem (ítem b).**

$$\mathcal E(t) = -L\frac{dI}{dt} = -L\cdot3\cdot200\cos(200t) = -0{,}0457\cdot600\cos(200t)\ \text{V} = -27{,}4\cos(200\ \text{s}^{-1}t)\ \text{V}$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Una bobina de radio 3 cm, largo 70 cm y 3000 vueltas, con $I(t) = 3\ \mathrm{sen}(200t)$ A.
- **a)** Su coeficiente de autoinducción. **b)** La fem autoinducida en función del tiempo.

**La idea, desde cero.** La corriente de una bobina produce campo, y ese campo atraviesa sus propias vueltas. La **autoinductancia** es el flujo propio total por ampere, $N\phi = LI$. Si la corriente cambia, el flujo propio cambia y, por **Faraday**, aparece una fem $\mathcal E = -\frac{d(N\phi)}{dt} = -L\frac{dI}{dt}$, que se opone al cambio.

**Resolución explicada.**

**Deducción de L del solenoide** (atajo: $L = \mu_0\frac{N^2}{\ell}\pi r^2$). Ampère con un rectángulo con un lado adentro da $B = \mu_0\frac N\ell I$. Cada vuelta tiene flujo $B\pi r^2$, y las $N$ vueltas, $N\phi = \mu_0\frac{N^2}{\ell}\pi r^2I$. Dividiendo por $I$ sale $L$.

**Paso 1 — L (ítem a).** La bobina es larga frente a su radio (70 cm contra 3 cm), así que vale la fórmula:

$$L = 4\pi\times10^{-7}\cdot\frac{3000^2}{0{,}7}\cdot\pi\cdot0{,}03^2\ \text{H} = 45{,}7\ \text{mH}$$

**Paso 2 — Flujo propio.** $N\phi = LI(t) = 0{,}0457\cdot3\ \mathrm{sen}(200t)$ Wb.

**Paso 3 — Fem (ítem b).** Faraday, con $\frac{d}{dt}\mathrm{sen}(200t) = 200\cos(200t)$:

$$\mathcal E = -L\frac{dI}{dt} = -0{,}0457\cdot600\cos(200t)\ \text{V} = -27{,}4\cos(200t)\ \text{V}$$

</details>

</details>

**Respuesta:** a) $L = 45{,}7$ mH; b) $\mathcal E(t) = -27{,}4\cos(200\ \text{s}^{-1}t)$ V

</details>

---

### Ejercicio 5

La potencia activa que entrega un circuito RLC serie es de 70 W, con un factor de potencia 0,82. El circuito trabaja a 60 Hz y resuena a 45 Hz. La corriente de pico es de 2 A. **a)** Justifique si el circuito es capacitivo o inductivo. **b)** Calcule los valores de R, L y C. **c)** Determine las potencias aparente y reactiva.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Ítem a.** Trabaja **por encima** de la resonancia (60 > 45 Hz), así que $X_L > X_C$: **inductivo**.

**Paso 2 — R.** $P = \tfrac12I_0^2R$, de donde $R = \dfrac{2P}{I_0^2} = \dfrac{140}{4} = 35\ \Omega$.

**Paso 3 — L y C.** $\phi = \arccos0{,}82 = 34{,}9^\circ$ y $X = R\tan\phi = 24{,}4\ \Omega$. Con $X = \omega L\left(1 - \dfrac{f_R^2}{f^2}\right)$:

$$L = \frac{R\tan\phi}{\omega\left(1 - (f_R/f)^2\right)} = \frac{24{,}4}{376{,}99\cdot0{,}4375}\ \text{H} = 0{,}148\ \text{H} \qquad C = \frac{1}{(2\pi\cdot45)^2L} = 84{,}5\ \mu\text{F}$$

**Paso 4 — Potencias (ítem c).**

$$S = \frac{P}{\cos\phi} = \frac{70}{0{,}82}\ \text{VA} = 85{,}4\ \text{VA} \qquad Q = S\mathrm{sen}\ \phi = 85{,}4\cdot0{,}572\ \text{VAR} = 48{,}9\ \text{VAR}$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Un RLC serie entrega 70 W con factor de potencia 0,82. Trabaja a 60 Hz y resuena a 45 Hz. Corriente de pico 2 A.
- **a)** Si es capacitivo o inductivo. **b)** R, L y C. **c)** Las potencias aparente y reactiva.

**La idea, desde cero.** $X_L = \omega L$ crece con la frecuencia y $X_C = 1/\omega C$ baja; en la resonancia son iguales. En serie, $R$ y $X = X_L - X_C$ son catetos del triángulo de impedancias, con $\cos\varphi = R/Z$ y $\tan\varphi = X/R$. Solo la resistencia consume potencia: $P = \tfrac12I_0^2R$ con valores de pico. Las potencias aparente, activa y reactiva forman otro triángulo: $P = S\cos\varphi$, $Q = S\ \mathrm{sen}\ \varphi$.

**Resolución explicada.**

**Deducción de la reactancia con la resonancia como dato** (atajo: $X = \omega L(1 - \omega_R^2/\omega^2)$). La resonancia da $\frac1C = \omega_R^2L$, y entonces $X = \omega L - \frac{1}{\omega C} = \omega L - \frac{\omega_R^2L}{\omega} = \omega L\left(1 - \frac{\omega_R^2}{\omega^2}\right)$.

**Paso 1 — Ítem a.** Trabaja a 60 Hz, por encima de la resonancia (45 Hz): $X_L$ ya superó a $X_C$, inductivo.

**Paso 2 — R.** $R = \frac{2P}{I_0^2} = \frac{140}{4} = 35\ \Omega$.

**Paso 3 — Reactancia neta.** $\varphi = \arccos0{,}82 = 34{,}9^\circ$, $X = R\tan\varphi = 35\cdot0{,}698 = 24{,}4\ \Omega$.

**Paso 4 — L y C.** Con $\omega = 2\pi\cdot60 = 376{,}99$ rad/s y $(45/60)^2 = 0{,}5625$:

$$L = \frac{24{,}4}{376{,}99\cdot0{,}4375}\ \text{H} = 0{,}148\ \text{H} \qquad C = \frac{1}{(2\pi\cdot45)^2\cdot0{,}148}\ \text{F} = 84{,}5\ \mu\text{F}$$

**Paso 5 — Potencias (ítem c).**

$$S = \frac{P}{\cos\varphi} = \frac{70}{0{,}82}\ \text{VA} = 85{,}4\ \text{VA} \qquad Q = S\ \mathrm{sen}\ \varphi = 48{,}9\ \text{VAR}$$

y se verifica $S^2 = P^2 + Q^2$.

</details>

</details>

**Respuesta:** a) inductivo; b) $R = 35\ \Omega$, $L \approx 0{,}148$ H, $C \approx 84{,}5\ \mu\text{F}$; c) $S \approx 85{,}4$ VA, $Q \approx 48{,}9$ VAR

</details>
