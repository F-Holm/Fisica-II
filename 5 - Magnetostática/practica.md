# Tema 5 — Magnetostática: ejercicios resueltos

Ejercicios de la [Guía de ejercicios de Magnetostática](Aula%20Virtual/Gu%C3%ADa%20de%20ejercicios%20-%20Magnetost%C3%A1tica.pdf). Los enunciados están copiados textualmente de la guía.

Cada ejercicio tiene un botón **Solución** con la respuesta. Adentro hay dos niveles de explicación, uno dentro del otro:

- **Solución paso a paso**: la resolución corta, con las fórmulas y las cuentas. Sirve para repasar o para controlar lo que hiciste.
- **Solución paso a paso desde 0** (dentro del anterior): para alguien que no sabe nada del tema. Arranca con **Qué piden, en palabras** (el enunciado traducido) y **La idea, desde cero** (la teoría necesaria, explicada sobre ese ejercicio), y después resuelve explicando cada paso y deduciendo cada fórmula desde su integral o su ley.

Los ejercicios 15 a 27 están en la [parte 2](practica-2.md): en una sola página GitHub no llega a mostrar todas las fórmulas.

Teoría: [resumen del tema](teoria.md). Constante: $\mu_0 = 4\pi\times10^{-7}$ T m/A. Versores: $\hat e_x$, $\hat e_y$, $\hat e_z$ (= $\hat\imath$, $\hat\jmath$, $\hat k$).

**⭐ Para el 2º Parcial:** 20 de los 27 ejercicios están marcados con ⭐. Hay de dos clases: los **parecidos a ejercicios de parcial** y los de **concepto base**, más simples, que sirven para entender lo que después se usa en el parcial. Si estudiás para el 2º Parcial, alcanza con hacer los marcados; los demás se pueden saltear.

| Bloque | Ejercicios |
|---|---|
| Cargas en campos magnéticos | [1](#ejercicio-1) ⭐ · [2](#ejercicio-2) ⭐ · [3](#ejercicio-3) ⭐ · [4](#ejercicio-4) ⭐ · [5](#ejercicio-5) ⭐ |
| Fuerza sobre conductores | [6](#ejercicio-6) ⭐ · [7](#ejercicio-7) ⭐ · [8](#ejercicio-8) · [9](#ejercicio-9) · [10](#ejercicio-10) |
| Hilos rectos | [11](#ejercicio-11) ⭐ · [12](#ejercicio-12) ⭐ · [13](#ejercicio-13) ⭐ · [14](#ejercicio-14) ⭐ · [15](practica-2.md#ejercicio-15) ⭐ · [16](practica-2.md#ejercicio-16) ⭐ · [17](practica-2.md#ejercicio-17) ⭐ · [18](practica-2.md#ejercicio-18) ⭐ · [19](practica-2.md#ejercicio-19) ⭐ |
| Espiras y solenoides | [20](practica-2.md#ejercicio-20) ⭐ · [21](practica-2.md#ejercicio-21) ⭐ · [22](practica-2.md#ejercicio-22) · [23](practica-2.md#ejercicio-23) · [24](practica-2.md#ejercicio-24) ⭐ · [25](practica-2.md#ejercicio-25) · [26](practica-2.md#ejercicio-26) |
| Conceptual | [27](practica-2.md#ejercicio-27) ⭐ |

---

### Ejercicio 1

⭐ **Sirve para el 2º Parcial** (parecido a ejercicios de parcial): practica el [tipo 7: Movimiento de una carga en un campo magnético](../Segundo%20Parcial/guia-de-resolucion-5-magnetostatica.md#7-movimiento-de-una-carga-en-un-campo-magn%C3%A9tico) de la guía de resolución.

Un haz de isótopos ${}^{56}_{26}Fe^{++}$ (masa *m=8,96 x 10<sup>−27</sup> kg*; carga *q=+3,2 ×10<sup>−19</sup> C*) ingresa por el punto A de la figura a una región del espacio donde existe un campo magnético de valor B = 0,1T. La energía de cada elemento del haz es de 10 keV.

a) justifique cuál es la dirección y el sentido del campo ***B***;

b) calcule el valor de la distancia AC. (1 keV= 1,6 × 10<sup>−16</sup> J).

![Figura del ejercicio 1](img/ej-01.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Dirección de B (ítem a).** El ion entra en A moviéndose hacia $+x$ y describe una semicircunferencia hacia abajo, hasta C. En A, la fuerza tiene que apuntar hacia el centro de la circunferencia, es decir hacia $-\hat e_y$. Con $q > 0$:

$$\vec F = q\ v\ \hat e_x\times\vec B = -F\ \hat e_y$$

Como $\hat e_x\times\hat e_z = -\hat e_y$, el campo tiene que ser $\vec B = B_0\ \hat e_z$ (saliente de la hoja). Además, $\vec B$ tiene que ser perpendicular a la velocidad para que la trayectoria sea una circunferencia en el plano XY.

**Paso 2 — Velocidad.** La energía es toda cinética:

$$E = \tfrac12mv^2 \quad\Rightarrow\quad v = \sqrt{\frac{2E}{m}}$$

**Paso 3 — Distancia AC.** A y C son extremos de un diámetro:

$$AC = 2R_{CICL} = 2\ \frac{mv}{qB} = \frac{2\sqrt{2mE}}{qB}$$

**Paso 4 — Cálculo.** $E = 10\ \text{keV} = 1{,}6\times10^{-15}$ J:

$$v = \sqrt{\frac{2\cdot1{,}6\times10^{-15}}{8{,}96\times10^{-27}}}\ \tfrac{\text{m}}{\text{s}} = 5{,}98\times10^5\ \tfrac{\text{m}}{\text{s}}$$

$$AC = 2\cdot\frac{8{,}96\times10^{-27}\cdot5{,}98\times10^5}{3{,}2\times10^{-19}\cdot0{,}1}\ \text{m} = 0{,}335\ \text{m}$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Iones de hierro (masa y carga dadas) con energía de 10 keV entran por A a una zona con campo de 0,1 T, dan media vuelta y salen por C.
- **a)** Hacia dónde apunta el campo. **b)** La distancia entre A y C.

**La idea, desde cero.** Una carga $q$ que se mueve con velocidad $\vec v$ dentro de un campo magnético $\vec B$ siente la fuerza $\vec F = q\ \vec v\times\vec B$. Esa fuerza es siempre perpendicular a la velocidad, así que no cambia la rapidez de la carga: solo la desvía. Si la carga entra perpendicular a un campo uniforme, describe una circunferencia, y la fuerza magnética cumple el papel de fuerza centrípeta:

$$\lvert q\rvert vB = \frac{mv^2}{r} \quad\Rightarrow\quad r = \frac{mv}{\lvert q\rvert B} \qquad T = \frac{2\pi r}{v} = \frac{2\pi m}{\lvert q\rvert B}$$

El período no depende de la velocidad: una carga más rápida da una vuelta más grande en el mismo tiempo. Acá los iones dan media vuelta, así que AC es un diámetro. La velocidad sale de la energía cinética, $E = \tfrac12mv^2$. El sentido del campo se obtiene pidiendo que la fuerza en A apunte hacia el centro de la circunferencia.

**Resolución explicada.**

**Deducción del radio** (atajo: $r = mv/\lvert q\rvert B$). La fuerza magnética es perpendicular a la velocidad: no cambia la rapidez, solo la dirección, y el movimiento es circular uniforme. En un movimiento circular, la fuerza hacia el centro tiene que valer $mv^2/r$ (Newton con la aceleración centrípeta). Con $\vec v\perp\vec B$, $\lvert\vec F\rvert = \lvert q\rvert vB$:

$$\lvert q\rvert vB = \frac{mv^2}{r} \quad\Rightarrow\quad r = \frac{mv}{\lvert q\rvert B}$$

**Paso 1 — Ítem a): sentido del campo.** En A el ion va hacia $+x$ y empieza a curvarse hacia abajo, así que el centro de la circunferencia está abajo: la fuerza en A apunta a $-\hat e_y$. Se prueba con $\vec B$ saliente ($+\hat e_z$): $q\ v\hat e_x\times B\hat e_z = qvB\ (\hat e_x\times\hat e_z) = -qvB\ \hat e_y$ ✓. Con $q > 0$ el campo es saliente. (Si fuera entrante, la fuerza apuntaría hacia arriba.)

**Paso 2 — Velocidad.** La energía de 10 keV es cinética: $E = \tfrac12mv^2$, con $E = 10\cdot1{,}6\times10^{-16} = 1{,}6\times10^{-15}$ J:

$$v = \sqrt{\frac{2E}{m}} = \sqrt{\frac{3{,}2\times10^{-15}}{8{,}96\times10^{-27}}}\ \tfrac{\text{m}}{\text{s}} = 5{,}98\times10^5\ \tfrac{\text{m}}{\text{s}}$$

**Paso 3 — Ítem b).** El ion da media vuelta: entra por A y sale por C, en el otro extremo del diámetro. Entonces $AC = 2r$:

$$AC = \frac{2mv}{qB} = \frac{2\cdot8{,}96\times10^{-27}\cdot5{,}98\times10^5}{3{,}2\times10^{-19}\cdot0{,}1}\ \text{m} = 0{,}335\ \text{m}$$

</details>

</details>

**Respuesta:** a) $\vec B = B_0\ \hat e_z$; b) $2R_{CICL} = 2\dfrac{mv}{qB} \approx 0{,}336$ m

</details>

---

### Ejercicio 2

⭐ **Sirve para el 2º Parcial** (parecido a ejercicios de parcial): practica el [tipo 7: Movimiento de una carga en un campo magnético](../Segundo%20Parcial/guia-de-resolucion-5-magnetostatica.md#7-movimiento-de-una-carga-en-un-campo-magn%C3%A9tico) de la guía de resolución.

Una partícula de masa $m$ =1,67x10<sup>-27</sup> kg y carga ***q*** =1,6x10<sup>-19</sup> C se desplaza con una velocidad de 10<sup>6</sup> m/s describiendo una circunferencia en un plano perpendicular a un campo de inducción magnética ***B***. El módulo de dicho campo es de 1,75 T. Halle el valor de la frecuencia de giro de la partícula.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Período del MCU.** De $|q|vB = mv^2/R$ sale $R = mv/(|q|B)$, y entonces $T = \dfrac{2\pi R}{v} = \dfrac{2\pi m}{|q|B}$.

**Paso 2 — Frecuencia.** $f = 1/T$:

$$f = \frac{|q|B}{2\pi m}$$

La velocidad no interviene: la frecuencia de ciclotrón no depende de la rapidez.

**Paso 3 — Cálculo.**

$$f = \frac{1{,}6\times10^{-19}\cdot1{,}75}{2\pi\cdot1{,}67\times10^{-27}}\ \text{Hz} = 2{,}67\times10^7\ \text{Hz} = 26{,}7\ \text{MHz}$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Una partícula (masa y carga dadas) gira en circunferencia a $10^6$ m/s, perpendicular a un campo de 1,75 T.
- **Qué piden:** cuántas vueltas da por segundo (la frecuencia de giro).

**La idea, desde cero.** Una carga $q$ que se mueve con velocidad $\vec v$ dentro de un campo magnético $\vec B$ siente la fuerza $\vec F = q\ \vec v\times\vec B$. Esa fuerza es siempre perpendicular a la velocidad, así que no cambia la rapidez de la carga: solo la desvía. Si la carga entra perpendicular a un campo uniforme, describe una circunferencia, y la fuerza magnética cumple el papel de fuerza centrípeta:

$$\lvert q\rvert vB = \frac{mv^2}{r} \quad\Rightarrow\quad r = \frac{mv}{\lvert q\rvert B} \qquad T = \frac{2\pi r}{v} = \frac{2\pi m}{\lvert q\rvert B}$$

El período no depende de la velocidad: una carga más rápida da una vuelta más grande en el mismo tiempo. La frecuencia es la inversa del período, $f = 1/T$.

**Resolución explicada.**

**Deducción del período** (atajo: $T = 2\pi m/\lvert q\rvert B$). De Newton con la fuerza centrípeta, $\lvert q\rvert vB = mv^2/r$, sale $r = mv/(\lvert q\rvert B)$. Una vuelta es un recorrido de $2\pi r$ a rapidez $v$, así que tarda

$$T = \frac{2\pi r}{v} = \frac{2\pi}{v}\cdot\frac{mv}{\lvert q\rvert B} = \frac{2\pi m}{\lvert q\rvert B}$$

La $v$ se simplifica: si la partícula va más rápido, la vuelta es más grande en la misma proporción, y tarda lo mismo.

**Paso 1 — Frecuencia.** La frecuencia es cuántas vueltas por segundo, la inversa del período:

$$f = \frac1T = \frac{\lvert q\rvert B}{2\pi m}$$

**Paso 2 — Números.** El dato de la velocidad ($10^6$ m/s) no hace falta:

$$f = \frac{1{,}6\times10^{-19}\cdot1{,}75}{2\pi\cdot1{,}67\times10^{-27}}\ \text{Hz} = 2{,}67\times10^7\ \text{Hz} = 26{,}7\ \text{MHz}$$

</details>

</details>

**Respuesta:** $f = \dfrac{|q||\vec B|}{2\pi m} = 26{,}7$ MHz

</details>

---

### Ejercicio 3

⭐ **Sirve para el 2º Parcial** (concepto base): ejercicio más simple que ayuda a entender el [tipo 7: Movimiento de una carga en un campo magnético](../Segundo%20Parcial/guia-de-resolucion-5-magnetostatica.md#7-movimiento-de-una-carga-en-un-campo-magn%C3%A9tico) de la guía de resolución. Practica la dirección de la fuerza $q\ \vec v\times\vec B$ y cómo depende del signo de la carga, sin cuentas.

Una carga *q* > 0 ingresa a la región entre las placas de un capacitor plano. El espacio entre las placas es vacío, y en él existe un campo magnético uniforme ***B***, como indica la figura. Discuta cuáles son las tres afirmaciones correctas

- La carga se desviará hacia la placa positiva si |***v***×***B*** | > |***E***|.
- La carga no se desvía porque está en vacío.
- La carga no se desvía si E=0.
- La carga no se desvía si B=0.
- La carga sigue una trayectoria rectilínea si |***v***×***B*** | = |***E***|.
- Si B=0 la carga se acelera hacia la placa positiva.
- Si se invierte el sentido de B la carga se desvía hacia la placa positiva.
- Si se invierte el sentido de B la carga se desvía hacia la placa negativa.
- El signo de q es irrelevante y que se desvíe o no, depende sólo de ***v***, ***B***, ***E***.

![Figura del ejercicio 3](img/ej-03.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Fuerza eléctrica.** El campo $\vec E$ va de la placa + (arriba) a la − (abajo). Con $q > 0$, $\vec F_E = q\vec E$ apunta **hacia abajo** (hacia la placa negativa), con módulo $qE$.

**Paso 2 — Fuerza magnética.** $\vec v = v\ \hat e_x$, $\vec B = -B\ \hat e_z$ (entrante):

$$\vec F_M = q\ v\ \hat e_x\times(-B\ \hat e_z) = qvB\ \hat e_y$$

Apunta **hacia arriba** (placa positiva), con módulo $qvB$.

**Paso 3 — Analizar cada afirmación.**

- Se desvía hacia la positiva si $|\vec v\times\vec B| > |\vec E|$: **verdadero**. La magnética le gana a la eléctrica.
- "No se desvía porque está en vacío": **falso**. Hay campos.
- "No se desvía si $E = 0$": **falso**. Queda la fuerza magnética.
- "No se desvía si $B = 0$": **falso**. Queda la eléctrica.
- Trayectoria rectilínea si $|\vec v\times\vec B| = |\vec E|$: **verdadero** (selector de velocidades).
- "Si $B = 0$ se acelera hacia la positiva": **falso**. Hacia la negativa.
- "Si se invierte $B$ se desvía hacia la positiva": **falso**.
- "Si se invierte $B$ se desvía hacia la negativa": **verdadero**. Ambas fuerzas quedan hacia abajo.
- "El signo de $q$ es irrelevante…": **falso** como está escrito. La condición de no desviarse ($v = E/B$) no depende del signo, pero hacia dónde se desvía sí.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Una carga positiva entra entre las placas de un capacitor, donde hay a la vez un campo eléctrico (de la placa + a la −) y un campo magnético entrante.
- **Qué piden:** elegir las tres afirmaciones correctas sobre si la carga se desvía y hacia dónde.

**La idea, desde cero.** Sobre la carga actúan dos fuerzas. La **eléctrica**, $q\vec E$, va en el sentido del campo eléctrico (para $q > 0$), o sea hacia la placa negativa. La **magnética**, $q\ \vec v\times\vec B$, es perpendicular a la velocidad y al campo magnético. Si las dos fuerzas son opuestas y de igual módulo ($qE = qvB$), se cancelan y la carga sigue derecho: así funciona un **selector de velocidades**, que solo deja pasar las cargas con $v = E/B$. Si una gana, la carga se desvía hacia ese lado.

**Resolución explicada.**

**Paso 1 — Fuerza eléctrica.** El campo eléctrico va de la placa positiva (arriba) a la negativa (abajo). Para una carga positiva, $\vec F_E = q\vec E$ va igual que el campo: hacia abajo, con módulo $qE$.

**Paso 2 — Fuerza magnética.** La carga va hacia la derecha, $\vec v = v\ \hat e_x$, y el campo es entrante, $\vec B = -B\ \hat e_z$. Con la regla $\hat e_x\times\hat e_z = -\hat e_y$:

$$\vec F_M = q\ v\hat e_x\times(-B\hat e_z) = -qvB\ (\hat e_x\times\hat e_z) = qvB\ \hat e_y$$

Hacia arriba, con módulo $qvB = q\lvert\vec v\times\vec B\rvert$.

**Paso 3 — Comparar.** Las dos fuerzas son opuestas. La suma vertical es $q(vB - E)$:

- si $vB > E$, gana la magnética y la carga sube (hacia la placa positiva);
- si $vB = E$, se cancelan y va derecho (selector de velocidades, $v = E/B$);
- si $vB < E$, gana la eléctrica y baja.

**Paso 4 — Afirmación por afirmación.**

- Hacia la positiva si $\lvert\vec v\times\vec B\rvert > \lvert\vec E\rvert$: es el primer caso, **verdadera**.
- No se desvía por estar en vacío: el vacío no impide que haya campos. **Falsa**.
- No se desvía si $E = 0$: queda la magnética sola. **Falsa**.
- No se desvía si $B = 0$: queda la eléctrica sola. **Falsa**.
- Recta si $\lvert\vec v\times\vec B\rvert = \lvert\vec E\rvert$: segundo caso, **verdadera**.
- Si $B = 0$ se acelera hacia la positiva: la eléctrica la lleva hacia la negativa. **Falsa**.
- Si se invierte $B$, hacia la positiva: con $B$ invertido la magnética también apunta hacia abajo. **Falsa**.
- Si se invierte $B$, hacia la negativa: las dos fuerzas quedan hacia abajo. **Verdadera**.
- El signo de $q$ es irrelevante: con $q < 0$ las dos fuerzas se invierten, así que el sentido de la desviación cambia. **Falsa**.

</details>

</details>

**Respuesta:**

- La carga se desviará hacia la placa positiva si $|\vec v\times\vec B| > |\vec E|$.
- La carga sigue una trayectoria rectilínea si $|\vec v\times\vec B| = |\vec E|$.
- Si se invierte el sentido de B la carga se desvía hacia la placa negativa.

</details>

---

### Ejercicio 4

⭐ **Sirve para el 2º Parcial** (parecido a ejercicios de parcial): practica el [tipo 7: Movimiento de una carga en un campo magnético](../Segundo%20Parcial/guia-de-resolucion-5-magnetostatica.md#7-movimiento-de-una-carga-en-un-campo-magn%C3%A9tico) de la guía de resolución.

Un electrón (masa $m$ =9,1x10<sup>-31</sup> kg y carga $q$ =−1,6x10<sup>-19</sup> C) con energía de 2 keV ingresa a un campo magnético uniforme de 0,1T formando un ángulo de 89° con la dirección del campo. La trayectoria del electrón será entonces una hélice alrededor de una línea de campo. Halle los valores característicos de la hélice, esto es, su período, paso y radio. (1 keV= 1,6 × 10<sup>−16</sup> J).

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Descomponer la velocidad.** Con $\theta = 89^\circ$ entre $\vec v$ y $\vec B$:

$$v_\perp = v\sin\theta \qquad v_\parallel = v\cos\theta \qquad v = \sqrt{\frac{2E}{m}}$$

**Paso 2 — Fórmulas de la hélice.**

$$T = \frac{2\pi m}{|q|B} \qquad p = v_\parallel\ T \qquad r = \frac{m\ v_\perp}{|q|B}$$

**Paso 3 — Cálculo.** $E = 2\ \text{keV} = 3{,}2\times10^{-16}$ J:

$$v = \sqrt{\frac{2\cdot3{,}2\times10^{-16}}{9{,}1\times10^{-31}}}\ \tfrac{\text{m}}{\text{s}} = 2{,}65\times10^7\ \tfrac{\text{m}}{\text{s}}$$

$$T = \frac{2\pi\cdot9{,}1\times10^{-31}}{1{,}6\times10^{-19}\cdot0{,}1}\ \text{s} = 3{,}57\times10^{-10}\ \text{s}$$

$$p = 2{,}65\times10^7\cdot\cos89^\circ\cdot3{,}57\times10^{-10}\ \text{m} = 1{,}65\times10^{-4}\ \text{m} = 0{,}16\ \text{mm}$$

$$r = \frac{9{,}1\times10^{-31}\cdot2{,}65\times10^7\cdot\sin89^\circ}{1{,}6\times10^{-19}\cdot0{,}1}\ \text{m} = 1{,}5\times10^{-3}\ \text{m}$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Un electrón con energía de 2 keV entra a un campo de 0,1 T formando 89° con él.
- **Qué piden:** las características de la hélice que describe: período (tiempo de una vuelta), paso (lo que avanza por vuelta) y radio.

**La idea, desde cero.** Una carga $q$ que se mueve con velocidad $\vec v$ dentro de un campo magnético $\vec B$ siente la fuerza $\vec F = q\ \vec v\times\vec B$. Esa fuerza es siempre perpendicular a la velocidad, así que no cambia la rapidez de la carga: solo la desvía. Si la carga entra perpendicular a un campo uniforme, describe una circunferencia, y la fuerza magnética cumple el papel de fuerza centrípeta:

$$\lvert q\rvert vB = \frac{mv^2}{r} \quad\Rightarrow\quad r = \frac{mv}{\lvert q\rvert B} \qquad T = \frac{2\pi r}{v} = \frac{2\pi m}{\lvert q\rvert B}$$

El período no depende de la velocidad: una carga más rápida da una vuelta más grande en el mismo tiempo. Si la carga entra **oblicua**, se separa la velocidad en dos partes: la perpendicular al campo, $v\sin\theta$, que la hace girar; y la paralela, $v\cos\theta$, que no siente fuerza y sigue derecho. Girar y avanzar a la vez es una **hélice**, con forma de resorte. El radio usa $v_\perp$, y el paso es lo que avanza durante una vuelta, $p = v_\parallel T$.

**Resolución explicada.**

**Deducción de la hélice.** Se separa la velocidad en la parte paralela al campo y la perpendicular. La fuerza $q\ \vec v\times\vec B$ solo depende de la parte perpendicular (el producto vectorial de dos vectores paralelos es cero):

- *Parte perpendicular*, $v_\perp = v\ \mathrm{sen}\ \theta$: produce un giro circular con $r = \dfrac{mv_\perp}{\lvert q\rvert B}$ (fuerza centrípeta, como en el ejercicio 1) y período $T = \dfrac{2\pi r}{v_\perp} = \dfrac{2\pi m}{\lvert q\rvert B}$.
- *Parte paralela*, $v_\parallel = v\cos\theta$: no siente fuerza, avanza a velocidad constante. En una vuelta avanza el paso $p = v_\parallel T$.

**Paso 1 — Velocidad.** $E = 2\ \text{keV} = 3{,}2\times10^{-16}$ J, toda cinética:

$$v = \sqrt{\frac{2E}{m}} = \sqrt{\frac{6{,}4\times10^{-16}}{9{,}1\times10^{-31}}}\ \tfrac{\text{m}}{\text{s}} = 2{,}65\times10^7\ \tfrac{\text{m}}{\text{s}}$$

**Paso 2 — Período.** No depende de la velocidad:

$$T = \frac{2\pi\cdot9{,}1\times10^{-31}}{1{,}6\times10^{-19}\cdot0{,}1}\ \text{s} = 3{,}57\times10^{-10}\ \text{s}$$

**Paso 3 — Paso.** Con 89°, casi toda la velocidad es perpendicular y avanza muy poco por vuelta:

$$p = v\cos89^\circ\ T = 2{,}65\times10^7\cdot0{,}01745\cdot3{,}57\times10^{-10}\ \text{m} = 1{,}65\times10^{-4}\ \text{m} = 0{,}16\ \text{mm}$$

**Paso 4 — Radio.**

$$r = \frac{m\ v\ \mathrm{sen}\ 89^\circ}{\lvert q\rvert B} = \frac{9{,}1\times10^{-31}\cdot2{,}65\times10^7}{1{,}6\times10^{-19}\cdot0{,}1}\ \text{m} = 1{,}5\times10^{-3}\ \text{m}$$

</details>

</details>

**Respuesta:** $\tau = 3{,}57\times10^{-10}$ s; $p = 0{,}16$ mm; $r = 1{,}5$ mm

</details>

---

### Ejercicio 5

⭐ **Sirve para el 2º Parcial** (parecido a ejercicios de parcial): practica el [tipo 7: Movimiento de una carga en un campo magnético](../Segundo%20Parcial/guia-de-resolucion-5-magnetostatica.md#7-movimiento-de-una-carga-en-un-campo-magn%C3%A9tico) de la guía de resolución.

Un protón (m<sub>P</sub>=1,67×10<sup>−27</sup>kg, q<sub>P</sub>=1,6×10<sup>−19</sup> C) ingresa a una región del espacio en la que existe un campo magnético uniforme cuyas líneas son perpendiculares a la velocidad del protón. El protón describe una trayectoria circular de período τ=10<sup>−8</sup> seg.

a) calcule la intensidad del campo B;

b) suponiendo que el protón fue acelerado desde el reposo por una diferencia de potencial de 3kV, calcule el radio de la órbita.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Campo (ítem a).** De $\tau = \dfrac{2\pi m}{qB}$:

$$B = \frac{2\pi m}{q\ \tau}$$

**Paso 2 — Velocidad (ítem b).** La energía ganada al acelerarse es $q\Delta V = \tfrac12mv^2$:

$$v = \sqrt{\frac{2q\Delta V}{m}}$$

**Paso 3 — Radio.** $r = \dfrac{mv}{qB}$.

**Paso 4 — Cálculo.**

$$B = \frac{2\pi\cdot1{,}67\times10^{-27}}{1{,}6\times10^{-19}\cdot10^{-8}}\ \text{T} = 6{,}56\ \text{T}$$

$$v = \sqrt{\frac{2\cdot1{,}6\times10^{-19}\cdot3000}{1{,}67\times10^{-27}}}\ \tfrac{\text{m}}{\text{s}} = 7{,}58\times10^5\ \tfrac{\text{m}}{\text{s}}$$

$$r = \frac{1{,}67\times10^{-27}\cdot7{,}58\times10^5}{1{,}6\times10^{-19}\cdot6{,}56}\ \text{m} = 1{,}2\times10^{-3}\ \text{m}$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Un protón gira en circunferencia, perpendicular a un campo, con período $10^{-8}$ s.
- **a)** El valor del campo. **b)** Si el protón se aceleró desde el reposo con 3 kV, el radio de la órbita.

**La idea, desde cero.** Una carga $q$ que se mueve con velocidad $\vec v$ dentro de un campo magnético $\vec B$ siente la fuerza $\vec F = q\ \vec v\times\vec B$. Esa fuerza es siempre perpendicular a la velocidad, así que no cambia la rapidez de la carga: solo la desvía. Si la carga entra perpendicular a un campo uniforme, describe una circunferencia, y la fuerza magnética cumple el papel de fuerza centrípeta:

$$\lvert q\rvert vB = \frac{mv^2}{r} \quad\Rightarrow\quad r = \frac{mv}{\lvert q\rvert B} \qquad T = \frac{2\pi r}{v} = \frac{2\pi m}{\lvert q\rvert B}$$

El período no depende de la velocidad: una carga más rápida da una vuelta más grande en el mismo tiempo. Una carga que "cae" por una diferencia de potencial $\Delta V$ gana energía cinética $q\Delta V$ (eso es lo que significa el volt: energía por unidad de carga). De $q\Delta V = \tfrac12mv^2$ sale la velocidad.

**Resolución explicada.**

**Deducción del período** (atajo: $\tau = 2\pi m/qB$). Fuerza centrípeta: $qvB = mv^2/r$, así que $r = mv/(qB)$. El tiempo de una vuelta es $\tau = 2\pi r/v = 2\pi m/(qB)$.

**Deducción de la velocidad tras acelerarse** (atajo: $v = \sqrt{2q\Delta V/m}$). El volt es energía por unidad de carga: al atravesar $\Delta V$, la carga gana una energía $q\Delta V$, que se vuelve cinética porque partió del reposo: $q\Delta V = \tfrac12mv^2$.

**Paso 1 — Ítem a).** Se despeja $B$ del período:

$$B = \frac{2\pi m}{q\tau} = \frac{2\pi\cdot1{,}67\times10^{-27}}{1{,}6\times10^{-19}\cdot10^{-8}}\ \text{T} = 6{,}56\ \text{T}$$

**Paso 2 — Ítem b): velocidad.**

$$v = \sqrt{\frac{2\cdot1{,}6\times10^{-19}\cdot3000}{1{,}67\times10^{-27}}}\ \tfrac{\text{m}}{\text{s}} = 7{,}58\times10^5\ \tfrac{\text{m}}{\text{s}}$$

**Paso 3 — Ítem b): radio.**

$$r = \frac{mv}{qB} = \frac{1{,}67\times10^{-27}\cdot7{,}58\times10^5}{1{,}6\times10^{-19}\cdot6{,}56}\ \text{m} = 1{,}2\times10^{-3}\ \text{m}$$

</details>

</details>

**Respuesta:** a) $B = 6{,}56$ T; b) $r = 1{,}2$ mm

</details>

---

### Ejercicio 6

⭐ **Sirve para el 2º Parcial** (concepto base): ejercicio más simple que ayuda a entender el [tipo 10: Barra sobre rieles](../Segundo%20Parcial/guia-de-resolucion-6-induccion.md#10-barra-sobre-rieles) de la guía de resolución. Practica la fuerza sobre un cable con corriente, $i\ \vec\ell\times\vec B$, que es la que frena a la barra.

Un alambre de 1m de longitud transporta una corriente de intensidad *i*=10A. El alambre se halla en una región donde existe un campo magnético uniforme B=1,5T, y forma un ángulo α=30° con la dirección del campo. Calcule la fuerza que el campo ejerce sobre el alambre.

![Figura del ejercicio 6](img/ej-06.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Vectores.** El alambre está sobre el eje X con la corriente hacia $+x$: $\vec\ell = L\ \hat e_x$. El campo está en el plano XY formando $\alpha$ con el alambre: $\vec B = B(\cos\alpha;\ \sin\alpha;\ 0)$.

**Paso 2 — Fuerza.**

$$\vec F = i\ \vec\ell\times\vec B = iLB\ (\hat e_x\times(\cos\alpha\ \hat e_x + \sin\alpha\ \hat e_y)) = iLB\sin\alpha\ \hat e_z$$

**Paso 3 — Cálculo.**

$$\vec F = 10\cdot1\cdot1{,}5\cdot0{,}5\ \text{N}\ \hat e_z = 7{,}5\ \text{N}\ \hat e_z$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Un alambre de 1 m con 10 A, dentro de un campo de 1,5 T que forma 30° con el alambre.
- **Qué piden:** la fuerza magnética sobre el alambre (vector).

**La idea, desde cero.** Una corriente son cargas en movimiento, así que un cable con corriente dentro de un campo magnético siente fuerza. Sumando $q\ \vec v\times\vec B$ sobre todas las cargas de un tramo recto en un campo uniforme queda $\vec F = i\ \vec\ell\times\vec B$, donde $\vec\ell$ apunta en el sentido de la corriente y mide lo que el tramo. El módulo es $i\ell B\sin\alpha$: es máximo si el cable es perpendicular al campo y nulo si es paralelo.

**Resolución explicada.**

**Deducción de la fuerza sobre un cable** (atajo: $\vec F = i\ \vec\ell\times\vec B$). Un tramo $d\vec l$ de cable tiene $n$ cargas por volumen, cada una con carga $q$ y velocidad $\vec v$, en un volumen $S\ dl$. La fuerza sobre todas es $d\vec F = (nS\ dl)\ q\ \vec v\times\vec B$. Como la corriente es $i = nqvS$ y $\vec v$ va a lo largo del cable, queda $d\vec F = i\ d\vec l\times\vec B$. Para un tramo recto en campo uniforme, la integral es $i\ \vec\ell\times\vec B$.

**Paso 1 — Vectores.** Alambre sobre el eje X: $\vec\ell = 1\ \text{m}\ \hat e_x$. Campo en el plano XY, a 30° del alambre: $\vec B = 1{,}5\ (\cos30^\circ\ \hat e_x + \mathrm{sen}\ 30^\circ\ \hat e_y)$ T.

**Paso 2 — Producto vectorial.** $\hat e_x\times\hat e_x = 0$ (la parte del campo paralela al alambre no hace nada) y $\hat e_x\times\hat e_y = \hat e_z$:

$$\vec F = iLB\ \mathrm{sen}\ 30^\circ\ \hat e_z = 10\cdot1\cdot1{,}5\cdot0{,}5\ \text{N}\ \hat e_z = 7{,}5\ \text{N}\ \hat e_z$$

La fuerza es perpendicular al plano que forman el alambre y el campo.

</details>

</details>

**Respuesta:** $\vec F = 7{,}5$ N $\hat e_z$

</details>

---

### Ejercicio 7

⭐ **Sirve para el 2º Parcial** (concepto base): ejercicio más simple que ayuda a entender el [tipo 10: Barra sobre rieles](../Segundo%20Parcial/guia-de-resolucion-6-induccion.md#10-barra-sobre-rieles) de la guía de resolución. Practica la dirección y el valor de la fuerza magnética sobre una barra con corriente apoyada en rieles.

Un alambre metálico de masa *m* desliza sin fricción sobre dos rieles metálicos separados una distancia *D*. El sistema está alojado en una región del espacio en la que existe un campo magnético uniforme ***B***. Entre los rieles se establece una corriente i por medio del generador de corriente *G<sub>C</sub>* que se muestra en la figura. Halle la expresión del vector velocidad del alambre en función del tiempo sabiendo que en t=0 el alambre está en reposo.

![Figura del ejercicio 7](img/ej-07.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Sentido de la corriente en el alambre.** En la figura, la corriente viene por el riel superior hacia la izquierda, baja por el alambre y vuelve por el riel inferior hacia la derecha. En el alambre: $\vec\ell = D\ (-\hat e_y)$.

**Paso 2 — Fuerza.** El campo es entrante, $\vec B = B\ (-\hat e_z)$:

$$\vec F = i\ D(-\hat e_y)\times B(-\hat e_z) = iDB\ (\hat e_y\times\hat e_z) = iDB\ \hat e_x$$

**Paso 3 — Movimiento.** La fuerza es constante (no hay fricción): MRUV con $a = iDB/m$ desde el reposo:

$$\vec v(t) = \frac{iDB}{m}\ t\ \hat e_x$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Un alambre de masa $m$ apoyado sobre dos rieles, sin rozamiento, en un campo $B$. Un generador hace circular una corriente $i$ por los rieles y el alambre.
- **Qué piden:** la velocidad del alambre en función del tiempo, si arranca quieto.

**La idea, desde cero.** El tramo de alambre con corriente dentro del campo siente $\vec F = i\ \vec\ell\times\vec B$, de módulo $iDB$ (el alambre es perpendicular al campo). Esa fuerza es constante, así que, por Newton, la aceleración es constante, $a = F/m$, y la velocidad crece linealmente desde cero: $v = at$.

**Resolución explicada.**

**Paso 1 — Sentido de la corriente.** Sale del generador, va por el riel de arriba, baja por el alambre y vuelve por el riel de abajo. En el alambre la corriente va hacia abajo: $\vec\ell = D\ (-\hat e_y)$.

**Paso 2 — Fuerza** ($\vec F = i\ \vec\ell\times\vec B$, deducida sumando $q\ \vec v\times\vec B$ sobre las cargas del cable). Campo entrante, $\vec B = -B\ \hat e_z$. Los dos signos menos se cancelan, y $\hat e_y\times\hat e_z = \hat e_x$:

$$\vec F = iD(-\hat e_y)\times B(-\hat e_z) = iDB\ \hat e_x$$

Los tramos de riel también tienen corriente, pero están fijos: solo el alambre se puede mover.

**Paso 3 — Newton.** La fuerza no cambia con el tiempo (no hay rozamiento y la corriente la fija el generador), así que la aceleración es constante:

$$a = \frac Fm = \frac{iDB}{m} \qquad v(t) = v_0 + at = \frac{iDB}{m}\ t$$

**Resultado:** $\vec v(t) = \dfrac{iDB}{m}\ t\ \hat e_x$.

</details>

</details>

**Respuesta:** $\vec v = \dfrac{iDBt}{m}\ \hat e_x$

</details>

---

### Ejercicio 8

El alambre de la figura, que consiste en dos tramos rectos y semiinfinitos unidos por un tramo en forma de semicircunferencia de radio *R*, transporta una corriente de intensidad *i*. Todo el alambre se halla sumergido en un campo magnético uniforme ***B***= *B<sub>0</sub>* (− ***e****<sub>y</sub>*).

a) halle la expresión de la fuerza que el campo externo ejerce sobre el alambre;

b) discuta cómo cambian los resultados si el campo B invierte su sentido;

c) discuta cómo cambian los resultados si la corriente *i* invierte su sentido sin invertir el sentido del campo externo;

d) discuta cómo cambian los resultados si el campo B tuviera la dirección ***e****<sub>x</sub>*.

![Figura del ejercicio 8](img/ej-08.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Tramos rectos.** Son verticales, paralelos a $\vec B$: $\vec\ell\times\vec B = 0$. No aportan.

**Paso 2 — Arco.** La corriente sube por el tramo derecho, recorre la semicircunferencia en sentido antihorario (de $\theta = 0$ a $\theta = \pi$) y baja por el izquierdo. Con $d\vec\ell = R\ d\theta\ (-\sin\theta;\ \cos\theta;\ 0)$:

$$d\vec F = i\ d\vec\ell\times\vec B = iR\ d\theta\ (-\sin\theta\ \hat e_x + \cos\theta\ \hat e_y)\times(-B_0\ \hat e_y) = iRB_0\sin\theta\ d\theta\ \hat e_z$$

(se usó $\hat e_x\times\hat e_y = \hat e_z$ y $\hat e_y\times\hat e_y = 0$).

**Paso 3 — Integrar.**

$$\vec F = iRB_0\ \hat e_z\int_0^\pi\sin\theta\ d\theta = 2iB_0R\ \hat e_z$$

Atajo: en un campo uniforme, la fuerza sobre el arco es la misma que sobre la cuerda que une sus extremos, $\vec L = -2R\ \hat e_x$: $\vec F = i(-2R\hat e_x)\times(-B_0\hat e_y) = 2iRB_0\hat e_z$ ✓.

**Paso 4 — Ítems b y c.** La fuerza es lineal en $\vec B$ y en $i$. Invertir cualquiera de los dos invierte la fuerza.

**Paso 5 — Ítem d.** Con $\vec B = B_0\hat e_x$: el arco (cuerda horizontal paralela a $\vec B$) no aporta. Los tramos rectos llevan corrientes opuestas, así que reciben fuerzas iguales y opuestas en $\pm\hat e_z$, aplicadas en lugares distintos: hay un torque y **el alambre tiende a rotar alrededor del eje Y**.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Un alambre con forma de "U" (dos tramos rectos semiinfinitos unidos por media circunferencia de radio $R$), con corriente $i$, dentro de un campo uniforme $B_0$ hacia $-y$.
- **a)** La fuerza sobre el alambre. **b)**, **c)** y **d)** Cómo cambia si se invierte el campo, si se invierte la corriente, o si el campo apunta hacia $x$.

**La idea, desde cero.** La fuerza sobre un pedacito de cable es $d\vec F = i\ d\vec l\times\vec B$, y la total es la integral a lo largo del cable. Los tramos paralelos al campo no sienten fuerza ($d\vec l\times\vec B = 0$). Para el arco se integra en el ángulo. Hay un atajo útil: en un campo **uniforme**, la fuerza sobre un cable curvo es la misma que sobre el segmento recto que une sus extremos, porque $\int d\vec l$ es justamente ese segmento.

**Resolución explicada.**

**Deducción** (atajo: en campo uniforme, la fuerza sobre un cable curvo es la del segmento que une sus extremos). La fuerza total es $\vec F = \int i\ d\vec l\times\vec B$. Si $\vec B$ es uniforme sale de la integral: $\vec F = i\left(\int d\vec l\right)\times\vec B$. Sumar todos los $d\vec l$ da el vector que va del principio al final del cable, sin importar su forma.

**Paso 1 — Tramos rectos.** Son verticales, igual que el campo ($-\hat e_y$): $d\vec l\times\vec B = 0$. No aportan.

**Paso 2 — Arco, integrando.** Un punto del arco está en $(R\cos\theta;\ R\ \mathrm{sen}\ \theta)$. La corriente va de $\theta = 0$ a $\theta = \pi$, y el desplazamiento es la derivada de la posición: $d\vec l = R\ d\theta\ (-\mathrm{sen}\ \theta\ \hat e_x + \cos\theta\ \hat e_y)$. Con $\vec B = -B_0\hat e_y$, $\hat e_x\times\hat e_y = \hat e_z$ y $\hat e_y\times\hat e_y = 0$:

$$d\vec F = iR\ d\theta\ (-\mathrm{sen}\ \theta)(-B_0)\ \hat e_z = iRB_0\ \mathrm{sen}\ \theta\ d\theta\ \hat e_z$$

$$\vec F = iRB_0\ \hat e_z\int_0^\pi\mathrm{sen}\ \theta\ d\theta = iRB_0\left[-\cos\theta\right]_0^\pi\ \hat e_z = 2iRB_0\ \hat e_z$$

**Paso 3 — Control con el atajo.** El arco va de $(R;\ 0)$ a $(-R;\ 0)$: el segmento es $-2R\ \hat e_x$. $\vec F = i(-2R\hat e_x)\times(-B_0\hat e_y) = 2iRB_0\ \hat e_z$ ✓.

**Paso 4 — Ítems b) y c).** En $i\ d\vec l\times\vec B$, cambiar el signo de $\vec B$ o el de $i$ cambia el signo de la fuerza: $-2iRB_0\ \hat e_z$ en los dos casos.

**Paso 5 — Ítem d).** Con $\vec B = B_0\hat e_x$, el segmento equivalente del arco ($-2R\hat e_x$) es paralelo al campo: el arco no tiene fuerza neta. Ahora los tramos rectos sí son perpendiculares al campo. Llevan corrientes opuestas (uno sube y el otro baja), así que sus fuerzas son opuestas ($\pm\hat e_z$) pero están en lugares distintos: forman un par que hace girar el alambre alrededor del eje Y.

</details>

</details>

**Respuesta:** a) $\vec F = 2iB_0R\ \hat e_z$; b) $\vec F = 2iB_0R\ (-\hat e_z)$; c) $\vec F = 2iB_0R\ (-\hat e_z)$; d) el alambre tendería a rotar alrededor del eje Y.

</details>

---

### Ejercicio 9

El semianillo metálico de la figura, de radio *R* y masa *m*, se halla en el plano XY y transporta una corriente de intensidad *i* (no se muestran los alambres rectos semiinfinitos sin masa que completan el circuito). La semiespira se halla en equilibrio sujeta a la acción de dos campos externos: el campo gravitatorio y un campo magnético uniforme de intensidad *B<sub>0</sub>*.

a) discuta y justifique cuál debe ser la dirección del campo ***B*** para lograr el equilibrio;

b) discuta y justifique cuál debe ser la dirección de los alambres que completan el circuito para no influir en el equilibrio (recuerde que estos alambres no tienen masa);

c) halle la expresión de la intensidad *B<sub>0</sub>* del campo magnético.

![Figura del ejercicio 9](img/ej-09.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Fuerza sobre la semiespira.** En un campo uniforme, equivale a la de la cuerda que une los extremos. La corriente recorre el arco desde el extremo izquierdo hasta el derecho (sentido horario visto desde +Z), así que la cuerda es $\vec L = 2R\ \hat e_x$:

$$\vec F = i\ (2R\ \hat e_x)\times\vec B$$

**Paso 2 — Dirección de B (ítem a).** La fuerza tiene que compensar el peso, así que debe apuntar en $+\hat e_y$. Como $\hat e_x\times(-\hat e_z) = \hat e_y$, el campo tiene que ser $\vec B = B_0\ (-\hat e_z)$.

**Paso 3 — Alambres de conexión (ítem b).** Para que no sientan fuerza, tienen que ser **paralelos a $\vec B$** (es decir, ir en la dirección Z): así $d\vec\ell\times\vec B = 0$.

**Paso 4 — Módulo (ítem c).** $2iRB_0 = mg$:

$$B_0 = \frac{mg}{2iR}$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Media espira de masa $m$ y radio $R$, con corriente $i$, que flota en equilibrio: la fuerza magnética compensa el peso.
- **a)** Hacia dónde tiene que apuntar el campo. **b)** Cómo tienen que ir los cables que completan el circuito para no molestar. **c)** El valor del campo.

**La idea, desde cero.** Equilibrio significa fuerza total cero: la fuerza magnética tiene que valer lo mismo que el peso, $mg$, y apuntar hacia arriba. Para la fuerza sobre la media espira se usa el atajo del campo uniforme: es la misma que sobre la cuerda que une sus extremos, de largo $2R$. Un cable paralelo al campo no siente fuerza.

**Resolución explicada.**

**Deducción** (atajo del segmento equivalente). $\vec F = \int i\ d\vec l\times\vec B$; con $\vec B$ uniforme, $\vec F = i\left(\int d\vec l\right)\times\vec B$, y $\int d\vec l$ es el vector que une los extremos de la semiespira, de largo $2R$.

**Paso 1 — Fuerza sobre la semiespira.** La corriente va del extremo izquierdo al derecho: el segmento equivalente es $2R\ \hat e_x$, y $\vec F = i\ 2R\ \hat e_x\times\vec B$.

**Paso 2 — Ítem a).** Equilibrio: la fuerza magnética tiene que compensar el peso ($-mg\ \hat e_y$), o sea apuntar a $+\hat e_y$. ¿Qué $\vec B$ cumple $\hat e_x\times\vec B \propto +\hat e_y$? Como $\hat e_z\times\hat e_x = \hat e_y$, se tiene $\hat e_x\times\hat e_z = -\hat e_y$, así que hace falta $\vec B$ en $-\hat e_z$ (entrante).

**Paso 3 — Ítem b).** Los alambres de conexión llevan corriente. Si fueran perpendiculares al campo sentirían fuerza y romperían el equilibrio. Para que $d\vec l\times\vec B = 0$ tienen que ser paralelos al campo: en la dirección Z.

**Paso 4 — Ítem c).** Igualando módulos, $\lvert\vec F\rvert = i\ 2R\ B_0 = mg$:

$$B_0 = \frac{mg}{2iR}$$

</details>

</details>

**Respuesta:** a) en la dirección $-\hat e_z$, para que la fuerza magnética vaya en la dirección $\hat e_y$; b) paralelos al campo magnético; c) $B_0 = mg/(2iR)$

</details>

---

### Ejercicio 10

La barra conductora de la figura, de longitud *L*=40cm de longitud y masa *m*=30g, desliza libremente sobre hilos metálicos apoyados sobre un plano inclinado α=37° respecto de la horizontal. Además del campo gravitatorio existe un campo magnético uniforme ***B***=0,2 T (−***e****<sub>y</sub>*). Por los hilos y la barra circula una corriente de intensidad *i*.

a) calcule el valor de la intensidad de corriente de modo tal que la barra permanezca en equilibrio;

b) si la corriente fuera de 2A, calcule la aceleración de la barra a lo largo del plano inclinado.

![Figura del ejercicio 10](img/ej-10.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Fuerza magnética.** La barra es perpendicular al campo vertical: $F_M = iLB$, **horizontal**, empujando hacia el lado alto del plano.

**Paso 2 — Proyectar sobre el plano.** Es el mismo esquema que el ejemplo de clase. A lo largo del plano (positivo hacia abajo):

$$m\ a = mg\sin\alpha - iLB\cos\alpha$$

**Paso 3 — Equilibrio (ítem a).** $a = 0$:

$$i = \frac{mg\tan\alpha}{LB}$$

**Paso 4 — Aceleración con $i = 2$ A (ítem b).**

$$a = g\sin\alpha - \frac{iLB\cos\alpha}{m}$$

**Paso 5 — Cálculo** (la guía usa $g = 10$ m/s²):

$$i = \frac{0{,}03\cdot10\cdot0{,}7536}{0{,}4\cdot0{,}2}\ \text{A} = 2{,}83\ \text{A}$$

$$a = 10\cdot0{,}6018 - \frac{2\cdot0{,}4\cdot0{,}2\cdot0{,}7986}{0{,}03}\ \tfrac{\text{m}}{\text{s}^2} = (6{,}02 - 4{,}26)\ \tfrac{\text{m}}{\text{s}^2} = 1{,}76\ \tfrac{\text{m}}{\text{s}^2}$$

Es positiva: la barra baja por el plano (con 2 A la fuerza magnética no alcanza). Con $g = 9{,}8$ resultan 2,77 A y 1,64 m/s².

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Una barra de 40 cm y 30 g apoyada sobre rieles en un plano inclinado 37°, con un campo vertical de 0,2 T y una corriente $i$.
- **a)** Qué corriente la mantiene quieta. **b)** Con 2 A, qué aceleración tiene sobre el plano.

**La idea, desde cero.** Sobre la barra actúan el peso y la fuerza magnética $iLB$, que es **horizontal**, porque es perpendicular a la barra y al campo vertical. Como la barra solo puede moverse a lo largo del plano, se proyectan las dos fuerzas sobre esa dirección: el peso tira hacia abajo con $mg\sin\alpha$ y la magnética empuja hacia arriba con $iLB\cos\alpha$. Equilibrio: se igualan. Si no, la diferencia dividida la masa es la aceleración.

**Resolución explicada.**

**Paso 1 — Fuerza magnética.** $\vec F = i\ \vec\ell\times\vec B$ (la suma de $q\ \vec v\times\vec B$ sobre las cargas del cable). La barra es horizontal y el campo vertical, así que son perpendiculares y $\lvert\vec F\rvert = iLB$. El producto vectorial es perpendicular a los dos: la fuerza es **horizontal**, y con el sentido de la corriente de la figura empuja hacia el lado alto del plano.

**Paso 2 — Proyectar sobre el plano.** La barra solo puede moverse a lo largo del plano, así que importan las componentes en esa dirección (positivo hacia abajo del plano). La normal no aporta, porque es perpendicular al plano.

- Peso: su componente a lo largo del plano es $mg\ \mathrm{sen}\ \alpha$, hacia abajo.
- Fuerza magnética (horizontal): su componente a lo largo del plano es $iLB\cos\alpha$, hacia arriba.

Newton: $m\ a = mg\ \mathrm{sen}\ \alpha - iLB\cos\alpha$.

**Paso 3 — Ítem a).** Equilibrio, $a = 0$: $mg\ \mathrm{sen}\ \alpha = iLB\cos\alpha$. Dividiendo por $\cos\alpha$:

$$i = \frac{mg\tan\alpha}{LB} = \frac{0{,}03\cdot10\cdot\tan37^\circ}{0{,}4\cdot0{,}2}\ \text{A} = \frac{0{,}03\cdot10\cdot0{,}7536}{0{,}08}\ \text{A} = 2{,}83\ \text{A}$$

**Paso 4 — Ítem b).** Con $i = 2$ A, menor que la de equilibrio, la fuerza magnética no alcanza y la barra baja:

$$a = g\ \mathrm{sen}\ \alpha - \frac{iLB\cos\alpha}{m} = \left(6{,}02 - \frac{2\cdot0{,}4\cdot0{,}2\cdot0{,}7986}{0{,}03}\right)\tfrac{\text{m}}{\text{s}^2} = 1{,}76\ \tfrac{\text{m}}{\text{s}^2}$$

</details>

</details>

**Respuesta:** a) 2,82 A; b) 1,75 m/s²

</details>

---

### Ejercicio 11

⭐ **Sirve para el 2º Parcial** (parecido a ejercicios de parcial): practica el [tipo 2: Hilos paralelos: campo en un punto y punto de campo nulo](../Segundo%20Parcial/guia-de-resolucion-5-magnetostatica.md#2-hilos-paralelos-campo-en-un-punto-y-punto-de-campo-nulo) de la guía de resolución.

Calcule el campo magnético generado a una distancia *R* por un alambre recto infinito circulado por una corriente eléctrica de intensidad *i*. Discuta cómo cambia el resultado si se invirtiera el sentido de la corriente.

![Figura del ejercicio 11](img/ej-11.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Simetría.** El campo circula alrededor del alambre ($\hat e_\phi$) y su módulo depende solo de la distancia $R$.

**Paso 2 — Ampère.** En una circunferencia de radio $R$ centrada en el alambre, $\vec B\parallel d\vec\ell$ y $|\vec B|$ es constante:

$$\oint\vec B\cdot d\vec\ell = B\ 2\pi R = \mu_0 i \quad\Rightarrow\quad \vec B = \frac{\mu_0 i}{2\pi R}\ \hat e_\phi$$

(Se obtiene lo mismo con Biot-Savart, $\theta_1 = -\pi/2$, $\theta_2 = \pi/2$.)

**Paso 3 — Invertir la corriente.** Por la regla de la mano derecha, el sentido de circulación del campo se invierte.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Un alambre recto infinito con corriente $i$.
- **Qué piden:** el campo a distancia $R$, y qué pasa si se invierte la corriente.

**La idea, desde cero.** Una corriente produce campo magnético a su alrededor. Para un hilo recto infinito, por simetría, el campo da vueltas alrededor del hilo (líneas de campo circulares) y tiene el mismo módulo en todos los puntos que están a la misma distancia. La **ley de Ampère** dice que la circulación del campo alrededor de una curva cerrada es $\mu_0$ por la corriente que la atraviesa: $\oint\vec B\cdot d\vec l = \mu_0 i$. Tomando una circunferencia centrada en el hilo, el campo es tangente y constante, así que la circulación es $B\cdot2\pi R$. El sentido sale de la regla de la mano derecha: pulgar en la corriente, los dedos marcan cómo gira el campo.

**Resolución explicada.**

**Paso 1 — Simetría.** El hilo es infinito y recto: si uno gira alrededor del hilo o se desliza a lo largo de él, ve lo mismo. Por eso el campo solo puede depender de la distancia $R$, y sus líneas son circunferencias alrededor del hilo (dirección $\hat e_\phi$).

**Paso 2 — Ampère.** Se elige como curva una circunferencia de radio $R$ centrada en el hilo. En toda ella $\vec B$ es tangente (paralelo a $d\vec l$) y de módulo constante, así que $\oint\vec B\cdot d\vec l = B\oint dl = B\ 2\pi R$. La corriente que atraviesa la curva es $i$:

$$B\ 2\pi R = \mu_0 i \quad\Rightarrow\quad B = \frac{\mu_0 i}{2\pi R}$$

**Paso 3 — El mismo resultado por Biot-Savart.** Con la fórmula del tramo recto de la idea y el hilo de $-\infty$ a $+\infty$: $\mathrm{sen}\ \theta_2 = 1$ y $\mathrm{sen}\ \theta_1 = -1$, así que $B = \frac{\mu_0 i}{4\pi R}\cdot2 = \frac{\mu_0 i}{2\pi R}$ ✓.

**Paso 4 — Sentido.** Mano derecha: pulgar en la corriente, los dedos marcan hacia dónde gira el campo. Si se invierte la corriente, el pulgar apunta al revés y el campo gira al revés; el módulo no cambia.

</details>

</details>

**Respuesta:** $\vec B = \dfrac{\mu_0 i}{2\pi R}\ \hat e_\phi$. Si se invierte el sentido de $i$, el campo tiene sentido opuesto.

</details>

---

### Ejercicio 12

⭐ **Sirve para el 2º Parcial** (parecido a ejercicios de parcial): practica el [tipo 3: Fuerza entre hilos](../Segundo%20Parcial/guia-de-resolucion-5-magnetostatica.md#3-fuerza-entre-hilos) de la guía de resolución.

Por dos alambres infinitos paralelos, separados una distancia *D*=0,6m, circulan corrientes *i<sub>1</sub>*=0,2A e *i<sub>2</sub>*=0,3A, respectivamente. Calcule la fuerza que por unidad de longitud la corriente superior ejerce sobre la corriente inferior si:

a) las corrientes son paralelas;

b) las corrientes son antiparalelas. (μ<sub>0</sub>=4π×10<sup>−7</sup> N/A<sup>2</sup>)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Fórmula.** El hilo inferior está en el campo del superior, $B = \mu_0 i_1/(2\pi D)$, perpendicular a él:

$$\frac F\ell = i_2\ B = \frac{\mu_0\ i_1i_2}{2\pi D}$$

**Paso 2 — Cálculo.**

$$\frac F\ell = \frac{4\pi\times10^{-7}\cdot0{,}2\cdot0{,}3}{2\pi\cdot0{,}6}\ \tfrac{\text{N}}{\text{m}} = 2\times10^{-8}\ \tfrac{\text{N}}{\text{m}}$$

**Paso 3 — Sentido.** Corrientes paralelas se atraen; antiparalelas se repelen. El módulo es el mismo en ambos casos.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Dos hilos paralelos a 0,6 m, con 0,2 A y 0,3 A.
- **Qué piden:** la fuerza por metro que uno hace sobre el otro, con las corrientes en el mismo sentido y en sentidos opuestos.

**La idea, desde cero.** Cada hilo está dentro del campo del otro. El hilo de arriba produce, en el de abajo, $B = \mu_0 i_1/(2\pi D)$ (Ampère), perpendicular al hilo. Sobre un metro del hilo de abajo actúa $F = i_2\cdot1\cdot B$ (fuerza sobre un cable, $i\ \vec\ell\times\vec B$). Haciendo el producto vectorial con las direcciones se ve que las corrientes del mismo sentido se atraen y las de sentido opuesto se repelen. El módulo es el mismo en los dos casos.

**Resolución explicada.**

**Deducción** (atajo: $F/\ell = \mu_0 i_1i_2/2\pi D$). El hilo 1 produce en el hilo 2 un campo $B_1 = \mu_0 i_1/(2\pi D)$ (Ampère, ejercicio 11), perpendicular al hilo 2. La fuerza sobre un largo $\ell$ del hilo 2 es $i_2\ \vec\ell\times\vec B_1$, de módulo $i_2\ell B_1$:

$$\frac F\ell = i_2B_1 = \frac{\mu_0 i_1i_2}{2\pi D}$$

**Paso 1 — Módulo.**

$$\frac F\ell = \frac{4\pi\times10^{-7}\cdot0{,}2\cdot0{,}3}{2\pi\cdot0{,}6}\ \tfrac{\text{N}}{\text{m}} = 2\times10^{-7}\cdot\frac{0{,}06}{0{,}6}\ \tfrac{\text{N}}{\text{m}} = 2\times10^{-8}\ \tfrac{\text{N}}{\text{m}}$$

**Paso 2 — Ítem a): mismo sentido.** Hilo 1 arriba y hilo 2 abajo, corrientes hacia $+x$. El campo del hilo 1 abajo de él: $\hat e_x\times(-\hat e_y) = -\hat e_z$. Fuerza sobre el hilo 2: $\hat e_x\times(-\hat e_z) = \hat e_y$, hacia arriba, hacia el hilo 1: **se atraen**.

**Paso 3 — Ítem b): sentidos opuestos.** Si la corriente del hilo 2 va hacia $-x$, el producto cambia de signo: la fuerza apunta hacia abajo, **se repelen**. El módulo es el mismo.

</details>

</details>

**Respuesta:** En ambos casos es $F = 2\times10^{-8}$ N/m, atractiva en (a) y repulsiva en (b).

</details>

---

### Ejercicio 13

⭐ **Sirve para el 2º Parcial** (parecido a ejercicios de parcial): practica el [tipo 2: Hilos paralelos: campo en un punto y punto de campo nulo](../Segundo%20Parcial/guia-de-resolucion-5-magnetostatica.md#2-hilos-paralelos-campo-en-un-punto-y-punto-de-campo-nulo) de la guía de resolución.

Dos alambres paralelos infinitos, separados una distancia *d*, están circulados por corrientes *i*<sub>1</sub> e *i*<sub>2</sub>, respectivamente. El campo magnético generado por estos alambres se anula a una distancia *d/3* del que transporta la corriente *i*<sub>1</sub> en la región externa a los dos alambres.

a) halle la relación entre los valores de las corrientes y su sentido de circulación;

b) halle la expresión de la intensidad del campo magnético generado en el punto medio entre los alambres;

c) discuta cuáles son las componentes que tendrá el campo magnético generado por los alambres en el punto medio entre ellos, a una altura *z* del plano que los contiene.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Sentidos.** En la región **externa** a dos hilos, los campos son opuestos solo si las corrientes son **antiparalelas** (con corrientes paralelas, afuera se suman).

**Paso 2 — Igualar módulos (ítem a).** El punto está a $d/3$ del hilo 1 y a $d + d/3 = 4d/3$ del hilo 2:

$$\frac{\mu_0 i_1}{2\pi(d/3)} = \frac{\mu_0 i_2}{2\pi(4d/3)} \quad\Rightarrow\quad 3i_1 = \frac34 i_2 \quad\Rightarrow\quad i_2 = 4i_1$$

**Paso 3 — Punto medio (ítem b).** Entre dos hilos antiparalelos los campos se **suman**. Cada hilo está a $d/2$:

$$B = \frac{\mu_0 i_1}{2\pi(d/2)} + \frac{\mu_0 i_2}{2\pi(d/2)} = \frac{\mu_0}{\pi d}(i_1 + i_2)$$

**Paso 4 — Fuera del plano (ítem c).** Cada hilo genera un campo perpendicular al hilo y perpendicular a la recta que lo une con el punto. A una altura $z$, esas direcciones tienen componentes tanto en la dirección que une los hilos como en la normal al plano, pero **ninguna componente a lo largo de los hilos**.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Dos hilos paralelos separados $d$. El campo total es cero en un punto **afuera** de los hilos, a $d/3$ del hilo 1.
- **a)** La relación entre las corrientes y sus sentidos. **b)** El campo en el punto medio. **c)** Qué componentes tiene el campo en el punto medio pero a una altura $z$ sobre el plano de los hilos.

**La idea, desde cero.** Cada hilo produce $\mu_0 i/(2\pi r)$, con líneas circulares a su alrededor. En el plano de los hilos, los dos campos son perpendiculares al plano y se suman o se restan. Por la mano derecha: con corrientes en el mismo sentido, los campos se oponen **entre** los hilos y se suman afuera; con corrientes opuestas, al revés. Campo cero afuera obliga a corrientes opuestas, y el punto tiene que estar más cerca del hilo con menos corriente. Fuera del plano, cada campo sigue siendo tangente a la circunferencia que rodea a su hilo, y ya no son paralelos entre sí.

**Resolución explicada.**

**Deducción del campo de un hilo** (atajo: $\mu_0 i/2\pi r$). Ampère en una circunferencia de radio $r$ alrededor del hilo: $B\ 2\pi r = \mu_0 i$.

**Paso 1 — Sentidos a cada lado.** Se mira el plano de los hilos con la mano derecha. Un hilo con corriente "saliente" hace girar el campo en sentido antihorario: a un lado apunta hacia arriba del plano del dibujo y al otro hacia abajo.

- Corrientes en el **mismo sentido**: entre los hilos los campos son opuestos; afuera, iguales.
- Corrientes **opuestas**: entre los hilos son iguales; afuera, opuestos.

El campo se anula **afuera**, así que las corrientes son **opuestas**.

**Paso 2 — Ítem a).** En el punto los módulos son iguales. Está a $d/3$ del hilo 1 y, como queda afuera, a $d + d/3 = 4d/3$ del hilo 2:

$$\frac{\mu_0 i_1}{2\pi(d/3)} = \frac{\mu_0 i_2}{2\pi(4d/3)} \quad\Rightarrow\quad \frac{3i_1}{d} = \frac{3i_2}{4d} \quad\Rightarrow\quad i_2 = 4i_1$$

El cero está más cerca del hilo de menor corriente, como tiene que ser.

**Paso 3 — Ítem b).** En el punto medio cada hilo está a $d/2$, y con corrientes opuestas los campos se suman:

$$B = \frac{\mu_0 i_1}{2\pi(d/2)} + \frac{\mu_0 i_2}{2\pi(d/2)} = \frac{\mu_0(i_1 + i_2)}{\pi d} = \frac{5\mu_0 i_1}{\pi d}$$

**Paso 4 — Ítem c).** A una altura $z$ sobre el punto medio, cada campo es tangente a la circunferencia que rodea a su hilo, o sea perpendicular a la recta que va del hilo al punto. Esas rectas están inclinadas, así que cada campo tiene una parte paralela a la recta que une los hilos y otra perpendicular al plano. Ninguno tiene componente a lo largo de los hilos, porque el campo de un hilo siempre es perpendicular al hilo.

</details>

</details>

**Respuesta:** a) $i_2 = 4i_1$, antiparalelas; b) $B = \dfrac{\mu_0}{\pi d}(i_1 + i_2)$; c) en ambas direcciones perpendiculares a la dirección de los alambres.

</details>

---

### Ejercicio 14

⭐ **Sirve para el 2º Parcial** (parecido a ejercicios de parcial): practica el [tipo 2: Hilos paralelos: campo en un punto y punto de campo nulo](../Segundo%20Parcial/guia-de-resolucion-5-magnetostatica.md#2-hilos-paralelos-campo-en-un-punto-y-punto-de-campo-nulo) de la guía de resolución.

Una carga *q*=2 μC se mueve con velocidad ***v*** = 0,05 m/seg **e**<sub>Y</sub> desde el alambre inferior de la figura al superior. Los dos alambres tienen longitud L>>1,5m. Cuando la carga pasa por el punto A, situado a 0,6 m del alambre inferior, se encienden las corrientes i<sub>INF</sub>=2mA i<sub>SUP</sub>=3mA, ambas en la dirección **e**<sub>X</sub>.

a) calcule la fuerza ***F*** sobre la carga en el punto A;

b) halle la expresión del campo magnético sobre el plano que contiene a los alambres, en la región 0< y < L=1,5m;

c) el tiempo que le lleva a la carga desplazarse hasta un punto B, situado a 0,7m del alambre inferior.

![Figura del ejercicio 14](img/ej-14.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Campo entre los alambres (ítem b).** (En la respuesta de la guía, $L$ es la separación entre alambres, 1,5 m.)

- Alambre inferior ($y = 0$, corriente $+x$): en un punto de arriba, $\hat e_x\times\hat e_y = \hat e_z$, así que $\vec B_{inf} = \dfrac{\mu_0 i_{INF}}{2\pi y}\hat e_z$.
- Alambre superior ($y = L$, corriente $+x$): en un punto de abajo, $\hat e_x\times(-\hat e_y) = -\hat e_z$, así que $\vec B_{sup} = -\dfrac{\mu_0 i_{SUP}}{2\pi(L - y)}\hat e_z$.

$$\vec B = \frac{\mu_0}{2\pi}\left(\frac{i_{INF}}{y} - \frac{i_{SUP}}{L - y}\right)\hat e_z = \frac{\mu_0}{2\pi}\left(\frac{2}{y} - \frac{3}{L - y}\right)\times10^{-3}\ \hat e_z\ \ (\text{SI})$$

**Paso 2 — Fuerza en A (ítem a).** En $y = 0{,}6$ m: $\dfrac{2}{0{,}6} - \dfrac{3}{0{,}9} = 3{,}33 - 3{,}33 = 0$. El campo es nulo en A, así que $\vec F = 0$.

**Paso 3 — Tiempo hasta B (ítem c).** La fuerza magnética no cambia la rapidez. Además, los campos son tan pequeños (~$10^{-9}$ T) que la desviación es despreciable: la carga sigue prácticamente con $v_y = 0{,}05$ m/s.

$$t = \frac{y_B - y_A}{v} = \frac{0{,}7 - 0{,}6}{0{,}05}\ \text{s} = 2\ \text{s}$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Dos alambres paralelos a 1,5 m (corrientes de 2 mA y 3 mA en el mismo sentido) y una carga de 2 μC que va del alambre de abajo al de arriba a 0,05 m/s.
- **a)** La fuerza sobre la carga cuando pasa por A (a 0,6 m del de abajo). **b)** El campo entre los alambres. **c)** Cuánto tarda en llegar a B (a 0,7 m).

**La idea, desde cero.** Entre dos hilos con corrientes del mismo sentido, sus campos apuntan en sentidos opuestos y se restan; puede haber un punto donde se cancelan. La fuerza sobre la carga es $q\ \vec v\times\vec B$: si en el punto $B = 0$, la fuerza es cero. Además, la fuerza magnética nunca cambia la rapidez (es perpendicular a la velocidad), así que el tiempo es distancia sobre velocidad.

**Resolución explicada.**

**Paso 1 — Ítem b): campo de cada hilo.** Ampère da $\mu_0 i/(2\pi r)$ para cada uno. Los sentidos, con $\vec B \propto (\text{corriente})\times(\text{dirección hacia el punto})$:

- Hilo de abajo ($y = 0$, corriente $+x$), punto arriba de él: $\hat e_x\times\hat e_y = \hat e_z$, a distancia $y$.
- Hilo de arriba ($y = L = 1{,}5$ m, corriente $+x$), punto abajo de él: $\hat e_x\times(-\hat e_y) = -\hat e_z$, a distancia $L - y$.

$$\vec B(y) = \frac{\mu_0}{2\pi}\left(\frac{i_{INF}}{y} - \frac{i_{SUP}}{L - y}\right)\hat e_z$$

Con corrientes del mismo sentido, entre los hilos los campos se restan.

**Paso 2 — Ítem a).** En A, $y = 0{,}6$ m y $L - y = 0{,}9$ m:

$$\frac{2\ \text{mA}}{0{,}6\ \text{m}} - \frac{3\ \text{mA}}{0{,}9\ \text{m}} = 3{,}33 - 3{,}33 = 0$$

A es justo el punto de campo nulo, y $\vec F = q\ \vec v\times\vec B = 0$.

**Paso 3 — Ítem c).** La fuerza magnética es perpendicular a la velocidad y no cambia la rapidez. Además los campos son de unos $10^{-9}$ T y la desviación es despreciable: la carga sigue en línea recta a 0,05 m/s.

$$t = \frac{0{,}7 - 0{,}6}{0{,}05}\ \text{s} = 2\ \text{s}$$

</details>

</details>

**Respuesta:** a) $F = 0$; b) $\vec B = \dfrac{\mu_0}{2\pi}\left(\dfrac2y - \dfrac{3}{L - y}\right)\hat e_z$ (corrientes en mA); c) $t = 2$ s

</details>

---

Continúa en la [parte 2](practica-2.md) (ejercicios 15 a 27).
