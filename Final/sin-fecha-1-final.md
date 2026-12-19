# Examen Final — sin fecha (1)

[Enunciado y solución impresa](Originales/Sin%20fecha%201%20-%20Final.pdf) · Temas: isocora e isobara en función de la temperatura inicial, esfera cargada que sale del centro de un anillo, Young, RLC serie, campo de dos semicircunferencias.

> **Condición de aprobación:** 50 % de los problemas 1, 2 y 3, y 50 % de los problemas 4 y 5. La hoja tiene la fecha en blanco. Viene con una solución impresa sin firma; los resultados de acá se calcularon aparte y coinciden con ella.

> El problema 3 (Young) es de óptica, un tema que ya no entra en el programa actual.

Cada ejercicio tiene un botón **Solución** con la respuesta y, adentro, un botón **Solución paso a paso** con la resolución corta (fórmulas y cuentas). Dentro de ese está **Solución paso a paso desde 0**, que traduce el enunciado, explica la teoría desde cero y deduce cada fórmula.

Volver al [índice de finales](README.md).

---

### Ejercicio 1

Un mol de gas ideal monoatómico realiza la transformación a → b → c que se muestra en la figura 1. En el punto a la presión, volumen y temperatura son p<sub>i</sub>, V<sub>i</sub> y T<sub>i</sub>. Halle la expresión, en términos de T<sub>i</sub>, **a)** la energía total que ingresa al gas por calor en todo el proceso y el trabajo realizado en el mismo y **b)** el cambio en la energía interna del gas U<sub>c</sub> − U<sub>a</sub>.

Dato: c<sub>v</sub> = 3R/2.

![De a (Vi; pi) a b (Vi; 3pi) vertical, y de b a c (2Vi; 3pi) horizontal](img/sin-fecha-1-ej1.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Temperaturas.** Con $n = 1$ y $p_iV_i = RT_i$:

$$T_b = 3T_i, \qquad T_c = 3\cdot2\ T_i = 6T_i$$

**Paso 2 — Ítem a, calor.** ab a volumen constante; bc a presión constante, con $c_p = \frac52R$:

$$Q_1 = \tfrac32R(3T_i - T_i) = 3RT_i, \qquad Q_2 = \tfrac52R(6T_i - 3T_i) = 7{,}5RT_i$$

$$⭐\ Q = 10{,}5\ RT_i$$

**Paso 3 — Ítem a, trabajo.** Solo en bc:

$$⭐\ W = 3p_i(2V_i - V_i) = 3p_iV_i = 3RT_i$$

**Paso 4 — Ítem b.**

$$⭐\ U_c - U_a = Q - W = 7{,}5\ RT_i$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.** Un gas se calienta primero sin moverse y después expandiéndose. El calor, el trabajo y el aumento de energía, todo en función de la temperatura inicial.

**La idea, desde cero.** Como $pV = nRT$, si $p$ o $V$ se multiplican por algo, la temperatura también. Con eso, los datos sueltos $p_i$ y $V_i$ se cambian por $RT_i$.

**Resolución explicada.**

**Paso 1 — Temperaturas.** Triple presión, triple temperatura. Después doble volumen: otra vez por dos.

**Paso 2 — Calor (a).** A volumen fijo el calor solo calienta: $c_v$. A presión fija además paga la expansión: $c_p = c_v + R$.

**Paso 3 — Trabajo (a).** El rectángulo debajo de la línea horizontal.

**Paso 4 — Energía (b).** Lo que entró menos lo que salió. Control directo: $\frac32R(6T_i - T_i) = 7{,}5RT_i$ ✓.

</details>

</details>

**Respuesta:** a) $Q = 10{,}5\ RT_i$ y $W = 3RT_i$; b) $U_c - U_a = 7{,}5\ RT_i$.

</details>

---

### Ejercicio 2

Un anillo delgado de 12 cm de radio tiene una carga uniformemente distribuida de 15,0 μC. Una esfera pequeña de 7,5 g con 3,0 μC de carga se ubica exactamente en el centro del anillo, y luego de un empuje muy pequeño se mueve a lo largo del eje del anillo (eje +x). ¿Cuál será la velocidad de la esfera cuando se encuentre a 2 m del centro del anillo (ignorar el efecto de la gravedad)? ε<sub>0</sub> = 8,85×10<sup>−12</sup> C²/(N·m²).

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Potencial en el eje.** Todo el anillo dista $\sqrt{R^2 + x^2}$:

$$V(x) = \frac{Q}{4\pi\varepsilon_0\sqrt{R^2 + x^2}}$$

**Paso 2 — Energía.** Solo actúa la fuerza eléctrica, conservativa. Parte casi del reposo:

$$qV(0) = \tfrac12mv^2 + qV(x)$$

$$v = \sqrt{\frac{qQ}{2\pi\varepsilon_0m}\left(\frac1R - \frac{1}{\sqrt{R^2 + x^2}}\right)}$$

**Paso 3 — Valores.** $\dfrac{1}{0{,}12} - \dfrac{1}{2{,}004} = 7{,}83\ \text m^{-1}$; la energía liberada es $3{,}17$ J:

$$⭐\ v = \sqrt{\frac{2\cdot3{,}17}{7{,}5\times10^{-3}}} = 29\ \frac{\text m}{\text s}$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.** Qué tan rápido va una bolita cargada, disparada por un aro cargado, al llegar a 2 metros.

**La idea, desde cero.** Aro y bolita son positivos: se repelen. En el centro exacto los empujes se cancelan, pero apenas se corre, sale despedida. La energía eléctrica guardada se convierte en movimiento.

**Resolución explicada.**

**Paso 1 — La energía por coulomb.** Cada pedacito del aro aporta $\frac{dq}{4\pi\varepsilon_0r}$, y todos están igual de lejos: queda la carga total.

**Paso 2 — Antes y después.** La fuerza va cambiando en el camino, así que usar $F = ma$ sería complicado. Con la energía alcanza con mirar las dos puntas.

**Paso 3 — Números.** Distancia final, Pitágoras. La masa en kilos: 0,0075. El empujoncito inicial no cuenta.

</details>

</details>

**Respuesta:** $v = 29$ m/s.

</details>

---

### Ejercicio 3

Luz de 680 nm de longitud de onda incide sobre una doble rendija y produce un patrón de interferencia en el cual la franja brillante de tercer orden se encuentra a 38 mm de la franja central en una pantalla ubicada a 2,6 m de distancia de las rendijas. Determine la separación entre las rendijas.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Máximos.** $d\ \mathrm{sen}\ \theta = m\lambda$. Como $\dfrac yD = 0{,}015$, vale $\mathrm{sen}\ \theta \approx \dfrac yD$:

$$d\frac{y_3}{D} = 3\lambda$$

**Paso 2 — Separación.**

$$⭐\ d = \frac{3\lambda D}{y_3} = \frac{3\cdot680\times10^{-9}\cdot2{,}6}{38\times10^{-3}}\ \text m = 1{,}4\times10^{-4}\ \text m = 0{,}14\ \text{mm}$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.** Qué tan separadas están dos ranuras, sabiendo dónde cae la tercera franja brillante.

**La idea, desde cero.** Hay luz donde una onda caminó un número entero de longitudes de onda más que la otra. En la tercera franja, exactamente tres.

**Resolución explicada.**

**Paso 1 — La geometría.** El camino extra es $d\ \mathrm{sen}\ \theta$. La franja está a 38 mm y la pantalla a 2,6 m: el ángulo es de menos de un grado, y el seno es casi igual a la tangente.

**Paso 2 — Despejar.** Con todo en metros.

</details>

</details>

**Respuesta:** $d = 1{,}4\times10^{-4}$ m.

</details>

---

### Ejercicio 4

Una fuente v(t) = 0,95 V sen(754/s t) se conecta a un circuito RLC serie que tiene L = 22,0 mH, R = 23,2 kΩ y C = 0,42 μF. Calcule: **a)** la impedancia y el ángulo de fase; **b)** la potencia disipada en el circuito y **c)** la corriente y tensiones eficaces en cada elemento del circuito.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Ítem a.**

$$X_L = \omega L = 16{,}6\ \Omega, \qquad X_C = \frac{1}{\omega C} = 3158\ \Omega$$

$$⭐\ Z = \sqrt{R^2 + (X_L - X_C)^2} = 23{,}4\ \text k\Omega$$

$$⭐\ \varphi = \arctan\frac{X_L - X_C}{R} = -7{,}7°\quad\text{(capacitivo: la corriente adelanta)}$$

**Paso 2 — Ítem c, corriente.**

$$⭐\ I_{ef} = \frac{0{,}95/\sqrt2}{23400} = 2{,}9\times10^{-5}\ \text A = 29\ \mu\text A$$

**Paso 3 — Ítem b.**

$$⭐\ P = I_{ef}^2R = 1{,}9\times10^{-5}\ \text W = 19\ \mu\text W$$

**Paso 4 — Ítem c, tensiones.**

$$⭐\ V_R = 0{,}67\ \text V, \qquad V_C = 0{,}091\ \text V, \qquad V_L = 4{,}8\times10^{-4}\ \text V$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- **a)** El freno total y el desfasaje. **b)** La potencia. **c)** La corriente y la tensión de cada componente.

**La idea, desde cero.** El número delante del seno es el valor **máximo**; el eficaz es ese sobre $\sqrt2$. El número que multiplica al tiempo es la pulsación $\omega$, ya con el $2\pi$ incluido.

**Resolución explicada.**

**Paso 1 — Impedancia (a).** La resistencia es enorme comparada con las reactancias: domina. Por eso el ángulo es chico. Es negativo porque el capacitor le gana a la bobina.

**Paso 2 — Corriente (c).** Conviene calcularla antes que la potencia. Ohm con valores eficaces.

**Paso 3 — Potencia (b).** Solo la resistencia gasta. Da microwatts porque la fuente es muy chica y la resistencia muy grande.

**Paso 4 — Tensiones (c).** La misma corriente por el freno de cada uno. Control: $\sqrt{0{,}666^2 + 0{,}090^2} = 0{,}672$ V, que es $\frac{0{,}95}{\sqrt2}$ ✓.

</details>

</details>

**Respuesta:** a) $Z = 23{,}4$ kΩ, $\varphi = -7{,}7°$; b) 19 μW; c) $I = 29$ μA, $V_R = 0{,}67$ V, $V_C = 0{,}091$ V, $V_L = 4{,}8\times10^{-4}$ V.

</details>

---

### Ejercicio 5

Un alambre toma la forma mostrada en la figura 2, consistente en dos semicircunferencias conectadas por tramos de igual longitud. Una corriente I circula por el circuito en forma horaria. Determine la magnitud, dirección y sentido del campo magnético en el centro C.

![Semicircunferencia superior de radio R1 e inferior de radio R2, con centro común C, unidas por tramos rectos horizontales; corriente horaria](img/sin-fecha-1-ej5.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Tramos rectos.** Sus prolongaciones pasan por C: $d\vec\ell\parallel\hat r$ y no aportan.

**Paso 2 — Semicircunferencias.** Biot-Savart, con $d\vec\ell\perp\hat r$ y $r$ constante:

$$B = \frac{\mu_0I}{4\pi R^2}\cdot\pi R = \frac{\mu_0I}{4R}$$

**Paso 3 — Total.** Las dos recorridas en sentido horario: campo **entrante** en ambos casos. Con $\hat k$ saliente:

$$⭐\ \vec B = -\frac{\mu_0I}{4}\left(\frac{1}{R_1} + \frac{1}{R_2}\right)\hat k$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.** El campo en el centro de un circuito hecho con dos medios aros de distinto tamaño.

**La idea, desde cero.** Cada pedacito de cable con corriente crea un campito. Se divide el circuito en partes fáciles y se suman sus campos.

**Resolución explicada.**

**Paso 1 — Los rectos.** Un cable no crea campo en los puntos de su propia línea. Los dos apuntan al centro: cero.

**Paso 2 — Medio aro.** Todos los pedacitos están a la misma distancia y bien de costado. Se multiplica por el largo, media vuelta. El aro chico aporta más porque está más cerca.

**Paso 3 — El sentido.** Dedos de la derecha en el sentido del reloj: el pulgar entra en la hoja. La corriente gira igual en los dos, así que **se suman**. Si uno fuera recorrido al revés, se restarían.

</details>

</details>

**Respuesta:** $B = \dfrac{\mu_0I}{4}\left(\dfrac{1}{R_1} + \dfrac{1}{R_2}\right)$, perpendicular al plano y entrante.

</details>

---

Volver al [índice de finales](README.md).
