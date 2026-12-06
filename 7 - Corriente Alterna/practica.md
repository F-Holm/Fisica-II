# Tema 7 — Corriente alterna: ejercicios resueltos

Ejercicios de la [Guía de ejercicios de Corriente alterna](Aula%20Virtual/Gu%C3%ADa%20de%20ejercicios%20-%20Corriente%20alterna.pdf). Los enunciados están copiados textualmente de la guía.

Cada ejercicio tiene un botón **Solución** con la respuesta. Adentro hay dos niveles de explicación, uno dentro del otro:

- **Solución paso a paso**: la resolución corta, con las fórmulas y las cuentas. Sirve para repasar o para controlar lo que hiciste.
- **Solución paso a paso desde 0** (dentro del anterior): para alguien que no sabe nada del tema. Arranca con **Qué piden, en palabras** (el enunciado traducido) y **La idea, desde cero** (la teoría necesaria, explicada sobre ese ejercicio), y después resuelve explicando cada paso y deduciendo cada fórmula desde su integral o su ley.

Los ejercicios 7 a 12 están en la [parte 2](practica-2.md): en una sola página GitHub no llega a mostrar todas las fórmulas.

Teoría: [resumen del tema](teoria.md). En el aula virtual también está la [resolución manuscrita de la guía](Aula%20Virtual/Resoluci%C3%B3n%20gu%C3%ADa%20-%20Corriente%20alterna.pdf).

**⭐ Para el 2º Parcial:** 12 de los 12 ejercicios están marcados con ⭐. Hay de dos clases: los **parecidos a ejercicios de parcial** y los de **concepto base**, más simples, que sirven para entender lo que después se usa en el parcial. Si estudiás para el 2º Parcial, alcanza con hacer los marcados; los demás se pueden saltear.

| Bloque | Ejercicios |
|---|---|
| Circuitos de dos elementos | [1](#ejercicio-1) ⭐ · [2](#ejercicio-2) ⭐ · [3](#ejercicio-3) ⭐ · [4](#ejercicio-4) ⭐ |
| RLC serie | [5](#ejercicio-5) ⭐ · [6](#ejercicio-6) ⭐ · [7](practica-2.md#ejercicio-7) ⭐ · [8](practica-2.md#ejercicio-8) ⭐ · [9](practica-2.md#ejercicio-9) ⭐ · [10](practica-2.md#ejercicio-10) ⭐ · [11](practica-2.md#ejercicio-11) ⭐ |
| Conceptual | [12](practica-2.md#ejercicio-12) ⭐ |

---

### Ejercicio 1

⭐ **Sirve para el 2º Parcial** (parecido a ejercicios de parcial): practica el [tipo 15: RLC serie a partir de mediciones](../Segundo%20Parcial/guia-de-resolucion-7-alterna.md#15-rlc-serie-a-partir-de-mediciones) de la guía de resolución.

Un generador de corriente alterna que entrega 100V de tensión eficaz a 50 Hz se halla conectado a un circuito RC serie. Por el circuito circula una corriente eficaz *i<sub>ef</sub>*= 0,2 sen (2π50 t + π/3) A.

a) calcule el valor de la impedancia del circuito RC serie;

b) calcule el valor de R y el valor de C;

c) calcule el valor de la tensión eficaz sobre el resistor;

d) calcule el valor de la tensión eficaz sobre el capacitor;

e) calcule el valor de inductancia que debe conectarse en serie al circuito RC serie para que entre en resonancia a frecuencia doble de la de trabajo;

f) calcule la potencia disipada por el circuito RC serie;

g) indique y justifique cuál sería el valor de la caída en la resistencia si el circuito RC estuviera en paralelo;

h) realice el diagrama de fasores correspondientes a los circuitos RC y RLC serie.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Lectura de datos.** La guía llama "corriente eficaz" a la expresión, así que se toma $I_{EF} = 0{,}2$ A. La fase $+\pi/3$ indica que la corriente **adelanta 60°** a la tensión (capacitivo, como corresponde a un RC). $\omega = 2\pi\cdot50 = 314{,}16$ s⁻¹.

**Paso 1 — Impedancia (ítem a).**

$$Z = \frac{\mathcal E_{EF}}{I_{EF}}$$

**Paso 2 — R y C (ítem b).** Del triángulo de impedancias, con $\phi = 60^\circ$:

$$R = Z\cos\phi \qquad X_C = Z\mathrm{sen}\ \phi \qquad C = \frac{1}{\omega X_C}$$

**Paso 3 — Tensiones (ítems c y d).** $V_{R,EF} = RI_{EF}$ y $V_{C,EF} = X_CI_{EF}$ (comprobando que $\sqrt{V_R^2 + V_C^2} = 100$ V).

**Paso 4 — Inductancia (ítem e).** Resonancia en $\omega' = 2\omega$: $\omega'^2LC = 1$, de donde

$$L = \frac{1}{(2\omega)^2C}$$

**Paso 5 — Potencia (ítem f).** $P = RI_{EF}^2$.

**Paso 6 — Cálculo.**

$$Z = \frac{100}{0{,}2}\ \Omega = 500\ \Omega \qquad R = 500\cdot0{,}5 = 250\ \Omega \qquad X_C = 500\cdot0{,}866 = 433\ \Omega$$

$$C = \frac{1}{314{,}16\cdot433}\ \text{F} = 7{,}35\ \mu\text{F} \qquad V_{R,EF} = 250\cdot0{,}2 = 50\ \text{V} \qquad V_{C,EF} = 433\cdot0{,}2 = 86{,}6\ \text{V}$$

$$L = \frac{1}{(628{,}3)^2\cdot7{,}35\times10^{-6}}\ \text{H} = 0{,}345\ \text{H} \qquad P = 250\cdot0{,}04\ \text{W} = 10\ \text{W}$$

**Paso 7 — Ítem g.** En paralelo, cada rama está conectada directamente al generador: la resistencia tiene los 100 V completos.

**Paso 8 — Ítem h.** RC: la corriente adelanta 60° a $\mathcal E$. RLC en resonancia (a la frecuencia doble): corriente y tensión en fase.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Un generador de 100 V eficaces y 50 Hz alimenta una resistencia y un capacitor en serie. La corriente eficaz es 0,2 A y adelanta 60° ($\pi/3$) a la tensión.
- Piden: **a)** la impedancia, **b)** R y C, **c)** y **d)** la tensión en cada uno, **e)** qué bobina agregar para que resuene al doble de frecuencia, **f)** la potencia, **g)** la tensión en R si estuvieran en paralelo, **h)** los fasores.

**La idea, desde cero.** Con corriente alterna, la tensión y la corriente oscilan como senos: $v = V_0\sin(\omega t)$, con $\omega = 2\pi f$. Cada elemento relaciona tensión y corriente de una forma distinta:

- **Resistencia:** $v = Ri$. Tensión y corriente suben y bajan juntas (en fase).
- **Bobina:** $v = L\ di/dt$. Se opone a los cambios de corriente, y la corriente queda **atrasada** 90°. Su "resistencia" en alterna es la reactancia $X_L = \omega L$: crece con la frecuencia.
- **Capacitor:** $v = q/C$. Tiene que cargarse antes de tener tensión, y la corriente queda **adelantada** 90°. Su reactancia es $X_C = 1/(\omega C)$: crece al bajar la frecuencia.

En serie, la "resistencia total" es la **impedancia** $Z = \sqrt{R^2 + (X_L - X_C)^2}$, y cumple $V = ZI$ (con amplitudes o con valores eficaces). Esto se ve en un triángulo rectángulo con catetos $R$ y $X_L - X_C$ e hipotenusa $Z$. El ángulo $\varphi$ del triángulo es el desfasaje entre tensión y corriente: $\cos\varphi = R/Z$. Si gana la bobina ($X_L > X_C$, **inductivo**), la tensión adelanta; si gana el capacitor (**capacitivo**), adelanta la corriente. **Potencias:** la activa (la que se consume de verdad, solo en la resistencia) es el promedio en un período de $v\cdot i$, que da $P = \tfrac12V_0I_0\cos\varphi = V_{EF}I_{EF}\cos\varphi = I_{EF}^2R$. Los **valores eficaces** son los de pico divididos $\sqrt2$, y son los que miden los instrumentos. La aparente es $S = V_{EF}I_{EF}$ y la reactiva $Q = V_{EF}I_{EF}\sin\varphi$: son los lados del triángulo de impedancias multiplicados por $I_{EF}^2$. **Resonancia:** es la frecuencia en la que $X_L = X_C$, o sea $\omega_0 = 1/\sqrt{LC}$. Ahí bobina y capacitor se cancelan, $Z = R$ es mínima, la corriente es máxima y está en fase con la tensión. Por debajo de $\omega_0$ manda el capacitor; por encima, la bobina.

**Resolución explicada.**

**Deducción de la reactancia capacitiva** (atajo: $X_C = 1/\omega C$). En el capacitor $q = Cv$. Si la tensión es $v = V_0\ \mathrm{sen}\ \omega t$, la corriente es

$$i = \frac{dq}{dt} = C\frac{dv}{dt} = \omega CV_0\cos\omega t = \omega CV_0\ \mathrm{sen}(\omega t + 90^\circ)$$

La amplitud de la corriente es $I_0 = \omega CV_0$, o sea $V_0 = \frac{1}{\omega C}I_0$: el cociente $X_C = \frac{1}{\omega C}$ hace de "resistencia". Y la corriente va 90° adelante.

**Deducción de la impedancia** (atajo: $Z = \sqrt{R^2 + X_C^2}$). En serie la corriente es la misma en los dos. La tensión en R está en fase con ella ($V_R = RI$) y la del capacitor, 90° atrás ($V_C = X_CI$). Dos oscilaciones a 90° se suman como vectores perpendiculares (fasores), con Pitágoras: $V = \sqrt{V_R^2 + V_C^2} = I\sqrt{R^2 + X_C^2}$, y $Z = V/I$.

**Paso 1 — Impedancia (ítem a).** Ley de Ohm con valores eficaces: $Z = \dfrac{100\ \text{V}}{0{,}2\ \text{A}} = 500\ \Omega$.

**Paso 2 — R y X (ítem b).** En el triángulo de impedancias, $Z$ es la hipotenusa, $R$ el cateto junto al ángulo $\phi = 60^\circ$ y $X_C$ el opuesto:

$$R = Z\cos60^\circ = 250\ \Omega \qquad X_C = Z\ \mathrm{sen}\ 60^\circ = 433\ \Omega$$

Despejando de $X_C = 1/\omega C$, con $\omega = 2\pi\cdot50 = 314{,}16$ rad/s: $C = \dfrac{1}{314{,}16\cdot433}\ \text{F} = 7{,}35\ \mu\text{F}$.

**Paso 3 — Tensiones (ítems c y d).** Ohm en cada elemento: $V_R = 250\cdot0{,}2 = 50$ V y $V_C = 433\cdot0{,}2 = 86{,}6$ V. Sumadas como números darían 136,6 V, más que los 100 del generador; sumadas con Pitágoras, $\sqrt{50^2 + 86{,}6^2} = 100$ V ✓.

**Paso 4 — Bobina para resonancia (ítem e).** En resonancia $X_L = X_C$, o sea $\omega'L = \frac{1}{\omega'C}$, de donde $\omega'^2LC = 1$. Con $\omega' = 2\omega = 628{,}3$ rad/s:

$$L = \frac{1}{\omega'^2C} = \frac{1}{628{,}3^2\cdot7{,}35\times10^{-6}}\ \text{H} = 0{,}345\ \text{H}$$

**Paso 5 — Potencia (ítem f).** El capacitor no consume energía en promedio (la guarda y la devuelve); solo disipa la resistencia: $P = RI_{EF}^2 = 250\cdot0{,}04 = 10$ W.

**Paso 6 — Paralelo (ítem g).** En paralelo, los dos elementos están conectados directamente a los bornes del generador: la resistencia tiene los 100 V.

**Paso 7 — Fasores (ítem h).** RC: $V_R$ en fase con $I$, $V_C$ 90° atrás, y $\mathcal E$ 60° atrás de $I$. RLC a la frecuencia doble: $V_L$ y $V_C$ se cancelan y $\mathcal E$ queda en fase con $I$.

</details>

</details>

**Respuesta:**

- a) $Z = \mathcal E_{ef}/i_{ef} = 500\ \Omega$
- b) $R = Z\cos\phi = 250\ \Omega$; $|X_C| = Z\mathrm{sen}\ \phi = 433\ \Omega \Rightarrow C = 7{,}35\ \mu\text{F}$
- c) $V_{ef,R} = 50$ V
- d) $V_{ef,C} = (100^2 - 50^2)^{1/2}$ V $= 86{,}6$ V
- e) $L = 345$ mH
- f) $\langle P\rangle = 10$ W
- g) $V_{R,ef} = 100$ V, porque no deja de ser un circuito en paralelo.
- h) Diagramas de la guía:

![Fasores del ejercicio 1](img/ej-01-respuesta.png)

</details>

---

### Ejercicio 2

⭐ **Sirve para el 2º Parcial** (concepto base): ejercicio más simple que ayuda a entender el [tipo 15: RLC serie a partir de mediciones](../Segundo%20Parcial/guia-de-resolucion-7-alterna.md#15-rlc-serie-a-partir-de-mediciones) de la guía de resolución. Practica el ejercicio 1 pero inductivo: qué cambia entre una bobina y un capacitor.

Suponga que el circuito del ejercicio anterior fuera un RL serie, con la corriente ahora de valor *i<sub>ef</sub>*= 0,2 sen (2π50 t − π/3) A y los 80 V cayendo sobre el inductor. Indique y justifique cuáles resultados cambiarían y cómo.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Qué se mantiene.** La tensión, la corriente eficaz y el **módulo** del ángulo (60°) son los mismos. Ahora la corriente **atrasa**: es inductivo. Por lo tanto $Z$, $R$, $|X|$, $V_R$, $V_X$ y la potencia no cambian.

**Paso 2 — Inductancia.** Ahora la reactancia de 433 Ω es inductiva:

$$L = \frac{X_L}{\omega} = \frac{433}{314{,}16}\ \text{H} = 1{,}38\ \text{H}$$

**Paso 3 — Ítem e.** Hay que agregar un **capacitor** que resuene a 100 Hz con esa $L$:

$$C = \frac{1}{(2\omega)^2L} = \frac{1}{(628{,}3)^2\cdot1{,}378}\ \text{F} = 1{,}84\ \mu\text{F}$$

> El enunciado menciona "80 V cayendo sobre el inductor", pero con los mismos $Z$ y $\phi$ la tensión en el inductor es $433\cdot0{,}2 = 86{,}6$ V. La guía también considera que el ítem d no cambia.

**Paso 4 — Fasores.** Ahora la tensión adelanta 60° a la corriente; en resonancia siguen en fase.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- El mismo circuito del ejercicio 1, pero con una bobina en lugar del capacitor: ahora la corriente **atrasa** 60°.
- Piden: qué resultados cambian y cómo.

**La idea, desde cero.** Con corriente alterna, la tensión y la corriente oscilan como senos: $v = V_0\sin(\omega t)$, con $\omega = 2\pi f$. Cada elemento relaciona tensión y corriente de una forma distinta:

- **Resistencia:** $v = Ri$. Tensión y corriente suben y bajan juntas (en fase).
- **Bobina:** $v = L\ di/dt$. Se opone a los cambios de corriente, y la corriente queda **atrasada** 90°. Su "resistencia" en alterna es la reactancia $X_L = \omega L$: crece con la frecuencia.
- **Capacitor:** $v = q/C$. Tiene que cargarse antes de tener tensión, y la corriente queda **adelantada** 90°. Su reactancia es $X_C = 1/(\omega C)$: crece al bajar la frecuencia.

En serie, la "resistencia total" es la **impedancia** $Z = \sqrt{R^2 + (X_L - X_C)^2}$, y cumple $V = ZI$ (con amplitudes o con valores eficaces). Esto se ve en un triángulo rectángulo con catetos $R$ y $X_L - X_C$ e hipotenusa $Z$. El ángulo $\varphi$ del triángulo es el desfasaje entre tensión y corriente: $\cos\varphi = R/Z$. Si gana la bobina ($X_L > X_C$, **inductivo**), la tensión adelanta; si gana el capacitor (**capacitivo**), adelanta la corriente. El triángulo de impedancias tiene los mismos lados ($Z$, $R$, $\lvert X\rvert$), pero ahora la reactancia es de una bobina, no de un capacitor. Para la resonancia hay que agregar el elemento que falta, un capacitor.

**Resolución explicada.**

**Deducción de la reactancia inductiva** (atajo: $X_L = \omega L$). En la bobina $v = L\frac{di}{dt}$. Con $i = I_0\ \mathrm{sen}\ \omega t$:

$$v = L\omega I_0\cos\omega t = \omega LI_0\ \mathrm{sen}(\omega t + 90^\circ)$$

La amplitud de la tensión es $\omega L$ por la de la corriente ($X_L = \omega L$), y la tensión va 90° adelante: la corriente atrasa.

**Paso 1 — Qué se mantiene.** El generador (100 V), la corriente (0,2 A) y el ángulo (60°, ahora atrasando) son iguales. El triángulo de impedancias tiene los mismos lados: $Z = 500\ \Omega$, $R = 250\ \Omega$, $\lvert X\rvert = 433\ \Omega$. Por eso $V_R = 50$ V, $V_X = 86{,}6$ V y $P = 10$ W no cambian.

**Paso 2 — Qué cambia: el elemento.** Ahora los 433 Ω son de una bobina. De $X_L = \omega L$:

$$L = \frac{433}{314{,}16}\ \text{H} = 1{,}38\ \text{H}$$

**Paso 3 — Resonancia al doble de frecuencia.** Para cancelar una bobina hay que agregar un capacitor. De $\omega'^2LC = 1$ con $\omega' = 628{,}3$ rad/s:

$$C = \frac{1}{\omega'^2L} = \frac{1}{628{,}3^2\cdot1{,}378}\ \text{F} = 1{,}84\ \mu\text{F}$$

**Paso 4 — Fasores.** Ahora $V_L$ va 90° adelante de $I$, y $\mathcal E$ adelanta 60° a $I$.

</details>

</details>

**Respuesta:**

- (a) no cambia; (b) el valor de $|X|$ no cambia, y $|X_L| = Z\mathrm{sen}\ \phi = 433\ \Omega \Rightarrow L = 1{,}38$ H
- (c) no cambia; (d) no cambia; (e) $C = 1{,}83\ \mu\text{F}$; (f) no cambia
- g) Diagramas de la guía:

![Fasores del ejercicio 2](img/ej-02-respuesta.png)

</details>

---

### Ejercicio 3

⭐ **Sirve para el 2º Parcial** (parecido a ejercicios de parcial): practica el [tipo 15: RLC serie a partir de mediciones](../Segundo%20Parcial/guia-de-resolucion-7-alterna.md#15-rlc-serie-a-partir-de-mediciones) de la guía de resolución.

En las especificaciones de una lámpara incandescente se lee: 120 V, 60 W. Se sabe que la resistencia del filamento es de 240 Ω. Se desea conectar la lámpara a la red domiciliaria (220 V de tensión eficaz, 50 Hz) de manera tal que provea la misma potencia lumínica. Calcule el valor de la inductancia *L* que debe conectarse en serie con la lámpara para lograr el objetivo.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Corriente nominal.** Para dar la misma potencia, por la lámpara tiene que pasar la misma corriente que a 120 V:

$$I = \frac{P}{V_{nom}}$$

**Paso 2 — Impedancia necesaria con 220 V.**

$$Z = \frac{V_{red}}{I}$$

**Paso 3 — Reactancia y L.** $Z^2 = R^2 + X_L^2$:

$$L = \frac{\sqrt{Z^2 - R^2}}{\omega}$$

**Paso 4 — Cálculo.**

$$I = \frac{60}{120}\ \text{A} = 0{,}5\ \text{A} \qquad Z = \frac{220}{0{,}5}\ \Omega = 440\ \Omega$$

$$L = \frac{\sqrt{440^2 - 240^2}}{2\pi\cdot50}\ \text{H} = \frac{368{,}8}{314{,}16}\ \text{H} = 1{,}17\ \text{H}$$

(Se usa una inductancia y no una resistencia porque la bobina no disipa potencia.)

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Una lámpara de 120 V y 60 W (filamento de 240 Ω) se quiere conectar a 220 V y 50 Hz sin que cambie su potencia.
- Piden: qué bobina conectar en serie.

**La idea, desde cero.** Con corriente alterna, la tensión y la corriente oscilan como senos: $v = V_0\sin(\omega t)$, con $\omega = 2\pi f$. Cada elemento relaciona tensión y corriente de una forma distinta:

- **Resistencia:** $v = Ri$. Tensión y corriente suben y bajan juntas (en fase).
- **Bobina:** $v = L\ di/dt$. Se opone a los cambios de corriente, y la corriente queda **atrasada** 90°. Su "resistencia" en alterna es la reactancia $X_L = \omega L$: crece con la frecuencia.
- **Capacitor:** $v = q/C$. Tiene que cargarse antes de tener tensión, y la corriente queda **adelantada** 90°. Su reactancia es $X_C = 1/(\omega C)$: crece al bajar la frecuencia.

En serie, la "resistencia total" es la **impedancia** $Z = \sqrt{R^2 + (X_L - X_C)^2}$, y cumple $V = ZI$ (con amplitudes o con valores eficaces). Esto se ve en un triángulo rectángulo con catetos $R$ y $X_L - X_C$ e hipotenusa $Z$. El ángulo $\varphi$ del triángulo es el desfasaje entre tensión y corriente: $\cos\varphi = R/Z$. Si gana la bobina ($X_L > X_C$, **inductivo**), la tensión adelanta; si gana el capacitor (**capacitivo**), adelanta la corriente. Para que la lámpara dé la misma potencia, tiene que pasar por ella la misma corriente que a 120 V, porque $P = I^2R$ con $R$ fija. Con 220 V, para tener esa corriente hace falta una impedancia mayor, $Z = V/I$. La bobina aporta la reactancia que falta sin consumir potencia: una resistencia también serviría, pero desperdiciaría energía en calor.

**Resolución explicada.**

**Paso 1 — Qué tiene que pasar para la misma potencia.** La lámpara es una resistencia de 240 Ω y su potencia es $P = I^2R$. Si $R$ no cambia, la misma potencia exige la misma corriente que en sus condiciones nominales (120 V, 60 W). De $P = VI$:

$$I = \frac{60\ \text{W}}{120\ \text{V}} = 0{,}5\ \text{A}$$

(Comprobación: $I^2R = 0{,}25\cdot240 = 60$ W ✓.)

**Paso 2 — Impedancia total necesaria.** Con 220 V eficaces y 0,5 A, la ley de Ohm en alterna da $Z = \dfrac{220}{0{,}5} = 440\ \Omega$.

**Paso 3 — Reactancia que falta.** En serie, R y la bobina forman el triángulo $Z^2 = R^2 + X_L^2$:

$$X_L = \sqrt{440^2 - 240^2}\ \Omega = 368{,}8\ \Omega$$

**Paso 4 — Inductancia.** De $X_L = \omega L$, con $\omega = 2\pi\cdot50 = 314{,}16$ rad/s:

$$L = \frac{368{,}8}{314{,}16}\ \text{H} = 1{,}17\ \text{H}$$

**Paso 5 — Por qué una bobina.** Una resistencia en serie también limitaría la corriente, pero disiparía en calor $I^2R$. La bobina guarda energía en un cuarto de ciclo y la devuelve en el siguiente: en promedio no consume nada.

</details>

</details>

**Respuesta:** $L = 1{,}17$ H

</details>

---

### Ejercicio 4

⭐ **Sirve para el 2º Parcial** (parecido a ejercicios de parcial): practica el [tipo 18: Diagrama de fasores: identificar los elementos](../Segundo%20Parcial/guia-de-resolucion-7-alterna.md#18-diagrama-de-fasores-identificar-los-elementos) de la guía de resolución.

El diagrama de fases de la figura corresponde a un circuito de CA de sólo dos elementos pasivos que disipa 40W a 50Hz. Calcule el valor de esos elementos.

![Figura del ejercicio 4](img/ej-04.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Qué elementos son.** En el diagrama la corriente está **adelantada** respecto de la tensión: es un circuito capacitivo, con dos elementos **R y C**. Los valores son de pico: $i_0 = 2$ A y $\mathcal E_0 = 80$ V.

**Paso 2 — R.** Solo la resistencia disipa: $P = \tfrac12i_0^2R$:

$$R = \frac{2P}{i_0^2}$$

**Paso 3 — C.** $Z = \mathcal E_0/i_0$ y $X_C = \sqrt{Z^2 - R^2}$:

$$C = \frac{1}{\omega X_C}$$

**Paso 4 — Cálculo.**

$$R = \frac{80}{4}\ \Omega = 20\ \Omega \qquad Z = \frac{80}{2}\ \Omega = 40\ \Omega \qquad X_C = \sqrt{1600 - 400}\ \Omega = 34{,}6\ \Omega$$

$$C = \frac{1}{314{,}16\cdot34{,}6}\ \text{F} = 92\ \mu\text{F}$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Un circuito de solo dos elementos disipa 40 W a 50 Hz. En el diagrama de fasores la corriente va adelantada, y las amplitudes son 2 A y 80 V.
- Piden: cuáles son los dos elementos y cuánto valen.

**La idea, desde cero.** Un **fasor** es una flecha que representa una tensión o una corriente alterna: su largo es la amplitud y su ángulo, la fase. Lo único que importa es cuál va adelante (girada en sentido antihorario). Corriente adelantada → manda un capacitor. Como el circuito disipa potencia, el otro elemento tiene que ser una resistencia (bobina y capacitor no disipan).

Con corriente alterna, la tensión y la corriente oscilan como senos: $v = V_0\sin(\omega t)$, con $\omega = 2\pi f$. Cada elemento relaciona tensión y corriente de una forma distinta:

- **Resistencia:** $v = Ri$. Tensión y corriente suben y bajan juntas (en fase).
- **Bobina:** $v = L\ di/dt$. Se opone a los cambios de corriente, y la corriente queda **atrasada** 90°. Su "resistencia" en alterna es la reactancia $X_L = \omega L$: crece con la frecuencia.
- **Capacitor:** $v = q/C$. Tiene que cargarse antes de tener tensión, y la corriente queda **adelantada** 90°. Su reactancia es $X_C = 1/(\omega C)$: crece al bajar la frecuencia.

En serie, la "resistencia total" es la **impedancia** $Z = \sqrt{R^2 + (X_L - X_C)^2}$, y cumple $V = ZI$ (con amplitudes o con valores eficaces). Esto se ve en un triángulo rectángulo con catetos $R$ y $X_L - X_C$ e hipotenusa $Z$. El ángulo $\varphi$ del triángulo es el desfasaje entre tensión y corriente: $\cos\varphi = R/Z$. Si gana la bobina ($X_L > X_C$, **inductivo**), la tensión adelanta; si gana el capacitor (**capacitivo**), adelanta la corriente. **Potencias:** la activa (la que se consume de verdad, solo en la resistencia) es el promedio en un período de $v\cdot i$, que da $P = \tfrac12V_0I_0\cos\varphi = V_{EF}I_{EF}\cos\varphi = I_{EF}^2R$. Los **valores eficaces** son los de pico divididos $\sqrt2$, y son los que miden los instrumentos. La aparente es $S = V_{EF}I_{EF}$ y la reactiva $Q = V_{EF}I_{EF}\sin\varphi$: son los lados del triángulo de impedancias multiplicados por $I_{EF}^2$.

**Resolución explicada.**

**Deducción de la potencia media** (atajo: $P = \tfrac12I_0^2R$). En la resistencia, $p = i^2R = I_0^2R\ \mathrm{sen}^2\omega t$. El promedio de $\mathrm{sen}^2$ en un período es $\tfrac12$ (porque $\mathrm{sen}^2 + \cos^2 = 1$ y los dos promedian lo mismo), así que $P = \tfrac12I_0^2R$. En la bobina y el capacitor tensión y corriente están a 90°: el producto $v\cdot i$ es positivo medio ciclo y negativo el otro, y promedia cero.

**Paso 1 — Qué elementos son.** En el diagrama la corriente está adelantada respecto de la tensión. Eso solo pasa si hay un capacitor (una bobina la atrasaría, y una resistencia sola la pondría en fase). Como disipa potencia, el otro elemento tiene que ser una resistencia: **R y C**.

**Paso 2 — R a partir de la potencia.** Solo la resistencia disipa. Con la corriente de pico $i_0 = 2$ A:

$$R = \frac{2P}{i_0^2} = \frac{2\cdot40}{4}\ \Omega = 20\ \Omega$$

**Paso 3 — Impedancia.** Con amplitudes: $Z = \dfrac{80\ \text{V}}{2\ \text{A}} = 40\ \Omega$.

**Paso 4 — Reactancia.** Triángulo de impedancias: $X_C = \sqrt{Z^2 - R^2} = \sqrt{1600 - 400}\ \Omega = 34{,}6\ \Omega$.

**Paso 5 — Capacidad.** De $X_C = 1/\omega C$ con $\omega = 314{,}16$ rad/s:

$$C = \frac{1}{314{,}16\cdot34{,}6}\ \text{F} = 92\ \mu\text{F}$$

</details>

</details>

**Respuesta:** $R = 20\ \Omega$; $C = 92\ \mu\text{F}$

</details>

---

### Ejercicio 5

⭐ **Sirve para el 2º Parcial** (parecido a ejercicios de parcial): practica el [tipo 15: RLC serie a partir de mediciones](../Segundo%20Parcial/guia-de-resolucion-7-alterna.md#15-rlc-serie-a-partir-de-mediciones) de la guía de resolución.

Un circuito RLC serie de CA disipa 80 W. Se sabe que la corriente atrasa respecto de la tensión, cuyos valores de pico son *i<sub>0</sub>* = 2 A y *ℰ<sub>0</sub>* = 100 V, respectivamente.

a) Halle el valor de la diferencia *X<sub>L</sub> − X<sub>C</sub>* entre los valores de las reactancias inductiva y capacitiva.

b) ¿Aumentaría o disminuiría usted el valor de *C* si se propusiera hacer entrar al circuito en resonancia manteniendo constante el valor de *L* y la frecuencia del generador? Justifique su respuesta.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — R.** $P = \tfrac12i_0^2R$, así que $R = \dfrac{2P}{i_0^2}$.

**Paso 2 — Z.** $Z = \dfrac{\mathcal E_0}{i_0}$.

**Paso 3 — Reactancia neta.** La corriente atrasa, así que es inductivo y $X_L - X_C > 0$:

$$X_L - X_C = \sqrt{Z^2 - R^2}$$

**Paso 4 — Cálculo.**

$$R = \frac{160}{4}\ \Omega = 40\ \Omega \qquad Z = 50\ \Omega \qquad X_L - X_C = \sqrt{2500 - 1600}\ \Omega = 30\ \Omega$$

**Paso 5 — Ítem b.** Para la resonancia hace falta $X_C = X_L$, es decir **aumentar** $X_C = \dfrac{1}{\omega C}$. Con $\omega$ fija, eso se logra **disminuyendo** $C$.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Un RLC serie disipa 80 W. La corriente atrasa respecto de la tensión. Amplitudes: 2 A y 100 V.
- **a)** $X_L - X_C$. **b)** Para llevarlo a resonancia sin tocar L ni la frecuencia, ¿hay que aumentar o disminuir C?

**La idea, desde cero.** Con corriente alterna, la tensión y la corriente oscilan como senos: $v = V_0\sin(\omega t)$, con $\omega = 2\pi f$. Cada elemento relaciona tensión y corriente de una forma distinta:

- **Resistencia:** $v = Ri$. Tensión y corriente suben y bajan juntas (en fase).
- **Bobina:** $v = L\ di/dt$. Se opone a los cambios de corriente, y la corriente queda **atrasada** 90°. Su "resistencia" en alterna es la reactancia $X_L = \omega L$: crece con la frecuencia.
- **Capacitor:** $v = q/C$. Tiene que cargarse antes de tener tensión, y la corriente queda **adelantada** 90°. Su reactancia es $X_C = 1/(\omega C)$: crece al bajar la frecuencia.

En serie, la "resistencia total" es la **impedancia** $Z = \sqrt{R^2 + (X_L - X_C)^2}$, y cumple $V = ZI$ (con amplitudes o con valores eficaces). Esto se ve en un triángulo rectángulo con catetos $R$ y $X_L - X_C$ e hipotenusa $Z$. El ángulo $\varphi$ del triángulo es el desfasaje entre tensión y corriente: $\cos\varphi = R/Z$. Si gana la bobina ($X_L > X_C$, **inductivo**), la tensión adelanta; si gana el capacitor (**capacitivo**), adelanta la corriente. **Potencias:** la activa (la que se consume de verdad, solo en la resistencia) es el promedio en un período de $v\cdot i$, que da $P = \tfrac12V_0I_0\cos\varphi = V_{EF}I_{EF}\cos\varphi = I_{EF}^2R$. Los **valores eficaces** son los de pico divididos $\sqrt2$, y son los que miden los instrumentos. La aparente es $S = V_{EF}I_{EF}$ y la reactiva $Q = V_{EF}I_{EF}\sin\varphi$: son los lados del triángulo de impedancias multiplicados por $I_{EF}^2$. **Resonancia:** es la frecuencia en la que $X_L = X_C$, o sea $\omega_0 = 1/\sqrt{LC}$. Ahí bobina y capacitor se cancelan, $Z = R$ es mínima, la corriente es máxima y está en fase con la tensión. Por debajo de $\omega_0$ manda el capacitor; por encima, la bobina.

**Resolución explicada.**

**Paso 1 — R a partir de la potencia.** Solo disipa la resistencia, y la potencia media con valores de pico es $P = \tfrac12i_0^2R$ (el promedio de $\mathrm{sen}^2$ es $\tfrac12$):

$$R = \frac{2P}{i_0^2} = \frac{160}{4}\ \Omega = 40\ \Omega$$

**Paso 2 — Impedancia.** $Z = \dfrac{\mathcal E_0}{i_0} = \dfrac{100}{2}\ \Omega = 50\ \Omega$.

**Paso 3 — Reactancia neta (ítem a).** Del triángulo, $Z^2 = R^2 + (X_L - X_C)^2$, así que $\lvert X_L - X_C\rvert = \sqrt{2500 - 1600} = 30\ \Omega$. El signo sale del desfasaje: la corriente atrasa, así que manda la bobina, y $X_L - X_C = +30\ \Omega$.

**Paso 4 — Ítem b.** Resonancia es $X_L = X_C$. Hoy $X_C$ es 30 Ω más chica que $X_L$: hay que agrandarla. Como $X_C = \dfrac{1}{\omega C}$, con $\omega$ fija, $X_C$ crece si $C$ **disminuye**.

</details>

</details>

**Respuesta:**

- a) $X_L - X_C = 30\ \Omega$
- b) Como la tensión adelanta a la corriente, el circuito es inductivo ($X_L > X_C$). Para que entre en resonancia hay que lograr que $X_L = X_C$; se debe aumentar $X_C = (\omega C)^{-1}$, y para conseguirlo sin variar la frecuencia (ni la pulsación del generador) hay que disminuir $C$.

</details>

---

### Ejercicio 6

⭐ **Sirve para el 2º Parcial** (parecido a ejercicios de parcial): practica el [tipo 16: RLC serie con la frecuencia de resonancia como dato](../Segundo%20Parcial/guia-de-resolucion-7-alterna.md#16-rlc-serie-con-la-frecuencia-de-resonancia-como-dato) de la guía de resolución.

A un circuito RLC serie que opera a 50Hz y resuena a 40 Hz, se le suministra una potencia aparente de 60 VA. Si la corriente (cuya intensidad de pico es *i<sub>0</sub>* = 0,4 A) retrasa 37° respecto de la tensión, calcule:

a) el valor de *R*;

b) los valores de *L* y *C*.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Corriente eficaz.** $I_{EF} = i_0/\sqrt2 = 0{,}283$ A.

**Paso 2 — R (ítem a).** La potencia activa es $P = S\cos\phi = RI_{EF}^2$:

$$R = \frac{S\cos\phi}{I_{EF}^2}$$

$$R = \frac{60\cdot0{,}8}{0{,}08}\ \Omega = 600\ \Omega$$

**Paso 3 — Reactancia neta.** La corriente atrasa, así que es inductivo: $X = R\tan\phi$.

**Paso 4 — L y C (ítem b).** Usando $X = \omega L\left(1 - \dfrac{\omega_R^2}{\omega^2}\right)$:

$$L = \frac{R\tan\phi}{\omega\left(1 - (f_R/f)^2\right)} \qquad C = \frac{1}{\omega_R^2L}$$

**Paso 5 — Cálculo.**

$$X = 600\cdot0{,}7536\ \Omega = 452\ \Omega \qquad L = \frac{452}{314{,}16\cdot(1 - 0{,}64)}\ \text{H} = \frac{452}{113{,}1}\ \text{H} = 4{,}0\ \text{H}$$

$$C = \frac{1}{(2\pi\cdot40)^2\cdot4{,}0}\ \text{F} = 3{,}96\ \mu\text{F}$$

> La guía da $L \approx 0{,}84$ H y $C \approx 18{,}8\ \mu\text{F}$. Ese par cumple la condición de resonancia a 40 Hz, pero con él $X = 0{,}84\cdot113{,}1 = 95\ \Omega$ y $\tan\phi = 95/600$, es decir $\phi = 9°$ en lugar de 37°. Con los datos del enunciado ($R = 600\ \Omega$ y $\phi = 37°$) se obtiene $L = 4$ H y $C = 3{,}96\ \mu\text{F}$.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Un RLC serie trabaja a 50 Hz y resuena a 40 Hz. Potencia aparente 60 VA; corriente de pico 0,4 A, que atrasa 37°.
- **a)** R. **b)** L y C.

**La idea, desde cero.** Con corriente alterna, la tensión y la corriente oscilan como senos: $v = V_0\sin(\omega t)$, con $\omega = 2\pi f$. Cada elemento relaciona tensión y corriente de una forma distinta:

- **Resistencia:** $v = Ri$. Tensión y corriente suben y bajan juntas (en fase).
- **Bobina:** $v = L\ di/dt$. Se opone a los cambios de corriente, y la corriente queda **atrasada** 90°. Su "resistencia" en alterna es la reactancia $X_L = \omega L$: crece con la frecuencia.
- **Capacitor:** $v = q/C$. Tiene que cargarse antes de tener tensión, y la corriente queda **adelantada** 90°. Su reactancia es $X_C = 1/(\omega C)$: crece al bajar la frecuencia.

En serie, la "resistencia total" es la **impedancia** $Z = \sqrt{R^2 + (X_L - X_C)^2}$, y cumple $V = ZI$ (con amplitudes o con valores eficaces). Esto se ve en un triángulo rectángulo con catetos $R$ y $X_L - X_C$ e hipotenusa $Z$. El ángulo $\varphi$ del triángulo es el desfasaje entre tensión y corriente: $\cos\varphi = R/Z$. Si gana la bobina ($X_L > X_C$, **inductivo**), la tensión adelanta; si gana el capacitor (**capacitivo**), adelanta la corriente. **Potencias:** la activa (la que se consume de verdad, solo en la resistencia) es el promedio en un período de $v\cdot i$, que da $P = \tfrac12V_0I_0\cos\varphi = V_{EF}I_{EF}\cos\varphi = I_{EF}^2R$. Los **valores eficaces** son los de pico divididos $\sqrt2$, y son los que miden los instrumentos. La aparente es $S = V_{EF}I_{EF}$ y la reactiva $Q = V_{EF}I_{EF}\sin\varphi$: son los lados del triángulo de impedancias multiplicados por $I_{EF}^2$. **Resonancia:** es la frecuencia en la que $X_L = X_C$, o sea $\omega_0 = 1/\sqrt{LC}$. Ahí bobina y capacitor se cancelan, $Z = R$ es mínima, la corriente es máxima y está en fase con la tensión. Por debajo de $\omega_0$ manda el capacitor; por encima, la bobina. Saber la frecuencia de resonancia da una relación entre L y C: $C = 1/(\omega_0^2L)$. Reemplazando en la reactancia neta, queda una sola incógnita.

**Resolución explicada.**

**Deducción de la reactancia neta con la resonancia como dato** (atajo: $X = \omega L(1 - \omega_R^2/\omega^2)$). En resonancia $\omega_R^2 = \frac{1}{LC}$, o sea $\frac1C = \omega_R^2L$. Entonces

$$X_L - X_C = \omega L - \frac{1}{\omega C} = \omega L - \frac{\omega_R^2L}{\omega} = \omega L\left(1 - \frac{\omega_R^2}{\omega^2}\right)$$

Queda una sola incógnita, $L$.

**Paso 1 — Corriente eficaz.** $I_{EF} = \dfrac{0{,}4}{\sqrt2} = 0{,}283$ A, y $I_{EF}^2 = 0{,}08$ A².

**Paso 2 — R (ítem a).** La potencia activa es la aparente por el factor de potencia, $P = S\cos\phi = 60\cdot0{,}8 = 48$ W, y es la que disipa la resistencia, $P = RI_{EF}^2$:

$$R = \frac{48}{0{,}08}\ \Omega = 600\ \Omega$$

**Paso 3 — Reactancia neta.** En el triángulo, $\tan\phi = X/R$. La corriente atrasa (inductivo, $X > 0$): $X = 600\cdot\tan37^\circ = 452\ \Omega$.

**Paso 4 — L (ítem b).** Con la fórmula deducida, $\omega = 2\pi\cdot50 = 314{,}16$ rad/s y $(\omega_R/\omega)^2 = (40/50)^2 = 0{,}64$:

$$L = \frac{452}{314{,}16\cdot0{,}36}\ \text{H} = 4{,}0\ \text{H}$$

**Paso 5 — C.** De la condición de resonancia, $C = \dfrac{1}{\omega_R^2L} = \dfrac{1}{(2\pi\cdot40)^2\cdot4}\ \text{F} = 3{,}96\ \mu\text{F}$.

**Paso 6 — Comprobación.** $X_L = 314{,}16\cdot4 = 1257\ \Omega$, $X_C = \frac{1}{314{,}16\cdot3{,}96\times10^{-6}} = 804\ \Omega$, y la diferencia es 453 Ω ✓.

</details>

</details>

**Respuesta:** a) $R = 600\ \Omega$; b) $L \approx 4{,}0$ H y $C \approx 3{,}96\ \mu\text{F}$ (la guía: $L \approx 0{,}84$ H, $C \approx 18{,}8\ \mu\text{F}$; ver nota)

</details>

---

Continúa en la [parte 2](practica-2.md) (ejercicios 7 a 12).
