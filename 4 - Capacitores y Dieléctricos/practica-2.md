# Tema 4 — Capacitores y dieléctricos: ejercicios resueltos (parte 2)

Ejercicios 8 a 15. [← Parte 1](practica.md) (ejercicios 1 a 7, con la introducción y el índice de ejercicios).

---

### Ejercicio 8

Regresemos a la esfera del ejercicio 4 y supongamos que el espacio entre *r<sub>1</sub>* y *r<sub>2</sub>* se llena con un dieléctrico de constante ε<sub>R</sub>=3. Para Q=1μC, *r<sub>1</sub>* = 2cm, *r<sub>2</sub>* = 4cm y *r<sub>3</sub>*= 8cm, calcule los valores de ***E*** y ***D*** en los punto A, B y C ubicados respectivamente a 3cm, 6 cm y 10 cm del centro del arreglo.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Gauss para D.** Esfera de radio $r$; solo cuenta la carga **libre** encerrada:

$$D\cdot4\pi r^2 = Q_{libre,enc} \quad\Rightarrow\quad D = \frac{Q_{libre,enc}}{4\pi r^2} \qquad E = \frac{D}{\varepsilon}$$

**Paso 2 — Cada punto.**

- **A** (3 cm, en el dieléctrico): encierra $Q$. $D_A = \dfrac{Q}{4\pi r_A^2}$ y $E_A = \dfrac{D_A}{3\varepsilon_0} = \dfrac{k_0Q}{3r_A^2}$.
- **B** (6 cm, dentro del metal de la cáscara): en un conductor en equilibrio $E = 0$, y como el metal no es un dieléctrico ($\vec P = 0$), también $D = 0$. (Encierra $Q - Q = 0$.)
- **C** (10 cm, vacío exterior): encierra $Q - Q + Q = Q$. $D_C = \dfrac{Q}{4\pi r_C^2}$ y $E_C = \dfrac{k_0Q}{r_C^2}$.

**Paso 3 — Cálculo.**

$$D_A = \frac{10^{-6}}{4\pi\cdot0{,}0009}\ \tfrac{\text{C}}{\text{m}^2} = 88{,}4\ \tfrac{\mu\text{C}}{\text{m}^2} \qquad E_A = \frac{9\times10^9\cdot10^{-6}}{3\cdot0{,}0009}\ \tfrac{\text{V}}{\text{m}} = 3{,}33\times10^6\ \tfrac{\text{V}}{\text{m}}$$

$$D_C = \frac{10^{-6}}{4\pi\cdot0{,}01}\ \tfrac{\text{C}}{\text{m}^2} = 7{,}96\ \tfrac{\mu\text{C}}{\text{m}^2} \qquad E_C = \frac{9\times10^3}{0{,}01}\ \tfrac{\text{V}}{\text{m}} = 9\times10^5\ \tfrac{\text{V}}{\text{m}}$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- La esfera y la cáscara del ejercicio 4, ahora con un aislante de $\varepsilon_R = 3$ entre la esfera y la cáscara. $Q = 1$ μC; radios de 2, 4 y 8 cm.
- Calcular $E$ y $D$ en tres puntos: A a 3 cm (en el aislante), B a 6 cm (dentro del metal de la cáscara) y C a 10 cm (afuera).

**La idea, desde cero.** **Gauss para $D$:** el flujo de $\vec D$ a través de una superficie cerrada es la carga **libre** encerrada (la de los metales, sin contar la que aparece en el dieléctrico al polarizarse). Con una esfera imaginaria de radio $r$, la simetría da $D\cdot4\pi r^2 = Q_{libre}$. Después, $E = D/(\varepsilon_R\varepsilon_0)$: el dieléctrico divide el campo por $\varepsilon_R$, y en el vacío $\varepsilon_R = 1$. Dentro de un metal en equilibrio, $E = 0$.

**Resolución explicada.**

**Deducción con Gauss para $D$.** $\oint\vec D\cdot d\vec A = Q_{libre,enc}$. Con una esfera imaginaria de radio $r$ (simetría esférica: $\vec D$ radial y de módulo constante sobre ella):

$$D\ 4\pi r^2 = Q_{libre,enc} \quad\Rightarrow\quad D = \frac{Q_{libre,enc}}{4\pi r^2} \qquad E = \frac{D}{\varepsilon_R\varepsilon_0}$$

**Paso 1 — Cargas libres.** Esfera: $+Q$. Cara interior de la cáscara: $-Q$ (para que el campo en su metal sea cero). Cara exterior: $+Q$ (la cáscara es neutra).

**Paso 2 — Punto A** ($r = 3$ cm, en el aislante). Encierra $Q$:

$$D_A = \frac{10^{-6}}{4\pi\cdot0{,}03^2}\ \tfrac{\text{C}}{\text{m}^2} = 88{,}4\ \tfrac{\mu\text{C}}{\text{m}^2} \qquad E_A = \frac{D_A}{3\varepsilon_0} = \frac{k_0Q}{3r_A^2} = \frac{9\times10^3}{3\cdot0{,}0009}\ \tfrac{\text{V}}{\text{m}} = 3{,}33\times10^6\ \tfrac{\text{V}}{\text{m}}$$

**Paso 3 — Punto B** ($r = 6$ cm, en el metal). En un metal en equilibrio $E = 0$. Además encierra $Q - Q = 0$, así que $D = 0$.

**Paso 4 — Punto C** ($r = 10$ cm, vacío). Encierra $Q - Q + Q = Q$, y en el vacío $\varepsilon_R = 1$:

$$D_C = \frac{10^{-6}}{4\pi\cdot0{,}1^2}\ \tfrac{\text{C}}{\text{m}^2} = 7{,}96\ \tfrac{\mu\text{C}}{\text{m}^2} \qquad E_C = \frac{k_0Q}{r_C^2} = \frac{9\times10^3}{0{,}01}\ \tfrac{\text{V}}{\text{m}} = 9\times10^5\ \tfrac{\text{V}}{\text{m}}$$

Todos apuntan hacia afuera ($\hat e_r$), porque la carga encerrada es positiva.

</details>

</details>

**Respuesta:**

- $\vec D_A = 88{,}5\ \mu\text{C}$/m² $\hat e_r$; $\vec E_A = 3{,}33\times10^6$ V/m $\hat e_r$
- $\vec D_B = 0$; $\vec E_B = 0$
- $\vec D_C = 7{,}96\ \mu\text{C}$/m² $\hat e_r$; $\vec E_C = 9\times10^5$ V/m $\hat e_r$

</details>

---

### Ejercicio 9

En una región del espacio de constante relativa ε<sub>R</sub>=3 existe un campo eléctrico de intensidad 10<sup>4</sup> V/m, que forma un ángulo de 60° con la superficie que lo separa de otro medio, de constante relativa ε<sub>R</sub>=18. Calcule:

a) las componentes normal (E<sub>N</sub>) y tangencial (E<sub>T</sub>) del campo eléctrico en la región con dieléctrico de constante ε<sub>R</sub>=18;

b) el ángulo que forma el vector ***D*** (respecto de la superficie de separación) en la región con dieléctrico de constante ε<sub>R</sub>=18

![Figura del ejercicio 9](img/ej-09.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Componentes en el medio 1.** El ángulo de 60° se mide desde la **superficie**:

$$E_{1t} = E_1\cos60^\circ \qquad E_{1n} = E_1\sin60^\circ$$

**Paso 2 — Condiciones de contorno** (sin carga libre en la interfaz):

$$E_{2t} = E_{1t} \qquad D_{2n} = D_{1n} \ \Rightarrow\  \varepsilon_{R2}E_{2n} = \varepsilon_{R1}E_{1n} \ \Rightarrow\  E_{2n} = \frac{\varepsilon_{R1}}{\varepsilon_{R2}}E_1\sin60^\circ$$

**Paso 3 — Ángulo de $\vec D_2$ con la superficie.** $\vec D_2 = \varepsilon_2\vec E_2$ es paralelo a $\vec E_2$:

$$\tan\alpha = \frac{D_{2n}}{D_{2t}} = \frac{E_{2n}}{E_{2t}} = \frac{\varepsilon_{R1}}{\varepsilon_{R2}}\tan60^\circ$$

**Paso 4 — Cálculo.**

$$E_T = 10^4\cdot0{,}5 = 5\times10^3\ \tfrac{\text{V}}{\text{m}} \qquad E_N = \frac{3}{18}\cdot10^4\cdot0{,}866 = 1{,}44\times10^3\ \tfrac{\text{V}}{\text{m}}$$

$$\tan\alpha = \frac16\cdot1{,}732 = 0{,}289 \quad\Rightarrow\quad \alpha \approx 16^\circ$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Dos dieléctricos distintos ($\varepsilon_R = 3$ y $\varepsilon_R = 18$) separados por una superficie plana. En el primero el campo vale $10^4$ V/m y forma 60° con la superficie.
- **a)** Las componentes del campo en el segundo medio: la perpendicular a la superficie ($E_N$) y la paralela ($E_T$). **b)** El ángulo de $\vec D$ con la superficie en el segundo medio.

**La idea, desde cero.** Cuando el campo cruza de un dieléctrico a otro, cambia de tamaño y de dirección, como la luz que se quiebra al pasar del aire al agua. Las reglas de ese cruce (**condiciones de contorno**), cuando en la superficie no hay carga libre, son dos. (1) La componente **paralela** a la superficie de $\vec E$ es la misma de los dos lados. (2) La componente **perpendicular** de $\vec D = \varepsilon\vec E$ es la misma de los dos lados. Por la segunda, en el medio de mayor $\varepsilon$ la componente perpendicular de $\vec E$ es más chica, y el campo se "acuesta" hacia la superficie.

**Resolución explicada.**

**Deducción de las condiciones de contorno.**

- *$E$ tangencial se conserva.* El campo electrostático cumple $\oint\vec E\cdot d\vec l = 0$. Se toma un rectángulo muy finito que cruza la superficie, con un lado largo $L$ en cada medio. Los lados cortos no aportan, así que $E_{1t}L - E_{2t}L = 0$: $E_{1t} = E_{2t}$.
- *$D$ normal se conserva.* Gauss para $\vec D$ en una cajita muy chata que cruza la superficie: $D_{2n}S - D_{1n}S = \sigma_{libre}S = 0$, así que $D_{1n} = D_{2n}$, es decir $\varepsilon_{R1}E_{1n} = \varepsilon_{R2}E_{2n}$.

**Paso 1 — Componentes en el medio 1.** El ángulo de 60° es con la superficie: la componente paralela usa el coseno y la perpendicular el seno.

$$E_{1t} = 10^4\cos60^\circ = 5\times10^3\ \tfrac{\text{V}}{\text{m}} \qquad E_{1n} = 10^4\ \mathrm{sen}\ 60^\circ = 8{,}66\times10^3\ \tfrac{\text{V}}{\text{m}}$$

**Paso 2 — Ítem a).** Con las dos condiciones:

$$E_T = E_{2t} = 5\times10^3\ \tfrac{\text{V}}{\text{m}} \qquad E_N = E_{2n} = \frac{3}{18}\cdot8{,}66\times10^3 = 1{,}44\times10^3\ \tfrac{\text{V}}{\text{m}}$$

**Paso 3 — Ítem b).** $\vec D_2 = \varepsilon_{R2}\varepsilon_0\vec E_2$ apunta igual que $\vec E_2$, así que forma con la superficie el mismo ángulo:

$$\tan\alpha = \frac{E_N}{E_T} = \frac{1{,}44}{5} = 0{,}289 \quad\Rightarrow\quad \alpha \approx 16^\circ$$

El campo se "acuesta" (de 60° a 16°) al entrar al medio de mayor $\varepsilon_R$.

</details>

</details>

**Respuesta:** a) $E_N = 1{,}44\times10^3$ V/m; $E_T = 5\times10^3$ V/m; b) $\sim16^\circ$

</details>

---

### Ejercicio 10

Dos placas plano paralelas de área *A* = 0,2m<sup>2</sup> se hallan separadas una distancia *d*=4mm, y conectadas a una fuente de potencial *V*=50 V. Se desconecta la fuente (abriendo la llave K) y se llena la mitad del espacio interplacas con un dieléctrico de constante relativa ε<sub>R1</sub> = 10 y la otra mitad con otro dieléctrico, de constante ε<sub>R2</sub> = 30, como muestra la figura. Calcule el valor

a) de la capacidad en vacío;

b) de la capacidad de la configuración final;

c) de la carga inicial y discuta por qué no cambia su valor al desconectar la batería;

d) de la diferencia de potencial en las placas una vez que se ha desconectado la batería y se ha insertado por completo el dieléctrico;

e) de los campos ***E, D, P*** en todo punto del espacio dentro de cada dieléctrico;

f) de la carga libre y de la densidad de carga de polarización en cada superficie;

g) de la energía antes y después de introducir los dieléctricos. Discuta a qué se debe que la energía disminuya.

![Figura del ejercicio 10](img/ej-10.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Disposición.** Cada dieléctrico ocupa la mitad del **área** y todo el espesor: es un **paralelo** de dos capacitores de área $A/2$ (así lo confirma el resultado de la guía).

**Paso 2 — Fórmulas.**

$$C_0 = \frac{\varepsilon_0A}{d} \qquad C' = \frac{\varepsilon_{R1}\varepsilon_0(A/2)}{d} + \frac{\varepsilon_{R2}\varepsilon_0(A/2)}{d} = \frac{\varepsilon_{R1} + \varepsilon_{R2}}{2}\ C_0$$

**Paso 3 — Carga y tensión.** Con la fuente desconectada, el capacitor queda aislado y la carga se conserva: $Q' = Q_0 = C_0V$.

$$\Delta V' = \frac{Q_0}{C'} = \frac{2V}{\varepsilon_{R1} + \varepsilon_{R2}}$$

**Paso 4 — Campos.** En paralelo, $E$ es el mismo en ambos medios: $E = \Delta V'/d$. Además $D_i = \varepsilon_{Ri}\varepsilon_0E$ y $P_i = D_i - \varepsilon_0E = (\varepsilon_{Ri} - 1)\varepsilon_0E$. Todos apuntan de la placa + a la − ($\hat e_x$).

**Paso 5 — Cargas.** Carga libre frente a cada dieléctrico: $Q_{Li} = D_i\ A/2$. Densidad de polarización: $\sigma_{Pi} = P_i$.

**Paso 6 — Energías:** $U_0 = \tfrac12Q_0V$ y $U' = \tfrac12Q_0\Delta V'$.

**Paso 7 — Cálculo.**

$$C_0 = \frac{8{,}85\times10^{-12}\cdot0{,}2}{0{,}004}\ \text{F} = 0{,}44\ \text{nF} \qquad C' = 20\ C_0 = 8{,}85\ \text{nF}$$

$$Q_0 = 0{,}4425\ \text{nF}\cdot50\ \text{V} = 22\ \text{nC} \qquad \Delta V' = \frac{100}{40}\ \text{V} = 2{,}5\ \text{V} \qquad E = \frac{2{,}5}{0{,}004}\ \tfrac{\text{V}}{\text{m}} = 625\ \tfrac{\text{V}}{\text{m}}$$

$$D_1 = 10\cdot8{,}85\times10^{-12}\cdot625 = 5{,}5\times10^{-8}\ \tfrac{\text{C}}{\text{m}^2} \qquad D_2 = 1{,}65\times10^{-7}\ \tfrac{\text{C}}{\text{m}^2}$$

$$P_1 = 9\varepsilon_0E = 4{,}95\times10^{-8}\ \tfrac{\text{C}}{\text{m}^2} \qquad P_2 = 29\varepsilon_0E = 1{,}6\times10^{-7}\ \tfrac{\text{C}}{\text{m}^2}$$

$$Q_{L1} = D_1\cdot0{,}1 = 5{,}5\times10^{-9}\ \text{C} \qquad Q_{L2} = 1{,}65\times10^{-8}\ \text{C}\quad(\text{suman } 22\ \text{nC}\ ✓)$$

$$U_0 = \tfrac12\cdot22\times10^{-9}\cdot50 = 55\times10^{-8}\ \text{J} \qquad U' = \tfrac12\cdot22\times10^{-9}\cdot2{,}5 = 2{,}75\times10^{-8}\ \text{J}$$

(La guía usa $\Delta V' = 2{,}49$ V y $E = 622{,}5$ V/m por redondear $C_0$.)

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Capacitor plano de 0,2 m² y 4 mm, cargado a 50 V. Se desconecta la fuente y se llena el espacio entre placas con dos aislantes ($\varepsilon_R = 10$ y $30$), cada uno en la mitad del área.
- Piden la capacidad antes y después, la carga, la nueva tensión, los campos $E$, $D$ y $P$, las cargas libres y de polarización, y la energía antes y después.

**La idea, desde cero.** Al desconectar la fuente, el capacitor queda **aislado**: su carga no puede cambiar. Si después se meten dieléctricos, la capacidad aumenta (se multiplica por $\varepsilon_R$ en cada parte), y como $V = Q/C$ con $Q$ fija, la tensión **baja**. Cada aislante ocupa la mitad del área con todo el espesor: son dos capacitores en paralelo, con el mismo $E$. El dieléctrico se **polariza**: sus moléculas se orientan, y en sus caras aparece una carga ligada que debilita el campo. $\vec P$ (la polarización) mide cuánto se orientó, $\vec P = \vec D - \varepsilon_0\vec E$, y la carga de polarización por unidad de área en cada cara vale $P$. La energía es $U = \tfrac12QV$.

**Resolución explicada.**

**Deducciones que se usan.**

- *Capacitor plano con dieléctrico:* $V = \int_0^dE\ dx = \dfrac{Q\ d}{\varepsilon_R\varepsilon_0A}$, así que $C = \varepsilon_R\varepsilon_0A/d$.
- *Paralelo:* misma tensión, las cargas se suman, así que las capacidades se suman.
- *Energía:* $U = \int_0^Q\frac qC\ dq = \tfrac12QV$.
- *Polarización:* $\vec D = \varepsilon_0\vec E + \vec P$ y $\vec D = \varepsilon_R\varepsilon_0\vec E$, así que $\vec P = (\varepsilon_R - 1)\varepsilon_0\vec E$. La carga de polarización por unidad de área en una cara es $\sigma_P = P$.

**Paso 1 — Ítem a).** $C_0 = \dfrac{8{,}85\times10^{-12}\cdot0{,}2}{0{,}004}\ \text{F} = 0{,}44\ \text{nF}$.

**Paso 2 — Ítem b).** Cada aislante ocupa la mitad del área con todo el espesor: dos capacitores de área $A/2$ en paralelo.

$$C' = \frac{\varepsilon_{R1}\varepsilon_0(A/2)}{d} + \frac{\varepsilon_{R2}\varepsilon_0(A/2)}{d} = \frac{10 + 30}{2}C_0 = 20\ C_0 = 8{,}85\ \text{nF}$$

**Paso 3 — Ítem c).** $Q_0 = C_0V = 0{,}4425\cdot50 = 22$ nC. Al abrir K el capacitor queda aislado: la carga no tiene por dónde irse y sigue siendo 22 nC.

**Paso 4 — Ítem d).** Con la carga fija y más capacidad, la tensión baja: $\Delta V' = Q_0/C' = 22/8{,}85 = 2{,}5$ V.

**Paso 5 — Ítem e).** En paralelo, misma tensión y misma distancia: $E = \Delta V'/d = 625$ V/m en los dos. Después:

$$D_1 = 10\varepsilon_0E = 5{,}5\times10^{-8} \qquad D_2 = 30\varepsilon_0E = 1{,}65\times10^{-7} \qquad P_1 = 9\varepsilon_0E = 4{,}95\times10^{-8} \qquad P_2 = 29\varepsilon_0E = 1{,}6\times10^{-7}\ \ \left(\tfrac{\text{C}}{\text{m}^2}\right)$$

Todos apuntan de la placa positiva a la negativa.

**Paso 6 — Ítem f).** Carga libre frente a cada aislante: $Q_{Li} = D_i\cdot A/2$ (con $A/2 = 0{,}1\ \text{m}^2$), es decir $5{,}5$ nC y $16{,}5$ nC, que suman los 22 nC. La densidad de polarización es $\sigma_{Pi} = P_i$.

**Paso 7 — Ítem g).** $U_0 = \tfrac12\cdot22\times10^{-9}\cdot50 = 5{,}5\times10^{-7}$ J y $U' = \tfrac12\cdot22\times10^{-9}\cdot2{,}5 = 2{,}75\times10^{-8}$ J. La energía baja porque el campo "chupa" el dieléctrico hacia adentro: hace trabajo sobre él, y ese trabajo sale de la energía guardada.

(La guía da $\Delta V' = 2{,}49$ V y $E = 622{,}5$ V/m por redondear $C_0$.)

</details>

</details>

**Respuesta:**

- a) $C_0 = 0{,}44\times10^{-9}$ F ≡ 0,44 nF
- b) $C'_{eq} = 8{,}85\times10^{-9}$ F
- c) $Q_0 = Q' = 22$ nC. No cambia porque al desconectar la batería el sistema queda aislado.
- d) $\Delta V' = 2{,}49$ V
- e) $\vec E_1 = \vec E_2 = 622{,}5$ V/m $\hat e_x$; $\vec D_1 = 5{,}5\times10^{-8}$ C/m² $\hat e_x$; $\vec D_2 = 1{,}65\times10^{-7}$ C/m² $\hat e_x$; $\vec P_1 = 4{,}95\times10^{-8}$ C/m² $\hat e_x$; $\vec P_2 = 1{,}6\times10^{-7}$ C/m² $\hat e_x$
- f) $Q_{L1} = 5{,}51\times10^{-9}$ C; $Q_{L2} = 1{,}65\times10^{-8}$ C; $\sigma_{P1} = 4{,}95\times10^{-8}$ C/m²; $\sigma_{P2} = 1{,}6\times10^{-7}$ C/m²
- g) $U_0 = 55\times10^{-8}$ J; $U' = 2{,}7\times10^{-8}$ J. La energía disminuye porque el trabajo de polarización de los dieléctricos se realiza a expensas de la energía interna del sistema (la energía contenida en el campo electrostático).

</details>

---

### Ejercicio 11

Repita el ejercicio anterior suponiendo ahora que los dieléctricos se conectan como muestra la figura. Asuma que cada dieléctrico ocupa la mitad del espacio interplacas.

![Figura del ejercicio 11](img/ej-11.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Disposición.** Ahora cada dieléctrico ocupa todo el **área** y la mitad del **espesor** ($d/2$): son dos capacitores **en serie**.

$$C_1 = \frac{\varepsilon_{R1}\varepsilon_0A}{d/2} = 2\varepsilon_{R1}C_0 \qquad C_2 = 2\varepsilon_{R2}C_0 \qquad C' = \frac{C_1C_2}{C_1 + C_2}$$

**Paso 2 — Campos.** En serie, la carga libre es la misma en todo el área: $D_1 = D_2 = \sigma = Q_0/A$. Después:

$$E_i = \frac{D}{\varepsilon_{Ri}\varepsilon_0} \qquad P_i = D - \varepsilon_0E_i = D\left(1 - \frac{1}{\varepsilon_{Ri}}\right) \qquad \Delta V' = (E_1 + E_2)\frac d2$$

**Paso 3 — Cálculo.** $C_0 = 0{,}4425$ nF y $Q_0 = 22$ nC, igual que en el ejercicio 10.

$$C_1 = 20\ C_0 \qquad C_2 = 60\ C_0 \qquad C' = 15\ C_0 = 6{,}64\ \text{nF}$$

$$D = \frac{22\times10^{-9}}{0{,}2}\ \tfrac{\text{C}}{\text{m}^2} = 1{,}1\times10^{-7}\ \tfrac{\text{C}}{\text{m}^2} \qquad E_1 = \frac{1{,}1\times10^{-7}}{10\cdot8{,}85\times10^{-12}}\ \tfrac{\text{V}}{\text{m}} = 1243\ \tfrac{\text{V}}{\text{m}} \qquad E_2 = 414\ \tfrac{\text{V}}{\text{m}}$$

$$\Delta V' = (1243 + 414)\cdot0{,}002\ \text{V} = 3{,}31\ \text{V} \qquad P_1 = 0{,}9\ D = 9{,}9\times10^{-8}\ \tfrac{\text{C}}{\text{m}^2} \qquad P_2 = \tfrac{29}{30}D = 1{,}06\times10^{-7}\ \tfrac{\text{C}}{\text{m}^2}$$

$$Q_{L1} = Q_{L2} = 22\ \text{nC} \qquad U' = \tfrac12\cdot22\times10^{-9}\cdot3{,}31\ \text{J} = 3{,}65\times10^{-8}\ \text{J}$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- El mismo capacitor del ejercicio 10, pero ahora cada aislante ocupa todo el área y la mitad del espesor: uno arriba del otro.
- Las mismas preguntas del ejercicio 10.

**La idea, desde cero.** Si los aislantes se apilan uno sobre otro en el espesor, son dos capacitores **en serie**: la carga libre es la misma en todo el área, así que $D = \sigma = Q/A$ es el mismo en los dos. Pero el campo $E = D/(\varepsilon_R\varepsilon_0)$ es distinto en cada uno: más débil en el de mayor $\varepsilon_R$. La tensión total es la suma de las dos caídas, $E_1\frac d2 + E_2\frac d2$. Comparar con el ejercicio 10: allá era igual $E$ y distinto $D$; acá es al revés.

**Resolución explicada.**

**Por qué $D$ es el mismo en los dos aislantes.** Gauss para $\vec D$ con una cajita en la placa da $D = \sigma_{libre}$. Ahora cada aislante cubre toda la placa, así que la carga libre se reparte en toda el área y $D = Q_0/A$ en los dos. El campo, en cambio, depende del material: $E_i = D/(\varepsilon_{Ri}\varepsilon_0)$.

**Paso 1 — Capacidades (ítems a y b).** $C_0 = 0{,}4425$ nF como antes. Cada aislante es un capacitor de área $A$ y espesor $d/2$, y los dos están en serie:

$$C_1 = \frac{10\varepsilon_0A}{d/2} = 20\ C_0 \qquad C_2 = \frac{30\varepsilon_0A}{d/2} = 60\ C_0 \qquad C' = \frac{20\cdot60}{80}C_0 = 15\ C_0 = 6{,}64\ \text{nF}$$

**Paso 2 — Carga (ítem c).** Fuente desconectada: $Q' = Q_0 = 22$ nC.

**Paso 3 — Campos (ítem e).**

$$D = \frac{22\times10^{-9}}{0{,}2} = 1{,}1\times10^{-7}\ \tfrac{\text{C}}{\text{m}^2} \qquad E_1 = \frac{D}{10\varepsilon_0} = 1243\ \tfrac{\text{V}}{\text{m}} \qquad E_2 = \frac{D}{30\varepsilon_0} = 414\ \tfrac{\text{V}}{\text{m}}$$

$P_i = D - \varepsilon_0E_i$: $P_1 = 0{,}9\ D = 9{,}9\times10^{-8}$ y $P_2 = \tfrac{29}{30}D = 1{,}06\times10^{-7}$ C/m².

**Paso 4 — Tensión (ítem d).** La integral del campo de placa a placa, tramo por tramo:

$$\Delta V' = E_1\frac d2 + E_2\frac d2 = (1243 + 414)\cdot0{,}002\ \text{V} = 3{,}31\ \text{V}$$

Control: $Q_0/C' = 22/6{,}64 = 3{,}31$ V ✓.

**Paso 5 — Ítems f) y g).** La carga libre frente a cada aislante es toda la carga: 22 nC. $\sigma_{Pi} = P_i$. Energía: $U' = \tfrac12Q_0\Delta V' = 3{,}65\times10^{-8}$ J, menor que $U_0$ por la misma razón que en el ejercicio 10.

</details>

</details>

**Respuesta:**

- a) $C_0 = 0{,}44\times10^{-9}$ F ≡ 0,44 nF
- b) $C'_{eq} = 6{,}64\times10^{-9}$ F
- c) $Q_0 = Q' = 22$ nC. No cambia porque al desconectar la batería el sistema queda aislado.
- d) $\Delta V' = 3{,}31$ V
- e) $\vec D_1 = \vec D_2 = 1{,}1\times10^{-7}$ C/m² $\hat e_x$; $\vec E_1 = 1242{,}9$ V/m $\hat e_x$; $\vec E_2 = 414{,}3$ V/m $\hat e_x$; $\vec P_1 = 9{,}9\times10^{-8}$ C/m² $\hat e_x$; $\vec P_2 = 1{,}1\times10^{-7}$ C/m² $\hat e_x$
- f) $Q_{L1} = Q_{L2} = 22\times10^{-9}$ C; $\sigma_{P1} = 9{,}9\times10^{-8}$ C/m²; $\sigma_{P2} = 1{,}1\times10^{-7}$ C/m²
- g) $U_0 = 55\times10^{-8}$ J; $U' = 3{,}7\times10^{-8}$ J. La energía disminuye porque el trabajo de polarización de los dieléctricos se realiza a expensas de la energía interna del sistema (la energía contenida en el campo electrostático).

</details>

---

### Ejercicio 12

La figura representa una esfera conductora de radio *R<sub>1</sub>* = 5 cm que está rodeada de un dieléctrico de constante dieléctrica relativa *ε<sub>R</sub>* = 4, dentro de una esfera conductora hueca de radio interior *R<sub>2</sub>* = 20 cm y radio exterior *R<sub>3</sub>* = 22 cm concéntrica con la primera. La carga propia de la esfera interior es *Q<sub>1</sub>* = 40 nC y la de la exterior es *Q<sub>2</sub>* = 30 nC. Halle

a) la expresión y el valor de la diferencia de potencial entre las dos esferas.

b) la cantidad de carga distribuida en cada superficie (interior y exterior) de la esfera conductora hueca (justifique la respuesta).

![Figura del ejercicio 12](img/ej-12.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Campo entre las esferas.** Gauss para D: $D = \dfrac{Q_1}{4\pi r^2}$, y en el dieléctrico $E = \dfrac{D}{\varepsilon_R\varepsilon_0} = \dfrac{kQ_1}{\varepsilon_Rr^2}$.

**Paso 2 — Diferencia de potencial.**

$$V(R_2) - V(R_1) = -\int_{R_1}^{R_2}\frac{kQ_1}{\varepsilon_Rr^2}dr = \frac{kQ_1}{\varepsilon_R}\left(\frac{1}{R_2} - \frac{1}{R_1}\right)$$

**Paso 3 — Cálculo.**

$$V(R_2) - V(R_1) = \frac{9\times10^9\cdot40\times10^{-9}}{4}\left(\frac{1}{0{,}2} - \frac{1}{0{,}05}\right)\ \text{V} = 90\cdot(5 - 20)\ \text{V} = -1350\ \text{V}$$

**Paso 4 — Cargas en la esfera hueca (ítem b).** Dentro de su metal $E = 0$, así que una gaussiana dentro del metal encierra carga libre nula: en $R_2$ se induce $-Q_1$. El resto de la carga de la esfera hueca va a $R_3$: $Q_2 - (-Q_1) = Q_1 + Q_2$.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Esfera de metal de 5 cm con 40 nC, rodeada por un aislante de $\varepsilon_R = 4$ y por una esfera hueca de metal (radios 20 y 22 cm) con 30 nC propios.
- **a)** La diferencia de potencial entre las dos esferas. **b)** Cuánta carga hay en cada superficie de la esfera hueca.

**La idea, desde cero.** Gauss para $\vec D$ (solo cuenta la carga libre) da $D = Q_1/(4\pi r^2)$ entre las esferas, y el dieléctrico divide el campo por $\varepsilon_R$: $E = kQ_1/(\varepsilon_Rr^2)$. La diferencia de potencial es la integral del campo entre las dos esferas. Para las cargas: dentro del metal de la esfera hueca $E = 0$, así que una superficie imaginaria dentro de ese metal tiene que encerrar carga neta cero. Por eso en la cara interior aparece $-Q_1$, y la cara exterior se queda con todo lo demás.

**Resolución explicada.**

**Deducción del campo** (Gauss para $D$). Con una esfera imaginaria de radio $r$ entre las dos esferas, la carga libre encerrada es $Q_1$:

$$D\ 4\pi r^2 = Q_1 \quad\Rightarrow\quad D = \frac{Q_1}{4\pi r^2} \qquad E = \frac{D}{\varepsilon_R\varepsilon_0} = \frac{k_0Q_1}{\varepsilon_Rr^2}$$

**Paso 1 — Ítem a): la integral del campo.** $V(R_2) - V(R_1) = -\int_{R_1}^{R_2}E\ dr$, con la primitiva $\int dr/r^2 = -1/r$:

$$V(R_2) - V(R_1) = -\frac{k_0Q_1}{\varepsilon_R}\left[-\frac1r\right]_{R_1}^{R_2} = \frac{k_0Q_1}{\varepsilon_R}\left(\frac{1}{R_2} - \frac{1}{R_1}\right)$$

**Paso 2 — Números.**

$$\frac{9\times10^9\cdot40\times10^{-9}}{4}\left(\frac{1}{0{,}2} - \frac{1}{0{,}05}\right)\ \text{V} = 90\cdot(5 - 20)\ \text{V} = -1350\ \text{V}$$

Es negativo: la esfera de adentro está a mayor potencial. La carga $Q_2$ de la esfera hueca no cambia esta diferencia: está toda afuera y no produce campo entre las esferas.

**Paso 3 — Ítem b).** Gauss con una esfera imaginaria dentro del metal de la esfera hueca: ahí $E = 0$, así que la carga encerrada es cero. Adentro está $Q_1 = 40$ nC, entonces en $R_2$ tiene que haber $-40$ nC. La esfera hueca tiene 30 nC en total, así que en $R_3$ queda $30 - (-40) = 70$ nC.

</details>

</details>

**Respuesta:**

- a) $V(R_2) - V(R_1) = \dfrac{kQ_1}{\varepsilon_R}\left(\dfrac{1}{R_2} - \dfrac{1}{R_1}\right) = -1350$ V
- b) Como el campo eléctrico en el interior de la esfera hueca es nulo, sobre $R_2$ se induce $-Q_1 = -40$ nC, de manera tal que la cantidad de carga en la esfera de radio $R_3$ es $Q = Q_1 + Q_2 = 70$ nC.

</details>

---

### Ejercicio 13

Suponga que en el ejercicio 10 los dieléctricos se introducen sin desconectar la batería. Discuta cualitativa y cuantitativamente cuáles son los resultados que cambian.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Qué cambia.** La batería sigue conectada, así que la **tensión** se mantiene en 50 V y la **carga** cambia. Las capacidades (ítems a y b) solo dependen de la geometría: no cambian.

**Paso 2 — Fórmulas.**

$$Q' = C'V \qquad E = \frac Vd \qquad D_i = \varepsilon_{Ri}\varepsilon_0E \qquad P_i = (\varepsilon_{Ri} - 1)\varepsilon_0E \qquad Q_{Li} = D_i\frac A2 \qquad U' = \tfrac12C'V^2$$

**Paso 3 — Cálculo.**

$$Q' = 8{,}85\ \text{nF}\cdot50\ \text{V} = 442{,}5\ \text{nC} \qquad E = \frac{50}{0{,}004}\ \tfrac{\text{V}}{\text{m}} = 12500\ \tfrac{\text{V}}{\text{m}}$$

$$D_1 = 10\varepsilon_0E = 1{,}1\times10^{-6}\ \tfrac{\text{C}}{\text{m}^2} \qquad D_2 = 3{,}3\times10^{-6}\ \tfrac{\text{C}}{\text{m}^2} \qquad P_1 = 9{,}96\times10^{-7}\ \tfrac{\text{C}}{\text{m}^2} \qquad P_2 = 3{,}21\times10^{-6}\ \tfrac{\text{C}}{\text{m}^2}$$

$$Q_{L1} = 1{,}11\times10^{-7}\ \text{C} \qquad Q_{L2} = 3{,}32\times10^{-7}\ \text{C} \qquad U' = \tfrac12\cdot8{,}85\times10^{-9}\cdot2500\ \text{J} = 1{,}1\times10^{-5}\ \text{J}$$

La energía **aumenta** (20 veces): la batería entrega trabajo para mover la carga adicional y polarizar el dieléctrico.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Como el ejercicio 10, pero los dieléctricos se meten **con la fuente conectada**.
- Decir qué resultados cambian y calcularlos.

**La idea, desde cero.** Con la fuente conectada, lo que queda fijo es la **tensión** (la fuente la mantiene en 50 V), no la carga. Al meter el dieléctrico la capacidad aumenta, y como $Q = CV$ con $V$ fija, la fuente manda **más carga**. La capacidad depende solo de la geometría y los materiales, así que es la misma que en el ejercicio 10. El campo es $E = V/d$, igual que sin dieléctrico. La energía $\tfrac12CV^2$ aumenta: la pone la fuente.

**Resolución explicada.**

**Qué queda fijo.** Con la fuente conectada, la tensión es siempre 50 V. La capacidad depende de la geometría y de los materiales: es la del ejercicio 10, $C' = 8{,}85$ nF.

**Paso 1 — Carga.** $Q' = C'V = 8{,}85\cdot50 = 442{,}5$ nC: la fuente mandó $420{,}5$ nC más.

**Paso 2 — Campos.** $E = V/d = 50/0{,}004 = 12500$ V/m, el mismo que sin aislante. Con $D = \varepsilon_R\varepsilon_0E$ y $P = (\varepsilon_R - 1)\varepsilon_0E$:

$$D_1 = 1{,}1\times10^{-6} \qquad D_2 = 3{,}3\times10^{-6} \qquad P_1 = 9{,}96\times10^{-7} \qquad P_2 = 3{,}21\times10^{-6}\ \ \left(\tfrac{\text{C}}{\text{m}^2}\right)$$

**Paso 3 — Cargas.** $Q_{Li} = D_i\cdot0{,}1\ \text{m}^2$: $1{,}11\times10^{-7}$ C y $3{,}32\times10^{-7}$ C. $\sigma_{Pi} = P_i$.

**Paso 4 — Energía.** $U' = \tfrac12C'V^2 = \tfrac12\cdot8{,}85\times10^{-9}\cdot2500 = 1{,}1\times10^{-5}$ J, veinte veces $U_0$.

*De dónde sale esa energía.* La fuente empuja la carga extra a 50 V: hace un trabajo $V\ \Delta Q = 50\cdot420{,}5\times10^{-9} = 2{,}1\times10^{-5}$ J. La energía guardada subió $\tfrac12(C' - C_0)V^2 = 1{,}05\times10^{-5}$ J, justo la mitad. La otra mitad es el trabajo que hace el campo al tirar del dieléctrico hacia adentro.

</details>

</details>

**Respuesta:**

- (a) y (b) son los mismos.
- La carga inicial y la final no son iguales: $Q_0 = 22$ nC y $Q' = 441{,}5$ nC.
- $\Delta V = \Delta V' = 50$ V
- $\vec E_1 = \vec E_2 = 12500$ V/m $\hat e_x$; $\vec D_1 = 1{,}1\times10^{-6}$ C/m² $\hat e_x$; $\vec D_2 = 3{,}3\times10^{-6}$ C/m² $\hat e_x$; $\vec P_1 = 9{,}9\times10^{-7}$ C/m² $\hat e_x$; $\vec P_2 = 3{,}19\times10^{-6}$ C/m² $\hat e_x$
- f) $Q_{L1} = 1{,}11\times10^{-7}$ C; $Q_{L2} = 3{,}32\times10^{-7}$ C; $\sigma_{P1} = 9{,}96\times10^{-7}$ C/m²; $\sigma_{P2} = 3{,}21\times10^{-6}$ C/m²
- g) $U_0 = 55\times10^{-8}$ J; $U' = 1{,}1\times10^{-5}$ J. La batería entrega trabajo para polarizar el dieléctrico y esa energía queda almacenada en la configuración; por eso la energía final es mayor que la inicial.

</details>

---

### Ejercicio 14

a) en la región con ε<sub>1</sub> existe un campo eléctrico ***E<sub>1</sub>***, que forma un ángulo α con la dirección horizontal. Sea *W<sub>1</sub>* el trabajo requerido para transportar a velocidad constante una carga *Q* desde A hasta B. Calcule el trabajo *W<sub>2</sub>* para transportarla entre B y D en términos de ε<sub>1</sub>, ε<sub>2</sub> y *W<sub>1</sub>*;

b) calcule el valor de la densidad de carga de polarización en A y en D.

![Figura del ejercicio 14](img/ej-14.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Geometría.** A, B y D son superficies verticales: el medio 1 ocupa de A a B (espesor $d$) y el medio 2 de B a D (espesor $2d$). La dirección **horizontal** es la **normal** a las superficies. La carga se mueve horizontalmente, así que solo importa la componente normal del campo.

**Paso 2 — Trabajo en el medio 1.** El campo es uniforme en cada medio:

$$W_1 = Q\ E_{1N}\ d = Q\ E_1\cos\alpha\ d$$

**Paso 3 — Componente normal en el medio 2.** Sin carga libre en la interfaz, $D_{1N} = D_{2N}$, es decir $\varepsilon_1E_{1N} = \varepsilon_2E_{2N}$:

$$E_{2N} = \frac{\varepsilon_1}{\varepsilon_2}E_{1N}$$

**Paso 4 — Trabajo en el medio 2** (espesor $2d$):

$$W_2 = Q\ E_{2N}\ 2d = Q\ E_{1N}\frac{\varepsilon_1}{\varepsilon_2}\ 2d = 2\frac{\varepsilon_1}{\varepsilon_2}W_1$$

**Paso 5 — Polarización (ítem b).** La densidad de carga de polarización en una superficie es la componente normal de $\vec P = (\varepsilon - \varepsilon_0)\vec E$:

$$\sigma_{PA} = (\varepsilon_1 - \varepsilon_0)E_{1N} = (\varepsilon_1 - \varepsilon_0)|E_1|\cos\alpha \qquad \sigma_{PD} = (\varepsilon_2 - \varepsilon_0)E_{2N} = (\varepsilon_2 - \varepsilon_0)\frac{\varepsilon_1}{\varepsilon_2}|E_1|\cos\alpha$$

(En valor absoluto; en A la polarización es negativa porque es la cara por donde "entra" el campo.)

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Dos dieléctricos ($\varepsilon_1$ y $\varepsilon_2$) separados por una superficie vertical. En el primero hay un campo $\vec E_1$ que forma un ángulo $\alpha$ con la horizontal.
- **a)** Si llevar una carga $Q$ de A a B (en el medio 1, distancia $d$) cuesta $W_1$, ¿cuánto cuesta llevarla de B a D (en el medio 2, distancia $2d$)? **b)** La carga de polarización por unidad de área en A y en D.

**La idea, desde cero.** El trabajo para mover una carga a velocidad constante contra un campo uniforme es $W = Q\ E\ \ell$, usando solo la componente del campo a lo largo del camino. Acá el camino es horizontal, perpendicular a las superficies, así que importa la componente **normal** del campo. Al pasar de un medio a otro sin carga libre en la superficie, se conserva la componente normal de $\vec D = \varepsilon\vec E$, así que $E_N$ se divide por $\varepsilon_2/\varepsilon_1$. La carga de polarización por unidad de área en una cara del dieléctrico es la componente normal de $\vec P = (\varepsilon - \varepsilon_0)\vec E$.

**Resolución explicada.**

**Deducción del trabajo.** Para mover la carga a velocidad constante hay que hacer una fuerza igual y opuesta a la eléctrica, $-Q\vec E$. Su trabajo es $W = \int(-Q\vec E)\cdot d\vec l$. El camino es horizontal (normal a las superficies) y el campo es uniforme, así que solo cuenta la componente normal: $|W| = Q\ E_N\ \ell$.

**Deducción de la condición de contorno.** Gauss para $\vec D$ en una cajita chata que cruza la superficie, sin carga libre en ella: $D_{1N} = D_{2N}$, es decir $\varepsilon_1E_{1N} = \varepsilon_2E_{2N}$.

**Paso 1 — Medio 1.** $E_{1N} = E_1\cos\alpha$ (el ángulo es con la horizontal, que es la normal). De A a B hay $d$: $W_1 = Q\ E_1\cos\alpha\ d$.

**Paso 2 — Medio 2.** Por la condición de contorno, $E_{2N} = \dfrac{\varepsilon_1}{\varepsilon_2}E_{1N}$. De B a D hay $2d$:

$$W_2 = Q\ E_{2N}\ 2d = 2\frac{\varepsilon_1}{\varepsilon_2}\ Q\ E_{1N}\ d = 2\frac{\varepsilon_1}{\varepsilon_2}W_1$$

**Paso 3 — Ítem b).** De $\vec D = \varepsilon_0\vec E + \vec P$ y $\vec D = \varepsilon\vec E$ sale $\vec P = (\varepsilon - \varepsilon_0)\vec E$. La carga de polarización por unidad de área en una cara es la componente de $\vec P$ normal a esa cara:

$$|\sigma_{PA}| = (\varepsilon_1 - \varepsilon_0)E_1\cos\alpha \qquad |\sigma_{PD}| = (\varepsilon_2 - \varepsilon_0)\frac{\varepsilon_1}{\varepsilon_2}E_1\cos\alpha$$

</details>

</details>

**Respuesta:**

- a) $W_1 = QE_{1N}\times d = QE_1\cos\alpha\times d$; $W_2 = QE_{2N}\times2d = QE_{1N}\dfrac{\varepsilon_1}{\varepsilon_2}\times2d = 2\dfrac{\varepsilon_1}{\varepsilon_2}W_1$
- b) $\sigma_{PA} = (\varepsilon_1 - \varepsilon_0)|E_1|\cos\alpha$; $\sigma_{PD} = (\varepsilon_2 - \varepsilon_0)(\varepsilon_1/\varepsilon_2)|E_1|\cos\alpha$

</details>

---

### Ejercicio 15

Tres de las siguientes afirmaciones son correctas. Indique cuáles son.

- Dos capacitores iguales en paralelo almacenan el doble de energía que conectados en serie.
- La capacidad de un capacitor se duplica si se duplica la ddp a la que se lo conecta.
- El vector polarización es una medida del número de dipolos orientados por unidad de volumen.
- La capacidad de un capacitor puede aumentar o disminuir cuando se lo llena con un dieléctrico.
- El vector desplazamiento se asocia siempre a la carga total.
- La capacidad de un sistema es un factor puramente geométrico, siempre positivo.
- La componente normal de ***D*** se conserva si σ<sub>P</sub>=0 en la superficie de separación de los medios
- La polarizabilidad de un medio aumenta con la temperatura.
- El vector desplazamiento se asocia a la carga libre y el CE a la carga total.
- Un capacitor es un sistema almacenador de carga eléctrica.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

- "Paralelo almacena el doble que serie": **falso**. A la misma $V$: en paralelo, $C_{eq} = 2C$ y $U = CV^2$; en serie, $C_{eq} = C/2$ y $U = CV^2/4$. Es **cuatro** veces.
- "C se duplica si se duplica la ddp": **falso**. $C$ no depende de $V$.
- "$\vec P$ mide los dipolos orientados por unidad de volumen": **verdadero**. $\vec P = n\vec p$.
- "C puede aumentar o disminuir con un dieléctrico": **falso**. $K > 1$, así que siempre aumenta.
- "$\vec D$ se asocia siempre a la carga total": **falso**. A la carga libre.
- "C es geométrico, siempre positivo": **verdadero** (incluye el material, pero no depende de $Q$ ni de $V$).
- "$D_n$ se conserva si $\sigma_P = 0$": **falso**. La condición es $\sigma_{libre} = 0$.
- "La polarizabilidad aumenta con T": **falso**. La agitación térmica desordena los dipolos.
- "$\vec D$ a la carga libre y $\vec E$ a la total": **verdadero**.
- "Un capacitor almacena carga": **falso** según la guía. Su carga neta es nula; lo que almacena es **energía** (separa cargas).

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Diez afirmaciones sobre capacitores y dieléctricos; tres son correctas. Encontrarlas.

**La idea, desde cero.** Lo que hay que tener claro: $C$ depende solo de la geometría y del material (no de $Q$ ni de $V$); un dieléctrico siempre **aumenta** la capacidad, porque $\varepsilon_R > 1$; $\vec D$ está asociado a la carga libre y $\vec E$ a la carga total; $\vec P$ cuenta los dipolos orientados por unidad de volumen. La energía guardada es $\tfrac12CV^2$, y a la misma $V$ dos capacitores iguales valen $2C$ en paralelo y $C/2$ en serie.

**Resolución explicada**, afirmación por afirmación.

1. *Energía en paralelo y en serie.* A la misma $V$, con $U = \tfrac12C_{eq}V^2$: en paralelo $C_{eq} = 2C$ y $U = CV^2$; en serie $C_{eq} = C/2$ y $U = \tfrac14CV^2$. Es el cuádruple, no el doble: **falsa**.
2. *$C$ y la tensión.* $C = \varepsilon A/d$ sale solo de la geometría y del material. Si se duplica $V$, se duplica $Q$ y el cociente no cambia: **falsa**.
3. *Polarización.* $\vec P$ es el momento dipolar por unidad de volumen, $\vec P = n\ \vec p$: **verdadera**.
4. *Dieléctrico y capacidad.* $C = \varepsilon_R\varepsilon_0A/d$ con $\varepsilon_R > 1$ siempre (el material solo puede debilitar el campo): la capacidad siempre aumenta. **Falsa**.
5. *$\vec D$ y la carga total.* Gauss para $\vec D$ cuenta solo la carga libre: **falsa**.
6. *$C$ geométrica y positiva.* Depende de la forma y del material, nunca de $Q$ ni de $V$, y es positiva: **verdadera**.
7. *$D_n$ se conserva si $\sigma_P = 0$.* La cajita de Gauss para $\vec D$ da $D_{2n} - D_{1n} = \sigma_{libre}$: la condición es sin carga **libre**. **Falsa**.
8. *Polarizabilidad y temperatura.* Con más temperatura, la agitación desordena los dipolos y se polariza menos: **falsa**.
9. *$\vec D$ con la libre, $\vec E$ con la total.* Gauss para $\vec E$ usa la carga total y para $\vec D$ la libre: **verdadera**.
10. *Almacena carga.* Sus placas tienen $+Q$ y $-Q$: la carga neta es cero. Lo que guarda es **energía**. Falsa según la guía.

</details>

</details>

**Respuesta:**

- El vector polarización es una medida del número de dipolos orientados por unidad de volumen.
- La capacidad de un sistema es un factor puramente geométrico, siempre positivo.
- El vector desplazamiento se asocia a la carga libre y el CE a la carga total.

</details>

---

[← Parte 1](practica.md) (ejercicios 1 a 7, con la introducción y el índice de ejercicios).
