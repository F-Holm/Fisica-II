# 2º Recuperatorio del 1er Parcial — 12/02/2021

[Enunciado original (PDF)](Aula%20Virtual/2021-02-12%20-%202do%20Recuperatorio%201er%20Parcial.pdf) · [Resolución del profesor (PDF)](Aula%20Virtual/2021-02-12%20-%202do%20Recuperatorio%201er%20Parcial%20-%20Resoluci%C3%B3n.pdf) · Temas: circuitos de continua, Gauss y potencial, hilos cargados, conducción del calor.

Cada ejercicio tiene un botón **Solución** con la respuesta y, adentro, un botón **Solución paso a paso** con la resolución corta (fórmulas y cuentas). Dentro de ese está **Solución paso a paso desde 0**, que traduce el enunciado, explica la teoría desde cero y deduce cada fórmula. No hay resolución oficial de este examen en el aula virtual: las soluciones son propias.

Volver al [índice de parciales](README.md).

---

### Ejercicio 1

Considere el circuito de la figura. **a)** Sabiendo que V=15 V, R<sub>2</sub>=2R<sub>1</sub> y la lectura del amperímetro es 1 A, calcule R<sub>1</sub>. **b)** ¿Qué potencia entrega la fuente?

![Figura del ejercicio 1](img/2021-02-12-ej1.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Estructura.** Después de la R₁ horizontal (en serie con la fuente) hay un nodo. De ahí van a la línea inferior: la R₁ vertical, y el paralelo (R₁ superior ∥ R₂ con amperímetro) que vuelve por la derecha. Las **tres resistencias** (R₁, R₁ y R₂) están entre los mismos dos nodos: **en paralelo**, con la misma tensión $V_p$.

**Paso 2 — Corrientes del paralelo.** Por R₂ pasa 1 A, así que $V_p = R_2\cdot1\ \text{A} = 2R_1\cdot1\ \text{A}$. Por cada R₁ pasa $V_p/R_1 = 2$ A. La corriente total es $I = 2 + 2 + 1 = 5$ A.

**Paso 3 — Malla.** $V = R_1I + V_p$:

$$15\ \text{V} = R_1\cdot5\ \text{A} + 2R_1\cdot1\ \text{A} = 7R_1\ \text{A} \quad\Rightarrow\quad R_1 = \frac{15}{7}\ \Omega$$

(Equivalentemente: $R_{eq} = R_1 + (1/R_1 + 1/R_1 + 1/2R_1)^{-1} = \tfrac75R_1 = V/I$.)

**Paso 4 — Potencia (ítem b).** $P = VI = 15\cdot5 = 75$ W.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Un circuito de 15 V con una $R_1$ en serie con la fuente y, después, tres resistencias ($R_1$, $R_1$ y $R_2 = 2R_1$) entre los mismos dos nodos. Por $R_2$ pasa 1 A (lo marca el amperímetro).
- **a)** $R_1$. **b)** La potencia de la fuente.

**La idea, desde cero.** Resistencias conectadas entre los mismos dos nodos están en **paralelo**: tienen la misma tensión, y por cada una pasa $\frac{V}{R}$ (**ley de Ohm**). La corriente total es la suma (**ley de nodos**). La **ley de mallas** dice que la tensión de la fuente es la suma de lo que cae en serie. La potencia de la fuente es $P = VI$.

**Resolución explicada.**

**Paso 1 — Tensión del paralelo.** Por $R_2$ pasa 1 A: $V_p = 2R_1\cdot1$.

**Paso 2 — Corrientes.** Cada $R_1$ del paralelo tiene la misma tensión y la mitad de resistencia: lleva el doble, 2 A. Total: $2 + 2 + 1 = 5$ A.

**Paso 3 — Malla (ítem a).** $15 = R_1\cdot5 + 2R_1 = 7R_1$, así que $R_1 = \frac{15}{7} = 2{,}14$ Ω.

**Paso 4 — Potencia (ítem b).** $P = 15\cdot5 = 75$ W.

</details>

</details>

**Respuesta:** a) $R_1 = 15/7\ \Omega = 2{,}14\ \Omega$; b) $P = 75$ W

</details>

---

### Ejercicio 2

Una esfera de radio R tiene densidad de carga en volumen uniforme. **a)** Sabiendo que en un punto a distancia R/2 del centro de la esfera el módulo del campo eléctrico es 8 V/m, determine el módulo del campo en un punto a distancia 2R del centro. **b)** Sabiendo que la diferencia de potencial entre un punto a distancia 2R del centro y un punto a distancia 3R del centro es de 1 V, calcule R. **c)** ¿Qué trabajo realiza el campo cuando una carga q=5 μC se desplaza desde un punto a distancia 3R del centro de la esfera hasta otro a distancia 4R del centro?

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Campo por Gauss** (esfera concéntrica de radio $r$):

$$\vec E = \frac{\rho r}{3\varepsilon_0}\hat r\ (r < R) \qquad \vec E = \frac{\rho R^3}{3\varepsilon_0r^2}\hat r\ (r > R)$$

**Paso 2 — Ítem a.** En $r = R/2$: $\dfrac{\rho R}{6\varepsilon_0} = 8$ V/m, de donde $\dfrac{\rho R}{\varepsilon_0} = 48$ V/m. En $r = 2R$:

$$E(2R) = \frac{\rho R^3}{3\varepsilon_0\cdot4R^2} = \frac{\rho R}{12\varepsilon_0} = \frac{48}{12}\ \tfrac{\text{V}}{\text{m}} = 4\ \tfrac{\text{V}}{\text{m}}$$

**Paso 3 — Ítem b.** Integrando el campo exterior entre $2R$ y $3R$:

$$|\Delta V| = \frac{\rho R^3}{3\varepsilon_0}\left(\frac{1}{2R} - \frac{1}{3R}\right) = \frac{\rho R^2}{18\varepsilon_0} = \frac{\rho R}{\varepsilon_0}\cdot\frac{R}{18}$$

$$1\ \text{V} = 48\ \tfrac{\text{V}}{\text{m}}\cdot\frac{R}{18} \quad\Rightarrow\quad R = \frac{18}{48}\ \text{m} = 0{,}375\ \text{m}$$

**Paso 4 — Ítem c.** $W = -q\ [V(4R) - V(3R)]$, con

$$V(4R) - V(3R) = -\frac{\rho R^3}{3\varepsilon_0}\left(\frac{1}{3R} - \frac{1}{4R}\right) = -\frac{\rho R^2}{36\varepsilon_0}$$

$$W = \frac{q\ \rho R^2}{36\varepsilon_0} = 5\times10^{-6}\cdot\frac{48\cdot0{,}375}{36}\ \text{J} = 2{,}5\times10^{-6}\ \text{J}$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Una esfera de radio $R$ con carga uniforme en volumen. A $R/2$ del centro el campo vale 8 V/m.
- **a)** El campo a $2R$. **b)** El radio, sabiendo que entre $2R$ y $3R$ hay 1 V de diferencia. **c)** El trabajo del campo al llevar 5 μC de $3R$ a $4R$.

**La idea, desde cero.** La **ley de Gauss**: el flujo por una superficie cerrada es $\frac{Q_{enc}}{\varepsilon_0}$. Por simetría el campo es radial, y sobre una esfera concéntrica el flujo es $E\cdot4\pi r^2$. Adentro se encierra solo una parte de la carga (la del volumen $\frac43\pi r^3$); afuera, toda. La diferencia de potencial es $\Delta V = -\int E\ dr$ y el trabajo del campo $W = -q\Delta V$.

**Resolución explicada.**

**Paso 1 — Campo adentro.** $Q_{enc} = \rho\frac43\pi r^3$: $E\cdot4\pi r^2 = \frac{\rho\frac43\pi r^3}{\varepsilon_0}$, de donde $E = \frac{\rho r}{3\varepsilon_0}$. Crece con $r$.

**Paso 2 — Campo afuera.** Se encierra toda: $E = \frac{\rho R^3}{3\varepsilon_0r^2}$. Cae como $\frac{1}{r^2}$.

**Paso 3 — Ítem a.** En $R/2$: $\frac{\rho R}{6\varepsilon_0} = 8$, así que $\frac{\rho R}{\varepsilon_0} = 48$ V/m. En $2R$: $\frac{\rho R}{12\varepsilon_0} = 4$ V/m.

**Paso 4 — Ítem b.** Integrando el campo de afuera entre $2R$ y $3R$: $\frac{\rho R^3}{3\varepsilon_0}\left(\frac{1}{2R} - \frac{1}{3R}\right) = \frac{\rho R}{\varepsilon_0}\cdot\frac{R}{18}$. Igualando a 1 V: $R = \frac{18}{48} = 0{,}375$ m.

**Paso 5 — Ítem c.** Entre $3R$ y $4R$ el potencial baja $\frac{\rho R^2}{36\varepsilon_0} = \frac{48\cdot0{,}375}{36} = 0{,}5$ V. $W = -q\Delta V = 5\times10^{-6}\cdot0{,}5 = 2{,}5$ μJ.

</details>

</details>

**Respuesta:** a) $E(2R) = 4$ V/m; b) $R = 37{,}5$ cm; c) $W = 2{,}5\ \mu\text{J}$

</details>

---

### Ejercicio 3

Un hilo finito con densidad de carga uniforme λ<sub>1</sub>=5 μC/m se halla sobre el eje de las X, entre los puntos x<sub>1</sub>=2 cm y x<sub>2</sub>=6 cm. Otro hilo finito, con densidad de carga uniforme λ<sub>2</sub>=-3 μC/m, se halla sobre el eje de las X, entre los puntos x<sub>3</sub>=13 cm y x<sub>4</sub>=19 cm. Determine: **a)** El campo eléctrico en el punto x<sub>5</sub>=9cm. **b)** La fuerza electrostática neta sobre una carga puntual q=-6 μC que se halla en el punto x<sub>5</sub>. **Dato:** k=9 x 10<sup>9</sup> Nm<sup>2</sup>/C<sup>2</sup>.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Campo de un hilo sobre su propio eje.** Integrando $k\lambda\ dx'/(x - x')^2$:

- Para un punto a la **derecha** del hilo ($x > x_b > x_a$): $\vec E = k\lambda\left[\dfrac{1}{x - x_b} - \dfrac{1}{x - x_a}\right]\hat\imath$.
- Para un punto a la **izquierda** ($x < x_a < x_b$): $\vec E = k\lambda\left[\dfrac{1}{x_a - x} - \dfrac{1}{x_b - x}\right]\ (-\hat\imath)$.

**Paso 2 — Hilo 1** (a la izquierda de $x_5$, positivo; empuja hacia $+x$):

$$\vec E_1 = k\lambda_1\left[\frac{1}{x_5 - x_2} - \frac{1}{x_5 - x_1}\right]\hat\imath = 9\times10^9\cdot5\times10^{-6}\left[\frac{1}{0{,}03} - \frac{1}{0{,}07}\right]\hat\imath = 8{,}57\times10^5\ \tfrac{\text{N}}{\text{C}}\ \hat\imath$$

**Paso 3 — Hilo 2** (a la derecha, negativo; atrae hacia él, también $+x$):

$$\vec E_2 = k\lambda_2\left[\frac{1}{x_3 - x_5} - \frac{1}{x_4 - x_5}\right]\ (-\hat\imath) = 9\times10^9\cdot(-3\times10^{-6})\left[\frac{1}{0{,}04} - \frac{1}{0{,}10}\right]\ (-\hat\imath) = 4{,}05\times10^5\ \tfrac{\text{N}}{\text{C}}\ \hat\imath$$

**Paso 4 — Total y fuerza.**

$$\vec E = 12{,}62\times10^5\ \tfrac{\text{N}}{\text{C}}\ \hat\imath \qquad \vec F = q\vec E = -6\times10^{-6}\cdot12{,}62\times10^5\ \text{N}\ \hat\imath = -7{,}57\ \text{N}\ \hat\imath$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Dos hilos sobre el eje $x$: uno de 2 a 6 cm con $\lambda_1 = 5$ μC/m y otro de 13 a 19 cm con $\lambda_2 = -3$ μC/m.
- **a)** El campo en $x = 9$ cm, entre los dos. **b)** La fuerza sobre una carga de $-6$ μC ahí.

**La idea, desde cero.** Se parte cada hilo en pedacitos $dq = \lambda\ dx'$, y cada uno da un campo $\frac{k\ dq}{(x - x')^2}$ sobre el eje. Un hilo positivo empuja alejándose; uno negativo atrae hacia él. Por **superposición**, se suman los dos. La fuerza es $q\vec E$.

**Resolución explicada.**

**Paso 1 — Campo de un hilo en su eje.** Integrando, $E = k\lambda\left[\frac{1}{d_{cerca}} - \frac{1}{d_{lejos}}\right]$, donde $d$ son las distancias a los extremos.

**Paso 2 — Hilo 1.** Extremos a 3 y 7 cm: $45000\left(\frac{1}{0{,}03} - \frac{1}{0{,}07}\right) = 8{,}57\times10^5$ N/C. Es positivo y está a la izquierda: empuja hacia $+x$.

**Paso 3 — Hilo 2.** Extremos a 4 y 10 cm: $27000\left(\frac{1}{0{,}04} - \frac{1}{0{,}10}\right) = 4{,}05\times10^5$ N/C. Es negativo y está a la derecha: atrae hacia $+x$.

**Paso 4 — Total (ítem a).** Los dos van hacia $+x$: $12{,}62\times10^5$ N/C.

**Paso 5 — Fuerza (ítem b).** $F = -6\times10^{-6}\cdot12{,}62\times10^5 = -7{,}57$ N: la carga negativa va contra el campo.

</details>

</details>

**Respuesta:** a) $\vec E(x_5) = 12{,}62\times10^5$ N/C $\hat\imath$; b) $\vec F = -7{,}57$ N $\hat\imath$

</details>

---

### Ejercicio 4

Tres barras cilíndricas, de longitudes L<sub>1</sub>=33 cm, L<sub>2</sub>=39 cm y L<sub>3</sub>=51 cm, todas ellas de radio 1,4 cm y aisladas térmicamente excepto en los extremos, se hallan dispuestas en serie entre dos focos térmicos a temperaturas 3ºC y 85ºC, con la barra 1 en contacto con el foco frío, y la barra 3 en contacto con el foco caliente. Las conductividades térmicas son k<sub>1</sub>=320 W/mºC, k<sub>2</sub>=380 W/mºC y k<sub>3</sub>=510 W/mºC. **a)** Determine la temperatura en el punto de contacto entre las barras 2 y 3. **b)** En caso de ser posible, calcule el valor que debería tener k<sub>3</sub> para que la corriente térmica se reduzca a 0,9 veces la anterior.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Resistencias térmicas.** $R_i = \dfrac{L_i}{k_iA}$, con $A = \pi r^2$. En serie: $R_{eq} = R_1 + R_2 + R_3$.

**Paso 2 — Corriente y temperatura (ítem a).** $I = \dfrac{T_C - T_F}{R_{eq}}$. La unión 2-3 está separada del foco caliente solo por la barra 3:

$$T_C - T = R_3\ I \quad\Rightarrow\quad T = T_C - R_3\ \frac{T_C - T_F}{R_1 + R_2 + R_3}$$

**Paso 3 — Ítem b.** Para que $I' = 0{,}9\ I$ con la misma $\Delta T$, la resistencia total tiene que ser $R'_{eq} = R_{eq}/0{,}9$. Solo cambia $R_3$:

$$R'_3 = \frac{R_{eq}}{0{,}9} - R_1 - R_2 \qquad k'_3 = \frac{L_3}{R'_3A}$$

Es posible porque $R'_3$ resulta positivo.

**Paso 4 — Cálculo.** $A = \pi(0{,}014)^2 = 6{,}158\times10^{-4}$ m².

$$R_1 = \frac{0{,}33}{320\cdot6{,}158\times10^{-4}} = 1{,}6748\ \tfrac{^\circ\text{C}}{\text{W}} \qquad R_2 = 1{,}6666\ \tfrac{^\circ\text{C}}{\text{W}} \qquad R_3 = 1{,}6239\ \tfrac{^\circ\text{C}}{\text{W}}$$

$$R_{eq} = 4{,}9653\ \tfrac{^\circ\text{C}}{\text{W}} \qquad I = \frac{82}{4{,}9653}\ \text{W} = 16{,}51\ \text{W} \qquad T = 85 - 16{,}51\cdot1{,}6239 = 58{,}18\ ^\circ\text{C}$$

$$R'_3 = \frac{4{,}9653}{0{,}9} - 3{,}3414 = 2{,}1756\ \tfrac{^\circ\text{C}}{\text{W}} \qquad k'_3 = \frac{0{,}51}{2{,}1756\cdot6{,}158\times10^{-4}} = 380{,}7\ \tfrac{\text{W}}{\text{m}\ ^\circ\text{C}}$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Tres barras de 1,4 cm de radio (33, 39 y 51 cm; conductividades 320, 380 y 510 W/(m °C)) una tras otra entre 3 °C y 85 °C, aisladas por los costados.
- **a)** La temperatura de la unión entre las barras 2 y 3. **b)** La conductividad de la barra 3 para que el calor baje al 90 %.

**La idea, desde cero.** Por **conducción**, el calor por segundo que atraviesa una barra es $I = \frac{kA\Delta T}{L}$ (**ley de Fourier**). Se parece a la ley de Ohm, con **resistencia térmica** $R = \frac{L}{kA}$. Barras en **serie** llevan el mismo calor y sus resistencias se suman. La caída de temperatura en cada barra es $RI$, como una caída de tensión.

**Resolución explicada.**

**Paso 1 — Resistencias.** $A = \pi\cdot0{,}014^2 = 6{,}158\times10^{-4}$ m². $R_1 = 1{,}675$, $R_2 = 1{,}667$ y $R_3 = 1{,}624$ °C/W; total 4,965 °C/W.

**Paso 2 — Calor.** $I = \frac{82}{4{,}965} = 16{,}51$ W.

**Paso 3 — Unión 2-3 (ítem a).** Del foco caliente a esa unión solo está la barra 3: la temperatura baja $16{,}51\cdot1{,}624 = 26{,}8$ °C. $T = 58{,}2$ °C.

**Paso 4 — Ítem b.** Con el mismo salto, el 90 % del calor pide una resistencia total $\frac{4{,}965}{0{,}9} = 5{,}517$ °C/W. La barra 3 tiene que valer $5{,}517 - 3{,}341 = 2{,}176$ °C/W.

**Paso 5 — Conductividad.** $k_3 = \frac{L_3}{R_3A} = \frac{0{,}51}{2{,}176\cdot6{,}158\times10^{-4}} = 380{,}7$ W/(m °C). Es posible porque la resistencia pedida da positiva.

</details>

</details>

**Respuesta:** a) $T = 58{,}18\ ^\circ\text{C}$; b) $k_3 = 380{,}67$ W/(m °C)

</details>
