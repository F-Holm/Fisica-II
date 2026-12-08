# 2º Parcial — Ejercicios extra (sin fecha)

Ejercicios del estilo del 2º Parcial que no vienen de un examen con fecha.

| Ejercicio | Tema | Fotos |
|---|---|---|
| [1](#ejercicio-1) | Dos capacitores cargados unidos con polaridades opuestas | [resolución de un alumno, hoja 1](Aula%20Virtual/Ejercicio%20de%20capacitores%20-%20Resoluci%C3%B3n%20de%20un%20alumno%20(1).jpeg) · [hoja 2](Aula%20Virtual/Ejercicio%20de%20capacitores%20-%20Resoluci%C3%B3n%20de%20un%20alumno%20(2).jpeg) · [resolución oficial de un ejercicio parecido, de un final](Aula%20Virtual/Ejercicio%20de%20capacitores%20-%20Resoluci%C3%B3n%20oficial%20de%20un%20ejercicio%20parecido%20(final).jpeg) |
| [2](#ejercicio-2) | RLC serie a partir de mediciones: R, L, factor de potencia, resonancia y otro capacitor | [enunciado](Aula%20Virtual/Ejercicio%20extra%20-%20RLC%20serie%20-%20Enunciado.jpeg) |

> **De dónde sale cada uno.**
> - **Ejercicio 1.** No hay enunciado original: solo está la resolución manuscrita de un alumno (fotos del 26/11/2026). El enunciado está **reconstruido** a partir de esa resolución, con sus datos. Además hay una resolución oficial de un ejercicio del mismo estilo, tomado en un final, con otros números. Se resuelve con ese mismo método, y al final se muestra ese otro ejercicio como comparación.
> - **Ejercicio 2.** Solo está el enunciado (foto del 08/12/2026). Es, palabra por palabra, el [Ej. 4 del 1er Recuperatorio del 09/12/2021](2021-12-09-1er-recuperatorio-2do-parcial.md#ejercicio-4), así que se copia su resolución, que coincide con la del profesor de ese examen.

Cada ejercicio tiene un botón **Solución** con la respuesta y, adentro, un botón **Solución paso a paso** con la resolución corta (fórmulas y cuentas). Dentro de ese está **Solución paso a paso desde 0**, que traduce el enunciado, explica la teoría desde cero y deduce cada fórmula.

Volver al [índice de parciales](README.md).

---

### Ejercicio 1

*(Enunciado reconstruido.)* Dos capacitores, C<sub>1</sub>=20 μF y C<sub>2</sub>=50 μF, se cargan por separado hasta almacenar las energías U<sub>1</sub>=2,25 mJ y U<sub>2</sub>=1,6 mJ. Luego se los conecta entre sí formando un circuito cerrado, uniendo la placa positiva de cada uno con la placa negativa del otro.
**a)** Determine la carga final de cada capacitor.
**b)** Pasado un tiempo, se desconecta uno de los capacitores, se lo da vuelta y se lo vuelve a conectar. Determine las cargas finales y la energía final de cada capacitor.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Estado inicial.** De $U = \tfrac12CV^2$:

$$V_1 = \sqrt{\frac{2U_1}{C_1}} = \sqrt{\frac{2\cdot2{,}25\times10^{-3}}{20\times10^{-6}}}\ \text{V} = 15\ \text{V} \qquad V_2 = \sqrt{\frac{2\cdot1{,}6\times10^{-3}}{50\times10^{-6}}}\ \text{V} = 8\ \text{V}$$

$$Q_1 = C_1V_1 = 300\ \mu\text{C} \qquad Q_2 = C_2V_2 = 400\ \mu\text{C}$$

**Paso 2 — Ítem a: carga de cada "isla".** Una isla es un conductor aislado formado por un cable y las dos placas que une; su carga neta no puede cambiar. Cada isla une la placa $-$ de un capacitor con la $+$ del otro:

$$Q_{isla} = -Q_1 + Q_2 = -300 + 400 = 100\ \mu\text{C}$$

**Paso 3 — Malla y conservación** (método de la resolución oficial). Al final no hay corriente, así que la suma de tensiones en la malla es cero: los dos capacitores quedan con la **misma tensión**. Esa carga de 100 μC se reparte entre las dos placas de la isla:

$$\frac{\lvert Q_{1f}\rvert}{C_1} = \frac{\lvert Q_{2f}\rvert}{C_2} \qquad \lvert Q_{1f}\rvert + \lvert Q_{2f}\rvert = 100\ \mu\text{C}$$

$$V_f = \frac{100\ \mu\text{C}}{70\ \mu\text{F}} = 1{,}43\ \text{V} \qquad \lvert Q_{1f}\rvert = 20\cdot1{,}43 = 28{,}6\ \mu\text{C} \qquad \lvert Q_{2f}\rvert = 50\cdot1{,}43 = 71{,}4\ \mu\text{C}$$

La suma dio positiva, así que la polaridad supuesta es la correcta: en cada isla gana el signo del capacitor que tenía más carga ($C_2$), y C₁ queda con su polaridad invertida.

**Paso 4 — Ítem b: se da vuelta uno.** Ahora cada isla une placas de signo opuesto de los dos capacitores (cargados con 28,6 y 71,4 μC):

$$Q_{isla} = 71{,}4 - 28{,}6 = 42{,}9\ \mu\text{C} \qquad V_f = \frac{42{,}9\ \mu\text{C}}{70\ \mu\text{F}} = 0{,}612\ \text{V}$$

$$\lvert Q_{1f}\rvert = 20\cdot0{,}612 = 12{,}2\ \mu\text{C} \qquad \lvert Q_{2f}\rvert = 50\cdot0{,}612 = 30{,}6\ \mu\text{C}$$

**Paso 5 — Energías finales.**

$$U_{1f} = \frac{Q_{1f}^2}{2C_1} = \frac{(12{,}24\ \mu\text{C})^2}{2\cdot20\ \mu\text{F}} = 3{,}75\ \mu\text{J} \qquad U_{2f} = \frac{(30{,}61\ \mu\text{C})^2}{2\cdot50\ \mu\text{F}} = 9{,}37\ \mu\text{J}$$

De los 3,85 mJ del principio quedan 13,1 μJ: el resto se disipó en los cables en las dos conexiones.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Dos capacitores cargados por separado: uno de 20 μF con 2,25 mJ y otro de 50 μF con 1,6 mJ.
- Se los une entre sí, sin pila, con la placa positiva de cada uno conectada a la negativa del otro.
- **a)** Cuánta carga queda en cada uno cuando se terminan de mover las cargas.
- **b)** Después se da vuelta uno de ellos y se lo reconecta: las nuevas cargas y la energía de cada uno.

**La idea, desde cero.** Un capacitor son dos placas con cargas $+Q$ y $-Q$. Su tensión es $V = Q/C$ y su energía $U = \tfrac12CV^2 = \frac{Q^2}{2C}$. Al unir dos capacitores con cables, las cargas se mueven por los cables hasta que no hay más corriente. Eso pasa cuando los dos tienen **la misma tensión**: la malla no tiene pila, así que las tensiones tienen que compensarse.

¿Qué se conserva? Cada cable, junto con las dos placas que une, forma una **isla**: un pedazo de conductor aislado del resto, porque entre las placas de un capacitor hay aislante. La carga no puede entrar ni salir de una isla, solo moverse adentro. Por eso la **carga neta de cada isla se conserva**.

Si se une $+$ con $-$, las cargas de la isla se cancelan en parte: queda la **diferencia**. Esa diferencia se reparte entre los dos capacitores en proporción a su capacidad, porque a igual tensión $Q = CV$.

**Resolución explicada.**

**Deducción de $V = \sqrt{2U/C}$.** La energía de un capacitor es el trabajo necesario para cargarlo: $U = \int_0^Q\frac{q}{C}dq = \frac{Q^2}{2C} = \tfrac12CV^2$. Despejando, $V = \sqrt{2U/C}$.

**Paso 1 — Antes de conectar.** $V_1 = 15$ V y $V_2 = 8$ V; $Q_1 = 300$ μC y $Q_2 = 400$ μC.

**Paso 2 — Carga de la isla.** Cada isla junta $-300$ μC (de C₁) y $+400$ μC (de C₂): neto, $+100$ μC. La otra isla tiene $-100$ μC.

**Paso 3 — Reparto.** Las dos placas de la isla terminan con carga positiva, con la misma tensión en los dos capacitores. Es como un solo capacitor de $C_1 + C_2 = 70$ μF con 100 μC: $V = \frac{100}{70} = 1{,}43$ V. Cada uno se lleva $Q = CV$: $28{,}6$ μC el de 20 μF y $71{,}4$ μC el de 50 μF.

**Paso 4 — Signo.** Si se hubiera supuesto la polaridad final al revés, la suma de cargas habría dado $-100$ μC, o sea negativa: un absurdo (así razona la resolución del alumno). Con la otra polaridad da $+100$ μC: es la correcta.

**Paso 5 — Dar vuelta uno.** Antes de dar vuelta, los dos tenían la misma tensión y en cada isla se juntaban placas del mismo signo. Al invertir uno, cada cable une ahora una placa $+$ con una $-$: la isla tiene $71{,}4 - 28{,}6 = 42{,}9$ μC.

**Paso 6 — Nuevo reparto.** $V = \frac{42{,}9}{70} = 0{,}612$ V; $Q_1 = 12{,}2$ μC y $Q_2 = 30{,}6$ μC.

**Paso 7 — Energías.** $U = \frac{Q^2}{2C}$: $3{,}75$ μJ y $9{,}37$ μJ. Cada conexión pierde energía, aunque la carga de las islas se conserve: se disipa como calor en los cables mientras circula la corriente.

</details>

</details>

**Respuesta:**
- a) $\lvert Q_{1f}\rvert = 28{,}6\ \mu\text{C}$ y $\lvert Q_{2f}\rvert = 71{,}4\ \mu\text{C}$ (ambos a 1,43 V)
- b) $\lvert Q_{1f}\rvert = 12{,}2\ \mu\text{C}$ y $\lvert Q_{2f}\rvert = 30{,}6\ \mu\text{C}$ (ambos a 0,612 V); $U_{1f} = 3{,}75\ \mu\text{J}$ y $U_{2f} = 9{,}37\ \mu\text{J}$

</details>

**Ejercicio parecido (de la resolución oficial de un final).** Mismo planteo con $C_1 = 10$ μF a 10 V ($Q_{1o} = 100$ μC) y $C_2 = 20$ μF a 20 V ($Q_{2o} = 400$ μC), unidos con polaridades opuestas al cerrar una llave:

- malla: $-\dfrac{\lvert Q_{1f}\rvert}{C_1} + \dfrac{\lvert Q_{2f}\rvert}{C_2} = 0$;
- conservación en la isla: $\lvert Q_{1f}\rvert + \lvert Q_{2f}\rvert = -\lvert Q_{1o}\rvert + \lvert Q_{2o}\rvert = 300\ \mu\text{C}$;
- resultado: $\lvert Q_{1f}\rvert = 100\ \mu\text{C}$ y $\lvert Q_{2f}\rvert = 200\ \mu\text{C}$;
- energía: de $U_o = 4500\ \mu\text{J}$ a $U_f = 1500\ \mu\text{J}$.

---

### Ejercicio 2

Se conecta una bobina L en serie con una resistencia R, un capacitor C=60 μF y un generador de alterna a 80 Hz. La lectura del amperímetro es de 3 A, y la tensión eficaz medida en los extremos de la bobina es 120 V. **a)** Determine R y L, y justifique si el circuito es capacitivo o inductivo. **b)** Calcule el factor de potencia y la frecuencia de resonancia. **c)** ¿Existe un capacitor que pueda reemplazar al que se encuentra en el circuito sin que cambie el factor de potencia? En caso afirmativo, determínelo. En caso negativo, justifique.

> Es el mismo enunciado que el [Ej. 4 del 09/12/2021](2021-12-09-1er-recuperatorio-2do-parcial.md#ejercicio-4).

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

---

Volver al [índice de parciales](README.md).
