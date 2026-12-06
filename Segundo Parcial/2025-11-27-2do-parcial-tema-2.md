# 2º Parcial (Tema 2) — 27/11/2025

[Enunciado original (foto)](Aula%20Virtual/2025-11-27%20-%202do%20Parcial%20Tema%202.jpeg) · Temas: Biot-Savart (hilo doblado), fuerza entre hilos, fem de movimiento con B(x), diagrama de fasores.

Cada ejercicio tiene un botón **Solución** con la respuesta y, adentro, un botón **Solución paso a paso** con la resolución corta (fórmulas y cuentas). Dentro de ese está **Solución paso a paso desde 0**, que traduce el enunciado, explica la teoría desde cero y deduce cada fórmula. No hay resolución oficial de este examen: las soluciones son propias.

Volver al [índice de parciales](README.md).

---

### Ejercicio 1

Un hilo muy largo que transporta una corriente I adopta la forma indicada en la figura. Determine el campo magnético generado en el punto P. Exprese en términos de μ<sub>0</sub>, I y D.
**Dato:** H=4D.

![Figura del ejercicio 1](img/2025-11-27-ej1.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Geometría.** Se toma P como origen, con $\hat x$ hacia la derecha, $\hat y$ hacia arriba y $\hat k$ saliente de la hoja.

- El tramo vertical sube por $x = -D$ desde $y = -\infty$ hasta la esquina $(-D,\ H)$, con corriente hacia arriba.
- Desde la esquina, el tramo horizontal va por $y = H$ hasta $x = +\infty$, con corriente hacia la derecha.

**Paso 1 — Hilo recto finito.** Un tramo recto a distancia $d$ de P genera

$$B = \frac{\mu_0I}{4\pi d}\left(\mathrm{sen}\ \beta_2 - \mathrm{sen}\ \beta_1\right)$$

donde $\beta_{1,2}$ son los ángulos con que se ven los extremos, medidos desde la perpendicular trazada por P.

**Paso 2 — Tramo vertical** ($d = D$). El pie de la perpendicular está en $y = 0$. Un extremo está en $-\infty$, así que $\mathrm{sen}\ \beta_1 = -1$. El otro está en $y = H$, así que $\mathrm{sen}\ \beta_2 = \dfrac{H}{\sqrt{H^2 + D^2}}$:

$$B_v = \frac{\mu_0I}{4\pi D}\left(1 + \frac{H}{\sqrt{H^2 + D^2}}\right)$$

Sentido: la corriente sube y P está a la derecha del hilo, así que $\vec B_v$ es **entrante** ($-\hat k$).

**Paso 3 — Tramo horizontal** ($d = H$). El pie de la perpendicular está en $x = 0$. Un extremo está en $x = -D$, así que $\mathrm{sen}\ \beta_1 = -\dfrac{D}{\sqrt{H^2 + D^2}}$. El otro está en $+\infty$, así que $\mathrm{sen}\ \beta_2 = 1$:

$$B_h = \frac{\mu_0I}{4\pi H}\left(1 + \frac{D}{\sqrt{H^2 + D^2}}\right)$$

Sentido: $d\vec l \times \hat r = \hat x \times (-\hat y) = -\hat k$, o sea que también es **entrante**. Los dos aportes se suman.

**Paso 4 — Reemplazo de H = 4D.** $\sqrt{H^2 + D^2} = \sqrt{17}\ D$:

$$B_v = \frac{\mu_0I}{4\pi D}\left(1 + \frac{4}{\sqrt{17}}\right) \qquad B_h = \frac{\mu_0I}{4\pi D}\cdot\frac14\left(1 + \frac{1}{\sqrt{17}}\right)$$

$$B = \frac{\mu_0I}{4\pi D}\left(\frac54 + \frac{17}{4\sqrt{17}}\right) = \frac{\mu_0I}{4\pi D}\cdot\frac{5 + \sqrt{17}}{4} = \frac{(5 + \sqrt{17})\ \mu_0I}{16\pi D}$$

**Paso 5 — Valor numérico del coeficiente.** $\dfrac{5 + \sqrt{17}}{16\pi} \approx 0{,}1815$.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Un hilo con corriente $I$ que sube por una recta vertical desde el infinito, a distancia $D$ a la izquierda de P, dobla en una esquina a altura $H = 4D$ y sigue horizontal hacia la derecha hasta el infinito.
- **Qué piden:** el campo en P en función de $\mu_0$, $I$ y $D$.

**La idea, desde cero.** Por **Biot-Savart**, cada pedacito de cable aporta $d\vec B = \frac{\mu_0 I}{4\pi}\frac{d\vec l\times\hat r}{r^2}$, y el campo total es la suma. El cable se parte en dos tramos rectos; se calcula cada uno con la fórmula del tramo recto y se suman con su sentido (saliente o entrante, porque todo está en el plano de la hoja).

**Resolución explicada.**

**Deducción del tramo recto** (atajo: $B = \frac{\mu_0 I}{4\pi d}(\mathrm{sen}\ \beta_2 - \mathrm{sen}\ \beta_1)$). Tramo sobre un eje, P a distancia perpendicular $d$, origen en el pie de la perpendicular. Un elemento en $s$ aporta $\frac{\mu_0 I}{4\pi}\frac{d\ ds}{(s^2 + d^2)^{3/2}}$, y con $s = d\tan\beta$:

$$B = \frac{\mu_0 I}{4\pi d}\left[\frac{s}{\sqrt{s^2 + d^2}}\right]_{s_1}^{s_2} = \frac{\mu_0 I}{4\pi d}(\mathrm{sen}\ \beta_2 - \mathrm{sen}\ \beta_1)$$

**Paso 1 — Ejes.** P en el origen, $\hat x$ a la derecha, $\hat y$ arriba, $\hat k$ saliente. El tramo vertical va por $x = -D$ de $y = -\infty$ a $y = H$; el horizontal por $y = H$ de $x = -D$ a $+\infty$.

**Paso 2 — Tramo vertical.** $d = D$, pie de la perpendicular en $y = 0$. Extremos: $-\infty$ ($\mathrm{sen}\ \beta_1 = -1$) y $H$ ($\mathrm{sen}\ \beta_2 = \frac{H}{\sqrt{H^2 + D^2}}$):

$$B_v = \frac{\mu_0 I}{4\pi D}\left(1 + \frac{H}{\sqrt{H^2 + D^2}}\right)$$

La corriente sube y P está a la derecha: entrante.

**Paso 3 — Tramo horizontal.** $d = H$, pie de la perpendicular en $x = 0$. Extremos: $-D$ ($\mathrm{sen}\ \beta_1 = -\frac{D}{\sqrt{H^2 + D^2}}$) y $+\infty$ ($\mathrm{sen}\ \beta_2 = 1$):

$$B_h = \frac{\mu_0 I}{4\pi H}\left(1 + \frac{D}{\sqrt{H^2 + D^2}}\right)$$

Corriente hacia $+\hat x$ con P abajo: $\hat x\times(-\hat y) = -\hat k$, entrante. Se suman.

**Paso 4 — Con $H = 4D$.** $\sqrt{H^2 + D^2} = \sqrt{17}D$:

$$B = \frac{\mu_0 I}{4\pi D}\left[\left(1 + \frac{4}{\sqrt{17}}\right) + \frac14\left(1 + \frac{1}{\sqrt{17}}\right)\right] = \frac{\mu_0 I}{4\pi D}\cdot\frac{5 + \sqrt{17}}{4} = \frac{(5 + \sqrt{17})\mu_0 I}{16\pi D}$$

(dentro del corchete: $\frac54 + \frac{4 + 1/4}{\sqrt{17}} = \frac54 + \frac{17}{4\sqrt{17}} = \frac{5 + \sqrt{17}}{4}$). Numéricamente, $\approx0{,}18\ \frac{\mu_0 I}{D}$, entrante.

</details>

</details>

**Respuesta:** $\vec B_P = \dfrac{(5 + \sqrt{17})\ \mu_0I}{16\pi D}\ (-\hat k) \approx 0{,}18\ \dfrac{\mu_0I}{D}$, entrante a la hoja

</details>

---

### Ejercicio 2

Dos hilos muy largos y que transportan corrientes I<sub>1</sub>=I e I<sub>2</sub> de valor y sentido desconocidos se hallan dispuestos de forma coplanar, y separados por una distancia D.
**a)** Sabiendo que los hilos se atraen entre sí con una fuerza por unidad de longitud de módulo 4μ<sub>0</sub>I<sup>2</sup>/(3πD), determine el campo en el punto P (H=D/5). Exprese en términos de μ<sub>0</sub>, I y D.
**b)** ¿Existen puntos donde el campo magnético sea nulo? En caso afirmativo, determine alguno de ellos. En caso negativo, justifique claramente.

![Figura del ejercicio 2](img/2025-11-27-ej2.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Geometría.** El hilo 1 está a la izquierda, con I hacia arriba. El hilo 2 está a una distancia D a su derecha. P está a la derecha del hilo 2, a $H = D/5$ de él, o sea a $6D/5$ del hilo 1.

**Paso 1 — Sentido de I₂.** Los hilos **se atraen**, así que las corrientes son **paralelas**: I₂ también va hacia arriba.

**Paso 2 — Valor de I₂.** La fuerza por unidad de longitud entre hilos es

$$\frac{F}{\ell} = \frac{\mu_0I_1I_2}{2\pi D} = \frac{4\mu_0I^2}{3\pi D} \quad\Rightarrow\quad I_2 = \frac{8}{3}I$$

**Paso 3 — Campo en P.** P está a la derecha de los dos hilos y ambas corrientes suben, así que los dos campos son **entrantes** y se suman:

$$B_P = \frac{\mu_0I}{2\pi(6D/5)} + \frac{\mu_0(8I/3)}{2\pi(D/5)} = \frac{\mu_0I}{2\pi D}\left(\frac56 + \frac{40}{3}\right) = \frac{\mu_0I}{2\pi D}\cdot\frac{85}{6}$$

$$B_P = \frac{85\ \mu_0I}{12\pi D} \approx 2{,}25\ \frac{\mu_0I}{D}$$

**Paso 4 — Puntos de campo nulo (ítem b).** Con corrientes paralelas, fuera de los hilos los dos campos tienen el mismo sentido y no se anulan. **Entre** los hilos tienen sentidos opuestos, y ahí sí puede haber un cero. A distancia $x$ del hilo 1:

$$\frac{\mu_0I}{2\pi x} = \frac{\mu_0(8I/3)}{2\pi(D - x)} \quad\Rightarrow\quad 3(D - x) = 8x \quad\Rightarrow\quad x = \frac{3D}{11}$$

El campo es nulo en toda la recta paralela a los hilos, contenida en su plano, a $3D/11$ del hilo 1 (más cerca del hilo con menos corriente).

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Dos hilos separados $D$. $I_1 = I$ es dato; de $I_2$ no se conocen ni el valor ni el sentido.
- **Dato:** los hilos se atraen con $F/\ell = \dfrac{4\mu_0I^2}{3\pi D}$.
- **a)** Con eso, sacar $I_2$ y su sentido. Después, el campo total en P, que está a $D/5$ a la derecha del hilo 2. El resultado va en función de $\mu_0$, $I$ y $D$, sin números.
- **b)** Decir si hay puntos donde el campo total es cero y, si los hay, encontrar uno.

**La idea, desde cero.** Un campo magnético empuja a las cargas que se mueven dentro de él, y por lo tanto también a los cables con corriente. Dos hilos con corriente se empujan entre sí porque cada uno está dentro del campo del otro. El resultado, que se deduce abajo, es que si las corrientes van en el mismo sentido los hilos se atraen, y si van en sentidos opuestos se repelen.

Como los hilos son infinitos, la fuerza total sería infinita. Por eso el dato es la fuerza **por unidad de longitud**, $F/\ell$: los newtons que siente cada metro de hilo.

**La idea, aplicada a este ejercicio.**

Los hilos se atraen, así que, por la regla "mismo sentido se atraen", $I_2$ va en el mismo sentido que $I_1$. La fuerza por metro crece con el producto de las corrientes, así que su valor dice cuánto vale $I_2$. Con las dos corrientes conocidas, P es un punto a la derecha de los dos hilos: ahí los dos campos apuntan igual (entrante) y se suman.

Para b): con corrientes del mismo sentido, los campos solo se oponen **entre** los hilos. Por eso el cero tiene que estar ahí, más cerca del hilo con menos corriente (el 1).

En la figura P está a la derecha del hilo 2, a $H = D/5$ de él (o sea a $6D/5$ del hilo 1).

**Deducción de la fuerza entre hilos** (atajo: $\dfrac F\ell = \dfrac{\mu_0 I_1I_2}{2\pi D}$, paralelas se atraen). Hilo 1 sobre el eje $y$ con $I_1$ hacia arriba, hilo 2 en $x = D$. El campo del hilo 1 en el hilo 2 sale de Ampère ([tipo 2](guia-de-resolucion-5-magnetostatica.md#2-hilos-paralelos-campo-en-un-punto-y-punto-de-campo-nulo)): $\vec B_1 = -\dfrac{\mu_0 I_1}{2\pi D}\hat z$ (entrante, a la derecha del hilo). Es el mismo en todo el hilo 2, así que integrar $d\vec F = I_2\ d\vec l\times\vec B_1$ sobre un largo $\ell$ con $I_2$ hacia arriba da

$$\vec F = I_2\ell\ \hat y\times\left(-\frac{\mu_0 I_1}{2\pi D}\hat z\right) = -\frac{\mu_0 I_1I_2\ell}{2\pi D}\ \hat x$$

Apunta hacia el hilo 1: corrientes del mismo sentido se **atraen**. Si $I_2$ bajara, cambiaría el signo y se repelerían.

#### Ítem a)

Se atraen → I₂ va en el **mismo sentido** que I₁ (hacia arriba). Su valor:

$$\frac{\mu_0 I\ I_2}{2\pi D} = \frac{4\mu_0 I^2}{3\pi D} \quad\Rightarrow\quad I_2 = \frac83 I$$

P está a la derecha de ambos hilos y las dos corrientes suben: los dos campos son **entrantes** y se suman. Cada uno es el de un hilo infinito, $\dfrac{\mu_0 I}{2\pi d}$ (deducido con Ampère en el [tipo 2](guia-de-resolucion-5-magnetostatica.md#2-hilos-paralelos-campo-en-un-punto-y-punto-de-campo-nulo)):

$$B_P = \frac{\mu_0 I}{2\pi(6D/5)} + \frac{\mu_0(8I/3)}{2\pi(D/5)} = \frac{\mu_0 I}{2\pi D}\left(\frac56 + \frac{40}{3}\right) = \frac{85\ \mu_0 I}{12\pi D}\ \text{entrante}$$

#### Ítem b)

Corrientes paralelas → el cero está **entre** los hilos. A distancia $x$ del hilo 1:

$$\frac{I}{x} = \frac{8I/3}{D - x} \quad\Rightarrow\quad 3(D - x) = 8x \quad\Rightarrow\quad x = \frac{3D}{11}$$

</details>

</details>

**Respuesta:** a) $I_2 = \tfrac83 I$, paralela a I₁; $\vec B_P = \dfrac{85\ \mu_0I}{12\pi D}$ entrante. b) Sí: entre los hilos, a $x = \dfrac{3D}{11}$ del hilo 1

</details>

---

### Ejercicio 3

El sistema de la figura consiste en una barra conductora de longitud 24 cm que desliza sin fricción sobre rieles conductores. La barra parte en t=0 desde x=0 y mantiene una velocidad constante **v** dirigida hacia la derecha y de módulo 20 m/s. Todo el conjunto se halla en un plano horizontal y tiene resistencia R=8 Ω. Existe un campo magnético **B** saliente respecto del plano de la hoja y dependiente de la posición, de módulo B(x) = (0,5 T/m) x. Determine la corriente inducida en la barra, en t=2 s.

![Figura del ejercicio 3](img/2025-11-27-ej3.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Datos.** $\ell = 0{,}24$ m, $v = 20$ m/s, $k = 0{,}5$ T/m (con $B = kx$), $R = 8\ \Omega$.

**Paso 1 — Posición de la barra.** $x(t) = vt$. En $t = 2$ s, $x = 40$ m.

**Paso 2 — Flujo.** El circuito va de la resistencia ($x = 0$) a la barra ($x$). Como B depende de x, se integra en franjas de ancho $dx'$:

$$\phi(x) = \int_0^x k x'\ \ell\ dx' = \frac{k\ell x^2}{2}$$

**Paso 3 — Fem (Faraday).**

$$|\mathcal E| = \frac{d\phi}{dt} = k\ell x\ \frac{dx}{dt} = k\ell x v = B(x)\ \ell\ v$$

Coincide con la fem de movimiento $B\ell v$ evaluada en la posición de la barra.

**Paso 4 — Valor en t = 2 s.**

$$|\mathcal E| = 0{,}5 \cdot 40 \cdot 0{,}24 \cdot 20\ \text{V} = 96\ \text{V} \qquad I = \frac{|\mathcal E|}{R} = \frac{96}{8}\ \text{A} = 12\ \text{A}$$

**Paso 5 — Sentido (Lenz).** El flujo saliente aumenta, porque crecen el área y B. La corriente inducida crea campo entrante, o sea que circula en **sentido horario**. En la barra, la corriente va **hacia abajo** en la figura. Se verifica con $\vec v \times \vec B = \hat x \times \hat k = -\hat y$.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Una barra de 24 cm desliza sobre rieles a 20 m/s hacia la derecha, partiendo de $x = 0$ en $t = 0$. El circuito tiene resistencia 8 Ω. El campo es saliente y crece con la posición: $B = 0{,}5\ x$ T (con $x$ en m).
- **Qué piden:** la corriente en la barra en $t = 2$ s.

**La idea, desde cero.** Por **Faraday**, si cambia el flujo magnético a través de un circuito aparece una fem $\mathcal E = -\frac{d\phi}{dt}$, y circula $I = \mathcal E/R$. El **flujo** es cuánto campo atraviesa el circuito, $\phi = \int B\ dA$. Acá el campo no es uniforme (depende de $x$), así que el flujo se calcula en franjas paralelas a la barra, donde $B$ es constante. **Lenz** da el sentido: la corriente se opone al cambio de flujo.

**Resolución explicada.**

**Paso 1 — Posición.** Velocidad constante: $x(t) = vt$. En $t = 2$ s, $x = 40$ m.

**Paso 2 — Flujo, primero.** El circuito va de $x' = 0$ a la barra en $x$. Una franja de ancho $dx'$ y alto $\ell$ tiene flujo $B(x')\ \ell\ dx'$:

$$\phi(x) = \int_0^x0{,}5\ x'\ \ell\ dx' = \frac{0{,}5\ \ell\ x^2}{2}$$

**Paso 3 — Fem.** Faraday con la regla de la cadena, $\frac{dx}{dt} = v$:

$$\lvert\mathcal E\rvert = \frac{d\phi}{dx}\frac{dx}{dt} = 0{,}5\ \ell\ x\ v = B(x)\ \ell\ v$$

Es lo mismo que la fem de movimiento $B\ell v$ con el campo que hay donde está la barra.

**Paso 4 — En $t = 2$ s.**

$$\lvert\mathcal E\rvert = 0{,}5\cdot40\cdot0{,}24\cdot20\ \text{V} = 96\ \text{V} \qquad I = \frac{96}{8}\ \text{A} = 12\ \text{A}$$

**Paso 5 — Sentido.** El flujo saliente crece (más área y más campo). Lenz: la corriente genera campo entrante, o sea circula en sentido horario; en la barra va hacia abajo. Control: $\vec v\times\vec B = \hat x\times\hat k = -\hat y$.

</details>

</details>

**Respuesta:** $I = 12$ A, en sentido horario (hacia abajo en la barra)

</details>

---

### Ejercicio 4

El diagrama de fases de la figura corresponde a un circuito de CA de solo dos elementos pasivos que disipa 80W a 100Hz. Calcule el valor de esos elementos, en caso de que exista solución. **Datos:** I<sub>MAX</sub> = 4 A ; V<sub>MAX</sub> = 80 V.

![Figura del ejercicio 4](img/2025-11-27-ej4.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Qué elementos son.** En el diagrama, el fasor de la tensión ($\mathcal E_{MAX}$) está **adelantado** respecto del de la corriente. Eso pasa en un circuito **inductivo**. Disipa potencia, así que tiene que haber una resistencia. Los dos elementos son **R y L en serie**.

**Paso 2 — Factor de potencia.**

$$P = \frac{V_{MAX}I_{MAX}}{2}\cos\varphi \quad\Rightarrow\quad \cos\varphi = \frac{2P}{V_{MAX}I_{MAX}} = \frac{160}{320} = 0{,}5 \quad\Rightarrow\quad \varphi = 60^\circ$$

Como $\cos\varphi \le 1$, existe solución. El dibujo es esquemático y solo indica el **signo** del desfasaje.

**Paso 3 — R.** Toda la potencia la disipa R:

$$P = \frac{I_{MAX}^2}{2}R \quad\Rightarrow\quad R = \frac{2P}{I_{MAX}^2} = \frac{160}{16}\ \Omega = 10\ \Omega$$

**Paso 4 — L.** $Z = V_{MAX}/I_{MAX} = 20\ \Omega$ y $X_L = Z\mathrm{sen}\ \varphi = 20\cdot\tfrac{\sqrt3}{2} = 17{,}32\ \Omega$:

$$L = \frac{X_L}{2\pi f} = \frac{17{,}32}{2\pi\cdot100}\ \text{H} = 27{,}6\ \text{mH}$$

Verificación: $\sqrt{R^2 + X_L^2} = \sqrt{100 + 300} = 20\ \Omega$ ✓.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- El circuito tiene solo dos elementos, de entre R, L y C, y disipa 80 W a 100 Hz.
- En el dibujo de fasores, la tensión está adelantada respecto de la corriente. Las amplitudes son 4 A y 80 V.
- **Qué piden:** cuáles son los dos elementos y cuánto valen, o justificar que no hay solución.

**La idea, desde cero.** Un **fasor** es una flecha que representa una tensión o una corriente alterna: su largo es la amplitud y su ángulo es la fase. Todas las flechas giran juntas, así que lo único que importa es el ángulo entre ellas: cuál va adelante (girada en sentido antihorario respecto de la otra) y por cuánto. Si la tensión va adelante, manda la bobina; si la corriente va adelante, manda el capacitor.

**La idea, aplicada a este ejercicio.**

La flecha de la tensión va adelantada respecto de la de la corriente, así que el circuito es inductivo. Como disipa 80 W, uno de los dos elementos tiene que ser R. Entonces son R y L.

Las amplitudes dan $Z = 80/4 = 20$ Ω. La potencia escrita con amplitudes, $\tfrac12V_0I_0\cos\varphi$, da el ángulo, y con él sale $R$. El resto del triángulo da $X_L$, y con la frecuencia, $L$. Hay que verificar que $\cos\varphi \le 1$: si diera más que 1, no habría solución.

La tensión está adelantada → **R y L** en serie. *Por qué:* el argumento de $Z$ es el ángulo que la tensión adelanta a la corriente. Adelanto positivo significa parte imaginaria positiva, y de R, L y C el único que la aporta positiva es L ($+j\omega L$). Como además disipa potencia, el otro es R (L y C no disipan: la potencia media es $\tfrac12V_0I_0\cos90^\circ = 0$).

**Deducción de la potencia con amplitudes** (atajo: $P = \tfrac12V_0I_0\cos\varphi$). Promedio de $v\ i$ en un período, con $v = V_0\mathrm{sen}\ (\omega t)$, $i = I_0\mathrm{sen}\ (\omega t - \varphi)$ y $\mathrm{sen}\ a\ \mathrm{sen}\ b = \tfrac12[\cos(a - b) - \cos(a + b)]$:

$$P = \frac1T\int_0^Tv\ i\ dt = \frac{V_0I_0}{2}\cdot\frac1T\int_0^T\left[\cos\varphi - \cos(2\omega t - \varphi)\right]dt = \tfrac12V_0I_0\cos\varphi$$

Y como $V_0 = ZI_0$ y $\cos\varphi = R/Z$, también $P = \tfrac12I_0^2R$, o sea $R = 2P/I_0^2$.

$$\cos\varphi = \frac{2P}{V_0I_0} = \frac{160}{320} = 0{,}5\ (\le1,\ \text{hay solución}) \quad\Rightarrow\quad \varphi = 60^\circ$$

$$R = \frac{2P}{I_0^2} = \frac{160}{16} = 10\ \Omega \qquad Z = \frac{80}{4} = 20\ \Omega \qquad X_L = 20\mathrm{sen}\ 60^\circ = 17{,}32\ \Omega$$

$$L = \frac{17{,}32}{2\pi\cdot100}\ \text{H} = 27{,}6\ \text{mH}$$

El ángulo del dibujo es esquemático: solo importa cuál fasor va adelante.

</details>

</details>

**Respuesta:** Una resistencia $R = 10\ \Omega$ y una bobina $L \approx 27{,}6$ mH, en serie ($\varphi = 60^\circ$, la tensión adelanta)

</details>
