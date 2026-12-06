# Tema 4 — Capacitores y dieléctricos: ejercicios resueltos

Ejercicios de la [Guía de ejercicios de Capacitores y dieléctricos](Aula%20Virtual/Gu%C3%ADa%20de%20ejercicios%20-%20Capacitores%20y%20diel%C3%A9ctricos.pdf). Los enunciados están copiados textualmente de la guía.

Cada ejercicio tiene un botón **Solución** con la respuesta. Adentro hay dos niveles de explicación, uno dentro del otro:

- **Solución paso a paso**: la resolución corta, con las fórmulas y las cuentas. Sirve para repasar o para controlar lo que hiciste.
- **Solución paso a paso desde 0** (dentro del anterior): para alguien que no sabe nada del tema. Arranca con **Qué piden, en palabras** (el enunciado traducido) y **La idea, desde cero** (la teoría necesaria, explicada sobre ese ejercicio), y después resuelve explicando cada paso y deduciendo cada fórmula desde su integral o su ley.

Los ejercicios 8 a 15 están en la [parte 2](practica-2.md): en una sola página GitHub no llega a mostrar todas las fórmulas.

Teoría: [resumen del tema](teoria.md). Constantes: $\varepsilon_0 = 8{,}85\times10^{-12}$ C²/(N m²), $k_0 = 9\times10^9$ N m²/C².

**⭐ Para el 2º Parcial:** 5 de los 15 ejercicios están marcados con ⭐. Hay de dos clases: los **parecidos a ejercicios de parcial** y los de **concepto base**, más simples, que sirven para entender lo que después se usa en el parcial (el de capacitores con llaves, que se toma desde 2024). Para el 1er Parcial, ver su [guía de resolución](../Primer%20Parcial/guia-de-resolucion.md). Si estudiás para el 2º Parcial, alcanza con hacer los marcados; los demás se pueden saltear.

| Bloque | Ejercicios |
|---|---|
| Asociación de capacitores | [1](#ejercicio-1) ⭐ · [3](#ejercicio-3) ⭐ · [5](#ejercicio-5) ⭐ · [6](#ejercicio-6) ⭐ |
| Geometría y capacidad | [2](#ejercicio-2) · [4](#ejercicio-4) ⭐ · [12](practica-2.md#ejercicio-12) |
| Dieléctricos, D, P | [7](#ejercicio-7) · [8](practica-2.md#ejercicio-8) · [9](practica-2.md#ejercicio-9) · [10](practica-2.md#ejercicio-10) · [11](practica-2.md#ejercicio-11) · [13](practica-2.md#ejercicio-13) · [14](practica-2.md#ejercicio-14) |
| Conceptual | [15](practica-2.md#ejercicio-15) |

---

### Ejercicio 1

⭐ **Sirve para el 2º Parcial** (parecido a ejercicios de parcial): practica el [tipo 1: Capacitores con llaves: energía disipada](../Segundo%20Parcial/guia-de-resolucion-4-capacitores.md#1-capacitores-con-llaves-energ%C3%ADa-disipada) de la guía de resolución.

Los capacitores del circuito de la figura valen *C<sub>1</sub>*=4μF; *C<sub>2</sub>*=6μF; *C<sub>3</sub>*=12,6μF; *C<sub>4</sub>*=2μF; *C<sub>5</sub>*=8μF. En régimen estacionario, calcule:

a) la capacidad equivalente de la configuración;

b) la carga almacenada en cada capacitor;

c) la ddp a la que se encuentra cada capacitor;

d) la energía almacenada por cada capacitor y la del sistema

![Figura del ejercicio 1](img/ej-01.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Estructura.** $C_1$ y $C_2$ en serie; ese par en paralelo con $C_3$ (bloque A). $C_4$ y $C_5$ en paralelo (bloque B). A y B en serie con la pila de 50 V.

**Paso 2 — Ítem a)** (todo en μF).

$$C_{12} = \frac{4\cdot6}{10} = 2{,}4 \qquad C_A = 2{,}4 + 12{,}6 = 15 \qquad C_B = 2 + 8 = 10 \qquad C_{eq} = \frac{15\cdot10}{25} = 6\ \mu\text{F}$$

**Paso 3 — Ítems b) y c).** Carga de la pila: $Q = 6\cdot50 = 300\ \mu\text{C}$, la misma en A y en B (serie).

$$V_A = \frac{300}{15} = 20\ \text{V} \qquad V_B = \frac{300}{10} = 30\ \text{V}$$

$$Q_4 = 2\cdot30 = 60 \qquad Q_5 = 8\cdot30 = 240 \qquad Q_3 = 12{,}6\cdot20 = 252 \qquad Q_1 = Q_2 = 2{,}4\cdot20 = 48\ \ (\mu\text{C})$$

$$V_1 = \frac{48}{4} = 12\ \text{V} \qquad V_2 = \frac{48}{6} = 8\ \text{V}$$

**Paso 4 — Ítem d).** $U = \tfrac12CV^2$ (en μJ):

$$U_1 = 288 \quad U_2 = 192 \quad U_3 = 2520 \quad U_4 = 900 \quad U_5 = 3600 \quad U_T = 7500 = \tfrac12\cdot6\cdot50^2\ ✓$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Cinco capacitores conectados a una pila de 50 V: $C_1 = 4$, $C_2 = 6$, $C_3 = 12{,}6$, $C_4 = 2$ y $C_5 = 8$, todos en μF.
- "Régimen estacionario": pasó mucho tiempo, los capacitores terminaron de cargarse y ya no circula corriente.
- **a)** Un único capacitor que equivalga a todo el circuito. **b)** y **c)** La carga y la tensión de cada uno. **d)** La energía de cada uno y la total.

**La idea, desde cero.** Un capacitor son dos placas metálicas enfrentadas que no se tocan. La pila saca electrones de una placa y los pone en la otra: una queda con $+Q$ y la otra con $-Q$. La corriente no lo atraviesa, solo lo carga. Cuanta más carga tiene, mayor es la tensión entre sus placas: $Q = CV$, donde $C$ (la capacidad) es cuánta carga guarda por cada volt. Para resolver circuitos de capacitores hay que reconocer dos formas de conexión:

| | Cómo se ve | Qué tienen igual |
|---|---|---|
| **Paralelo** | los dos extremos de uno están unidos a los dos extremos del otro | la misma **tensión** |
| **Serie** | uno a continuación del otro, sin nada más conectado en la unión | la misma **carga** |

- *Por qué en paralelo tienen la misma tensión.* Un cable sin corriente está todo al mismo potencial. Las placas de la izquierda están unidas por cable y tienen el mismo potencial; lo mismo las de la derecha. La diferencia entre los dos lados es la misma para los dos capacitores.
- *Por qué en serie tienen la misma carga.* El pedazo de metal entre los dos (la placa derecha de uno, el cable y la placa izquierda del otro) está aislado. Antes de conectar la pila tenía carga total cero, y la carga no puede entrar ni salir. Si una de sus placas queda con $-Q$, la otra tiene que quedar con $+Q$.

**Paso 1 — Leer el circuito.** $C_1$ y $C_2$ están uno detrás del otro, en serie. $C_3$ va de los mismos dos puntos que ese par, así que está en paralelo con él: eso forma el bloque izquierdo. $C_4$ y $C_5$ comparten sus dos extremos: están en paralelo y forman el bloque derecho. Los dos bloques están en serie con la pila.

**Paso 2 — Fórmulas de combinación (deducidas).**

*Paralelo*: misma $V$, y las cargas se suman:

$$Q = C_aV + C_bV = (C_a + C_b)V \quad\Rightarrow\quad C_{eq} = C_a + C_b$$

*Serie*: misma $Q$, y las tensiones se suman:

$$V = \frac{Q}{C_a} + \frac{Q}{C_b} \quad\Rightarrow\quad \frac{1}{C_{eq}} = \frac1{C_a} + \frac1{C_b} \quad\Leftrightarrow\quad C_{eq} = \frac{C_aC_b}{C_a + C_b}$$

En serie, la equivalente siempre es menor que la menor de las dos.

**Paso 3 — Ítem a: simplificar de adentro hacia afuera** (todo en μF).

$$C_{12} = \frac{4\cdot6}{4 + 6} = 2{,}4 \qquad C_A = C_{12} + C_3 = 2{,}4 + 12{,}6 = 15 \qquad C_B = C_4 + C_5 = 10$$

$$C_{eq} = \frac{C_AC_B}{C_A + C_B} = \frac{15\cdot10}{25} = 6\ \mu\text{F}$$

**Paso 4 — Carga que entrega la pila.** Todo el circuito equivale a un capacitor de 6 μF conectado a 50 V:

$$Q = C_{eq}V = 6\cdot50 = 300\ \mu\text{C}$$

**Paso 5 — Volver hacia atrás: los dos bloques.** Están en serie, así que los dos tienen 300 μC:

$$V_A = \frac{300}{15} = 20\ \text{V} \qquad V_B = \frac{300}{10} = 30\ \text{V} \qquad (20 + 30 = 50\ \text{V}\ ✓)$$

**Paso 6 — Abrir el bloque derecho.** $C_4$ y $C_5$ están en paralelo, así que los dos tienen 30 V:

$$Q_4 = 2\cdot30 = 60\ \mu\text{C} \qquad Q_5 = 8\cdot30 = 240\ \mu\text{C} \qquad (60 + 240 = 300\ ✓)$$

**Paso 7 — Abrir el bloque izquierdo.** $C_3$ y el par $C_{12}$ están en paralelo, así que los dos tienen 20 V:

$$Q_3 = 12{,}6\cdot20 = 252\ \mu\text{C} \qquad Q_{12} = 2{,}4\cdot20 = 48\ \mu\text{C} \qquad (252 + 48 = 300\ ✓)$$

**Paso 8 — Abrir el par $C_1$–$C_2$.** Están en serie, así que cada uno tiene 48 μC (no se suman):

$$V_1 = \frac{48}{4} = 12\ \text{V} \qquad V_2 = \frac{48}{6} = 8\ \text{V} \qquad (12 + 8 = 20\ \text{V}\ ✓)$$

Con la misma carga, el capacitor más chico de una serie se queda con la mayor tensión ($V = Q/C$).

**Paso 9 — Ítem d: energía.** *De dónde sale:* con carga $q$, la tensión del capacitor es $q/C$, y agregar $dq$ cuesta $\frac qC\ dq$. Sumando de 0 a $Q$:

$$U = \int_0^Q\frac qC\ dq = \frac{Q^2}{2C} = \tfrac12CV^2$$

En μF y V, la energía sale en μJ:

$$U_1 = \tfrac12\cdot4\cdot12^2 = 288 \quad U_2 = \tfrac12\cdot6\cdot8^2 = 192 \quad U_3 = \tfrac12\cdot12{,}6\cdot20^2 = 2520 \quad U_4 = \tfrac12\cdot2\cdot30^2 = 900 \quad U_5 = \tfrac12\cdot8\cdot30^2 = 3600$$

Total: 7500 μJ. Control: $\tfrac12C_{eq}V^2 = \tfrac12\cdot6\cdot50^2 = 7500\ \mu\text{J}$ ✓.

**Resumen del método.** (1) Identificar serie y paralelo. (2) Simplificar hasta $C_{eq}$. (3) $Q = C_{eq}V$. (4) Volver hacia atrás: en serie se copia la carga y se reparte la tensión; en paralelo se copia la tensión y se reparte la carga. (5) $U = \tfrac12CV^2$ para cada uno, y verificar con $\tfrac12C_{eq}V^2$.

</details>

</details>

**Respuesta:**

- a) $C_{eq} = 6\ \mu\text{F}$
- b) $Q_1 = Q_2 = 48\ \mu\text{C}$; $Q_3 = 252\ \mu\text{C}$; $Q_4 = 60\ \mu\text{C}$; $Q_5 = 240\ \mu\text{C}$
- c) $V_1 = 12$ V; $V_2 = 8$ V; $V_3 = 20$ V; $V_4 = V_5 = 30$ V
- d) $U_1 = 288\ \mu\text{J}$; $U_2 = 192\ \mu\text{J}$; $U_3 = 2520\ \mu\text{J}$; $U_4 = 900\ \mu\text{J}$; $U_5 = 3600\ \mu\text{J}$; $U_T = U_1 + \dots + U_5 = C_{eq}V^2/2 = 7500\ \mu\text{J}$

</details>

---

### Ejercicio 2

Entre las placas de un capacitor plano paralelo de placas de área *A* y distancia interplacas *d* se introduce una lámina metálica de espesor *e < d* y de igual área *A* que la placa.

a) calcule la nueva capacidad del capacitor;

b) demuestre que la ubicación de la placa dentro del capacitor es irrelevante.

![Figura del ejercicio 2](img/ej-02.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Qué hace la lámina.** En sus caras se inducen cargas $\mp Q$ y adentro del metal $E = 0$. El sistema queda como **dos capacitores en serie**: uno entre la placa superior y la lámina (separación $D_1$) y otro entre la lámina y la placa inferior (separación $D_2$). El espesor que queda vacío es $D_1 + D_2 = d - e$.

**Paso 2 — Serie.**

$$\frac{1}{C'} = \frac{D_1}{\varepsilon_0A} + \frac{D_2}{\varepsilon_0A} = \frac{D_1 + D_2}{\varepsilon_0A} = \frac{d - e}{\varepsilon_0A}$$

$$C' = \frac{\varepsilon_0A}{d - e}$$

**Paso 3 — Ítem b.** El resultado depende solo de $D_1 + D_2 = d - e$, no de cómo se reparte esa distancia: la posición de la lámina no importa.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Un capacitor de placas paralelas (área $A$, separación $d$). Entre las placas se mete una lámina de metal de espesor $e$, paralela a ellas.
- **a)** La nueva capacidad. **b)** Mostrar que no importa a qué altura se ponga la lámina.

**La idea, desde cero.** Un capacitor plano son dos placas de área $A$ a distancia $d$, y su capacidad es $C = \varepsilon_0A/d$: más área, más lugar para carga; más distancia, menos capacidad. Dentro de un metal en equilibrio el campo eléctrico es cero, porque sus electrones libres se mueven hasta anularlo. Por eso la lámina metálica "se come" un espesor $e$ en el que no hay campo, y en sus dos caras aparecen cargas $-Q$ y $+Q$ enfrentadas a las de las placas. El resultado es lo mismo que dos capacitores puestos uno detrás del otro (en serie): de la placa de arriba a la lámina, y de la lámina a la placa de abajo.

**Resolución explicada.**

**Deducción de la capacidad de un capacitor plano** (atajo: $C = \varepsilon_0A/d$). Si una placa tiene carga $Q$ repartida en el área $A$, su densidad de carga es $\sigma = Q/A$. Gauss con una cajita que atraviesa la placa da un campo uniforme entre las placas, $E = \sigma/\varepsilon_0$. La tensión es la integral del campo de una placa a la otra:

$$V = \int_0^d E\ dx = Ed = \frac{Q\ d}{\varepsilon_0A} \quad\Rightarrow\quad C = \frac QV = \frac{\varepsilon_0A}{d}$$

**Paso 1 — Qué pasa con la lámina.** La placa de arriba tiene $+Q$. Atrae electrones libres de la lámina hacia la cara de arriba de la lámina, que queda con $-Q$. La lámina era neutra, así que su cara de abajo queda con $+Q$, enfrentada a la placa de abajo ($-Q$). Dentro del metal de la lámina el campo es cero. Quedan dos zonas con campo $E = \sigma/\varepsilon_0$: arriba de la lámina (espesor $D_1$) y abajo (espesor $D_2$), con $D_1 + D_2 = d - e$.

**Paso 2 — Ítem a): la tensión como integral.** Se suma el campo a lo largo de todo el espesor, tramo por tramo:

$$V = \frac{\sigma}{\varepsilon_0}D_1 + 0\cdot e + \frac{\sigma}{\varepsilon_0}D_2 = \frac{Q\ (d - e)}{\varepsilon_0A} \quad\Rightarrow\quad C' = \frac QV = \frac{\varepsilon_0A}{d - e}$$

Es lo mismo que dos capacitores en serie ($1/C' = D_1/\varepsilon_0A + D_2/\varepsilon_0A$): la serie suma tensiones con la misma carga, que es justo lo que se hizo. En la práctica, la lámina "achica" la distancia entre placas en $e$, y por eso la capacidad aumenta.

**Paso 3 — Ítem b).** En el resultado aparece solo $D_1 + D_2 = d - e$. Si la lámina sube, $D_1$ baja y $D_2$ sube lo mismo, y la suma no cambia. La posición no importa.

</details>

</details>

**Respuesta:**

- a) $C' = \varepsilon_0A/(d - e)$
- b) Uno de los capacitores tendrá separación $D_1$ y el otro $D_2$, con $D_1 + D_2 = d - e$. Los capacitores quedan en serie, y su capacidad equivalente será $C_{eq} = \varepsilon_0A/(D_1 + D_2) = \varepsilon_0A/(d - e)$.

</details>

---

### Ejercicio 3

⭐ **Sirve para el 2º Parcial** (concepto base): ejercicio más simple que ayuda a entender el [tipo 1: Capacitores con llaves: energía disipada](../Segundo%20Parcial/guia-de-resolucion-4-capacitores.md#1-capacitores-con-llaves-energ%C3%ADa-disipada) de la guía de resolución. Practica serie y paralelo sin cuentas: qué pasa con la capacidad equivalente y con la carga cuando se saca un capacitor.

Sean los capacitores de la figura, para los que se cumple la relación *C<sub>1</sub> < C<sub>2</sub> < C<sub>3</sub>*.

a) justifique por qué el valor de la capacidad equivalente del sistema es menor que *C<sub>1</sub>*;

b) si se retira el capacitor *C<sub>3</sub>*, justifique si la capacidad del sistema aumenta, disminuye o permanece inalterada;

c) si se retira el capacitor *C<sub>3</sub>*, justifique si la carga almacenada por *C<sub>1</sub>* aumenta, disminuye o permanece inalterada.

![Figura del ejercicio 3](img/ej-03.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Estructura.** $C_1$ en serie con el paralelo $C_{23} = C_2 + C_3$:

$$C_{eq} = \frac{C_1\ C_{23}}{C_1 + C_{23}} = \frac{C_1}{1 + C_1/C_{23}} < C_1$$

**Ítem a.** En serie, $1/C_{eq} = 1/C_1 + 1/C_{23} > 1/C_1$, así que $C_{eq} < C_1$: la equivalente en serie es menor que la menor.

**Ítem b.** Sin $C_3$, el paralelo pasa de $C_2 + C_3$ a $C_2$ (disminuye) y, con él, la $C_{eq}$ de la serie.

**Ítem c.** $C_1$ está en serie, así que su carga es la del sistema: $Q_1 = C_{eq}V$. Con la misma $V$ y menor $C_{eq}$, $Q_1$ **disminuye**.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- $C_1$ en serie con el grupo de $C_2$ y $C_3$ en paralelo, y se sabe que $C_1 < C_2 < C_3$.
- **a)** Explicar por qué la capacidad total es menor que $C_1$. **b)** Si se saca $C_3$, ¿la capacidad total sube, baja o queda igual? **c)** Y la carga de $C_1$, ¿sube, baja o queda igual?

**La idea, desde cero.** En **paralelo** (mismos dos extremos) las capacidades se suman, porque es como agrandar las placas. En **serie** (uno detrás del otro) se suman las inversas, $1/C_{eq} = 1/C_a + 1/C_b$, porque los dos tienen la misma carga y las tensiones se suman. Una consecuencia: en serie la equivalente es siempre menor que la menor de las capacidades. Además, en una serie todos los elementos tienen la misma carga que el conjunto, $Q = C_{eq}V$.

**Resolución explicada.**

**Deducción de paralelo y serie.** *Paralelo:* misma tensión $V$, las cargas se suman: $Q = C_aV + C_bV$, así que $C_{eq} = C_a + C_b$. *Serie:* misma carga $Q$, las tensiones se suman: $V = Q/C_a + Q/C_b$; dividiendo por $Q$, $1/C_{eq} = 1/C_a + 1/C_b$.

**Paso 1 — Leer el circuito.** $C_2$ y $C_3$ comparten sus dos extremos: paralelo, $C_{23} = C_2 + C_3$. $C_1$ está a continuación de ese grupo, sin nada más conectado en la unión: serie.

**Paso 2 — Ítem a).** En la serie, $\dfrac{1}{C_{eq}} = \dfrac{1}{C_1} + \dfrac{1}{C_{23}}$. El segundo término es positivo, así que $1/C_{eq}$ es **mayor** que $1/C_1$, y entonces $C_{eq}$ es **menor** que $C_1$. En palabras: poner capacitores en serie es como alejar las placas, y la capacidad baja por debajo de la del más chico.

**Paso 3 — Ítem b).** Si se saca $C_3$, el paralelo pasa de $C_2 + C_3$ a solo $C_2$: baja. Con $C_{23}$ más chico, $1/C_{23}$ sube, $1/C_{eq}$ sube y $C_{eq}$ **baja**.

**Paso 4 — Ítem c).** $C_1$ está en serie con todo el resto, así que tiene la misma carga que el conjunto: $Q_1 = C_{eq}V$. La pila mantiene la misma $V$ y $C_{eq}$ bajó, así que $Q_1$ **disminuye**.

</details>

</details>

**Respuesta:**

- a) Porque hay una serie y la capacidad equivalente es menor que la menor de las capacidades.
- b) Disminuye, porque disminuye la capacidad del paralelo.
- c) Disminuye, porque la capacidad total es menor y la carga de la serie disminuye.

</details>

---

### Ejercicio 4

⭐ **Sirve para el 2º Parcial** (concepto base): ejercicio más simple que ayuda a entender el [tipo 16: RLC serie con la frecuencia de resonancia como dato](../Segundo%20Parcial/guia-de-resolucion-7-alterna.md#16-rlc-serie-con-la-frecuencia-de-resonancia-como-dato) de la guía de resolución. Practica calcular una capacidad con Gauss y la integral del potencial, el mismo método que da el capacitor cilíndrico del 12/12/2024.

La esfera metálica de radio *r<sub>1</sub>* tiene carga *Q>0* y se halla rodeada por una cáscara metálica, esférica y concéntrica, de radios *r<sub>2</sub>* y *r<sub>3</sub> > r<sub>2</sub>*. Calcule:

a) la diferencia de potencial entre las superficies de radios *r<sub>1</sub>* y *r<sub>3</sub>*;

b) el potencial de la esfera de radio *r<sub>1</sub>*;

c) la capacidad del sistema;

d) la capacidad de la esfera de radio *r<sub>1</sub>*.

![Figura del ejercicio 4](img/ej-04.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Cargas.** Esfera: $Q$ en $r_1$. La cáscara (neutra) tiene $-Q$ inducida en $r_2$ y $+Q$ en $r_3$.

**Paso 2 — Campos (Gauss).** $E = kQ/r^2$ para $r_1 < r < r_2$; $E = 0$ en el metal ($r_2 < r < r_3$); $E = kQ/r^2$ para $r > r_3$.

**Paso 3 — Ítem a.** Solo hay campo entre $r_1$ y $r_2$ (dentro del metal no cae potencial):

$$V(r_3) - V(r_1) = -\int_{r_1}^{r_2}\frac{k_0Q}{r^2}dr = k_0Q\left(\frac{1}{r_2} - \frac{1}{r_1}\right)$$

**Paso 4 — Ítem b.** Con $V(\infty) = 0$: $V(r_3) = k_0Q/r_3$, y sumando la caída del ítem a:

$$V(r_1) = k_0Q\left(\frac{1}{r_3} + \frac{1}{r_1} - \frac{1}{r_2}\right)$$

**Paso 5 — Ítem c.** El "sistema" es el capacitor esfera–cáscara, con cargas $\pm Q$ en $r_1$ y $r_2$:

$$C = \frac{Q}{|V(r_1) - V(r_2)|} = \frac{1}{k_0\left(\dfrac{1}{r_1} - \dfrac{1}{r_2}\right)}$$

**Paso 6 — Ítem d.** Capacidad de la esfera respecto del infinito: $C = Q/V(r_1)$.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Una esfera de metal de radio $r_1$ con carga $Q$, rodeada por una cáscara esférica de metal (radios $r_2$ y $r_3$), con el mismo centro. La cáscara no tiene carga propia.
- **a)** La diferencia de potencial entre la esfera y la superficie exterior de la cáscara. **b)** El potencial de la esfera, tomando cero en el infinito. **c)** La capacidad del par esfera–cáscara. **d)** La capacidad de la esfera sola.

**La idea, desde cero.** En un metal en equilibrio el campo es cero, y toda su carga se va a las superficies. La carga $Q$ de la esfera atrae carga negativa a la cara interior de la cáscara: aparece $-Q$ en $r_2$. Como la cáscara es neutra, en su cara exterior queda $+Q$. El campo se calcula con **Gauss**: el flujo del campo a través de una esfera imaginaria de radio $r$ es la carga encerrada sobre $\varepsilon_0$, lo que da $E = kQ/r^2$ donde hay carga neta encerrada y $E = 0$ dentro del metal. El **potencial** es la integral del campo: $V(a) - V(b) = \int_a^b E\ dr$ yendo hacia afuera. Y la **capacidad** es carga dividida por la diferencia de potencial entre los dos conductores, $C = Q/\Delta V$.

**Resolución explicada.**

**Deducción del campo con Gauss** (atajo: $E = kQ/r^2$). Gauss dice que el flujo del campo por una superficie cerrada es la carga encerrada sobre $\varepsilon_0$: $\oint\vec E\cdot d\vec A = Q_{enc}/\varepsilon_0$. Por la simetría esférica, $\vec E$ es radial y tiene el mismo módulo en toda una esfera imaginaria de radio $r$, así que el flujo es $E\cdot4\pi r^2$:

$$E\ 4\pi r^2 = \frac{Q_{enc}}{\varepsilon_0} \quad\Rightarrow\quad E = \frac{Q_{enc}}{4\pi\varepsilon_0r^2} = \frac{k_0Q_{enc}}{r^2}$$

**Deducción del potencial** (atajo: $V = kQ/r$ afuera de una esfera). La diferencia de potencial es menos la integral del campo: $V(b) - V(a) = -\int_a^b E\ dr$. Con $E = k_0Q/r^2$ y la primitiva $\int dr/r^2 = -1/r$:

$$V(b) - V(a) = -k_0Q\left[-\frac1r\right]_a^b = k_0Q\left(\frac1b - \frac1a\right)$$

**Paso 1 — Dónde está la carga.** Gauss con una esfera imaginaria dentro del metal de la cáscara ($r_2 < r < r_3$): ahí $E = 0$, así que encierra carga total cero. Como adentro está $Q$, la cara interior ($r_2$) tiene $-Q$. La cáscara es neutra, así que su cara exterior ($r_3$) tiene $+Q$.

**Paso 2 — Campo en cada zona.** Entre $r_1$ y $r_2$ se encierra $Q$: $E = k_0Q/r^2$. En el metal ($r_2$ a $r_3$): $E = 0$. Afuera de $r_3$ se encierra $Q - Q + Q = Q$: $E = k_0Q/r^2$.

**Paso 3 — Ítem a).** De $r_1$ a $r_3$ solo hay campo entre $r_1$ y $r_2$ (en el metal el potencial no cambia). Con la deducción de arriba, $a = r_1$ y $b = r_2$:

$$V(r_3) - V(r_1) = k_0Q\left(\frac{1}{r_2} - \frac{1}{r_1}\right)$$

Es negativo: el potencial baja al alejarse de la carga positiva.

**Paso 4 — Ítem b).** Con $V(\infty) = 0$, afuera la integral va de $r_3$ a $\infty$: $V(r_3) = k_0Q/r_3$. Al ir hacia adentro el potencial sube lo que bajó en el ítem a):

$$V(r_1) = V(r_3) - \left[V(r_3) - V(r_1)\right] = k_0Q\left(\frac{1}{r_3} + \frac{1}{r_1} - \frac{1}{r_2}\right)$$

**Paso 5 — Ítem c).** El capacitor son la esfera ($+Q$) y la cara interior de la cáscara ($-Q$). Como todo el metal de la cáscara está al mismo potencial, $V(r_2) = V(r_3)$, y la tensión es la del ítem a):

$$C = \frac{Q}{V(r_1) - V(r_2)} = \frac{1}{k_0\left(\dfrac{1}{r_1} - \dfrac{1}{r_2}\right)} = \frac{4\pi\varepsilon_0\ r_1r_2}{r_2 - r_1}$$

**Paso 6 — Ítem d).** La esfera sola, respecto del infinito: $C = Q/V(r_1)$, con el potencial del ítem b).

</details>

</details>

**Respuesta:**

- a) $V(r_3) - V(r_1) = k_0Q\left(\dfrac{1}{r_2} - \dfrac{1}{r_1}\right)$
- b) $V(r_1) = k_0Q\left(\dfrac{1}{r_3} + \dfrac{1}{r_1} - \dfrac{1}{r_2}\right)$
- c) $C = \dfrac{1}{k_0\left(\frac{1}{r_1} - \frac{1}{r_2}\right)}$
- d) $C = \dfrac{1}{k_0\left(\frac{1}{r_3} + \frac{1}{r_1} - \frac{1}{r_2}\right)}$

</details>

---

### Ejercicio 5

⭐ **Sirve para el 2º Parcial** (parecido a ejercicios de parcial): practica el [tipo 1: Capacitores con llaves: energía disipada](../Segundo%20Parcial/guia-de-resolucion-4-capacitores.md#1-capacitores-con-llaves-energ%C3%ADa-disipada) de la guía de resolución.

Los capacitores *C<sub>1</sub>* = 12μF y *C<sub>2</sub>*= 6μF de la figura se cargan con la llave en la posición (1). Una vez cargados se lleva la llave a la posición (2). Suponiendo que el capacitor *C<sub>3</sub>* = 2μF está inicialmente descargado, calcule:

a) la carga final almacenada por el capacitor *C<sub>3</sub>*;

b) la energía almacenada por el sistema *C<sub>1</sub> C<sub>2</sub>* antes de conmutar la llave, y por el sistema *C<sub>1</sub> C<sub>2</sub> C<sub>3</sub>* después de hacerlo.

![Figura del ejercicio 5](img/ej-05.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Posición (1).** La llave une $C_1$ con $C_2$: quedan **en serie** con la pila de 10 V.

$$C_s = \frac{C_1C_2}{C_1 + C_2} \qquad Q_0 = C_s\ V \qquad U_0 = \tfrac12C_sV^2$$

$$C_s = \frac{72}{18} = 4\ \mu\text{F} \qquad Q_0 = 40\ \mu\text{C} \qquad U_0 = \tfrac12\cdot4\cdot100 = 200\ \mu\text{J}$$

**Paso 2 — Posición (2).** La llave pasa a unir el borne de $C_2$ con $C_3$. $C_1$ queda **desconectado** de un lado: conserva sus 40 μC. $C_2$ queda **en paralelo con $C_3$** (comparten los dos nodos) y le pasa parte de su carga. Conservación de la carga en ese par:

$$Q_2' + Q_3' = Q_0 \qquad \frac{Q_2'}{C_2} = \frac{Q_3'}{C_3} = V' \quad\Rightarrow\quad V' = \frac{Q_0}{C_2 + C_3} \qquad Q_3' = C_3V'$$

**Paso 3 — Cálculo.**

$$V' = \frac{40}{8} = 5\ \text{V} \qquad Q_3' = 2\cdot5 = 10\ \mu\text{C} \qquad Q_2' = 30\ \mu\text{C}$$

**Paso 4 — Energía final.**

$$U' = \frac{Q_0^2}{2C_1} + \tfrac12(C_2 + C_3)V'^2 = \frac{1600}{24} + \tfrac12\cdot8\cdot25 = 66{,}67 + 100 = 166{,}67\ \mu\text{J}$$

La energía disminuye: la diferencia se disipa en los cables durante la redistribución de carga.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Llave en posición (1): $C_1 = 12$ μF y $C_2 = 6$ μF quedan en serie con la pila de 10 V y se cargan.
- Llave en posición (2): $C_2$ queda conectado con $C_3 = 2$ μF, que estaba descargado.
- **a)** La carga final de $C_3$. **b)** La energía guardada antes de mover la llave y después.

**La idea, desde cero.** Un capacitor guarda carga: $Q = CV$. En serie, todos tienen la misma carga; en paralelo, la misma tensión. Cuando un capacitor cargado se desconecta de la pila y se conecta con otro descargado, la carga no puede aparecer ni desaparecer: **se conserva** y se reparte hasta que los dos quedan con la misma tensión. Es como dos tanques de agua que se conectan por abajo y quedan al mismo nivel. En ese reparto se pierde energía en forma de calor en los cables, aunque la carga total sea la misma. La energía de un capacitor es $U = \int_0^Q\frac qC\ dq = \frac{Q^2}{2C} = \tfrac12CV^2$.

**Resolución explicada.**

**Deducción de la energía** (atajo: $U = \tfrac12CV^2 = Q^2/2C$). Con carga $q$, la tensión del capacitor es $q/C$. Pasar una carga $dq$ más cuesta $dW = \frac qC\ dq$. Sumando desde 0 hasta $Q$:

$$U = \int_0^Q\frac qC\ dq = \frac{Q^2}{2C} = \tfrac12CV^2$$

**Deducción de la serie.** Misma carga, tensiones que se suman: $V = Q/C_1 + Q/C_2$, de donde $C_s = C_1C_2/(C_1 + C_2)$.

**Paso 1 — Posición (1).** $C_1$ y $C_2$ quedan uno detrás del otro con la pila: serie. Los dos tienen la misma carga, la que entrega la pila:

$$C_s = \frac{12\cdot6}{18} = 4\ \mu\text{F} \qquad Q_0 = C_sV = 4\cdot10 = 40\ \mu\text{C}$$

Energía antes, capacitor por capacitor: $U_1 = \dfrac{40^2}{2\cdot12} = 66{,}67\ \mu\text{J}$ y $U_2 = \dfrac{40^2}{2\cdot6} = 133{,}33\ \mu\text{J}$, que suman $200\ \mu\text{J} = \tfrac12C_sV^2$ ✓.

**Paso 2 — Posición (2): qué queda conectado.** A $C_1$ se le abre un extremo: no hay camino para que entre o salga carga, y se queda con sus 40 μC. $C_2$ y $C_3$ quedan unidos por sus dos extremos: paralelo, con la misma tensión final $V'$.

**Paso 3 — Ítem a): conservación de la carga.** Las placas unidas de $C_2$ y $C_3$ forman un pedazo de metal aislado. Antes tenía 40 μC (los de $C_2$; $C_3$ estaba vacío), y la carga no puede salir de ahí:

$$Q_2' + Q_3' = Q_0 \quad\Rightarrow\quad C_2V' + C_3V' = Q_0 \quad\Rightarrow\quad V' = \frac{Q_0}{C_2 + C_3} = \frac{40}{8} = 5\ \text{V}$$

$$Q_3' = C_3V' = 2\cdot5 = 10\ \mu\text{C} \qquad Q_2' = 6\cdot5 = 30\ \mu\text{C}$$

**Paso 4 — Ítem b): energía después.**

$$U' = \frac{Q_0^2}{2C_1} + \tfrac12(C_2 + C_3)V'^2 = 66{,}67 + \tfrac12\cdot8\cdot25 = 166{,}67\ \mu\text{J}$$

Se perdieron 33,33 μJ aunque la carga se conservó: mientras la carga pasaba de $C_2$ a $C_3$ circuló corriente, y los cables la convirtieron en calor. Siempre que dos capacitores a distinta tensión se conectan, se pierde energía.

</details>

</details>

**Respuesta:** a) $Q_3 = 10\ \mu\text{C}$; b) $U_0 = 200\ \mu\text{J}$ y $U' = 166{,}67\ \mu\text{J}$

</details>

---

### Ejercicio 6

⭐ **Sirve para el 2º Parcial** (parecido a ejercicios de parcial): practica el [tipo 1: Capacitores con llaves: energía disipada](../Segundo%20Parcial/guia-de-resolucion-4-capacitores.md#1-capacitores-con-llaves-energ%C3%ADa-disipada) de la guía de resolución.

Los capacitores *C<sub>1</sub>* y *C<sub>2</sub>* de la figura son de 25nF y 20nF, respectivamente. El capacitor *C<sub>3</sub>* es de placas plano paralelas y sus dimensiones son: área de placa *A*= 0,5m<sup>2</sup>, distancia interplacas *d*=0,1mm, dieléctrico de constante relativa ε<sub>R</sub>=4 llenando todo el espacio interplacas. *C<sub>2</sub>* y *C<sub>3</sub>* están descargados, y *C<sub>1</sub>* se ha cargado a 60V. Calcule:

a) el valor de la carga de cada capacitor cuando se cierra la llave K, una vez alcanzado el régimen estacionario;

b) el valor de la ddp en cada capacitor una vez alcanzado el régimen estacionario.

![Figura del ejercicio 6](img/ej-06.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Capacidad de $C_3$.**

$$C_3 = \frac{\varepsilon_R\varepsilon_0A}{d}$$

**Paso 2 — Estructura al cerrar K.** $C_2$ y $C_3$ están en serie ($C_{23}$), y esa serie queda conectada en paralelo con $C_1$, que es el único con carga inicial $Q_0 = C_1V_0$.

**Paso 3 — Conservación de la carga.** La carga de $C_1$ se reparte entre $C_1$ y la serie, y al final todos están a la misma tensión $V'$:

$$Q_1' + Q_{23}' = Q_0 \qquad V' = \frac{Q_0}{C_1 + C_{23}} \qquad Q_1' = C_1V' \qquad Q_2' = Q_3' = C_{23}V'$$

**Paso 4 — Tensiones:** $V_2' = Q_2'/C_2$ y $V_3' = Q_3'/C_3$ (con $V_2' + V_3' = V'$).

**Paso 5 — Cálculo.**

$$C_3 = \frac{4\cdot8{,}85\times10^{-12}\cdot0{,}5}{10^{-4}}\ \text{F} = 177\ \text{nF} \qquad C_{23} = \frac{20\cdot177}{197}\ \text{nF} = 17{,}97\ \text{nF}$$

$$Q_0 = 25\ \text{nF}\cdot60\ \text{V} = 1500\ \text{nC} \qquad V' = \frac{1500}{25 + 17{,}97}\ \text{V} = 34{,}9\ \text{V}$$

$$Q_1' = 25\cdot34{,}9 = 872\ \text{nC} \qquad Q_2' = Q_3' = 17{,}97\cdot34{,}9 = 628\ \text{nC}$$

$$V_2' = \frac{628}{20} = 31{,}4\ \text{V} \qquad V_3' = \frac{628}{177} = 3{,}5\ \text{V}$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- $C_1 = 25$ nF está cargado a 60 V. $C_2 = 20$ nF y $C_3$ (placas de 0,5 m², separadas 0,1 mm, con un aislante de $\varepsilon_R = 4$) están descargados.
- Se cierra la llave K y se espera a que deje de circular corriente.
- **a)** La carga final de cada capacitor. **b)** La tensión final de cada uno.

**La idea, desde cero.** La capacidad de un capacitor plano es $C = \varepsilon_R\varepsilon_0A/d$. El factor $\varepsilon_R$ aparece cuando entre las placas hay un aislante (dieléctrico), que permite guardar más carga con la misma tensión. Al cerrar K, la carga de $C_1$ se reparte, porque no tiene de dónde salir más carga ni a dónde irse: **se conserva**. Al final no circula corriente, así que los elementos conectados a los mismos dos puntos tienen la misma tensión. Acá $C_2$ y $C_3$ están uno detrás del otro (en serie, con la misma carga), y ese par queda conectado a los mismos puntos que $C_1$ (en paralelo, con la misma tensión).

**Resolución explicada.**

**Deducción de la capacidad con dieléctrico** (atajo: $C = \varepsilon_R\varepsilon_0A/d$). El aislante divide el campo por $\varepsilon_R$: $E = \sigma/(\varepsilon_R\varepsilon_0)$. La tensión es $V = \int_0^dE\ dx = Ed = \dfrac{Q\ d}{\varepsilon_R\varepsilon_0A}$, y $C = Q/V$.

**Paso 1 — $C_3$.**

$$C_3 = \frac{4\cdot8{,}85\times10^{-12}\cdot0{,}5}{10^{-4}}\ \text{F} = 1{,}77\times10^{-7}\ \text{F} = 177\ \text{nF}$$

**Paso 2 — Estructura al cerrar K.** $C_2$ y $C_3$ están uno detrás del otro: serie (misma carga), $C_{23} = \dfrac{20\cdot177}{197} = 17{,}97$ nF. Esa serie queda conectada a los mismos dos puntos que $C_1$: paralelo con $C_1$ (misma tensión $V'$).

**Paso 3 — Ítem a): conservación de la carga.** Antes de cerrar K, solo $C_1$ tenía carga: $Q_0 = C_1V_0 = 25\cdot60 = 1500$ nC. El metal formado por la placa de arriba de $C_1$ y la de $C_2$ está aislado, así que su carga total sigue siendo $Q_0$:

$$Q_1' + Q_{23}' = Q_0 \quad\Rightarrow\quad C_1V' + C_{23}V' = Q_0 \quad\Rightarrow\quad V' = \frac{1500}{25 + 17{,}97}\ \text{V} = 34{,}9\ \text{V}$$

$$Q_1' = 25\cdot34{,}9 = 872\ \text{nC} \qquad Q_2' = Q_3' = 17{,}97\cdot34{,}9 = 628\ \text{nC}$$

$C_2$ y $C_3$ tienen la misma carga porque el metal entre ellos estaba neutro y aislado: si una placa queda con $-Q$, la otra con $+Q$.

**Paso 4 — Ítem b).** Con $V = Q/C$ para cada uno:

$$V_1' = 34{,}9\ \text{V} \qquad V_2' = \frac{628}{20} = 31{,}4\ \text{V} \qquad V_3' = \frac{628}{177} = 3{,}5\ \text{V}$$

Control: $V_2' + V_3' \approx V_1'$. En la serie, el capacitor más chico ($C_2$) se queda con casi toda la tensión.

</details>

</details>

**Respuesta:** a) $Q_1' = 872$ nC; $Q_2' = Q_3' = 628$ nC; b) $\Delta V_1' = 34{,}88$ V; $\Delta V_2' = 31{,}4$ V; $\Delta V_3' = 3{,}48$ V (con más decimales, 3,54 V, de modo que $V_2' + V_3' = V_1'$)

</details>

---

### Ejercicio 7

El capacitor de la figura es de placas plano paralelas, *d*=5mm y *A*=40cm<sup>2</sup>. La mitad superior del espacio interplacas está llena con un dieléctrico de constante ε<sub>R1</sub>=2,3 y la otra mitad con un dieléctrico de constante ε<sub>R2</sub>=2,6. El arreglo se carga a potencial *V*=1000V. Calcule:

a) la cantidad de carga libre frente a cada uno de los dieléctricos;

b) el módulo del vector desplazamiento en cada sector del arreglo;

c) el valor del campo eléctrico en cada sector del arreglo.

![Figura del ejercicio 7](img/ej-07.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Disposición.** Las placas son verticales y cada dieléctrico ocupa la mitad del **área** con todo el espesor $d$: son dos capacitores **en paralelo**, ambos a la tensión $V$.

**Paso 2 — Campo (ítem c).** En los dos sectores, $E = V/d$ (la misma tensión y la misma distancia):

$$E_1 = E_2 = \frac Vd$$

**Paso 3 — Desplazamiento (ítem b):** $D_i = \varepsilon_{Ri}\varepsilon_0E$.

**Paso 4 — Carga libre (ítem a):** la densidad de carga libre en la placa es $\sigma_i = D_i$, así que $Q_{Li} = D_i\ \dfrac A2 = \dfrac{\varepsilon_{Ri}\varepsilon_0(A/2)V}{d}$.

**Paso 5 — Cálculo.**

$$E = \frac{1000}{0{,}005}\ \tfrac{\text{V}}{\text{m}} = 2\times10^5\ \tfrac{\text{V}}{\text{m}} = 200\ \tfrac{\text{kV}}{\text{m}}$$

$$D_1 = 2{,}3\cdot8{,}85\times10^{-12}\cdot2\times10^5 = 4{,}07\times10^{-6}\ \tfrac{\text{C}}{\text{m}^2} \qquad D_2 = 4{,}6\times10^{-6}\ \tfrac{\text{C}}{\text{m}^2}$$

$$Q_{L1} = 4{,}07\times10^{-6}\cdot0{,}002\ \text{C} = 8{,}142\ \text{nC} \qquad Q_{L2} = 9{,}204\ \text{nC}$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Capacitor plano de placas verticales (área 40 cm², separación 5 mm). La mitad de arriba del espacio entre placas tiene un aislante con $\varepsilon_{R1} = 2{,}3$ y la mitad de abajo, otro con $\varepsilon_{R2} = 2{,}6$. Está conectado a 1000 V.
- **a)** La carga en las placas frente a cada aislante. **b)** El vector desplazamiento $D$ en cada parte. **c)** El campo eléctrico en cada parte.

**La idea, desde cero.** Un **dieléctrico** es un aislante cuyas moléculas se orientan con el campo, como pequeños imanes eléctricos (dipolos). Eso debilita el campo adentro y permite guardar más carga con la misma tensión: la capacidad se multiplica por $\varepsilon_R$. El **vector desplazamiento** $\vec D = \varepsilon_R\varepsilon_0\vec E$ es un campo auxiliar que solo "ve" la carga libre (la de las placas): en la superficie de una placa, $D$ es igual a la carga libre por unidad de área. Acá cada aislante ocupa la mitad del área con todo el espesor, así que las dos mitades son dos capacitores uno al lado del otro, en paralelo: tienen la misma tensión y la misma distancia, y por lo tanto el mismo $E = V/d$.

**Resolución explicada.**

**Deducción de $D$ en la placa** (atajo: $D = \sigma_{libre}$). Gauss para $\vec D$: $\oint\vec D\cdot d\vec A = Q_{libre}$. Con una cajita de área $S$ que atraviesa la placa, solo hay flujo por la cara que está entre las placas (dentro del metal todo es cero): $D\ S = \sigma S$, así que $D = \sigma$.

**Paso 1 — Campo (ítem c).** La tensión es la integral del campo de placa a placa, $V = \int_0^dE\ dx$. En cada mitad el campo es uniforme, así que $V = Ed$ y $E = V/d$. Las dos mitades tienen la misma $V$ y la misma $d$, entonces el mismo campo:

$$E_1 = E_2 = \frac{1000}{0{,}005}\ \tfrac{\text{V}}{\text{m}} = 2\times10^5\ \tfrac{\text{V}}{\text{m}}$$

**Paso 2 — Desplazamiento (ítem b).** En cada aislante, $D = \varepsilon_R\varepsilon_0E$:

$$D_1 = 2{,}3\cdot8{,}85\times10^{-12}\cdot2\times10^5 = 4{,}07\times10^{-6}\ \tfrac{\text{C}}{\text{m}^2} \qquad D_2 = 2{,}6\cdot8{,}85\times10^{-12}\cdot2\times10^5 = 4{,}6\times10^{-6}\ \tfrac{\text{C}}{\text{m}^2}$$

**Paso 3 — Carga libre (ítem a).** Por la deducción de arriba, la carga por unidad de área en la placa frente a cada aislante es $D$. Cada aislante enfrenta la mitad del área, $A/2 = 20\ \text{cm}^2 = 0{,}002\ \text{m}^2$:

$$Q_{L1} = 4{,}07\times10^{-6}\cdot0{,}002\ \text{C} = 8{,}14\ \text{nC} \qquad Q_{L2} = 4{,}6\times10^{-6}\cdot0{,}002\ \text{C} = 9{,}2\ \text{nC}$$

Frente al aislante de mayor $\varepsilon_R$ se junta más carga: con el mismo campo, guarda más.

</details>

</details>

**Respuesta:** a) $Q_{L1} = 8{,}142$ nC; $Q_{L2} = 9{,}204$ nC; b) $D_1 = 4\times10^{-6}$ C/m²; $D_2 = 4{,}6\times10^{-6}$ C/m²; c) $E_1 = E_2 = 200$ kV/m

</details>

---

Continúa en la [parte 2](practica-2.md) (ejercicios 8 a 15).
