# Simulacro del 2º Parcial (sin fecha)

[Enunciado original (Word)](Aula%20Virtual/Simulacro%202do%20Parcial.doc) · Temas: fuerza entre hilos y sobre una carga, fem en una bobina con B(t), energía y longitud de un solenoide, espira circular vs. espira cuadrada, bobina real con capacitor para corregir el factor de potencia.

Cada ejercicio tiene un botón **Solución** con la respuesta y, adentro, un botón **Solución paso a paso** con la resolución corta (fórmulas y cuentas). Dentro de ese está **Solución paso a paso desde 0**, que traduce el enunciado, explica la teoría desde cero y deduce cada fórmula. No hay resolución oficial de este examen: las soluciones son propias.

Volver al [índice de parciales](README.md).

La condición mínima para aprobar es haber resuelto correctamente el 50% de los problemas.

---

### Ejercicio 1

Dos conductores rectilíneos muy largos se encuentran ubicados paralelos al eje z, y a una distancia D=15 cm entre sí. Por ellos circulan corrientes de igual valor I. Los conductores se atraen con una fuerza por unidad de longitud de 2,5 N/m.
**a)** Determinar si las corrientes son paralelas o antiparalelas. Justificar.
**b)** Calcular I.
**c)** En un dado instante, una carga q=2 μC con velocidad **v** = 7,5 x 10<sup>5</sup> m/s **j** se encuentra ubicada a la izquierda del primer conductor, a distancia d=8 cm. Determinar la fuerza neta ejercida sobre la carga q (en módulo, dirección y sentido).

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Paralelas o antiparalelas (ítem a).** El hilo 1 genera en el hilo 2 un campo $B_1 = \mu_0I/(2\pi D)$. La fuerza sobre un tramo $\ell$ del hilo 2 es $\vec F = I\vec\ell\times\vec B_1$. Con corrientes del **mismo sentido** esa fuerza apunta hacia el hilo 1. Como se atraen, las corrientes son **paralelas**.

**Paso 2 — Valor de I (ítem b).**

$$\frac{F}{\ell} = \frac{\mu_0I^2}{2\pi D} \quad\Rightarrow\quad I = \sqrt{\frac{2\pi D\ (F/\ell)}{\mu_0}} = \sqrt{\frac{0{,}15\cdot2{,}5}{2\times10^{-7}}}\ \text{A} = 1369\ \text{A}$$

**Paso 3 — Geometría (ítem c).** Los hilos están sobre el eje x: el hilo 1 en $x = 0$ y el hilo 2 en $x = D$, ambos con corriente en $+\hat k$. Como el sentido no está dado, se elige así; abajo se ve que no cambia el resultado. La carga está en $x = -d$, sobre el eje x.

**Paso 4 — Campo en la carga.** Para un hilo según $\hat k$, $\vec B = \dfrac{\mu_0I}{2\pi r}\hat\varphi$. En un punto a la izquierda del hilo ($-\hat x$ desde el hilo), $\hat\varphi = \hat k\times(-\hat x) = -\hat y$. Los dos hilos están a la derecha de la carga, así que los dos dan campo en $-\hat y$:

$$\vec B = -\frac{\mu_0I}{2\pi}\left(\frac1d + \frac{1}{d + D}\right)\hat y = -2\times10^{-7}\cdot1369\left(\frac{1}{0{,}08} + \frac{1}{0{,}23}\right)\ \text{T}\ \hat y = -4{,}61\ \text{mT}\ \hat y$$

**Paso 5 — Fuerza.** $\vec F = q\vec v\times\vec B$, con $\vec v \parallel \hat y$ y $\vec B \parallel \hat y$:

$$\vec F = q\ v\hat y\times(-B\hat y) = \vec 0$$

Si las dos corrientes fueran en $-\hat k$, $\vec B$ apuntaría en $+\hat y$ y la fuerza seguiría siendo nula, porque la velocidad es paralela al campo.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Dos hilos paralelos al eje $z$, separados 15 cm, con corrientes iguales $I$. Se atraen con 2,5 N por metro.
- **a)** Si las corrientes son paralelas o antiparalelas. **b)** $I$. **c)** La fuerza sobre una carga de 2 μC que está 8 cm a la izquierda del primer hilo, moviéndose en $\hat\jmath$ a $7{,}5\times10^5$ m/s.

**La idea, desde cero.** Cada hilo produce un campo que da vueltas a su alrededor, $B = \frac{\mu_0 I}{2\pi r}$. El otro hilo, con corriente, siente en ese campo la fuerza $\vec F = I\ \vec\ell\times\vec B$: corrientes del mismo sentido se atraen y opuestas se repelen. Una carga en movimiento siente $\vec F = q\ \vec v\times\vec B$, que es cero si la velocidad es paralela al campo.

**Resolución explicada.**

**Deducción de la fuerza entre hilos** (atajo: $\frac F\ell = \frac{\mu_0 I_1I_2}{2\pi D}$). El hilo 1 produce en el hilo 2 el campo $B_1 = \frac{\mu_0 I_1}{2\pi D}$ (Ampère), perpendicular al hilo 2. Sobre un tramo $\ell$, $F = I_2\ell B_1$, y dividiendo por $\ell$ sale el atajo.

**Paso 1 — Sentidos (ítem a).** Con las dos corrientes hacia $+\hat k$ y el hilo 2 a la derecha del 1: el campo del 1 en el hilo 2 es $\hat k\times\hat x = \hat y$, y la fuerza sobre el 2 es $I\hat k\times\hat y = -I\hat x$, hacia el hilo 1. Se atraen, así que las corrientes son **paralelas**.

**Paso 2 — I (ítem b).** Con $I_1 = I_2 = I$:

$$I = \sqrt{\frac{2\pi D\ (F/\ell)}{\mu_0}} = \sqrt{\frac{0{,}15\cdot2{,}5}{2\times10^{-7}}}\ \text{A} = 1369\ \text{A}$$

**Paso 3 — Campo donde está la carga.** Hilo 1 en $x = 0$, hilo 2 en $x = D$, carga en $x = -d$. Los dos hilos están a la derecha de la carga; con la corriente en $+\hat k$, el campo en un punto a la izquierda va en $\hat k\times(-\hat x) = -\hat y$:

$$\vec B = -2\times10^{-7}\cdot1369\left(\frac{1}{0{,}08} + \frac{1}{0{,}23}\right)\ \text{T}\ \hat y = -4{,}61\ \text{mT}\ \hat y$$

**Paso 4 — Fuerza (ítem c).** La velocidad va en $\hat y$ y el campo en $-\hat y$: son paralelos, y $\hat y\times\hat y = \vec0$. La fuerza es **nula**. Si las corrientes fueran las dos en $-\hat k$, el campo cambiaría de signo pero seguiría paralelo a $\vec v$.

</details>

</details>

**Respuesta:** a) Paralelas (se atraen); b) $I \approx 1369$ A; c) $\vec F = 0$, porque en la posición de la carga $\vec B$ ($\approx 4{,}61$ mT) es paralelo a $\vec v$ (ambos según $\hat j$)

</details>

---

### Ejercicio 2

Un alambre de longitud 5 m se enrolla para formar una bobina circular de área 2,21 x 10<sup>-3</sup> m<sup>2</sup>. La bobina es sumergida en un campo magnético perpendicular al plano que la contiene, y cuya intensidad varía en el tiempo según la ley:

B(t) = a t<sup>2</sup> + b t<sup>4</sup> [T],

donde a y b son coeficientes. Sabiendo que la resistencia de la bobina es de 5Ω, y que la corriente que circula por ella satisface I(t=1 s) = 0,3 A; I(t=2 s) = 0,05 A, determinar los valores de a y b.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Número de vueltas.** Con el área se obtiene el radio y la longitud de cada vuelta:

$$r = \sqrt{\frac{A}{\pi}} = \sqrt{\frac{2{,}21\times10^{-3}}{\pi}}\ \text{m} = 2{,}652\ \text{cm} \qquad 2\pi r = 16{,}66\ \text{cm}$$

$$N = \frac{5\ \text{m}}{0{,}1666\ \text{m}} = 30\ \text{vueltas}$$

**Paso 2 — Fem y corriente.** El flujo concatenado es $N\phi = NA\ B(t)$, así que

$$|\mathcal E| = NA\frac{dB}{dt} = NA\ (2at + 4bt^3) \qquad I(t) = \frac{NA}{R}(2at + 4bt^3)$$

con $NA = 30\cdot2{,}21\times10^{-3} = 0{,}0663$ m². Las dos corrientes se toman con el mismo signo, tal como están dadas.

**Paso 3 — Sistema de ecuaciones.**

$$t = 1\ \text{s}:\quad 2a + 4b = \frac{0{,}3\cdot5}{0{,}0663} = 22{,}62$$

$$t = 2\ \text{s}:\quad 4a + 32b = \frac{0{,}05\cdot5}{0{,}0663} = 3{,}771$$

**Paso 4 — Resolución.** Se multiplica la primera por 2 ($4a + 8b = 45{,}25$) y se resta a la segunda:

$$24b = 3{,}771 - 45{,}25 \quad\Rightarrow\quad b = -1{,}728\ \text{T/s}^4$$

$$a = \frac{22{,}62 - 4b}{2} = \frac{22{,}62 + 6{,}913}{2} = 14{,}77\ \text{T/s}^2$$

**Verificación.** $I(1) = \tfrac{0{,}0663}{5}(29{,}54 - 6{,}91) = 0{,}30$ A ✓ y $I(2) = \tfrac{0{,}0663}{5}(59{,}07 - 55{,}30) = 0{,}05$ A ✓.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Con 5 m de alambre se arma una bobina circular de área $2{,}21\times10^{-3}$ m². No dicen cuántas vueltas tiene: sale de la geometría.
- El campo es perpendicular a la bobina y cambia con el tiempo como $B(t) = at^2 + bt^4$. Resistencia de la bobina: 5 Ω.
- **Datos:** la corriente vale 0,3 A en $t = 1$ s y 0,05 A en $t = 2$ s.
- **Qué piden:** $a$ y $b$.
- **Plan:** calcular el número de vueltas, escribir la corriente $I(t)$ y plantear dos ecuaciones con dos incógnitas.

**La idea, desde cero.** **Ley de Faraday:** si cambia el campo magnético que atraviesa un circuito, aparece en el circuito una tensión (fem inducida) y, si el circuito está cerrado, circula corriente. No hace falta ninguna pila: así funcionan los generadores y los transformadores. Cuanto más rápido cambia el flujo, mayor es la fem. Una bobina de $N$ vueltas es como $N$ espiras en serie, así que la fem se multiplica por $N$.

**La idea, aplicada a este ejercicio.**

La bobina está quieta y el campo crece con el tiempo, como $at^2 + bt^4$. El flujo por cada vuelta es $B$ por el área, y hay $N$ vueltas. Al cambiar el flujo aparece una fem igual a la rapidez con que cambia, o sea la derivada de $NAB(t)$. Esa fem empuja corriente por la resistencia de 5 Ω, según la ley de Ohm. La derivada tiene a $a$ y a $b$, y la corriente es dato en dos instantes: quedan dos ecuaciones lineales con dos incógnitas.

**Paso 1 — Número de vueltas.** Cada vuelta es una circunferencia de área $A$: $r = \sqrt{A/\pi} = 2{,}652$ cm, perímetro $2\pi r = 0{,}1666$ m, $N = 5/0{,}1666 = 30$ vueltas. Entonces $NA = 0{,}0663$ m².

**Paso 2 — Flujo φ por vuelta.** El **flujo** mide cuánto campo atraviesa cada vuelta. El campo es uniforme y perpendicular a la bobina, así que la integral de superficie $\phi = \displaystyle\iint\vec B\cdot d\vec A$ se reduce a campo por área:

$$\phi(t) = B(t)\ A = A\ (at^2 + bt^4)$$

**Paso 3 — Fem.** Faraday: cada una de las $N$ vueltas aporta $\dfrac{d\phi}{dt}$ y se suman, como pilas en serie. $A$ es fija, así que se deriva solo el paréntesis:

$$\lvert\mathcal E\rvert = N\left\lvert\frac{d\phi}{dt}\right\rvert = NA\ (2at + 4bt^3)$$

**Paso 4 — Corriente.** Ley de Ohm, $I = \mathcal E/R$ (atajo: $I = \dfrac{NA}{R}\dfrac{dB}{dt}$):

$$I(t) = \frac{NA}{R}(2at + 4bt^3)$$

**Paso 5 — Sistema.**

$$t = 1:\ 2a + 4b = \frac{0{,}3\cdot5}{0{,}0663} = 22{,}62 \qquad t = 2:\ 4a + 32b = \frac{0{,}05\cdot5}{0{,}0663} = 3{,}771$$

Restando dos veces la primera a la segunda: $24b = -41{,}48$, así que $b = -1{,}73$ T/s⁴ y $a = 14{,}77$ T/s².

</details>

</details>

**Respuesta:** $N = 30$ vueltas; $a \approx 14{,}77$ T/s², $b \approx -1{,}73$ T/s⁴

</details>

---

### Ejercicio 3

Un solenoide muy largo de autoinducción L=8 x 10<sup>-6</sup> H transporta una corriente de 25 A.
**a)** Determinar la energía almacenada en el solenoide.
**b)** Sabiendo que el radio del solenoide es de 0,6 cm, y que la intensidad del campo magnético en su interior es B=7 x 10<sup>-4</sup> T, calcular la longitud del solenoide.
Dato: µ<sub>0</sub> = 4π x 10<sup>-7</sup> Tm/A.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Energía (ítem a).**

$$U = \tfrac12LI^2 = \tfrac12\cdot8\times10^{-6}\cdot25^2\ \text{J} = 2{,}5\times10^{-3}\ \text{J}$$

**Paso 2 — Densidad de energía (ítem b).** En el interior el campo es uniforme, con $u = \dfrac{B^2}{2\mu_0}$, y ocupa un volumen $\pi R^2\ell$:

$$U = \frac{B^2}{2\mu_0}\pi R^2\ell \quad\Rightarrow\quad \ell = \frac{2\mu_0U}{B^2\pi R^2}$$

**Paso 3 — Cálculo.** $\pi R^2 = \pi(0{,}006)^2 = 1{,}131\times10^{-4}$ m²:

$$\ell = \frac{2\cdot4\pi\times10^{-7}\cdot2{,}5\times10^{-3}}{(7\times10^{-4})^2\cdot1{,}131\times10^{-4}}\ \text{m} = 113{,}4\ \text{m}$$

**Verificación (con L y n).** $n = \dfrac{B}{\mu_0I} = 22{,}28$ m⁻¹, y $L = \mu_0n^2\pi R^2\ell$ da $\ell = 113{,}4$ m ✓.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Un solenoide largo con $L = 8\times10^{-6}$ H y 25 A.
- **a)** La energía que guarda. **b)** Su longitud, sabiendo que el radio es 0,6 cm y el campo adentro $7\times10^{-4}$ T.

**La idea, desde cero.** Para establecer la corriente en una bobina hay que vencer su fem autoinducida, y ese trabajo queda guardado en el campo magnético. Se puede escribir con la inductancia, $\tfrac12LI^2$, o con el campo: la energía por unidad de volumen es $\frac{B^2}{2\mu_0}$. Dentro de un solenoide largo el campo es uniforme y ocupa el volumen $\pi R^2\ell$; afuera es casi cero.

**Resolución explicada.**

**Deducción de la energía** (atajo: $U = \tfrac12LI^2$). Mientras la corriente sube de 0 a $I$, la fuente vence la fem $L\frac{di}{dt}$ con potencia $L\ i\frac{di}{dt}$. Integrando en el tiempo: $U = \int_0^IL\ i\ di = \tfrac12LI^2$.

**Deducción de la densidad** (atajo: $u = \frac{B^2}{2\mu_0}$). Para el solenoide, $L = \mu_0n^2\pi R^2\ell$ y $B = \mu_0nI$. Entonces $\tfrac12LI^2 = \tfrac12\mu_0n^2I^2\cdot\pi R^2\ell = \frac{(\mu_0nI)^2}{2\mu_0}\pi R^2\ell = \frac{B^2}{2\mu_0}\cdot\text{volumen}$.

**Paso 1 — Energía (ítem a).**

$$U = \tfrac12\cdot8\times10^{-6}\cdot25^2\ \text{J} = 2{,}5\times10^{-3}\ \text{J}$$

**Paso 2 — Longitud (ítem b).** Igualando con la forma del campo, $U = \frac{B^2}{2\mu_0}\pi R^2\ell$, y con $\pi R^2 = 1{,}131\times10^{-4}$ m²:

$$\ell = \frac{2\mu_0U}{B^2\pi R^2} = \frac{2\cdot4\pi\times10^{-7}\cdot2{,}5\times10^{-3}}{(7\times10^{-4})^2\cdot1{,}131\times10^{-4}}\ \text{m} = 113{,}4\ \text{m}$$

**Paso 3 — Control.** $n = \frac{B}{\mu_0I} = 22{,}28$ m⁻¹, y $\ell = \frac{L}{\mu_0n^2\pi R^2} = 113{,}4$ m ✓.

</details>

</details>

**Respuesta:** a) $U = 2{,}5$ mJ; b) $\ell \approx 113$ m

</details>

---

### Ejercicio 4

Una espira conductora circular de radio 2,5 cm transporta una corriente de 3 A. Una espira cuadrada de lado D transporta una corriente de 8 A.
**a)** Asigne un sentido de circulación a la corriente en la espira circular, y determine el valor del campo magnético (módulo, dirección y sentido) en su centro.
**b)** Calcular el valor de D para que en el centro de la espira cuadrada el campo magnético tenga una intensidad igual al triple de la intensidad del campo en el centro de la espira circular.
Dato: µ<sub>0</sub> = 4π x 10<sup>-7</sup> Tm/A.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Espira circular (ítem a).** Por Biot-Savart, en el centro $B = \dfrac{\mu_0I}{2R}$:

$$B_c = \frac{4\pi\times10^{-7}\cdot3}{2\cdot0{,}025}\ \text{T} = 7{,}54\times10^{-5}\ \text{T} = 75{,}4\ \mu\text{T}$$

Con corriente en **sentido antihorario** (vista desde arriba de la hoja), el campo en el centro es perpendicular al plano de la espira y **saliente**. Con sentido horario sería entrante.

**Paso 2 — Espira cuadrada.** Cada lado de longitud D está a $D/2$ del centro y ve sus extremos a 45°:

$$B_{lado} = \frac{\mu_0I}{4\pi(D/2)}\cdot2\mathrm{sen}\ 45^\circ = \frac{\sqrt2\ \mu_0I}{2\pi D} \qquad B_{cuad} = 4B_{lado} = \frac{2\sqrt2\ \mu_0I}{\pi D}$$

**Paso 3 — Condición (ítem b).** $B_{cuad} = 3B_c$:

$$D = \frac{2\sqrt2\ \mu_0I_{cuad}}{3\pi B_c} = \frac{2\sqrt2\cdot4\pi\times10^{-7}\cdot8}{3\pi\cdot7{,}54\times10^{-5}}\ \text{m} = 0{,}040\ \text{m}$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Una espira circular de radio 2,5 cm con 3 A, y una espira cuadrada de lado $D$ con 8 A.
- **a)** Elegir un sentido para la corriente de la circular y dar el campo en su centro (módulo, dirección y sentido). **b)** $D$ para que el campo en el centro de la cuadrada sea el triple.

**La idea, desde cero.** Por **Biot-Savart**, cada pedacito de cable aporta $d\vec B = \frac{\mu_0 I}{4\pi}\frac{d\vec l\times\hat r}{r^2}$. En el centro de una espira todos los aportes son perpendiculares al plano y van en el mismo sentido, dado por la mano derecha (los dedos siguen la corriente y el pulgar marca el campo). La cuadrada son cuatro tramos rectos iguales.

**Resolución explicada.**

**Deducción del campo de la circular** (atajo: $\frac{\mu_0 I}{2R}$). Cada elemento está a distancia $R$ y es perpendicular al radio: $B = \frac{\mu_0 I}{4\pi R^2}\oint dl = \frac{\mu_0 I}{4\pi R^2}\cdot2\pi R = \frac{\mu_0 I}{2R}$.

**Deducción del campo de la cuadrada** (atajo: $\frac{2\sqrt2\mu_0 I}{\pi D}$). Un tramo de largo $\ell$ visto desde su mediatriz a distancia $y$ da $\frac{\mu_0 I}{4\pi y}\frac{\ell}{\sqrt{(\ell/2)^2 + y^2}}$ (Biot-Savart con $x = y\tan u$). Con $\ell = D$ e $y = D/2$, la raíz vale $D/\sqrt2$, y cada lado da $\frac{\sqrt2\mu_0 I}{2\pi D}$. Por cuatro: $\frac{2\sqrt2\mu_0 I}{\pi D}$.

**Paso 1 — Circular (ítem a).**

$$B_c = \frac{4\pi\times10^{-7}\cdot3}{2\cdot0{,}025}\ \text{T} = 75{,}4\ \mu\text{T}$$

Con la corriente en sentido antihorario, perpendicular al plano y saliente.

**Paso 2 — Condición (ítem b).** $\frac{2\sqrt2\mu_0\cdot8}{\pi D} = 3B_c$:

$$D = \frac{2\sqrt2\cdot4\pi\times10^{-7}\cdot8}{3\pi\cdot7{,}54\times10^{-5}}\ \text{m} = 0{,}040\ \text{m} = 4{,}0\ \text{cm}$$

</details>

</details>

**Respuesta:** a) $B = 75{,}4\ \mu\text{T}$, perpendicular al plano (saliente si la corriente circula en sentido antihorario); b) $D \approx 4{,}0$ cm

</details>

---

### Ejercicio 5

Un generador de alterna de frecuencia 50 Hz se conecta con una bobina cuya resistencia interna no es despreciable. La lectura del amperímetro es de 5 A, la potencia es de 100 W y el factor de potencia es 0,6.
**a)** Determine la inductancia L de la bobina.
**b)** Se desea conectar un capacitor en serie con la bobina, de tal modo que el nuevo factor de potencia sea 0,9. Determine dos valores posibles de C.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Resistencia interna.** $P = I_{EF}^2R$, así que $R = \dfrac{100}{25}\ \Omega = 4\ \Omega$.

**Paso 2 — Impedancia y L (ítem a).**

$$Z = \frac{R}{\cos\varphi} = \frac{4}{0{,}6}\ \Omega = 6{,}667\ \Omega \qquad X_L = \sqrt{Z^2 - R^2} = 5{,}333\ \Omega$$

$$L = \frac{X_L}{2\pi f} = \frac{5{,}333}{100\pi}\ \text{H} = 16{,}98\ \text{mH}$$

**Paso 3 — Reactancia neta con factor 0,9 (ítem b).** R no cambia y la frecuencia tampoco:

$$Z' = \frac{R}{0{,}9} = 4{,}444\ \Omega \qquad |X_L - X_C| = \sqrt{Z'^2 - R^2} = 1{,}937\ \Omega$$

**Paso 4 — Las dos soluciones.**

- Circuito todavía inductivo: $X_C = X_L - 1{,}937 = 3{,}396\ \Omega$.
- Circuito capacitivo: $X_C = X_L + 1{,}937 = 7{,}271\ \Omega$.

$$C = \frac{1}{2\pi fX_C} \quad\Rightarrow\quad C_1 = \frac{1}{100\pi\cdot3{,}396}\ \text{F} = 937\ \mu\text{F} \qquad C_2 = \frac{1}{100\pi\cdot7{,}271}\ \text{F} = 438\ \mu\text{F}$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Una bobina con resistencia interna, conectada a un generador de 50 Hz.
- El amperímetro marca 5 A; la potencia (activa) es 100 W; el factor de potencia es 0,6.
- **a)** $L$ de la bobina.
- **b)** Qué capacitor agregar en serie para que el factor de potencia pase a 0,9. Hay dos respuestas.

**La idea, desde cero.** Una bobina real tiene resistencia (la del alambre), así que se modela como R y L en serie. Su **factor de potencia**, $\cos\varphi$, mide qué fracción de la potencia aparente se consume de verdad. Un factor bajo es malo para la red eléctrica.

Agregar un capacitor en serie compensa parte del efecto de la bobina y cambia el factor de potencia. El factor depende de **cuánto** se desbalancean bobina y capacitor, no de cuál de los dos gana. Por eso hay dos capacitores que dan el mismo factor: uno que compensa poco (sigue ganando la bobina) y otro que compensa de más (pasa a ganar el capacitor).

**La idea, aplicada a este ejercicio.**

La bobina sola es R y L en serie. Como solo R consume potencia, los 100 W con 5 A dicen cuánto vale R. El factor 0,6 dice qué fracción de $Z$ es $R$, y de ahí sale cuánto aporta la bobina ($X_L$).

En b), el capacitor en serie resta reactancia. Para llegar a factor 0,9 la reactancia neta tiene que valer 1,94 Ω en módulo, y da lo mismo que sea $+1{,}94$ o $-1{,}94$:

- $+1{,}94$: sigue mandando la bobina. El capacitor compensa poco: $X_C$ chica, o sea $C$ grande.
- $-1{,}94$: el capacitor compensa de más, con $C$ más chico.

"Bobina con resistencia interna" = R y L en serie.

**Deducción de lo que se usa.**

- *Potencia activa* (atajo: $P = I_{EF}^2R$). Es el promedio en un período de $v\ i$. Con $v = V_0\mathrm{sen}\ (\omega t)$, $i = I_0\mathrm{sen}\ (\omega t - \varphi)$ y $\mathrm{sen}\ a\ \mathrm{sen}\ b = \tfrac12[\cos(a - b) - \cos(a + b)]$:

$$P = \frac1T\int_0^Tv\ i\ dt = \frac{V_0I_0}{2}\cdot\frac1T\int_0^T\left[\cos\varphi - \cos(2\omega t - \varphi)\right]dt = \frac{V_0I_0}{2}\cos\varphi$$

(el segundo coseno promedia cero). Con $V_0 = ZI_0$, $\cos\varphi = R/Z$ e $I_{EF} = I_0/\sqrt2$ (el eficaz es $\sqrt{\tfrac1T\int i^2\ dt}$, y el promedio de $\mathrm{sen}^2$ es $\tfrac12$): $P = \tfrac12I_0^2R = I_{EF}^2R$.
- *Z a partir del factor de potencia* (atajo: $Z = R/\cos\varphi$). La parte real de $Z$ es $R = \lvert Z\rvert\cos\varphi$.
- *Reactancia* (atajo: $\lvert X\rvert = \sqrt{Z^2 - R^2}$). Es el módulo de $Z = R + jX$: $Z^2 = R^2 + X^2$.

#### Ítem a)

$R = P/I_{EF}^2 = 100/25 = 4\ \Omega$. $Z = R/\cos\varphi = 4/0{,}6 = 6{,}67\ \Omega$. $X_L = \sqrt{Z^2 - R^2} = 5{,}33\ \Omega$, y como $X_L = \omega L$, $L = 5{,}33/(100\pi) = 17{,}0$ mH.

#### Ítem b)

R y $X_L$ no cambian. Con factor 0,9: $Z' = 4/0{,}9 = 4{,}44\ \Omega$ y $X = \sqrt{Z'^2 - R^2} = 1{,}94\ \Omega$.

*Por qué hay dos soluciones.* $Z'^2 = R^2 + (X_L - X_C)^2$ depende de $(X_L - X_C)^2$, así que vale tanto $X_L - X_C = +X$ como $X_L - X_C = -X$. Despejando $X_C$ de cada una, y con $C = \dfrac{1}{\omega X_C}$:

$$X_C = 5{,}33 - 1{,}94 = 3{,}40\ \Omega \Rightarrow C_1 = \frac{1}{100\pi\cdot3{,}40}\ \text{F} = 937\ \mu\text{F}$$

$$X_C = 5{,}33 + 1{,}94 = 7{,}27\ \Omega \Rightarrow C_2 = \frac{1}{100\pi\cdot7{,}27}\ \text{F} = 438\ \mu\text{F}$$

</details>

</details>

**Respuesta:** a) $L \approx 17{,}0$ mH ($R = 4\ \Omega$); b) $C_1 \approx 937\ \mu\text{F}$ (queda inductivo) o $C_2 \approx 438\ \mu\text{F}$ (queda capacitivo)

</details>
