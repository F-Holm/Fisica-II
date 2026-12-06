# Tema 1 — Termodinámica: ejercicios resueltos (parte 2)

Ejercicios 23 a 34. [← Parte 1](practica.md) (ejercicios 1 a 22, con la introducción y el índice de ejercicios).

---

### Ejercicio 23

Un gas ideal a presión P<sub>A</sub>=101kPa ocupa un volumen V<sub>A</sub>=15 ℓ. Se lo calienta isocóricamente hasta duplicar su presión (estado B), luego se lo expande isotérmicamente hasta alcanzar la presión original (estado C), y finalmente se lo lleva isobáricamente al estado inicial.

a) represente el ciclo en los planos *PV*, *VT* y *PT*;

b) calcule el trabajo realizado por el gas en el ciclo ACBA;

c) diagrame un ciclo diferente en el cual el gas intercambie la misma cantidad de trabajo;

d) suponga que el gas es monoatómico. Calcule el calor intercambiado en la transformación CBA.

(*c<sub>P</sub>*=5R/2; *c<sub>V</sub>*=3R/2; *R*=8,314 J/mol K).

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Los tres estados.**

- A: $P_A = 101\ \text{kPa}$, $V_A = 15\ \ell$.
- B (isocórica, se duplica la presión): $V_B = 15\ \ell$, $P_B = 202\ \text{kPa}$, $T_B = 2T_A$.
- C (isoterma desde B hasta $P_A$): $P_CV_C = P_BV_B$, así que $V_C = 30\ \ell$ y $T_C = T_B$.

Producto $PV$ (en J, porque kPa·ℓ = J): $P_AV_A = 1515\ \text{J}$ y $P_BV_B = P_CV_C = 3030\ \text{J}$.

**Paso 2 — Trabajo del ciclo ABCA.** A→B es isocórica ($W = 0$), B→C es isoterma y C→A es isobárica:

$$W_{ABCA} = \underbrace{P_BV_B\ln\frac{V_C}{V_B}}_{W_{BC}} + \underbrace{P_A(V_A - V_C)}_{W_{CA}}$$

**Paso 3 — El ciclo pedido es el inverso.** ACBA recorre los mismos tramos al revés, así que:

$$W_{ACBA} = -W_{ABCA} = -\left[P_BV_B\ln 2 - P_A(V_C - V_A)\right]$$

**Paso 4 — Cálculo.**

$$W_{ACBA} = -\left[3030\cdot0{,}6931 - 101\cdot15\right]\ \text{J} = -\left[2100{,}2 - 1515\right]\ \text{J} = -585{,}2\ \text{J}$$

**Paso 5 — Ítem c.** El trabajo de un ciclo es el área encerrada en el plano $PV$, con signo según el sentido. Cualquier ciclo recorrido en sentido **antihorario** (inverso) que encierre 585,2 J de área sirve. Por ejemplo, un rectángulo de 101 kPa × 5,794 ℓ recorrido en sentido antihorario.

**Paso 6 — Ítem d: calor en CBA.** C→B es la isoterma recorrida al revés (compresión) y B→A es isocórica:

$$Q_{CB} = W_{CB} = -P_BV_B\ln\frac{V_C}{V_B} \qquad Q_{BA} = n\ c_V\ (T_A - T_B) = \tfrac32\ (P_AV_A - P_BV_B)$$

$$Q_{CBA} = -P_BV_B\ln2 + \tfrac32\ (P_AV_A - P_BV_B)$$

**Paso 7 — Cálculo.**

$$Q_{CBA} = -2100{,}2\ \text{J} + 1{,}5\cdot(1515 - 3030)\ \text{J} = -2100{,}2\ \text{J} - 2272{,}5\ \text{J} = -4372{,}7\ \text{J}$$

> ⚠️ La guía da $Q = -2857{,}7\ \text{J}$. Ese número es $W_{ACBA} + Q_{BA} = -585{,}2 - 2272{,}5$, que no es el calor de CBA. Planteando el primer principio en cada tramo, el resultado es $-4372{,}7\ \text{J}$.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Un gas ideal a 101 kPa y 15 litros (A) se calienta a volumen constante hasta duplicar la presión (B), se expande a temperatura constante hasta la presión original (C) y vuelve a presión constante a A.
- **a)** El ciclo en los planos $PV$, $VT$, $PT$. **b)** El trabajo del ciclo recorrido como ACBA. **c)** Otro ciclo con el mismo trabajo. **d)** Si es monoatómico, el calor en CBA.

**La idea, desde cero.** El **trabajo** del gas es $W = \int P\ dV$. A volumen constante es cero; a presión constante, $P\Delta V$; en una isoterma, $P = nRT/V$ cambia y hay que integrar. El calor sale del **primer principio**, $Q = \Delta U + W$, con $\Delta U = nc_V\Delta T$ para un gas ideal (que se puede escribir $\frac{c_V}{R}\Delta(PV)$ usando $PV = nRT$). Recorrer un ciclo al revés cambia el signo de todo.

**Resolución explicada.**

**Deducción del trabajo isotérmico** (atajo: $W = P_1V_1\ln\frac{V_2}{V_1}$). Con $T$ constante, $P = \frac{nRT}{V}$:

$$W = \int_{V_1}^{V_2}\frac{nRT}{V}\ dV = nRT\ln\frac{V_2}{V_1} = P_1V_1\ln\frac{V_2}{V_1}$$

**Paso 1 — Estados.** A: 101 kPa, 15 ℓ. B: 202 kPa, 15 ℓ. C: en la isoterma, $P_CV_C = P_BV_B$, así que $V_C = 30$ ℓ. Productos: $P_AV_A = 1515$ J y $P_BV_B = 3030$ J.

**Paso 2 — Trabajo de ABCA.** AB: 0. BC: $3030\ln2 = 2100{,}2$ J. CA: $101\cdot(15 - 30) = -1515$ J. Total: $585{,}2$ J.

**Paso 3 — Ítem b.** ACBA es el mismo ciclo al revés: $W = -585{,}2$ J (el gas recibe trabajo).

**Paso 4 — Ítem c.** Cualquier ciclo recorrido en sentido antihorario que encierre un área de 585,2 J en el plano $PV$; por ejemplo, un rectángulo de 101 kPa por 5,794 ℓ.

**Paso 5 — Calor en CBA (ítem d).** C→B es la isoterma al revés: $\Delta U = 0$ y $Q = W = -2100{,}2$ J. B→A a volumen constante: $W = 0$ y $Q = \Delta U = \frac32(P_AV_A - P_BV_B) = \frac32(-1515) = -2272{,}5$ J.

$$Q_{CBA} = -2100{,}2 - 2272{,}5 = -4372{,}7\ \text{J}$$

</details>

</details>

**Respuesta:**

- a) Gráficos de la guía:

![Planos PV, PT y VT del ejercicio 23](img/ej-23-respuesta.png)

- b) $W_{ACBA} = -585{,}2\ \text{J}$
- c) Cualquier ciclo inverso que en el plano $PV$ tenga un área igual a 585,2 J.
- d) $Q_{CBA} = -4372{,}7\ \text{J}$ (la guía da −2857,7 J; ver la nota del paso a paso).

</details>

---

### Ejercicio 24

El gráfico muestra dos evoluciones de un de un gas ideal (ABCDA y ABDA). El estado C está a mayor temperatura que el estado A, y la diferencia de energía *U<sub>CA</sub>* es de 1875 J. Calcule:

a) el calor intercambiado por el sistema en la evolución ABC;

b) el calor intercambiado en el ciclo ABDA.

![Figura del ejercicio 24](img/ej-24.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Estados.** A (5 ℓ; 200 kPa), B (5 ℓ; 150 kPa), C (15 ℓ; 150 kPa), D (15 ℓ; 200 kPa).

**Paso 2 — Ítem a.** Por el primer principio entre A y C por el camino ABC:

$$Q_{ABC} = \Delta U_{AC} + W_{AB} + W_{BC}$$

- A→B es isocórica: $W_{AB} = 0$.
- B→C es isobárica: $W_{BC} = P_B\ (V_C - V_B)$.
- $\Delta U_{AC} = U_C - U_A = 1875\ \text{J}$ (positiva, porque C está más caliente).

$$Q_{ABC} = \Delta U_{AC} + P_B\ (V_C - V_B)$$

**Paso 3 — Cálculo.**

$$Q_{ABC} = 1875\ \text{J} + 150\ \text{kPa}\cdot10\ \ell = 1875\ \text{J} + 1500\ \text{J} = 3375\ \text{J} = \frac{3375}{4{,}18}\ \text{cal} = 807{,}4\ \text{cal}$$

**Paso 4 — Ítem b.** En un ciclo, $\Delta U = 0$, así que $Q_{ciclo} = W_{ciclo}$. Se calcula el trabajo de cada tramo:

- A→B: isocórica, $W = 0$.
- B→D: recta de (5; 150) a (15; 200). El área bajo una recta es la de un trapecio: $W_{BD} = \dfrac{P_B + P_D}{2}\ (V_D - V_B)$.
- D→A: isobárica a 200 kPa, compresión: $W_{DA} = P_A\ (V_A - V_D)$.

$$Q_{ABDA} = \frac{P_B + P_D}{2}\ (V_D - V_B) - P_A\ (V_D - V_A)$$

**Paso 5 — Cálculo.**

$$Q_{ABDA} = \frac{150 + 200}{2}\cdot10\ \text{J} - 200\cdot10\ \text{J} = 1750\ \text{J} - 2000\ \text{J} = -250\ \text{J} = -59{,}8\ \text{cal}$$

Es negativo porque el ciclo ABDA se recorre en sentido antihorario.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Un gas ideal con estados A (5 ℓ; 200 kPa), B (5 ℓ; 150 kPa), C (15 ℓ; 150 kPa) y D (15 ℓ; 200 kPa). Además, $U_C - U_A = 1875$ J.
- **a)** El calor en el camino ABC. **b)** El calor en el ciclo ABDA (que va de B a D en línea recta).

**La idea, desde cero.** **Primer principio:** $Q = \Delta U + W$. El trabajo es $W = \int P\ dV$, el área bajo la curva en el plano $PV$: cero a volumen constante, $P\Delta V$ a presión constante, y el área de un trapecio si la presión cambia linealmente. En un **ciclo** el sistema vuelve al estado inicial, así que $\Delta U = 0$ y $Q = W$.

**Resolución explicada.**

**Paso 1 — Trabajo de ABC.** A→B a volumen constante: 0. B→C a 150 kPa, de 5 a 15 ℓ: $150\cdot10 = 1500$ J.

**Paso 2 — Calor de ABC (ítem a).**

$$Q_{ABC} = \Delta U_{AC} + W = 1875 + 1500 = 3375\ \text{J} = 807{,}4\ \text{cal}$$

**Paso 3 — Trabajo de ABDA.** A→B: 0. B→D, recta de (5; 150) a (15; 200): área del trapecio, $\frac{150 + 200}{2}\cdot10 = 1750$ J. D→A, compresión a 200 kPa: $200\cdot(5 - 15) = -2000$ J.

**Paso 4 — Calor del ciclo (ítem b).** $Q = W = 1750 - 2000 = -250$ J $= -59{,}8$ cal. Negativo porque el ciclo se recorre en sentido antihorario.

</details>

</details>

**Respuesta:** a) $Q_{ABC} = 3375\ \text{J} \equiv 807{,}4\ \text{cal}$; b) $Q_{ciclo} = -250\ \text{J} \equiv -59{,}8\ \text{cal}$

</details>

---

### Ejercicio 25

La figura muestran dos evoluciones, ACB (isobara AC + isocora CB) y la isotérmica AB. Justifique en cuál de las dos evoluciones, ACB o AB, se intercambia mayor cantidad de calor.

![Figura del ejercicio 25](img/ej-25.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Comparar los trabajos.** El trabajo es el área bajo la curva en el plano $PV$. El camino ACB va por arriba (la isobara AC está a la presión más alta), mientras que la isoterma AB va por debajo. Ambos caminos son expansiones, así que los dos trabajos son positivos y:

$$W_{ACB} > W_{AB}$$

**Paso 2 — Comparar las energías internas.** Los dos caminos van de A a B, y como $U$ es variable de estado:

$$\Delta U_{ACB} = \Delta U_{AB}$$

(De hecho, AB es una isoterma, así que ambos valen 0.)

**Paso 3 — Primer principio.** $Q = \Delta U + W$. Con el mismo $\Delta U$ y más trabajo en ACB:

$$Q_{ACB} = \Delta U + W_{ACB} > \Delta U + W_{AB} = Q_{AB}$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Dos caminos de A a B: ACB (primero a presión constante, después a volumen constante) y la isoterma AB.
- **Qué piden:** por cuál se intercambia más calor.

**La idea, desde cero.** **Primer principio:** $Q = \Delta U + W$. La energía interna es función de estado: si los dos caminos empiezan y terminan en los mismos estados, tienen el mismo $\Delta U$. El trabajo es el área bajo la curva en el plano $PV$, y sí depende del camino. Entonces la diferencia de calor es la diferencia de trabajo.

**Resolución explicada.**

**Paso 1 — Mismo $\Delta U$.** Los dos van de A a B. Además, como A y B están en la misma isoterma, $\Delta U = nc_V\Delta T = 0$ en ambos.

**Paso 2 — Comparar áreas.** ACB va primero por arriba, a la presión más alta, y después baja verticalmente (sin trabajo). La isoterma va por debajo. Las dos son expansiones, así que el área bajo ACB es mayor: $W_{ACB} > W_{AB}$.

**Paso 3 — Conclusión.** $Q = 0 + W$ en los dos, así que $Q_{ACB} > Q_{AB}$.

</details>

</details>

**Respuesta:** $Q_{ACB} > Q_{AB}$

</details>

---

### Ejercicio 26

Tres moles de gas ideal diatómico (*c<sub>P</sub>*=3,5R; *c<sub>V</sub>*=2,5R) realizan el ciclo ABCA de la figura. La diferencia de energía entre los estados C y A es U<sub>AC</sub>= 4562,5J. (U<sub>AC</sub> = U<sub>C</sub>−U<sub>A</sub>)

a) calcule el calor intercambiado por el gas en todo el ciclo;

b) indique cuáles son las tres aseveraciones correctas

| | | | | |
|---|---|---|---|---|
| Q<sub>BC</sub> < 0 | U<sub>ABC</sub> = U<sub>AC</sub> | W<sub>AC</sub> < 0 | \|U<sub>BC</sub>\| > \|U<sub>CB</sub>\| | Q<sub>CICLO</sub>=U<sub>AB</sub>+Q<sub>CA</sub>+Q<sub>BC</sub> |
| U<sub>CICLO</sub> = 0 | W<sub>AC</sub> = Q<sub>AC</sub> | U<sub>AB</sub> = 0 | U<sub>CICLO</sub> > 0 | Q<sub>AC</sub>=Q<sub>ABC</sub> |

![Figura del ejercicio 26](img/ej-26.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Estados.** A (55 ℓ; 150 kPa), B (55 ℓ; 120 kPa), C ($V_C$; 120 kPa). Falta $V_C$.

**Paso 2 — Obtener $V_C$ con el dato de energía.** Para un gas ideal, $\Delta U = n\ c_V\ \Delta T = \dfrac{c_V}{R}\ \Delta(PV)$:

$$U_C - U_A = 2{,}5\ (P_CV_C - P_AV_A) \quad\Rightarrow\quad V_C = \frac{\dfrac{U_C - U_A}{2{,}5} + P_AV_A}{P_C}$$

$$V_C = \frac{1825 + 150\cdot55}{120}\ \ell = \frac{10075}{120}\ \ell = 83{,}96\ \ell$$

**Paso 3 — Calor del ciclo (ítem a).** $Q_{ciclo} = W_{ciclo}$, que es el área del triángulo. El recorrido A→B (abajo) → C (derecha) → A (arriba a la izquierda) es **antihorario**, así que el trabajo es negativo:

$$Q_{ciclo} = -\frac12\ (V_C - V_A)\ (P_A - P_B)$$

$$Q_{ciclo} = -\frac12\cdot28{,}96\ \ell\cdot30\ \text{kPa} = -434{,}4\ \text{J}$$

**Paso 4 — Aseveraciones (ítem b).** Acá "U" en la tabla representa la variación de energía interna.

- $Q_{BC} < 0$: **falso**. B→C es una expansión isobárica, así que $T$ aumenta y $Q_{BC} = nc_P\Delta T > 0$.
- $U_{ABC} = U_{AC}$: **verdadero**. $U$ es variable de estado y no depende del camino.
- $W_{AC} < 0$: **falso**. De A a C el volumen aumenta (55 → 84 ℓ), así que $W_{AC} > 0$.
- $|U_{BC}| > |U_{CB}|$: **falso**. Son iguales en módulo.
- $Q_{CICLO} = U_{AB} + Q_{CA} + Q_{BC}$: **verdadero**. A→B es isocórica, así que $Q_{AB} = \Delta U_{AB}$.
- $U_{CICLO} = 0$: **verdadero**.
- $W_{AC} = Q_{AC}$: **falso**. Eso valdría solo si $\Delta U_{AC} = 0$, pero vale 4562,5 J.
- $U_{AB} = 0$: **falso**. A→B baja la presión a volumen constante, así que $T$ baja.
- $U_{CICLO} > 0$: **falso**.
- $Q_{AC} = Q_{ABC}$: **falso**. $Q$ depende del camino.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- 3 mol de gas ideal diatómico recorren un triángulo ABCA: A (55 ℓ; 150 kPa), B (55 ℓ; 120 kPa), C (? ; 120 kPa). Se sabe que $U_C - U_A = 4562{,}5$ J.
- **a)** El calor en todo el ciclo. **b)** Cuáles de las afirmaciones de la tabla son correctas.

**La idea, desde cero.** Para un gas ideal, $\Delta U = nc_V\Delta T$; con $PV = nRT$ queda $\Delta U = \frac{c_V}{R}\Delta(PV)$, útil cuando se conocen presiones y volúmenes. **Primer principio:** $Q = \Delta U + W$. En un ciclo $\Delta U = 0$ y el calor neto es igual al trabajo, que es el área encerrada en el plano $PV$ (negativa si se recorre en sentido antihorario). $U$ es función de estado; $Q$ y $W$ dependen del camino.

**Resolución explicada.**

**Paso 1 — Volumen de C.** Con $c_V = 2{,}5R$: $U_C - U_A = 2{,}5(P_CV_C - P_AV_A)$. En kPa y litros (que dan J):

$$V_C = \frac{4562{,}5/2{,}5 + 150\cdot55}{120}\ \ell = \frac{1825 + 8250}{120}\ \ell = 83{,}96\ \ell$$

**Paso 2 — Calor del ciclo (ítem a).** A→B (abajo), B→C (derecha), C→A (arriba a la izquierda): antihorario. El área del triángulo es $\frac12\cdot28{,}96\cdot30 = 434{,}4$ J:

$$Q_{ciclo} = W_{ciclo} = -434{,}4\ \text{J}$$

**Paso 3 — Afirmaciones (ítem b).** En la tabla "U" es la variación de energía interna.

- $Q_{BC} < 0$: falso; B→C es expansión a presión constante, la temperatura sube y recibe calor.
- $U_{ABC} = U_{AC}$: **verdadero**; $U$ no depende del camino.
- $W_{AC} < 0$: falso; el volumen aumenta.
- $\lvert U_{BC}\rvert > \lvert U_{CB}\rvert$: falso; son iguales con signo opuesto.
- $Q_{CICLO} = U_{AB} + Q_{CA} + Q_{BC}$: **verdadero**; A→B es a volumen constante, así que $Q_{AB} = \Delta U_{AB}$.
- $U_{CICLO} = 0$: **verdadero**.
- $W_{AC} = Q_{AC}$: falso; haría falta $\Delta U_{AC} = 0$.
- $U_{AB} = 0$: falso; la temperatura baja.
- $U_{CICLO} > 0$: falso.
- $Q_{AC} = Q_{ABC}$: falso; el calor depende del camino.

</details>

</details>

**Respuesta:**

- a) $Q_{CICLO} = -434{,}37\ \text{J}$
- b) $U_{CICLO} = 0$; $U_{ABC} = U_{AC}$; $Q_{CICLO} = U_{AB} + Q_{CA} + Q_{BC}$

</details>

---

### Ejercicio 27

El gráfico muestra la evolución ABCDA de 3 moles de un gas ideal monoatómico (*c<sub>p</sub>*= 5R/2; *c<sub>v</sub>* = 3R/2; *R*=8,314 J/mol K). Calcule:

a) el trabajo realizado por el sistema en cada transformación y en todo el ciclo;

b) la variación de energía interna en cada transformación y en todo el ciclo. Compare esos valores con los del calor intercambiado;

c) la eficiencia de la máquina;

d) indique las afirmaciones verdaderas.

| | | | |
|---|---|---|---|
| W<sub>DAB</sub> = W<sub>ABC</sub> | W<sub>CICLO</sub> > 0 | \|U<sub>CD</sub>\| > \|U<sub>BA</sub>\| | En el ciclo el gas cede calor. |
| Q<sub>CD</sub> < 0 | U<sub>DC</sub> > 0 | Q<sub>AB</sub> =Q<sub>B</sub>−Q<sub>A</sub> | Si el gas fuera diatómico U<sub>CD</sub> valdría el doble. |

![Figura del ejercicio 27](img/ej-27.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Leer el diagrama V-T.**

- AB y CD son rectas que, prolongadas, pasan por el origen ($V \propto T$): son **isobáricas**.
- BC (a 75 ℓ) y DA (a 50 ℓ) son horizontales: son **isocóricas**.

Datos: $V_A = 50\ \ell$, $T_A = 300\ \text{K}$; $V_C = 75\ \ell$, $T_C = 500\ \text{K}$.

- A→B isobárica: $T_B = T_A\ \dfrac{V_B}{V_A} = 300\cdot\dfrac{75}{50} = 450\ \text{K}$.
- C→D isobárica: $T_D = T_C\ \dfrac{V_D}{V_C} = 500\cdot\dfrac{50}{75} = 333{,}3\ \text{K}$.

**Paso 2 — Fórmulas de cada tramo.** En una isobárica, $W = P\Delta V = nR\ \Delta T$. En una isocórica, $W = 0$. Siempre $\Delta U = n c_V \Delta T = \tfrac32 nR\ \Delta T$, y $Q = \Delta U + W$ (en una isobárica, $Q = \tfrac52 nR\ \Delta T$).

**Paso 3 — Trabajos (ítem a).** $nR = 3\cdot8{,}314 = 24{,}94\ \text{J/K}$.

$$W_{AB} = nR\ (T_B - T_A) = 24{,}94\cdot150\ \text{J} = 3741\ \text{J} \qquad W_{BC} = 0$$

$$W_{CD} = nR\ (T_D - T_C) = 24{,}94\cdot(-166{,}7)\ \text{J} = -4157\ \text{J} \qquad W_{DA} = 0$$

$$W_{ciclo} = 3741 - 4157 = -416\ \text{J}$$

**Paso 4 — Energías internas y calores (ítem b).**

| Tramo | $\Delta T$ [K] | $\Delta U = \tfrac32 nR\Delta T$ [J] | $W$ [J] | $Q$ [J] |
|---|---|---|---|---|
| AB | +150 | +5612 | +3741 | +9353 |
| BC | +50 | +1871 | 0 | +1871 |
| CD | −166,7 | −6236 | −4157 | −10393 |
| DA | −33,3 | −1247 | 0 | −1247 |
| **Ciclo** | 0 | **0** | **−416** | **−416** |

En los tramos isocóricos, $Q = \Delta U$; en los isobáricos, $Q > \Delta U$ en módulo (porque además hay trabajo). En el ciclo, $\Delta U = 0$ y $Q = W$.

**Paso 5 — Eficiencia (ítem c).** En el plano $PV$, el ciclo va A→B (expansión a $P$ baja), B→C (sube la presión), C→D (compresión a $P$ alta) y D→A (baja la presión): es **antihorario**, con $W < 0$. Funciona como **máquina frigorífica**:

$$\eta = -\frac{Q_{abs}}{W_{ciclo}} = \frac{Q_{AB} + Q_{BC}}{|W_{ciclo}|}$$

$$\eta = \frac{9353 + 1871}{416} = \frac{11224}{416} \approx 27$$

**Paso 6 — Afirmaciones (ítem d).**

- $W_{DAB} = W_{ABC}$: **verdadero**. DA y BC son isocóricas, así que ambos valen $W_{AB}$.
- $W_{CICLO} > 0$: **falso**. Es −416 J.
- $|U_{CD}| > |U_{BA}|$: **verdadero**. 6236 J > 5612 J.
- "En el ciclo el gas cede calor": el calor **neto** del ciclo es $Q_{ciclo} = W_{ciclo} = -416\ \text{J} < 0$, así que en el balance el gas cede calor. La guía no la marca como verdadera, pero con este cálculo lo es.
- $Q_{CD} < 0$: **verdadero**.
- $U_{DC} > 0$: **verdadero**. $U_C - U_D > 0$ porque $T_C > T_D$.
- $Q_{AB} = Q_B - Q_A$: **falso**. El calor no es variable de estado: no existen "$Q_A$" ni "$Q_B$".
- "Si el gas fuera diatómico $U_{CD}$ valdría el doble": **falso**. $c_V$ pasaría de $\tfrac32R$ a $\tfrac52R$, es decir, se multiplicaría por $5/3$, no por 2.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- 3 mol de gas ideal monoatómico recorren un ciclo dibujado en el plano volumen-temperatura, entre 50 y 75 litros.
- **a)** El trabajo en cada tramo y en el ciclo. **b)** La variación de energía interna en cada tramo, comparada con el calor. **c)** La eficiencia de la máquina. **d)** Cuáles afirmaciones de la tabla son verdaderas.

**La idea, desde cero.** En el plano $VT$, una recta que pasa por el origen es una isobárica ($V\propto T$ por $PV = nRT$) y una horizontal es una isocórica. El trabajo es $W = \int P\ dV$: a presión constante, $P\Delta V = nR\Delta T$; a volumen constante, cero. La energía interna de un gas ideal depende solo de $T$: $\Delta U = nc_V\Delta T$. El calor sale del primer principio, $Q = \Delta U + W$. Un ciclo antihorario en $PV$ recibe trabajo: funciona como **frigorífica**, y su eficiencia es el calor que saca del foco frío por cada joule de trabajo.

**Resolución explicada.**

**Paso 1 — Tramos y temperaturas.** AB y CD son isobáricas; BC y DA, isocóricas. Con $V_A = 50$ ℓ, $T_A = 300$ K, $V_C = 75$ ℓ, $T_C = 500$ K: $T_B = 300\cdot\frac{75}{50} = 450$ K y $T_D = 500\cdot\frac{50}{75} = 333{,}3$ K.

**Paso 2 — Trabajos (ítem a).** $nR = 24{,}94$ J/K. AB: $24{,}94\cdot150 = 3741$ J. CD: $24{,}94\cdot(-166{,}7) = -4157$ J. BC y DA: 0. Ciclo: $-416$ J.

**Paso 3 — Energía interna y calor (ítem b).** $\Delta U = \frac32nR\Delta T$: AB $+5612$, BC $+1871$, CD $-6236$, DA $-1247$ J (suma cero). Con $Q = \Delta U + W$: AB $+9353$, BC $+1871$, CD $-10393$, DA $-1247$ J. En las isocóricas $Q = \Delta U$; en las isobáricas el calor es mayor porque además hay trabajo.

**Paso 4 — Eficiencia (ítem c).** En $PV$ el ciclo es antihorario ($W < 0$): frigorífica. Absorbe calor en AB y BC:

$$e = \frac{Q_{abs}}{\lvert W\rvert} = \frac{9353 + 1871}{416}\approx27$$

**Paso 5 — Afirmaciones (ítem d).**

- $W_{DAB} = W_{ABC}$: **verdadero**; DA y BC no hacen trabajo, los dos valen $W_{AB}$.
- $W_{CICLO} > 0$: falso.
- $\lvert U_{CD}\rvert > \lvert U_{BA}\rvert$: **verdadero** (6236 > 5612).
- "En el ciclo el gas cede calor": el neto es −416 J, así que en el balance cede; la guía no la marca.
- $Q_{CD} < 0$: **verdadero**.
- $U_{DC} > 0$: **verdadero** ($T_C > T_D$).
- $Q_{AB} = Q_B - Q_A$: falso; el calor no es función de estado.
- "Diatómico, el doble": falso; $c_V$ pasaría de $\frac32R$ a $\frac52R$, factor $\frac53$.

</details>

</details>

**Respuesta:**

- a) $W_{BC} = W_{DA} = 0$ (son isocóricas); $W_{AB} = 3741\ \text{J}$; $W_{CD} = -4157\ \text{J}$; $W_{CICLO} = -416\ \text{J}$. La guía, con $nR \approx 25$, da 3750, −4166,67 y −416,67 J.
- b) $T_B = 450\ \text{K}$; $T_D = 333{,}3\ \text{K}$; $\Delta U_{AB} = 5612\ \text{J}$; $\Delta U_{BC} = 1871\ \text{J}$; $\Delta U_{CD} = -6236\ \text{J}$; $\Delta U_{DA} = -1247\ \text{J}$; $\Delta U_{CICLO} = 0$.
- c) $e = Q_{ABS}/(Q_{CED} - Q_{ABS}) \approx 27$ (funciona como frigorífica).
- d) $W_{DAB} = W_{ABC}$; $U_{DC} > 0$; $|U_{CD}| > |U_{BA}|$; $Q_{CD} < 0$.

</details>

---

### Ejercicio 28

Un mol de gas ideal diatómico (*c<sub>p</sub>* = 7R/2; *c<sub>v</sub>* = 5R/2) realiza el ciclo ABCA de la figura.

a) discuta si en el ciclo el gas entrega o recibe trabajo;

b) calcule el calor intercambiado por el gas en la transformación AB;

c) calcule el calor intercambiado por el gas en todo el ciclo;

d) indique cuáles son las dos aseveraciones correctas

| | | |
|---|---|---|
| W<sub>AB</sub> > 0 | El proceso ABCA es irreversible | \|Q<sub>ABCA</sub>\| = \|Q<sub>ACBA</sub>\| |
| Q<sub>AB</sub> = 0 | W<sub>AB</sub> = Q<sub>AB</sub> | U<sub>CICLO</sub> > 0 |

![Figura del ejercicio 28](img/ej-28.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Leer el diagrama V-T.**

- A→B es vertical ($T = 450\ \text{K}$ constante): **isoterma**, de 15 ℓ a 12 ℓ (compresión).
- B→C es una recta que, prolongada, pasa por el origen ($V \propto T$): **isobárica**. $T_C = T_B\ \dfrac{V_C}{V_B} = 450\cdot\dfrac{15}{12} = 562{,}5\ \text{K}$.
- C→A es horizontal (15 ℓ): **isocórica**.

**Paso 2 — Ítem a.** En el plano $PV$: A (15 ℓ, $P$ baja) → B (12 ℓ, $P$ alta) sube a la izquierda; B → C (15 ℓ, misma $P$ alta) va a la derecha; C → A baja. Es un recorrido **horario**, así que $W_{ciclo} > 0$: el gas **entrega** trabajo.

**Paso 3 — Ítem b: calor en la isoterma.** $\Delta U_{AB} = 0$, entonces

$$Q_{AB} = W_{AB} = nRT\ln\frac{V_B}{V_A}$$

$$Q_{AB} = 1\cdot8{,}314\cdot450\cdot\ln\frac{12}{15}\ \text{J} = 3741{,}3\cdot(-0{,}2231)\ \text{J} = -834{,}85\ \text{J}$$

**Paso 4 — Ítem c: calor en todo el ciclo.**

$$Q_{ciclo} = Q_{AB} + \underbrace{n\ c_P\ (T_C - T_B)}_{Q_{BC}} + \underbrace{n\ c_V\ (T_A - T_C)}_{Q_{CA}} = Q_{AB} + nR\ (T_C - T_B)\left(\tfrac72 - \tfrac52\right)$$

(se usó $T_A = T_B$, así que $T_A - T_C = -(T_C - T_B)$).

$$Q_{ciclo} = -834{,}85\ \text{J} + 8{,}314\cdot112{,}5\ \text{J} = -834{,}85\ \text{J} + 935{,}3\ \text{J} = 100{,}47\ \text{J}$$

**Paso 5 — Aseveraciones (ítem d).**

- $W_{AB} > 0$: **falso**. A→B es una compresión.
- "El proceso ABCA es irreversible": **falso**. Se dibuja con línea llena: es reversible.
- $|Q_{ABCA}| = |Q_{ACBA}|$: **verdadero**. El ciclo inverso intercambia el mismo calor con signo opuesto.
- $Q_{AB} = 0$: **falso**. Vale −834,85 J.
- $W_{AB} = Q_{AB}$: **verdadero**. Es una isoterma, así que $\Delta U_{AB} = 0$.
- $U_{CICLO} > 0$: **falso**. Siempre es 0.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- 1 mol de gas ideal diatómico recorre un ciclo ABCA dibujado en el plano volumen-temperatura.
- **a)** Si entrega o recibe trabajo. **b)** El calor en AB. **c)** El calor en todo el ciclo. **d)** Cuáles dos afirmaciones son correctas.

**La idea, desde cero.** En el plano $VT$: vertical es temperatura constante (isoterma), recta por el origen es presión constante, horizontal es volumen constante. En una isoterma de gas ideal $\Delta U = 0$, así que $Q = W = nRT\ln\frac{V_2}{V_1}$. En las otras, $Q = nc\Delta T$ con $c_P$ o $c_V$. El signo del trabajo del ciclo se ve pasándolo al plano $PV$.

**Resolución explicada.**

**Deducción del trabajo isotérmico** (atajo: $nRT\ln\frac{V_2}{V_1}$). Con $P = \frac{nRT}{V}$ y $T$ fija: $W = \int_{V_1}^{V_2}\frac{nRT}{V}dV = nRT\ln\frac{V_2}{V_1}$.

**Paso 1 — Tramos.** A→B vertical a 450 K, de 15 a 12 ℓ (compresión isotérmica). B→C isobárica: $T_C = 450\cdot\frac{15}{12} = 562{,}5$ K. C→A isocórica a 15 ℓ.

**Paso 2 — Ítem a.** En $PV$: A→B sube hacia la izquierda, B→C va a la derecha a presión alta, C→A baja. Horario: el gas entrega trabajo.

**Paso 3 — Calor en AB (ítem b).**

$$Q_{AB} = 8{,}314\cdot450\cdot\ln\frac{12}{15}\ \text{J} = -834{,}85\ \text{J}$$

Negativo: al comprimirlo sin que se caliente, el gas cede calor.

**Paso 4 — Calor del ciclo (ítem c).** $Q_{BC} = c_P(112{,}5)$ y $Q_{CA} = c_V(-112{,}5)$ (por mol); su suma es $(c_P - c_V)\cdot112{,}5 = R\cdot112{,}5 = 935{,}3$ J:

$$Q_{ciclo} = -834{,}85 + 935{,}3 = 100{,}47\ \text{J}$$

Positivo, como el trabajo (en un ciclo $Q = W$).

**Paso 5 — Afirmaciones (ítem d).** $W_{AB} > 0$: falso (compresión). Irreversible: falso (línea llena). $\lvert Q_{ABCA}\rvert = \lvert Q_{ACBA}\rvert$: **verdadero** (el inverso cambia solo el signo). $Q_{AB} = 0$: falso. $W_{AB} = Q_{AB}$: **verdadero** (isoterma). $U_{CICLO} > 0$: falso.

</details>

</details>

**Respuesta:**

- a) Entrega trabajo porque en el plano $PV$ el ciclo es horario.
- b) $Q_{AB} = -834{,}85\ \text{J}$
- c) $Q_{CICLO} = 100{,}47\ \text{J}$
- d) $|Q_{ABCA}| = |Q_{ACBA}|$ y $W_{AB} = Q_{AB}$

</details>

---

### Ejercicio 29

El pistón de la figura tiene masa *M*=0,8 kg y su superficie es *S*=0,04m<sup>2</sup>. Cierra un recipiente que contiene 3 moles de un gas ideal monoatómico (*c<sub>P</sub>*=5R/2; *c<sub>V</sub>*=3R/2) en equilibrio con el medio externo, que se halla a presión P<sub>EXT</sub>=101.000Pa. Se entrega calor al gas (se supone que el recipiente es adiabático y el proceso ideal) y el pistón se eleva 5cm. Calcule:

a) la diferencia de temperaturas entre los estados inicial y final;

b) la cantidad de calor entregada al sistema.

![Figura del ejercicio 29](img/ej-29.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Presión del gas.** El pistón está en equilibrio: la fuerza del gas hacia arriba equilibra la presión externa y el peso del pistón.

$$P\ S = P_{EXT}\ S + M\ g \quad\Rightarrow\quad P = P_{EXT} + \frac{Mg}{S}$$

Como el pistón sube lentamente, $P$ se mantiene constante: es un proceso **isobárico**.

**Paso 2 — Diferencia de temperatura (ítem a).** Con $PV = nRT$ a $P$ constante: $P\ \Delta V = nR\ \Delta T$, y $\Delta V = S\ h$:

$$\Delta T = \frac{P\ S\ h}{nR} = \frac{(P_{EXT}S + Mg)\ h}{nR}$$

**Paso 3 — Calor (ítem b).** En una isobárica:

$$Q = n\ c_P\ \Delta T = \tfrac52\ nR\ \Delta T = \tfrac52\ P\ S\ h$$

**Paso 4 — Cálculo.** $P = 101000 + \dfrac{0{,}8\cdot9{,}8}{0{,}04} = 101196\ \text{Pa}$ y $\Delta V = 0{,}04\cdot0{,}05 = 0{,}002\ \text{m}^3$:

$$P\ \Delta V = 101196\cdot0{,}002\ \text{J} = 202{,}4\ \text{J}$$

$$\Delta T = \frac{202{,}4}{3\cdot8{,}314}\ \text{K} = 8{,}1\ \text{K} \qquad Q = 2{,}5\cdot202{,}4\ \text{J} = 506\ \text{J}$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Un pistón de 0,8 kg y 0,04 m² cierra un recipiente con 3 mol de gas ideal monoatómico; afuera hay 101000 Pa. Se le da calor al gas y el pistón sube 5 cm.
- **a)** Cuánto subió la temperatura. **b)** Cuánto calor se entregó.

**La idea, desde cero.** La **presión** es fuerza por unidad de área. El pistón está quieto (o sube muy despacio) cuando las fuerzas se equilibran: la del gas hacia arriba, $PS$, contra la del aire de afuera, $P_{ext}S$, y el peso $Mg$. Como esas fuerzas no cambian, la presión del gas es constante: proceso **isobárico**. Con $PV = nRT$ a presión fija, $P\Delta V = nR\Delta T$. El calor a presión constante es $Q = nc_P\Delta T$.

**Resolución explicada.**

**Paso 1 — Presión del gas.** Equilibrio de fuerzas sobre el pistón:

$$P = P_{ext} + \frac{Mg}{S} = 101000 + \frac{0{,}8\cdot9{,}8}{0{,}04}\ \text{Pa} = 101196\ \text{Pa}$$

**Paso 2 — Cambio de volumen.** El pistón sube 5 cm: $\Delta V = 0{,}04\cdot0{,}05 = 0{,}002$ m³. Trabajo del gas: $P\Delta V = 202{,}4$ J.

**Paso 3 — Temperatura (ítem a).** $nR\Delta T = P\Delta V$:

$$\Delta T = \frac{202{,}4}{3\cdot8{,}314}\ \text{K} = 8{,}1\ \text{K}$$

**Paso 4 — Calor (ítem b).** $Q = nc_P\Delta T = \frac52nR\Delta T = \frac52\cdot202{,}4 = 506$ J. De esos, 202,4 J se fueron en levantar el pistón y empujar el aire (trabajo) y 303,6 J en calentar el gas ($\Delta U = \frac32nR\Delta T$).

</details>

</details>

**Respuesta:** a) $\Delta T = 8{,}1\ \text{K}$; b) $Q = 506\ \text{J}$ (la guía, con $g = 10$: 506,25 J)

</details>

---

### Ejercicio 30

El recipiente de la figura es adiabático salvo en su tapa inferior, de 2cm de espesor, por la que recibe calor del medio externo. La superficie de esta tapa es igual a la del émbolo superior y vale 0,5m<sup>2</sup>. Durante 30 seg se entrega calor a los 3 moles de gas monoatómico que contiene el recipiente a 700K y el émbolo asciende 1cm a presión constante (*c<sub>P</sub>*=5R/2; *cv*=3R/2). La masa del émbolo es de 2kg y la presión atmosférica vale P<sub>ATM</sub>=101300Pa. Calcule el coeficiente de conductividad térmica de la placa inferior.

![Figura del ejercicio 30](img/ej-30.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Presión y trabajo.** Igual que en el ejercicio 29:

$$P = P_{ATM} + \frac{m\ g}{S} \qquad W = P\ S\ h$$

**Paso 2 — Calor y variación de temperatura del gas.** Proceso isobárico:

$$\Delta T_{gas} = \frac{W}{nR} \qquad Q = n\ c_P\ \Delta T_{gas} = \tfrac52\ W$$

**Paso 3 — Ley de Fourier en la placa.** El calor entra por conducción durante $t = 30\ \text{s}$:

$$\frac{Q}{t} = \lambda\ \frac{S}{e}\ \Delta T_{placa} \quad\Rightarrow\quad \lambda = \frac{Q\ e}{t\ S\ \Delta T_{placa}}$$

El enunciado no da la temperatura del medio externo. Para llegar al resultado de la guía hay que tomar como diferencia de temperatura a través de la placa la variación de temperatura del gas: $\Delta T_{placa} = \Delta T_{gas}$. Con esa hipótesis:

$$\lambda = \frac{n\ c_P\ \Delta T_{gas}\ e}{t\ S\ \Delta T_{gas}} = \frac{n\ c_P\ e}{t\ S}$$

**Paso 4 — Cálculo.** Los datos intermedios ($P = 101339\ \text{Pa}$, $W = 506{,}7\ \text{J}$, $\Delta T_{gas} = 20{,}3\ \text{K}$, $Q = 1266{,}7\ \text{J}$) se simplifican:

$$\lambda = \frac{3\cdot\tfrac52\cdot8{,}314\ \tfrac{\text{J}}{\text{K}}\cdot0{,}02\ \text{m}}{30\ \text{s}\cdot0{,}5\ \text{m}^2} = \frac{1{,}247}{15}\ \frac{\text{W}}{\text{m K}} = 0{,}083\ \frac{\text{W}}{\text{m K}}$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Un recipiente aislado salvo por su tapa inferior (0,5 m², 2 cm de espesor), con 3 mol de gas monoatómico a 700 K y un émbolo de 2 kg. Durante 30 s entra calor por la tapa y el émbolo sube 1 cm a presión constante.
- **Qué piden:** la conductividad térmica de la tapa.

**La idea, desde cero.** Con el émbolo en equilibrio, la presión del gas es la atmosférica más el peso del émbolo sobre su área, y se mantiene constante: proceso isobárico, con trabajo $W = P\Delta V$ y calor $Q = nc_P\Delta T = \frac52W$ (monoatómico). Ese calor entra por **conducción** a través de la tapa, con potencia $\frac Qt = \lambda\frac{S}{e}\Delta T_{tapa}$ (Fourier).

**Resolución explicada.**

**Paso 1 — Presión y trabajo.** $P = P_{atm} + \frac{2\cdot9{,}8}{0{,}5}\approx101339$ Pa. El volumen crece $0{,}5\cdot0{,}01 = 0{,}005$ m³: $W = 506{,}7$ J.

**Paso 2 — Calor y temperatura del gas.** $\Delta T_{gas} = \frac{W}{nR} = \frac{506{,}7}{24{,}94} = 20{,}3$ K, y $Q = \frac52W = 1266{,}7$ J.

**Paso 3 — Fourier en la tapa.** El enunciado no da la temperatura de afuera. Para reproducir el resultado de la guía se toma como diferencia a través de la tapa la variación de temperatura del gas, $\Delta T_{tapa} = 20{,}3$ K:

$$\lambda = \frac{Q\ e}{t\ S\ \Delta T_{tapa}} = \frac{1266{,}7\cdot0{,}02}{30\cdot0{,}5\cdot20{,}3}\ \frac{\text{W}}{\text{m K}} = 0{,}083\ \frac{\text{W}}{\text{m K}}$$

</details>

</details>

**Respuesta:** $\lambda = 0{,}083\ \text{W/(m K)}$

</details>

---

### Ejercicio 31

Una máquina de Carnot opera entre dos fuentes, la caliente a 100°C y la fría a 0°C. Si por ciclo absorbe 100J del foco caliente, calcule:

a) el rendimiento de la máquina;

b) la cantidad de calor que cede por ciclo al foco frío;

c) el trabajo que realiza;

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Temperaturas absolutas.** $T_1 = 373\ \text{K}$ y $T_2 = 273\ \text{K}$.

**Paso 2 — Rendimiento de Carnot (ítem a).**

$$\eta = 1 - \frac{T_2}{T_1} = 1 - \frac{273}{373} = 0{,}268$$

**Paso 3 — Calor cedido (ítem b).** En Carnot, $\dfrac{Q_C}{Q_A} = -\dfrac{T_2}{T_1}$:

$$Q_C = -Q_A\ \frac{T_2}{T_1} = -100\ \text{J}\cdot\frac{273}{373} = -73{,}2\ \text{J}$$

**Paso 4 — Trabajo (ítem c).** En el ciclo, $\Delta U = 0$, así que $W = Q_A + Q_C$:

$$W = 100\ \text{J} - 73{,}2\ \text{J} = 26{,}8\ \text{J}$$

(o también $W = \eta\ Q_A = 0{,}268\cdot100\ \text{J}$).

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Una máquina de Carnot entre 100 °C y 0 °C absorbe 100 J por ciclo del foco caliente.
- **a)** Su rendimiento. **b)** El calor que entrega al foco frío. **c)** El trabajo que hace.

**La idea, desde cero.** Una **máquina térmica** toma calor de un foco caliente, convierte una parte en trabajo y tira el resto a un foco frío. En un ciclo $\Delta U = 0$, así que $W = Q_{abs} - \lvert Q_{ced}\rvert$. El **rendimiento** es $\eta = W/Q_{abs}$. El **ciclo de Carnot** (dos isotermas y dos adiabáticas) es el mejor posible entre dos temperaturas, y para él $\frac{\lvert Q_{ced}\rvert}{Q_{abs}} = \frac{T_F}{T_C}$, con temperaturas absolutas.

**Resolución explicada.**

**Deducción de la relación de Carnot** (atajo: $\frac{\lvert Q_F\rvert}{Q_C} = \frac{T_F}{T_C}$). En las isotermas del gas ideal, $Q = nRT\ln\frac{V_f}{V_i}$: $Q_C = nRT_C\ln\frac{V_2}{V_1}$ y $\lvert Q_F\rvert = nRT_F\ln\frac{V_3}{V_4}$. En las adiabáticas $TV^{\gamma - 1}$ es constante, lo que obliga a $\frac{V_2}{V_1} = \frac{V_3}{V_4}$. Los logaritmos se cancelan en el cociente.

**Paso 1 — Kelvin.** $T_C = 373$ K, $T_F = 273$ K.

**Paso 2 — Rendimiento (ítem a).** $\eta = 1 - \frac{\lvert Q_F\rvert}{Q_C} = 1 - \frac{273}{373} = 0{,}268$.

**Paso 3 — Calor al foco frío (ítem b).** $\lvert Q_F\rvert = 100\cdot\frac{273}{373} = 73{,}2$ J.

**Paso 4 — Trabajo (ítem c).** $W = 100 - 73{,}2 = 26{,}8$ J $= \eta\cdot100$ ✓.

</details>

</details>

**Respuesta:** a) $\eta = 0{,}268$; b) $|Q_F| = 73{,}2\ \text{J}$; c) $W_{CICLO} = 26{,}8\ \text{J}$

</details>

---

### Ejercicio 32

Dos máquinas térmicas cíclicas trabajan entre las mismas fuentes, la caliente a 800K y la fría a 400K. Una es ideal y realiza un ciclo Carnot. La otra es real, y tiene el 80% de rendimiento de la anterior (la ideal). Si el trabajo que entrega por ciclo la máquina real es de 5000J calcule el calor *que cede* por ciclo la máquina real.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Rendimiento de la máquina real.**

$$\varepsilon_R = 0{,}8\ \varepsilon_{C} = 0{,}8\left(1 - \frac{T_2}{T_1}\right)$$

**Paso 2 — Calor absorbido.** De la definición, $\varepsilon_R = \dfrac{W}{Q_A}$, así que $Q_A = \dfrac{W}{\varepsilon_R}$.

**Paso 3 — Calor cedido.** Como $W = Q_A + Q_C$:

$$Q_C = W - Q_A = W\left(1 - \frac{1}{\varepsilon_R}\right)$$

**Paso 4 — Cálculo.**

$$\varepsilon_C = 1 - \frac{400}{800} = 0{,}5 \qquad \varepsilon_R = 0{,}8\cdot0{,}5 = 0{,}4$$

$$Q_C = 5000\ \text{J}\left(1 - \frac{1}{0{,}4}\right) = 5000\ \text{J}\cdot(-1{,}5) = -7500\ \text{J}$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Dos máquinas entre 800 K y 400 K: una de Carnot y otra real con el 80 % de su rendimiento. La real entrega 5000 J de trabajo por ciclo.
- **Qué piden:** el calor que cede la real por ciclo.

**La idea, desde cero.** El **rendimiento** de una máquina térmica es $\eta = \frac{W}{Q_{abs}}$: qué fracción del calor absorbido se convierte en trabajo. El resto se cede al foco frío: $\lvert Q_{ced}\rvert = Q_{abs} - W$ (conservación de la energía en el ciclo). La de Carnot tiene el máximo posible, $\eta_C = 1 - \frac{T_F}{T_C}$.

**Resolución explicada.**

**Paso 1 — Rendimientos.** $\eta_C = 1 - \frac{400}{800} = 0{,}5$, y la real $\eta_R = 0{,}8\cdot0{,}5 = 0{,}4$.

**Paso 2 — Calor absorbido por la real.** $Q_{abs} = \frac{W}{\eta_R} = \frac{5000}{0{,}4} = 12500$ J.

**Paso 3 — Calor cedido.** $\lvert Q_{ced}\rvert = 12500 - 5000 = 7500$ J.

</details>

</details>

**Respuesta:** $|Q_F| = 7500\ \text{J}$

</details>

---

### Ejercicio 33

La máquina cíclica de la figura realiza el ciclo ACBA, en el que la transformación BA es adiabática. Indique cuáles son las aseveraciones verdaderas

| | |
|---|---|
| La máquina recibe trabajo y es frigorífica | |
| La temperatura en la transformación BA es constante | |
| η<sub>MAQUINA</sub>= η<sub>CARNOT</sub> porque es reversible | |
| Si BA fuera una isoterma U<sub>CICLO</sub> sería mayor | U<sub>CB</sub> > 0 y W<sub>CB</sub> > 0 |
| Si el ciclo fuera inverso disminuiría la energía interna | U<sub>BA</sub> = 0 y Q<sub>BA</sub> < 0 |
| Si BA fuera una isoterma Q<sub>CEDIDO, CICLO</sub> sería mayor | Q<sub>AC</sub> > W<sub>AC</sub> |

![Figura del ejercicio 33](img/ej-33.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Leer el ciclo.** A→C es vertical (isocórica, baja la presión); C→B es horizontal (isobárica, expansión); B→A es la adiabática (compresión, sube hasta A). Recorrido: abajo, derecha, arriba a la izquierda, es decir **antihorario**, así que $W_{ciclo} < 0$.

**Paso 2 — Analizar cada aseveración.**

- "La máquina recibe trabajo y es frigorífica": **verdadero**. $W_{ciclo} < 0$.
- "La temperatura en BA es constante": **falso**. BA es adiabática, no isoterma: en la compresión adiabática $T$ aumenta.
- "η = η Carnot porque es reversible": **falso**. Carnot requiere dos isotermas y dos adiabáticas, operando solo entre dos focos. Este ciclo intercambia calor a temperaturas variables.
- "Si BA fuera una isoterma, U ciclo sería mayor": **falso**. En cualquier ciclo $\Delta U = 0$.
- "Si el ciclo fuera inverso disminuiría la energía interna": **falso**. También daría $\Delta U = 0$.
- "Si BA fuera una isoterma, Q cedido sería mayor": **verdadero**. Desde A, la isoterma es menos empinada que la adiabática, así que llega a la presión de C en un volumen mayor: el ciclo encierra más área. Además, la compresión isotérmica **cede** calor ($Q = W < 0$), mientras que la adiabática no cede nada. Así aumenta el calor cedido total.
- "$U_{CB} > 0$ y $W_{CB} > 0$": **verdadero**. C→B es una expansión isobárica: $W > 0$ y, como $T$ aumenta, $\Delta U > 0$.
- "$U_{BA} = 0$ y $Q_{BA} < 0$": **falso**. En la adiabática $Q_{BA} = 0$, y $\Delta U_{BA} = -W_{BA} > 0$ (compresión).
- "$Q_{AC} > W_{AC}$": **falso**. $W_{AC} = 0$ (isocórica) y $Q_{AC} = \Delta U_{AC} < 0$ (se enfría), así que $Q_{AC} < W_{AC}$.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Una máquina recorre el ciclo ACBA: A→C a volumen constante, C→B a presión constante y B→A adiabática.
- **Qué piden:** cuáles afirmaciones de la tabla son verdaderas.

**La idea, desde cero.** Una **adiabática** es una transformación sin intercambio de calor: $Q = 0$ y, por el primer principio, $\Delta U = -W$. Si se comprime, se le hace trabajo y se calienta. Es más empinada que una isoterma en el plano $PV$. En cualquier ciclo $\Delta U = 0$. Un ciclo antihorario en $PV$ recibe trabajo (frigorífica). El **ciclo de Carnot** usa solo dos isotermas y dos adiabáticas.

**Resolución explicada.**

**Paso 1 — Sentido.** A→C baja (volumen fijo), C→B va a la derecha, B→A sube hacia la izquierda por la adiabática: antihorario, $W_{ciclo} < 0$.

**Paso 2 — Afirmaciones.**

- "Recibe trabajo y es frigorífica": **verdadero**.
- "La temperatura en BA es constante": falso; es adiabática, en la compresión se calienta.
- "η = η Carnot por ser reversible": falso; no es un ciclo de Carnot (intercambia calor a temperaturas variables).
- "Si BA fuera isoterma, U ciclo sería mayor": falso; siempre es cero.
- "Si fuera inverso disminuiría U": falso; también es cero.
- "Si BA fuera isoterma, el calor cedido sería mayor": **verdadero**; la isoterma desde A es menos empinada, el ciclo encierra más área, y además la compresión isotérmica cede calor ($Q = W < 0$) mientras que la adiabática no cede nada.
- "$U_{CB} > 0$ y $W_{CB} > 0$": **verdadero**; expansión a presión constante: hace trabajo y se calienta.
- "$U_{BA} = 0$ y $Q_{BA} < 0$": falso; $Q_{BA} = 0$ y $\Delta U_{BA} = -W_{BA} > 0$.
- "$Q_{AC} > W_{AC}$": falso; $W_{AC} = 0$ y $Q_{AC} = \Delta U_{AC} < 0$ (se enfría).

</details>

</details>

**Respuesta:**

- La máquina recibe trabajo y es frigorífica.
- Si BA fuera una isoterma, $Q_{CEDIDO,\ CICLO}$ sería mayor.
- $U_{CB} > 0$ y $W_{CB} > 0$.

</details>

---

### Ejercicio 34

Un gas ideal monoatómico (*c<sub>p</sub>* = 5R/2; *c<sub>v</sub>* = 3R/2) se dilata a temperatura constante desde el estado A (*T<sub>A</sub>*=600K, *V<sub>A</sub>*= 2ℓ, *P<sub>A</sub>*= 500 kPa) hasta duplicar el volumen en el estado B. Desde el estado B se lo dilata adiabáticamente hasta el estado C, en el que el volumen es de 6 litros. Luego se comprime el gas a presión constante hasta volver al volumen inicial (estado D), y por último se lo calienta a volumen constante hasta alcanzar el estado inicial. Suponiendo que el proceso se llevó a cabo de manera reversible

a) construya el gráfico *P-V* de la transformación;

b) calcule el calor intercambiado por el gas en la etapa de dilatación;

c) suponiendo que el ciclo fuera el de una máquina térmica calorífica, calcule su rendimiento;

d) respecto del ciclo ABCDA, marque las aseveraciones correctas

| | | |
|---|---|---|
| U<sub>CD</sub> > U<sub>DA</sub> porque c<sub>P</sub>>c<sub>V</sub> | Q<sub>AB</sub> = 0 | Q<sub>CD</sub> < 0 y Q<sub>BC</sub> = 0 |
| W<sub>CICLO</sub>>0 ⇒ Q<sub>CICLO</sub><0 | W<sub>AB</sub> = Q<sub>AB</sub> | U<sub>AB</sub> > \| U<sub>BC</sub> \| |
| η<sub>CARNOT</sub>= 1-(T<sub>C</sub>/T<sub>A</sub>) | U<sub>CICLO</sub>=0⇒Q<sub>CICLO</sub>=0 | W<sub>ADCBA</sub> < 0 |

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

Este ejercicio está resuelto en el [apunte de Termodinámica](Aula%20Virtual/Teor%C3%ADa%204%20-%20Termodin%C3%A1mica.pdf) (págs. 40–50). Conviene trabajar con $nR$ en lugar de $n$, porque con kPa y litros los productos $PV$ quedan en joules.

**Paso 1 — $nR$.**

$$nR = \frac{P_AV_A}{T_A} = \frac{500\cdot2}{600}\ \frac{\text{J}}{\text{K}} = \frac53\ \frac{\text{J}}{\text{K}} \qquad \left(n = \frac{5/3}{8{,}314} = 0{,}2\ \text{mol}\right)$$

**Paso 2 — Estado B** (isoterma, $V_B = 2V_A = 4\ \ell$): $T_B = 600\ \text{K}$ y $P_B = P_A\ \dfrac{V_A}{V_B} = 250\ \text{kPa}$.

**Paso 3 — Estado C** (adiabática hasta 6 ℓ, $\gamma = 5/3$): de $P_BV_B^\gamma = P_CV_C^\gamma$,

$$P_C = P_B\left(\frac{V_B}{V_C}\right)^{\gamma} = 250\left(\frac46\right)^{5/3}\ \text{kPa} = 127{,}19\ \text{kPa} \qquad T_C = \frac{P_CV_C}{nR} = 457{,}9\ \text{K}$$

**Paso 4 — Estado D** (isobárica hasta $V_D = 2\ \ell$): $P_D = 127{,}19\ \text{kPa}$ y $T_D = \dfrac{P_DV_D}{nR} = 152{,}6\ \text{K}$.

**Paso 5 — Tramo por tramo** (con $\Delta U = \tfrac32 nR\ \Delta T$):

| Tramo | Tipo | $\Delta U$ [J] | $W$ [J] | $Q$ [J] |
|---|---|---|---|---|
| AB | isoterma | 0 | $nRT_A\ln2 = 693{,}15$ | 693,15 |
| BC | adiabática | $\tfrac32 nR(T_C - T_B) = -355{,}3$ | $+355{,}3$ | 0 |
| CD | isobárica | $\tfrac32 nR(T_D - T_C) = -763{,}1$ | $P_C(V_D - V_C) = -508{,}8$ | −1271,9 |
| DA | isocórica | $\tfrac32 nR(T_A - T_D) = 1118{,}4$ | 0 | 1118,4 |

**Paso 6 — Ítem b: calor en la dilatación.** La dilatación son los tramos AB y BC, y como $Q_{BC} = 0$:

$$Q_{dilat} = Q_{AB} = nRT_A\ln2 = \frac53\cdot600\cdot0{,}6931\ \text{J} = 693{,}15\ \text{J}$$

**Paso 7 — Ítem c: rendimiento.** El calor se absorbe en AB y DA, y se cede en CD:

$$\eta = 1 + \frac{Q_C}{Q_A} = 1 + \frac{Q_{CD}}{Q_{AB} + Q_{DA}} = 1 - \frac{1271{,}9}{693{,}15 + 1118{,}4} = 1 - \frac{1271{,}9}{1811{,}6} = 0{,}3$$

**Paso 8 — Ítem d: aseveraciones.**

- "$U_{CD} > U_{DA}$ porque $c_P > c_V$": **falso**. $\Delta U_{CD} = -763\ \text{J}$ y $\Delta U_{DA} = 1118\ \text{J}$.
- "$Q_{AB} = 0$": **falso**. Es una isoterma con $Q = W \ne 0$.
- "$Q_{CD} < 0$ y $Q_{BC} = 0$": **verdadero**. CD es una compresión isobárica (se enfría y se le hace trabajo) y BC es adiabática.
- "$W_{CICLO} > 0 \Rightarrow Q_{CICLO} < 0$": **falso**. En un ciclo $Q = W$, así que $Q_{CICLO} > 0$.
- "$W_{AB} = Q_{AB}$": **verdadero**. Isoterma, $\Delta U = 0$.
- "$U_{AB} > |U_{BC}|$": **falso**. $\Delta U_{AB} = 0 < 355\ \text{J}$.
- "$\eta_{CARNOT} = 1 - (T_C/T_A)$": **falso**. Este ciclo no es de Carnot (tiene una sola isoterma).
- "$U_{CICLO} = 0 \Rightarrow Q_{CICLO} = 0$": **falso**. $Q_{CICLO} = W_{CICLO} \ne 0$.
- "$W_{ADCBA} < 0$": **verdadero**. ABCDA es horario ($W > 0$), así que el ciclo inverso tiene $W < 0$.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Un gas monoatómico en A (600 K, 2 ℓ, 500 kPa) se expande a temperatura constante hasta 4 ℓ (B), después sin intercambio de calor hasta 6 ℓ (C), se comprime a presión constante hasta 2 ℓ (D) y vuelve a A a volumen constante.
- **a)** El gráfico $PV$. **b)** El calor en la etapa de dilatación. **c)** El rendimiento como máquina térmica. **d)** Las afirmaciones correctas.

**La idea, desde cero.** En una **isoterma** $\Delta U = 0$ y $Q = W = nRT\ln\frac{V_2}{V_1}$. En una **adiabática** $Q = 0$, y se cumple $PV^\gamma = $ constante, con $\gamma = c_P/c_V = 5/3$ para un monoatómico. A presión constante $W = P\Delta V$; a volumen constante $W = 0$. Siempre $\Delta U = nc_V\Delta T$ y $Q = \Delta U + W$. El **rendimiento** es $\eta = W_{ciclo}/Q_{abs}$, o sea $1 - \lvert Q_{ced}\rvert/Q_{abs}$.

**Resolución explicada.**

**Deducción de la adiabática** (atajo: $PV^\gamma = $ cte). Con $Q = 0$: $nc_V\ dT = -P\ dV$. Diferenciando $PV = nRT$: $P\ dV + V\ dP = nR\ dT$. Eliminando $dT$ y usando $c_P = c_V + R$ queda $\frac{dP}{P} = -\gamma\frac{dV}{V}$, que integrado da $PV^\gamma = $ constante.

**Paso 1 — $nR$.** $nR = \frac{500\cdot2}{600} = \frac53$ J/K (kPa por litro da joule).

**Paso 2 — Estados.** B: 600 K, 4 ℓ, 250 kPa. C: $P_C = 250\left(\frac46\right)^{5/3} = 127{,}19$ kPa, $T_C = \frac{127{,}19\cdot6}{5/3} = 457{,}9$ K. D: 127,19 kPa, 2 ℓ, $T_D = 152{,}6$ K.

**Paso 3 — Calor en la dilatación (ítem b).** La dilatación es AB + BC, y en BC no hay calor:

$$Q = nRT_A\ln2 = \frac53\cdot600\cdot0{,}6931\ \text{J} = 693{,}15\ \text{J}$$

**Paso 4 — Calores de los otros tramos.** CD: $\Delta U = \frac32\cdot\frac53(152{,}6 - 457{,}9) = -763{,}1$ J, $W = 127{,}19\cdot(2 - 6) = -508{,}8$ J, $Q = -1271{,}9$ J. DA: $W = 0$, $Q = \Delta U = \frac52(600 - 152{,}6) = 1118{,}4$ J.

**Paso 5 — Rendimiento (ítem c).** Absorbe en AB y DA (1811,6 J) y cede en CD (1271,9 J):

$$\eta = 1 - \frac{1271{,}9}{1811{,}6} = 0{,}3$$

**Paso 6 — Afirmaciones (ítem d).** $U_{CD} > U_{DA}$: falso (−763 contra 1118). $Q_{AB} = 0$: falso. $Q_{CD} < 0$ y $Q_{BC} = 0$: **verdadero**. $W_{CICLO} > 0\Rightarrow Q_{CICLO} < 0$: falso ($Q = W$ en un ciclo). $W_{AB} = Q_{AB}$: **verdadero**. $U_{AB} > \lvert U_{BC}\rvert$: falso (0 < 355). Carnot con $T_C/T_A$: falso (no es Carnot). $U = 0\Rightarrow Q = 0$: falso. $W_{ADCBA} < 0$: **verdadero** (el inverso de un ciclo horario).

</details>

</details>

**Respuesta:**

- a) Gráfico P-V de la guía:

![Gráfico P-V del ejercicio 34](img/ej-34-respuesta.png)

- b) $Q = 693{,}15\ \text{J}$ (la guía, redondeando $n = 0{,}2$ mol: 691,54 J)
- c) $\eta = 0{,}3$
- d) $Q_{CD} < 0$ y $Q_{BC} = 0$; $W_{AB} = Q_{AB}$; $W_{ADCBA} < 0$

Datos intermedios: $n = 0{,}2$ mol; $T_C = 458\ \text{K}$; $T_D = 152{,}6\ \text{K}$; $P_C = 127\ \text{kPa}$; $Q_{DA} = 1118{,}5\ \text{J}$; $W_{BC} = 355\ \text{J}$; $W_{CD} = -508{,}8\ \text{J}$.

</details>

---

[← Parte 1](practica.md) (ejercicios 1 a 22, con la introducción y el índice de ejercicios).
