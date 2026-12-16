# Guía de ejercicios del 2º Parcial · Unidad 6: Inducción magnética (parte 2)

Ejercicios 36 a 44, y el 56 y el 58 (agregados en 2026, al final). [← Parte 1](guia-de-ejercicios-6-induccion.md) (ejercicios 27 a 35).

---

### Ejercicio 36

**Nivel:** 🟡 Práctica · **Fuente:** ejercicio propio · **Tipo de la guía de resolución:** [13. Autoinductancia e inductancia mutua de solenoides](guia-de-resolucion-6-induccion.md#13-autoinductancia-e-inductancia-mutua-de-solenoides)

Un solenoide largo de 50 cm, 4 cm de radio y 1000 vueltas tiene en su interior, con el mismo eje y el mismo largo, otro solenoide de 2 cm de radio y 400 vueltas.

a) Calcule la inductancia mutua entre ambos.

b) Si la corriente del solenoide exterior aumenta a razón de 100 A/s, ¿cuánto vale la fem inducida en el interior?

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

#### Ítem a)

**Paso 1 — Campo del solenoide exterior.** $N_2 = 1000$ vueltas en $\ell = 0{,}5$ m:

$$B_2 = \mu_0\frac{N_2}{\ell}I_2 = 4\pi\times10^{-7}\cdot\frac{1000}{0{,}5}\ I_2\ \text{T} = 2{,}51\times10^{-3}\ I_2\ \text{T}$$

**Paso 2 — Flujo φ en cada vuelta del interior.** El **flujo** mide cuánto campo atraviesa cada vuelta. El campo $B_2$ es uniforme y perpendicular a las vueltas del interior, y las atraviesa por su área, $\pi r_1^2 = \pi\cdot0{,}02^2 = 1{,}257\times10^{-3}$ m²:

$$\phi_1 = B_2\ \pi r_1^2 = 2{,}51\times10^{-3}\cdot1{,}257\times10^{-3}\ I_2\ \text{Wb} = 3{,}16\times10^{-6}\ I_2\ \text{Wb}$$

**Paso 3 — M.** Por definición, $N_1\phi_1 = MI_2$, con $N_1 = 400$:

$$M = \frac{N_1\phi_1}{I_2} = 400\cdot3{,}16\times10^{-6}\ \text{H} = 1{,}26\times10^{-3}\ \text{H} = 1{,}26\ \text{mH}$$

#### Ítem b)

**Paso 4 — Rapidez de cambio del flujo.** El flujo del Paso 2 es proporcional a $I_2$, que crece a 100 A/s:

$$\frac{d\phi_1}{dt} = 3{,}16\times10^{-6}\ \frac{dI_2}{dt} = 3{,}16\times10^{-6}\cdot100\ \tfrac{\text{Wb}}{\text{s}} = 3{,}16\times10^{-4}\ \tfrac{\text{Wb}}{\text{s}}$$

**Paso 5 — Fem.** Faraday en las $N_1 = 400$ vueltas del interior:

$$\lvert\mathcal E_1\rvert = N_1\frac{d\phi_1}{dt} = 400\cdot3{,}16\times10^{-4}\ \text{V} = 0{,}126\ \text{V}$$

Es lo mismo que $M\dfrac{dI_2}{dt} = 1{,}26\times10^{-3}\cdot100$ V.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Dos bobinas largas, una adentro de la otra.
- **a)** La inductancia mutua $M$: cuánto flujo produce una en la otra por cada ampere. **b)** La tensión que aparece en la de adentro cuando cambia la corriente de la de afuera.

**La idea, desde cero.** Un solenoide es un alambre enrollado en hélice sobre un cilindro. Con corriente, adentro produce un campo uniforme y paralelo al eje (como un imán), y afuera casi nada. Si hay dos bobinas, el campo de una atraviesa las vueltas de la otra. La **inductancia mutua** $M$ es la constante que relaciona la corriente de una con el flujo total en la otra:

$$N_1\phi_{1\leftarrow2} = M\ I_2$$

Si $I_2$ cambia, ese flujo cambia y, por Faraday, aparece una fem en la bobina 1: $\mathcal E_1 = -M\dfrac{dI_2}{dt}$. Así funciona un transformador.

**Deducción del campo del solenoide** (atajo: $B = \mu_0 nI$, con $n = N/\ell$). Ampère sobre un rectángulo con un lado de largo $\ell'$ adentro, paralelo al eje, y el lado opuesto afuera. Adentro $\vec B\parallel d\vec l$ y aporta $B\ell'$; afuera $B\approx0$; en los lados perpendiculares $\vec B\perp d\vec l$. El rectángulo encierra $n\ell'$ vueltas con corriente $I$ cada una:

$$\oint\vec B\cdot d\vec l = B\ell' = \mu_0 n\ell' I \quad\Rightarrow\quad B = \mu_0 nI$$

**Deducción de M** (atajo: $M = \dfrac{\mu_0 N_1N_2\pi r_1^2}{\ell}$). El campo del exterior, $B_2 = \mu_0\dfrac{N_2}{\ell}I_2$, llena todo su interior y atraviesa cada una de las $N_1$ vueltas del solenoide de adentro por su área $\pi r_1^2$ (el área del grande que queda afuera del chico no cuenta, porque no es parte de las vueltas del chico):

$$M = \frac{N_1\ B_2\ \pi r_1^2}{I_2} = \frac{N_1\cdot\mu_0\dfrac{N_2}{\ell}I_2\cdot\pi r_1^2}{I_2} = \frac{\mu_0 N_1N_2\pi r_1^2}{\ell}$$

Va siempre el radio **menor**.

#### Ítem a)

**Paso 1 — Campo del solenoide exterior.** $N_2 = 1000$ vueltas en $\ell = 0{,}5$ m:

$$B_2 = \mu_0\frac{N_2}{\ell}I_2 = 4\pi\times10^{-7}\cdot\frac{1000}{0{,}5}\ I_2\ \text{T} = 2{,}51\times10^{-3}\ I_2\ \text{T}$$

**Paso 2 — Flujo φ en cada vuelta del interior.** El **flujo** mide cuánto campo atraviesa cada vuelta. El campo $B_2$ es uniforme y perpendicular a las vueltas del interior, y las atraviesa por su área, $\pi r_1^2 = \pi\cdot0{,}02^2 = 1{,}257\times10^{-3}$ m²:

$$\phi_1 = B_2\ \pi r_1^2 = 2{,}51\times10^{-3}\cdot1{,}257\times10^{-3}\ I_2\ \text{Wb} = 3{,}16\times10^{-6}\ I_2\ \text{Wb}$$

**Paso 3 — M.** Por definición, $N_1\phi_1 = MI_2$, con $N_1 = 400$:

$$M = \frac{N_1\phi_1}{I_2} = 400\cdot3{,}16\times10^{-6}\ \text{H} = 1{,}26\times10^{-3}\ \text{H} = 1{,}26\ \text{mH}$$

#### Ítem b)

**Paso 4 — Rapidez de cambio del flujo.** El flujo del Paso 2 es proporcional a $I_2$, que crece a 100 A/s:

$$\frac{d\phi_1}{dt} = 3{,}16\times10^{-6}\ \frac{dI_2}{dt} = 3{,}16\times10^{-6}\cdot100\ \tfrac{\text{Wb}}{\text{s}} = 3{,}16\times10^{-4}\ \tfrac{\text{Wb}}{\text{s}}$$

**Paso 5 — Fem.** Faraday en las $N_1 = 400$ vueltas del interior:

$$\lvert\mathcal E_1\rvert = N_1\frac{d\phi_1}{dt} = 400\cdot3{,}16\times10^{-4}\ \text{V} = 0{,}126\ \text{V}$$

Es lo mismo que $M\dfrac{dI_2}{dt} = 1{,}26\times10^{-3}\cdot100$ V.

</details>

</details>

**Respuesta:** a) $M = 1{,}26$ mH; b) $\lvert\mathcal E\rvert = 0{,}126$ V.

</details>

---

### Ejercicio 37

**Nivel:** 🟡 Práctica · **Fuente:** ejercicio propio · **Tipo de la guía de resolución:** [14. Solenoide: campo, inductancia, energía y longitud](guia-de-resolucion-6-induccion.md#14-solenoide-campo-inductancia-energ%C3%ADa-y-longitud)

Un solenoide de 25 cm de largo y 1 cm de radio tiene 500 vueltas y lleva una corriente de 4 A.

a) Calcule su autoinductancia.

b) Calcule la energía magnética que guarda a partir de su autoinductancia.

c) Calcule el campo en su interior y verifique la energía usando la densidad de energía magnética (energía por unidad de volumen).

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

#### Ítem a)

**Paso 1 — L.**

$$L = \frac{4\pi\times10^{-7}\cdot500^2\cdot\pi\cdot0{,}01^2}{0{,}25}\ \text{H} = 3{,}95\times10^{-4}\ \text{H} = 0{,}395\ \text{mH}$$

#### Ítem b)

**Paso 2 — Energía.** $U = \tfrac12\cdot3{,}95\times10^{-4}\cdot4^2 = 3{,}16\times10^{-3}$ J = 3,16 mJ.

#### Ítem c)

**Paso 3 — Campo y control.** $n = 500/0{,}25 = 2000$ m⁻¹:

$$B = 4\pi\times10^{-7}\cdot2000\cdot4\ \text{T} = 0{,}0101\ \text{T} \qquad u = \frac{B^2}{2\mu_0} = 40{,}2\ \tfrac{\text{J}}{\text{m}^3}$$

Volumen: $\pi\cdot0{,}01^2\cdot0{,}25 = 7{,}85\times10^{-5}$ m³. $U = 40{,}2\cdot7{,}85\times10^{-5} = 3{,}16\times10^{-3}$ J ✓.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Una bobina larga con corriente.
- **a)** Su autoinductancia $L$. **b)** La energía guardada. **c)** La misma energía calculada de otra forma, a partir del campo.

**La idea, desde cero.** Una bobina con corriente produce un campo que atraviesa sus propias vueltas: tiene un flujo propio. Si la corriente cambia, ese flujo cambia y, por Faraday, aparece en la misma bobina una fem que se opone al cambio (**autoinducción**). La **autoinductancia** $L$ es el flujo propio total por cada ampere: $N\phi = LI$. Para hacer crecer la corriente hay que vencer esa oposición, y la energía que eso cuesta queda guardada en el campo magnético. Se recupera al apagar la corriente.

**Deducción del campo** (atajo: $B = \mu_0 nI$). Ampère con un rectángulo con un lado $\ell'$ adentro y el opuesto afuera: solo aporta el lado de adentro, $B\ell' = \mu_0 n\ell' I$.

**Deducción de L** (atajo: $L = \dfrac{\mu_0 N^2\pi r^2}{\ell}$). Cada vuelta tiene flujo $\phi = B\pi r^2$, con $B = \mu_0\dfrac N\ell I$:

$$L = \frac{N\phi}{I} = \frac{N\cdot\mu_0\dfrac N\ell I\cdot\pi r^2}{I} = \frac{\mu_0 N^2\pi r^2}{\ell}$$

**Deducción de la energía** (atajo: $U = \tfrac12LI^2$). Mientras la corriente crece, la fuente tiene que vencer la fem autoinducida, de módulo $L\dfrac{di}{dt}$. La potencia que entrega es tensión por corriente, $L\dfrac{di}{dt}i$, y la energía es su integral en el tiempo. Cambiando la variable a $i$ (de 0 a $I$):

$$U = \int L\ i\ \frac{di}{dt}\ dt = \int_0^IL\ i\ di = \tfrac12LI^2$$

**Deducción de la densidad** (atajo: $u = \dfrac{B^2}{2\mu_0}$). Reemplazando $L$ y despejando con $B = \mu_0\dfrac N\ell I$:

$$U = \tfrac12\cdot\frac{\mu_0N^2\pi r^2}{\ell}I^2 = \frac{(\mu_0 NI/\ell)^2}{2\mu_0}\cdot\pi r^2\ell = \frac{B^2}{2\mu_0}\cdot\text{volumen}$$

La energía está repartida en el volumen interior, con $\dfrac{B^2}{2\mu_0}$ joules por metro cúbico.

#### Ítem a)

**Paso 1 — L.**

$$L = \frac{4\pi\times10^{-7}\cdot500^2\cdot\pi\cdot0{,}01^2}{0{,}25}\ \text{H} = 3{,}95\times10^{-4}\ \text{H} = 0{,}395\ \text{mH}$$

#### Ítem b)

**Paso 2 — Energía.** $U = \tfrac12\cdot3{,}95\times10^{-4}\cdot4^2 = 3{,}16\times10^{-3}$ J = 3,16 mJ.

#### Ítem c)

**Paso 3 — Campo y control.** $n = 500/0{,}25 = 2000$ m⁻¹:

$$B = 4\pi\times10^{-7}\cdot2000\cdot4\ \text{T} = 0{,}0101\ \text{T} \qquad u = \frac{B^2}{2\mu_0} = 40{,}2\ \tfrac{\text{J}}{\text{m}^3}$$

Volumen: $\pi\cdot0{,}01^2\cdot0{,}25 = 7{,}85\times10^{-5}$ m³. $U = 40{,}2\cdot7{,}85\times10^{-5} = 3{,}16\times10^{-3}$ J ✓.

</details>

</details>

**Respuesta:** a) $L = 0{,}395$ mH; b) $U = 3{,}16$ mJ; c) $B = 0{,}0101$ T, y $\dfrac{B^2}{2\mu_0}\cdot\text{vol} = 3{,}16$ mJ ✓.

</details>

---

### Ejercicio 38

**Nivel:** 🔴 Parcial · **Fuente:** [Simulacro del 2º Parcial (sin fecha), Ej. 2](simulacro-2do-parcial.md#ejercicio-2) (enunciado textual) · **Tipo de la guía de resolución:** [8. Bobina en un campo que varía con el tiempo](guia-de-resolucion-6-induccion.md#8-bobina-en-un-campo-que-var%C3%ADa-con-el-tiempo)

**Probabilidad de que aparezca uno parecido:** ≈ 5 % · el tipo 8 apareció solo en el simulacro ([cómo se calcula](guia-de-ejercicios.md#composición-de-los-parciales)).

Un alambre de longitud 5 m se enrolla para formar una bobina circular de área 2,21 x 10<sup>-3</sup> m<sup>2</sup>. La bobina es sumergida en un campo magnético perpendicular al plano que la contiene, y cuya intensidad varía en el tiempo según la ley:

B(t) = a t<sup>2</sup> + b t<sup>4</sup> [T],

donde a y b son coeficientes. Sabiendo que la resistencia de la bobina es de 5Ω, y que la corriente que circula por ella satisface I(t=1 s) = 0,3 A; I(t=2 s) = 0,05 A, determinar los valores de a y b.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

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

**Respuesta:** $a = 14{,}77$ T/s² y $b = -1{,}73$ T/s⁴.

</details>

---

### Ejercicio 39

**Nivel:** 🔴 Parcial · **Fuente:** [2º Recuperatorio del 2º Parcial — 19/02/2021, Ej. 3](2021-02-19-2do-recuperatorio-2do-parcial.md#ejercicio-3) (enunciado textual) · **Tipo de la guía de resolución:** [9. Espira junto a un hilo: flujo con integral](guia-de-resolucion-6-induccion.md#9-espira-junto-a-un-hilo-flujo-con-integral)

**Probabilidad de que aparezca uno parecido:** ≈ 10 % · el tipo 9 apareció en 2 de los 12 exámenes, la última vez el 25/11/2021 ([cómo se calcula](guia-de-ejercicios.md#composición-de-los-parciales)).

En la figura el hilo es muy largo, y la corriente por el mismo varía en el tiempo según la ley I(t) = I<sub>0</sub> sen (ωt). **a)** Determine la fem inducida en la espira. **b)** Suponga ahora que la corriente en el hilo se mantiene constante en el tiempo con valor I<sub>0</sub>, y que la espira parte de la posición inicial anterior y se aleja del hilo con velocidad constante de módulo 5 cm/s. Determinar la fem inducida en la espira. **c)** Suponga que la espira es conductora, con resistencia 3Ω. Determinar, para el caso del ítem anterior, la corriente inducida en la espira, indicando el sentido de circulación. **Datos:** L<sub>1</sub>=12 cm, L<sub>2</sub>=20 cm, L<sub>3</sub>=15 cm, I<sub>0</sub>=3 A, ω=5π 1/s, μ<sub>0</sub>=4π x 10<sup>-7</sup> Tm/A.

![Figura del ejercicio 3](img/2021-02-19-ej3.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Flujo φ** (atajo: $\phi = \dfrac{\mu_0 Ic}{2\pi}\ln\dfrac{x_2}{x_1}$). El **flujo** mide cuánto campo atraviesa la superficie de la espira: si el campo fuera uniforme y perpendicular, sería campo por área. El campo del hilo a distancia $x$ es $B(x) = \dfrac{\mu_0 I}{2\pi x}$ (Ampère sobre una circunferencia de radio $x$: $B\cdot2\pi x = \mu_0 I$) y es perpendicular al plano de la espira. No es uniforme, pero es constante a lo largo de cada franja paralela al hilo. Se toma como elemento de área una franja de largo $L_3$ y ancho $dx$, $dA = L_3\ dx$, y la integral de superficie queda simple:

$$\phi = \iint\vec B\cdot d\vec A = \int_{L_1}^{L_2}\frac{\mu_0 I}{2\pi x}\ L_3\ dx = \frac{\mu_0 IL_3}{2\pi}\ln\frac{L_2}{L_1}$$

#### Ítem a)

**Paso 2 — Flujo en función del tiempo.** La espira está quieta, así que solo varía $I(t) = I_0\ \mathrm{sen}\ (\omega t)$:

$$\phi(t) = \frac{\mu_0L_3}{2\pi}\ln\frac{L_2}{L_1}\ I_0\ \mathrm{sen}\ (\omega t) = 2\times10^{-7}\cdot0{,}15\cdot\ln\frac{20}{12}\cdot3\ \mathrm{sen}\ (5\pi t)\ \text{Wb} = 4{,}6\times10^{-8}\ \mathrm{sen}\ (5\pi t)\ \text{Wb}$$

**Paso 3 — Fem.** Faraday, $\lvert\mathcal E\rvert = \left\lvert\dfrac{d\phi}{dt}\right\rvert$, con la geometría fija y $\dfrac{dI}{dt} = I_0\omega\cos(\omega t)$:

$$\lvert\mathcal E\rvert = \frac{\mu_0L_3}{2\pi}\ln\frac{L_2}{L_1}\ I_0\omega\cos(\omega t) = 2\times10^{-7}\cdot0{,}15\cdot0{,}511\cdot3\cdot5\pi\cos(5\pi t)\ \text{V} = 7{,}2\times10^{-7}\cos(5\pi t)\ \text{V}$$

#### Ítem b)

**Paso 4 — Flujo y fem con la espira en movimiento.** Ahora $I = I_0$ fija y se mueve la espira. Con $b = L_2 - L_1 = 0{,}08$ m y $x(t) = L_1 + vt$ (posición del lado cercano), el flujo es la misma integral del Paso 1, entre $x$ y $x + b$. Por Faraday, la fem es su derivada, que se saca con la regla de la cadena, usando $\dfrac{d}{dt}\ln\dfrac{x + b}{x} = \left(\dfrac{1}{x + b} - \dfrac1x\right)\dfrac{dx}{dt}$:

$$\phi = \frac{\mu_0 I_0L_3}{2\pi}\ln\frac{x + b}{x} \quad\Rightarrow\quad \lvert\mathcal E\rvert = \frac{\mu_0 I_0L_3}{2\pi}\left(\frac{1}{x} - \frac{1}{x + b}\right)v = \frac{\mu_0 I_0L_3}{2\pi}\ \frac{bv}{x(x + b)}$$

En $t = 0$: $\lvert\mathcal E\rvert = 2\times10^{-7}\cdot3\cdot0{,}15\cdot\dfrac{0{,}08\cdot0{,}05}{0{,}12\cdot0{,}20}\ \text{V} = 1{,}5\times10^{-8}$ V.

#### Ítem c)

**Paso 5 — Corriente y sentido.** $I = \mathcal E/R = 5\times10^{-9}$ A. Sentido: a la derecha del hilo (corriente hacia arriba) el campo es entrante; al alejarse, el flujo entrante disminuye; la corriente inducida lo refuerza → **horario**.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Hilo vertical. A su derecha, en el mismo plano, una espira rectangular. Su lado cercano está a $L_1 = 12$ cm del hilo, el lejano a $L_2 = 20$ cm, y los lados paralelos al hilo miden $L_3 = 15$ cm.
- **a)** La corriente del hilo oscila, $I(t) = 3\ \mathrm{sen}\ (5\pi t)$, y la espira está quieta: fem en la espira.
- **b)** La corriente es fija, 3 A, pero la espira se aleja del hilo a 5 cm/s: fem en el instante inicial.
- **c)** Para el caso b), con una espira de 3 Ω: corriente y su sentido (horario o antihorario).

**La idea, desde cero.** Igual que en el tipo anterior, un flujo que cambia induce una fem. La diferencia es que el campo del hilo no es el mismo en toda la espira: es más fuerte cerca del hilo. Por eso el flujo no es "$B$ por el área" sino una integral. El flujo puede cambiar de dos formas:

- cambia la corriente del hilo, y con ella el campo;
- la espira se aleja del hilo y pasa a una zona de campo más débil.

**La idea, aplicada a este ejercicio.**

El hilo produce a su derecha un campo entrante, más fuerte cerca del hilo (a 12 cm) que lejos (a 20 cm). Para el flujo se corta la espira en franjas verticales muy finas, en cada una de las cuales el campo es parejo. Sumar (integrar) las franjas da un logaritmo.

- **a)** Si la corriente oscila, el campo y el flujo oscilan con ella, y la fem es la derivada.
- **b)** Si la espira se aleja, pasa a zonas de campo más débil, el flujo baja y también hay fem.
- **c)** Lenz: el flujo entrante baja, así que la corriente inducida trata de "reponerlo" generando campo entrante dentro de la espira. Eso es sentido horario.

La espira va de $x = L_1$ a $x = L_2$, con lado paralelo $L_3$.

**Paso 1 — Flujo φ** (atajo: $\phi = \dfrac{\mu_0 Ic}{2\pi}\ln\dfrac{x_2}{x_1}$). El **flujo** mide cuánto campo atraviesa la superficie de la espira: si el campo fuera uniforme y perpendicular, sería campo por área. El campo del hilo a distancia $x$ es $B(x) = \dfrac{\mu_0 I}{2\pi x}$ (Ampère sobre una circunferencia de radio $x$: $B\cdot2\pi x = \mu_0 I$) y es perpendicular al plano de la espira. No es uniforme, pero es constante a lo largo de cada franja paralela al hilo. Se toma como elemento de área una franja de largo $L_3$ y ancho $dx$, $dA = L_3\ dx$, y la integral de superficie queda simple:

$$\phi = \iint\vec B\cdot d\vec A = \int_{L_1}^{L_2}\frac{\mu_0 I}{2\pi x}\ L_3\ dx = \frac{\mu_0 IL_3}{2\pi}\ln\frac{L_2}{L_1}$$

#### Ítem a)

**Paso 2 — Flujo en función del tiempo.** La espira está quieta, así que solo varía $I(t) = I_0\ \mathrm{sen}\ (\omega t)$:

$$\phi(t) = \frac{\mu_0L_3}{2\pi}\ln\frac{L_2}{L_1}\ I_0\ \mathrm{sen}\ (\omega t) = 2\times10^{-7}\cdot0{,}15\cdot\ln\frac{20}{12}\cdot3\ \mathrm{sen}\ (5\pi t)\ \text{Wb} = 4{,}6\times10^{-8}\ \mathrm{sen}\ (5\pi t)\ \text{Wb}$$

**Paso 3 — Fem.** Faraday, $\lvert\mathcal E\rvert = \left\lvert\dfrac{d\phi}{dt}\right\rvert$, con la geometría fija y $\dfrac{dI}{dt} = I_0\omega\cos(\omega t)$:

$$\lvert\mathcal E\rvert = \frac{\mu_0L_3}{2\pi}\ln\frac{L_2}{L_1}\ I_0\omega\cos(\omega t) = 2\times10^{-7}\cdot0{,}15\cdot0{,}511\cdot3\cdot5\pi\cos(5\pi t)\ \text{V} = 7{,}2\times10^{-7}\cos(5\pi t)\ \text{V}$$

#### Ítem b)

**Paso 4 — Flujo y fem con la espira en movimiento.** Ahora $I = I_0$ fija y se mueve la espira. Con $b = L_2 - L_1 = 0{,}08$ m y $x(t) = L_1 + vt$ (posición del lado cercano), el flujo es la misma integral del Paso 1, entre $x$ y $x + b$. Por Faraday, la fem es su derivada, que se saca con la regla de la cadena, usando $\dfrac{d}{dt}\ln\dfrac{x + b}{x} = \left(\dfrac{1}{x + b} - \dfrac1x\right)\dfrac{dx}{dt}$:

$$\phi = \frac{\mu_0 I_0L_3}{2\pi}\ln\frac{x + b}{x} \quad\Rightarrow\quad \lvert\mathcal E\rvert = \frac{\mu_0 I_0L_3}{2\pi}\left(\frac{1}{x} - \frac{1}{x + b}\right)v = \frac{\mu_0 I_0L_3}{2\pi}\ \frac{bv}{x(x + b)}$$

En $t = 0$: $\lvert\mathcal E\rvert = 2\times10^{-7}\cdot3\cdot0{,}15\cdot\dfrac{0{,}08\cdot0{,}05}{0{,}12\cdot0{,}20}\ \text{V} = 1{,}5\times10^{-8}$ V.

#### Ítem c)

**Paso 5 — Corriente y sentido.** $I = \mathcal E/R = 5\times10^{-9}$ A. Sentido: a la derecha del hilo (corriente hacia arriba) el campo es entrante; al alejarse, el flujo entrante disminuye; la corriente inducida lo refuerza → **horario**.

</details>

</details>

**Respuesta:** a) $\lvert\mathcal E\rvert = 7{,}2\times10^{-7}\cos(5\pi t)$ V; b) $\lvert\mathcal E\rvert = 1{,}5\times10^{-8}$ V; c) $I = 5\times10^{-9}$ A, en sentido horario.

</details>

---

### Ejercicio 40

**Nivel:** 🔴 Parcial · **Fuente:** [2º Parcial — 03/12/2020, Ej. 3](2020-12-03-2do-parcial.md#ejercicio-3) (enunciado textual) · **Tipo de la guía de resolución:** [10. Barra sobre rieles](guia-de-resolucion-6-induccion.md#10-barra-sobre-rieles)

**Probabilidad de que aparezca uno parecido:** ≈ 30 % · el tipo 10 apareció en 3 de los 12 exámenes, la última vez el 26/11/2026 ([cómo se calcula](guia-de-ejercicios.md#composición-de-los-parciales)).

La barra de longitud L=11 cm se desplaza con velocidad constante hacia la izquierda y de módulo 15 m/s, sobre rieles conductores, en presencia de un campo magnético entrante y uniforme de módulo B=3 T. No hay rozamiento. Determine: **a)** Valor y sentido de circulación de la corriente inducida, y **b)** Módulo, dirección y sentido de la fuerza magnética y de la fuerza del agente externo que actúan sobre la barra. R<sub>1</sub>=5Ω, R<sub>2</sub>=2Ω, R<sub>3</sub>=6Ω.

![Figura del ejercicio 3](img/2020-12-03-ej3.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

#### Ítem a)

**Paso 1 — Flujo φ.** El **flujo** mide cuánto campo atraviesa la superficie encerrada por el circuito; con un campo uniforme y perpendicular es campo por área. El circuito es el rectángulo formado por los rieles, la barra y el tramo con resistencias. Si $x$ es la distancia de la barra a ese tramo, el área es $\ell x$:

$$\phi = B\ell x = 3\cdot0{,}11\cdot x = 0{,}33\ x\ \text{Wb}\quad(x\text{ en metros})$$

La barra va hacia la izquierda, hacia las resistencias: $x$ disminuye a razón de $\left\lvert\dfrac{dx}{dt}\right\rvert = v = 15$ m/s.

**Paso 2 — Fem.** Faraday. $B$ y $\ell$ son fijos, así que derivar el flujo es derivar $x$ (atajo: $\mathcal E = B\ell v$):

$$\lvert\mathcal E\rvert = \left\lvert\frac{d\phi}{dt}\right\rvert = B\ell\left\lvert\frac{dx}{dt}\right\rvert = B\ell v = 3\cdot0{,}11\cdot15\ \text{V} = 4{,}95\ \text{V}$$

**Paso 3 — Corriente.** Las tres resistencias están en paralelo entre los rieles (las tres tienen la tensión $\mathcal E$ y las corrientes se suman, así que $\dfrac{1}{R_{eq}} = \sum\dfrac{1}{R_i}$):

$$R_{eq} = \left(\frac15 + \frac12 + \frac16\right)^{-1}\ \Omega = 1{,}154\ \Omega \qquad I = \frac{4{,}95}{1{,}154}\ \text{A} = 4{,}29\ \text{A}$$

**Paso 4 — Sentido.** La barra va hacia la izquierda, el área encerrada se achica y el flujo entrante disminuye. La corriente inducida lo refuerza → **horaria** (en la barra, hacia abajo). Comprobación: $\vec v\times\vec B = (-\hat x)\times(-\hat z) = -\hat y$, hacia abajo ✓.

#### Ítem b)

**Paso 5 — Fuerza.** $\vec F = I\vec\ell\times\vec B$, con $\vec\ell = -\ell\hat y$ (en el sentido de la corriente):

$$\vec F_M = I\vec\ell\times\vec B = 4{,}29\cdot0{,}11\cdot3\ \big((-\hat y)\times(-\hat z)\big)\ \text{N} = 1{,}42\ \text{N}\ \hat x$$

Hacia la derecha: frena la barra. El agente externo hace $1{,}42$ N hacia la izquierda.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Barra de 11 cm que se mueve hacia la izquierda a 15 m/s.
- Campo entrante de 3 T.
- Tres resistencias (5, 2 y 6 Ω) conectan los rieles.
- **a)** Corriente inducida: valor y sentido.
- **b)** Fuerza magnética sobre la barra, y fuerza que tiene que hacer el agente externo para mantener la velocidad constante. Las dos con módulo, dirección y sentido.

**La idea, desde cero.** Hay dos rieles metálicos paralelos, unidos en un extremo por resistencias, y una barra metálica apoyada sobre ellos que se desliza. Rieles, barra y resistencias forman un circuito cerrado cuya área cambia cuando se mueve la barra. Con un campo magnético perpendicular, el flujo cambia y se induce una fem: la barra funciona como una pila y circula corriente.

Además, la barra con corriente está dentro de un campo magnético, así que siente una fuerza, y esa fuerza siempre se opone al movimiento (es la ley de Lenz). Para mantener la velocidad constante, alguien (el "agente externo") tiene que empujar la barra con una fuerza igual y opuesta.

**La idea, aplicada a este ejercicio.**

Rieles, barra y resistencias forman un rectángulo. La barra va hacia la izquierda y el área encerrada se achica, así que el flujo del campo entrante baja y aparece la fem $B\ell v$. La barra hace de pila. Lo que conecta sus extremos son las tres resistencias, las tres entre los mismos dos rieles, o sea en paralelo.

La corriente que circula por la barra está dentro del campo, así que recibe una fuerza, y esa fuerza la frena: apunta hacia la derecha. Como la barra va a velocidad constante, la fuerza total sobre ella es cero, así que el agente externo empuja con la misma fuerza hacia la izquierda.

#### Ítem a)

**Paso 1 — Flujo φ.** El **flujo** mide cuánto campo atraviesa la superficie encerrada por el circuito; con un campo uniforme y perpendicular es campo por área. El circuito es el rectángulo formado por los rieles, la barra y el tramo con resistencias. Si $x$ es la distancia de la barra a ese tramo, el área es $\ell x$:

$$\phi = B\ell x = 3\cdot0{,}11\cdot x = 0{,}33\ x\ \text{Wb}\quad(x\text{ en metros})$$

La barra va hacia la izquierda, hacia las resistencias: $x$ disminuye a razón de $\left\lvert\dfrac{dx}{dt}\right\rvert = v = 15$ m/s.

**Paso 2 — Fem.** Faraday. $B$ y $\ell$ son fijos, así que derivar el flujo es derivar $x$ (atajo: $\mathcal E = B\ell v$):

$$\lvert\mathcal E\rvert = \left\lvert\frac{d\phi}{dt}\right\rvert = B\ell\left\lvert\frac{dx}{dt}\right\rvert = B\ell v = 3\cdot0{,}11\cdot15\ \text{V} = 4{,}95\ \text{V}$$

**Paso 3 — Corriente.** Las tres resistencias están en paralelo entre los rieles (las tres tienen la tensión $\mathcal E$ y las corrientes se suman, así que $\dfrac{1}{R_{eq}} = \sum\dfrac{1}{R_i}$):

$$R_{eq} = \left(\frac15 + \frac12 + \frac16\right)^{-1}\ \Omega = 1{,}154\ \Omega \qquad I = \frac{4{,}95}{1{,}154}\ \text{A} = 4{,}29\ \text{A}$$

**Paso 4 — Sentido.** La barra va hacia la izquierda, el área encerrada se achica y el flujo entrante disminuye. La corriente inducida lo refuerza → **horaria** (en la barra, hacia abajo). Comprobación: $\vec v\times\vec B = (-\hat x)\times(-\hat z) = -\hat y$, hacia abajo ✓.

#### Ítem b)

*Deducción de la fuerza sobre la barra* (atajo: $\vec F = I\vec\ell\times\vec B$). Se integra $d\vec F = I\ d\vec l\times\vec B$ a lo largo de la barra. Como $I$ y $\vec B$ son constantes, salen de la integral y queda $\displaystyle\int d\vec l = \vec\ell$, el vector que va de un extremo al otro en el sentido de la corriente. Acá $\vec\ell = -\ell\hat y$:

$$\vec F_M = I\vec\ell\times\vec B = 4{,}29\cdot0{,}11\cdot3\ \big((-\hat y)\times(-\hat z)\big)\ \text{N} = 1{,}42\ \text{N}\ \hat x$$

Hacia la derecha: frena la barra. El agente externo hace $1{,}42$ N hacia la izquierda.

</details>

</details>

**Respuesta:** a) $\mathcal E = 4{,}95$ V e $I = 4{,}29$ A, en sentido horario (hacia abajo en la barra); b) $\vec F_M = 1{,}42$ N hacia la derecha (frena), y el agente externo hace 1,42 N hacia la izquierda.

</details>

---

### Ejercicio 41

**Nivel:** 🔴 Parcial · **Fuente:** [1er Recuperatorio del 2º Parcial — 12/12/2024, Ej. 4](2024-12-12-1er-recuperatorio-2do-parcial.md#ejercicio-4) (enunciado textual) · **Tipo de la guía de resolución:** [11. Barra que se mueve junto a un hilo](guia-de-resolucion-6-induccion.md#11-barra-que-se-mueve-junto-a-un-hilo)

**Probabilidad de que aparezca uno parecido:** ≈ 20 % · el tipo 11 apareció en 2 de los 12 exámenes, la última vez el 12/12/2024 ([cómo se calcula](guia-de-ejercicios.md#composición-de-los-parciales)).

Un hilo muy largo transporta una corriente I=3A. Una barra conductora de longitud l=10 cm se mueve en dirección paralela al hilo, con velocidad de módulo 20 m/s y de sentido opuesto al de circulación de la corriente. La distancia entre el hilo y el extremo más próximo de la barra es d=5 cm. Determinar la diferencia de potencial inducida entre los extremos de la barra. Justificar cuál se halla a mayor potencial.

![Figura del ejercicio 4](img/2024-12-12-ej4.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Flujo φ a través de lo barrido.** El campo del hilo a distancia $r$ es $B = \dfrac{\mu_0 I}{2\pi r}$ (Ampère: $B\cdot2\pi r = \mu_0 I$), perpendicular al plano. En un tiempo $t$ la barra baja $vt$ y barre un rectángulo que va de $r = d$ a $r = d + \ell$ y tiene alto $vt$. El campo no es uniforme, así que se corta el rectángulo en tiras paralelas al hilo, de ancho $dr$ y alto $vt$; en cada tira $B$ es parejo y el flujo es $B\ (vt\ dr)$. Sumando:

$$\phi(t) = \int_d^{d + \ell}\frac{\mu_0 I}{2\pi r}\ vt\ dr = \frac{\mu_0 I\ vt}{2\pi}\ln\frac{d + \ell}{d}$$

**Paso 2 — Fem.** En $\phi(t)$ lo único que depende del tiempo es $t$ (atajo: $\mathcal E = \dfrac{\mu_0 Iv}{2\pi}\ln\dfrac{d + \ell}{d}$):

$$\mathcal E = \frac{d\phi}{dt} = \frac{\mu_0 Iv}{2\pi}\ln\frac{d + \ell}{d} = 2\times10^{-7}\cdot3\cdot20\cdot\ln\frac{15}{5}\ \text{V} = 13{,}2\ \mu\text{V}$$

(Lo mismo da la fem de movimiento: sobre cada carga de la barra actúa $q\ \vec v\times\vec B$, que equivale a un campo eléctrico $\vec v\times\vec B$ de módulo $vB$ a lo largo de la barra, y $\displaystyle\int_d^{d + \ell}\frac{\mu_0 Iv}{2\pi r}\ dr$ da el mismo logaritmo ✓.)

**Paso 3 — Polaridad.** Hilo con corriente hacia arriba, barra a su derecha → $\vec B = -B\hat z$. La barra va hacia abajo: $\vec v\times\vec B = (-\hat y)\times(-\hat z) = \hat x$. Las cargas positivas se van al extremo **más lejano del hilo**, que queda a mayor potencial.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Hilo con 3 A.
- Barra de 10 cm perpendicular al hilo, con su extremo más cercano a 5 cm.
- La barra se mueve paralela al hilo a 20 m/s, en sentido contrario al de la corriente.
- **Qué piden:** la diferencia de potencial entre los extremos de la barra, y cuál de los dos está a mayor potencial.

**La idea, desde cero.** Una barra metálica se mueve dentro de un campo magnético. Sus electrones libres se mueven con ella, así que sienten la fuerza $q\ \vec v\times\vec B$, que los empuja a lo largo de la barra. Se acumula carga negativa en un extremo y queda carga positiva en el otro: aparece una diferencia de potencial entre los extremos, como en una pila. No circula corriente porque no hay circuito cerrado.

Como el campo del hilo es más fuerte cerca del hilo, cada pedazo de barra empuja a las cargas con distinta intensidad. Por eso hay que integrar a lo largo de la barra.

**La idea, aplicada a este ejercicio.**

La barra está a la derecha del hilo, dentro de su campo entrante, y baja, en contra de la corriente. Sus cargas bajan con ella, y la fuerza $q\ \vec v\times\vec B$ las empuja a lo largo de la barra: a las positivas, alejándolas del hilo. Se acumulan cargas positivas en el extremo lejano, que queda a mayor potencial. Cerca del hilo el campo es más fuerte y empuja más. Por eso la fem es una integral a lo largo de la barra, que da un logaritmo.

**Cómo usar Faraday si la barra no forma un circuito.** La **ley de Faraday** dice que la fem es la rapidez con que cambia el **flujo magnético** $\phi$, que mide cuánto campo atraviesa una superficie: $\lvert\mathcal E\rvert = \left\lvert\dfrac{d\phi}{dt}\right\rvert$. Si el campo es uniforme y perpendicular, el flujo es campo por área. Una barra suelta no encierra ninguna superficie, pero al moverse **barre** una: el rectángulo que va dejando atrás. La fem entre sus extremos es la rapidez con que crece el flujo a través de lo barrido. Es como si se cerrara el circuito con cables quietos, que no aportan fem.

**Paso 1 — Flujo φ a través de lo barrido.** El campo del hilo a distancia $r$ es $B = \dfrac{\mu_0 I}{2\pi r}$ (Ampère: $B\cdot2\pi r = \mu_0 I$), perpendicular al plano. En un tiempo $t$ la barra baja $vt$ y barre un rectángulo que va de $r = d$ a $r = d + \ell$ y tiene alto $vt$. El campo no es uniforme, así que se corta el rectángulo en tiras paralelas al hilo, de ancho $dr$ y alto $vt$; en cada tira $B$ es parejo y el flujo es $B\ (vt\ dr)$. Sumando:

$$\phi(t) = \int_d^{d + \ell}\frac{\mu_0 I}{2\pi r}\ vt\ dr = \frac{\mu_0 I\ vt}{2\pi}\ln\frac{d + \ell}{d}$$

**Paso 2 — Fem.** En $\phi(t)$ lo único que depende del tiempo es $t$ (atajo: $\mathcal E = \dfrac{\mu_0 Iv}{2\pi}\ln\dfrac{d + \ell}{d}$):

$$\mathcal E = \frac{d\phi}{dt} = \frac{\mu_0 Iv}{2\pi}\ln\frac{d + \ell}{d} = 2\times10^{-7}\cdot3\cdot20\cdot\ln\frac{15}{5}\ \text{V} = 13{,}2\ \mu\text{V}$$

(Lo mismo da la fem de movimiento: sobre cada carga de la barra actúa $q\ \vec v\times\vec B$, que equivale a un campo eléctrico $\vec v\times\vec B$ de módulo $vB$ a lo largo de la barra, y $\displaystyle\int_d^{d + \ell}\frac{\mu_0 Iv}{2\pi r}\ dr$ da el mismo logaritmo ✓.)

**Paso 3 — Polaridad.** Hilo con corriente hacia arriba, barra a su derecha → $\vec B = -B\hat z$. La barra va hacia abajo: $\vec v\times\vec B = (-\hat y)\times(-\hat z) = \hat x$. Las cargas positivas se van al extremo **más lejano del hilo**, que queda a mayor potencial.

</details>

</details>

**Respuesta:** $\mathcal E = 13{,}2\ \mu\text{V}$; el extremo más lejano del hilo está a mayor potencial.

</details>

---

### Ejercicio 42

**Nivel:** 🔴 Parcial · **Fuente:** [2º Parcial — 20/11/2015, Ej. 3](2015-11-20-2do-parcial.md#ejercicio-3) (enunciado textual) · **Tipo de la guía de resolución:** [12. Barra que gira](guia-de-resolucion-6-induccion.md#12-barra-que-gira)

**Probabilidad de que aparezca uno parecido:** ≈ 20 % · el tipo 12 apareció en 2 de los 12 exámenes, la última vez el 10/12/2026 ([cómo se calcula](guia-de-ejercicios.md#composición-de-los-parciales)).

Una barra conductora de longitud 45 cm y extremos P y Q, gira en sentido horario alrededor del punto O de la barra, situado a una distancia de 15 cm del extremo P. Existe un campo magnético uniforme, saliente respecto del plano de la hoja. Sabiendo que ω=8 1/s y B=0,3 T, determine la diferencia de tensión entre P y Q. Justifique cuál de ellos se halla a mayor potencial.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Área barrida por cada mitad.** En un tiempo $t$ la barra gira un ángulo $\theta = \omega t$. Una mitad de largo $r_0$ barre un sector de radio $r_0$, que es la fracción $\dfrac{\theta}{2\pi}$ del círculo de área $\pi r_0^2$:

$$A(t) = \tfrac12r_0^2\ \omega t$$

**Paso 2 — Flujo φ.** El campo es uniforme y perpendicular al plano de giro:

$$\phi(t) = B\ A(t) = \tfrac12Br_0^2\ \omega t$$

**Paso 3 — Fem de cada mitad.** Lo único que depende del tiempo es $t$ (atajo: $\mathcal E = \tfrac12B\omega r_0^2$):

$$\mathcal E = \frac{d\phi}{dt} = \tfrac12B\omega r_0^2$$

(Lo mismo da la fem de movimiento: el punto a distancia $r$ de O se mueve con $v = \omega r$, perpendicular a la barra y a $\vec B$, así que $\lvert\vec v\times\vec B\rvert = \omega rB$ y $\displaystyle\int_0^{r_0}\omega rB\ dr = \tfrac12B\omega r_0^2$ ✓.)

**Paso 4 — Sentido y resta.** Con la barra sobre $+\hat x$ y giro horario, $\vec v = -\omega r\hat y$ y $\vec v\times\vec B = (-\hat y)\times\hat z\cdot\omega rB = -\omega rB\ \hat x$: apunta **hacia O**. Lo mismo pasa en la otra mitad. O queda al mayor potencial y el potencial cae hacia cada extremo:

$$V_O - V_P = \tfrac12\cdot0{,}3\cdot8\cdot0{,}15^2 = 0{,}027\ \text{V} \qquad V_O - V_Q = \tfrac12\cdot0{,}3\cdot8\cdot0{,}30^2 = 0{,}108\ \text{V}$$

$$V_P - V_Q = 0{,}108 - 0{,}027 = 0{,}081\ \text{V}$$

P (el más cercano al eje) está a mayor potencial.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Barra de 45 cm, con extremos P y Q, que gira en sentido horario alrededor de un punto O de la barra. O está a 15 cm de P, y por lo tanto a 30 cm de Q.
- Campo saliente de 0,3 T; $\omega = 8$ rad/s.
- **Qué piden:** $V_P - V_Q$, y cuál de los dos extremos está a mayor potencial.

**La idea, desde cero.** Es la misma idea que la barra junto al hilo, pero ahora el campo es uniforme y lo que cambia de un punto a otro es la **velocidad**: al girar, los puntos lejos del eje se mueven más rápido ($v = \omega r$). Si el eje está en un punto interior de la barra, la barra son dos mitades que giran. Cada mitad empuja las cargas hacia el eje (o las dos hacia afuera), y lo que interesa es la diferencia de potencial entre los dos extremos.

**La idea, aplicada a este ejercicio.**

La barra gira alrededor de O. Las dos mitades, OP (15 cm) y OQ (30 cm), giran con la misma $\omega$, pero los puntos de OQ llegan más lejos y van más rápido. En cada mitad, la fuerza magnética empuja las cargas positivas hacia O (sale de $\vec v\times\vec B$). Entonces O es el punto de mayor potencial, y el potencial baja hacia cada extremo: poco hacia P y más hacia Q. La diferencia entre P y Q es la resta de esas dos caídas. P está más cerca de O, cae menos y queda más alto.

$OP = 0{,}15$ m y $OQ = 0{,}30$ m.

**Cómo usar Faraday si la barra no forma un circuito.** La **ley de Faraday** dice que la fem es la rapidez con que cambia el **flujo magnético** $\phi$, que mide cuánto campo atraviesa una superficie; con un campo uniforme y perpendicular, es campo por área. Cada mitad de la barra no encierra ninguna superficie, pero al girar **barre** una: un sector circular, como un limpiaparabrisas. La fem entre O y el extremo es la rapidez con que crece el flujo a través de lo barrido.

**Paso 1 — Área barrida por cada mitad.** En un tiempo $t$ la barra gira un ángulo $\theta = \omega t$. Una mitad de largo $r_0$ barre un sector de radio $r_0$, que es la fracción $\dfrac{\theta}{2\pi}$ del círculo de área $\pi r_0^2$:

$$A(t) = \tfrac12r_0^2\ \omega t$$

**Paso 2 — Flujo φ.** El campo es uniforme y perpendicular al plano de giro:

$$\phi(t) = B\ A(t) = \tfrac12Br_0^2\ \omega t$$

**Paso 3 — Fem de cada mitad.** Lo único que depende del tiempo es $t$ (atajo: $\mathcal E = \tfrac12B\omega r_0^2$):

$$\mathcal E = \frac{d\phi}{dt} = \tfrac12B\omega r_0^2$$

(Lo mismo da la fem de movimiento: el punto a distancia $r$ de O se mueve con $v = \omega r$, perpendicular a la barra y a $\vec B$, así que $\lvert\vec v\times\vec B\rvert = \omega rB$ y $\displaystyle\int_0^{r_0}\omega rB\ dr = \tfrac12B\omega r_0^2$ ✓.)

**Paso 4 — Sentido y resta.** Con la barra sobre $+\hat x$ y giro horario, $\vec v = -\omega r\hat y$ y $\vec v\times\vec B = (-\hat y)\times\hat z\cdot\omega rB = -\omega rB\ \hat x$: apunta **hacia O**. Lo mismo pasa en la otra mitad. O queda al mayor potencial y el potencial cae hacia cada extremo:

$$V_O - V_P = \tfrac12\cdot0{,}3\cdot8\cdot0{,}15^2 = 0{,}027\ \text{V} \qquad V_O - V_Q = \tfrac12\cdot0{,}3\cdot8\cdot0{,}30^2 = 0{,}108\ \text{V}$$

$$V_P - V_Q = 0{,}108 - 0{,}027 = 0{,}081\ \text{V}$$

P (el más cercano al eje) está a mayor potencial.

</details>

</details>

**Respuesta:** $V_P - V_Q = 0{,}081$ V; P está a mayor potencial.

</details>

---

### Ejercicio 43

**Nivel:** 🔴 Parcial · **Fuente:** [1er Recuperatorio del 2º Parcial — 09/12/2021, Ej. 2](2021-12-09-1er-recuperatorio-2do-parcial.md#ejercicio-2) (enunciado textual) · **Tipo de la guía de resolución:** [13. Autoinductancia e inductancia mutua de solenoides](guia-de-resolucion-6-induccion.md#13-autoinductancia-e-inductancia-mutua-de-solenoides)

**Probabilidad de que aparezca uno parecido:** ≈ 10 % · el tipo 13 apareció en 2 de los 12 exámenes, la última vez el 18/02/2022 ([cómo se calcula](guia-de-ejercicios.md#composición-de-los-parciales)).

Un solenoide de radio 2 cm y longitud 60 cm tiene arrolladas 3000 vueltas de alambre. **a)** Determine el coeficiente de autoinducción del solenoide. Justifique la fórmula utilizada. **b)** Se dispone al solenoide de forma coaxial con otro solenoide de la misma longitud, radio 3 cm y 2000 vueltas de alambre. ¿Cuál es la inductancia mutua? Justifique la fórmula utilizada.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

#### Ítem a)

*Justificación del campo* (atajo: $B = \mu_0\dfrac N\ell I$). 60 cm ≫ 2 cm, así que se trata como solenoide infinito: adentro el campo es uniforme y paralelo al eje, y afuera es despreciable. Ampère sobre un rectángulo con un lado de largo $\ell'$ adentro y el opuesto afuera: solo aporta el lado de adentro y se encierran $\dfrac N\ell\ell'$ vueltas, así que $B\ell' = \mu_0\dfrac N\ell\ell' I$ y $B = \mu_0\dfrac N\ell I$.

*Justificación de L.* Por definición $N\phi = LI$, con $\phi = B\cdot\pi R^2$ el flujo por cada vuelta:

$$L = \mu_0\frac{N^2}{\ell}\pi R^2 = 4\pi\times10^{-7}\cdot\frac{3000^2}{0{,}6}\cdot\pi\cdot0{,}02^2\ \text{H} = 23{,}7\ \text{mH}$$

#### Ítem b)

*Justificación de M.* Por definición $N_1\phi_{1\leftarrow2} = MI_2$: el flujo que la corriente del solenoide 2 produce a través de las vueltas del 1. El solenoide de 3 cm es el exterior. Su campo $B_2 = \mu_0 N_2I_2/\ell$ (mismo Ampère que en a) es uniforme dentro de él, así que atraviesa las $N_1$ vueltas del interior, de área $\pi R_1^2$. (Al revés, el campo del interior solo existe dentro de $R_1$, así que por las vueltas del exterior también pasa solo a través de $\pi R_1^2$: por eso siempre va el radio menor.) Entonces:

$$M = \frac{N_1B_2\pi R_1^2}{I_2} = \frac{\mu_0 N_1N_2\pi R_1^2}{\ell} = \frac{4\pi\times10^{-7}\cdot3000\cdot2000\cdot\pi\cdot0{,}02^2}{0{,}6}\ \text{H} = 15{,}8\ \text{mH}$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Solenoide de radio 2 cm, largo 60 cm y 3000 vueltas.
- **a)** Su autoinductancia $L$, justificando la fórmula.
- **b)** Otro solenoide del mismo largo, de radio 3 cm y 2000 vueltas, se coloca coaxial con el primero (uno dentro del otro, con el mismo eje). Calcular la inductancia mutua $M$, justificando la fórmula.

**La idea, desde cero.** Una bobina con corriente produce campo magnético, y ese campo atraviesa sus propias vueltas: la bobina tiene un flujo propio. Si la corriente cambia, ese flujo cambia y, por Faraday, se induce una fem **en la misma bobina** que se opone al cambio. Eso es la **autoinducción**. La autoinductancia $L$ mide cuánto flujo propio produce cada ampere.

Si hay dos bobinas, el campo de una atraviesa a la otra, así que un cambio de corriente en una induce fem en la otra. La **inductancia mutua** $M$ mide cuánto flujo produce una bobina en la otra por cada ampere. Así funciona un transformador.

**La idea, aplicada a este ejercicio.**

**a)** El solenoide es 30 veces más largo que su radio, así que se lo trata como infinito: adentro el campo es uniforme y vale $\mu_0NI/\ell$. Ese campo atraviesa cada una de las 3000 vueltas, así que el flujo propio total es $N\cdot B\cdot\text{área}$. Ese flujo es proporcional a $I$, y la constante de proporcionalidad es $L$.

**b)** El solenoide de 2 cm queda dentro del de 3 cm. El campo del grande llena todo su interior, así que también atraviesa las vueltas del chico, pero solo por el área del chico: la parte del grande que queda afuera del chico no cuenta. El flujo en el chico dividido la corriente del grande es $M$.

#### Ítem a)

*Justificación del campo* (atajo: $B = \mu_0\dfrac N\ell I$). 60 cm ≫ 2 cm, así que se trata como solenoide infinito: adentro el campo es uniforme y paralelo al eje, y afuera es despreciable. Ampère sobre un rectángulo con un lado de largo $\ell'$ adentro y el opuesto afuera: solo aporta el lado de adentro y se encierran $\dfrac N\ell\ell'$ vueltas, así que $B\ell' = \mu_0\dfrac N\ell\ell' I$ y $B = \mu_0\dfrac N\ell I$.

*Justificación de L.* Por definición $N\phi = LI$, con $\phi = B\cdot\pi R^2$ el flujo por cada vuelta:

$$L = \mu_0\frac{N^2}{\ell}\pi R^2 = 4\pi\times10^{-7}\cdot\frac{3000^2}{0{,}6}\cdot\pi\cdot0{,}02^2\ \text{H} = 23{,}7\ \text{mH}$$

#### Ítem b)

*Justificación de M.* Por definición $N_1\phi_{1\leftarrow2} = MI_2$: el flujo que la corriente del solenoide 2 produce a través de las vueltas del 1. El solenoide de 3 cm es el exterior. Su campo $B_2 = \mu_0 N_2I_2/\ell$ (mismo Ampère que en a) es uniforme dentro de él, así que atraviesa las $N_1$ vueltas del interior, de área $\pi R_1^2$. (Al revés, el campo del interior solo existe dentro de $R_1$, así que por las vueltas del exterior también pasa solo a través de $\pi R_1^2$: por eso siempre va el radio menor.) Entonces:

$$M = \frac{N_1B_2\pi R_1^2}{I_2} = \frac{\mu_0 N_1N_2\pi R_1^2}{\ell} = \frac{4\pi\times10^{-7}\cdot3000\cdot2000\cdot\pi\cdot0{,}02^2}{0{,}6}\ \text{H} = 15{,}8\ \text{mH}$$

</details>

</details>

**Respuesta:** a) $L = 23{,}7$ mH; b) $M = 15{,}8$ mH.

</details>

---

### Ejercicio 44

**Nivel:** 🔴 Parcial · **Fuente:** [2º Parcial — 28/11/2024, Ej. 3](2024-11-28-2do-parcial.md#ejercicio-3) (enunciado textual) · **Tipo de la guía de resolución:** [14. Solenoide: campo, inductancia, energía y longitud](guia-de-resolucion-6-induccion.md#14-solenoide-campo-inductancia-energ%C3%ADa-y-longitud)

**Probabilidad de que aparezca uno parecido:** ≈ 20 % · el tipo 14 apareció en 2 de los 12 exámenes, la última vez el 28/11/2024 ([cómo se calcula](guia-de-ejercicios.md#composición-de-los-parciales)).

Un solenoide muy largo de radio R=0,8 cm y autoinducción L=2 x 10<sup>-5</sup> H transporta una corriente I=18 A. Sabiendo que el módulo del campo magnético en su interior es B=5 x 10<sup>-4</sup> T, determinar la longitud del solenoide.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Energía de dos formas.** Con la inductancia, $U = \tfrac12LI^2$; con el campo uniforme adentro, $U = \dfrac{B^2}{2\mu_0}\pi R^2\ell$.

**Paso 2 — Igualar y despejar.**

$$\ell = \frac{\mu_0 LI^2}{B^2\pi R^2} = \frac{4\pi\times10^{-7}\cdot2\times10^{-5}\cdot18^2}{(5\times10^{-4})^2\cdot\pi\cdot0{,}008^2}\ \text{m} = 162\ \text{m}$$

**Paso 3 — Verificación.** $n = \dfrac{B}{\mu_0 I} = 22{,}1$ m⁻¹ y $\ell = \dfrac{L}{\mu_0 n^2\pi R^2} = 162$ m ✓.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Solenoide de radio 0,8 cm, con $L = 2\times10^{-5}$ H y corriente de 18 A. El campo adentro es $5\times10^{-4}$ T.
- No dan ni el número de vueltas ni la longitud.
- **Qué piden:** la longitud.
- **Plan:** escribir la energía de dos formas, con $L$ y con $B$, e igualarlas. La longitud es la única incógnita.

**La idea, desde cero.** Un **solenoide** es una bobina larga: alambre enrollado en hélice sobre un cilindro. Adentro el campo es uniforme y paralelo al eje, y afuera es casi cero. El solenoide guarda energía en ese campo: para establecer la corriente hay que vencer la autoinducción, y esa energía queda almacenada (se recupera al cortar la corriente). En este tipo se combinan tres ecuaciones (campo, inductancia y energía) para despejar el dato que no se da.

**La idea, aplicada a este ejercicio.**

El solenoide guarda energía en el campo de su interior, y esa energía se puede escribir de dos formas:

- con la inductancia y la corriente, $\tfrac12LI^2$, que son datos;
- con el campo y el volumen interior, $\dfrac{B^2}{2\mu_0}\pi R^2\ell$, donde la única incógnita es $\ell$.

Igualarlas da $\ell$ directamente, sin necesitar el número de vueltas.

**Deducción de las tres ecuaciones.**

- *Campo* (atajo: $B = \mu_0 nI$). Ampère sobre un rectángulo con un lado de largo $\ell'$ adentro del solenoide, paralelo al eje, y el lado opuesto afuera. Afuera $B\approx0$; en los lados perpendiculares al eje $\vec B\perp d\vec l$. Solo aporta el lado de adentro. El rectángulo encierra $n\ell'$ vueltas, cada una con corriente $I$:

$$\oint\vec B\cdot d\vec l = B\ell' = \mu_0 n\ell' I \quad\Rightarrow\quad B = \mu_0 nI$$

- *Inductancia* (atajo: $L = \mu_0 n^2\pi R^2\ell$). Por definición $N\phi = LI$. Cada una de las $N = n\ell$ vueltas tiene flujo $B\pi R^2$:

$$L = \frac{N\phi}{I} = \frac{n\ell\cdot\mu_0 nI\cdot\pi R^2}{I} = \mu_0 n^2\pi R^2\ell$$

- *Energía* (atajo: $U = \tfrac12LI^2 = \dfrac{B^2}{2\mu_0}\cdot\text{volumen}$). Mientras la corriente crece de 0 a $I$, la fuente tiene que vencer la fem autoinducida $L\ di/dt$ (Faraday). La potencia es $L\ i\ \dfrac{di}{dt}$ y su integral en el tiempo es

$$U = \int L\ i\ \frac{di}{dt}\ dt = \int_0^IL\ i\ di = \tfrac12LI^2$$

Reemplazando $L$ y $B$: $\tfrac12\mu_0 n^2\pi R^2\ell\ I^2 = \dfrac{(\mu_0 nI)^2}{2\mu_0}\pi R^2\ell = \dfrac{B^2}{2\mu_0}\pi R^2\ell$.

La forma más directa es igualar las dos expresiones de la energía:

$$\tfrac12LI^2 = \frac{B^2}{2\mu_0}\pi R^2\ell \quad\Rightarrow\quad \ell = \frac{\mu_0 LI^2}{B^2\pi R^2} = \frac{4\pi\times10^{-7}\cdot2\times10^{-5}\cdot18^2}{(5\times10^{-4})^2\cdot\pi\cdot0{,}008^2}\ \text{m} = 162\ \text{m}$$

Verificación por el otro camino: $n = B/(\mu_0 I) = 22{,}1$ m⁻¹ y $\ell = L/(\mu_0 n^2\pi R^2) = 162$ m ✓.

</details>

</details>

**Respuesta:** $\ell = 162$ m.

</details>

---

### Ejercicio 56

**Nivel:** 🔴 Parcial · **Fuente:** [2º Parcial — 26/11/2026, Ej. 3](2026-11-26-2do-parcial.md#ejercicio-3) (enunciado textual del Tema 1) · **Tipo de la guía de resolución:** [10. Barra sobre rieles](guia-de-resolucion-6-induccion.md#10-barra-sobre-rieles) (variante con una espira en un campo no uniforme)

**Probabilidad de que aparezca uno parecido:** ≈ 30 % · el tipo 10 apareció en 3 de los 12 exámenes, la última vez el 26/11/2026 ([cómo se calcula](guia-de-ejercicios.md#composición-de-los-parciales)).

Una espira conductora cuadrada de lado L se desplaza con velocidad constante **v**=v**i** por una región en la que existe un campo magnético entrante y de módulo dependiente de la posición B(x)=cx<sup>2</sup>, siendo c un coeficiente. La resistencia de la espira es R. Determine la corriente inducida en la espira, cuando x=L.
**Datos:** L=6 cm ; c=0,2 T/m<sup>2</sup> ; v=40 m/s ; R=12 Ω.

![Figura del ejercicio 3](img/2026-11-26-ej3.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Flujo.** El lado izquierdo de la espira está en $x$ y el derecho en $x + L$. Como $B$ depende de $x$, se integra en franjas verticales de ancho $dx'$ y alto $L$:

$$\phi = \int_x^{x + L}cx'^2\ L\ dx' = \frac{cL}{3}\left[(x + L)^3 - x^3\right]$$

**Paso 2 — fem.** $\lvert\mathcal E\rvert = \left\lvert\dfrac{d\phi}{dt}\right\rvert$, con $\dfrac{dx}{dt} = v$:

$$\lvert\mathcal E\rvert = \frac{cL}{3}\left[3(x + L)^2 - 3x^2\right]v = cL^2v(2x + L)$$

**Paso 3 — Corriente en $x = L$.**

$$I = \frac{\lvert\mathcal E\rvert}{R} = \frac{3cL^3v}{R} = \frac{3\cdot0{,}2\cdot0{,}06^3\cdot40}{12}\ \text{A} = 0{,}432\ \text{mA}$$

**Paso 4 — Sentido.** El flujo entrante crece, porque la espira avanza hacia campos más intensos. La corriente inducida genera campo saliente adentro de la espira: circula en sentido **antihorario**.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Una espira cuadrada de lado $L$ avanza hacia la derecha con velocidad $v$, en un campo entrante que crece con $x$: $B = cx^2$.
- **Qué piden:** la corriente inducida cuando su lado izquierdo está en $x = L$.

**La idea, desde cero.** El **flujo magnético** mide cuánto campo atraviesa la espira: $\phi = \int B\ dA$. La **ley de Faraday** dice que, si el flujo cambia, aparece una fem $\lvert\mathcal E\rvert = \left\lvert\frac{d\phi}{dt}\right\rvert$, y por la espira circula $I = \frac{\mathcal E}{R}$. Acá el campo no cambia con el tiempo, pero la espira se mueve hacia donde es más fuerte, y eso cambia el flujo. Como $B$ no es el mismo en toda la espira, no alcanza con $BA$: hay que sumar franjas.

**Resolución explicada.**

**Paso 1 — Flujo.** Se corta la espira en franjas verticales de ancho $dx'$ y alto $L$. En cada una $B = cx'^2$ es constante. Sumando desde el lado izquierdo ($x$) hasta el derecho ($x + L$): $\phi = cL\int_x^{x + L}x'^2dx' = \frac{cL}{3}\left[(x + L)^3 - x^3\right]$.

**Paso 2 — Derivar.** El flujo depende de $x$, y $x$ cambia con el tiempo a razón $v$. Regla de la cadena: $\frac{d\phi}{dt} = \frac{d\phi}{dx}\cdot v = cL\left[(x + L)^2 - x^2\right]v = cL^2v(2x + L)$.

**Paso 3 — En $x = L$.** $\mathcal E = cL^2v\cdot3L = 3cL^3v = 3\cdot0{,}2\cdot2{,}16\times10^{-4}\cdot40$ V $= 5{,}18$ mV.

**Paso 4 — Corriente.** $I = \frac{5{,}18\ \text{mV}}{12\ \Omega} = 0{,}432$ mA.

**Paso 5 — Sentido (ley de Lenz).** La corriente inducida se opone al cambio: el flujo entrante aumenta, así que la corriente crea campo saliente, y eso es sentido antihorario.

</details>

</details>

**Respuesta:** $I = \dfrac{cL^2v(2x + L)}{R}$; en $x = L$, $I = \dfrac{3cL^3v}{R}$, en sentido antihorario:
- Tema 1: $I = 0{,}432$ mA
- Tema 2: $I = 1{,}84$ mA

</details>

---

### Ejercicio 58

**Nivel:** 🔴 Parcial · **Fuente:** [1er Recuperatorio del 2º Parcial — 10/12/2026, Ej. 2](2026-12-10-1er-recuperatorio-2do-parcial.md#ejercicio-2) (enunciado textual) · **Tipo de la guía de resolución:** [12. Barra que gira](guia-de-resolucion-6-induccion.md#12-barra-que-gira) (variante: en a) el campo también cambia con el tiempo)

**Probabilidad de que aparezca uno parecido:** ≈ 20 % · el tipo 12 apareció en 2 de los 12 exámenes, la última vez el 10/12/2026 ([cómo se calcula](guia-de-ejercicios.md#composición-de-los-parciales)).


Una barra conductora de longitud L y extremos 1 y 2 gira en sentido antihorario alrededor del extremo 1 que se halla fijo, con velocidad angular constante ω. Existe un campo magnético perpendicular al plano en el que gira la barra y de sentido saliente (ver figura). El campo es uniforme pero su módulo evoluciona en el tiempo según la ley B(t)=αt, siendo α un coeficiente positivo con las unidades adecuadas. La barra se apoya sobre un riel conductor libre de rozamiento, y en t=0 coincide con el conductor fijo, según se observa en la figura. La barra tiene una resistencia R, y se desprecian las resistencias del riel y del conductor fijo y los efectos autoinductivos.
**a)** Calcule la corriente inducida en t=3 s. **Datos:** L, R, ω, α.
**b)** Suponga ahora que los rieles no están presentes, y que el campo saliente es uniforme y también constante en el tiempo. En este caso, la barra gira alrededor de un punto O situado entre los extremos 1 y 2, y a distancia L/4 del extremo 1 (ver figura). Calcule la diferencia de potencial V<sub>2</sub>−V<sub>1</sub> inducida entre los extremos de la barra. **Datos:** L, B, ω.

![a) Barra que gira alrededor del extremo 1 sobre un riel en forma de arco, con B(t) saliente y el ángulo ωt medido desde el conductor fijo. b) Barra que gira alrededor de O, a L/4 del extremo 1, con B saliente](img/2026-12-10-ej2.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Ítem a: flujo.** El circuito es el sector circular entre el conductor fijo, el riel y la barra. En el instante $t$ la barra formó el ángulo $\omega t$, y el sector tiene área $A = \tfrac12L^2\omega t$:

$$\phi = BA = (\alpha t)\left(\tfrac12\omega L^2t\right) = \tfrac12\alpha\omega L^2t^2$$

**Paso 2 — Fem y corriente.**

$$\lvert\mathcal E\rvert = \frac{d\phi}{dt} = \alpha\omega L^2t \qquad I(t) = \frac{\alpha\omega L^2t}{R} \qquad ⭐\ I(3\ \text{s}) = \frac{3\alpha\omega L^2}{R}$$

**Paso 3 — Ítem b: cada tramo.** Un tramo de largo $r_0$ que gira alrededor de un extremo tiene fem $\tfrac12B\omega r_0^2$. Para un electrón, $\vec F = -e\vec v\times\vec B$ apunta hacia O en los dos tramos, así que O queda al menor potencial:

$$V_2 - V_O = \tfrac12B\omega\left(\tfrac34L\right)^2 = \tfrac{9}{32}B\omega L^2 \qquad V_1 - V_O = \tfrac12B\omega\left(\tfrac14L\right)^2 = \tfrac{1}{32}B\omega L^2$$

**Paso 4 — Resta.**

$$⭐\ V_2 - V_1 = (V_2 - V_O) - (V_1 - V_O) = \tfrac{8}{32}B\omega L^2 = \tfrac14B\omega L^2$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- **a)** Una barra de largo $L$ y resistencia $R$ gira con $\omega$ alrededor de su extremo 1, apoyada sobre un riel con forma de arco. Junto con el conductor fijo forma un circuito con forma de "porción de pizza" que se agranda. Además, el campo crece con el tiempo: $B = \alpha t$. Piden la corriente a los 3 s.
- **b)** Sin rieles y con $B$ constante, la barra gira alrededor de un punto O que está a $L/4$ del extremo 1. Piden la diferencia de potencial entre los extremos.

**La idea, desde cero.** Por la **ley de Faraday**, en un circuito cerrado aparece una fem igual a lo rápido que cambia el flujo: $\lvert\mathcal E\rvert = \frac{d\phi}{dt}$, con $\phi = BA$ si el campo es uniforme y perpendicular. Acá el flujo cambia por **dos** razones a la vez: crece el área (la barra barre más sector) y crece el campo. La corriente sale de la ley de Ohm, $I = \frac{\mathcal E}{R}$.

En b) no hay circuito cerrado, así que no hay corriente, pero sí hay fem en la barra. Cada carga de la barra se mueve con la barra y sufre la fuerza magnética $q\vec v\times\vec B$, que la empuja a lo largo de la barra. Las cargas se acumulan en una punta hasta que el campo eléctrico que forman equilibra esa fuerza. Así aparece una diferencia de potencial entre los extremos.

**Resolución explicada.**

**Paso 1 — Área del sector (ítem a).** Un círculo de radio $L$ tiene área $\pi L^2$ y ángulo $2\pi$. Un sector de ángulo $\theta$ es la fracción $\frac{\theta}{2\pi}$: $A = \tfrac12L^2\theta$. La barra arranca sobre el conductor fijo y gira con $\omega$ constante: $\theta = \omega t$, así que $A = \tfrac12\omega L^2t$.

**Paso 2 — Flujo.** $\phi = BA = \alpha t\cdot\tfrac12\omega L^2t = \tfrac12\alpha\omega L^2t^2$. Crece como $t^2$ porque crecen las dos cosas.

**Paso 3 — Fem.** Derivando: $\frac{d}{dt}\left(\tfrac12\alpha\omega L^2t^2\right) = \alpha\omega L^2t$. Es la suma de dos mitades iguales: $\frac{dB}{dt}A = \alpha\cdot\tfrac12\omega L^2t$ (por el campo que crece) y $B\frac{dA}{dt} = \alpha t\cdot\tfrac12\omega L^2$ (por el área que crece).

**Paso 4 — Corriente.** La única resistencia es la de la barra: $I = \frac{\alpha\omega L^2t}{R}$. En $t = 3$ s: $I = \frac{3\alpha\omega L^2}{R}$ (con $\alpha$ y $\omega$ en unidades del SI, el 3 lleva segundos). El sentido, por Lenz: entra cada vez más flujo saliente, así que la corriente circula en sentido **horario**, para crear campo entrante y oponerse.

**Paso 5 — Velocidad de cada punto (ítem b).** Un punto de la barra a distancia $r$ de O describe un círculo de radio $r$ y se mueve con $v = \omega r$, perpendicular a la barra. Los puntos más lejanos van más rápido.

**Deducción de la fem de un tramo que gira alrededor de un extremo** (atajo: $\tfrac12B\omega r_0^2$). La fuerza magnética por unidad de carga a lo largo de la barra es $\lvert\vec v\times\vec B\rvert = \omega rB$. Sumando desde O hasta la punta, a distancia $r_0$: $\int_0^{r_0}\omega rB\ dr = \tfrac12B\omega r_0^2$.

**Paso 6 — Hacia dónde van las cargas.** Con giro antihorario y $\vec B$ saliente, la regla de la mano derecha da $\vec v\times\vec B$ apuntando **hacia afuera** de O, en los dos tramos. Las cargas positivas van hacia las puntas, y los electrones (que sienten la fuerza opuesta) hacia O. O queda negativo: es el punto de **menor** potencial, y los dos extremos están más altos.

**Paso 7 — Cada tramo.** El tramo O-2 mide $\frac34L$ y el tramo O-1 mide $\frac14L$:

$$V_2 - V_O = \tfrac12B\omega\cdot\tfrac{9}{16}L^2 = \tfrac{9}{32}B\omega L^2 \qquad V_1 - V_O = \tfrac12B\omega\cdot\tfrac{1}{16}L^2 = \tfrac{1}{32}B\omega L^2$$

**Paso 8 — Resta.** $V_2 - V_1 = \frac{9 - 1}{32}B\omega L^2 = \frac14B\omega L^2$. Es positivo: el extremo 2, el más lejano a O, está a mayor potencial. Si O estuviera en el extremo 1, daría $\tfrac12B\omega L^2$; al estar en el medio, las dos fem se restan en parte.

</details>

</details>

**Respuesta:** a) $I(3\ \text{s}) = \dfrac{3\alpha\omega L^2}{R}$, en sentido horario; b) $V_2 - V_1 = \tfrac14B\omega L^2$ (2 a mayor potencial).

</details>

---

[← Parte 1](guia-de-ejercicios-6-induccion.md) (ejercicios 27 a 35).

---

[← Unidad 5](guia-de-ejercicios-5-magnetostatica.md) · [Índice de la guía de ejercicios](guia-de-ejercicios.md) · [Unidad 7 →](guia-de-ejercicios-7-alterna.md)
