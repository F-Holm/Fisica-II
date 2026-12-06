# 1er Recuperatorio del 2º Parcial — 09/12/2021

[Enunciado original (PDF)](Aula%20Virtual/2021-12-09%20-%201er%20Recuperatorio%202do%20Parcial.pdf) · [Resolución del profesor (PDF)](Aula%20Virtual/2021-12-09%20-%201er%20Recuperatorio%202do%20Parcial%20-%20Resoluci%C3%B3n.pdf) · Temas: hilos paralelos, autoinductancia e inductancia mutua, anillo con corriente, corriente alterna.

Cada ejercicio tiene un botón **Solución** con la respuesta y, adentro, un botón **Solución paso a paso** con la resolución corta (fórmulas y cuentas). Dentro de ese está **Solución paso a paso desde 0**, que traduce el enunciado, explica la teoría desde cero y deduce cada fórmula. Los resultados coinciden con la resolución del profesor.

Volver al [índice de parciales](README.md).

**DATO:** μ<sub>0</sub>=4π x 10<sup>-7</sup> Tm/A.

---

### Ejercicio 1

Dos alambres paralelos infinitos, separados por una distancia de 8 cm, están circulados por corrientes I<sub>1</sub>=1 A e I<sub>2</sub>, respectivamente. El campo magnético generado por los alambres se anula a una distancia de 2 cm del primero, en la región externa a los dos alambres. **a)** Determine I<sub>2</sub>. **b)** Halle el campo magnético en el punto medio entre ambos alambres. **c)** Una carga q=6 μC pasa por el punto del ítem anterior con una velocidad de módulo 4 x 10<sup>4</sup> m/s y dirección coincidente con la de los hilos. Determine el módulo de la fuerza sobre la carga.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Sentidos (ítem a).** En la región **externa** los campos solo se cancelan si las corrientes son **opuestas**. El punto está a 2 cm del hilo 1 y a 10 cm del hilo 2:

$$\frac{\mu_0I_1}{2\pi\cdot0{,}02} = \frac{\mu_0I_2}{2\pi\cdot0{,}10} \quad\Rightarrow\quad I_2 = 5I_1 = 5\ \text{A}$$

**Paso 2 — Punto medio (ítem b).** Con corrientes opuestas, entre los hilos los campos se suman. Cada hilo está a 4 cm:

$$B = \frac{\mu_0}{2\pi}\left(\frac{I_1}{0{,}04} + \frac{I_2}{0{,}04}\right) = 2\times10^{-7}\cdot\frac{6}{0{,}04}\ \text{T} = 30\ \mu\text{T}$$

(Con I₁ hacia arriba y $\hat k$ saliente, el profesor obtiene $\vec B = -30\ \mu\text{T}\ \hat k$.)

**Paso 3 — Fuerza (ítem c).** La velocidad es paralela a los hilos y el campo es perpendicular a ellos, así que $\vec v\perp\vec B$:

$$F = qvB = 6\times10^{-6}\cdot4\times10^4\cdot30\times10^{-6}\ \text{N} = 7{,}2\times10^{-6}\ \text{N}$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Dos hilos paralelos separados 8 cm. $I_1 = 1$ A; de $I_2$ no se conocen ni el valor ni el sentido.
- **Dato clave:** en un punto **afuera** de los hilos, a 2 cm del primero, el campo total es cero.
- **a)** Con esa condición, hallar $I_2$ y su sentido.
- **b)** Campo total en el punto medio, a 4 cm de cada hilo.
- **c)** Una carga pasa por el punto medio moviéndose paralela a los hilos y siente una fuerza magnética: hallar su módulo.

**La idea, desde cero.** Una corriente produce campo magnético a su alrededor. Un hilo "muy largo" o "infinito" es uno tan largo, comparado con las distancias del problema, que sus extremos no importan. Su campo tiene líneas que son circunferencias centradas en el hilo, y se debilita con la distancia como $1/d$.

Con dos hilos, el campo en un punto es la **suma vectorial** de los campos de cada uno (superposición). Si el punto está en el plano de los dos hilos, ambos campos son perpendiculares a ese plano (salen o entran de la hoja). Entonces sumar vectores se reduce a sumar o restar módulos, según el sentido de cada uno. "Campo nulo" en un punto significa que ahí los dos campos tienen igual módulo y sentidos opuestos.

**La idea, aplicada a este ejercicio.**

Cada hilo produce un campo que da vueltas a su alrededor y vale $\mu_0 I/2\pi d$. En el punto que está afuera, a 2 cm del hilo 1, el campo total es cero, así que ahí los dos campos tienen que apuntar en sentidos opuestos y tener el mismo módulo.

- Que apunten opuesto **afuera** de los hilos obliga a que las corrientes sean opuestas.
- Que tengan el mismo módulo, con el punto 5 veces más lejos del hilo 2 que del hilo 1, obliga a que $I_2$ sea 5 veces $I_1$.

En el punto medio, entre dos hilos con corrientes opuestas, los dos campos apuntan para el mismo lado y se suman. Por último, la carga se mueve paralela a los hilos y el campo es perpendicular a los hilos. Entonces $\vec v\perp\vec B$ y la fuerza es la máxima posible, $qvB$.

**Deducción del campo de un hilo infinito** (atajo: $B = \dfrac{\mu_0 I}{2\pi d}$). Por simetría, $\vec B$ es tangente a las circunferencias centradas en el hilo y tiene el mismo módulo en toda la circunferencia de radio $d$. Circulación de Ampère sobre esa circunferencia:

$$\oint\vec B\cdot d\vec l = B\cdot2\pi d = \mu_0 I \quad\Rightarrow\quad B = \frac{\mu_0 I}{2\pi d}$$

**Deducción de la tabla de campo nulo.** Hilo 1 en $x = 0$ con corriente hacia arriba; por la mano derecha, a su derecha el campo es ⊗ y a su izquierda ⊙. Si el hilo 2 (en $x = D$) también sube, entre los hilos el hilo 1 da ⊗ y el 2 da ⊙: se pueden cancelar. Afuera, por ejemplo a la derecha de los dos, ambos dan ⊗ y se suman. Con el hilo 2 bajando todo se invierte. Además, afuera el punto está más cerca de un hilo que del otro, así que para que $\dfrac{I_1}{d_1} = \dfrac{I_2}{d_2}$ con $d$ menor hace falta $I$ menor: el cero está del lado del hilo con menos corriente.

#### Ítem a)

El cero está **afuera**: por la tabla, las corrientes son **antiparalelas**. El punto está a 2 cm del hilo 1 y a $2 + 8 = 10$ cm del hilo 2:

$$\frac{\mu_0 I_1}{2\pi\cdot0{,}02} = \frac{\mu_0 I_2}{2\pi\cdot0{,}10} \quad\Rightarrow\quad I_2 = 5I_1 = 5\ \text{A}\ (\text{sentido opuesto a } I_1)$$

Coherente: el cero quedó del lado del hilo con menos corriente.

#### Ítem b)

Entre hilos antiparalelos los campos se suman. Cada uno está a 4 cm:

$$B = \frac{\mu_0}{2\pi}\left(\frac{I_1}{0{,}04} + \frac{I_2}{0{,}04}\right) = 2\times10^{-7}\cdot\frac{6}{0{,}04}\ \text{T} = 30\ \mu\text{T}$$

#### Ítem c)

El campo de un hilo es tangente a circunferencias alrededor del hilo, o sea **perpendicular** a él. La velocidad es paralela a los hilos, así que $\vec v\perp\vec B$ y, de $\vec F = q\ \vec v\times\vec B$, el módulo es $\lvert\vec F\rvert = qvB\ \mathrm{sen}\ 90^\circ = qvB$:

$$F = 6\times10^{-6}\cdot4\times10^4\cdot30\times10^{-6}\ \text{N} = 7{,}2\ \mu\text{N}$$

</details>

</details>

**Respuesta:** a) $I_2 = 5$ A (sentido opuesto a I₁); b) $|\vec B| = 30\ \mu\text{T}$; c) $|\vec F| = 7{,}2\ \mu\text{N}$

</details>

---

### Ejercicio 2

Un solenoide de radio 2 cm y longitud 60 cm tiene arrolladas 3000 vueltas de alambre. **a)** Determine el coeficiente de autoinducción del solenoide. Justifique la fórmula utilizada. **b)** Se dispone al solenoide de forma coaxial con otro solenoide de la misma longitud, radio 3 cm y 2000 vueltas de alambre. ¿Cuál es la inductancia mutua? Justifique la fórmula utilizada.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Justificación.** El solenoide es mucho más largo que su radio (60 cm frente a 2 cm): vale la aproximación de solenoide infinito, $B = \mu_0\dfrac{N}{\ell}I$ uniforme en su interior.

**Paso 2 — Autoinductancia (ítem a).** $LI = \phi = NBA$:

$$L = \mu_0\frac{N^2}{\ell}\pi R^2 = 4\pi\times10^{-7}\cdot\frac{3000^2}{0{,}6}\cdot\pi\cdot(0{,}02)^2\ \text{H} = 23{,}69\ \text{mH}$$

**Paso 3 — Mutua (ítem b).** El campo del solenoide **exterior** ($B_2 = \mu_0N_2I_2/\ell$) es uniforme dentro de él y atraviesa la sección del **interior**, $\pi R_1^2$:

$$M = \frac{N_1B_2\pi R_1^2}{I_2} = \frac{\mu_0N_1N_2\pi R_1^2}{\ell}$$

Se usa el radio del solenoide **interior** (el menor).

$$M = \frac{4\pi\times10^{-7}\cdot3000\cdot2000\cdot\pi\cdot(0{,}02)^2}{0{,}6}\ \text{H} = 15{,}79\ \text{mH}$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Solenoide de radio 2 cm, largo 60 cm y 3000 vueltas.
- **a)** Su autoinductancia $L$, justificando la fórmula.
- **b)** Otro solenoide del mismo largo, de radio 3 cm y 2000 vueltas, se coloca coaxial con el primero (uno dentro del otro, con el mismo eje). Calcular la inductancia mutua $M$, justificando la fórmula.

**La idea, desde cero.** Una bobina con corriente produce campo magnético, y ese campo atraviesa sus propias vueltas: la bobina tiene un flujo propio. Si la corriente cambia, ese flujo cambia y, por Faraday, se induce una fem **en la misma bobina** que se opone al cambio. Eso es la **autoinducción**. La autoinductancia $L$ mide cuánto flujo propio produce cada ampere.

Si hay dos bobinas, el campo de una atraviesa a la otra, así que un cambio de corriente en una induce fem en la otra. La **inductancia mutua** $M$ mide cuánto flujo produce una bobina en la otra por cada ampere. Así funciona un transformador.

**La idea, aplicada a este ejercicio.**

**a)** El solenoide es 30 veces más largo que su radio, así que se lo trata como infinito: adentro el campo es uniforme y vale $\mu_0NI/\ell$. Ese campo atraviesa cada una de las 3000 vueltas, así que el flujo propio total es $N\cdot B\cdot\text{área}$. Ese flujo es proporcional a $I$, y la constante de proporcionalidad es $L$.

**b)** El solenoide de 2 cm queda dentro del de 3 cm. El campo del grande llena todo su interior, así que también atraviesa las vueltas del chico, pero solo por el área del chico: la parte del grande que queda afuera del chico no cuenta. El flujo en el chico dividido la corriente del grande es $M$.

#### Ítem a)

*Justificación del campo* (atajo: $B = \mu_0\dfrac N\ell I$). 60 cm ≫ 2 cm, así que se trata como solenoide infinito: adentro el campo es uniforme y paralelo al eje, y afuera es despreciable. Ampère sobre un rectángulo con un lado de largo $\ell'$ adentro y el opuesto afuera: solo aporta el lado de adentro y se encierran $\dfrac N\ell\ell'$ vueltas, así que $B\ell' = \mu_0\dfrac N\ell\ell' I$ y $B = \mu_0\dfrac N\ell I$.

*Justificación de L.* Por definición $N\phi = LI$, con $\phi = B\cdot\pi R^2$ el flujo por cada vuelta:

$$L = \mu_0\frac{N^2}{\ell}\pi R^2 = 4\pi\times10^{-7}\cdot\frac{3000^2}{0{,}6}\cdot\pi\cdot0{,}02^2\ \text{H} = 23{,}7\ \text{mH}$$

#### Ítem b)

*Justificación de M.* Por definición $N_1\phi_{1\leftarrow2} = MI_2$: el flujo que la corriente del solenoide 2 produce a través de las vueltas del 1. El solenoide de 3 cm es el exterior. Su campo $B_2 = \mu_0 N_2I_2/\ell$ (mismo Ampère que en a) es uniforme dentro de él, así que atraviesa las $N_1$ vueltas del interior, de área $\pi R_1^2$. (Al revés, el campo del interior solo existe dentro de $R_1$, así que por las vueltas del exterior también pasa solo a través de $\pi R_1^2$: por eso siempre va el radio menor.) Entonces:

$$M = \frac{N_1B_2\pi R_1^2}{I_2} = \frac{\mu_0 N_1N_2\pi R_1^2}{\ell} = \frac{4\pi\times10^{-7}\cdot3000\cdot2000\cdot\pi\cdot0{,}02^2}{0{,}6}\ \text{H} = 15{,}8\ \text{mH}$$

</details>

</details>

**Respuesta:** a) $L = 23{,}69$ mH; b) $M = 15{,}79$ mH

</details>

---

### Ejercicio 3

Un anillo de radio 6 cm transporta una corriente de 0,2 A. Si el módulo del campo en un punto situado sobre su eje y a distancia D de su centro es 0,285 μT, determine el módulo del campo en un punto sobre ese mismo eje y a distancia 3D del centro del anillo.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Despejar D.** De $B_0 = \dfrac{\mu_0IR^2}{2(R^2 + D^2)^{3/2}}$:

$$D^2 = \left(\frac{\mu_0IR^2}{2B_0}\right)^{2/3} - R^2$$

$$\frac{\mu_0IR^2}{2B_0} = \frac{4\pi\times10^{-7}\cdot0{,}2\cdot0{,}0036}{2\cdot0{,}285\times10^{-6}} = 1{,}587\times10^{-3}\ \text{m}^3 \quad\Rightarrow\quad D^2 = 0{,}01361 - 0{,}0036 = 0{,}0100\ \text{m}^2$$

$$D = 10\ \text{cm}$$

**Paso 2 — Campo en 3D.**

$$B = \frac{\mu_0IR^2}{2[R^2 + (3D)^2]^{3/2}} = \frac{9{,}048\times10^{-10}}{2\cdot(0{,}0936)^{3/2}}\ \text{T} = 1{,}58\times10^{-8}\ \text{T}$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Un anillo de radio 6 cm con 0,2 A. En un punto de su eje, a distancia $D$ del centro, el campo vale 0,285 μT.
- **Qué piden:** el campo en el eje a distancia $3D$.

**La idea, desde cero.** Por **Biot-Savart**, cada pedacito del anillo aporta $d\vec B = \frac{\mu_0 I}{4\pi}\frac{d\vec l\times\hat r}{r^2}$. En un punto del eje, los aportes de pedacitos opuestos tienen componentes perpendiculares al eje que se cancelan, y quedan solo las componentes a lo largo del eje, que se suman. Con el dato del campo en $D$ se despeja $D$, y después se calcula en $3D$.

**Resolución explicada.**

**Deducción del campo en el eje** (atajo: $B = \frac{\mu_0 IR^2}{2(R^2 + z^2)^{3/2}}$). Cada elemento está a distancia $r = \sqrt{R^2 + z^2}$ del punto, y $d\vec l\perp\hat r$, así que $dB = \frac{\mu_0 I}{4\pi}\frac{dl}{R^2 + z^2}$. Solo sobrevive la componente axial, que es $dB$ por $\frac{R}{\sqrt{R^2 + z^2}}$:

$$B = \frac{\mu_0 I}{4\pi}\frac{R}{(R^2 + z^2)^{3/2}}\oint dl = \frac{\mu_0 I}{4\pi}\frac{R\cdot2\pi R}{(R^2 + z^2)^{3/2}} = \frac{\mu_0 IR^2}{2(R^2 + z^2)^{3/2}}$$

**Paso 1 — Despejar $D$.** De $B_0 = \frac{\mu_0 IR^2}{2(R^2 + D^2)^{3/2}}$: $(R^2 + D^2)^{3/2} = \frac{\mu_0 IR^2}{2B_0}$, y elevando a la $2/3$:

$$\frac{\mu_0 IR^2}{2B_0} = \frac{4\pi\times10^{-7}\cdot0{,}2\cdot0{,}0036}{2\cdot0{,}285\times10^{-6}}\ \text{m}^3 = 1{,}587\times10^{-3}\ \text{m}^3$$

$$R^2 + D^2 = (1{,}587\times10^{-3})^{2/3}\ \text{m}^2 = 0{,}01361\ \text{m}^2 \quad\Rightarrow\quad D^2 = 0{,}0100\ \text{m}^2,\ D = 10\ \text{cm}$$

**Paso 2 — Campo en $3D = 30$ cm.** $R^2 + (3D)^2 = 0{,}0036 + 0{,}09 = 0{,}0936$ m²:

$$B = \frac{4\pi\times10^{-7}\cdot0{,}2\cdot0{,}0036}{2\cdot0{,}0936^{3/2}}\ \text{T} = 1{,}58\times10^{-8}\ \text{T} = 0{,}0158\ \mu\text{T}$$

Lejos del anillo el campo cae como $1/z^3$: al triplicar la distancia bajó unas 18 veces.

</details>

</details>

**Respuesta:** $D = 10$ cm y $|\vec B(3D)| = 0{,}0158\ \mu\text{T}$

</details>

---

### Ejercicio 4

Se conecta una bobina L en serie con una resistencia R, un capacitor C=60 μF y un generador de alterna a 80 Hz. La lectura del amperímetro es de 3 A, y la tensión eficaz medida en los extremos de la bobina es 120 V. **a)** Determine R y L, y justifique si el circuito es capacitivo o inductivo. **b)** Calcule el factor de potencia y la frecuencia de resonancia. **c)** ¿Existe un capacitor que pueda reemplazar al que se encuentra en el circuito sin que cambie el factor de potencia? En caso afirmativo, determínelo. En caso negativo, justifique.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — L.** $V_L = X_LI$:

$$X_L = \frac{120}{3}\ \Omega = 40\ \Omega \qquad L = \frac{X_L}{\omega} = \frac{40}{160\pi}\ \text{H} = 79{,}6\ \text{mH}$$

**Paso 2 — Tipo de circuito.** $X_C = \dfrac{1}{160\pi\cdot60\times10^{-6}} = 33{,}16\ \Omega < X_L$: **inductivo**.

**Paso 3 — R.** ⚠️ El enunciado no da la tensión del generador ni otro dato que fije R. La resolución del profesor usa $Z = 12{,}12\ \Omega$, que corresponde a $R = 10\ \Omega$. Se sigue con ese valor.

**Paso 4 — Factor de potencia y resonancia (ítem b).**

$$Z = \sqrt{R^2 + (X_L - X_C)^2} = \sqrt{100 + 6{,}84^2}\ \Omega = 12{,}12\ \Omega \qquad \cos\phi = \frac RZ = 0{,}825$$

$$f_R = \frac{1}{2\pi\sqrt{LC}} = \frac{1}{2\pi\sqrt{0{,}0796\cdot60\times10^{-6}}}\ \text{Hz} = 72{,}8\ \text{Hz}$$

**Paso 5 — Otro capacitor (ítem c).** El factor de potencia depende de $|X_L - X_C|$. Se mantiene si la reactancia neta cambia de signo con el mismo módulo:

$$X'_C - X_L = X_L - X_C \quad\Rightarrow\quad X'_C = 2X_L - X_C = 46{,}84\ \Omega \qquad C' = \frac{1}{160\pi\cdot46{,}84}\ \text{F} = 42{,}5\ \mu\text{F}$$

Con $C'$ el circuito pasa a ser capacitivo, pero con el mismo factor de potencia.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Una bobina, una resistencia, un capacitor de 60 μF y un generador de 80 Hz, en serie. El amperímetro marca 3 A y la tensión en la bobina es 120 V.
- **a)** R y L, y si es capacitivo o inductivo. **b)** El factor de potencia y la frecuencia de resonancia. **c)** Si otro capacitor daría el mismo factor de potencia.

**La idea, desde cero.** En alterna cada elemento cumple su propia ley de Ohm con valores eficaces: $V_R = RI$, $V_L = X_LI$ con $X_L = \omega L$, $V_C = X_CI$ con $X_C = 1/\omega C$. En serie, $R$ y $X_L - X_C$ son los catetos del triángulo de impedancias, de hipotenusa $Z$, y el factor de potencia es $\cos\varphi = R/Z$. Si $X_L > X_C$ es inductivo. La **resonancia** es la frecuencia en que $X_L = X_C$.

**Resolución explicada.**

**Paso 1 — L.** De $V_L = X_LI$: $X_L = 120/3 = 40\ \Omega$. Con $\omega = 2\pi\cdot80 = 160\pi$ rad/s:

$$L = \frac{40}{160\pi}\ \text{H} = 79{,}6\ \text{mH}$$

**Paso 2 — Tipo.** $X_C = \frac{1}{160\pi\cdot60\times10^{-6}} = 33{,}16\ \Omega$. Como $X_L > X_C$, es inductivo.

**Paso 3 — R.** El enunciado no da la tensión del generador ni otra medición que fije $R$. La resolución del profesor usa $Z = 12{,}12\ \Omega$, que corresponde a $R = 10\ \Omega$; se sigue con ese valor.

**Paso 4 — Factor de potencia (ítem b).** $X_L - X_C = 6{,}84\ \Omega$:

$$Z = \sqrt{10^2 + 6{,}84^2}\ \Omega = 12{,}12\ \Omega \qquad \cos\varphi = \frac{R}{Z} = 0{,}825$$

**Paso 5 — Resonancia.** De $\omega_0L = \frac{1}{\omega_0C}$ sale $\omega_0 = \frac{1}{\sqrt{LC}}$:

$$f_R = \frac{1}{2\pi\sqrt{0{,}0796\cdot60\times10^{-6}}}\ \text{Hz} = 72{,}8\ \text{Hz}$$

**Paso 6 — Otro capacitor (ítem c).** $\cos\varphi = R/\sqrt{R^2 + X^2}$ depende de $X^2$: da lo mismo con $X = +6{,}84$ que con $X = -6{,}84\ \Omega$. Para la segunda, $X_C' = X_L + 6{,}84 = 46{,}84\ \Omega$:

$$C' = \frac{1}{160\pi\cdot46{,}84}\ \text{F} = 42{,}5\ \mu\text{F}$$

Con $C'$ el circuito queda capacitivo, con el mismo factor de potencia.

</details>

</details>

**Respuesta:** a) $L = 79{,}6$ mH, inductivo ($X_L = 40\ \Omega > X_C = 33{,}16\ \Omega$); R no surge de los datos del enunciado (la resolución usa $R = 10\ \Omega$); b) $\cos\phi = 0{,}825$, $f_R = 72{,}83$ Hz; c) sí: $C' = 42{,}5\ \mu\text{F}$

</details>
