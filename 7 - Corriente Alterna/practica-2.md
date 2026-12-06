# Tema 7 — Corriente alterna: ejercicios resueltos (parte 2)

Ejercicios 7 a 12. [← Parte 1](practica.md) (ejercicios 1 a 6, con la introducción y el índice de ejercicios).

---

### Ejercicio 7

⭐ **Sirve para el 2º Parcial** (concepto base): ejercicio más simple que ayuda a entender el [tipo 16: RLC serie con la frecuencia de resonancia como dato](../Segundo%20Parcial/guia-de-resolucion-7-alterna.md#16-rlc-serie-con-la-frecuencia-de-resonancia-como-dato) de la guía de resolución. Practica por qué las tensiones de cada elemento no se suman como números (están desfasadas).

El voltímetro representado en el circuito serie RLC de la figura indica 90V. Calcule:

a) la tensión eficaz en cada elemento.

b) el valor de la frecuencia *f<sub>0</sub>* que debería tener el generador para que el circuito esté en resonancia.

![Figura del ejercicio 7](img/ej-07.png)

> ⚠️ En el PDF de la guía los rótulos de la figura están superpuestos ("200V; 60 Hz", "150 V; 400 Hz", "R₂ μF"). Los resultados de la guía se reproducen con: **generador de 150 V eficaces**, $C = 25\ \mu\text{F}$, $L = 0{,}1$ H y $\omega = 800$ s⁻¹ ($f \approx 127$ Hz). Se resuelve con esos datos.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Qué mide el voltímetro.** Está conectado sobre el capacitor y la bobina juntos. Sus tensiones están en **contrafase** (una a +90° y otra a −90° de la corriente), así que el voltímetro mide la **diferencia**:

$$V_{LC} = |V_L - V_C| = 90\ \text{V}$$

**Paso 2 — Tensión en R.** Por el triángulo de tensiones, $\mathcal E^2 = V_R^2 + (V_L - V_C)^2$:

$$V_R = \sqrt{\mathcal E^2 - V_{LC}^2} = \sqrt{150^2 - 90^2}\ \text{V} = 120\ \text{V}$$

**Paso 3 — Reactancias.**

$$X_L = \omega L = 800\cdot0{,}1 = 80\ \Omega \qquad X_C = \frac{1}{\omega C} = \frac{1}{800\cdot25\times10^{-6}} = 50\ \Omega$$

**Paso 4 — Corriente y tensiones (ítem a).**

$$I = \frac{V_{LC}}{X_L - X_C} = \frac{90}{30}\ \text{A} = 3\ \text{A}$$

$$V_L = 80\cdot3 = 240\ \text{V} \qquad V_C = 50\cdot3 = 150\ \text{V} \qquad V_R = 120\ \text{V}\ (R = 40\ \Omega)$$

Observar que $V_L$ y $V_C$ son **mayores** que la tensión del generador: es posible porque se restan.

**Paso 5 — Resonancia (ítem b).**

$$f_0 = \frac{1}{2\pi\sqrt{LC}} = \frac{1}{2\pi\sqrt{0{,}1\cdot25\times10^{-6}}}\ \text{Hz} = 101\ \text{Hz}$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Un RLC serie con un voltímetro conectado sobre la bobina y el capacitor juntos, que marca 90 V.
- **a)** La tensión eficaz en cada elemento. **b)** La frecuencia de resonancia.

**La idea, desde cero.** Con corriente alterna, la tensión y la corriente oscilan como senos: $v = V_0\sin(\omega t)$, con $\omega = 2\pi f$. Cada elemento relaciona tensión y corriente de una forma distinta:

- **Resistencia:** $v = Ri$. Tensión y corriente suben y bajan juntas (en fase).
- **Bobina:** $v = L\ di/dt$. Se opone a los cambios de corriente, y la corriente queda **atrasada** 90°. Su "resistencia" en alterna es la reactancia $X_L = \omega L$: crece con la frecuencia.
- **Capacitor:** $v = q/C$. Tiene que cargarse antes de tener tensión, y la corriente queda **adelantada** 90°. Su reactancia es $X_C = 1/(\omega C)$: crece al bajar la frecuencia.

En serie, la "resistencia total" es la **impedancia** $Z = \sqrt{R^2 + (X_L - X_C)^2}$, y cumple $V = ZI$ (con amplitudes o con valores eficaces). Esto se ve en un triángulo rectángulo con catetos $R$ y $X_L - X_C$ e hipotenusa $Z$. El ángulo $\varphi$ del triángulo es el desfasaje entre tensión y corriente: $\cos\varphi = R/Z$. Si gana la bobina ($X_L > X_C$, **inductivo**), la tensión adelanta; si gana el capacitor (**capacitivo**), adelanta la corriente. Las tensiones de la bobina y del capacitor están en **contrafase** (una a +90° y otra a −90° de la corriente), así que, sumadas, se restan: un voltímetro conectado sobre los dos mide $\lvert V_L - V_C\rvert$. Por eso cada una puede ser mayor que la tensión del generador. La tensión total cumple $V^2 = V_R^2 + (V_L - V_C)^2$ (triángulo de tensiones). **Resonancia:** es la frecuencia en la que $X_L = X_C$, o sea $\omega_0 = 1/\sqrt{LC}$. Ahí bobina y capacitor se cancelan, $Z = R$ es mínima, la corriente es máxima y está en fase con la tensión. Por debajo de $\omega_0$ manda el capacitor; por encima, la bobina.

**Resolución explicada.**

**Paso 1 — Por qué las tensiones de L y C se restan.** La tensión de la bobina va 90° adelante de la corriente y la del capacitor 90° atrás: están a 180° entre sí, en contrafase. Cuando una es máxima positiva, la otra es máxima negativa. El voltímetro sobre las dos mide la suma instantánea, cuya amplitud es la diferencia:

$$V_{LC} = \lvert V_L - V_C\rvert = 90\ \text{V}$$

**Paso 2 — Tensión en R.** La tensión de R está en fase con la corriente, a 90° de la de L y C. Las tres se suman como fasores: $\mathcal E^2 = V_R^2 + (V_L - V_C)^2$.

$$V_R = \sqrt{150^2 - 90^2}\ \text{V} = 120\ \text{V}$$

**Paso 3 — Reactancias.** Con $\omega = 800$ rad/s:

$$X_L = \omega L = 80\ \Omega \qquad X_C = \frac{1}{\omega C} = \frac{1}{800\cdot25\times10^{-6}}\ \Omega = 50\ \Omega$$

**Paso 4 — Corriente.** La bobina y el capacitor juntos se comportan como una reactancia de $X_L - X_C = 30\ \Omega$, con 90 V: $I = 90/30 = 3$ A.

**Paso 5 — Tensión en cada elemento (ítem a).** Ohm en cada uno: $V_L = 80\cdot3 = 240$ V, $V_C = 50\cdot3 = 150$ V, $V_R = 120$ V (y $R = 120/3 = 40\ \Omega$). $V_L$ supera la tensión del generador: es posible porque el capacitor la compensa casi entera.

**Paso 6 — Resonancia (ítem b).** $X_L = X_C$ quiere decir $\omega_0L = \frac{1}{\omega_0C}$, o sea $\omega_0 = \frac{1}{\sqrt{LC}}$, y $f_0 = \omega_0/2\pi$:

$$f_0 = \frac{1}{2\pi\sqrt{0{,}1\cdot25\times10^{-6}}}\ \text{Hz} = \frac{2000}{2\pi}\ \text{Hz} = 101\ \text{Hz}$$

</details>

</details>

**Respuesta:** a) $V_{ef,L} = 240$ V; $V_{ef,C} = 150$ V; $V_{ef,R} = 120$ V; b) $f_0 \approx 101$ Hz

</details>

---

### Ejercicio 8

⭐ **Sirve para el 2º Parcial** (parecido a ejercicios de parcial): practica el [tipo 15: RLC serie a partir de mediciones](../Segundo%20Parcial/guia-de-resolucion-7-alterna.md#15-rlc-serie-a-partir-de-mediciones) de la guía de resolución.

A un circuito RLC serie se le conecta una fuente que entrega una tensión ℰ(t)= 10 *sen* (500 s<sup>−1</sup> *t*) V. La inductancia es variable, en tanto que la resistencia es de 4Ω y el capacitor de 200 μF. Se ajusta el valor de *L* de tal manera que el diagrama de impedancias es el de la figura. En estas condiciones calcule:

a) los valores de la potencia que se suministra al circuito (potencia aparente) y la que entrega el circuito (potencia activa);

b) la tensión en función del tiempo en el resistor, en la bobina y en el capacitor.

![Figura del ejercicio 8](img/ej-08.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Leer el diagrama.** $R = 4\ \Omega$ y reactancia neta $X = X_L - X_C = -3\ \Omega$ (hacia abajo): es **capacitivo**. $Z = \sqrt{4^2 + 3^2} = 5\ \Omega$.

**Paso 2 — Reactancias.** $X_C = \dfrac{1}{500\cdot200\times10^{-6}} = 10\ \Omega$, así que $X_L = X_C - 3 = 7\ \Omega$ ($L = 14$ mH).

**Paso 3 — Corriente.** $i_0 = \mathcal E_0/Z = 2$ A. Como es capacitivo, la corriente **adelanta** $\phi = \arctan\dfrac34 = 37^\circ$:

$$i(t) = 2\mathrm{sen}\ (500t + 37^\circ)\ \text{A}$$

**Paso 4 — Potencias (ítem a).**

$$S = \tfrac12\mathcal E_0i_0 = \tfrac12\cdot10\cdot2 = 10\ \text{VA} \qquad P = \tfrac12i_0^2R = \tfrac12\cdot4\cdot4 = 8\ \text{W}$$

**Paso 5 — Tensiones (ítem b).** Cada una con su amplitud ($i_0$ por la reactancia o resistencia) y su fase respecto de la corriente:

$$V_R = i_0R\mathrm{sen}\ (500t + 37^\circ) = 8\mathrm{sen}\ (500t + 37^\circ)\ \text{V}$$

$$V_C = i_0X_C\mathrm{sen}\ (500t + 37^\circ - 90^\circ) = 20\mathrm{sen}\ (500t - 53^\circ)\ \text{V}$$

$$V_L = i_0X_L\mathrm{sen}\ (500t + 37^\circ + 90^\circ) = 14\mathrm{sen}\ (500t + 127^\circ)\ \text{V}$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Un RLC serie con fuente $10\sin(500t)$ V, $R = 4\ \Omega$, $C = 200$ μF y L ajustable. Dan el diagrama de impedancias.
- **a)** Las potencias aparente y activa. **b)** La tensión en cada elemento en función del tiempo.

**La idea, desde cero.** Con corriente alterna, la tensión y la corriente oscilan como senos: $v = V_0\sin(\omega t)$, con $\omega = 2\pi f$. Cada elemento relaciona tensión y corriente de una forma distinta:

- **Resistencia:** $v = Ri$. Tensión y corriente suben y bajan juntas (en fase).
- **Bobina:** $v = L\ di/dt$. Se opone a los cambios de corriente, y la corriente queda **atrasada** 90°. Su "resistencia" en alterna es la reactancia $X_L = \omega L$: crece con la frecuencia.
- **Capacitor:** $v = q/C$. Tiene que cargarse antes de tener tensión, y la corriente queda **adelantada** 90°. Su reactancia es $X_C = 1/(\omega C)$: crece al bajar la frecuencia.

En serie, la "resistencia total" es la **impedancia** $Z = \sqrt{R^2 + (X_L - X_C)^2}$, y cumple $V = ZI$ (con amplitudes o con valores eficaces). Esto se ve en un triángulo rectángulo con catetos $R$ y $X_L - X_C$ e hipotenusa $Z$. El ángulo $\varphi$ del triángulo es el desfasaje entre tensión y corriente: $\cos\varphi = R/Z$. Si gana la bobina ($X_L > X_C$, **inductivo**), la tensión adelanta; si gana el capacitor (**capacitivo**), adelanta la corriente. **Potencias:** la activa (la que se consume de verdad, solo en la resistencia) es el promedio en un período de $v\cdot i$, que da $P = \tfrac12V_0I_0\cos\varphi = V_{EF}I_{EF}\cos\varphi = I_{EF}^2R$. Los **valores eficaces** son los de pico divididos $\sqrt2$, y son los que miden los instrumentos. La aparente es $S = V_{EF}I_{EF}$ y la reactiva $Q = V_{EF}I_{EF}\sin\varphi$: son los lados del triángulo de impedancias multiplicados por $I_{EF}^2$. Cada elemento tiene su propia tensión: amplitud igual a la corriente de pico por su $R$ o su $X$, y una fase propia respecto de la corriente (0° en R, +90° en L, −90° en C).

**Resolución explicada.**

**Paso 1 — Leer el diagrama de impedancias.** El eje horizontal es $R = 4\ \Omega$ y el vertical la reactancia neta $X = X_L - X_C = -3\ \Omega$ (apunta hacia abajo: manda el capacitor). La hipotenusa es $Z = \sqrt{16 + 9} = 5\ \Omega$.

**Paso 2 — Reactancias.** $X_C = \dfrac{1}{500\cdot200\times10^{-6}} = 10\ \Omega$. Como $X_L - X_C = -3$, $X_L = 7\ \Omega$ y $L = 7/500 = 14$ mH.

**Paso 3 — Corriente.** Amplitud: $i_0 = \mathcal E_0/Z = 10/5 = 2$ A. Fase: $\tan\phi = \lvert X\rvert/R = 3/4$, $\phi = 37^\circ$, y como es capacitivo la corriente va adelante de la tensión:

$$i(t) = 2\ \mathrm{sen}(500t + 37^\circ)\ \text{A}$$

**Paso 4 — Potencias (ítem a).** Con valores de pico, cada potencia lleva un $\tfrac12$ (por los eficaces, $V_{EF}I_{EF} = \tfrac12V_0I_0$):

$$S = \tfrac12\cdot10\cdot2 = 10\ \text{VA} \qquad P = \tfrac12i_0^2R = \tfrac12\cdot4\cdot4 = 8\ \text{W}$$

Comprobación: $P = S\cos\phi = 10\cdot0{,}8 = 8$ W ✓.

**Paso 5 — Tensión en cada elemento (ítem b).** La amplitud es $i_0$ por su $R$ o su $X$, y la fase es la de la corriente más la propia del elemento (0° en R, +90° en L, −90° en C):

- R: $8\ \mathrm{sen}(500t + 37^\circ)$ V.
- C: $20\ \mathrm{sen}(500t - 53^\circ)$ V.
- L: $14\ \mathrm{sen}(500t + 127^\circ)$ V.

</details>

</details>

**Respuesta:**

- a) $S = 10$ VA; $P = 8$ W
- b) $V_R = i_0R = 8\mathrm{sen}\ (500t + 37^\circ)$ V; $V_C = i_0|X_C|\mathrm{sen}\ (500t + 37^\circ - 90^\circ) = 20\mathrm{sen}\ (500t - 53^\circ)$ V; $V_L = i_0X_L\mathrm{sen}\ (500t + 37^\circ + 90^\circ) = 14\mathrm{sen}\ (500t + 127^\circ)$ V

</details>

---

### Ejercicio 9

⭐ **Sirve para el 2º Parcial** (parecido a ejercicios de parcial): practica el [tipo 15: RLC serie a partir de mediciones](../Segundo%20Parcial/guia-de-resolucion-7-alterna.md#15-rlc-serie-a-partir-de-mediciones) de la guía de resolución.

Por un circuito *RLC* serie circula una corriente *i*(t) = 20 sen (2π50 t +37°) A. Sabiendo que la potencia activa es de 800 W y *C* = 530,7 μF

a) calcule los valores de *R* y *L*;

b) calcule cuál debería ser el valor de *L* para que la fuente entregara máxima potencia.

c) justifique por qué en este caso *L* debe aumentar para máxima potencia;

d) escriba las expresiones de la tensión en cada elemento del circuito;

e) realice el diagrama de impedancias;

f) construya el diagrama de tensiones y muestre que vale Kirchhoff;

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — R.** $P = \tfrac12i_0^2R$, de donde $R = \dfrac{2P}{i_0^2} = \dfrac{1600}{400} = 4\ \Omega$.

**Paso 2 — Tipo de circuito.** La corriente adelanta 37° (respecto de una tensión de fase 0): es **capacitivo**, con $X_C - X_L = R\tan37^\circ$.

**Paso 3 — L (ítem a).**

$$X_C = \frac{1}{\omega C} = \frac{1}{314{,}16\cdot530{,}7\times10^{-6}} = 6\ \Omega \qquad X_L = X_C - R\tan37^\circ = 6 - 3 = 3\ \Omega$$

$$L = \frac{X_L}{\omega} = \frac{3}{314{,}16}\ \text{H} = 9{,}55\ \text{mH}$$

**Paso 4 — Máxima potencia (ítem b).** Se da en resonancia, $X_L = X_C = 6\ \Omega$:

$$L = \frac{6}{314{,}16}\ \text{H} = 19{,}1\ \text{mH}$$

**Paso 5 — Ítem c.** Al ser capacitivo, la frecuencia de resonancia está **por debajo** de la de trabajo. Para correrla hacia arriba hay que aumentar $X_L$, es decir aumentar $L$.

**Paso 6 — Tensiones (ítem d).**

$$V_R = 20\cdot4 = 80\mathrm{sen}\ (2\pi50t + 37^\circ)\ \text{V}$$

$$V_C = 20\cdot6 = 120\mathrm{sen}\ (2\pi50t - 53^\circ)\ \text{V}$$

$$V_L = 20\cdot3 = 60\mathrm{sen}\ (2\pi50t + 127^\circ)\ \text{V}$$

**Paso 7 — Kirchhoff (ítem f).** Sumando fasores: $\mathcal E = \sqrt{V_R^2 + (V_C - V_L)^2} = \sqrt{80^2 + 60^2} = 100$ V $= Z\ i_0 = 5\cdot20$ ✓.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Un RLC serie con corriente $20\sin(2\pi50t + 37°)$ A, potencia activa 800 W y $C = 530{,}7$ μF.
- **a)** R y L. **b)** Qué L daría la máxima potencia. **c)** Por qué hay que aumentar L. **d)** a **f)** Tensiones, diagramas y Kirchhoff.

**La idea, desde cero.** Con corriente alterna, la tensión y la corriente oscilan como senos: $v = V_0\sin(\omega t)$, con $\omega = 2\pi f$. Cada elemento relaciona tensión y corriente de una forma distinta:

- **Resistencia:** $v = Ri$. Tensión y corriente suben y bajan juntas (en fase).
- **Bobina:** $v = L\ di/dt$. Se opone a los cambios de corriente, y la corriente queda **atrasada** 90°. Su "resistencia" en alterna es la reactancia $X_L = \omega L$: crece con la frecuencia.
- **Capacitor:** $v = q/C$. Tiene que cargarse antes de tener tensión, y la corriente queda **adelantada** 90°. Su reactancia es $X_C = 1/(\omega C)$: crece al bajar la frecuencia.

En serie, la "resistencia total" es la **impedancia** $Z = \sqrt{R^2 + (X_L - X_C)^2}$, y cumple $V = ZI$ (con amplitudes o con valores eficaces). Esto se ve en un triángulo rectángulo con catetos $R$ y $X_L - X_C$ e hipotenusa $Z$. El ángulo $\varphi$ del triángulo es el desfasaje entre tensión y corriente: $\cos\varphi = R/Z$. Si gana la bobina ($X_L > X_C$, **inductivo**), la tensión adelanta; si gana el capacitor (**capacitivo**), adelanta la corriente. **Potencias:** la activa (la que se consume de verdad, solo en la resistencia) es el promedio en un período de $v\cdot i$, que da $P = \tfrac12V_0I_0\cos\varphi = V_{EF}I_{EF}\cos\varphi = I_{EF}^2R$. Los **valores eficaces** son los de pico divididos $\sqrt2$, y son los que miden los instrumentos. La aparente es $S = V_{EF}I_{EF}$ y la reactiva $Q = V_{EF}I_{EF}\sin\varphi$: son los lados del triángulo de impedancias multiplicados por $I_{EF}^2$. **Resonancia:** es la frecuencia en la que $X_L = X_C$, o sea $\omega_0 = 1/\sqrt{LC}$. Ahí bobina y capacitor se cancelan, $Z = R$ es mínima, la corriente es máxima y está en fase con la tensión. Por debajo de $\omega_0$ manda el capacitor; por encima, la bobina. La máxima potencia se da en resonancia, porque ahí $Z$ es mínima y la corriente, máxima.

**Resolución explicada.**

**Paso 1 — R.** La potencia activa es la que disipa la resistencia, $P = \tfrac12i_0^2R$ con $i_0 = 20$ A:

$$R = \frac{2\cdot800}{400}\ \Omega = 4\ \Omega$$

**Paso 2 — Qué tipo de circuito.** La corriente tiene fase +37° respecto de la tensión: va adelante, así que manda el capacitor, $X_C > X_L$. Del triángulo de impedancias, $\tan37^\circ = \dfrac{X_C - X_L}{R}$, o sea $X_C - X_L = 4\cdot0{,}75 = 3\ \Omega$.

**Paso 3 — L (ítem a).** $X_C = \dfrac{1}{314{,}16\cdot530{,}7\times10^{-6}} = 6\ \Omega$, entonces $X_L = 3\ \Omega$ y $L = 3/314{,}16 = 9{,}55$ mH.

**Paso 4 — Máxima potencia (ítem b).** $P = \tfrac12i_0^2R$ con $i_0 = \mathcal E_0/Z$: la potencia es máxima cuando $Z$ es mínima. $Z = \sqrt{R^2 + (X_L - X_C)^2}$ es mínima cuando $X_L = X_C$ (resonancia). Hace falta $X_L = 6\ \Omega$: $L = 6/314{,}16 = 19{,}1$ mH.

**Paso 5 — Por qué aumentar L (ítem c).** Hoy $X_L < X_C$. Para igualarlas con la misma frecuencia hay que agrandar $X_L = \omega L$, es decir agrandar $L$. Dicho de otro modo: el circuito trabaja por debajo de la resonancia, y aumentar $L$ baja $\omega_0 = 1/\sqrt{LC}$ hasta la de trabajo.

**Paso 6 — Tensiones (ítem d).** Amplitud $i_0$ por cada $R$ o $X$, fase de la corriente más la propia:

- R: $80\ \mathrm{sen}(2\pi50t + 37^\circ)$ V.
- C: $120\ \mathrm{sen}(2\pi50t - 53^\circ)$ V.
- L: $60\ \mathrm{sen}(2\pi50t + 127^\circ)$ V.

**Paso 7 — Kirchhoff (ítem f).** Sumadas como números darían 260 V, pero son fasores: $V_L$ y $V_C$ se restan (120 − 60 = 60 V) y quedan a 90° de $V_R$. $\sqrt{80^2 + 60^2} = 100$ V, igual que $Zi_0 = 5\cdot20$ ✓.

</details>

</details>

**Respuesta:**

- a) $R = 4\ \Omega$; $L = 9{,}55$ mH
- b) $L = 19{,}1$ mH
- c) Porque si la tensión atrasa, el circuito es capacitivo. Luego, la frecuencia de resonancia se halla por debajo de la frecuencia de trabajo, de manera tal que para correr la frecuencia de resonancia hacia la derecha debe aumentarse la reactancia inductiva.
- d) $V_R = i(t)R = 80\mathrm{sen}\ (2\pi50t + 37^\circ)$ V; $V_C = i(t)|X_C| = 120\mathrm{sen}\ (2\pi50t - 53^\circ)$ V; $V_L = i(t)X_L = 60\mathrm{sen}\ (2\pi50t + 127^\circ)$ V
- e) y f) Diagramas de la guía ($\mathcal E = \sqrt{V_R^2 + V_X^2} = \sqrt{80^2 + 60^2} = 100$ V):

![Diagramas del ejercicio 9](img/ej-09-respuesta.png)

</details>

---

### Ejercicio 10

⭐ **Sirve para el 2º Parcial** (parecido a ejercicios de parcial): practica el [tipo 16: RLC serie con la frecuencia de resonancia como dato](../Segundo%20Parcial/guia-de-resolucion-7-alterna.md#16-rlc-serie-con-la-frecuencia-de-resonancia-como-dato) de la guía de resolución.

La potencia media que entrega un circuito *RLC* serie es de 86 W con un factor de potencia 0,86. El circuito trabaja a 50 Hz y resuena a 40 Hz. La corriente de pico es de 2 A.

a) justifique si el circuito es capacitivo o inductivo;

b) calcule los valores de *R* y *L*;

c) escriba la expresión de la tensión y de la corriente en el circuito;

d) escriba las expresiones de la tensión en cada elemento del circuito;

e) realice el diagrama de impedancias;

f) realice el diagrama de tensiones y muestre que vale Kirchhoff;

g) realice el diagrama de fases;

h) calcule el valor de las potencias aparente y reactiva y relaciónelas con la potencia activa.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Ítem a.** Trabaja **por encima** de la resonancia ($50 > 40$ Hz), así que $X_L > X_C$: **inductivo**. La tensión adelanta a la corriente.

**Paso 2 — R.** $P = \tfrac12i_0^2R$, entonces $R = \dfrac{2P}{i_0^2} = \dfrac{172}{4} = 43\ \Omega$.

**Paso 3 — Reactancia neta.** $\phi = \arccos0{,}86 = 30{,}7^\circ \approx 30^\circ$, así que $X = R\tan\phi$.

**Paso 4 — L y C.** Con $X = \omega L\left(1 - \dfrac{f_R^2}{f^2}\right)$:

$$L = \frac{R\tan\phi}{\omega(1 - 0{,}64)} \qquad C = \frac{1}{\omega_R^2L}$$

$$X = 43\cdot0{,}593 = 25{,}5\ \Omega \qquad L = \frac{25{,}5}{113{,}1}\ \text{H} = 0{,}226\ \text{H} \qquad C = \frac{1}{(251{,}3)^2\cdot0{,}226}\ \text{F} = 70\ \mu\text{F}$$

(La guía, redondeando $\phi = 30^\circ$, da $L = 222$ mH y $C = 72\ \mu\text{F}$.)

**Paso 5 — Tensión y corriente (ítem c).** $Z = R/\cos\phi = 50\ \Omega$, $\mathcal E_0 = Zi_0 = 100$ V. Tomando la tensión con fase 0, la corriente atrasa 30°:

$$\mathcal E(t) = 100\mathrm{sen}\ (2\pi50t)\ \text{V} \qquad i(t) = 2\mathrm{sen}\ (2\pi50t - \pi/6)\ \text{A}$$

**Paso 6 — Tensiones (ítem d).** $X_L = \omega L = 70{,}9\ \Omega$ y $X_C = 45{,}4\ \Omega$ (con los valores de la guía, 69,7 y 44,2):

$$V_R = 86\mathrm{sen}\ (2\pi50t - 30^\circ) \qquad V_C \approx 88{,}4\mathrm{sen}\ (2\pi50t - 120^\circ) \qquad V_L \approx 139{,}4\mathrm{sen}\ (2\pi50t + 60^\circ)$$

**Paso 7 — Kirchhoff (ítem f).** $\sqrt{86^2 + (139{,}4 - 88{,}4)^2} = \sqrt{86^2 + 51^2} = 100$ V ✓.

**Paso 8 — Potencias (ítem h).**

$$S = \tfrac12\mathcal E_0i_0 = 100\ \text{VA} \qquad Q = S\mathrm{sen}\ \phi = 51\ \text{VAR} \qquad P = \sqrt{S^2 - Q^2} = 86\ \text{W}$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Un RLC serie entrega 86 W con factor de potencia 0,86. Trabaja a 50 Hz, resuena a 40 Hz, y la corriente de pico es 2 A.
- **a)** Si es capacitivo o inductivo. **b)** R, L y C. **c)** a **h)** Tensiones, diagramas y potencias.

**La idea, desde cero.** Con corriente alterna, la tensión y la corriente oscilan como senos: $v = V_0\sin(\omega t)$, con $\omega = 2\pi f$. Cada elemento relaciona tensión y corriente de una forma distinta:

- **Resistencia:** $v = Ri$. Tensión y corriente suben y bajan juntas (en fase).
- **Bobina:** $v = L\ di/dt$. Se opone a los cambios de corriente, y la corriente queda **atrasada** 90°. Su "resistencia" en alterna es la reactancia $X_L = \omega L$: crece con la frecuencia.
- **Capacitor:** $v = q/C$. Tiene que cargarse antes de tener tensión, y la corriente queda **adelantada** 90°. Su reactancia es $X_C = 1/(\omega C)$: crece al bajar la frecuencia.

En serie, la "resistencia total" es la **impedancia** $Z = \sqrt{R^2 + (X_L - X_C)^2}$, y cumple $V = ZI$ (con amplitudes o con valores eficaces). Esto se ve en un triángulo rectángulo con catetos $R$ y $X_L - X_C$ e hipotenusa $Z$. El ángulo $\varphi$ del triángulo es el desfasaje entre tensión y corriente: $\cos\varphi = R/Z$. Si gana la bobina ($X_L > X_C$, **inductivo**), la tensión adelanta; si gana el capacitor (**capacitivo**), adelanta la corriente. **Potencias:** la activa (la que se consume de verdad, solo en la resistencia) es el promedio en un período de $v\cdot i$, que da $P = \tfrac12V_0I_0\cos\varphi = V_{EF}I_{EF}\cos\varphi = I_{EF}^2R$. Los **valores eficaces** son los de pico divididos $\sqrt2$, y son los que miden los instrumentos. La aparente es $S = V_{EF}I_{EF}$ y la reactiva $Q = V_{EF}I_{EF}\sin\varphi$: son los lados del triángulo de impedancias multiplicados por $I_{EF}^2$. **Resonancia:** es la frecuencia en la que $X_L = X_C$, o sea $\omega_0 = 1/\sqrt{LC}$. Ahí bobina y capacitor se cancelan, $Z = R$ es mínima, la corriente es máxima y está en fase con la tensión. Por debajo de $\omega_0$ manda el capacitor; por encima, la bobina. Con $\omega_0$ como dato: $C = 1/(\omega_0^2L)$, y la reactancia neta queda $X = \omega L\left(1 - \omega_0^2/\omega^2\right)$, con una sola incógnita.

**Resolución explicada.**

**Paso 1 — Inductivo o capacitivo (ítem a).** $X_L = \omega L$ crece con la frecuencia y $X_C = 1/\omega C$ baja. En resonancia (40 Hz) son iguales; a 50 Hz, más arriba, $X_L$ ya superó a $X_C$: **inductivo**, la tensión adelanta a la corriente.

**Paso 2 — R (ítem b).** Potencia media con la corriente de pico: $R = \dfrac{2P}{i_0^2} = \dfrac{172}{4} = 43\ \Omega$.

**Paso 3 — Reactancia neta.** Factor de potencia $\cos\phi = 0{,}86$, así que $\phi = 30{,}7^\circ$ y $\tan\phi = 0{,}593$. Del triángulo, $X = R\tan\phi = 25{,}5\ \Omega$.

**Paso 4 — L y C.** Como en la resonancia $\frac1C = \omega_R^2L$, la reactancia neta es $X = \omega L\left(1 - \frac{\omega_R^2}{\omega^2}\right)$, con $(40/50)^2 = 0{,}64$:

$$L = \frac{25{,}5}{314{,}16\cdot0{,}36}\ \text{H} = 0{,}226\ \text{H} \qquad C = \frac{1}{(2\pi\cdot40)^2\cdot0{,}226}\ \text{F} = 70\ \mu\text{F}$$

**Paso 5 — Tensión y corriente (ítem c).** $Z = R/\cos\phi = 50\ \Omega$ y $\mathcal E_0 = Zi_0 = 100$ V. Con la tensión de fase cero y la corriente atrasada 30°:

$$\mathcal E(t) = 100\ \mathrm{sen}(2\pi50t)\ \text{V} \qquad i(t) = 2\ \mathrm{sen}(2\pi50t - 30^\circ)\ \text{A}$$

**Paso 6 — Tensiones (ítem d).** Amplitudes $i_0R = 86$ V, $i_0X_C\approx88$ V, $i_0X_L\approx139$ V (con los $L$ y $C$ redondeados de la guía; con los de arriba salen 91 V y 142 V); fases $-30^\circ$ (R, como la corriente), $-120^\circ$ (C, 90° menos) y $+60^\circ$ (L, 90° más).

**Paso 7 — Kirchhoff (ítem f).** $V_L - V_C\approx51$ V, a 90° de $V_R$: $\sqrt{86^2 + 51^2} = 100$ V ✓.

**Paso 8 — Potencias (ítem h).** Son los lados del triángulo de impedancias multiplicados por $I_{EF}^2 = 2$ A²:

$$S = ZI_{EF}^2 = 100\ \text{VA} \qquad Q = XI_{EF}^2 = 51\ \text{VAR} \qquad P = RI_{EF}^2 = 86\ \text{W}$$

y cumplen $S^2 = P^2 + Q^2$.

</details>

</details>

**Respuesta:**

- a) El circuito es inductivo porque la frecuencia de resonancia está por debajo de la de trabajo. Luego, la tensión adelanta a la corriente.
- b) $R = 43\ \Omega$; $L = 222$ mH; $C = 72\ \mu\text{F}$
- c) $\mathcal E(t) = 100\mathrm{sen}\ (2\pi50t)$ V; $i(t) = 2\mathrm{sen}\ (2\pi50t - \pi/6)$ A
- d) $V_R = 86\mathrm{sen}\ (2\pi50t - \pi/3)$ V (la guía; con la corriente atrasada 30° corresponde −π/6); $V_C = 88{,}4\mathrm{sen}\ (2\pi50t - 120^\circ)$ V; $V_L = 139{,}4\mathrm{sen}\ (2\pi50t + 60^\circ)$ V
- e), f), g) Diagramas de la guía ($\mathcal E = \sqrt{86^2 + 51^2} = 100$ V):

![Diagramas del ejercicio 10](img/ej-10-respuesta.png)

- h) $S = 100$ VA; $Q = 51$ VAR; $P = [S^2 - Q^2]^{1/2} = 86$ W

</details>

---

### Ejercicio 11

⭐ **Sirve para el 2º Parcial** (concepto base): ejercicio más simple que ayuda a entender el [tipo 16: RLC serie con la frecuencia de resonancia como dato](../Segundo%20Parcial/guia-de-resolucion-7-alterna.md#16-rlc-serie-con-la-frecuencia-de-resonancia-como-dato) de la guía de resolución. Practica resonancia en su forma más simple: tensión y corriente en fase significa $X_L = X_C$.

Cuando la llave del circuito de la figura está en la posición 2, la tensión y la corriente están en fase. Calcule:

a) el coeficiente de autoinducción *L* de la bobina.

b) el factor de potencia del circuito cuando la llave está en la posición 1.

*R<sub>1</sub>* = 12 Ω ; *R<sub>2</sub>* = 8 Ω ; *C* = 500 μF ; ε(t) = 10 V sen(400 s<sup>−1</sup>*t*)

![Figura del ejercicio 11](img/ej-11.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Posición 2.** El circuito es $R_1$, $L$ y $C$ en serie. Si tensión y corriente están en fase, hay **resonancia**: $X_L = X_C$.

$$L = \frac{X_C}{\omega} = \frac{1}{\omega^2C}$$

$$X_C = \frac{1}{400\cdot500\times10^{-6}} = 5\ \Omega \qquad L = \frac{5}{400}\ \text{H} = 12{,}5\ \text{mH}$$

**Paso 2 — Posición 1.** La llave conecta $R_1$ con $R_2$, que va a la línea inferior: la bobina queda **fuera** del circuito. Queda un circuito RC serie con $R_{eq} = R_1 + R_2$:

$$\cos\phi = \cos\left[\arctan\frac{X_C}{R_1 + R_2}\right] = \cos\left[\arctan\frac{5}{20}\right] = 0{,}97$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Un circuito con una llave. En la posición 2 quedan $R_1$, L y C en serie, y la tensión y la corriente están en fase. En la posición 1 la bobina queda afuera y entra $R_2$.
- **a)** L. **b)** El factor de potencia en la posición 1.

**La idea, desde cero.** Con corriente alterna, la tensión y la corriente oscilan como senos: $v = V_0\sin(\omega t)$, con $\omega = 2\pi f$. Cada elemento relaciona tensión y corriente de una forma distinta:

- **Resistencia:** $v = Ri$. Tensión y corriente suben y bajan juntas (en fase).
- **Bobina:** $v = L\ di/dt$. Se opone a los cambios de corriente, y la corriente queda **atrasada** 90°. Su "resistencia" en alterna es la reactancia $X_L = \omega L$: crece con la frecuencia.
- **Capacitor:** $v = q/C$. Tiene que cargarse antes de tener tensión, y la corriente queda **adelantada** 90°. Su reactancia es $X_C = 1/(\omega C)$: crece al bajar la frecuencia.

En serie, la "resistencia total" es la **impedancia** $Z = \sqrt{R^2 + (X_L - X_C)^2}$, y cumple $V = ZI$ (con amplitudes o con valores eficaces). Esto se ve en un triángulo rectángulo con catetos $R$ y $X_L - X_C$ e hipotenusa $Z$. El ángulo $\varphi$ del triángulo es el desfasaje entre tensión y corriente: $\cos\varphi = R/Z$. Si gana la bobina ($X_L > X_C$, **inductivo**), la tensión adelanta; si gana el capacitor (**capacitivo**), adelanta la corriente. **Resonancia:** es la frecuencia en la que $X_L = X_C$, o sea $\omega_0 = 1/\sqrt{LC}$. Ahí bobina y capacitor se cancelan, $Z = R$ es mínima, la corriente es máxima y está en fase con la tensión. Por debajo de $\omega_0$ manda el capacitor; por encima, la bobina. "Tensión y corriente en fase" es la señal de resonancia: $X_L = X_C$. El factor de potencia es $\cos\varphi = R/Z$.

**Resolución explicada.**

**Paso 1 — Posición 2: qué significa "en fase".** El desfasaje cumple $\tan\phi = \dfrac{X_L - X_C}{R}$. Si tensión y corriente están en fase, $\phi = 0$, así que $X_L = X_C$: el circuito está en resonancia.

**Paso 2 — L (ítem a).** $X_C = \dfrac{1}{400\cdot500\times10^{-6}} = 5\ \Omega$. Con $X_L = \omega L = 5\ \Omega$:

$$L = \frac{5}{400}\ \text{H} = 12{,}5\ \text{mH}$$

**Paso 3 — Posición 1: qué circuito queda.** La bobina queda afuera y la corriente pasa por $R_1$, $R_2$ y C en serie. Dos resistencias en serie suman: $R_{eq} = 20\ \Omega$.

**Paso 4 — Factor de potencia (ítem b).** $Z = \sqrt{R_{eq}^2 + X_C^2} = \sqrt{400 + 25} = 20{,}6\ \Omega$, y

$$\cos\phi = \frac{R_{eq}}{Z} = \frac{20}{20{,}6} = 0{,}97$$

</details>

</details>

**Respuesta:** a) $L = 12{,}5$ mH; b) FP $= \cos\phi = \cos[\arctan X/R_{eq}] = 0{,}97$

</details>

---

### Ejercicio 12

⭐ **Sirve para el 2º Parcial** (parecido a ejercicios de parcial): practica el [tipo 19: Afirmaciones verdaderas o falsas sobre RLC](../Segundo%20Parcial/guia-de-resolucion-7-alterna.md#19-afirmaciones-verdaderas-o-falsas-sobre-rlc) de la guía de resolución.

Del siguiente conjunto de proposiciones, indique cuáles son las dos correctas

- La impedancia de un circuito de CA es independiente de la frecuencia.
- Por encima de la frecuencia de resonancia un circuito RLC serie de CA tiene carácter capacitivo.
- En un circuito RLC serie capacitivo la tensión adelanta a la corriente
- La potencia activa es una medida de la potencia que por ciclo disipan la bobina y el capacitor.
- La potencia aparente es una medida de la potencia total desarrollada en un circuito de CA.
- Un circuito RLC serie de CA es inductivo cuando el valor de L es mayor que el de C.
- En un circuito de CA la potencia aparente es de 1 VA. Entonces, si la potencia reactiva vale 0,707 VAR el factor de potencia vale 0,707.
- La corriente sólo es alterna si es una onda senoidal.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

- "Z independiente de la frecuencia": **falso**. $X_L$ y $X_C$ dependen de $\omega$.
- "Por encima de resonancia es capacitivo": **falso**. Es inductivo.
- "Capacitivo: la tensión adelanta": **falso**. Adelanta la corriente.
- "La activa es lo que disipan la bobina y el capacitor": **falso**. Ellos no disipan; disipa la resistencia.
- "La aparente mide la potencia total desarrollada": **verdadero**.
- "Inductivo si L > C": **falso**. No tiene sentido comparar henrios con faradios; se comparan $X_L$ y $X_C$.
- "S = 1 VA, Q = 0,707 VAR ⇒ FP = 0,707": **verdadero**. $P = \sqrt{1 - 0{,}5} = 0{,}707$ W, y $\cos\phi = P/S = 0{,}707$.
- "Solo es alterna si es senoidal": **falso**. Basta con que cambie de sentido periódicamente (cuadrada, triangular, etc.).

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Ocho afirmaciones sobre circuitos de alterna; dos son correctas.

**La idea, desde cero.** Con corriente alterna, la tensión y la corriente oscilan como senos: $v = V_0\sin(\omega t)$, con $\omega = 2\pi f$. Cada elemento relaciona tensión y corriente de una forma distinta:

- **Resistencia:** $v = Ri$. Tensión y corriente suben y bajan juntas (en fase).
- **Bobina:** $v = L\ di/dt$. Se opone a los cambios de corriente, y la corriente queda **atrasada** 90°. Su "resistencia" en alterna es la reactancia $X_L = \omega L$: crece con la frecuencia.
- **Capacitor:** $v = q/C$. Tiene que cargarse antes de tener tensión, y la corriente queda **adelantada** 90°. Su reactancia es $X_C = 1/(\omega C)$: crece al bajar la frecuencia.

En serie, la "resistencia total" es la **impedancia** $Z = \sqrt{R^2 + (X_L - X_C)^2}$, y cumple $V = ZI$ (con amplitudes o con valores eficaces). Esto se ve en un triángulo rectángulo con catetos $R$ y $X_L - X_C$ e hipotenusa $Z$. El ángulo $\varphi$ del triángulo es el desfasaje entre tensión y corriente: $\cos\varphi = R/Z$. Si gana la bobina ($X_L > X_C$, **inductivo**), la tensión adelanta; si gana el capacitor (**capacitivo**), adelanta la corriente. **Potencias:** la activa (la que se consume de verdad, solo en la resistencia) es el promedio en un período de $v\cdot i$, que da $P = \tfrac12V_0I_0\cos\varphi = V_{EF}I_{EF}\cos\varphi = I_{EF}^2R$. Los **valores eficaces** son los de pico divididos $\sqrt2$, y son los que miden los instrumentos. La aparente es $S = V_{EF}I_{EF}$ y la reactiva $Q = V_{EF}I_{EF}\sin\varphi$: son los lados del triángulo de impedancias multiplicados por $I_{EF}^2$. **Resonancia:** es la frecuencia en la que $X_L = X_C$, o sea $\omega_0 = 1/\sqrt{LC}$. Ahí bobina y capacitor se cancelan, $Z = R$ es mínima, la corriente es máxima y está en fase con la tensión. Por debajo de $\omega_0$ manda el capacitor; por encima, la bobina.

**Resolución explicada.**

Se usan: $X_L = \omega L$ y $X_C = 1/\omega C$ (dependen de la frecuencia); el triángulo de impedancias; y el de potencias, $S^2 = P^2 + Q^2$, $\cos\phi = P/S$.

- **Z y la frecuencia.** $Z = \sqrt{R^2 + (\omega L - 1/\omega C)^2}$ depende de $\omega$. **Falso.**
- **Por encima de la resonancia.** Al subir $\omega$, $X_L$ crece y $X_C$ baja: por encima gana la bobina, es inductivo. **Falso.**
- **Capacitivo y tensión adelantada.** En el capacitor la corriente adelanta; si manda el capacitor, el circuito entero tiene la corriente adelantada. **Falso.**
- **Potencia activa.** Bobina y capacitor guardan y devuelven energía: promedian cero. La activa es la de la resistencia. **Falso.**
- **Potencia aparente.** $S = V_{EF}I_{EF}$ es la total que pone en juego el circuito (activa y reactiva). **Verdadero.**
- **L mayor que C.** Son magnitudes distintas (H y F); lo que se compara es $\omega L$ con $1/\omega C$, ambos en Ω. **Falso.**
- **S = 1 VA y Q = 0,707 VAR.** $P = \sqrt{S^2 - Q^2} = \sqrt{1 - 0{,}5} = 0{,}707$ W, y $\cos\phi = P/S = 0{,}707$. **Verdadero.**
- **Solo senoidal.** Alterna es cualquier corriente que cambia de sentido periódicamente; la senoidal es un caso. **Falso.**

</details>

</details>

**Respuesta:**

- La potencia aparente es una medida de la potencia total desarrollada en un circuito de CA.
- En un circuito de CA la potencia aparente es de 1 VA. Entonces, si la potencia reactiva vale 0,707 VAR el factor de potencia vale 0,707.

</details>

---

[← Parte 1](practica.md) (ejercicios 1 a 6, con la introducción y el índice de ejercicios).
