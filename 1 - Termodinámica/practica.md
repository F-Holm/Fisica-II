# Tema 1 — Termodinámica: ejercicios resueltos

Ejercicios de la [Guía de ejercicios de Termodinámica](Aula%20Virtual/Gu%C3%ADa%20de%20ejercicios%20-%20Termodin%C3%A1mica.pdf). Los enunciados están copiados textualmente de la guía.

Cada ejercicio tiene un botón **Solución** con la respuesta. Adentro hay dos niveles de explicación, uno dentro del otro:

- **Solución paso a paso**: la resolución corta, con las fórmulas y las cuentas. Sirve para repasar o para controlar lo que hiciste.
- **Solución paso a paso desde 0** (dentro del anterior): para alguien que no sabe nada del tema. Arranca con **Qué piden, en palabras** (el enunciado traducido) y **La idea, desde cero** (la teoría necesaria, explicada sobre ese ejercicio), y después resuelve explicando cada paso y deduciendo cada fórmula desde su integral o su ley.

Los ejercicios 23 a 34 están en la [parte 2](practica-2.md): en una sola página GitHub no llega a mostrar todas las fórmulas.

Teoría: [resumen del tema](teoria.md).

| Bloque | Ejercicios |
|---|---|
| Calorimetría | [1](#ejercicio-1) · [2](#ejercicio-2) · [3](#ejercicio-3) · [4](#ejercicio-4) · [5](#ejercicio-5) · [6](#ejercicio-6) · [7](#ejercicio-7) |
| Conducción, convección y radiación | [8](#ejercicio-8) · [9](#ejercicio-9) · [10](#ejercicio-10) · [11](#ejercicio-11) · [12](#ejercicio-12) · [13](#ejercicio-13) · [14](#ejercicio-14) · [15](#ejercicio-15) · [16](#ejercicio-16) · [17](#ejercicio-17) · [18](#ejercicio-18) · [19](#ejercicio-19) |
| Gases ideales y primer principio | [20](#ejercicio-20) · [21](#ejercicio-21) · [22](#ejercicio-22) · [23](practica-2.md#ejercicio-23) · [24](practica-2.md#ejercicio-24) · [25](practica-2.md#ejercicio-25) · [26](practica-2.md#ejercicio-26) · [27](practica-2.md#ejercicio-27) · [28](practica-2.md#ejercicio-28) · [29](practica-2.md#ejercicio-29) · [30](practica-2.md#ejercicio-30) |
| Máquinas térmicas y Carnot | [31](practica-2.md#ejercicio-31) · [32](practica-2.md#ejercicio-32) · [33](practica-2.md#ejercicio-33) · [34](practica-2.md#ejercicio-34) |

---

### Ejercicio 1

Un calorímetro de zinc con equivalente en agua π=20g contiene 100g de agua a 20°C. Se agregan 50g de una sustancia desconocida X a 90°C, y la temperatura final de equilibrio es de 24°C.

a) calcule el valor del calor específico de la sustancia agregada;

b) calcule el valor de la masa del recipiente de zinc (c<sub>Zn</sub> = 0,1 cal/g °C);

c) si en lugar de zinc el calorímetro fuera de hierro (c<sub>Fe</sub> = 0,113 cal / g °C) calcule cuál tendría que ser su masa para que no cambien los resultados del experimento;

d) realice la curva de calor (T=f(Q)) de todo el sistema (c<sub>AGUA, LIQ</sub> = 1 cal/g°C).

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Datos.** $\pi = 20\ \text{g}$, $m_a = 100\ \text{g}$ (agua), $m_X = 50\ \text{g}$, $T_a = 20\ ^\circ\text{C}$ (agua y calorímetro), $T_X = 90\ ^\circ\text{C}$, $T_f = 24\ ^\circ\text{C}$.

**Paso 1 — Planteo (ítem a).** El calorímetro se comporta como $\pi$ gramos de agua, así que su calor es $Q_{cal} = \pi\ c_a\ (T_f - T_a)$. En el balance intervienen el calorímetro, el agua y la sustancia X:

$$Q_{cal} + Q_{agua} + Q_X = 0$$

$$\pi\ c_a\ (T_f - T_a) + m_a\ c_a\ (T_f - T_a) + m_X\ c_X\ (T_f - T_X) = 0$$

**Paso 2 — Despeje de $c_X$.** Se pasa el término de X al otro lado:

$$c_X = \frac{(\pi + m_a)\ c_a\ (T_f - T_a)}{m_X\ (T_X - T_f)}$$

**Paso 3 — Cálculo.**

$$c_X = \frac{(20 + 100)\ \text{g}\cdot 1\ \tfrac{\text{cal}}{\text{g}\ ^\circ\text{C}}\cdot 4\ ^\circ\text{C}}{50\ \text{g}\cdot 66\ ^\circ\text{C}} = \frac{480}{3300}\ \frac{\text{cal}}{\text{g}\ ^\circ\text{C}} = 0{,}145\ \frac{\text{cal}}{\text{g}\ ^\circ\text{C}}$$

**Paso 4 — Masa del calorímetro de zinc (ítem b).** El equivalente en agua es la masa de agua que absorbe el mismo calor que el calorímetro para el mismo $\Delta T$:

$$m_{Zn}\ c_{Zn} = \pi\ c_a \quad\Rightarrow\quad m_{Zn} = \frac{\pi\ c_a}{c_{Zn}} = \frac{20\ \text{g}\cdot 1}{0{,}1} = 200\ \text{g}$$

**Paso 5 — Calorímetro de hierro (ítem c).** Para que el experimento no cambie, el calorímetro de hierro tiene que tener **el mismo equivalente en agua** (20 g):

$$m_{Fe} = \frac{\pi\ c_a}{c_{Fe}} = \frac{20\ \text{g}\cdot 1}{0{,}113} = 177\ \text{g}$$

**Paso 6 — Curva de calor (ítem d).** Se calcula cuánto calor intercambia cada parte:

- Calorímetro: $Q_{cal} = \pi\ c_a\ \Delta T = 20\cdot 1\cdot 4 = 80\ \text{cal}$ (pasa de 20 °C a 24 °C).
- Agua: $Q_{agua} = 100\cdot1\cdot4 = 400\ \text{cal}$ (pasa de 20 °C a 24 °C).
- Sustancia X: $Q_X = -(80 + 400) = -480\ \text{cal}$ (pasa de 90 °C a 24 °C).

En el gráfico $T = f(Q)$, el agua y el calorímetro son rectas que suben de 20 °C a 24 °C (hasta 400 cal y 80 cal, respectivamente) y la sustancia X es una recta que baja de 90 °C a 24 °C a lo largo de 480 cal. No hay tramos horizontales porque nada cambia de fase. La guía usa $c_X = 0{,}145$ redondeado, por eso marca 78,5 y 478,5 cal en lugar de 80 y 480.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Un calorímetro (recipiente aislado) con 100 g de agua a 20 °C. Se agregan 50 g de una sustancia X a 90 °C, y todo termina a 24 °C. El recipiente "equivale" a 20 g de agua.
- **a)** El calor específico de X. **b)** La masa del recipiente si es de zinc. **c)** Qué masa tendría que tener un recipiente de hierro para dar lo mismo. **d)** La curva de temperatura en función del calor.

**La idea, desde cero.** El **calor** es energía que pasa de un cuerpo caliente a uno frío. Para calentar un cuerpo sin que cambie de estado hace falta un calor proporcional a su masa y a cuánto sube la temperatura: $Q = m\ c\ \Delta T$. El **calor específico** $c$ dice cuántas calorías hacen falta para subir 1 °C un gramo de esa sustancia (para el agua, 1 cal/(g °C)). Si $Q > 0$ el cuerpo recibe calor; si $Q < 0$, lo cede.

Un **calorímetro** está aislado: no entra ni sale calor. Lo que cede uno lo reciben los otros, así que la suma de todos los calores es cero (conservación de la energía). El recipiente también se calienta; su **equivalente en agua** $\pi$ es la masa de agua que absorbería el mismo calor, o sea $m_{rec}c_{rec} = \pi\ c_a$.

**Resolución explicada.**

**Paso 1 — Balance (ítem a).** El calorímetro y el agua suben de 20 °C a 24 °C; X baja de 90 °C a 24 °C. La suma de los calores es cero:

$$\pi c_a(24 - 20) + m_ac_a(24 - 20) + m_Xc_X(24 - 90) = 0$$

Los dos primeros términos son positivos (reciben) y el tercero negativo (cede).

**Paso 2 — Despejar.** Pasando el término de X al otro lado:

$$c_X = \frac{(20 + 100)\cdot1\cdot4}{50\cdot66}\ \frac{\text{cal}}{\text{g}\ ^\circ\text{C}} = \frac{480}{3300}\ \frac{\text{cal}}{\text{g}\ ^\circ\text{C}} = 0{,}145\ \frac{\text{cal}}{\text{g}\ ^\circ\text{C}}$$

**Paso 3 — Recipiente de zinc (ítem b).** Por la definición de equivalente en agua, $m_{Zn}\cdot0{,}1 = 20\cdot1$, así que $m_{Zn} = 200$ g. Hace falta mucha masa de zinc porque su calor específico es diez veces menor que el del agua.

**Paso 4 — Recipiente de hierro (ítem c).** Para que el experimento no cambie, el recipiente tiene que absorber el mismo calor: mismo equivalente en agua. $m_{Fe}\cdot0{,}113 = 20$, $m_{Fe} = 177$ g.

**Paso 5 — Curva de calor (ítem d).** Cada cuerpo intercambia $mc\Delta T$: calorímetro $20\cdot4 = 80$ cal, agua $100\cdot4 = 400$ cal, X $-480$ cal. En $T$ en función de $Q$, cada uno es una recta (la temperatura cambia proporcional al calor). No hay tramos horizontales porque nada cambia de estado.

</details>

</details>

**Respuesta:**

- a) $c_X = 0{,}145\ \text{cal/(g °C)}$
- b) $m_{Zn} = 200\ \text{g}$
- c) $m_{Fe} = 177\ \text{g}$
- d) Curva de calor de la guía:

![Curva de calor del ejercicio 1](img/ej-01-respuesta.png)

</details>

---

### Ejercicio 2

El gráfico muestra la cantidad de calor que cede una sustancia al enfriarse. Se coloca esta sustancia a 500K en un recipiente que contiene agua a 25°C. El equilibrio térmico se alcanza a los 35°C y la sustancia no cambia de estado. Calcule la masa de agua contenida en el recipiente.

![Figura del ejercicio 2](img/ej-02.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Qué dice el gráfico.** Al enfriarse de 450 K a 300 K ($\Delta T = -150\ \text{K}$), la sustancia cede 1650 cal. Como $Q = m\ c\ \Delta T$, el gráfico nos da el producto $m_X c_X$ (la "capacidad calorífica" de la sustancia):

$$m_X\ c_X = \frac{Q}{\Delta T} = \frac{-1650\ \text{cal}}{-150\ \text{K}}$$

No hace falta conocer $m_X$ y $c_X$ por separado.

**Paso 2 — Pasar todo a °C.** $T_X = 500\ \text{K} = 227\ ^\circ\text{C}$. Una diferencia de 1 K es igual a una de 1 °C.

**Paso 3 — Balance.** El recipiente se considera ideal:

$$m_X\ c_X\ (T_f - T_X) + M_a\ c_a\ (T_f - T_a) = 0$$

**Paso 4 — Despeje.**

$$M_a = \frac{m_X\ c_X\ (T_X - T_f)}{c_a\ (T_f - T_a)}$$

**Paso 5 — Cálculo.**

$$m_X c_X = 11\ \text{cal/°C} \qquad M_a = \frac{11\ \tfrac{\text{cal}}{^\circ\text{C}}\cdot(227 - 35)\ ^\circ\text{C}}{1\ \tfrac{\text{cal}}{\text{g}\ ^\circ\text{C}}\cdot(35 - 25)\ ^\circ\text{C}} = \frac{2112}{10}\ \text{g} = 211{,}2\ \text{g}$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Un gráfico muestra cuánto calor cede una sustancia al enfriarse. Esa sustancia, a 500 K, se pone en agua a 25 °C, y todo termina a 35 °C.
- **Qué piden:** la masa de agua.

**La idea, desde cero.** Para cambiar la temperatura de un cuerpo sin que cambie de estado hace falta $Q = m\ c\ \Delta T$. El producto $mc$ es la **capacidad calorífica**: el calor por cada grado. Un gráfico de calor contra temperatura de una sustancia es una recta, y su pendiente es justamente $mc$. En un recipiente aislado, la suma de los calores intercambiados es cero: lo que cede la sustancia caliente lo recibe el agua.

**Resolución explicada.**

**Paso 1 — Leer el gráfico.** Entre 450 K y 300 K la sustancia cede 1650 cal. Como $Q = mc\Delta T$:

$$m_Xc_X = \frac{1650\ \text{cal}}{150\ \text{K}} = 11\ \frac{\text{cal}}{^\circ\text{C}}$$

No hace falta conocer la masa y el calor específico por separado, solo su producto.

**Paso 2 — Unidades.** $500\ \text{K} = 227\ ^\circ\text{C}$. Una diferencia de 1 K es igual a una de 1 °C, así que $mc$ vale lo mismo por kelvin o por grado.

**Paso 3 — Balance.** La sustancia baja de 227 °C a 35 °C y el agua sube de 25 °C a 35 °C:

$$11\cdot(35 - 227) + M_a\cdot1\cdot(35 - 25) = 0$$

**Paso 4 — Despejar.**

$$M_a = \frac{11\cdot192}{10}\ \text{g} = 211{,}2\ \text{g}$$

</details>

</details>

**Respuesta:** $M_{agua} = 211{,}2\ \text{g}$

</details>

---

### Ejercicio 3

El gráfico muestra la curva de calor de una dada masa *M* de sustancia desconocida que cambia de estado sólido a líquido. a) indique a qué temperatura funde esta sustancia; b) calcule la relación entre los calores específicos en estado sólido y en estado líquido; c) construya la curva de calor que correspondería si se hubiera utilizado una masa *2M* de sustancia a 200K.

![Figura del ejercicio 3](img/ej-03.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Temperatura de fusión (ítem a).** Durante un cambio de fase la temperatura no cambia, así que el cambio de fase es el **tramo horizontal**, que está a 400 K. Entonces $T_f = 400\ \text{K}$.

**Paso 2 — Tramos con pendiente (ítem b).** En cada tramo sin cambio de fase vale $Q = M\ c\ \Delta T$, es decir $c = \dfrac{Q}{M\ \Delta T}$:

- Sólido (de 200 K a 400 K): $Q_s = 400\ \text{kcal}$, $\Delta T_s = 200\ \text{K}$.
- Líquido (de 400 K a 500 K): $Q_l = 1000 - 600 = 400\ \text{kcal}$, $\Delta T_l = 100\ \text{K}$.

$$\frac{c_{sol}}{c_{liq}} = \frac{Q_s/(M\ \Delta T_s)}{Q_l/(M\ \Delta T_l)} = \frac{Q_s\ \Delta T_l}{Q_l\ \Delta T_s}$$

La masa $M$ se simplifica.

**Paso 3 — Cálculo.**

$$\frac{c_{sol}}{c_{liq}} = \frac{400\cdot100}{400\cdot200} = 0{,}5$$

**Paso 4 — Curva con masa 2M (ítem c).** Todos los calores son proporcionales a la masa ($Q = Mc\Delta T$ y $Q = ML$). Con masa $2M$, las temperaturas de cada tramo son las mismas pero **cada calor se duplica**:

- Calentamiento del sólido (200 K → 400 K): $2\cdot 400 = 800\ \text{kcal}$.
- Fusión: $2\cdot(600 - 400) = 400\ \text{kcal}$, así que termina en $800 + 400 = 1200\ \text{kcal}$.
- Calentamiento del líquido (400 K → 500 K): $2\cdot 400 = 800\ \text{kcal}$, así que termina en $1200 + 800 = 2000\ \text{kcal}$.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Un gráfico de temperatura en función del calor recibido por una masa $M$ de una sustancia que pasa de sólido a líquido.
- **a)** A qué temperatura funde. **b)** La relación entre sus calores específicos sólido y líquido. **c)** La curva para una masa $2M$.

**La idea, desde cero.** Mientras un cuerpo se calienta sin cambiar de estado, su temperatura sube con el calor recibido: $Q = Mc\Delta T$, una recta en el gráfico. Mientras **cambia de estado** (por ejemplo, se funde), toda la energía se usa para romper la estructura del sólido y la temperatura **no cambia**: es un tramo horizontal. El calor de ese tramo es $Q = ML$, con $L$ el **calor latente**. Todos los calores son proporcionales a la masa.

**Resolución explicada.**

**Paso 1 — Fusión (ítem a).** El tramo horizontal está a 400 K: esa es la temperatura de fusión.

**Paso 2 — Calor específico en cada tramo.** De $Q = Mc\Delta T$ sale $c = \frac{Q}{M\Delta T}$. Del gráfico:

- sólido, de 200 K a 400 K: 400 kcal para 200 K;
- líquido, de 400 K a 500 K: $1000 - 600 = 400$ kcal para 100 K.

**Paso 3 — Cociente (ítem b).** La masa es la misma y se simplifica:

$$\frac{c_{sol}}{c_{liq}} = \frac{400/200}{400/100} = 0{,}5$$

El líquido necesita el doble de calor por grado.

**Paso 4 — Masa doble (ítem c).** Con $2M$ las temperaturas (200, 400 y 500 K) no cambian, porque dependen del material. Cada calor se duplica: calentar el sólido 800 kcal, fundir $2\cdot200 = 400$ kcal (hasta 1200), calentar el líquido 800 kcal (hasta 2000).

</details>

</details>

**Respuesta:**

- a) $T_{fusión} = 400\ \text{K}$
- b) $c_{sol}/c_{liq} = 0{,}5$
- c) Curva con masa 2M:

![Curva de calor con masa 2M](img/ej-03-respuesta.png)

</details>

---

### Ejercicio 4

Un calorímetro con equivalente en agua π=30g contiene 200g de una sustancia cuyo calor específico se desea conocer. La temperatura de la sustancia se incrementa de 17,6°C a 22,5°C en tres minutos mediante un dispositivo que suministra una potencia constante de 20W. Calcule el valor del calor específico de la sustancia.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Datos.** $\pi = 30\ \text{g}$, $m = 200\ \text{g}$, $\Delta T = 22{,}5 - 17{,}6 = 4{,}9\ ^\circ\text{C}$, $P = 20\ \text{W}$, $t = 3\ \text{min} = 180\ \text{s}$.

**Paso 1 — Calor entregado.** Una potencia constante $P$ durante un tiempo $t$ entrega

$$Q = P\ t$$

**Paso 2 — Quién absorbe ese calor.** Se calientan la sustancia y el calorímetro (que equivale a $\pi$ gramos de agua), ambos con el mismo $\Delta T$:

$$P\ t = (\pi\ c_a + m\ c)\ \Delta T$$

**Paso 3 — Despeje.**

$$c = \frac{1}{m}\left(\frac{P\ t}{\Delta T} - \pi\ c_a\right)$$

**Paso 4 — Cálculo.** Se pasa el calor a calorías ($1\ \text{cal} = 4{,}18\ \text{J}$):

$$P\ t = 20\ \text{W}\cdot180\ \text{s} = 3600\ \text{J} = \frac{3600}{4{,}18}\ \text{cal} = 861{,}2\ \text{cal}$$

$$c = \frac{1}{200\ \text{g}}\left(\frac{861{,}2\ \text{cal}}{4{,}9\ ^\circ\text{C}} - 30\ \tfrac{\text{cal}}{^\circ\text{C}}\right) = \frac{175{,}8 - 30}{200}\ \frac{\text{cal}}{\text{g}\ ^\circ\text{C}} = 0{,}73\ \frac{\text{cal}}{\text{g}\ ^\circ\text{C}}$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Un calorímetro (equivalente en agua 30 g) con 200 g de una sustancia. Un calentador de 20 W la lleva de 17,6 °C a 22,5 °C en 3 minutos.
- **Qué piden:** el calor específico de la sustancia.

**La idea, desde cero.** La **potencia** es energía por unidad de tiempo: un aparato de 20 W entrega 20 J cada segundo. Con potencia constante, la energía entregada es $Q = Pt$. Esa energía calienta la sustancia y también el recipiente, que se comporta como $\pi$ gramos de agua. Para calentar sin cambio de estado hace falta $Q = mc\Delta T$. Hay que cuidar las unidades: 1 cal = 4,18 J.

**Resolución explicada.**

**Paso 1 — Energía entregada.** $Q = 20\ \text{W}\cdot180\ \text{s} = 3600$ J, que en calorías es $3600/4{,}18 = 861{,}2$ cal.

**Paso 2 — Quién la recibe.** La sustancia y el recipiente, los dos con el mismo aumento $\Delta T = 4{,}9$ °C:

$$861{,}2 = (30\cdot1 + 200\ c)\cdot4{,}9$$

**Paso 3 — Despejar.** Dividiendo por 4,9: $175{,}8 = 30 + 200c$, y

$$c = \frac{175{,}8 - 30}{200}\ \frac{\text{cal}}{\text{g}\ ^\circ\text{C}} = 0{,}73\ \frac{\text{cal}}{\text{g}\ ^\circ\text{C}}$$

</details>

</details>

**Respuesta:** $c = 0{,}73\ \text{cal/(g °C)}$

</details>

---

### Ejercicio 5

En un calorímetro ideal se mezclan 2kg de agua a 80°C y 2,5 kg de un sólido a −10°C. Cuando el agua llega a los 60°C el sólido alcanza los 30°C. Calcule: a) el valor del calor específico del sólido; b) la temperatura de equilibrio del sistema (suponiendo que el punto de fusión del sólido está por encima de esta temperatura).

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Datos.** $m_a = 2000\ \text{g}$ a $80\ ^\circ\text{C}$; $m_s = 2500\ \text{g}$ a $-10\ ^\circ\text{C}$.

**Paso 1 — Idea clave (ítem a).** Como el calorímetro es ideal, **en todo momento** el calor que cede el agua es el que absorbe el sólido. No hace falta llegar al equilibrio: se puede plantear el balance en el instante en que el agua está a 60 °C y el sólido a 30 °C.

$$m_a\ c_a\ (60 - 80) + m_s\ c_s\ (30 - (-10)) = 0$$

**Paso 2 — Despeje de $c_s$.**

$$c_s = \frac{m_a\ c_a\ (80 - 60)}{m_s\ (30 + 10)}$$

**Paso 3 — Cálculo.**

$$c_s = \frac{2000\cdot 1\cdot 20}{2500\cdot 40}\ \frac{\text{cal}}{\text{g}\ ^\circ\text{C}} = \frac{40000}{100000} = 0{,}4\ \frac{\text{cal}}{\text{g}\ ^\circ\text{C}}$$

**Paso 4 — Temperatura de equilibrio (ítem b).** Ahora se plantea el balance entre los estados iniciales y la temperatura final común $T_e$:

$$m_a\ c_a\ (T_e - 80) + m_s\ c_s\ (T_e + 10) = 0$$

$$T_e = \frac{m_a\ c_a\cdot 80 - m_s\ c_s\cdot 10}{m_a\ c_a + m_s\ c_s}$$

**Paso 5 — Cálculo.** $m_a c_a = 2000\ \text{cal/°C}$ y $m_s c_s = 1000\ \text{cal/°C}$:

$$T_e = \frac{2000\cdot80 - 1000\cdot10}{2000 + 1000}\ ^\circ\text{C} = \frac{150000}{3000}\ ^\circ\text{C} = 50\ ^\circ\text{C}$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- En un calorímetro ideal se mezclan 2 kg de agua a 80 °C y 2,5 kg de un sólido a −10 °C. En cierto momento el agua está a 60 °C y el sólido a 30 °C.
- **a)** El calor específico del sólido. **b)** La temperatura final de equilibrio.

**La idea, desde cero.** El calor intercambiado al cambiar de temperatura es $Q = mc\Delta T$. En un recipiente ideal no se pierde calor, así que **en todo momento** lo que cedió el agua es lo que recibió el sólido, aunque todavía no estén a la misma temperatura. El equilibrio es cuando los dos llegan a la misma temperatura y dejan de intercambiar calor.

**Resolución explicada.**

**Paso 1 — Balance a mitad de camino (ítem a).** El agua bajó 20 °C y el sólido subió 40 °C:

$$2000\cdot1\cdot(-20) + 2500\ c_s\cdot40 = 0 \quad\Rightarrow\quad c_s = \frac{40000}{100000} = 0{,}4\ \frac{\text{cal}}{\text{g}\ ^\circ\text{C}}$$

**Paso 2 — Capacidades caloríficas.** Agua: $2000\cdot1 = 2000$ cal/°C. Sólido: $2500\cdot0{,}4 = 1000$ cal/°C.

**Paso 3 — Equilibrio (ítem b).** Desde los estados iniciales hasta la temperatura común $T_e$:

$$2000(T_e - 80) + 1000(T_e + 10) = 0 \quad\Rightarrow\quad 3000\ T_e = 150000,\ T_e = 50\ ^\circ\text{C}$$

Es un promedio de 80 y −10 pesado por las capacidades caloríficas: queda más cerca del agua, que tiene el doble.

</details>

</details>

**Respuesta:** a) $c_s = 0{,}4\ \text{cal/(g °C)}$; b) $T_e = 50\ ^\circ\text{C}$

</details>

---

### Ejercicio 6

Un recipiente contiene 250 g agua líquida a 20°C. Se le agregan 100 g de hielo de agua a −10°C. Considerando que el recipiente es ideal establezca el estado final del sistema cuando la mezcla alcanza el equilibrio térmico. (L<sub>f agua</sub>=80cal/g; c<sub>HIELO</sub>=0,5 cal/g°C)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

En problemas con hielo **no se sabe de antemano** si se funde todo, una parte o nada. Hay que comparar los calores disponibles.

**Paso 1 — Calor máximo que puede ceder el agua sin congelarse** (de 20 °C a 0 °C):

$$Q_{agua} = m_a\ c_a\ (0 - 20) = 250\cdot1\cdot(-20) = -5000\ \text{cal}$$

Es decir, el agua puede entregar hasta 5000 cal.

**Paso 2 — Calor necesario para llevar el hielo a 0 °C:**

$$Q_1 = m_h\ c_h\ (0 - (-10)) = 100\cdot0{,}5\cdot10 = 500\ \text{cal}$$

**Paso 3 — Calor necesario para fundir todo el hielo:**

$$Q_2 = m_h\ L_f = 100\cdot80 = 8000\ \text{cal}$$

**Paso 4 — Comparación.** Para calentar el hielo y fundirlo todo harían falta $500 + 8000 = 8500\ \text{cal}$, pero el agua solo puede dar 5000 cal. Además, $5000 > 500$, así que el hielo **sí llega a 0 °C**. Conclusión: se funde **una parte** del hielo y el equilibrio queda a **0 °C**.

**Paso 5 — Masa de hielo que se funde.** Se plantea el balance con $T_f = 0\ ^\circ\text{C}$ y una masa fundida $m_f$ desconocida:

$$m_a\ c_a\ (0 - 20) + m_h\ c_h\ (0 + 10) + m_f\ L_f = 0 \quad\Rightarrow\quad m_f = \frac{m_a\ c_a\cdot20 - m_h\ c_h\cdot10}{L_f}$$

**Paso 6 — Cálculo.**

$$m_f = \frac{5000 - 500}{80}\ \text{g} = 56{,}25\ \text{g}$$

- Hielo que queda: $100 - 56{,}25 = 43{,}75\ \text{g}$.
- Agua líquida: $250 + 56{,}25 = 306{,}25\ \text{g}$.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- 250 g de agua a 20 °C y se agregan 100 g de hielo a −10 °C, en un recipiente ideal.
- **Qué piden:** cómo queda todo en el equilibrio (temperatura y cuánto hielo y agua hay).

**La idea, desde cero.** Para calentar sin cambio de estado hace falta $Q = mc\Delta T$. Para **fundir** hielo hace falta además $Q = mL_f$ ($L_f = 80$ cal/g), y mientras se funde la temperatura se queda en 0 °C. Con hielo no se sabe de antemano si se funde todo, parte o nada: hay que comparar cuánto calor puede dar el agua hasta llegar a 0 °C con cuánto necesita el hielo.

**Resolución explicada.**

**Paso 1 — Lo que puede dar el agua** sin congelarse, bajando de 20 °C a 0 °C: $250\cdot1\cdot20 = 5000$ cal.

**Paso 2 — Lo que necesita el hielo.** Subir de −10 °C a 0 °C: $100\cdot0{,}5\cdot10 = 500$ cal. Fundirse entero: $100\cdot80 = 8000$ cal.

**Paso 3 — Comparar.** 5000 alcanza para los 500 del calentamiento, pero no para los 8500 del total. Entonces el hielo llega a 0 °C, se funde una parte, y todo queda a **0 °C**.

**Paso 4 — Cuánto se funde.** Con las 5000 cal, después de gastar 500 en calentar el hielo, quedan 4500 para fundir:

$$m_f = \frac{4500}{80}\ \text{g} = 56{,}25\ \text{g}$$

**Paso 5 — Estado final.** Hielo: $100 - 56{,}25 = 43{,}75$ g. Agua: $250 + 56{,}25 = 306{,}25$ g. Todo a 0 °C.

</details>

</details>

**Respuesta:** mezcla de 306,25 g de agua líquida y 43,75 g de hielo, todo a 0 °C.

</details>

---

### Ejercicio 7

El recipiente A de la figura contiene 400g de agua líquida a 363K, el B contiene 300g de agua sólida a 270K. Los recipientes se conectan térmicamente a través de una varilla de cobre de 2 cm de largo y 5cm<sup>2</sup> de sección en el momento en que se agregan 10g de hierro a 473K al recipiente B. Asumiendo que los recipientes, salvo en el contacto con la varilla, son rígidos y adiabáticos, y que la varilla está recubierta por un aislante térmico ideal

a) calcule el estado final del recipiente B (como si estuviera aislado) luego de arrojar el hierro (asuma que el calor específico del hierro se mantiene constante, c<sub>Fe</sub> = 0,113 cal/ g ºC; c<sub>HIELO</sub>=0,5 cal/g°C; L<sub>f</sub>=80cal/g);

b) calcule la temperatura de equilibrio del sistema (puede despreciar el calor absorbido por el cobre);

c) estime una cota mínima para el tiempo que lleva alcanzar el equilibrio sabiendo que la conductividad térmica del cobre vale λ<sub>Cu</sub>=0,92 cal / ºC cm seg.

![Figura del ejercicio 7](img/ej-07.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 0 — Pasar a °C** (la guía usa 273): A: agua a $363 - 273 = 90\ ^\circ\text{C}$. B: hielo a $270 - 273 = -3\ ^\circ\text{C}$ y hierro a $473 - 273 = 200\ ^\circ\text{C}$.

**Paso 1 — Ítem a: ¿se funde algo de hielo?** El calor máximo que puede dar el hierro al enfriarse hasta 0 °C es $m_{Fe}c_{Fe}\cdot200 = 10\cdot0{,}113\cdot200 = 226\ \text{cal}$. Para llevar el hielo a 0 °C hacen falta $m_hc_h\cdot3 = 300\cdot0{,}5\cdot3 = 450\ \text{cal}$. Como $226 < 450$, el hielo **ni siquiera llega a 0 °C**: no se funde nada y el equilibrio queda **bajo cero**.

**Paso 2 — Balance en B.**

$$m_{Fe}\ c_{Fe}\ (T_B - 200) + m_h\ c_h\ (T_B + 3) = 0 \quad\Rightarrow\quad T_B = \frac{m_{Fe}c_{Fe}\cdot200 - m_hc_h\cdot3}{m_{Fe}c_{Fe} + m_hc_h}$$

**Paso 3 — Cálculo.** $m_{Fe}c_{Fe} = 1{,}13\ \text{cal/°C}$ y $m_hc_h = 150\ \text{cal/°C}$:

$$T_B = \frac{1{,}13\cdot200 - 150\cdot3}{1{,}13 + 150}\ ^\circ\text{C} = \frac{-224}{151{,}13}\ ^\circ\text{C} = -1{,}48\ ^\circ\text{C}$$

**Paso 4 — Ítem b: equilibrio del sistema completo.** Ahora el agua de A (400 g a 90 °C) entrega calor al recipiente B. El agua de A puede dar hasta $400\cdot90 = 36000\ \text{cal}$ al bajar a 0 °C, mientras que fundir todo el hielo cuesta apenas $\approx 222 + 24000\ \text{cal}$. Entonces **se funde todo el hielo** y el equilibrio queda por encima de 0 °C. Se plantea el balance desde los estados iniciales:

$$\underbrace{m_A c_a (T - 90)}_{\text{agua A}} + \underbrace{m_{Fe}c_{Fe}(T - 200)}_{\text{hierro}} + \underbrace{m_hc_h(0 + 3)}_{\text{hielo a }0\ ^\circ\text{C}} + \underbrace{m_hL_f}_{\text{fusión}} + \underbrace{m_hc_a(T - 0)}_{\text{agua de deshielo}} = 0$$

**Paso 5 — Despeje.**

$$T = \frac{m_Ac_a\cdot90 + m_{Fe}c_{Fe}\cdot200 - m_hc_h\cdot3 - m_hL_f}{m_Ac_a + m_{Fe}c_{Fe} + m_hc_a}$$

**Paso 6 — Cálculo.**

$$T = \frac{36000 + 226 - 450 - 24000}{400 + 1{,}13 + 300}\ ^\circ\text{C} = \frac{11776}{701{,}13}\ ^\circ\text{C} = 16{,}8\ ^\circ\text{C}$$

**Paso 7 — Ítem c: cota mínima del tiempo.** El calor que tiene que pasar por la varilla es, aproximadamente, el que entrega el agua de A al bajar de 90 °C a ~17 °C:

$$\delta Q = m_Ac_a\ (90 - 17) $$

Por la varilla pasa una corriente térmica $I = \lambda_{Cu}\ \dfrac{S}{L}\ \Delta T$. La mayor diferencia de temperatura posible es la inicial: $\Delta T \approx 90 - (-2) \approx 92\ ^\circ\text{C}$. Con esa $\Delta T$ máxima, la corriente es la máxima y el tiempo resulta **mínimo**. En realidad $\Delta T$ va disminuyendo, así que el tiempo real es mayor: por eso es una **cota mínima**.

$$t_{min} = \frac{\delta Q}{I_{max}} = \frac{m_Ac_a\ (90 - 17)\ L}{\lambda_{Cu}\ S\ \Delta T_{max}}$$

**Paso 8 — Cálculo.**

$$t_{min} = \frac{400\cdot1\cdot73\ \text{cal}\cdot 2\ \text{cm}}{0{,}92\ \tfrac{\text{cal}}{^\circ\text{C cm s}}\cdot 5\ \text{cm}^2\cdot 92\ ^\circ\text{C}} = \frac{29200}{211{,}6}\ \text{s} \approx 140\ \text{s}$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Recipiente A: 400 g de agua a 90 °C. Recipiente B: 300 g de hielo a −3 °C, al que se le agregan 10 g de hierro a 200 °C. A y B se conectan con una varilla de cobre (2 cm de largo, 5 cm² de sección).
- **a)** Cómo queda B solo, después de agregar el hierro. **b)** La temperatura final de todo. **c)** Una cota mínima del tiempo que tarda en llegar al equilibrio.

**La idea, desde cero.** Para calentar sin cambio de estado hace falta $Q = mc\Delta T$, y para fundir, $Q = mL_f$, a 0 °C fijos. Con hielo hay que comparar calores para saber si se funde. Por una varilla que une dos cuerpos a distinta temperatura pasa calor por **conducción**: la potencia es $\lambda\frac{S}{L}\Delta T$ (más rápido si es buen conductor, gruesa, corta y con mucha diferencia de temperatura).

**Resolución explicada.**

**Paso 1 — Ítem a: ¿alcanza el hierro para llevar el hielo a 0 °C?** El hierro, bajando de 200 °C a 0 °C, da $10\cdot0{,}113\cdot200 = 226$ cal. El hielo necesita $300\cdot0{,}5\cdot3 = 450$ cal para llegar a 0 °C. No alcanza: no se funde nada y todo queda bajo cero.

**Paso 2 — Temperatura de B.** Balance hierro + hielo, con capacidades $1{,}13$ y $150$ cal/°C:

$$1{,}13(T_B - 200) + 150(T_B + 3) = 0 \quad\Rightarrow\quad T_B = \frac{226 - 450}{151{,}13}\ ^\circ\text{C} = -1{,}48\ ^\circ\text{C}$$

**Paso 3 — Ítem b: ¿se funde todo?** El agua de A puede dar 36000 cal bajando a 0 °C. Llevar el hielo a 0 °C y fundirlo cuesta unas $450 - 226 + 24000\approx24200$ cal. Sobra: se funde todo y el final queda arriba de 0 °C.

**Paso 4 — Balance completo.** Agua de A baja a $T$; hierro baja a $T$; hielo sube a 0 °C, se funde y el agua resultante sube a $T$:

$$400(T - 90) + 1{,}13(T - 200) + 450 + 24000 + 300(T - 0) = 0$$

$$T = \frac{36000 + 226 - 450 - 24000}{701{,}13}\ ^\circ\text{C} = 16{,}8\ ^\circ\text{C}$$

**Paso 5 — Ítem c: tiempo.** Por la varilla tiene que pasar, aproximadamente, lo que cede el agua de A: $400\cdot(90 - 17) = 29200$ cal. La potencia por la varilla es máxima al principio, con la mayor diferencia de temperatura (unos 92 °C). Usando esa potencia máxima se obtiene el menor tiempo posible:

$$t_{min} = \frac{29200\cdot2}{0{,}92\cdot5\cdot92}\ \text{s}\approx140\ \text{s}$$

En realidad la diferencia va bajando y tarda más: por eso es una cota mínima.

</details>

</details>

**Respuesta:**

- a) No se funde hielo; el recipiente B queda en equilibrio a −1,48 °C.
- b) $T_{eq} \approx 16{,}8\ ^\circ\text{C}$ (la guía da 16,78 °C).
- c) $t \gtrsim 140\ \text{s}$

</details>

---

### Ejercicio 8

Calcule: a) el valor de la potencia calorífica transportada a través de las paredes sólidas de un recinto cuya superficie efectiva de transporte es de 4m<sup>2</sup> recubiertos con una capa de 3cm de espesor de poliestireno expandido (λ=0,01 W/m°C), estando una de sus caras en contacto con un foco a 5°C y la otra en contacto con un foco a 25°C;

b) la cantidad de calor que se transfiere a través de las paredes de este recinto en un día;

c) el valor de la resistencia térmica de la capa de poliestireno expandido;

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Datos.** $A = 4\ \text{m}^2$, $e = 0{,}03\ \text{m}$, $\lambda = 0{,}01\ \text{W/(m °C)}$, $\Delta T = 25 - 5 = 20\ ^\circ\text{C}$.

**Paso 1 — Resistencia térmica (ítem c).** Conviene calcularla primero:

$$R_T = \frac{e}{\lambda\ A} = \frac{0{,}03\ \text{m}}{0{,}01\ \tfrac{\text{W}}{\text{m}\ ^\circ\text{C}}\cdot4\ \text{m}^2} = 0{,}75\ \frac{^\circ\text{C}}{\text{W}}$$

**Paso 2 — Potencia calorífica (ítem a).** Con la "ley de Ohm térmica":

$$\phi_Q = \frac{\Delta T}{R_T} = \frac{20\ ^\circ\text{C}}{0{,}75\ ^\circ\text{C/W}} = 26{,}7\ \text{W}$$

**Paso 3 — Calor en un día (ítem b).** La potencia es constante, así que $Q = \phi_Q\ t$, con $t = 24\cdot3600\ \text{s} = 86400\ \text{s}$:

$$Q = 26{,}67\ \text{W}\cdot86400\ \text{s} = 2{,}3\times10^6\ \text{J} = \frac{2{,}3\times10^6}{4{,}18}\ \text{cal} \approx 552\ \text{kcal}$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Las paredes de un recinto (4 m²) están cubiertas por 3 cm de poliestireno expandido. De un lado hay 5 °C y del otro 25 °C.
- **a)** La potencia de calor que atraviesa las paredes. **b)** El calor en un día. **c)** La resistencia térmica de la capa.

**La idea, desde cero.** El calor pasa por **conducción** a través de un sólido desde la cara caliente a la fría. La **ley de Fourier** dice que la potencia (calor por segundo) es proporcional al área y a la diferencia de temperatura, e inversamente proporcional al espesor: $\phi = \lambda\frac{A}{e}\Delta T$, con $\lambda$ la conductividad del material. Se parece a la ley de Ohm: la diferencia de temperatura hace de tensión, la potencia de corriente, y $R_T = \frac{e}{\lambda A}$ es la **resistencia térmica**, con $\phi = \Delta T/R_T$.

**Resolución explicada.**

**Paso 1 — Resistencia (ítem c).**

$$R_T = \frac{e}{\lambda A} = \frac{0{,}03}{0{,}01\cdot4}\ \frac{^\circ\text{C}}{\text{W}} = 0{,}75\ \frac{^\circ\text{C}}{\text{W}}$$

Cada watt que pasa necesita 0,75 °C de diferencia.

**Paso 2 — Potencia (ítem a).** $\phi = 20/0{,}75 = 26{,}7$ W.

**Paso 3 — Calor en un día (ítem b).** Potencia constante por tiempo: un día son 86400 s.

$$Q = 26{,}67\cdot86400\ \text{J} = 2{,}3\times10^6\ \text{J}\approx552\ \text{kcal}$$

(pasando a calorías con 1 cal = 4,18 J).

</details>

</details>

**Respuesta:** a) $\phi_Q = 26{,}7\ \text{W}$; b) $Q \approx 552\ \text{kcal}$; c) $R_T = 0{,}75\ \text{K/W}$

</details>

---

### Ejercicio 9

Suponga ahora que el recinto del ejercicio anterior no es un foco calorífico sino una cámara de aire a 5°C (podemos pensar que los valores corresponden a una heladera de 450 litros de volumen). El medio externo (a 20°C) transfiere calor al interior del recinto, y la temperatura de la cámara aumenta. Estime el tiempo que se requiere para llevar el interior de 5°C a 7°C (sin considerar efectos convectivos).

(c<sub>AIRE</sub>=1012 J/kgK = 0,24 cal/g°C; δ<sub>AIRE</sub>(6°C) = 1,26 kg/m<sup>3</sup>).

*Sugerencia de la guía: observe que si δ es la densidad del aire (1,26 kg/m³ a 6°C) y 𝒱 el volumen, es Q=mcΔT = (δ𝒱) c ΔT. Luego, ϕ ~ <ΔT> /R<sub>T</sub> = {[(20-7)+(20-5)]/2} λS/L = 14 λS/L y Δt=Q/ϕ*

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Calor que necesita el aire.** La masa de aire es $m = \delta\ \mathcal V$, así que

$$Q = \delta\ \mathcal V\ c\ \Delta T_{aire} \qquad (\Delta T_{aire} = 7 - 5 = 2\ ^\circ\text{C})$$

**Paso 2 — Potencia que entra por las paredes.** La diferencia de temperatura entre afuera y adentro va cambiando: al principio es $20 - 5 = 15\ ^\circ\text{C}$ y al final $20 - 7 = 13\ ^\circ\text{C}$. Como estimación se usa el **promedio**, $\langle\Delta T\rangle = 14\ ^\circ\text{C}$. Con la resistencia del ejercicio 8 ($R_T = 0{,}75\ \text{K/W}$):

$$\phi \approx \frac{\langle\Delta T\rangle}{R_T}$$

**Paso 3 — Tiempo.**

$$\Delta t = \frac{Q}{\phi} = \frac{\delta\ \mathcal V\ c\ \Delta T_{aire}\ R_T}{\langle\Delta T\rangle}$$

**Paso 4 — Cálculo.** $\mathcal V = 450\ \ell = 0{,}45\ \text{m}^3$:

$$Q = 1{,}26\ \tfrac{\text{kg}}{\text{m}^3}\cdot0{,}45\ \text{m}^3\cdot1012\ \tfrac{\text{J}}{\text{kg K}}\cdot2\ \text{K} = 1147{,}6\ \text{J}$$

$$\phi = \frac{14\ \text{K}}{0{,}75\ \text{K/W}} = 18{,}67\ \text{W} \qquad \Delta t = \frac{1147{,}6\ \text{J}}{18{,}67\ \text{W}} \approx 61\ \text{s}$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- El recinto del ejercicio 8 es ahora una heladera de 450 litros con aire a 5 °C; afuera hay 20 °C. Entra calor por las paredes y el aire se calienta.
- **Qué piden:** cuánto tarda el aire en pasar de 5 °C a 7 °C.

**La idea, desde cero.** Para calentar el aire hace falta $Q = mc\Delta T$, con la masa $m = \delta\mathcal V$ (densidad por volumen). El calor entra por las paredes con la potencia de conducción $\phi = \Delta T/R_T$. Como el aire se va calentando, la diferencia de temperatura con el exterior baja (de 15 °C a 13 °C) y la potencia también; como es un cambio chico, se usa la diferencia promedio. El tiempo es calor dividido potencia.

**Resolución explicada.**

**Paso 1 — Calor que necesita el aire.** $\mathcal V = 0{,}45$ m³:

$$Q = 1{,}26\cdot0{,}45\cdot1012\cdot2\ \text{J} = 1147{,}6\ \text{J}$$

**Paso 2 — Potencia promedio.** Diferencia promedio $\frac{15 + 13}{2} = 14$ °C, con $R_T = 0{,}75$ °C/W del ejercicio anterior: $\phi = 14/0{,}75 = 18{,}67$ W.

**Paso 3 — Tiempo.**

$$\Delta t = \frac{Q}{\phi} = \frac{1147{,}6}{18{,}67}\ \text{s}\approx61\ \text{s}$$

El aire tiene muy poca capacidad calorífica: por eso una heladera abierta se calienta tan rápido.

</details>

</details>

**Respuesta:** $\Delta t \approx 61\ \text{s}$ (aproximadamente un minuto).

</details>

---

### Ejercicio 10

Dos varillas de igual longitud e idéntica sección, dispuestas en serie, se conectan a dos fuentes térmicas. Una, de cobre, a la fuente de mayor temperatura (T<sub>C</sub>=500K), la otra, de plata, a la fuente de temperatura menor (T<sub>F</sub>=300K) Sabiendo que λ<sub>Cu</sub> < λ<sub>Ag</sub>, justifique si T<sub>U</sub>, la temperatura de la unión Cu-Ag, es mayor, menor o igual a 400K.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Misma corriente.** Las varillas están en **serie**, así que por las dos pasa la **misma** corriente térmica:

$$I = \lambda_{Cu}\ \frac{S}{L}\ (T_C - T_U) = \lambda_{Ag}\ \frac{S}{L}\ (T_U - T_F)$$

**Paso 2 — Simplificación.** $S$ y $L$ son iguales para ambas, así que se cancelan:

$$\lambda_{Cu}\ (T_C - T_U) = \lambda_{Ag}\ (T_U - T_F)$$

**Paso 3 — Comparación.** Como $\lambda_{Cu} < \lambda_{Ag}$, para que los productos sean iguales el otro factor del cobre tiene que ser **mayor**:

$$T_C - T_U > T_U - T_F \quad\Rightarrow\quad T_U < \frac{T_C + T_F}{2} = \frac{500 + 300}{2}\ \text{K} = 400\ \text{K}$$

**Intuición:** el material que conduce peor (mayor resistencia térmica) es el que "se lleva" la mayor caída de temperatura, igual que una resistencia eléctrica mayor se lleva más caída de tensión.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Dos varillas iguales en forma, una de cobre y otra de plata, una a continuación de la otra entre una fuente a 500 K (del lado del cobre) y otra a 300 K. La plata conduce mejor.
- **Qué piden:** si la temperatura de la unión es mayor, menor o igual que 400 K.

**La idea, desde cero.** Por una varilla pasa calor por **conducción** con potencia $\lambda\frac{S}{L}\Delta T$ (ley de Fourier). En **régimen estacionario** las temperaturas ya no cambian, así que en la unión no se acumula calor: lo que llega por el cobre sale por la plata. Las dos varillas llevan la misma corriente de calor, como dos resistencias eléctricas en serie llevan la misma corriente.

**Resolución explicada.**

**Paso 1 — Misma potencia.** Con la unión a $T_U$:

$$\lambda_{Cu}\frac SL(500 - T_U) = \lambda_{Ag}\frac SL(T_U - 300)$$

$S$ y $L$ son iguales y se simplifican.

**Paso 2 — Comparar.** El cobre tiene menor $\lambda$; para que los productos sean iguales, su diferencia de temperatura tiene que ser mayor: $500 - T_U > T_U - 300$, o sea $2T_U < 800$ y $T_U < 400$ K.

**Paso 3 — Intuición.** El que conduce peor tiene más resistencia térmica y "se queda" con la mayor caída de temperatura, igual que en un divisor de tensión.

</details>

</details>

**Respuesta:** $T_U < 400\ \text{K}$

</details>

---

### Ejercicio 11

La varilla de la figura tiene sección uniforme *S*=0,5cm<sup>2</sup>. La fracción de longitud *L<sub>1</sub>* =1m es de cobre y la otra, de longitud *L<sub>2</sub>*, es de acero. Para evitar pérdidas de calor la varilla está aislada térmicamente salvo en los puntos de contacto con las fuentes. En régimen estacionario la temperatura de la unión es de 60°C. Calcule:

a) la cantidad de calor que la barra transporta por segundo;

b) la longitud *L<sub>2</sub>* de la barra de acero.

(λ<sub>Cu</sub>= 0,92 cal/seg cm °C; λ<sub>acero</sub>= 0,12 cal/seg cm °C).

![Figura del ejercicio 11](img/ej-11.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Datos.** $S = 0{,}5\ \text{cm}^2$, $L_1 = 100\ \text{cm}$, $T_U = 60\ ^\circ\text{C}$.

**Paso 1 — Corriente por el cobre (ítem a).** En el cobre se conocen las dos temperaturas de los extremos (100 °C y 60 °C):

$$\phi_Q = \lambda_{Cu}\ \frac{S}{L_1}\ (100 - T_U)$$

**Paso 2 — Cálculo.**

$$\phi_Q = 0{,}92\ \tfrac{\text{cal}}{\text{s cm °C}}\cdot\frac{0{,}5\ \text{cm}^2}{100\ \text{cm}}\cdot40\ ^\circ\text{C} = 0{,}184\ \tfrac{\text{cal}}{\text{s}} = 0{,}184\cdot4{,}18\ \text{W} = 0{,}77\ \text{W}$$

**Paso 3 — Longitud del acero (ítem b).** Por estar en serie, por el acero pasa **la misma** corriente:

$$\phi_Q = \lambda_{ac}\ \frac{S}{L_2}\ (T_U - 0) \quad\Rightarrow\quad L_2 = \frac{\lambda_{ac}\ S\ T_U}{\phi_Q}$$

**Paso 4 — Cálculo.**

$$L_2 = \frac{0{,}12\cdot0{,}5\cdot60}{0{,}184}\ \text{cm} = 19{,}6\ \text{cm}$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Una varilla aislada de 0,5 cm² de sección: 1 m de cobre y un tramo $L_2$ de acero, entre fuentes a 100 °C (lado cobre) y 0 °C. La unión está a 60 °C.
- **a)** El calor que pasa por segundo. **b)** La longitud del acero.

**La idea, desde cero.** La **ley de Fourier** da la potencia de calor por conducción en una varilla: $\phi = \lambda\frac{S}{L}\Delta T$. En régimen estacionario y con la varilla aislada, el calor que entra por un extremo sale por el otro sin perderse: los dos tramos, en serie, llevan la misma potencia. Del tramo de cobre se conoce todo, y con esa potencia se despeja el largo del acero.

**Resolución explicada.**

**Paso 1 — Potencia por el cobre (ítem a).** Sus extremos están a 100 °C y 60 °C:

$$\phi = 0{,}92\cdot\frac{0{,}5}{100}\cdot40\ \frac{\text{cal}}{\text{s}} = 0{,}184\ \frac{\text{cal}}{\text{s}} = 0{,}77\ \text{W}$$

**Paso 2 — Misma potencia por el acero.** Sus extremos están a 60 °C y 0 °C:

$$0{,}184 = 0{,}12\cdot\frac{0{,}5}{L_2}\cdot60$$

**Paso 3 — Despejar (ítem b).** $L_2 = \frac{0{,}12\cdot0{,}5\cdot60}{0{,}184}$ cm $= 19{,}6$ cm. El acero conduce casi 8 veces peor, así que con un tramo mucho más corto produce una caída mayor (60 °C contra 40 °C).

</details>

</details>

**Respuesta:** a) $\phi_Q = 0{,}184\ \text{cal/s} \equiv 0{,}77\ \text{W}$; b) $L_2 = 19{,}6\ \text{cm}$

</details>

---

### Ejercicio 12

Suponga que las fuentes del ejercicio anterior, además de conectarse a través del conjunto *L<sub>1</sub>L<sub>2</sub>*, se conectaran también a través de una tercera varilla, de igual sección que las otras dos y de longitud *L<sub>1</sub>+L<sub>2</sub>*.

a) justifique si cambia el valor de la potencia calorífica total transmitida;

b) justifique si cambia el valor de la temperatura de la unión Cu-acero.,

c) escriba la expresión de la resistencia térmica equivalente con las tres varillas.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Esquema.** La serie Cu-acero ($R_{Cu} + R_{ac}$) y la tercera varilla ($R_3$) conectan las **mismas** dos fuentes: están **en paralelo**, sometidas a la misma $\Delta T = 100\ ^\circ\text{C}$.

**Paso 2 — Ítem a.** Agregar una rama en paralelo **disminuye** la resistencia equivalente. Con la misma $\Delta T$, la potencia total $\phi = \Delta T / R_{eq}$ **aumenta**. Dicho de otra forma: a la corriente de la serie se le suma la de la nueva varilla.

**Paso 3 — Ítem b.** La serie Cu-acero sigue conectada a las mismas fuentes (100 °C y 0 °C), así que su corriente $\phi_{serie} = \Delta T/(R_{Cu} + R_{ac})$ **no cambia**. Entonces tampoco cambia la caída en el cobre, $100 - T_U = R_{Cu}\ \phi_{serie}$, y $T_U$ sigue valiendo 60 °C.

**Paso 4 — Ítem c.** Paralelo entre $(R_{Cu} + R_{ac})$ y $R_3$:

$$\frac{1}{R_{eq}} = \frac{1}{R_{Cu} + R_{ac}} + \frac{1}{R_3} \quad\Rightarrow\quad R_{eq} = \frac{(R_{Cu} + R_{ac})\ R_3}{R_{Cu} + R_{ac} + R_3}$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Las mismas fuentes del ejercicio 11 se conectan además con una tercera varilla de igual sección y largo $L_1 + L_2$.
- **a)** Si cambia la potencia total. **b)** Si cambia la temperatura de la unión cobre-acero. **c)** La resistencia térmica equivalente.

**La idea, desde cero.** La conducción se puede pensar como un circuito: la **resistencia térmica** de una varilla es $R = \frac{L}{\lambda S}$ y la potencia es $\phi = \Delta T/R$. Elementos uno detrás del otro están **en serie** (las resistencias se suman); elementos que conectan los mismos dos extremos están **en paralelo** (se suman las inversas). Agregar un camino en paralelo deja pasar más calor.

**Resolución explicada.**

**Paso 1 — Esquema.** La serie cobre-acero y la varilla nueva unen las mismas dos fuentes: están en paralelo, las dos con $\Delta T = 100$ °C.

**Paso 2 — Ítem a.** Cada rama lleva $\Delta T/R_{rama}$. La serie sigue llevando lo mismo que antes, y la nueva agrega su propia potencia: el total aumenta. Equivalentemente, $R_{eq}$ baja.

**Paso 3 — Ítem b.** La serie sigue entre 100 °C y 0 °C con la misma resistencia, así que su potencia no cambia, y la caída en el cobre ($R_{Cu}\phi_{serie}$) tampoco: la unión sigue a 60 °C.

**Paso 4 — Ítem c.** Paralelo entre $R_{Cu} + R_{ac}$ y $R_3$:

$$\frac{1}{R_{eq}} = \frac{1}{R_{Cu} + R_{ac}} + \frac{1}{R_3} \quad\Rightarrow\quad R_{eq} = \frac{(R_{Cu} + R_{ac})R_3}{R_{Cu} + R_{ac} + R_3}$$

</details>

</details>

**Respuesta:**

- a) Sí, aumenta, porque disminuye la resistencia térmica equivalente.
- b) No, porque la potencia calorífica a través de la serie no cambia.
- c) $R_{eq} = \dfrac{(R_{Cu} + R_{ac})\ R_3}{R_{Cu} + R_{ac} + R_3}$

</details>

---

### Ejercicio 13

La pared que separa una habitación del exterior tiene una puerta y una ventana. La superficie neta de la pared de ladrillo macizo (λ<sub>L</sub> = 0,81 W/m K) es de 26m<sup>2</sup> y su espesor es de 15 cm, cubiertos con 3 cm de revoque (λ<sub>R</sub> = 1,5 W/m K); la puerta es de madera y tiene 1,60m<sup>2</sup> de superficie (λ<sub>M</sub> = 0,17 W/m K) y 7cm de espesor y la ventana de 2,40m<sup>2</sup> de superficie tiene un vidrio de coeficiente λ<sub>V</sub> = 0,9 W/m K y 0,5 cm de espesor.

a) calcule el valor de cada una de las resistencias térmicas;

b) calcule el valor de la resistencia equivalente;

c) suponga que desea mantenerse la habitación a 20°C cuando en el exterior la temperatura es de 4°C. Estime la cantidad de calorías que debe suministrar por segundo el calefactor.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Fórmula de cada resistencia.** Cada elemento es una placa plana, así que $R = \dfrac{e}{\lambda\ A}$.

**Paso 2 — Cálculo (ítem a).**

$$R_L = \frac{0{,}15}{0{,}81\cdot26} = 7{,}12\times10^{-3}\ \tfrac{\text{K}}{\text{W}} \qquad R_R = \frac{0{,}03}{1{,}5\cdot26} = 7{,}69\times10^{-4}\ \tfrac{\text{K}}{\text{W}}$$

$$R_M = \frac{0{,}07}{0{,}17\cdot1{,}6} = 0{,}257\ \tfrac{\text{K}}{\text{W}} \qquad R_V = \frac{0{,}005}{0{,}9\cdot2{,}4} = 2{,}31\times10^{-3}\ \tfrac{\text{K}}{\text{W}}$$

> ⚠️ La guía da $R_R = 1{,}25\times10^{-2}\ \text{K/W}$, que corresponde a usar el área de la **puerta** (1,6 m²) en lugar de la de la pared (26 m²). El revoque cubre el ladrillo, así que su área es 26 m².

**Paso 3 — Cómo se conectan (ítem b).** El ladrillo y el revoque están uno detrás del otro, es decir **en serie**. Ese conjunto, la puerta y la ventana conectan el interior con el exterior **en paralelo** (los tres ven la misma $\Delta T$):

$$\frac{1}{R_{eq}} = \frac{1}{R_L + R_R} + \frac{1}{R_M} + \frac{1}{R_V}$$

**Paso 4 — Cálculo.**

$$\frac{1}{R_{eq}} = \frac{1}{7{,}89\times10^{-3}} + \frac{1}{0{,}257} + \frac{1}{2{,}31\times10^{-3}} = (126{,}7 + 3{,}9 + 432{,}0)\ \tfrac{\text{W}}{\text{K}} = 562{,}6\ \tfrac{\text{W}}{\text{K}}$$

$$R_{eq} = 1{,}78\times10^{-3}\ \text{K/W}$$

(Con el $R_R$ de la guía se obtiene $2\times10^{-3}\ \text{K/W}$.)

**Paso 5 — Potencia del calefactor (ítem c).** En régimen estacionario, el calefactor tiene que reponer todo el calor que se pierde por la pared:

$$\phi = \frac{\Delta T}{R_{eq}} = \frac{(20 - 4)\ \text{K}}{1{,}78\times10^{-3}\ \text{K/W}} = 9000\ \text{W} = \frac{9000}{4{,}18}\ \tfrac{\text{cal}}{\text{s}} \approx 2150\ \tfrac{\text{cal}}{\text{s}}$$

Se ve que casi todo el calor se va por la **ventana**, que tiene la menor resistencia.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Una pared con tres partes: ladrillo (26 m², 15 cm) cubierto con revoque (3 cm), una puerta de madera (1,6 m², 7 cm) y una ventana de vidrio (2,4 m², 0,5 cm).
- **a)** La resistencia térmica de cada parte. **b)** La equivalente. **c)** El calor por segundo que tiene que dar un calefactor para mantener 20 °C adentro con 4 °C afuera.

**La idea, desde cero.** Por una placa plana pasa calor con potencia $\phi = \lambda\frac{A}{e}\Delta T$ (Fourier). Con la resistencia térmica $R = \frac{e}{\lambda A}$ queda $\phi = \Delta T/R$, como la ley de Ohm. Capas una detrás de otra (ladrillo y revoque) están en **serie**: el calor atraviesa las dos y las resistencias se suman. Partes una al lado de la otra entre el interior y el exterior (pared, puerta, ventana) están en **paralelo**: cada una deja pasar su parte, y se suman las inversas.

**Resolución explicada.**

**Paso 1 — Cada resistencia (ítem a).** Con $R = e/(\lambda A)$, en K/W:

- ladrillo: $\frac{0{,}15}{0{,}81\cdot26} = 7{,}12\times10^{-3}$;
- revoque (cubre el ladrillo, 26 m²): $\frac{0{,}03}{1{,}5\cdot26} = 7{,}69\times10^{-4}$;
- puerta: $\frac{0{,}07}{0{,}17\cdot1{,}6} = 0{,}257$;
- ventana: $\frac{0{,}005}{0{,}9\cdot2{,}4} = 2{,}31\times10^{-3}$.

**Paso 2 — Equivalente (ítem b).** Ladrillo + revoque en serie: $7{,}89\times10^{-3}$ K/W. En paralelo con puerta y ventana:

$$\frac{1}{R_{eq}} = 126{,}7 + 3{,}9 + 432{,}0 = 562{,}6\ \frac{\text{W}}{\text{K}} \quad\Rightarrow\quad R_{eq} = 1{,}78\times10^{-3}\ \frac{\text{K}}{\text{W}}$$

**Paso 3 — Calefactor (ítem c).** Para que la temperatura de adentro no cambie, tiene que reponer exactamente lo que se pierde:

$$\phi = \frac{16}{1{,}78\times10^{-3}}\ \text{W} = 9000\ \text{W}\approx2150\ \frac{\text{cal}}{\text{s}}$$

La ventana, finita y de vidrio, es por donde se va la mayor parte (432 de los 563 W/K).

</details>

</details>

**Respuesta:**

- a) $R_L = 7{,}12\times10^{-3}\ \text{K/W}$; $R_R = 7{,}7\times10^{-4}\ \text{K/W}$ (la guía: $1{,}25\times10^{-2}$); $R_M = 0{,}26\ \text{K/W}$; $R_V = 2{,}31\times10^{-3}\ \text{K/W}$
- b) $R_{eq} = [(R_L \text{ s } R_R) \ //\  R_M] \ //\  R_V \approx 2\times10^{-3}\ \text{K/W}$ (con el $R_R$ corregido, $1{,}8\times10^{-3}$)
- c) Alrededor de 2000 cal/s.

</details>

---

### Ejercicio 14

Con el objeto de aprovechar mejor la energía, se desea reducir al 40% la potencia calorífica empleada para calefaccionar un ambiente. El espesor de las paredes es de 30cm y su conductividad térmica vale λ<sub>P</sub>= 0,6 W/mK. Se empleará un tipo de corcho cuya conductividad vale λ<sub>C</sub>=0,04W/mK. Calcule el espesor e<sub>c</sub> de material aislante necesario para revestir las paredes existentes (sin considerar efectos convectivos).

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Relación entre potencia y resistencia.** Con la misma $\Delta T$ (interior y exterior no cambian), $\phi = \Delta T/R$. Para que la potencia baje al 40 %, la resistencia total tiene que **aumentar** en el factor $1/0{,}4 = 2{,}5$:

$$\phi' = 0{,}4\ \phi \quad\Rightarrow\quad R' = \frac{R_P}{0{,}4} = 2{,}5\ R_P$$

**Paso 2 — El corcho se agrega en serie.** $R' = R_P + R_C$, así que

$$R_C = R' - R_P = 1{,}5\ R_P$$

**Paso 3 — Despeje del espesor.** Ambas capas tienen la misma área $A$:

$$\frac{e_c}{\lambda_C\ A} = 1{,}5\ \frac{e_P}{\lambda_P\ A} \quad\Rightarrow\quad e_c = 1{,}5\ e_P\ \frac{\lambda_C}{\lambda_P}$$

**Paso 4 — Cálculo.**

$$e_c = 1{,}5\cdot30\ \text{cm}\cdot\frac{0{,}04}{0{,}6} = 3\ \text{cm}$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Paredes de 30 cm ($\lambda = 0{,}6$ W/(m K)). Se quiere reducir al 40 % el calor que se pierde, recubriéndolas con corcho ($\lambda = 0{,}04$ W/(m K)).
- **Qué piden:** el espesor de corcho.

**La idea, desde cero.** Por una placa pasa la potencia $\phi = \Delta T/R$, con la resistencia térmica $R = \frac{e}{\lambda A}$. Con las mismas temperaturas adentro y afuera, para que pase menos calor hay que aumentar la resistencia. El corcho va pegado a la pared, uno detrás del otro: en **serie**, y las resistencias se suman.

**Resolución explicada.**

**Paso 1 — Cuánta resistencia hace falta.** $\phi' = 0{,}4\ \phi$ con el mismo $\Delta T$ implica $R' = R_P/0{,}4 = 2{,}5\ R_P$.

**Paso 2 — Cuánta aporta el corcho.** $R' = R_P + R_C$, así que $R_C = 1{,}5\ R_P$.

**Paso 3 — Espesor.** Con la misma área $A$ para las dos capas:

$$\frac{e_c}{0{,}04\ A} = 1{,}5\cdot\frac{0{,}30}{0{,}6\ A} \quad\Rightarrow\quad e_c = 1{,}5\cdot0{,}30\cdot\frac{0{,}04}{0{,}6}\ \text{m} = 3\ \text{cm}$$

El corcho aísla 15 veces mejor que la pared: 3 cm de corcho equivalen a 45 cm de pared.

</details>

</details>

**Respuesta:** $e_c = 3\ \text{cm}$

</details>

---

### Ejercicio 15

Un caño cilíndrico de acero, de 10 cm de radio externo y 1 cm de espesor transporta estacionariamente un fluido a 10°C. La temperatura exterior al caño es de 30°C. (λ<sub>acero</sub>= 0,12 cal/seg cm °C = 50,16 J/seg m K)

a) calcule la cantidad de calor que el fluido intercambia por unidad de tiempo con el medio externo (observe que el flujo es radial y que la geometría es cilíndrica) sin considerar efectos convectivos;

b) indique en qué cambiaría el resultado si la temperatura externa fuera de 10°C y la interna de 30°C.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Resistencia de un caño.** Como el flujo es radial, la sección que atraviesa el calor crece con el radio ($A = 2\pi r L$). Integrando capas cilíndricas en serie (ver [teoría](teoria.md#conducción-radial-caño-cilíndrico)):

$$R = \frac{\ln(R_{EXT}/R_{INT})}{2\pi\ \lambda\ L} \quad\Rightarrow\quad \phi_Q = \frac{2\pi\ \lambda\ L\ (T_{EXT} - T_{INT})}{\ln(R_{EXT}/R_{INT})}$$

**Paso 2 — Datos.** $R_{EXT} = 10\ \text{cm}$; el espesor es 1 cm, así que $R_{INT} = 9\ \text{cm}$. El enunciado no da la longitud, así que se calcula **por metro de caño** ($\phi_Q/L$).

**Paso 3 — Cálculo.**

$$\frac{\phi_Q}{L} = \frac{2\pi\cdot50{,}16\ \tfrac{\text{W}}{\text{m K}}\cdot20\ \text{K}}{\ln(10/9)} = \frac{6303}{0{,}1054}\ \frac{\text{W}}{\text{m}} \approx 5{,}98\times10^4\ \frac{\text{W}}{\text{m}}$$

El calor entra **desde el exterior hacia el fluido** (el exterior está más caliente).

**Paso 4 — Ítem b.** Si se invierten las temperaturas, $|T_{EXT} - T_{INT}|$ sigue valiendo 20 °C, así que **el módulo no cambia**. Solo cambia el **sentido**: ahora el fluido cede calor hacia el exterior.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Un caño de acero de radio externo 10 cm y 1 cm de espesor lleva un fluido a 10 °C; afuera hay 30 °C.
- **a)** El calor por segundo que intercambian el fluido y el exterior. **b)** Qué cambia si se invierten las temperaturas.

**La idea, desde cero.** La **ley de Fourier** dice que la potencia de calor que atraviesa una superficie es $\phi = -\lambda A\frac{dT}{dr}$: proporcional al área y a lo rápido que cambia la temperatura. En una placa el área es fija; en un caño el calor va radialmente y atraviesa cilindros cada vez más grandes, de área $2\pi rL$. Por eso no sirve $e/(\lambda A)$ y hay que integrar.

**Resolución explicada.**

**Deducción de la resistencia del caño** (atajo: $R = \frac{\ln(R_{ext}/R_{int})}{2\pi\lambda L}$). En estacionario la misma potencia $\phi$ atraviesa todos los cilindros. Fourier en el de radio $r$: $\phi = -\lambda\ 2\pi rL\frac{dT}{dr}$. Separando, $dT = -\frac{\phi}{2\pi\lambda L}\frac{dr}{r}$, e integrando de $R_{int}$ a $R_{ext}$:

$$T_{int} - T_{ext} = \frac{\phi}{2\pi\lambda L}\ln\frac{R_{ext}}{R_{int}} \quad\Rightarrow\quad \phi = \frac{2\pi\lambda L\ \Delta T}{\ln(R_{ext}/R_{int})}$$

**Paso 1 — Datos.** $R_{ext} = 10$ cm y $R_{int} = 9$ cm. No dan el largo: se calcula por metro.

**Paso 2 — Cálculo (ítem a).**

$$\frac{\phi}{L} = \frac{2\pi\cdot50{,}16\cdot20}{\ln(10/9)}\ \frac{\text{W}}{\text{m}} = 5{,}98\times10^4\ \frac{\text{W}}{\text{m}}$$

El calor va de afuera (más caliente) hacia el fluido.

**Paso 3 — Ítem b.** Con las temperaturas invertidas, la diferencia sigue siendo 20 °C: mismo valor, sentido opuesto (el fluido cede calor).

</details>

</details>

**Respuesta:**

- a) $\phi_Q = \dfrac{2\pi\lambda L\ (T_{EXT} - T_{INT})}{\ln(R_{EXT}/R_{INT})} \approx 6\times10^4\ \text{W}$ por metro de caño, del exterior hacia el fluido.
- b) Mismo valor, sentido opuesto (el fluido cede calor al exterior).

</details>

---

### Ejercicio 16

Sobre una de las superficies límites de una plancha de acero de espesor e = 2cm (conductividad térmica λ<sub>ACERO</sub>=20W/mK) se aplica una densidad de flujo de calor uniforme δϕ<sub>0</sub>= 10<sup>5</sup> W/m². En la otra superficie límite el calor es disipado por convección hacia un fluido con temperatura T<sub>∞</sub> = 50°C y con un coeficiente de transferencia de calor h=500W/m<sup>2</sup>K. Calcule las temperaturas superficiales T<sub>1</sub> y T<sub>2</sub>.

![Figura del ejercicio 16](img/ej-16.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Régimen estacionario.** El mismo flujo por unidad de área $\delta\phi_0$ atraviesa la plancha por conducción y después pasa al fluido por convección (en serie).

**Paso 2 — Convección (superficie 2 → fluido).** Por la ley de Newton, $\delta\phi_0 = h\ (T_2 - T_\infty)$:

$$T_2 = T_\infty + \frac{\delta\phi_0}{h}$$

**Paso 3 — Conducción (superficie 1 → superficie 2).** Por la ley de Fourier, $\delta\phi_0 = \lambda\ \dfrac{T_1 - T_2}{e}$:

$$T_1 = T_2 + \frac{\delta\phi_0\ e}{\lambda}$$

**Paso 4 — Cálculo.**

$$T_2 = 50\ ^\circ\text{C} + \frac{10^5}{500}\ ^\circ\text{C} = 250\ ^\circ\text{C} \qquad T_1 = 250\ ^\circ\text{C} + \frac{10^5\cdot0{,}02}{20}\ ^\circ\text{C} = 350\ ^\circ\text{C}$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- A una cara de una plancha de acero de 2 cm se le aplican $10^5$ W por m². La otra cara entrega ese calor por convección a un fluido a 50 °C ($h = 500$ W/(m² K)).
- **Qué piden:** las temperaturas de las dos caras.

**La idea, desde cero.** El calor atraviesa la plancha por **conducción** (Fourier: por unidad de área, $\lambda\frac{\Delta T}{e}$) y después pasa al fluido por **convección** (ley de Newton del enfriamiento: por unidad de área, $h\ \Delta T$ entre la superficie y el fluido). En régimen estacionario no se acumula calor: el mismo flujo atraviesa los dos tramos, en serie.

**Resolución explicada.**

**Paso 1 — Convección (cara 2).** $10^5 = 500\ (T_2 - 50)$, así que $T_2 - 50 = 200$ y $T_2 = 250$ °C.

**Paso 2 — Conducción (de la cara 1 a la 2).** $10^5 = 20\cdot\frac{T_1 - T_2}{0{,}02}$, así que $T_1 - T_2 = 100$ °C y $T_1 = 350$ °C.

**Paso 3 — Lectura.** La convección es la que más "frena" el calor (200 °C de caída contra 100 °C en el acero).

</details>

</details>

**Respuesta:** $T_1 = 350\ ^\circ\text{C}$; $T_2 = 250\ ^\circ\text{C}$

</details>

---

### Ejercicio 17

Calcule el espesor e<sub>P</sub> de la plancha de fibra de vidrio (conductividad térmica λ=3,4×10<sup>−2</sup> W/mK) con que debe cubrirse una caldera para que su temperatura exterior no supere los 49°C en un ambiente cuya temperatura T<sub>∞</sub> no debe exceder los 32°C. La temperatura máxima de la caldera será de 288°C y el coeficiente de transferencia de calor vale h=14 W/m<sup>2</sup>K.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Esquema.** Caldera (288 °C) → **conducción** por la fibra de vidrio → superficie exterior (49 °C) → **convección** → ambiente (32 °C). En régimen estacionario, el flujo por unidad de área es el mismo en ambos tramos.

**Paso 2 — Igualación de flujos.**

$$\lambda\ \frac{T_{cal} - T_s}{e_P} = h\ (T_s - T_\infty)$$

**Paso 3 — Despeje.**

$$e_P = \frac{\lambda\ (T_{cal} - T_s)}{h\ (T_s - T_\infty)}$$

**Paso 4 — Cálculo.**

$$e_P = \frac{0{,}034\cdot(288 - 49)}{14\cdot(49 - 32)}\ \text{m} = \frac{8{,}126}{238}\ \text{m} = 0{,}034\ \text{m} = 3{,}4\ \text{cm}$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Una caldera a 288 °C se cubre con fibra de vidrio. Afuera el aire está a 32 °C y la convección tiene $h = 14$ W/(m² K). La superficie exterior no debe superar 49 °C.
- **Qué piden:** el espesor de la fibra.

**La idea, desde cero.** El calor sale de la caldera, atraviesa la fibra por **conducción** (por unidad de área, $\lambda\frac{\Delta T}{e}$) y pasa al aire por **convección** (por unidad de área, $h\ \Delta T$). En estacionario el flujo es el mismo en los dos tramos. Un aislante más grueso deja pasar menos calor, y entonces la superficie queda más fría.

**Resolución explicada.**

**Paso 1 — Flujo que se lleva el aire.** Con la superficie a 49 °C: $14\cdot(49 - 32) = 238$ W/m².

**Paso 2 — Mismo flujo por la fibra.**

$$0{,}034\cdot\frac{288 - 49}{e_P} = 238$$

**Paso 3 — Despejar.** $e_P = \frac{0{,}034\cdot239}{238}$ m $= 0{,}034$ m $= 3{,}4$ cm. Con más espesor la superficie quedaría todavía más fría.

</details>

</details>

**Respuesta:** $e_P \approx 3{,}4\ \text{cm}$

</details>

---

### Ejercicio 18

Un cubo de 0,5m de lado se halla en un recinto a 10°C. Una resistencia eléctrica mantiene la temperatura interna del cubo en 34°C. Si el coeficiente de emisividad de las paredes del cubo es ε = 0,8, calcule la potencia calorífica que transfiere el cubo por radiación y por convección (suponga que el coeficiente de transferencia por convección vale h=14 W/m<sup>2</sup>K). (σ=5,67×10<sup>−8</sup> W/m<sup>2</sup>K<sup>4</sup>)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Superficie del cubo.** Tiene 6 caras de lado $a$: $A = 6a^2$.

**Paso 2 — Radiación neta.** El cubo emite según su temperatura y absorbe según la del recinto. La potencia neta es

$$P_{RAD} = \varepsilon\ \sigma\ A\ (T_c^4 - T_r^4)$$

con temperaturas **absolutas**: $T_c = 34 + 273{,}15 = 307{,}15\ \text{K}$ y $T_r = 10 + 273{,}15 = 283{,}15\ \text{K}$.

**Paso 3 — Convección.** Por la ley de Newton:

$$P_{CONV} = h\ A\ (T_c - T_r)$$

(acá alcanza con la diferencia, que vale lo mismo en °C o en K).

**Paso 4 — Cálculo.** $A = 6\cdot0{,}25 = 1{,}5\ \text{m}^2$.

$$P_{RAD} = 0{,}8\cdot5{,}67\times10^{-8}\cdot1{,}5\cdot(307{,}15^4 - 283{,}15^4)\ \text{W} = 6{,}80\times10^{-8}\cdot2{,}47\times10^{9}\ \text{W} = 168\ \text{W}$$

$$P_{CONV} = 14\cdot1{,}5\cdot24\ \text{W} = 504\ \text{W}$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Un cubo de 0,5 m de lado a 34 °C en un recinto a 10 °C. Emisividad 0,8 y coeficiente de convección 14 W/(m² K).
- **Qué piden:** la potencia que pierde por radiación y por convección.

**La idea, desde cero.** Todo cuerpo emite radiación térmica. La **ley de Stefan-Boltzmann** dice que la potencia emitida es $\varepsilon\sigma AT^4$, con $T$ en kelvin ($\varepsilon = 1$ es un cuerpo negro ideal). El cuerpo también absorbe lo que emite el entorno, así que la potencia neta es $\varepsilon\sigma A(T^4 - T_{amb}^4)$. Por **convección**, el aire que toca la superficie se lleva $hA\Delta T$.

**Resolución explicada.**

**Paso 1 — Área.** Seis caras: $A = 6\cdot0{,}5^2 = 1{,}5$ m².

**Paso 2 — Temperaturas absolutas.** Para la radiación hace falta kelvin: $307{,}15$ K y $283{,}15$ K. (Con °C la cuarta potencia daría cualquier cosa.)

**Paso 3 — Radiación.**

$$P_{rad} = 0{,}8\cdot5{,}67\times10^{-8}\cdot1{,}5\cdot(307{,}15^4 - 283{,}15^4)\ \text{W} = 168\ \text{W}$$

**Paso 4 — Convección.** La diferencia vale 24 en °C o en K: $P_{conv} = 14\cdot1{,}5\cdot24 = 504$ W.

</details>

</details>

**Respuesta:** $|P_{RAD}| = 168\ \text{W}$; $|P_{CONV}| = 504\ \text{W}$

</details>

---

### Ejercicio 19

Las estrellas irradian de manera muy parecida a un cuerpo negro, lo que significa que la curva de emisión de energía de una estrella es similar a la de un cuerpo negro que estuviera a una temperatura T<sub>eff</sub>, a la que se denomina *temperatura efectiva*. Por ejemplo, la temperatura efectiva del Sol es T<sub>eff</sub> = 5.770K. Sabiendo que σ=5,67×10<sup>−8</sup> W/m<sup>2</sup>K<sup>4</sup>

a) calcule el valor de la potencia radiativa del Sol (a la que se denomina *luminosidad solar*, L<sub>⊙</sub>) teniendo en cuenta que el radio medio del Sol es de 700.000 km;

b) calcule la cantidad de energía que por segundo incide sobre cada metro cuadrado de una esfera de radio R<sub>TS</sub> = 1,496×10<sup>11</sup>m (la distancia media Tierra−Sol) lo que se conoce como *constante solar, S* (Observe que esta es la cantidad de energía que incide sobre cada metro cuadrado de la atmósfera superior terrestre).

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Luminosidad (ítem a).** Es un cuerpo negro ($\varepsilon = 1$) con superficie esférica $4\pi R_\odot^2$:

$$L_\odot = 4\pi R_\odot^2\ \sigma\ T_{eff}^4$$

**Paso 2 — Constante solar (ítem b).** Toda esa potencia se reparte uniformemente sobre una esfera de radio $R_{TS}$:

$$S = \frac{L_\odot}{4\pi R_{TS}^2} = \sigma\ T_{eff}^4\left(\frac{R_\odot}{R_{TS}}\right)^2$$

**Paso 3 — Cálculo.** $R_\odot = 7\times10^8\ \text{m}$:

$$L_\odot = 4\pi\ (7\times10^8)^2\cdot5{,}67\times10^{-8}\cdot5770^4\ \text{W} = 6{,}16\times10^{18}\cdot6{,}28\times10^{7}\ \text{W} \approx 3{,}87\times10^{26}\ \text{W}$$

$$S = \frac{3{,}87\times10^{26}}{4\pi\ (1{,}496\times10^{11})^2}\ \frac{\text{W}}{\text{m}^2} \approx 1376\ \frac{\text{W}}{\text{m}^2}$$

> La guía da $3{,}826\times10^{26}\ \text{W}$ y $1360\ \text{W/m}^2$. Esos valores salen de usar el radio real del Sol, $6{,}96\times10^8\ \text{m}$, en lugar de los 700.000 km del enunciado. La diferencia es solo de redondeo.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- El Sol emite como un cuerpo negro a 5770 K y tiene radio 700000 km.
- **a)** La potencia total que emite (luminosidad). **b)** La potencia por m² que llega a la distancia de la Tierra (constante solar).

**La idea, desde cero.** Un **cuerpo negro** emite por radiación, por cada m² de superficie, $\sigma T^4$ (ley de Stefan-Boltzmann, con $T$ en kelvin). La potencia total es eso por el área de la superficie. Lejos de la fuente, esa potencia se reparte sobre esferas cada vez más grandes: a distancia $d$, cada m² recibe la potencia total dividida por $4\pi d^2$.

**Resolución explicada.**

**Paso 1 — Luminosidad (ítem a).** Superficie de una esfera de radio $R_\odot = 7\times10^8$ m: $4\pi R_\odot^2 = 6{,}16\times10^{18}$ m². Por m² emite $\sigma T^4 = 5{,}67\times10^{-8}\cdot5770^4 = 6{,}28\times10^7$ W/m²:

$$L_\odot = 6{,}16\times10^{18}\cdot6{,}28\times10^7\ \text{W} = 3{,}87\times10^{26}\ \text{W}$$

**Paso 2 — Constante solar (ítem b).** La esfera de radio Tierra-Sol tiene área $4\pi(1{,}496\times10^{11})^2 = 2{,}81\times10^{23}$ m²:

$$S = \frac{3{,}87\times10^{26}}{2{,}81\times10^{23}}\ \frac{\text{W}}{\text{m}^2}\approx1376\ \frac{\text{W}}{\text{m}^2}$$

Con el radio solar exacto ($6{,}96\times10^8$ m) sale 1360 W/m², el valor de la guía.

</details>

</details>

**Respuesta:** a) $L_\odot \approx 3{,}8\times10^{26}\ \text{W}$ (guía: $3{,}826\times10^{26}\ \text{W}$); b) $S \approx 1360\text{–}1376\ \text{W/m}^2$

</details>

---

### Ejercicio 20

La figura muestra cinco transformaciones que realizan 4 mol de un gas ideal. Los estados A y C están conectados por una transformación isotérmica. Si *P<sub>D</sub>*=4×10<sup>5</sup> Pa, *P<sub>A</sub>*=10<sup>6</sup> Pa y *V<sub>A</sub>*=10 ℓ

(R=8,314J/mol K = 0,082 ℓ atm/mol K)

a) calcule la temperatura de los estados A, B, D;

b) calcule el volumen *V<sub>B</sub>*;

c) justifique si el trabajo efectuado en el ciclo ABCDA es positivo o negativo;

d) transforme el gráfico a los planos *PT* y *VT.*

![Figura del ejercicio 20](img/ej-20.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Leer el gráfico.** Es un rectángulo:

- A y B están arriba: $P_B = P_A$ (A→B isobárica).
- C y D están abajo: $P_C = P_D$ (C→D isobárica).
- A y D están a la izquierda: $V_D = V_A$ (D→A isocórica).
- B y C están a la derecha: $V_C = V_B$ (B→C isocórica).
- A→C es la isoterma: $T_C = T_A$.

**Paso 2 — $V_B$ (ítem b).** Como A y C están sobre la misma isoterma, $P_A V_A = P_C V_C$. Con $P_C = P_D$ y $V_C = V_B$:

$$V_B = V_C = \frac{P_A\ V_A}{P_D}$$

**Paso 3 — Temperaturas (ítem a).** Por la ecuación de estado $T = \dfrac{PV}{nR}$:

$$T_A = \frac{P_AV_A}{nR} \qquad T_B = \frac{P_AV_B}{nR} \qquad T_D = \frac{P_DV_A}{nR}$$

**Paso 4 — Cálculo.** $V_A = 10\ \ell = 0{,}01\ \text{m}^3$ y $nR = 4\cdot8{,}314 = 33{,}256\ \text{J/K}$.

$$V_B = \frac{10^6\cdot10}{4\times10^5}\ \ell = 25\ \ell$$

$$T_A = \frac{10^6\cdot0{,}01}{33{,}256}\ \text{K} = 300{,}7\ \text{K} \qquad T_B = \frac{10^6\cdot0{,}025}{33{,}256}\ \text{K} = 751{,}7\ \text{K} \qquad T_D = \frac{4\times10^5\cdot0{,}01}{33{,}256}\ \text{K} = 120{,}3\ \text{K}$$

**Paso 5 — Signo del trabajo (ítem c).** El ciclo ABCDA va A→B (derecha), B→C (abajo), C→D (izquierda) y D→A (arriba): en el plano $PV$ se recorre en **sentido horario**. Entonces el área encerrada se cuenta positiva y $W_{ciclo} > 0$.

**Paso 6 — Planos PT y VT (ítem d).** En cada tramo:

- **Isobáricas** (A→B y C→D): $V \propto T$, así que en el plano $VT$ son rectas que pasan por el origen; en el plano $PT$ son horizontales.
- **Isocóricas** (B→C y D→A): $P \propto T$, así que en el plano $PT$ son rectas que pasan por el origen; en el plano $VT$ son horizontales.
- **Isoterma** A→C: es vertical en ambos planos ($T$ constante).

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- 4 mol de gas ideal recorren un rectángulo en el plano presión-volumen (A, B arriba; C, D abajo), y A y C están sobre una misma isoterma. Datos: $P_D = 4\times10^5$ Pa, $P_A = 10^6$ Pa, $V_A = 10$ litros.
- **a)** Las temperaturas de A, B y D. **b)** $V_B$. **c)** El signo del trabajo del ciclo. **d)** El ciclo dibujado en los planos $PT$ y $VT$.

**La idea, desde cero.** Un **gas ideal** cumple la ecuación de estado $PV = nRT$: conocidos dos de $P$, $V$, $T$, sale el tercero. Una **isoterma** es una transformación a temperatura constante, así que en ella $PV$ no cambia. Isobárica es a presión constante (horizontal en $PV$) e isocórica a volumen constante (vertical). El **trabajo** que hace el gas es $W = \int P\ dV$, el área bajo la curva en el plano $PV$; en un ciclo es el área encerrada, positiva si se recorre en sentido horario.

**Resolución explicada.**

**Paso 1 — Leer el gráfico.** $P_B = P_A$, $P_C = P_D$, $V_D = V_A$, $V_C = V_B$, y $T_C = T_A$ (isoterma).

**Paso 2 — $V_B$ (ítem b).** En la isoterma, $P_AV_A = P_CV_C$, con $P_C = P_D$ y $V_C = V_B$:

$$V_B = \frac{P_AV_A}{P_D} = \frac{10^6\cdot10}{4\times10^5}\ \ell = 25\ \ell$$

**Paso 3 — Temperaturas (ítem a).** De $T = \frac{PV}{nR}$, con $nR = 4\cdot8{,}314 = 33{,}256$ J/K y los volúmenes en m³:

$$T_A = \frac{10^6\cdot0{,}01}{33{,}256}\ \text{K} = 300{,}7\ \text{K} \qquad T_B = \frac{10^6\cdot0{,}025}{33{,}256}\ \text{K} = 751{,}7\ \text{K} \qquad T_D = \frac{4\times10^5\cdot0{,}01}{33{,}256}\ \text{K} = 120{,}3\ \text{K}$$

**Paso 4 — Signo del trabajo (ítem c).** A→B→C→D→A es derecha, abajo, izquierda, arriba: sentido horario. En la ida (arriba, a mayor presión) el gas hace más trabajo del que recibe en la vuelta (abajo): $W > 0$.

**Paso 5 — Otros planos (ítem d).** Por $PV = nRT$: a presión constante $V\propto T$ (recta por el origen en $VT$, horizontal en $PT$); a volumen constante $P\propto T$ (recta por el origen en $PT$, horizontal en $VT$); la isoterma es vertical en los dos.

</details>

</details>

**Respuesta:**

- a) $T_A = 300{,}8\ \text{K}$; $T_B = 752\ \text{K}$; $T_D = 120{,}3\ \text{K}$
- b) $V_B = 25\ \ell$
- c) Es positivo porque el ciclo es horario en el plano $PV$.
- d) Gráficos de la guía:

![Planos PT y VT del ejercicio 20](img/ej-20-respuesta.png)

</details>

---

### Ejercicio 21

La figura muestra el ciclo ABCDA que realiza un gas ideal diatómico. La presión en el estado A vale *P<sub>A</sub>*=200kPa.

a) justifique si en cada ciclo el sistema recibe o entrega trabajo;

b) calcule el calor intercambiado por el sistema en la transformación BCD. (c<sub>P</sub>=7R/2; c<sub>V</sub>=5R/2; R=8,314 J/mol K).

![Figura del ejercicio 21](img/ej-21.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Leer el diagrama V-T.**

- Los tramos AB y DC son rectas que, prolongadas, **pasan por el origen**: $V \propto T$, así que son **isobáricas**.
- Los tramos BC y DA son horizontales ($V$ constante): son **isocóricas**.

Datos del gráfico: $V_A = V_D = 75\ \ell$, $T_A = 600\ \text{K}$, $T_B = T_D = 900\ \text{K}$.

**Paso 2 — Completar los estados.**

- A→B isobárica: $V_B = V_A\ \dfrac{T_B}{T_A} = 75\cdot\dfrac{900}{600} = 112{,}5\ \ell$.
- D→A isocórica: $P_D = P_A\ \dfrac{T_D}{T_A} = 200\cdot\dfrac{900}{600} = 300\ \text{kPa}$.
- C→D isobárica a 300 kPa y B→C isocórica: $T_C = T_D\ \dfrac{V_C}{V_D} = 900\cdot\dfrac{112{,}5}{75} = 1350\ \text{K}$.

**Paso 3 — Ítem a.** En el plano $PV$: A(75 ℓ; 200 kPa) → B(112,5; 200) a la derecha → C(112,5; 300) arriba → D(75; 300) a la izquierda → A abajo. Es un recorrido **antihorario**, así que $W_{ciclo} < 0$: el sistema **recibe** trabajo.

**Paso 4 — Ítem b: calor en BCD.** B→C es isocórica y C→D es isobárica:

$$Q_{BCD} = Q_{BC} + Q_{CD} = n\ c_V\ (T_C - T_B) + n\ c_P\ (T_D - T_C)$$

Como $T_D = T_B$, se puede escribir $T_D - T_C = -(T_C - T_B)$:

$$Q_{BCD} = n\ (T_C - T_B)\ (c_V - c_P) = -n\ R\ (T_C - T_B)$$

**Paso 5 — Cálculo.** No hace falta $n$ por separado: $nR = \dfrac{P_AV_A}{T_A} = \dfrac{200\ \text{kPa}\cdot75\ \ell}{600\ \text{K}} = 25\ \text{J/K}$ (recordar que kPa·ℓ = J).

$$Q_{BCD} = -25\ \tfrac{\text{J}}{\text{K}}\cdot(1350 - 900)\ \text{K} = -11250\ \text{J}$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Un gas ideal diatómico recorre un ciclo dibujado en el plano volumen-temperatura, con $P_A = 200$ kPa.
- **a)** Si en cada ciclo el gas recibe o entrega trabajo. **b)** El calor en el tramo BCD.

**La idea, desde cero.** Por $PV = nRT$, si la presión es constante el volumen es proporcional a la temperatura: en el plano $VT$, una isobárica es una recta que pasa por el origen. Si el volumen es constante, es horizontal. El calor que recibe un gas ideal al cambiar de temperatura es $Q = nc\Delta T$, con $c_V$ si el volumen es constante y $c_P$ si la presión es constante (para un diatómico, $\frac52R$ y $\frac72R$). El signo del trabajo de un ciclo se ve en el plano $PV$: horario es positivo (entrega), antihorario negativo (recibe).

**Resolución explicada.**

**Paso 1 — Identificar los tramos.** AB y DC son rectas por el origen: isobáricas. BC y DA son horizontales: isocóricas. Del gráfico, $V_A = V_D = 75$ ℓ, $T_A = 600$ K, $T_B = T_D = 900$ K.

**Paso 2 — Completar.** A→B a presión constante: $V_B = 75\cdot\frac{900}{600} = 112{,}5$ ℓ. D→A a volumen constante: $P_D = 200\cdot\frac{900}{600} = 300$ kPa. C está a $V_B$ y $P_D$: $T_C = 900\cdot\frac{112{,}5}{75} = 1350$ K.

**Paso 3 — Ítem a.** En $PV$: A (75; 200) → B (112,5; 200) → C (112,5; 300) → D (75; 300) → A. Derecha, arriba, izquierda, abajo: antihorario. $W < 0$: el gas recibe trabajo.

**Paso 4 — Calor en BCD (ítem b).** B→C a volumen constante sube de 900 a 1350 K; C→D a presión constante baja de 1350 a 900 K:

$$Q_{BCD} = nc_V(450) + nc_P(-450) = -450\ n(c_P - c_V) = -450\ nR$$

(usando $c_P - c_V = R$).

**Paso 5 — Números.** $nR = \frac{P_AV_A}{T_A} = \frac{200\cdot75}{600} = 25$ J/K (kPa por litro da joule):

$$Q_{BCD} = -450\cdot25\ \text{J} = -11250\ \text{J}$$

</details>

</details>

**Respuesta:**

- a) El sistema recibe trabajo: en el plano $PV$ el ciclo es antihorario.
- b) $Q_{BCD} = -11250\ \text{J}$

</details>

---

### Ejercicio 22

La figura representa un conjunto de transformaciones realizadas por un dado sistema termodinámico. A lo largo de la transformación ACB el sistema recibe 80J de calor y entrega 30J de trabajo. Calcule:

a) el calor que absorbe el sistema a lo largo del camino ADB si realiza un trabajo de 10J;

b) el calor intercambiado por el sistema en el camino BA si recibe 20J de trabajo;

c) el calor intercambiado en los procesos AD y DB si U<sub>DA</sub>= U<sub>D</sub> − U<sub>A</sub>= 40J.

![Figura del ejercicio 22](img/ej-22.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — $\Delta U_{AB}$.** Por el primer principio en el camino ACB ($Q = 80\ \text{J}$, $W = 30\ \text{J}$):

$$\Delta U_{AB} = Q_{ACB} - W_{ACB} = 80\ \text{J} - 30\ \text{J} = 50\ \text{J}$$

Como $U$ es variable de estado, $\Delta U_{AB}$ vale **lo mismo por cualquier camino** de A a B.

**Paso 2 — Ítem a (camino ADB, $W = 10\ \text{J}$).**

$$Q_{ADB} = \Delta U_{AB} + W_{ADB} = 50\ \text{J} + 10\ \text{J} = 60\ \text{J}$$

**Paso 3 — Ítem b (camino BA).** Va de B a A, así que $\Delta U_{BA} = -50\ \text{J}$. El sistema **recibe** 20 J de trabajo, entonces $W_{BA} = -20\ \text{J}$:

$$Q_{BA} = \Delta U_{BA} + W_{BA} = -50\ \text{J} - 20\ \text{J} = -70\ \text{J}$$

El signo negativo indica que el sistema cede 70 J.

**Paso 4 — Ítem c.** D→B es **isocórica** (vertical en el gráfico), así que $W_{DB} = 0$ y todo el trabajo de ADB se hace en AD: $W_{AD} = W_{ADB} = 10\ \text{J}$.

$$Q_{AD} = \Delta U_{AD} + W_{AD} = 40\ \text{J} + 10\ \text{J} = 50\ \text{J}$$

$$Q_{DB} = \Delta U_{DB} + 0 = (\Delta U_{AB} - \Delta U_{AD}) = 50\ \text{J} - 40\ \text{J} = 10\ \text{J}$$

Verificación: $Q_{AD} + Q_{DB} = 60\ \text{J} = Q_{ADB}$ ✓

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Un sistema va de A a B por distintos caminos. Por ACB recibe 80 J de calor y entrega 30 J de trabajo.
- **a)** El calor por ADB si hace 10 J de trabajo. **b)** El calor de vuelta por BA si recibe 20 J de trabajo. **c)** El calor en AD y en DB, sabiendo que $U_D - U_A = 40$ J.

**La idea, desde cero.** El **primer principio** es la conservación de la energía: el calor que recibe un sistema se usa en aumentar su energía interna y en hacer trabajo, $Q = \Delta U + W$. Convención: $Q > 0$ si recibe calor, $W > 0$ si el sistema hace trabajo. La **energía interna** $U$ es una **función de estado**: depende solo del estado, no de cómo se llegó. Por eso $\Delta U_{AB}$ es la misma por cualquier camino, mientras que $Q$ y $W$ dependen del camino.

**Resolución explicada.**

**Paso 1 — $\Delta U_{AB}$.** Por ACB: $\Delta U = 80 - 30 = 50$ J. Vale para cualquier camino de A a B.

**Paso 2 — Ítem a.** Por ADB con $W = 10$ J: $Q = 50 + 10 = 60$ J.

**Paso 3 — Ítem b.** De B a A, $\Delta U = -50$ J. Recibe trabajo, así que $W = -20$ J: $Q = -50 - 20 = -70$ J (cede 70 J).

**Paso 4 — Ítem c.** D→B es vertical en el gráfico (volumen constante): no hay trabajo. Todo el trabajo de ADB está en AD, $W_{AD} = 10$ J.

$$Q_{AD} = 40 + 10 = 50\ \text{J} \qquad Q_{DB} = (50 - 40) + 0 = 10\ \text{J}$$

Control: $50 + 10 = 60$ J, igual que el ítem a.

</details>

</details>

**Respuesta:** a) $Q_{ADB} = 60\ \text{J}$; b) $Q_{BA} = -70\ \text{J}$; c) $Q_{AD} = 50\ \text{J}$, $Q_{DB} = 10\ \text{J}$

</details>

---

Continúa en la [parte 2](practica-2.md) (ejercicios 23 a 34).
