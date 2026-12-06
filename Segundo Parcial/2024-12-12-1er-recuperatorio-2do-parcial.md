# 1er Recuperatorio del 2º Parcial — 12/12/2024

[Enunciado original (foto)](Aula%20Virtual/2024-12-12%20-%201er%20Recuperatorio%202do%20Parcial.jpeg) · Temas: capacitores con llaves y energía disipada, Biot-Savart (arco + hilo), capacitor cilíndrico en un RLC, fem de movimiento junto a un hilo.

Cada ejercicio tiene un botón **Solución** con la respuesta y, adentro, un botón **Solución paso a paso** con la resolución corta (fórmulas y cuentas). Dentro de ese está **Solución paso a paso desde 0**, que traduce el enunciado, explica la teoría desde cero y deduce cada fórmula. No hay resolución oficial de este examen: las soluciones son propias.

Volver al [índice de parciales](README.md).

---

### Ejercicio 1

En el circuito de la figura, inicialmente los capacitores se hallan descargados y las llaves se encuentran abiertas. Se cierra la llave 1 y, transcurrido un tiempo muy largo, se abre la llave 1 y a continuación se cierra la llave 2. Calcular la energía disipada en las resistencias en la evolución completa del sistema.
**Datos:** V=60 V; C<sub>1</sub>=20 μF; C<sub>2</sub>=30 μF.

![Figura del ejercicio 1](img/2024-12-12-ej1.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Lectura del circuito.** La llave L1 conecta la fuente con C₁, y la llave L2 conecta C₁ con C₂. Las resistencias son las de los cables. La energía disipada no depende de su valor.

**Paso 1 — Carga de C₁ (L1 cerrada).** C₁ se carga a la tensión de la fuente:

$$Q_0 = C_1V = 20\ \mu\text{F}\cdot60\ \text{V} = 1200\ \mu\text{C} \qquad U_0 = \tfrac12C_1V^2 = 36\ \text{mJ}$$

La fuente entrega $W = Q_0V = C_1V^2 = 72$ mJ, así que en las resistencias se disipa

$$E_1 = W - U_0 = \tfrac12C_1V^2 = 36\ \text{mJ}$$

**Paso 2 — Reparto de carga (L1 abierta, L2 cerrada).** C₁ queda aislado de la fuente y en paralelo con C₂, que está descargado. Se conserva la carga:

$$V_f = \frac{Q_0}{C_1 + C_2} = \frac{1200\ \mu\text{C}}{50\ \mu\text{F}} = 24\ \text{V}$$

$$U_f = \tfrac12(C_1 + C_2)V_f^2 = \tfrac12\cdot50\ \mu\text{F}\cdot(24\ \text{V})^2 = 14{,}4\ \text{mJ}$$

$$E_2 = U_0 - U_f = 36 - 14{,}4 = 21{,}6\ \text{mJ}$$

Equivale a usar $E_2 = \tfrac12\dfrac{C_1C_2}{C_1 + C_2}V^2 = \tfrac12\cdot12\ \mu\text{F}\cdot3600\ \text{V}^2$.

**Paso 3 — Total.**

$$E = E_1 + E_2 = 36 + 21{,}6 = 57{,}6\ \text{mJ}$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Fuente de 60 V; $C_1 = 20\ \mu\text{F}$ y $C_2 = 30\ \mu\text{F}$, los dos descargados al principio.
- **Etapa 1:** se cierra la llave 1 y $C_1$ se carga desde la fuente hasta 60 V.
- **Etapa 2:** se abre la llave 1, así que la fuente queda desconectada, y se cierra la llave 2. $C_1$, cargado, queda conectado con $C_2$, descargado. Parte de la carga de $C_1$ pasa a $C_2$, hasta que los dos tienen la misma tensión.
- **Qué piden:** la "energía disipada en la evolución completa", o sea la energía que se convirtió en calor en las dos etapas.
- **Plan:** sumar la energía perdida en la etapa 1 y la perdida en la etapa 2.

**La idea, desde cero.** Un capacitor funciona como un tanque de carga: dos placas que se cargan con $+Q$ y $-Q$. Cuanta más carga tiene, mayor es la tensión entre sus placas: $V = Q/C$. Una llave es un interruptor: abierta corta el cable, cerrada lo conecta. "Transcurrido un tiempo muy largo" significa que la corriente ya dejó de circular, porque el capacitor se cargó hasta tener la misma tensión que la fuente.

Los cables reales tienen algo de resistencia, y mientras circula corriente parte de la energía se pierde ahí en forma de calor. Lo que pregunta este tipo de ejercicio es cuánta energía se pierde. El resultado sorprende: esa pérdida no depende de cuánto valga la resistencia, solo de las capacidades y de las tensiones del principio y del final. Por eso la piden sin dar R.

**La idea, aplicada a este ejercicio.**

El "tanque" de carga de este ejercicio es $C_1$. En la **etapa 1** la fuente de 60 V lo llena: entra carga hasta que la tensión de $C_1$ llega a 60 V, y mientras tanto se pierde calor en los cables. En la **etapa 2** la fuente ya no está, así que la carga de $C_1$ no puede aumentar ni desaparecer: solo puede repartirse con $C_2$. Es como dos tanques de agua que se conectan por abajo y quedan al mismo nivel; acá "mismo nivel" quiere decir misma tensión. En ese reparto también se pierde energía, aunque la carga total no cambie. La energía perdida en cada etapa se calcula como "lo que había (o lo que entregó la fuente) menos lo que quedó".

**Deducción de las energías.**

- *Energía guardada* (atajo: $U = \tfrac12CV^2 = \dfrac{Q^2}{2C}$). Para llevar una carga $dq$ de una placa a la otra cuando la tensión es $v = q/C$ hace falta $v\ dq$. Integrando de 0 a $Q$:

$$U = \int_0^Q\frac qC\ dq = \frac{Q^2}{2C} = \tfrac12CV^2$$

- *Energía que entrega la fuente* (atajo: $QV$, el doble de lo guardado). La fuente mantiene su tensión $V$ **fija** mientras pasa toda la carga, así que $W = \displaystyle\int_0^QV\ dq = QV = CV^2$. La diferencia $CV^2 - \tfrac12CV^2 = \tfrac12CV^2$ se disipa en las resistencias, valgan lo que valgan.
- *Reparto.* Con la fuente desconectada, la carga de C₁ no tiene a dónde ir más que a C₂: se conserva. Al final C₁ y C₂ quedan conectados entre sí, en paralelo, con la misma tensión $V_f$, así que $Q_0 = C_1V_f + C_2V_f$. Lo que falta de energía se disipó en el camino.

**Carga.** $Q_0 = 20\ \mu\text{F}\cdot60\ \text{V} = 1200\ \mu\text{C}$. Energía en C₁: $U_0 = \tfrac12\cdot20\times10^{-6}\cdot3600 = 36$ mJ. La fuente entregó $Q_0V = 72$ mJ, así que se disiparon $E_1 = 36$ mJ.

**Reparto.**

$$V_f = \frac{1200\ \mu\text{C}}{50\ \mu\text{F}} = 24\ \text{V} \qquad U_f = \tfrac12\cdot50\times10^{-6}\cdot24^2\ \text{J} = 14{,}4\ \text{mJ} \qquad E_2 = 36 - 14{,}4 = 21{,}6\ \text{mJ}$$

**Total.** $E = 36 + 21{,}6 = 57{,}6$ mJ. (Cargas finales: $Q_1 = 480\ \mu\text{C}$, $Q_2 = 720\ \mu\text{C}$.)

</details>

</details>

**Respuesta:** $E = 57{,}6$ mJ (36 mJ al cargar C₁ + 21,6 mJ al repartir la carga; carga final en C₁ = 480 μC y en C₂ = 720 μC, a 24 V)

</details>

---

### Ejercicio 2

Un hilo muy largo con corriente adopta la forma indicada en la figura. Determinar el campo magnético en el punto P.
**Datos:** R=8 cm; I=2 A; α=30°; μ<sub>0</sub>=4π x 10<sup>-7</sup> Tm/A.

![Figura del ejercicio 2](img/2024-12-12-ej2.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Lectura de la figura.** P es el centro del arco de radio R.

- El hilo entra desde la izquierda por la recta horizontal que pasa por P y llega al extremo izquierdo del arco.
- El arco pasa por arriba, en sentido **horario**, hasta un punto a un ángulo α **por debajo** de la horizontal. En total recorre $\pi + \alpha$.
- Desde ahí, el hilo sale hacia la derecha en forma horizontal, a una distancia $R\mathrm{sen}\ \alpha$ por debajo de P.

Se toma $\hat k$ saliente de la hoja.

**Paso 1 — Tramo de entrada.** Está sobre una recta que pasa por P, así que $d\vec l \parallel \hat r$ y su aporte es **nulo**.

**Paso 2 — Arco.** Cada elemento es perpendicular al radio y está a distancia R, así que

$$B_{arco} = \frac{\mu_0I}{4\pi R^2}\int dl = \frac{\mu_0I\ \theta}{4\pi R} \qquad \theta = \pi + \alpha = \frac{7\pi}{6}$$

$$B_{arco} = \frac{7\mu_0I}{24R} = \frac{7\cdot4\pi\times10^{-7}\cdot2}{24\cdot0{,}08}\ \text{T} = 9{,}16\ \mu\text{T}$$

Sentido: la corriente gira en sentido horario alrededor de P, así que el campo es **entrante** ($-\hat k$).

**Paso 3 — Tramo de salida.** Es un hilo semi-infinito a distancia $d = R\mathrm{sen}\ \alpha$ de P. Su pie de perpendicular queda directamente debajo de P ($x = 0$). El hilo empieza en $x = R\cos\alpha$, que se ve con $\mathrm{sen}\ \beta_1 = \dfrac{R\cos\alpha}{R} = \cos\alpha$, y llega a $+\infty$, con $\mathrm{sen}\ \beta_2 = 1$:

$$B_{rec} = \frac{\mu_0I}{4\pi R\mathrm{sen}\ \alpha}\left(1 - \cos\alpha\right) = \frac{10^{-7}\cdot2}{0{,}04}(1 - 0{,}866)\ \text{T} = 0{,}67\ \mu\text{T}$$

Sentido: la corriente va hacia $+\hat x$ y P está por encima, así que $\hat x\times\hat y = +\hat k$: es **saliente**.

**Paso 4 — Superposición.**

$$\vec B_P = \left[\frac{\mu_0I(\pi + \alpha)}{4\pi R} - \frac{\mu_0I(1 - \cos\alpha)}{4\pi R\mathrm{sen}\ \alpha}\right](-\hat k) = (9{,}16 - 0{,}67)\ \mu\text{T}\ (-\hat k) = 8{,}49\ \mu\text{T}\ (-\hat k)$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- El cable llega desde la izquierda por una recta que pasa por P. Después recorre un arco de radio 8 cm alrededor de P, y sale hacia la derecha por una recta horizontal que **no** pasa por P.
- $I = 2$ A, $\alpha = 30^\circ$.
- **Qué piden:** el campo total en P, con módulo y sentido.
- **Plan:** separar en tres tramos (entrada, arco, salida), calcular cada uno y sumarlos con su sentido.

**La idea, desde cero.** Este tipo tiene un solo cable que cambia de forma: tramos rectos y arcos. El campo de un cable es la suma de lo que aporta cada pedacito (eso dice Biot-Savart), así que se puede partir el cable en tramos, calcular lo que aporta cada uno en P y sumar.

Cada pedacito aporta en la dirección de $d\vec l\times\hat r$. Si el cable y P están en el plano de la hoja, todos los aportes son perpendiculares a la hoja (⊙ o ⊗), así que se suman o se restan. Un tramo que apunta directo hacia P, o que se aleja directo de P, no aporta nada.

**La idea, aplicada a este ejercicio.**

El cable tiene tres pedazos:

- **El tramo de entrada** viene por una recta que pasa justo por P. Cada pedacito apunta hacia P, así que no aporta.
- **El arco** está todo a 8 cm de P, y cada pedacito aporta lo mismo. Alcanza con saber cuántos radianes recorre: media vuelta más 30°.
- **El tramo de salida** es recto pero no pasa por P: va un poco más abajo, a $R\ \mathrm{sen}\ \alpha$. Aporta, pero poco, y hacia el lado contrario que el arco, porque visto desde P la corriente gira en el sentido opuesto.

El resultado es el campo del arco menos el del tramo de salida.

P es el centro del arco. El cable llega desde la izquierda por la horizontal que pasa por P, recorre el arco por arriba en sentido **horario** hasta un punto a un ángulo α **por debajo** de la horizontal, y sale hacia la derecha horizontalmente.

**Tramo de entrada.** Está sobre una recta que pasa por P, así que en todo el tramo $d\vec l$ y $\hat r$ son paralelos y $d\vec l\times\hat r = \vec0$ → aporta **0**.

**Arco.** Recorre media vuelta más α: $\theta = \pi + \alpha = 7\pi/6$. Gira en sentido horario alrededor de P → **entrante**.

*Deducción* (atajo: $\dfrac{\mu_0 I\theta}{4\pi R}$). Biot-Savart con cada elemento a distancia $R$ y perpendicular al radio: $\lvert d\vec l\times\hat r\rvert = R\ d\varphi$, y

$$B_{arco} = \frac{\mu_0 I}{4\pi}\int_0^\theta\frac{R\ d\varphi}{R^2} = \frac{\mu_0 I\theta}{4\pi R}$$

Con $\theta = 7\pi/6$:

$$B_{arco} = \frac{\mu_0 I\ (7\pi/6)}{4\pi R} = \frac{7\mu_0 I}{24R} = \frac{7\cdot4\pi\times10^{-7}\cdot2}{24\cdot0{,}08}\ \text{T} = 9{,}16\ \mu\text{T}$$

**Tramo de salida.** Es horizontal y está a $d = R\mathrm{sen}\ \alpha = 4$ cm por debajo de P. El pie de la perpendicular queda justo debajo de P. Con el origen ahí, el tramo va de $x_1 = R\cos\alpha$ a $+\infty$.

*Deducción* (atajo: $\dfrac{\mu_0 I}{4\pi d}(\mathrm{sen}\ \beta_2 - \mathrm{sen}\ \beta_1)$). Biot-Savart sobre el tramo recto, con $\lvert d\vec l\times\hat r\rvert = \dfrac{d\ dx}{\sqrt{x^2 + d^2}}$:

$$B_{rec} = \frac{\mu_0 I}{4\pi}\int_{R\cos\alpha}^{\infty}\frac{d\ dx}{(x^2 + d^2)^{3/2}} = \frac{\mu_0 I}{4\pi d}\left[\frac{x}{\sqrt{x^2 + d^2}}\right]_{R\cos\alpha}^{\infty} = \frac{\mu_0 I}{4\pi d}\left(1 - \frac{R\cos\alpha}{R}\right)$$

(en el límite inferior, $\sqrt{R^2\cos^2\alpha + R^2\mathrm{sen}^2\alpha} = R$). Entonces:

$$B_{rec} = \frac{\mu_0 I}{4\pi R\mathrm{sen}\ \alpha}(1 - \cos\alpha) = \frac{10^{-7}\cdot2}{0{,}04}(1 - 0{,}866)\ \text{T} = 0{,}67\ \mu\text{T}$$

Corriente hacia la derecha con P por encima: $\hat x\times\hat y = \hat z$ → **saliente**.

**Total** (se restan porque tienen sentidos opuestos):

$$B_P = 9{,}16 - 0{,}67 = 8{,}49\ \mu\text{T, entrante}$$

</details>

</details>

**Respuesta:** $\vec B_P \approx 8{,}5\ \mu\text{T}$, entrante a la hoja (arco: 9,16 μT entrante; tramo de salida: 0,67 μT saliente; tramo de entrada: 0)

</details>

---

### Ejercicio 3

Un capacitor cilíndrico tiene una longitud de 200 m, y los radios interno y externo son de 0,4 cm y 0,85 cm, respectivamente. Este capacitor, junto con una bobina L, una resistencia R y un generador de alterna forman un circuito RLC serie del cual se sabe que la lectura de un amperímetro conectado en el mismo es de 0,5 A, que la potencia aparente es de 50 VA, que la frecuencia de resonancia es 300 Hz y que la fase entre corriente y tensión es de 30°, en módulo.
**a)** Calcular C.
**b)** Calcular R y L.
**Dato:** ε<sub>0</sub>=8,85 x 10<sup>-12</sup> C<sup>2</sup>/(Nm<sup>2</sup>).

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Capacitancia de un cilindro (ítem a).** Por Gauss, entre las armaduras $E = \dfrac{\lambda}{2\pi\varepsilon_0r}$. Entonces

$$\Delta V = \frac{\lambda}{2\pi\varepsilon_0}\ln\frac{b}{a} \quad\Rightarrow\quad C = \frac{Q}{\Delta V} = \frac{\lambda\ell}{\Delta V} = \frac{2\pi\varepsilon_0\ell}{\ln(b/a)}$$

$$C = \frac{2\pi\cdot8{,}85\times10^{-12}\cdot200}{\ln(0{,}85/0{,}4)}\ \text{F} = \frac{1{,}112\times10^{-8}}{0{,}7538}\ \text{F} = 1{,}475\times10^{-8}\ \text{F} = 14{,}75\ \text{nF}$$

**Paso 2 — Tensión e impedancia.** $V_{EF} = \dfrac{S}{I_{EF}} = \dfrac{50}{0{,}5}\ \text{V} = 100$ V y $Z = \dfrac{V_{EF}}{I_{EF}} = 200\ \Omega$.

**Paso 3 — R (ítem b).** $R = Z\cos\varphi = 200\cos30^\circ\ \Omega = 173{,}2\ \Omega$.

**Paso 4 — L.** En la resonancia $\omega_0 = \dfrac{1}{\sqrt{LC}}$, así que

$$L = \frac{1}{\omega_0^2C} = \frac{1}{(2\pi\cdot300)^2\cdot1{,}475\times10^{-8}}\ \text{H} = 19{,}1\ \text{H}$$

La fase de 30° y la frecuencia de trabajo no hacen falta para L: alcanzan la resonancia y C. Con la fase se obtiene $|X_L - X_C| = Z\mathrm{sen}\ 30^\circ = 100\ \Omega$, que sirve para hallar la frecuencia de trabajo si se pidiera.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Un capacitor cilíndrico de 200 m de largo, con radios 0,4 cm y 0,85 cm, forma un RLC serie con una bobina, una resistencia y un generador. El amperímetro marca 0,5 A, la potencia aparente es 50 VA, la resonancia es a 300 Hz y el desfasaje es 30°.
- **a)** C. **b)** R y L.

**La idea, desde cero.** La **capacidad** es $C = Q/\Delta V$: cuánta carga guarda por volt. Para calcularla se supone una carga, se halla el campo entre las armaduras con **Gauss**, y se integra para tener la tensión. En el circuito, $R$ y $X_L - X_C$ son los catetos del triángulo de impedancias, con $\cos\varphi = R/Z$. La **resonancia** es la frecuencia en que $X_L = X_C$, o sea $\omega_0 = 1/\sqrt{LC}$: liga $L$ con $C$.

**Resolución explicada.**

**Deducción de la capacidad del cilindro** (atajo: $C = \frac{2\pi\varepsilon_0\ell}{\ln(b/a)}$). Con carga $\lambda$ por unidad de largo en el cilindro interior, Gauss con un cilindro de radio $r$ y largo $\ell$ entre las armaduras da $E\cdot2\pi r\ell = \frac{\lambda\ell}{\varepsilon_0}$, o sea $E = \frac{\lambda}{2\pi\varepsilon_0 r}$. La tensión es la integral del campo:

$$\Delta V = \int_a^b\frac{\lambda}{2\pi\varepsilon_0 r}\ dr = \frac{\lambda}{2\pi\varepsilon_0}\ln\frac ba \quad\Rightarrow\quad C = \frac{\lambda\ell}{\Delta V} = \frac{2\pi\varepsilon_0\ell}{\ln(b/a)}$$

**Paso 1 — C (ítem a).**

$$C = \frac{2\pi\cdot8{,}85\times10^{-12}\cdot200}{\ln(0{,}85/0{,}4)}\ \text{F} = \frac{1{,}112\times10^{-8}}{0{,}7538}\ \text{F} = 14{,}75\ \text{nF}$$

**Paso 2 — Tensión e impedancia.** $S = V_{EF}I_{EF}$ da $V_{EF} = 50/0{,}5 = 100$ V, y $Z = V_{EF}/I_{EF} = 200\ \Omega$.

**Paso 3 — R (ítem b).** En el triángulo, $R$ es el cateto adyacente al ángulo: $R = Z\cos30^\circ = 173{,}2\ \Omega$.

**Paso 4 — L.** De $\omega_0 = \frac{1}{\sqrt{LC}}$, con $\omega_0 = 2\pi\cdot300$ rad/s:

$$L = \frac{1}{\omega_0^2C} = \frac{1}{(2\pi\cdot300)^2\cdot1{,}475\times10^{-8}}\ \text{H} = 19{,}1\ \text{H}$$

La fase solo hace falta para $R$; para $L$ alcanzan la resonancia y $C$.

</details>

</details>

**Respuesta:** a) $C \approx 14{,}75$ nF; b) $R \approx 173{,}2\ \Omega$, $L \approx 19{,}1$ H

</details>

---

### Ejercicio 4

Un hilo muy largo transporta una corriente I=3A. Una barra conductora de longitud l=10 cm se mueve en dirección paralela al hilo, con velocidad de módulo 20 m/s y de sentido opuesto al de circulación de la corriente. La distancia entre el hilo y el extremo más próximo de la barra es d=5 cm. Determinar la diferencia de potencial inducida entre los extremos de la barra. Justificar cuál se halla a mayor potencial.

![Figura del ejercicio 4](img/2024-12-12-ej4.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Geometría.** El hilo es vertical con la corriente hacia arriba. La barra es horizontal, perpendicular al hilo, y va de $r = d$ a $r = d + l$. Su velocidad apunta hacia abajo, $\vec v = -v\hat y$. Se toma $\hat k$ saliente.

**Paso 1 — Campo del hilo.** A la derecha del hilo, $\vec B = \dfrac{\mu_0I}{2\pi r}(-\hat k)$, entrante.

**Paso 2 — Fem de movimiento.** El campo no es uniforme, así que se integra a lo largo de la barra:

$$\mathcal E = \int_d^{d + l}(\vec v\times\vec B)\cdot d\vec l = \int_d^{d + l}\frac{\mu_0Iv}{2\pi r}\ dr = \frac{\mu_0Iv}{2\pi}\ln\frac{d + l}{d}$$

**Paso 3 — Cálculo.**

$$\mathcal E = 2\times10^{-7}\cdot3\cdot20\cdot\ln3\ \text{V} = 1{,}2\times10^{-5}\cdot1{,}0986\ \text{V} = 13{,}2\ \mu\text{V}$$

**Paso 4 — Polaridad.** $\vec v\times\vec B = (-\hat y)\times(-\hat k) = \hat x$. La fuerza sobre las cargas positivas apunta en $+\hat x$, alejándose del hilo, y ahí se acumulan. El extremo **más lejano del hilo** queda a mayor potencial.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Hilo con 3 A.
- Barra de 10 cm perpendicular al hilo, con su extremo más cercano a 5 cm.
- La barra se mueve paralela al hilo a 20 m/s, en sentido contrario al de la corriente.
- **Qué piden:** la diferencia de potencial entre los extremos de la barra, y cuál de los dos está a mayor potencial.

**La idea, desde cero.** Una barra metálica se mueve dentro de un campo magnético. Sus electrones libres se mueven con ella, así que sienten la fuerza $q\ \vec v\times\vec B$, que los empuja a lo largo de la barra. Se acumula carga negativa en un extremo y queda carga positiva en el otro: aparece una diferencia de potencial entre los extremos, como en una pila. No circula corriente porque no hay circuito cerrado.

Como el campo del hilo es más fuerte cerca del hilo, cada pedazo de barra empuja a las cargas con distinta intensidad. Por eso hay que integrar a lo largo de la barra.

**La idea, aplicada a este ejercicio.**

La barra está a la derecha del hilo, dentro de su campo entrante, y baja, en contra de la corriente. Sus cargas bajan con ella, y la fuerza $q\ \vec v\times\vec B$ las empuja a lo largo de la barra: a las positivas, alejándolas del hilo. Se acumulan cargas positivas en el extremo lejano, que queda a mayor potencial. Cerca del hilo el campo es más fuerte y empuja más. Por eso la fem es una integral a lo largo de la barra, que da un logaritmo.

**Cómo usar Faraday si la barra no forma un circuito.** La **ley de Faraday** dice que la fem es la rapidez con que cambia el **flujo magnético** $\phi$, que mide cuánto campo atraviesa una superficie: $\lvert\mathcal E\rvert = \left\lvert\dfrac{d\phi}{dt}\right\rvert$. Si el campo es uniforme y perpendicular, el flujo es campo por área. Una barra suelta no encierra ninguna superficie, pero al moverse **barre** una: el rectángulo que va dejando atrás. La fem entre sus extremos es la rapidez con que crece el flujo a través de lo barrido. Es como si se cerrara el circuito con cables quietos, que no aportan fem.

**Paso 1 — Flujo φ a través de lo barrido.** El campo del hilo a distancia $r$ es $B = \dfrac{\mu_0 I}{2\pi r}$ (Ampère: $B\cdot2\pi r = \mu_0 I$), perpendicular al plano. En un tiempo $t$ la barra baja $vt$ y barre un rectángulo que va de $r = d$ a $r = d + \ell$ y tiene alto $vt$. El campo no es uniforme, así que se corta el rectángulo en tiras paralelas al hilo, de ancho $dr$ y alto $vt$; en cada tira $B$ es parejo y el flujo es $B\ (vt\ dr)$. Sumando:

$$\phi(t) = \int_d^{d + \ell}\frac{\mu_0 I}{2\pi r}\ vt\ dr = \frac{\mu_0 I\ vt}{2\pi}\ln\frac{d + \ell}{d}$$

**Paso 2 — Fem.** En $\phi(t)$ lo único que depende del tiempo es $t$ (atajo: $\mathcal E = \dfrac{\mu_0 Iv}{2\pi}\ln\dfrac{d + \ell}{d}$):

$$\mathcal E = \frac{d\phi}{dt} = \frac{\mu_0 Iv}{2\pi}\ln\frac{d + \ell}{d} = 2\times10^{-7}\cdot3\cdot20\cdot\ln\frac{15}{5}\ \text{V} = 13{,}2\ \mu\text{V}$$

(Lo mismo da la fem de movimiento: sobre cada carga de la barra actúa $q\ \vec v\times\vec B$, que equivale a un campo eléctrico $\vec v\times\vec B$ de módulo $vB$ a lo largo de la barra, y $\displaystyle\int_d^{d + \ell}\frac{\mu_0 Iv}{2\pi r}\ dr$ da el mismo logaritmo ✓.)

**Paso 3 — Polaridad.** Hilo con corriente hacia arriba, barra a su derecha → $\vec B = -B\hat z$. La barra va hacia abajo: $\vec v\times\vec B = (-\hat y)\times(-\hat z) = \hat x$. Las cargas positivas se van al extremo **más lejano del hilo**, que queda a mayor potencial.

</details>

</details>

**Respuesta:** $|\Delta V| = \dfrac{\mu_0Iv}{2\pi}\ln\dfrac{d + l}{d} \approx 13{,}2\ \mu\text{V}$; el extremo más alejado del hilo está a mayor potencial

</details>
