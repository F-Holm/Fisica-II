# 1er Recuperatorio del 1er Parcial — 03/12/2026

[Enunciado original (PDF)](Aula%20Virtual/2026-12-03%20-%201er%20Recuperatorio%201er%20Parcial.pdf) · [Resolución del profesor (PDF)](Aula%20Virtual/2026-12-03%20-%201er%20Recuperatorio%201er%20Parcial%20-%20Resoluci%C3%B3n.pdf) · Temas: ciclo de un gas ideal y primer principio, anillo cargado (trabajo sobre el eje), circuito con dos pilas y una llave.

Cada ejercicio tiene un botón **Solución** con la respuesta y, adentro, un botón **Solución paso a paso** con la resolución corta (fórmulas y cuentas). Dentro de ese está **Solución paso a paso desde 0**, que traduce el enunciado, explica la teoría desde cero y deduce cada fórmula. Los resultados coinciden con la resolución del profesor.

Volver al [índice de parciales](README.md).

---

### Ejercicio 1

Un gas ideal monoatómico (C<sub>V</sub>=3R/2, C<sub>P</sub>=5R/2) evoluciona cíclicamente según se indica en la figura. Calcule W<sub>AB</sub> (trabajo realizado por el gas).
**Datos:** Q<sub>BC</sub>=900 J ; Q<sub>CA</sub>=1300 J.

![Figura del ejercicio 1](img/2026-12-03-ej1.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Datos del gráfico.** $B = (5\ \text{L};\ 80\ \text{kPa})$. BC es isobárica (horizontal), CA es isocórica (vertical) y AB es una recta. Se usa que kPa·L = J.

**Paso 1 — BC isobárica: hallar $V_C$.** $Q_{BC} = nC_P\Delta T$, y con $pV = nRT$ a presión constante, $nR\Delta T = p\Delta V$:

$$Q_{BC} = \frac52p_B(V_C - V_B) \quad\Rightarrow\quad V_C - V_B = \frac{2\cdot900\ \text{J}}{5\cdot80\ \text{kPa}} = 4{,}5\ \text{L} \quad\Rightarrow\quad V_C = 9{,}5\ \text{L} = V_A$$

**Paso 2 — CA isocórica: hallar $p_A$.** $Q_{CA} = nC_V\Delta T$, y a volumen constante $nR\Delta T = V\Delta p$:

$$Q_{CA} = \frac32V_A(p_A - p_C) \quad\Rightarrow\quad p_A - p_C = \frac{2\cdot1300\ \text{J}}{3\cdot9{,}5\ \text{L}} = 91{,}23\ \text{kPa} \quad\Rightarrow\quad p_A = 171{,}23\ \text{kPa}$$

**Paso 3 — Trabajo de A a B.** Es el área bajo la recta (un trapecio), con signo negativo porque el volumen disminuye (compresión):

$$W_{AB} = -\frac{p_A + p_B}{2}(V_A - V_B) = -\frac{171{,}23 + 80}{2}\cdot4{,}5\ \text{J} = -565{,}3\ \text{J}$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Un gas ideal monoatómico recorre un ciclo de tres tramos: de B a C a presión constante (80 kPa), de C a A a volumen constante, y de A a B en línea recta.
- Se conoce el calor que recibe en BC (900 J) y en CA (1300 J), y el punto B (5 L; 80 kPa).
- **Qué piden:** el trabajo que hace el gas en el tramo AB.

**La idea, desde cero.** Un gas **hace trabajo** cuando cambia su volumen empujando lo que lo rodea: $W = \int p\ dV$, que en un diagrama $p$–$V$ es el **área bajo la curva**. Es positivo si el gas se expande y negativo si lo comprimen. El **calor** que absorbe sube su temperatura. Para un gas ideal, $Q = nC\Delta T$, con $C_V$ si el volumen es fijo y $C_P$ si la presión es fija. La **ecuación de estado** $pV = nRT$ conecta temperaturas con presiones y volúmenes. Con ella no hace falta conocer $n$ ni $T$: alcanza con $p$ y $V$.

Para hallar el área de AB faltan las coordenadas de A. Los dos calores dan justo eso: el de BC da cuánto se expandió el gas (y así $V_C = V_A$), y el de CA da cuánto subió la presión (y así $p_A$).

**Resolución explicada.**

**Deducción de $Q = \frac52p\Delta V$ en la isobárica.** $Q = nC_P\Delta T = \frac52nR\Delta T$. A presión constante, $pV = nRT$ da $p\Delta V = nR\Delta T$. Entonces $Q = \frac52p\Delta V$.

**Paso 1 — Volumen de C.** $900 = \frac52\cdot80\cdot\Delta V$ (kPa·L = J), así que $\Delta V = 4{,}5$ L y $V_C = 9{,}5$ L. Como CA es vertical, $V_A = 9{,}5$ L también.

**Deducción de $Q = \frac32V\Delta p$ en la isocórica.** $Q = nC_V\Delta T = \frac32nR\Delta T$, y a volumen constante $V\Delta p = nR\Delta T$.

**Paso 2 — Presión de A.** $1300 = \frac32\cdot9{,}5\cdot\Delta p$, así que $\Delta p = 91{,}23$ kPa y $p_A = 171{,}23$ kPa.

**Paso 3 — Área.** De A a B la presión baja en línea recta de 171,23 a 80 kPa, mientras el volumen baja de 9,5 a 5 L. El área bajo esa recta es un trapecio: base 4,5 L y alturas 171,23 y 80 kPa. Área $= \frac{171{,}23 + 80}{2}\cdot4{,}5 = 565{,}3$ J.

**Paso 4 — Signo.** El volumen disminuye: el gas es comprimido y su trabajo es negativo. $W_{AB} = -565{,}3$ J.

</details>

</details>

**Respuesta:** $W_{AB} = -565{,}3$ J (el gas es comprimido; $V_A = 9{,}5$ L y $p_A = 171{,}23$ kPa).

</details>

---

### Ejercicio 2

Un anillo de radio R, con densidad de carga uniforme λ, se halla sobre el plano X-Y, y su centro coincide con el origen de coordenadas. Una carga Q se encuentra sobre el eje de las Z, en el punto z=−2R.
**a)** Calcule el trabajo realizado por el campo cuando la carga se desplaza hasta el punto del eje Z con coordenada z=2R.
**b)** Calcule el trabajo realizado por el campo cuando la carga se desplaza hasta el punto del eje Z con coordenada z=3R.
**Datos:** k, λ, Q.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Potencial del anillo en su eje** (cero en el infinito). Todos los $dq$ están a $\sqrt{R^2 + z^2}$ del punto:

$$V(z) = \frac{k\ 2\pi R\lambda}{\sqrt{R^2 + z^2}}$$

**Paso 2 — Ítem a.** $z = -2R$ y $z = 2R$ están a la misma distancia del anillo: $V(2R) = V(-2R)$ y

$$W = -Q[V(2R) - V(-2R)] = 0$$

**Paso 3 — Ítem b.** $\sqrt{R^2 + 4R^2} = \sqrt5R$ y $\sqrt{R^2 + 9R^2} = \sqrt{10}R$:

$$W = -Q[V(3R) - V(-2R)] = 2\pi kQ\lambda\left(\frac{1}{\sqrt5} - \frac{1}{\sqrt{10}}\right) = 0{,}823\ kQ\lambda$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Un anillo de radio $R$ con carga uniforme $\lambda$, centrado en el origen y acostado en el plano X-Y. Una carga $Q$ está en el eje Z, a $2R$ por debajo del anillo.
- **a)** El trabajo del campo si la carga pasa a $2R$ por encima. **b)** Si pasa a $3R$ por encima.

**La idea, desde cero.** El campo eléctrico es **conservativo**: el trabajo que hace sobre una carga no depende del camino, solo del potencial al principio y al final, $W = -Q(V_f - V_i)$. El **potencial** de una distribución es la suma de $\frac{k\ dq}{r}$ de cada pedacito, y es un número, no un vector. Para un punto del eje, todos los pedacitos del anillo están a la misma distancia $\sqrt{R^2 + z^2}$, así que sumar es multiplicar por la carga total.

**Resolución explicada.**

**Deducción del potencial en el eje.** $V = \int\frac{k\ dq}{\sqrt{R^2 + z^2}} = \frac{k}{\sqrt{R^2 + z^2}}\int dq = \frac{kQ_a}{\sqrt{R^2 + z^2}}$, con $Q_a = 2\pi R\lambda$ la carga del anillo.

**Paso 1 — Ítem a.** El potencial depende de $z^2$: es igual arriba y abajo a la misma distancia. $V(2R) = V(-2R)$, y el trabajo es cero. El campo empuja a la carga para un lado en una mitad del viaje y para el otro en la otra mitad, y los dos trabajos se compensan.

**Paso 2 — Ítem b.** $V(-2R) = \frac{2\pi k\lambda}{\sqrt5}$ y $V(3R) = \frac{2\pi k\lambda}{\sqrt{10}}$ (la $R$ se simplifica). El punto final está más lejos y tiene menor potencial.

**Paso 3 — Trabajo.** $W = -Q(V_f - V_i) = 2\pi kQ\lambda\left(\frac{1}{\sqrt5} - \frac{1}{\sqrt{10}}\right) = 2\pi\cdot0{,}131\ kQ\lambda = 0{,}823\ kQ\lambda$. Si $Q$ y $\lambda$ tienen el mismo signo, es positivo: el anillo repele a la carga y la ayuda a alejarse.

</details>

</details>

**Respuesta:** a) $W = 0$ (por simetría, los dos puntos tienen el mismo potencial); b) $W = 2\pi kQ\lambda\left(\dfrac{1}{\sqrt5} - \dfrac{1}{\sqrt{10}}\right) = 0{,}823\ kQ\lambda$

</details>

---

### Ejercicio 3

Considere el circuito de la figura. Determine la potencia disipada en la resistencia 2R, en los siguientes casos:
**a)** La llave está abierta.
**b)** La llave está cerrada.

![Figura del ejercicio 3](img/2026-12-03-ej3.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Estructura.** La pila $2V$, la $R$ de arriba y, abajo, la pila $V$ en serie con el paralelo $R \parallel 2R$. La llave une los dos extremos de ese tramo de abajo (el nodo izquierdo con el derecho).

**Ítem a (llave abierta).**

**Paso 1 — Paralelo.** $R_\parallel = \dfrac{R\cdot2R}{3R} = \dfrac23R$.

**Paso 2 — Malla** (corriente $I$ horaria). La pila $2V$ sube; la pila $V$ queda recorrida de + a −, así que baja:

$$2V - RI - \frac23RI - V = 0 \quad\Rightarrow\quad I = \frac{3V}{5R}$$

**Paso 3 — Corriente y potencia en 2R.** En el paralelo, la de $2R$ lleva un tercio de la corriente:

$$I_{2R} = \frac I3 = \frac{V}{5R} \qquad P = 2R\ I_{2R}^2 = \frac{2V^2}{25R} = 0{,}08\ \frac{V^2}{R}$$

**Ítem b (llave cerrada).**

**Paso 4.** La llave une los extremos del tramo pila $V$ + paralelo: ese tramo forma una malla cerrada propia, y la pila $V$ queda aplicada directamente al paralelo. La $2R$ tiene tensión $V$:

$$P = \frac{V^2}{2R}$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Un circuito con una pila de $2V$, una pila de $V$, una resistencia $R$ arriba y un paralelo de $R$ y $2R$ abajo, con una llave que puede puentear la pila $V$ y el paralelo.
- **Qué piden:** la potencia de la resistencia $2R$ con la llave abierta y con la llave cerrada.

**La idea, desde cero.** La **ley de mallas** (Kirchhoff): al recorrer un camino cerrado, la suma de lo que suben las pilas es igual a lo que bajan las resistencias ($RI$ en cada una). Una pila recorrida del − al + suma su tensión; del + al −, la resta. Dos resistencias en **paralelo** tienen la misma tensión, y la corriente se reparte al revés que las resistencias: por la más grande pasa menos. Una resistencia disipa $P = RI^2 = \frac{V^2}{R}$. Una **llave cerrada** es un cable: une dos puntos y los deja al mismo potencial.

**Resolución explicada.**

**Paso 1 — Ítem a, un solo camino.** Con la llave abierta todo está en serie: pila $2V$, $R$, el paralelo y la pila $V$. El paralelo equivale a $\frac{R\cdot2R}{R + 2R} = \frac23R$.

**Paso 2 — Malla.** Recorriendo en sentido horario: la pila $2V$ suma $2V$; la $R$ resta $RI$; el paralelo resta $\frac23RI$; la pila $V$ se cruza del + al − y resta $V$. Queda $V = \frac53RI$, o sea $I = \frac{3V}{5R}$. Las pilas están enfrentadas: neto, empuja solo $V$.

**Paso 3 — Reparto.** El paralelo tiene tensión $\frac23R\cdot\frac{3V}{5R} = \frac{2V}{5}$. Por la $2R$ pasan $\frac{2V/5}{2R} = \frac{V}{5R}$ (un tercio del total; los otros dos tercios van por la $R$, que es la mitad).

**Paso 4 — Potencia (ítem a).** $P = 2R\left(\frac{V}{5R}\right)^2 = \frac{2V^2}{25R} = 0{,}08\frac{V^2}{R}$.

**Paso 5 — Ítem b.** La llave cerrada une los dos extremos del tramo de abajo. Ese tramo (pila $V$ + paralelo) queda como un circuito cerrado propio: la pila $V$ está conectada directo a los extremos del paralelo. Entonces la $2R$ tiene tensión $V$ y $P = \frac{V^2}{2R}$. La pila $2V$ queda haciendo circular corriente por la $R$ de arriba y la llave, sin afectar a la $2R$.

</details>

</details>

**Respuesta:** a) $P_{2R} = \dfrac{2V^2}{25R} = 0{,}08\ \dfrac{V^2}{R}$; b) $P_{2R} = \dfrac{V^2}{2R}$

</details>

---

Volver al [índice de parciales](README.md).
