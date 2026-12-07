# 2º Parcial — Ejercicio de capacitores conectados con polaridades opuestas (sin fecha)

[Resolución de un alumno, hoja 1 (foto)](Aula%20Virtual/Ejercicio%20de%20capacitores%20-%20Resoluci%C3%B3n%20de%20un%20alumno%20(1).jpeg) · [Hoja 2 (foto)](Aula%20Virtual/Ejercicio%20de%20capacitores%20-%20Resoluci%C3%B3n%20de%20un%20alumno%20(2).jpeg) · [Resolución oficial de un ejercicio parecido, de un final (foto)](Aula%20Virtual/Ejercicio%20de%20capacitores%20-%20Resoluci%C3%B3n%20oficial%20de%20un%20ejercicio%20parecido%20(final).jpeg) · Tema: dos capacitores cargados que se conectan entre sí (reparto de carga con polaridades opuestas).

> **De dónde sale.** No hay enunciado original: solo está la resolución manuscrita de un alumno (fotos del 26/11/2026). El enunciado de abajo está **reconstruido** a partir de esa resolución, con sus datos. Además hay una resolución oficial de un ejercicio del mismo estilo, tomado en un final, con otros números. Se resuelve con ese mismo método, y al final se muestra ese otro ejercicio como comparación.

Cada ejercicio tiene un botón **Solución** con la respuesta y, adentro, un botón **Solución paso a paso** con la resolución corta (fórmulas y cuentas). Dentro de ese está **Solución paso a paso desde 0**, que traduce el enunciado, explica la teoría desde cero y deduce cada fórmula. Los resultados coinciden con los de la resolución del alumno.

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

Volver al [índice de parciales](README.md).
