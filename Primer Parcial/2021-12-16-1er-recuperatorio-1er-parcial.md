# 1er Recuperatorio del 1er Parcial — 16/12/2021

[Enunciado original (PDF)](Aula%20Virtual/2021-12-16%20-%201er%20Recuperatorio%201er%20Parcial.pdf) · [Resolución del profesor (PDF)](Aula%20Virtual/2021-12-16%20-%201er%20Recuperatorio%201er%20Parcial%20-%20Resoluci%C3%B3n.pdf) · Temas: circuitos con capacitores y efecto Joule, Carnot, anillo cargado, Gauss en cilindros, hilo cargado.

Cada ejercicio tiene un botón **Solución** con la respuesta y, adentro, un botón **Solución paso a paso** con la resolución corta (fórmulas y cuentas). Dentro de ese está **Solución paso a paso desde 0**, que traduce el enunciado, explica la teoría desde cero y deduce cada fórmula. No hay resolución oficial de este examen en el aula virtual: las soluciones son propias.

Volver al [índice de parciales](README.md).

---

### Ejercicio 1

Considere el circuito de la figura. En caso de ser posible, responda las siguientes preguntas asumiendo el estado estacionario en todos los casos.

**a)** Si se conecta un capacitor de 200 μF en serie con la resistencia R, ¿qué carga adquirirá?

**b)** Suponga ahora que el capacitor se encuentra en serie con la resistencia de 2 Ω. Si la lectura del amperímetro es de 1 A, ¿cuál es el valor de R?

**c)** En el caso del ítem anterior, ¿qué variación de temperatura experimentará, en un lapso de 4 minutos, una masa de 50 g de agua líquida encerrada en un recipiente adiabático junto con la resistencia de 6 Ω? (C<sub>agua</sub>=1 cal/(g <sup>0</sup>C); 1 cal=4,18 J).

![Figura del ejercicio 1](img/2021-12-16-ej1.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Estructura.** Después de la 6 Ω, el nodo superior baja al grupo de tres resistencias en paralelo (1 Ω con amperímetro, 2 Ω y 1 Ω). La rama de R va desde ese mismo nodo hasta la línea inferior por la derecha: está **en paralelo** con el grupo.

**Ítem a.**

**Paso 1 — Rama de R abierta.** En estacionario no circula corriente por el capacitor, así que la rama R + C no lleva corriente. Queda $15\ \text{V} = (6 + R_\parallel)I$, con $R_\parallel = (1 + \tfrac12 + 1)^{-1} = 0{,}4\ \Omega$:

$$I = \frac{15}{6{,}4}\ \text{A} = 2{,}34\ \text{A}$$

**Paso 2 — Tensión del capacitor.** R no tiene caída (no hay corriente), así que el capacitor está a la tensión del paralelo:

$$V_C = R_\parallel I = \frac{15}{16}\ \text{V} \qquad Q = CV_C = 200\ \mu\text{F}\cdot0{,}9375\ \text{V} = 187{,}5\ \mu\text{C}$$

**Ítem b.**

**Paso 3 — Rama de 2 Ω abierta.** Quedan las dos de 1 Ω en paralelo ($0{,}5\ \Omega$). El amperímetro marca 1 A, así que $V_p = 1$ V y la otra de 1 Ω también lleva 1 A: el grupo lleva $I_2 = 2$ A.

**Paso 4 — Malla.** $15 = 6I_1 + V_p$, de donde $I_1 = \dfrac{14}{6} = \dfrac73$ A. Por R pasa $I_3 = I_1 - I_2 = \dfrac13$ A, con la misma tensión $V_p$:

$$R = \frac{V_p}{I_3} = \frac{1\ \text{V}}{1/3\ \text{A}} = 3\ \Omega$$

**Ítem c.**

**Paso 5 — Calor en la de 6 Ω.** $P = 6\cdot(7/3)^2 = 32{,}67$ W $= 7{,}815$ cal/s. En $t = 240$ s:

$$Q = P\ t = 1875{,}6\ \text{cal} = m\ c\ \Delta T \quad\Rightarrow\quad \Delta T = \frac{1875{,}6}{50\cdot1}\ ^\circ\text{C} = 37{,}5\ ^\circ\text{C}$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- El circuito de 15 V con una 6 Ω, un grupo de tres resistencias en paralelo (1 Ω con amperímetro, 2 Ω y 1 Ω) y una rama con $R$, todo en estado estacionario.
- **a)** La carga de un capacitor de 200 μF puesto en serie con $R$. **b)** Con el capacitor en serie con la 2 Ω y el amperímetro marcando 1 A, el valor de $R$. **c)** Cuánto se calientan 50 g de agua en 4 minutos con la 6 Ω sumergida.

**La idea, desde cero.** En **régimen estacionario** un capacitor está cargado y no deja pasar corriente: su rama es como un cable cortado. Su carga es $Q = CV$. En **paralelo**, todas las ramas tienen la misma tensión. Una resistencia convierte energía en calor a razón de $P = RI^2$ (**efecto Joule**), y el calor que sube la temperatura del agua es $Q = mc\Delta T$.

**Resolución explicada.**

**Paso 1 — Ítem a, circuito.** Sin corriente por la rama de $R$, queda la 6 Ω en serie con el grupo (0,4 Ω): $I = \frac{15}{6{,}4} = 2{,}34$ A.

**Paso 2 — Tensión del capacitor.** $R$ no lleva corriente, así que no tiene caída: el capacitor ve la tensión del grupo, $0{,}4\cdot2{,}34 = 0{,}9375$ V. $Q = 200\ \mu\text{F}\cdot0{,}9375\ \text{V} = 187{,}5$ μC.

**Paso 3 — Ítem b.** Sin la rama de 2 Ω, quedan las dos de 1 Ω. El amperímetro marca 1 A: la tensión del grupo es 1 V, y por la otra 1 Ω también pasa 1 A.

**Paso 4 — Malla.** La 6 Ω se queda con 14 V: lleva $\frac73$ A. Por $R$ pasa lo que no va al grupo: $\frac73 - 2 = \frac13$ A, con 1 V. $R = 3$ Ω.

**Paso 5 — Ítem c.** $P = 6\cdot\left(\frac73\right)^2 = 32{,}7$ W. En 240 s: 7840 J $= 1875{,}6$ cal. $\Delta T = \frac{1875{,}6}{50\cdot1} = 37{,}5$ °C.

</details>

</details>

**Respuesta:** a) $Q = 187{,}5\ \mu\text{C}$; b) $R = 3\ \Omega$; c) $\Delta T = 37{,}5\ ^\circ\text{C}$

</details>

---

### Ejercicio 2

Una máquina de Carnot opera entre un foco frío a 0<sup>0</sup>C y uno caliente a 100<sup>0</sup>C.

**a)** Sabiendo que el calor absorbido por ciclo es de 80 J, determine el calor cedido y el trabajo realizado.

**b)** Considere una máquina real que opera entre las mismas fuentes que la de Carnot, y cuyo rendimiento es la mitad que el de aquella. Si su trabajo en cada ciclo es de 15 J, ¿cuál es el calor cedido?

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Carnot (ítem a).** $T_1 = 373$ K, $T_2 = 273$ K:

$$\frac{Q_C}{Q_A} = -\frac{T_2}{T_1} \quad\Rightarrow\quad Q_C = -80\cdot\frac{273}{373}\ \text{J} = -58{,}55\ \text{J} \qquad W = Q_A + Q_C = 21{,}45\ \text{J}$$

**Paso 2 — Máquina real (ítem b).** $\varepsilon_{CAR} = 1 - 273/373 = 0{,}268$ y $\varepsilon_R = 0{,}134$:

$$Q_A = \frac{W}{\varepsilon_R} = \frac{15}{0{,}134}\ \text{J} = 111{,}9\ \text{J} \qquad Q_C = W - Q_A = -96{,}9\ \text{J}$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Una máquina de Carnot entre 0 °C y 100 °C.
- **a)** Si absorbe 80 J por ciclo, cuánto calor cede y cuánto trabajo hace. **b)** Una máquina real con la mitad de rendimiento que hace 15 J por ciclo: cuánto calor cede.

**La idea, desde cero.** Una **máquina térmica** toma calor $Q_A$ de un foco caliente, convierte una parte en trabajo $W$ y tira el resto $Q_C$ a un foco frío. Por el primer principio, en un ciclo completo $W = Q_A + Q_C$ (con $Q_C$ negativo porque sale). El **rendimiento** es $\eta = \frac{W}{Q_A}$. La de **Carnot** es la mejor posible entre dos temperaturas, y para ella $\frac{\lvert Q_C\rvert}{Q_A} = \frac{T_C}{T_A}$, con temperaturas en kelvin.

**Resolución explicada.**

**Deducción de $\frac{\lvert Q_C\rvert}{Q_A} = \frac{T_C}{T_A}$** (atajo). En el ciclo de Carnot el calor se intercambia solo en las dos isotermas. En una isoterma de gas ideal $Q = nRT\ln\frac{V_f}{V_i}$, y las dos adiabáticas hacen que las relaciones de volumen de las dos isotermas sean iguales. Al dividir, queda solo el cociente de temperaturas.

**Paso 1 — Kelvin.** $T_A = 373$ K, $T_C = 273$ K.

**Paso 2 — Ítem a.** $\lvert Q_C\rvert = 80\cdot\frac{273}{373} = 58{,}55$ J cedidos. $W = 80 - 58{,}55 = 21{,}45$ J.

**Paso 3 — Rendimientos.** Carnot: $1 - \frac{273}{373} = 0{,}268$. La real: la mitad, 0,134.

**Paso 4 — Ítem b.** $Q_A = \frac{15}{0{,}134} = 111{,}9$ J. Cede $111{,}9 - 15 = 96{,}9$ J.

</details>

</details>

**Respuesta:** a) $Q_C = -58{,}55$ J, $W = 21{,}45$ J; b) $Q_C = -96{,}9$ J

</details>

---

### Ejercicio 3

Un anillo de radio R tiene una de sus mitades cargada uniformemente con densidad λ<sub>1</sub>=7 μC/m, y la otra mitad cargada uniformemente con densidad λ<sub>2</sub>. Sabiendo que el módulo del campo eléctrico en el centro del anillo es 2kλ<sub>1</sub>/R, determine todos los posibles valores de λ<sub>2</sub>, en caso de que existan.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Campo de una semicircunferencia en su centro.** Con la fórmula del arco (ver [teoría](../2%20-%20Electrost%C3%A1tica/teoria.md#arco-de-circunferencia-en-el-centro)), una semicircunferencia uniforme da $\dfrac{2k\lambda}{R}$, apuntando alejándose de ella (si $\lambda > 0$).

**Paso 2 — Superposición.** Con λ₁ en la mitad superior y λ₂ en la inferior:

$$\vec E_0 = \frac{2k}{R}(\lambda_2 - \lambda_1)\ \hat\jmath$$

**Paso 3 — Condición.**

$$\frac{2k}{R}|\lambda_2 - \lambda_1| = \frac{2k\lambda_1}{R} \quad\Rightarrow\quad \lambda_2 - \lambda_1 = \pm\lambda_1$$

Dos soluciones: $\lambda_2 = 2\lambda_1$ o $\lambda_2 = 0$.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Un anillo de radio $R$: una mitad con $\lambda_1 = 7$ μC/m y la otra con $\lambda_2$ desconocida. El campo en el centro vale $\frac{2k\lambda_1}{R}$.
- **Qué piden:** los valores posibles de $\lambda_2$.

**La idea, desde cero.** El campo de una semicircunferencia uniforme en su centro se obtiene sumando sus pedacitos, todos a distancia $R$. Las componentes a lo largo del diámetro se cancelan de a pares y queda la perpendicular. Por **superposición**, el campo del anillo es la suma del de cada mitad. Como se conoce solo el módulo, puede haber dos soluciones.

**Resolución explicada.**

**Deducción del campo de la semicircunferencia** (atajo: $\frac{2k\lambda}{R}$). Cada pedacito $\lambda R\ d\phi$ da $\frac{k\lambda\ d\phi}{R}$; la componente que no se cancela lleva $\mathrm{sen}\ \phi$. $\int_0^\pi\mathrm{sen}\ \phi\ d\phi = 2$, así que $E = \frac{2k\lambda}{R}$, alejándose de la mitad si es positiva.

**Paso 1 — Superposición.** La mitad de arriba empuja hacia abajo y la de abajo hacia arriba: $E = \frac{2k}{R}(\lambda_2 - \lambda_1)$, a lo largo del eje vertical.

**Paso 2 — Condición.** $\lvert\lambda_2 - \lambda_1\rvert = \lambda_1$: o $\lambda_2 - \lambda_1 = \lambda_1$, o $\lambda_2 - \lambda_1 = -\lambda_1$.

**Paso 3 — Soluciones.** $\lambda_2 = 14$ μC/m (el campo apunta hacia arriba) o $\lambda_2 = 0$ (solo cuenta la mitad de arriba).

</details>

</details>

**Respuesta:** $\lambda_2 = 14\ \mu\text{C}$/m o $\lambda_2 = 0$

</details>

---

### Ejercicio 4

En una primera experiencia, se dispone de un cilindro muy largo de radio 8 cm, que tiene una densidad de carga en volumen uniforme 600 μC/m<sup>3</sup>. En una segunda experiencia, independiente de la primera, se considera un segundo cilindro, también muy largo pero de radio 12 cm, que tiene densidad de carga en superficie uniforme. Se observa que la intensidad del campo eléctrico en un punto a 3 cm de distancia del eje del primer cilindro coincide con la intensidad del campo en un punto a 15 cm de distancia del eje del segundo cilindro. Se pide determinar el trabajo realizado por un agente externo al desplazar sin aceleración una carga q=5 μC desde un punto a 10 cm del eje del segundo cilindro, hasta un punto a 11 cm de ese mismo eje.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Campo dentro del segundo cilindro.** Toda su carga está en la **superficie** ($r = 12$ cm). Por Gauss, un cilindro coaxial de radio $r < 12$ cm no encierra carga, así que $E = 0$ en todo el interior.

**Paso 2 — Trabajo.** Los puntos a 10 cm y 11 cm están **dentro** del segundo cilindro. Sin campo, el potencial es constante y no hace falta trabajo:

$$W = q\ [V(11\ \text{cm}) - V(10\ \text{cm})] = 0$$

Los datos de la primera experiencia sirven para hallar $\sigma$ (y el campo **afuera**), pero no se necesitan para la pregunta.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Un primer cilindro con carga uniforme en volumen y un segundo cilindro, de 12 cm de radio, con carga solo en su superficie. Los dos son muy largos.
- **Qué piden:** el trabajo externo para llevar 5 μC desde 10 cm hasta 11 cm del eje del segundo cilindro.

**La idea, desde cero.** La **ley de Gauss**: el flujo por una superficie cerrada es la carga encerrada sobre $\varepsilon_0$. Con simetría cilíndrica, sobre un cilindro coaxial el flujo es $E\cdot2\pi rh$. Si no se encierra carga, el campo es cero. Sin campo, el potencial no cambia, y el trabajo para mover una carga, $W = q\Delta V$, es cero.

**Resolución explicada.**

**Paso 1 — Adentro del segundo cilindro.** Toda la carga está en $r = 12$ cm. Un cilindro gaussiano de radio menor no encierra nada: $E\cdot2\pi rh = 0$, así que $E = 0$.

**Paso 2 — Trabajo.** 10 y 11 cm están adentro. Con potencial constante, $W = 0$.

**Paso 3 — Datos de más.** La primera experiencia permitiría hallar $\sigma$ y el campo afuera, pero la pregunta es adentro: no hace falta.

</details>

</details>

**Respuesta:** $W = 0$ (dentro del segundo cilindro el campo es nulo).

</details>

---

### Ejercicio 5

Un hilo finito con densidad de carga uniforme λ=20 μC/m se halla sobre el eje de las X, entre los puntos x<sub>1</sub>=6 cm y x<sub>2</sub>=14 cm. Una carga q=8 μC se encuentra en x<sub>3</sub>=22 cm. Determine:

**a)** La fuerza electrostática sobre la carga.

**b)** El trabajo realizado por el campo cuando la carga se desplaza desde x<sub>3</sub> hasta x<sub>4</sub>=26 cm.

**Dato:** k=9 x 10<sup>9</sup> Nm<sup>2</sup>/C<sup>2</sup>.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Fuerza (ítem a).** Campo del hilo en un punto a su derecha:

$$\vec F = q\vec E = kq\lambda\left[\frac{1}{x_3 - x_2} - \frac{1}{x_3 - x_1}\right]\hat\imath = 9\times10^9\cdot8\times10^{-6}\cdot20\times10^{-6}\left[\frac{1}{0{,}08} - \frac{1}{0{,}16}\right]\text{N}\ \hat\imath = 9\ \text{N}\ \hat\imath$$

**Paso 2 — Potencial del hilo en $x > x_2$.**

$$V(x) = k\lambda\int_{x_1}^{x_2}\frac{dx'}{x - x'} = k\lambda\ln\left(\frac{x - x_1}{x - x_2}\right)$$

**Paso 3 — Trabajo (ítem b).**

$$W = -q\ [V(x_4) - V(x_3)] = kq\lambda\ln\left[\frac{(x_3 - x_1)(x_4 - x_2)}{(x_3 - x_2)(x_4 - x_1)}\right]$$

$$W = 1{,}44\cdot\ln\left(\frac{16\cdot12}{8\cdot20}\right)\ \text{J} = 1{,}44\cdot\ln(1{,}2)\ \text{J} = 0{,}263\ \text{J}$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Un hilo con $\lambda = 20$ μC/m sobre el eje $x$, de 6 a 14 cm, y una carga de 8 μC en $x = 22$ cm.
- **a)** La fuerza sobre la carga. **b)** El trabajo del campo al llevarla hasta 26 cm.

**La idea, desde cero.** Se parte el hilo en pedacitos $dq = \lambda\ dx'$, cada uno como carga puntual. Sobre el mismo eje, todos empujan en la misma dirección: el campo es la suma de $\frac{k\ dq}{(x - x')^2}$. El potencial es la suma de $\frac{k\ dq}{x - x'}$. El trabajo del campo es $W = -q\Delta V$.

**Resolución explicada.**

**Paso 1 — Campo.** $E = k\lambda\int_{x_1}^{x_2}\frac{dx'}{(x - x')^2} = k\lambda\left[\frac{1}{x - x_2} - \frac{1}{x - x_1}\right]$.

**Paso 2 — Fuerza (ítem a).** $F = kq\lambda\left[\frac{1}{0{,}08} - \frac{1}{0{,}16}\right] = 1{,}44\cdot6{,}25 = 9$ N, alejándose del hilo.

**Paso 3 — Potencial.** $V = k\lambda\int_{x_1}^{x_2}\frac{dx'}{x - x'} = k\lambda\ln\frac{x - x_1}{x - x_2}$.

**Paso 4 — Trabajo (ítem b).** $W = -q(V_4 - V_3) = kq\lambda\ln\frac{(x_3 - x_1)(x_4 - x_2)}{(x_3 - x_2)(x_4 - x_1)} = 1{,}44\ln1{,}2 = 0{,}263$ J. Positivo: el hilo repele a la carga y la ayuda a alejarse.

</details>

</details>

**Respuesta:** a) $\vec F = 9$ N $\hat\imath$; b) $W = 0{,}263$ J

</details>
