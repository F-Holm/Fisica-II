# 2º Parcial — Ejercicios de capacitores de los primeros parciales

Desde 2024 los capacitores (unidad 4) se toman en el 2º Parcial; antes se tomaban en el 1er Parcial. Este archivo junta los ejercicios de capacitores de los exámenes del [1er Parcial](../Primer%20Parcial/README.md) que hay en el repo, para practicarlos junto con los del 2º Parcial.

| Ejercicio | Examen original | Tema | Tipo de la [guía de resolución](guia-de-resolucion.md) del 2º Parcial |
|---|---|---|---|
| [1](#ejercicio-1) | [1er Parcial 19/08/2021, Ej. 2](../Primer%20Parcial/2021-08-19-1er-parcial.md#ejercicio-2) | Capacitores con llaves: reparto de carga entre dos columnas en serie | [1. Capacitores con llaves](guia-de-resolucion-4-capacitores.md#1-capacitores-con-llaves-energía-disipada) |
| [2](#ejercicio-2) | [1er Recuperatorio del 1er Parcial 16/12/2021, Ej. 1](../Primer%20Parcial/2021-12-16-1er-recuperatorio-1er-parcial.md#ejercicio-1) | Capacitor en un circuito con resistencias (y efecto Joule) | [20. Capacitor en un circuito con resistencias](guia-de-resolucion-4-capacitores.md#20-capacitor-en-un-circuito-con-resistencias-carga-en-estado-estacionario) |

Los otros exámenes del 1er Parcial del repo (12/02/2021 y 03/12/2026) no tienen ejercicios de capacitores. Las soluciones son las mismas que en los archivos originales, y los resultados coinciden con la resolución del profesor.

Cada ejercicio tiene un botón **Solución** con la respuesta y, adentro, un botón **Solución paso a paso** con la resolución corta (fórmulas y cuentas). Dentro de ese está **Solución paso a paso desde 0**, que traduce el enunciado, explica la teoría desde cero y deduce cada fórmula.

Volver al [índice de parciales](README.md).

---

### Ejercicio 1

**Fuente:** [1er Parcial 19/08/2021, Ej. 2](../Primer%20Parcial/2021-08-19-1er-parcial.md#ejercicio-2).

En el circuito de la figura los capacitores se hallan inicialmente descargados y la llave abierta. Se cierra la llave 1 y pasado un tiempo muy largo se abre la llave 1 y luego se cierra la llave 2. Determine las cargas finales en los capacitores.

![Figura del ejercicio 2](../Primer%20Parcial/img/2021-08-19-ej2.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Llave 1 cerrada.** La batería carga la columna izquierda: $C_1 = 6\ \mu\text{F}$ y $C_2 = 9\ \mu\text{F}$ **en serie** (misma carga):

$$Q_0 = \frac{C_1C_2}{C_1 + C_2}V = \frac{54}{15}\ \mu\text{F}\cdot20\ \text{V} = 72\ \mu\text{C}$$

**Paso 2 — Llave 1 abierta y llave 2 cerrada.** La batería queda afuera. La columna izquierda (serie, $C_{izq} = 3{,}6\ \mu\text{F}$, con 72 μC) queda conectada con la derecha (serie de 5 μF y 3 μF, $C_{der} = 1{,}875\ \mu\text{F}$, descargada). Las dos columnas quedan **en paralelo** y comparten la carga.

**Paso 3 — Conservación de la carga y misma tensión.**

$$Q_{izq} + Q_{der} = Q_0 \qquad \frac{Q_{izq}}{C_{izq}} = \frac{Q_{der}}{C_{der}} \quad\Rightarrow\quad V' = \frac{Q_0}{C_{izq} + C_{der}}$$

**Paso 4 — Cálculo.**

$$V' = \frac{72}{5{,}475}\ \text{V} = 13{,}15\ \text{V} \qquad Q_1 = Q_2 = 3{,}6\cdot13{,}15 = 47{,}4\ \mu\text{C} \qquad Q_3 = Q_4 = 1{,}875\cdot13{,}15 = 24{,}6\ \mu\text{C}$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Dos columnas de capacitores: la izquierda con 6 y 9 μF en serie, la derecha con 5 y 3 μF en serie. Primero la batería de 20 V carga la izquierda (llave 1); después se la desconecta y se unen las dos columnas (llave 2).
- **Qué piden:** la carga final de cada capacitor.

**La idea, desde cero.** Un capacitor guarda carga en proporción a su tensión: $Q = CV$. En **serie**, todos tienen la misma carga (lo que entra a una placa sale de la otra), y $\frac{1}{C_{eq}} = \sum\frac{1}{C_i}$. En **paralelo** tienen la misma tensión. Si se desconecta la batería, la carga ya no puede irse: se **conserva**, y al unir dos capacitores se reparte hasta que los dos quedan a la misma tensión.

**Resolución explicada.**

**Paso 1 — Carga inicial.** Serie de 6 y 9 μF: $C = \frac{54}{15} = 3{,}6$ μF. Con 20 V: $Q_0 = 72$ μC, la misma en los dos.

**Paso 2 — Al cerrar la llave 2.** La columna derecha (serie de 5 y 3 μF, 1,875 μF) queda en paralelo con la izquierda. La carga total sigue siendo 72 μC.

**Paso 3 — Misma tensión.** Dos capacitores en paralelo con carga total $Q_0$ equivalen a uno de $C_{izq} + C_{der}$: $V' = \frac{72}{5{,}475} = 13{,}15$ V.

**Paso 4 — Cargas.** Izquierda: $3{,}6\cdot13{,}15 = 47{,}4$ μC en cada uno. Derecha: $1{,}875\cdot13{,}15 = 24{,}6$ μC en cada uno.

</details>

</details>

**Respuesta:** $Q_{6\mu F} = Q_{9\mu F} = 47{,}4\ \mu\text{C}$; $Q_{5\mu F} = Q_{3\mu F} = 24{,}6\ \mu\text{C}$

</details>

---

### Ejercicio 2

**Fuente:** [1er Recuperatorio del 1er Parcial 16/12/2021, Ej. 1](../Primer%20Parcial/2021-12-16-1er-recuperatorio-1er-parcial.md#ejercicio-1). El ítem c) es de calorimetría (unidad 1): en el 2º Parcial no entra, pero se deja para no cortar el ejercicio.

Considere el circuito de la figura. En caso de ser posible, responda las siguientes preguntas asumiendo el estado estacionario en todos los casos.

**a)** Si se conecta un capacitor de 200 μF en serie con la resistencia R, ¿qué carga adquirirá?

**b)** Suponga ahora que el capacitor se encuentra en serie con la resistencia de 2 Ω. Si la lectura del amperímetro es de 1 A, ¿cuál es el valor de R?

**c)** En el caso del ítem anterior, ¿qué variación de temperatura experimentará, en un lapso de 4 minutos, una masa de 50 g de agua líquida encerrada en un recipiente adiabático junto con la resistencia de 6 Ω? (C<sub>agua</sub>=1 cal/(g <sup>0</sup>C); 1 cal=4,18 J).

![Figura del ejercicio 1](../Primer%20Parcial/img/2021-12-16-ej1.png)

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

Volver al [índice de parciales](README.md).
