# Guía de ejercicios del 2º Parcial · Unidad 6: Inducción magnética

Ejercicios 27 a 35 de la guía, de fácil a parcial; los 36 a 44 y el 56 están en la [parte 2](guia-de-ejercicios-6-induccion-2.md). Cómo usarla, los niveles (🟢 🟡 🔴) y la composición de los parciales están en el [índice](guia-de-ejercicios.md).

[← Unidad 5](guia-de-ejercicios-5-magnetostatica.md) · [Índice de la guía de ejercicios](guia-de-ejercicios.md) · [Unidad 7 →](guia-de-ejercicios-7-alterna.md)

---

Un flujo magnético que cambia induce una tensión (Faraday). Se empieza por el flujo y la ley de Faraday con números simples, se sigue con barras que se mueven, espiras junto a hilos e inductancias, y se termina con los ejercicios de parcial. Usa los campos de la unidad 5.

---

### Ejercicio 27

**Nivel:** 🟢 Concepto · **Fuente:** ejercicio propio · **Tipo de la guía de resolución:** [8. Bobina en un campo que varía con el tiempo](guia-de-resolucion-6-induccion.md#8-bobina-en-un-campo-que-var%C3%ADa-con-el-tiempo)

Una espira cuadrada de 10 cm de lado está en un campo magnético uniforme de 0,4 T. Calcule el flujo magnético a través de la espira si:

a) el campo es perpendicular al plano de la espira;

b) el campo forma 60° con la normal (perpendicular) a la espira;

c) el campo es paralelo al plano de la espira.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Área.** $A = 0{,}1\cdot0{,}1 = 0{,}01$ m².

#### Ítem a)

**Paso 2 — Perpendicular.** El campo es paralelo a la normal: $\theta = 0$, $\cos0 = 1$.

$$\phi = 0{,}4\cdot0{,}01 = 4\times10^{-3}\ \text{Wb}$$

#### Ítem b)

**Paso 3 — A 60°.** $\cos60^\circ = 0{,}5$: $\phi = 2\times10^{-3}$ Wb.

#### Ítem c)

**Paso 4 — Paralelo al plano.** El campo es perpendicular a la normal: $\theta = 90^\circ$, $\cos90^\circ = 0$. $\phi = 0$: el campo "pasa de costado" y no atraviesa la espira.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Una espira (cable cerrado) cuadrada de $0{,}1\times0{,}1$ m, dentro de un campo de 0,4 T que se va inclinando.
- El flujo en tres orientaciones.

**La idea, desde cero.** El **flujo magnético** $\phi$ mide cuánto campo "atraviesa" una superficie. Pensalo como la cantidad de lluvia que entra por una ventana: depende de cuán fuerte llueve ($B$), del tamaño de la ventana ($A$) y de la inclinación. Si la lluvia cae de frente entra toda; si cae rasante, no entra nada. La definición general es una integral de superficie:

$$\phi = \iint\vec B\cdot d\vec A$$

donde $d\vec A$ es un vector perpendicular a cada pedacito de superficie, de módulo igual a su área. El producto escalar $\vec B\cdot d\vec A = B\ dA\cos\theta$ se queda solo con la parte del campo que atraviesa la superficie ($\theta$ = ángulo entre $\vec B$ y la normal).

**Deducción del flujo uniforme** (atajo: $\phi = BA\cos\theta$). Si $\vec B$ es el mismo en toda la espira y la espira es plana, $B$ y $\cos\theta$ salen de la integral:

$$\phi = \iint B\cos\theta\ dA = B\cos\theta\iint dA = BA\cos\theta$$

La unidad es T m² = Wb (weber).

**Paso 1 — Área.** $A = 0{,}1\cdot0{,}1 = 0{,}01$ m².

#### Ítem a)

**Paso 2 — Perpendicular.** El campo es paralelo a la normal: $\theta = 0$, $\cos0 = 1$.

$$\phi = 0{,}4\cdot0{,}01 = 4\times10^{-3}\ \text{Wb}$$

#### Ítem b)

**Paso 3 — A 60°.** $\cos60^\circ = 0{,}5$: $\phi = 2\times10^{-3}$ Wb.

#### Ítem c)

**Paso 4 — Paralelo al plano.** El campo es perpendicular a la normal: $\theta = 90^\circ$, $\cos90^\circ = 0$. $\phi = 0$: el campo "pasa de costado" y no atraviesa la espira.

</details>

</details>

**Respuesta:** a) $4\times10^{-3}$ Wb; b) $2\times10^{-3}$ Wb; c) 0.

</details>

---

### Ejercicio 28

**Nivel:** 🟢 Concepto · **Fuente:** ejercicio propio · **Tipo de la guía de resolución:** [8. Bobina en un campo que varía con el tiempo](guia-de-resolucion-6-induccion.md#8-bobina-en-un-campo-que-var%C3%ADa-con-el-tiempo)

Una bobina de 50 vueltas y 20 cm² de área, con resistencia total de 4 Ω, está quieta en un campo magnético uniforme perpendicular a sus vueltas y entrante (⊗). El campo crece de manera uniforme desde 0,1 T hasta 0,5 T en 0,2 s.

a) Calcule la fem inducida.

b) Calcule la corriente.

c) Indique el sentido de la corriente (horario o antihorario, visto desde el lector).

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Flujo φ.** El campo es uniforme y perpendicular a las vueltas, así que el flujo por cada vuelta es $\phi = B\ A$, con $A = 20\ \text{cm}^2 = 2\times10^{-3}$ m²:

$$\phi_{inicial} = 0{,}1\cdot2\times10^{-3}\ \text{Wb} = 2\times10^{-4}\ \text{Wb} \qquad \phi_{final} = 0{,}5\cdot2\times10^{-3}\ \text{Wb} = 1\times10^{-3}\ \text{Wb}$$

Como $B$ crece "de manera uniforme" (lineal), el flujo también crece lineal y su rapidez de cambio es constante:

$$\frac{d\phi}{dt} = \frac{\Delta\phi}{\Delta t} = \frac{1\times10^{-3} - 2\times10^{-4}}{0{,}2}\ \tfrac{\text{Wb}}{\text{s}} = 4\times10^{-3}\ \tfrac{\text{Wb}}{\text{s}}$$

#### Ítem a)

**Paso 2 — Fem.** Faraday con $N = 50$ vueltas:

$$\lvert\mathcal E\rvert = N\left\lvert\frac{d\phi}{dt}\right\rvert = 50\cdot4\times10^{-3}\ \text{V} = 0{,}2\ \text{V}$$

(Atajo para la próxima: como el área no cambia, $\dfrac{d\phi}{dt} = A\dfrac{dB}{dt}$, así que $\lvert\mathcal E\rvert = NA\left\lvert\dfrac{dB}{dt}\right\rvert$.)

#### Ítem b)

**Paso 3 — Corriente.** $I = \mathcal E/R = 0{,}2/4 = 0{,}05$ A.

#### Ítem c)

**Paso 4 — Sentido.** El flujo **entrante crece**. La corriente inducida se opone: produce campo **saliente** dentro de la bobina. Por la mano derecha (dedos siguiendo la corriente, pulgar = campo en el centro), un campo saliente lo produce una corriente **antihoraria**.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Una bobina (muchas vueltas de cable) quieta; lo que cambia es el campo, que crece.
- **a)** La tensión que aparece. **b)** La corriente que circula. **c)** Para qué lado gira esa corriente.

**La idea, desde cero.** **Ley de Faraday:** si cambia el flujo magnético que atraviesa un circuito, aparece en él una tensión llamada **fem inducida**, igual a la rapidez con que cambia ese flujo:

$$\mathcal E = -N\frac{d\phi}{dt}$$

($N$ = número de vueltas: cada vuelta aporta su fem y se suman, como pilas en serie). Si el circuito está cerrado, circula corriente $I = \mathcal E/R$ (ley de Ohm), sin ninguna pila. El signo menos es la **ley de Lenz**: la corriente inducida circula de modo de **oponerse al cambio** de flujo. Si el flujo crece, genera campo en contra; si decrece, genera campo a favor.

El **flujo magnético** $\phi$ mide cuánto campo atraviesa la superficie encerrada por cada vuelta. Si el campo es uniforme y perpendicular a la vuelta, es campo por área: $\phi = BA$. Se mide en weber (Wb = T m²).

Acá la bobina no se mueve; el flujo cambia porque cambia $B$.

**Paso 1 — Flujo φ.** El campo es uniforme y perpendicular a las vueltas, así que el flujo por cada vuelta es $\phi = B\ A$, con $A = 20\ \text{cm}^2 = 2\times10^{-3}$ m²:

$$\phi_{inicial} = 0{,}1\cdot2\times10^{-3}\ \text{Wb} = 2\times10^{-4}\ \text{Wb} \qquad \phi_{final} = 0{,}5\cdot2\times10^{-3}\ \text{Wb} = 1\times10^{-3}\ \text{Wb}$$

Como $B$ crece "de manera uniforme" (lineal), el flujo también crece lineal y su rapidez de cambio es constante:

$$\frac{d\phi}{dt} = \frac{\Delta\phi}{\Delta t} = \frac{1\times10^{-3} - 2\times10^{-4}}{0{,}2}\ \tfrac{\text{Wb}}{\text{s}} = 4\times10^{-3}\ \tfrac{\text{Wb}}{\text{s}}$$

#### Ítem a)

**Paso 2 — Fem.** Faraday con $N = 50$ vueltas:

$$\lvert\mathcal E\rvert = N\left\lvert\frac{d\phi}{dt}\right\rvert = 50\cdot4\times10^{-3}\ \text{V} = 0{,}2\ \text{V}$$

(Atajo para la próxima: como el área no cambia, $\dfrac{d\phi}{dt} = A\dfrac{dB}{dt}$, así que $\lvert\mathcal E\rvert = NA\left\lvert\dfrac{dB}{dt}\right\rvert$.)

#### Ítem b)

**Paso 3 — Corriente.** $I = \mathcal E/R = 0{,}2/4 = 0{,}05$ A.

#### Ítem c)

**Paso 4 — Sentido.** El flujo **entrante crece**. La corriente inducida se opone: produce campo **saliente** dentro de la bobina. Por la mano derecha (dedos siguiendo la corriente, pulgar = campo en el centro), un campo saliente lo produce una corriente **antihoraria**.

</details>

</details>

**Respuesta:** a) $\lvert\mathcal E\rvert = 0{,}2$ V; b) $I = 0{,}05$ A; c) antihorario.

</details>

---

### Ejercicio 29

**Nivel:** 🟢 Concepto · **Fuente:** ejercicio propio · **Tipo de la guía de resolución:** [10. Barra sobre rieles](guia-de-resolucion-6-induccion.md#10-barra-sobre-rieles)

Dos rieles metálicos horizontales y paralelos, separados 0,5 m, están unidos en su extremo izquierdo por una resistencia de 1,5 Ω. Sobre ellos se desliza hacia la derecha, a 3 m/s constantes, una barra metálica perpendicular a los rieles. Todo está en un campo magnético uniforme de 0,2 T entrante (⊗).

a) Calcule la fem inducida.

b) Calcule la corriente y su sentido de circulación.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Flujo φ.** Sea $x$ la distancia de la barra a la resistencia. El circuito es un rectángulo de lados $\ell = 0{,}5$ m y $x$, así que su área es $\ell x$. El campo es uniforme y perpendicular:

$$\phi = B\ell x = 0{,}2\cdot0{,}5\cdot x = 0{,}1\ x\ \text{Wb}\quad(x\text{ en metros})$$

La barra se aleja de la resistencia, así que $x$ crece a razón de $\dfrac{dx}{dt} = v = 3$ m/s.

#### Ítem a)

**Paso 2 — Fem.** Faraday, con una sola vuelta. $B$ y $\ell$ son fijos, así que derivar el flujo es derivar $x$:

$$\lvert\mathcal E\rvert = \left\lvert\frac{d\phi}{dt}\right\rvert = B\ell\frac{dx}{dt} = B\ell v = 0{,}2\cdot0{,}5\cdot3\ \text{V} = 0{,}3\ \text{V}$$

(Atajo para la próxima: $\mathcal E = B\ell v$ en cualquier barra sobre rieles con campo uniforme y perpendicular.)

**Otra forma, mirando la barra** (sale lo mismo). Los electrones libres de la barra se mueven con ella a velocidad $\vec v$, así que sienten la fuerza magnética $q\ \vec v\times\vec B$, que los empuja a lo largo de la barra. Eso hace de un campo eléctrico $\vec v\times\vec B$, de módulo $vB$ (porque $\vec v\perp\vec B$). La fem es su integral a lo largo de la barra:

$$\mathcal E = \int_0^\ell(\vec v\times\vec B)\cdot d\vec l = \int_0^\ell vB\ dl = B\ell v\ ✓$$

#### Ítem b)

**Paso 3 — Corriente.** $I = \mathcal E/R = 0{,}3/1{,}5 = 0{,}2$ A.

**Paso 4 — Sentido.** El área crece y el flujo **entrante crece**. La corriente inducida produce campo saliente adentro del rectángulo: sentido **antihorario**. Con la barra a la derecha, eso es: sube por la barra y baja por la resistencia. Control con $\vec v\times\vec B$: $\vec v = v\hat x$, $\vec B = -B\hat z$, $\hat x\times(-\hat z) = \hat y$: empuja las cargas positivas **hacia arriba** en la barra ✓.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Rieles + resistencia + barra forman un rectángulo cerrado. La barra se aleja de la resistencia, así que el rectángulo se agranda.
- **a)** La tensión que aparece. **b)** La corriente y para qué lado circula.

**La idea, desde cero.** **Ley de Faraday:** si cambia el flujo magnético que atraviesa un circuito, aparece en él una tensión llamada **fem inducida**, igual a la rapidez con que cambia ese flujo:

$$\mathcal E = -N\frac{d\phi}{dt}$$

($N$ = número de vueltas: cada vuelta aporta su fem y se suman, como pilas en serie). Si el circuito está cerrado, circula corriente $I = \mathcal E/R$ (ley de Ohm), sin ninguna pila. El signo menos es la **ley de Lenz**: la corriente inducida circula de modo de **oponerse al cambio** de flujo. Si el flujo crece, genera campo en contra; si decrece, genera campo a favor.

El **flujo magnético** $\phi$ mide cuánto campo atraviesa la superficie encerrada por el circuito. Si el campo es uniforme y perpendicular a esa superficie, es campo por área: $\phi = BA$, en weber (Wb = T m²).

Acá el campo es fijo; lo que cambia es el **área** del circuito, porque la barra se mueve. La barra funciona como una pila: es el único lugar donde "se genera" la tensión.

**Paso 1 — Flujo φ.** Sea $x$ la distancia de la barra a la resistencia. El circuito es un rectángulo de lados $\ell = 0{,}5$ m y $x$, así que su área es $\ell x$. El campo es uniforme y perpendicular:

$$\phi = B\ell x = 0{,}2\cdot0{,}5\cdot x = 0{,}1\ x\ \text{Wb}\quad(x\text{ en metros})$$

La barra se aleja de la resistencia, así que $x$ crece a razón de $\dfrac{dx}{dt} = v = 3$ m/s.

#### Ítem a)

**Paso 2 — Fem.** Faraday, con una sola vuelta. $B$ y $\ell$ son fijos, así que derivar el flujo es derivar $x$:

$$\lvert\mathcal E\rvert = \left\lvert\frac{d\phi}{dt}\right\rvert = B\ell\frac{dx}{dt} = B\ell v = 0{,}2\cdot0{,}5\cdot3\ \text{V} = 0{,}3\ \text{V}$$

(Atajo para la próxima: $\mathcal E = B\ell v$ en cualquier barra sobre rieles con campo uniforme y perpendicular.)

**Otra forma, mirando la barra** (sale lo mismo). Los electrones libres de la barra se mueven con ella a velocidad $\vec v$, así que sienten la fuerza magnética $q\ \vec v\times\vec B$, que los empuja a lo largo de la barra. Eso hace de un campo eléctrico $\vec v\times\vec B$, de módulo $vB$ (porque $\vec v\perp\vec B$). La fem es su integral a lo largo de la barra:

$$\mathcal E = \int_0^\ell(\vec v\times\vec B)\cdot d\vec l = \int_0^\ell vB\ dl = B\ell v\ ✓$$

#### Ítem b)

**Paso 3 — Corriente.** $I = \mathcal E/R = 0{,}3/1{,}5 = 0{,}2$ A.

**Paso 4 — Sentido.** El área crece y el flujo **entrante crece**. La corriente inducida produce campo saliente adentro del rectángulo: sentido **antihorario**. Con la barra a la derecha, eso es: sube por la barra y baja por la resistencia. Control con $\vec v\times\vec B$: $\vec v = v\hat x$, $\vec B = -B\hat z$, $\hat x\times(-\hat z) = \hat y$: empuja las cargas positivas **hacia arriba** en la barra ✓.

</details>

</details>

**Respuesta:** a) $\mathcal E = 0{,}3$ V; b) $I = 0{,}2$ A, en sentido antihorario (hacia arriba por la barra).

</details>

---

### Ejercicio 30

**Nivel:** 🟡 Práctica · **Fuente:** [Práctica de Inducción magnética, Ej. 10](../6%20-%20Inducci%C3%B3n%20Magn%C3%A9tica/practica.md#ejercicio-10) (enunciado textual de la guía de la cátedra) · **Tipo de la guía de resolución:** [10. Barra sobre rieles](guia-de-resolucion-6-induccion.md#10-barra-sobre-rieles)

La barra metálica de la figura desliza idealmente en contacto con un cuadro metálico en presencia de un campo magnético externo uniforme $\vec B = 0{,}5T\ (-\hat e_z)$. La resistencia eléctrica del conjunto es de 0,2 Ω, *L*=0,5m y velocidad de la barra es uniforme y vale $\vec v = 4\ m/seg\ (\hat e_x)$.

a) calcule el valor de la fem inducida;

b) indique y justifique el sentido de circulación de la corriente inducida;

c) calcule el valor de la fuerza externa que se requiere para mantener la velocidad constante;

d) calcule la potencia que se disipa por efecto Joule y compárela con la desarrollada por la fuerza externa.

![Figura del ejercicio 10](../6%20-%20Inducci%C3%B3n%20Magn%C3%A9tica/img/ej-10.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

#### Ítem a)

**Paso 1 — Flujo φ.** Sea $x$ la distancia de la barra al lado opuesto del marco. El circuito es un rectángulo de lados $L = 0{,}5$ m y $x$, con el campo uniforme y perpendicular:

$$\phi = BLx = 0{,}5\cdot0{,}5\cdot x = 0{,}25\ x\ \text{Wb}\quad(x\text{ en metros})$$

La barra avanza, así que $x$ crece a razón de $\dfrac{dx}{dt} = v = 4$ m/s.

**Paso 2 — Fem.** Faraday. $B$ y $L$ son fijos, así que derivar el flujo es derivar $x$:

$$\lvert\mathcal E\rvert = \left\lvert\frac{d\phi}{dt}\right\rvert = BL\frac{dx}{dt} = BLv = 0{,}5\cdot0{,}5\cdot4\ \text{V} = 1\ \text{V}$$

(Lo mismo da la fem de movimiento: las cargas de la barra se mueven con ella, sienten $q\ \vec v\times\vec B$ a lo largo de la barra, y $\displaystyle\int_0^L(\vec v\times\vec B)\cdot d\vec l = vBL$.)

#### Ítem b)

**Paso 3 — Sentido.** El área del circuito crece, y con ella el flujo **entrante**. La corriente se opone generando campo saliente: sentido **antihorario**.

#### Ítem c)

**Paso 4 — Corriente y fuerza.**

$$i = \frac{\mathcal E}{R} = \frac{1}{0{,}2} = 5\ \text{A} \qquad F = iLB = \frac{B^2L^2v}{R} = 5\cdot0{,}5\cdot0{,}5 = 1{,}25\ \text{N}$$

La fuerza magnética frena la barra ($-\hat e_x$); para mantener la velocidad, la externa tiene que ser igual y opuesta: $\vec F = 1{,}25$ N $\hat e_x$.

#### Ítem d)

**Paso 5 — Potencias.**

$$P_{Joule} = i^2R = 5^2\cdot0{,}2 = 5\ \text{W} \qquad P_{ext} = Fv = 1{,}25\cdot4 = 5\ \text{W}$$

Son iguales, $\dfrac{B^2L^2v^2}{R}$: toda la energía que pone el que empuja termina como calor.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Una barra de 0,5 m desliza a 4 m/s sobre un marco metálico, en un campo entrante de 0,5 T. Resistencia total 0,2 Ω.
- **a)** La fem. **b)** El sentido de la corriente. **c)** La fuerza externa para mantener la velocidad. **d)** La potencia disipada en calor, comparada con la de la fuerza externa.

**La idea, desde cero.** Barra, marco y resistencia forman un circuito cerrado: un rectángulo cuya área crece porque la barra se mueve. El **flujo magnético** $\phi$ mide cuánto campo atraviesa esa área; con un campo uniforme y perpendicular es campo por área, $\phi = BA$, en weber (Wb = T m²). La **ley de Faraday** dice que, si el flujo cambia, aparece en el circuito una tensión llamada **fem inducida**, igual a la rapidez con que cambia el flujo: $\mathcal E = -\dfrac{d\phi}{dt}$. La barra hace de pila y circula una corriente $i = \mathcal E/R$. El signo menos es la **ley de Lenz**: la corriente inducida se opone al cambio de flujo. La barra con corriente dentro del campo siente $i\ \vec\ell\times\vec B$, que la frena (también es Lenz). Para que vaya a velocidad constante, alguien tiene que empujar con una fuerza igual y opuesta. La energía se conserva: el trabajo por segundo del que empuja ($Fv$) termina convertido en calor en la resistencia ($i^2R$).

**Deducción de la fuerza sobre la barra** (atajo: $F = iLB$). Sobre cada pedacito de barra con corriente actúa $d\vec F = i\ d\vec l\times\vec B$. $i$ y $\vec B$ son constantes a lo largo de la barra, así que sumando queda $\vec F = i\ \vec L\times\vec B$, de módulo $iLB$ (la barra es perpendicular al campo). Con $i = \mathcal E/R = BLv/R$: $F = \dfrac{B^2L^2v}{R}$.

**Deducción de las potencias** (atajos: $P_{ext} = Fv$, $P_{Joule} = i^2R$). La potencia de una fuerza es fuerza por velocidad (trabajo por segundo): $Fv = \dfrac{B^2L^2v^2}{R}$. La potencia que se convierte en calor en la resistencia es $\mathcal Ei = i^2R = \dfrac{(BLv)^2}{R}$. Son iguales: la energía que pone el que empuja termina toda como calor.

**Resolución.**

#### Ítem a)

**Paso 1 — Flujo φ.** Sea $x$ la distancia de la barra al lado opuesto del marco. El circuito es un rectángulo de lados $L = 0{,}5$ m y $x$, con el campo uniforme y perpendicular:

$$\phi = BLx = 0{,}5\cdot0{,}5\cdot x = 0{,}25\ x\ \text{Wb}\quad(x\text{ en metros})$$

La barra avanza, así que $x$ crece a razón de $\dfrac{dx}{dt} = v = 4$ m/s.

**Paso 2 — Fem.** Faraday. $B$ y $L$ son fijos, así que derivar el flujo es derivar $x$:

$$\lvert\mathcal E\rvert = \left\lvert\frac{d\phi}{dt}\right\rvert = BL\frac{dx}{dt} = BLv = 0{,}5\cdot0{,}5\cdot4\ \text{V} = 1\ \text{V}$$

(Lo mismo da la fem de movimiento: las cargas de la barra se mueven con ella, sienten $q\ \vec v\times\vec B$ a lo largo de la barra, y $\displaystyle\int_0^L(\vec v\times\vec B)\cdot d\vec l = vBL$.)

#### Ítem b)

**Paso 3 — Sentido.** El área del circuito crece, y con ella el flujo **entrante**. La corriente se opone generando campo saliente: sentido **antihorario**.

#### Ítem c)

**Paso 4 — Corriente y fuerza.**

$$i = \frac{\mathcal E}{R} = \frac{1}{0{,}2} = 5\ \text{A} \qquad F = iLB = \frac{B^2L^2v}{R} = 5\cdot0{,}5\cdot0{,}5 = 1{,}25\ \text{N}$$

La fuerza magnética frena la barra ($-\hat e_x$); para mantener la velocidad, la externa tiene que ser igual y opuesta: $\vec F = 1{,}25$ N $\hat e_x$.

#### Ítem d)

**Paso 5 — Potencias.**

$$P_{Joule} = i^2R = 5^2\cdot0{,}2 = 5\ \text{W} \qquad P_{ext} = Fv = 1{,}25\cdot4 = 5\ \text{W}$$

Son iguales, $\dfrac{B^2L^2v^2}{R}$: toda la energía que pone el que empuja termina como calor.

</details>

</details>

**Respuesta:** a) $\mathcal E = 1$ V; b) la corriente inducida circula en sentido antihorario; c) $\vec F = 1{,}25$ N $\hat e_x$; d) $P = 5$ W (igual a la potencia de la fuerza externa).

</details>

---

### Ejercicio 31

**Nivel:** 🟡 Práctica · **Fuente:** [Práctica de Inducción magnética, Ej. 1](../6%20-%20Inducci%C3%B3n%20Magn%C3%A9tica/practica.md#ejercicio-1) (enunciado textual de la guía de la cátedra) · **Tipo de la guía de resolución:** [9. Espira junto a un hilo: flujo con integral](guia-de-resolucion-6-induccion.md#9-espira-junto-a-un-hilo-flujo-con-integral)

Por el conductor recto de la figura circula una corriente de 10A. Para los valores ab=cd=5cm; bc=da=2cm; L=1cm

a) calcule el valor del flujo que atraviesa a la espira abcd;

b) discuta si al invertir la corriente se modifica el resultado anterior;

c) calcule el valor del flujo que atraviesa a la espira abcd, pero suponiendo ahora que el lado bc es el que está enfrentado al cable;

d) suponga que en la situación (a) la superficie de la espira se redujera a la mitad ¿el flujo cambia a la mitad o depende de la manera geométrica en que se reduce la superficie?

![Figura del ejercicio 1](../6%20-%20Inducci%C3%B3n%20Magn%C3%A9tica/img/ej-01.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Por qué hay que integrar.** El campo del hilo, $B = \dfrac{\mu_0 i}{2\pi x}$, no es uniforme: depende de la distancia $x$. Se divide la espira en tiras paralelas al hilo, de ancho $dx$ y largo $c$ (el lado paralelo al hilo); en cada tira $B$ es constante.

$$\phi = \int_a^{a+b}\frac{\mu_0 i}{2\pi x}\ c\ dx = \frac{\mu_0 i c}{2\pi}\ln\left(\frac{a + b}{a}\right)$$

#### Ítem a)

**Paso 2.** El lado enfrentado al hilo es ab (5 cm, paralelo), a $a = L = 1$ cm, y la espira se extiende $b = 2$ cm:

$$\phi = \frac{4\pi\times10^{-7}\cdot10\cdot0{,}05}{2\pi}\ln\left(\frac{3}{1}\right)\ \text{Wb} = 10^{-7}\cdot1{,}0986\ \text{Wb} = 1{,}1\times10^{-7}\ \text{Wb}$$

#### Ítem b)

**Paso 3.** Si se invierte la corriente, $\vec B$ cambia de sentido y el flujo cambia de signo. Pero el signo depende de la orientación elegida para $d\vec S$, que también se puede invertir: el **módulo** no cambia.

#### Ítem c)

**Paso 4.** Ahora el lado paralelo al hilo es bc ($c = 2$ cm) y la espira se extiende $b = 5$ cm, desde $a = 1$ cm hasta 6 cm:

$$\phi = \frac{4\pi\times10^{-7}\cdot10\cdot0{,}02}{2\pi}\ln6\ \text{Wb} = 4\times10^{-8}\cdot1{,}792\ \text{Wb} = 7{,}17\times10^{-8}\ \text{Wb}$$

#### Ítem d)

**Paso 5.** Como $B$ no es uniforme, el flujo depende de **qué parte** del área se quita. Si se reduce el lado paralelo al hilo a la mitad, el flujo se reduce a la mitad; si se acorta la dimensión perpendicular, no (las partes cercanas al hilo pesan más).

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Un hilo recto con 10 A y, en el mismo plano, una espira rectangular de 5 cm × 2 cm, con su lado más cercano a 1 cm del hilo.
- **a)** El flujo a través de la espira. **b)** Si cambia al invertir la corriente. **c)** El flujo si la espira se gira y queda enfrentado el lado corto. **d)** Si al achicar la espira a la mitad el flujo también se reduce a la mitad.

**La idea, desde cero.** El **flujo magnético** mide cuánto campo atraviesa una superficie: si el campo es uniforme y perpendicular, es $B\cdot\text{área}$. El campo de un hilo infinito a distancia $x$ es $B = \dfrac{\mu_0 i}{2\pi x}$ (de Ampère, con una circunferencia de radio $x$: $B\cdot2\pi x = \mu_0 i$). No es uniforme: es más fuerte cerca del hilo. Por eso el flujo a través de una espira rectangular coplanar no es "$B$ por el área": se corta la espira en tiras paralelas al hilo, de ancho $dx$ y largo $c$, en cada una de las cuales $B$ es constante, y se suma: $\phi = \displaystyle\int_{x_1}^{x_2}\frac{\mu_0 i}{2\pi x}c\ dx = \frac{\mu_0 ic}{2\pi}\ln\frac{x_2}{x_1}$.

**Resolución.**

**Paso 1 — Por qué hay que integrar.** El campo del hilo, $B = \dfrac{\mu_0 i}{2\pi x}$, no es uniforme: depende de la distancia $x$. Se divide la espira en tiras paralelas al hilo, de ancho $dx$ y largo $c$ (el lado paralelo al hilo); en cada tira $B$ es constante.

$$\phi = \int_a^{a+b}\frac{\mu_0 i}{2\pi x}\ c\ dx = \frac{\mu_0 i c}{2\pi}\ln\left(\frac{a + b}{a}\right)$$

#### Ítem a)

**Paso 2.** El lado enfrentado al hilo es ab (5 cm, paralelo), a $a = L = 1$ cm, y la espira se extiende $b = 2$ cm:

$$\phi = \frac{4\pi\times10^{-7}\cdot10\cdot0{,}05}{2\pi}\ln\left(\frac{3}{1}\right)\ \text{Wb} = 10^{-7}\cdot1{,}0986\ \text{Wb} = 1{,}1\times10^{-7}\ \text{Wb}$$

#### Ítem b)

**Paso 3.** Si se invierte la corriente, $\vec B$ cambia de sentido y el flujo cambia de signo. Pero el signo depende de la orientación elegida para $d\vec S$, que también se puede invertir: el **módulo** no cambia.

#### Ítem c)

**Paso 4.** Ahora el lado paralelo al hilo es bc ($c = 2$ cm) y la espira se extiende $b = 5$ cm, desde $a = 1$ cm hasta 6 cm:

$$\phi = \frac{4\pi\times10^{-7}\cdot10\cdot0{,}02}{2\pi}\ln6\ \text{Wb} = 4\times10^{-8}\cdot1{,}792\ \text{Wb} = 7{,}17\times10^{-8}\ \text{Wb}$$

#### Ítem d)

**Paso 5.** Como $B$ no es uniforme, el flujo depende de **qué parte** del área se quita. Si se reduce el lado paralelo al hilo a la mitad, el flujo se reduce a la mitad; si se acorta la dimensión perpendicular, no (las partes cercanas al hilo pesan más).

</details>

</details>

**Respuesta:** a) $\phi = 1{,}1\times10^{-7}$ Wb; b) el valor no se modifica porque también puede invertirse $d\vec S$; c) $\phi = 7{,}17\times10^{-8}$ Wb; d) depende de la manera geométrica en que se reduce el área.

</details>

---

### Ejercicio 32

**Nivel:** 🟡 Práctica · **Fuente:** [Práctica de Inducción magnética, Ej. 20](../6%20-%20Inducci%C3%B3n%20Magn%C3%A9tica/practica-2.md#ejercicio-20) (enunciado textual de la guía de la cátedra) · **Tipo de la guía de resolución:** [9. Espira junto a un hilo: flujo con integral](guia-de-resolucion-6-induccion.md#9-espira-junto-a-un-hilo-flujo-con-integral)

A una distancia *d*= 25cm de un alambre recto infinito por el que circula una corriente *i* (t) se encuentra una bobina cuadrada de 100 vueltas y lado *a*=10cm.

a) para *i* (t) = 0,3 (1−e<sup>−βt</sup>) A (β=0,1 seg<sup>−1</sup>) y la espira en reposo respecto del alambre, calcule el valor absoluto de la fem inducida en función del tiempo e indique el sentido de circulación de la corriente inducida en la espira;

b) estime el tiempo que transcurre hasta que se anula la fem;

c) calcule el valor absoluto de la fem inducida en función de la posición e indique el sentido de circulación de la corriente inducida en la espira para *i*(t) = *i<sub>0</sub>* constante y la espira acercándose al alambre con velocidad constante *v*.

![Figura del ejercicio 20](../6%20-%20Inducci%C3%B3n%20Magn%C3%A9tica/img/ej-20.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Flujo φ por vuelta.** Cada vuelta es un cuadrado de lado $a$ con un lado paralelo al hilo, que se extiende desde la distancia $x$ hasta $x + a$. Se corta en tiras paralelas al hilo, de largo $a$ y ancho $dx'$; en cada tira el campo $\dfrac{\mu_0 i}{2\pi x'}$ es parejo y perpendicular, y su flujo es $B\ (a\ dx')$. Sumando:

$$\phi = \int_x^{x + a}\frac{\mu_0 i}{2\pi x'}\ a\ dx' = \frac{\mu_0 i a}{2\pi}\ln\left(\frac{x + a}{x}\right)$$

Por Faraday, cada una de las $N$ vueltas aporta $\dfrac{d\phi}{dt}$ y se suman, como pilas en serie: $\lvert\mathcal E\rvert = N\left\lvert\dfrac{d\phi}{dt}\right\rvert$.

#### Ítem a)

**Paso 2 (espira quieta en $x = d$).** La geometría está fija y solo cambia $i$. Con $d = 0{,}25$ m y $a = 0{,}1$ m:

$$\phi(t) = \frac{\mu_0 a}{2\pi}\ln\left(\frac{d + a}{d}\right)i(t) = 2\times10^{-7}\cdot0{,}1\cdot\ln(1{,}4)\cdot i(t)\ \text{Wb} = 6{,}73\times10^{-9}\ i(t)\ \text{Wb}$$

Derivando:

$$|\mathcal E| = N\frac{d\phi}{dt} = N\frac{\mu_0 a}{2\pi}\ln\left(\frac{d + a}{d}\right)\frac{di}{dt} \qquad \frac{di}{dt} = 0{,}3\ \beta\ e^{-\beta t}$$

$$|\mathcal E| = 100\cdot2\times10^{-7}\cdot0{,}1\cdot\ln(1{,}4)\cdot0{,}03\ e^{-\beta t}\ \text{V} = 2\times10^{-8}e^{-\beta t}\ \text{V}$$

Sentido: la corriente baja por el cable, así que a la derecha el campo es saliente, y **crece**. La corriente inducida genera campo entrante: sentido **horario**.

#### Ítem b)

**Paso 3.** $e^{-\beta t}$ es prácticamente nula para $\beta t \sim 5$, es decir $t\sim5/\beta = 50$ s. A partir de ahí la corriente es constante y la fem se anula.

#### Ítem c)

**Paso 4 (espira que se acerca).** Ahora la corriente es fija, $i_0$, y lo que cambia es $x$, con $dx/dt = -v$. El flujo por vuelta del Paso 1 es $\phi = \dfrac{\mu_0 i_0 a}{2\pi}\ln\left(\dfrac{x + a}{x}\right)$, y se deriva con la regla de la cadena, $\dfrac{d\phi}{dt} = \dfrac{d\phi}{dx}\dfrac{dx}{dt}$:

$$\frac{d}{dx}\ln\left(\frac{x + a}{x}\right) = \frac{1}{x + a} - \frac1x = -\frac{a}{x(x + a)}$$

$$|\mathcal E| = N\left\lvert\frac{d\phi}{dt}\right\rvert = N\frac{\mu_0 i_0 a}{2\pi}\ \frac{1}{a + x}\left(\frac ax\right)v$$

Al acercarse, el flujo saliente crece: sentido **horario**.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Un hilo y, a 25 cm, una bobina cuadrada de 100 vueltas y 10 cm de lado.
- **a)** Con la corriente $0{,}3(1 - e^{-\beta t})$ y la bobina quieta: fem y sentido. **b)** Cuándo se anula la fem. **c)** Con la corriente fija y la bobina acercándose a velocidad $v$: fem y sentido.

**La idea, desde cero.** **Ley de Faraday:** si cambia el flujo magnético que atraviesa un circuito, aparece en él una tensión (fem inducida) igual a la rapidez con que cambia ese flujo, $\mathcal E = -\dfrac{d\phi}{dt}$ (por $N$ si hay $N$ vueltas). Si el circuito está cerrado, circula corriente, $i = \mathcal E/R$, sin necesidad de pila. El **flujo** es cuánto campo atraviesa la superficie del circuito: $\phi = \iint\vec B\cdot d\vec A$, que con un campo uniforme y perpendicular es simplemente $B\cdot\text{área}$. **Lenz** da el sentido: la corriente inducida circula de modo de oponerse al cambio. Si el flujo crece, genera campo en contra; si decrece, genera campo a favor. El campo de un hilo infinito a distancia $x$ es $B = \dfrac{\mu_0 i}{2\pi x}$ (de Ampère, con una circunferencia de radio $x$: $B\cdot2\pi x = \mu_0 i$). No es uniforme: es más fuerte cerca del hilo. Por eso el flujo a través de una espira rectangular coplanar no es "$B$ por el área": se corta la espira en tiras paralelas al hilo, de ancho $dx$ y largo $c$, en cada una de las cuales $B$ es constante, y se suma: $\phi = \displaystyle\int_{x_1}^{x_2}\frac{\mu_0 i}{2\pi x}c\ dx = \frac{\mu_0 ic}{2\pi}\ln\frac{x_2}{x_1}$. El flujo puede cambiar porque cambia la corriente (se deriva respecto de $t$) o porque cambia la distancia (regla de la cadena con $dx/dt = -v$).

**Resolución.**

**Paso 1 — Flujo φ por vuelta.** Cada vuelta es un cuadrado de lado $a$ con un lado paralelo al hilo, que se extiende desde la distancia $x$ hasta $x + a$. Se corta en tiras paralelas al hilo, de largo $a$ y ancho $dx'$; en cada tira el campo $\dfrac{\mu_0 i}{2\pi x'}$ es parejo y perpendicular, y su flujo es $B\ (a\ dx')$. Sumando:

$$\phi = \int_x^{x + a}\frac{\mu_0 i}{2\pi x'}\ a\ dx' = \frac{\mu_0 i a}{2\pi}\ln\left(\frac{x + a}{x}\right)$$

Por Faraday, cada una de las $N$ vueltas aporta $\dfrac{d\phi}{dt}$ y se suman, como pilas en serie: $\lvert\mathcal E\rvert = N\left\lvert\dfrac{d\phi}{dt}\right\rvert$.

#### Ítem a)

**Paso 2 (espira quieta en $x = d$).** La geometría está fija y solo cambia $i$. Con $d = 0{,}25$ m y $a = 0{,}1$ m:

$$\phi(t) = \frac{\mu_0 a}{2\pi}\ln\left(\frac{d + a}{d}\right)i(t) = 2\times10^{-7}\cdot0{,}1\cdot\ln(1{,}4)\cdot i(t)\ \text{Wb} = 6{,}73\times10^{-9}\ i(t)\ \text{Wb}$$

Derivando:

$$|\mathcal E| = N\frac{d\phi}{dt} = N\frac{\mu_0 a}{2\pi}\ln\left(\frac{d + a}{d}\right)\frac{di}{dt} \qquad \frac{di}{dt} = 0{,}3\ \beta\ e^{-\beta t}$$

$$|\mathcal E| = 100\cdot2\times10^{-7}\cdot0{,}1\cdot\ln(1{,}4)\cdot0{,}03\ e^{-\beta t}\ \text{V} = 2\times10^{-8}e^{-\beta t}\ \text{V}$$

Sentido: la corriente baja por el cable, así que a la derecha el campo es saliente, y **crece**. La corriente inducida genera campo entrante: sentido **horario**.

#### Ítem b)

**Paso 3.** $e^{-\beta t}$ es prácticamente nula para $\beta t \sim 5$, es decir $t\sim5/\beta = 50$ s. A partir de ahí la corriente es constante y la fem se anula.

#### Ítem c)

**Paso 4 (espira que se acerca).** Ahora la corriente es fija, $i_0$, y lo que cambia es $x$, con $dx/dt = -v$. El flujo por vuelta del Paso 1 es $\phi = \dfrac{\mu_0 i_0 a}{2\pi}\ln\left(\dfrac{x + a}{x}\right)$, y se deriva con la regla de la cadena, $\dfrac{d\phi}{dt} = \dfrac{d\phi}{dx}\dfrac{dx}{dt}$:

$$\frac{d}{dx}\ln\left(\frac{x + a}{x}\right) = \frac{1}{x + a} - \frac1x = -\frac{a}{x(x + a)}$$

$$|\mathcal E| = N\left\lvert\frac{d\phi}{dt}\right\rvert = N\frac{\mu_0 i_0 a}{2\pi}\ \frac{1}{a + x}\left(\frac ax\right)v$$

Al acercarse, el flujo saliente crece: sentido **horario**.

</details>

</details>

**Respuesta:**

- a) $|\mathcal E| = 2\times10^{-8}e^{-\beta t}$ V; la corriente inducida circula en sentido horario porque tiende a generar un flujo que disminuya el flujo externo, que crece.
- b) La función $e^{-\beta t}$ se hace prácticamente nula para $\beta t\sim5$, de modo tal que la corriente se hace constante en $t\sim5/\beta = 50$ s y, con $i$ constante, se anula la fem inducida.
- c) $|\mathcal E| = N\dfrac{\mu_0 i_0 a}{2\pi}\dfrac{1}{a + x}\left(\dfrac ax\right)v$; la corriente inducida circula en sentido horario porque tiende a generar un flujo que disminuya el flujo externo, que crece porque la espira se acerca al alambre.

</details>

---

### Ejercicio 33

**Nivel:** 🟡 Práctica · **Fuente:** ejercicio propio · **Tipo de la guía de resolución:** [11. Barra que se mueve junto a un hilo](guia-de-resolucion-6-induccion.md#11-barra-que-se-mueve-junto-a-un-hilo)

Por un hilo recto vertical muy largo circula una corriente de 10 A hacia arriba. A su derecha hay una barra metálica horizontal de 20 cm, perpendicular al hilo, cuyo extremo más cercano está a 2 cm del hilo. La barra se mueve hacia arriba (paralela al hilo) a 5 m/s.

a) Calcule la diferencia de potencial entre los extremos de la barra.

b) ¿Cuál de los dos extremos está a mayor potencial?

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

#### Ítem a)

**Paso 1 — Flujo φ a través de lo barrido.** En un tiempo $t$ la barra sube $vt$ y barre un rectángulo que va de $r = d$ a $r = d + \ell$ (distancias al hilo) y tiene alto $vt$. El campo del hilo no es uniforme: cambia con $r$. Se corta el rectángulo en tiras paralelas al hilo, de ancho $dr$ y alto $vt$; en cada tira $B = \dfrac{\mu_0 I}{2\pi r}$ es parejo y perpendicular, y el flujo de la tira es $B\ (vt\ dr)$. Sumando todas:

$$\phi(t) = \int_d^{d + \ell}\frac{\mu_0 I}{2\pi r}\ vt\ dr = \frac{\mu_0 I\ vt}{2\pi}\int_d^{d + \ell}\frac{dr}{r} = \frac{\mu_0 I\ vt}{2\pi}\ln\frac{d + \ell}{d}$$

**Paso 2 — Fem.** En $\phi(t)$ lo único que depende del tiempo es $t$, así que la derivada es el factor que lo acompaña (atajo: $\mathcal E = \dfrac{\mu_0 Iv}{2\pi}\ln\dfrac{d + \ell}{d}$):

$$\mathcal E = \frac{d\phi}{dt} = \frac{\mu_0 Iv}{2\pi}\ln\frac{d + \ell}{d}$$

Con $d = 0{,}02$ m, $d + \ell = 0{,}22$ m y $\dfrac{\mu_0}{2\pi} = 2\times10^{-7}$:

$$\mathcal E = 2\times10^{-7}\cdot10\cdot5\cdot\ln11\ \text{V} = 10^{-5}\cdot2{,}398\ \text{V} = 2{,}40\times10^{-5}\ \text{V} = 24\ \mu\text{V}$$

**Otra forma, mirando la barra** (sale lo mismo y sirve para la polaridad). La velocidad es paralela al hilo y el campo es perpendicular al plano, así que $\vec v\perp\vec B$ y $\vec v\times\vec B$ tiene módulo $vB(r)$ y apunta a lo largo de la barra. Integrando a lo largo de la barra: $\displaystyle\int_d^{d + \ell}v\ \frac{\mu_0 I}{2\pi r}\ dr = \frac{\mu_0 Iv}{2\pi}\ln\frac{d + \ell}{d}$ ✓.

#### Ítem b)

**Paso 3 — Polaridad.** Ejes: $\hat x$ a la derecha, $\hat y$ hacia arriba, $\hat z$ saliente. A la derecha del hilo el campo es entrante, $\vec B = -B\hat z$. La barra sube, $\vec v = v\hat y$:

$$\vec v\times\vec B = vB\ \hat y\times(-\hat z) = -vB\ \hat x$$

Empuja las cargas positivas hacia $-\hat x$, o sea **hacia el hilo**. El extremo **más cercano** al hilo queda a mayor potencial.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Una barra suelta (no forma un circuito) que se mueve dentro del campo del hilo.
- **a)** La tensión entre sus puntas. **b)** Cuál punta queda "positiva".

**La idea, desde cero.** Cuando un metal se mueve dentro de un campo magnético, sus cargas libres se mueven con él y sienten la fuerza $q\ \vec v\times\vec B$. Esa fuerza las empuja a lo largo de la barra: se acumulan cargas positivas en una punta y negativas en la otra, y aparece una diferencia de potencial, como en una pila. No circula corriente porque no hay circuito. Esa tensión es la **fem de movimiento**: la integral de $\vec v\times\vec B$ (que hace de campo eléctrico) a lo largo de la barra.

La dificultad es que el campo del hilo **no es uniforme**: es más fuerte cerca del hilo. Cada pedacito de barra empuja con distinta fuerza, y por eso hay que integrar.

**Cómo usar Faraday si la barra no forma un circuito.** La **ley de Faraday** dice que la fem es la rapidez con que cambia el **flujo magnético** $\phi$, que mide cuánto campo atraviesa una superficie: $\lvert\mathcal E\rvert = \left\lvert\dfrac{d\phi}{dt}\right\rvert$. Si el campo es uniforme y perpendicular, el flujo es campo por área. Una barra suelta no encierra ninguna superficie, pero al moverse **barre** una: el rectángulo que va dejando atrás. La fem entre sus extremos es la rapidez con que crece el flujo a través de lo barrido. Es como si se cerrara el circuito con cables quietos, que no aportan fem.

**Deducción del campo del hilo** (atajo: $B = \dfrac{\mu_0 I}{2\pi r}$). Ampère sobre una circunferencia de radio $r$ centrada en el hilo: $B\cdot2\pi r = \mu_0 I$.

#### Ítem a)

**Paso 1 — Flujo φ a través de lo barrido.** En un tiempo $t$ la barra sube $vt$ y barre un rectángulo que va de $r = d$ a $r = d + \ell$ (distancias al hilo) y tiene alto $vt$. El campo del hilo no es uniforme: cambia con $r$. Se corta el rectángulo en tiras paralelas al hilo, de ancho $dr$ y alto $vt$; en cada tira $B = \dfrac{\mu_0 I}{2\pi r}$ es parejo y perpendicular, y el flujo de la tira es $B\ (vt\ dr)$. Sumando todas:

$$\phi(t) = \int_d^{d + \ell}\frac{\mu_0 I}{2\pi r}\ vt\ dr = \frac{\mu_0 I\ vt}{2\pi}\int_d^{d + \ell}\frac{dr}{r} = \frac{\mu_0 I\ vt}{2\pi}\ln\frac{d + \ell}{d}$$

**Paso 2 — Fem.** En $\phi(t)$ lo único que depende del tiempo es $t$, así que la derivada es el factor que lo acompaña (atajo: $\mathcal E = \dfrac{\mu_0 Iv}{2\pi}\ln\dfrac{d + \ell}{d}$):

$$\mathcal E = \frac{d\phi}{dt} = \frac{\mu_0 Iv}{2\pi}\ln\frac{d + \ell}{d}$$

Con $d = 0{,}02$ m, $d + \ell = 0{,}22$ m y $\dfrac{\mu_0}{2\pi} = 2\times10^{-7}$:

$$\mathcal E = 2\times10^{-7}\cdot10\cdot5\cdot\ln11\ \text{V} = 10^{-5}\cdot2{,}398\ \text{V} = 2{,}40\times10^{-5}\ \text{V} = 24\ \mu\text{V}$$

**Otra forma, mirando la barra** (sale lo mismo y sirve para la polaridad). La velocidad es paralela al hilo y el campo es perpendicular al plano, así que $\vec v\perp\vec B$ y $\vec v\times\vec B$ tiene módulo $vB(r)$ y apunta a lo largo de la barra. Integrando a lo largo de la barra: $\displaystyle\int_d^{d + \ell}v\ \frac{\mu_0 I}{2\pi r}\ dr = \frac{\mu_0 Iv}{2\pi}\ln\frac{d + \ell}{d}$ ✓.

#### Ítem b)

**Paso 3 — Polaridad.** Ejes: $\hat x$ a la derecha, $\hat y$ hacia arriba, $\hat z$ saliente. A la derecha del hilo el campo es entrante, $\vec B = -B\hat z$. La barra sube, $\vec v = v\hat y$:

$$\vec v\times\vec B = vB\ \hat y\times(-\hat z) = -vB\ \hat x$$

Empuja las cargas positivas hacia $-\hat x$, o sea **hacia el hilo**. El extremo **más cercano** al hilo queda a mayor potencial.

</details>

</details>

**Respuesta:** a) $\mathcal E = 24\ \mu\text{V}$; b) el extremo más cercano al hilo.

</details>

---

### Ejercicio 34

**Nivel:** 🟡 Práctica · **Fuente:** [Práctica de Inducción magnética, Ej. 8](../6%20-%20Inducci%C3%B3n%20Magn%C3%A9tica/practica.md#ejercicio-8) (enunciado textual de la guía de la cátedra) · **Tipo de la guía de resolución:** [12. Barra que gira](guia-de-resolucion-6-induccion.md#12-barra-que-gira)

La barra metálica de longitud *L* de la figura gira con velocidad angular constante ω solidaria al pivote *P*, sumergida en un campo magnético uniforme $\vec B = B_0\ (-\hat e_z)$.

a) halle la expresión de la fem inducida en la barra;

b) indique el sentido de circulación que tendría la corriente inducida en la barra.

![Figura del ejercicio 8](../6%20-%20Inducci%C3%B3n%20Magn%C3%A9tica/img/ej-08.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

#### Ítem a)

**Paso 1 — Área barrida.** En un tiempo $t$ la barra gira un ángulo $\theta = \omega t$. Un sector circular de radio $L$ y ángulo $\theta$ (en radianes) es la fracción $\dfrac{\theta}{2\pi}$ del círculo entero, de área $\pi L^2$, así que su área es $\tfrac12L^2\theta$:

$$A(t) = \tfrac12L^2\omega t$$

**Paso 2 — Flujo φ.** El campo es uniforme y perpendicular al plano de giro:

$$\phi(t) = B_0\ A(t) = \tfrac12B_0L^2\omega t$$

**Paso 3 — Fem.** En $\phi(t)$ lo único que depende del tiempo es $t$ (atajo: $\mathcal E = \tfrac12B\omega L^2$):

$$|\mathcal E| = \frac{d\phi}{dt} = \frac{B_0L^2\omega}{2}$$

(Lo mismo da la fem de movimiento: el punto a distancia $r$ del pivote se mueve con $v = \omega r$, perpendicular a la barra y a $\vec B$, así que $\lvert\vec v\times\vec B\rvert = \omega rB_0$ y $\displaystyle\int_0^L\omega rB_0\ dr = \frac{B_0L^2\omega}{2}$ ✓.)

#### Ítem b)

**Paso 4 — Sentido.** Un punto a distancia $r$ del pivote tiene $\vec v = \omega r\ \hat e_\phi$ (gira en sentido antihorario). Con $\hat e_\phi\times(-\hat e_z) = -\hat e_R$:

$$\vec v\times\vec B = \omega rB_0\ (-\hat e_R)$$

Apunta **hacia el pivote**: empuja las cargas positivas hacia P, así que la corriente inducida circularía en sentido radial **entrante**, hacia el pivote.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Una barra de largo $L$ gira con velocidad angular $\omega$ alrededor de un pivote P, en un campo uniforme entrante.
- **a)** La fem entre sus extremos. **b)** El sentido de la corriente inducida.

**La idea, desde cero.** La **ley de Faraday** dice que aparece una tensión (fem inducida) cuando cambia el **flujo magnético** $\phi$, que mide cuánto campo atraviesa una superficie. Con un campo uniforme y perpendicular, el flujo es campo por área, $\phi = BA$, y la fem es su rapidez de cambio: $\lvert\mathcal E\rvert = \left\lvert\dfrac{d\phi}{dt}\right\rvert$. Una barra sola no encierra ninguna superficie, pero al girar **barre** una: un sector circular, como el limpiaparabrisas de un auto. La fem entre sus extremos es la rapidez con que crece el flujo a través de lo barrido. Para el sentido se mira la fuerza sobre las cargas de la barra: se mueven con ella, sienten $q\ \vec v\times\vec B$, y esa fuerza las empuja a lo largo de la barra.

**Resolución.**

#### Ítem a)

**Paso 1 — Área barrida.** En un tiempo $t$ la barra gira un ángulo $\theta = \omega t$. Un sector circular de radio $L$ y ángulo $\theta$ (en radianes) es la fracción $\dfrac{\theta}{2\pi}$ del círculo entero, de área $\pi L^2$, así que su área es $\tfrac12L^2\theta$:

$$A(t) = \tfrac12L^2\omega t$$

**Paso 2 — Flujo φ.** El campo es uniforme y perpendicular al plano de giro:

$$\phi(t) = B_0\ A(t) = \tfrac12B_0L^2\omega t$$

**Paso 3 — Fem.** En $\phi(t)$ lo único que depende del tiempo es $t$ (atajo: $\mathcal E = \tfrac12B\omega L^2$):

$$|\mathcal E| = \frac{d\phi}{dt} = \frac{B_0L^2\omega}{2}$$

(Lo mismo da la fem de movimiento: el punto a distancia $r$ del pivote se mueve con $v = \omega r$, perpendicular a la barra y a $\vec B$, así que $\lvert\vec v\times\vec B\rvert = \omega rB_0$ y $\displaystyle\int_0^L\omega rB_0\ dr = \frac{B_0L^2\omega}{2}$ ✓.)

#### Ítem b)

**Paso 4 — Sentido.** Un punto a distancia $r$ del pivote tiene $\vec v = \omega r\ \hat e_\phi$ (gira en sentido antihorario). Con $\hat e_\phi\times(-\hat e_z) = -\hat e_R$:

$$\vec v\times\vec B = \omega rB_0\ (-\hat e_R)$$

Apunta **hacia el pivote**: empuja las cargas positivas hacia P, así que la corriente inducida circularía en sentido radial **entrante**, hacia el pivote.

</details>

</details>

**Respuesta:** a) $\mathcal E = B_0L^2\omega/2$; b) en sentido radial entrante, hacia el pivote P.

</details>

---

### Ejercicio 35

**Nivel:** 🟡 Práctica · **Fuente:** [Práctica de Inducción magnética, Ej. 16](../6%20-%20Inducci%C3%B3n%20Magn%C3%A9tica/practica-2.md#ejercicio-16) (enunciado textual de la guía de la cátedra) · **Tipo de la guía de resolución:** [13. Autoinductancia e inductancia mutua de solenoides](guia-de-resolucion-6-induccion.md#13-autoinductancia-e-inductancia-mutua-de-solenoides)

Por una bobina de 2 cm de radio y 40 cm de longitud, que tiene arrolladas 2000 vueltas de alambre, circula una corriente *i* (t)=*2 sen (100π t)*. Calcule: a) el valor del coeficiente de autoinducción *L* de la bobina; b) la fem autoinducida en función del tiempo.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Campo adentro.** Se aproxima por solenoide largo ($40\ \text{cm} \gg 2\ \text{cm}$). Con $n = N/\ell = 2000/0{,}4 = 5000$ vueltas por metro:

$$B(t) = \mu_0 n\ i(t) = 4\pi\times10^{-7}\cdot5000\cdot i(t)\ \text{T} = 6{,}28\times10^{-3}\ i(t)\ \text{T}$$

**Paso 2 — Flujo φ por vuelta.** El **flujo** mide cuánto campo atraviesa cada vuelta. Adentro el campo es uniforme y perpendicular a las vueltas, así que es campo por área, con $A = \pi r^2 = \pi\cdot0{,}02^2 = 1{,}257\times10^{-3}$ m²:

$$\phi(t) = B(t)\ A = 6{,}28\times10^{-3}\cdot1{,}257\times10^{-3}\ i(t)\ \text{Wb} = 7{,}90\times10^{-6}\ i(t)\ \text{Wb}$$

#### Ítem a)

**Paso 3 — Inductancia.** Por definición, el flujo total de las $N$ vueltas es $N\phi = Li$:

$$L = \frac{N\phi}{i} = 2000\cdot7{,}90\times10^{-6}\ \text{H} = 15{,}8\ \text{mH}$$

(En letras: $L = \dfrac{N\cdot\mu_0\frac N\ell i\cdot\pi r^2}{i} = \mu_0\dfrac{N^2}{\ell}\pi r^2$.)

#### Ítem b)

**Paso 4 — Flujo en función del tiempo.** Con $i(t) = 2\ \mathrm{sen}\ (100\pi t)$:

$$\phi(t) = 7{,}90\times10^{-6}\cdot2\ \mathrm{sen}\ (100\pi t)\ \text{Wb} = 1{,}579\times10^{-5}\ \mathrm{sen}\ (100\pi t)\ \text{Wb}$$

**Paso 5 — Fem autoinducida.** Faraday en las $N$ vueltas de la propia bobina, derivando el seno ($\dfrac{d}{dt}\mathrm{sen}\ (100\pi t) = 100\pi\cos(100\pi t)$):

$$\mathcal E = -N\frac{d\phi}{dt} = -2000\cdot1{,}579\times10^{-5}\cdot100\pi\cos(100\pi t)\ \text{V} = -9{,}92\cos(100\pi t)\ \text{V}$$

Es lo mismo que $\mathcal E = -L\dfrac{di}{dt}$, porque $N\phi = Li$.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Una bobina de radio 2 cm, largo 40 cm y 2000 vueltas, con corriente $i(t) = 2\sin(100\pi t)$.
- **a)** Su coeficiente de autoinducción $L$. **b)** La fem autoinducida en función del tiempo.

**La idea, desde cero.** Una bobina con corriente produce campo, y ese campo atraviesa sus propias vueltas. La **autoinductancia** $L$ es el flujo propio total por cada ampere: $N\phi = Li$. Para un solenoide largo, adentro $B = \mu_0\frac N\ell i$ (Ampère), y cada vuelta tiene flujo $B\pi r^2$, así que $L = \dfrac{N\cdot\mu_0\frac N\ell i\cdot\pi r^2}{i} = \dfrac{\mu_0N^2\pi r^2}{\ell}$. Si la corriente cambia, el flujo propio cambia y, por Faraday, aparece la fem autoinducida $\mathcal E = -L\ di/dt$.

**Deducción del campo del solenoide** (atajo: $B = \mu_0\dfrac N\ell i$). Ampère con un rectángulo con un lado de largo $\ell'$ adentro (paralelo al eje) y el opuesto afuera: adentro aporta $B\ell'$, afuera $B\approx0$, y los lados perpendiculares no aportan. Encierra $\frac N\ell\ell'$ vueltas: $B\ell' = \mu_0\frac N\ell\ell' i$.

**Deducción de la fem autoinducida** (atajo: $\mathcal E = -L\dfrac{di}{dt}$). Faraday aplicado a la propia bobina: $\mathcal E = -\dfrac{d(N\phi)}{dt} = -\dfrac{d(Li)}{dt} = -L\dfrac{di}{dt}$, con $L$ constante. Para $i = 2\ \mathrm{sen}\ (100\pi t)$: $\dfrac{di}{dt} = 200\pi\cos(100\pi t)$.

**Resolución.**

**Paso 1 — Campo adentro.** Se aproxima por solenoide largo ($40\ \text{cm} \gg 2\ \text{cm}$). Con $n = N/\ell = 2000/0{,}4 = 5000$ vueltas por metro:

$$B(t) = \mu_0 n\ i(t) = 4\pi\times10^{-7}\cdot5000\cdot i(t)\ \text{T} = 6{,}28\times10^{-3}\ i(t)\ \text{T}$$

**Paso 2 — Flujo φ por vuelta.** El **flujo** mide cuánto campo atraviesa cada vuelta. Adentro el campo es uniforme y perpendicular a las vueltas, así que es campo por área, con $A = \pi r^2 = \pi\cdot0{,}02^2 = 1{,}257\times10^{-3}$ m²:

$$\phi(t) = B(t)\ A = 6{,}28\times10^{-3}\cdot1{,}257\times10^{-3}\ i(t)\ \text{Wb} = 7{,}90\times10^{-6}\ i(t)\ \text{Wb}$$

#### Ítem a)

**Paso 3 — Inductancia.** Por definición, el flujo total de las $N$ vueltas es $N\phi = Li$:

$$L = \frac{N\phi}{i} = 2000\cdot7{,}90\times10^{-6}\ \text{H} = 15{,}8\ \text{mH}$$

(En letras: $L = \dfrac{N\cdot\mu_0\frac N\ell i\cdot\pi r^2}{i} = \mu_0\dfrac{N^2}{\ell}\pi r^2$.)

#### Ítem b)

**Paso 4 — Flujo en función del tiempo.** Con $i(t) = 2\ \mathrm{sen}\ (100\pi t)$:

$$\phi(t) = 7{,}90\times10^{-6}\cdot2\ \mathrm{sen}\ (100\pi t)\ \text{Wb} = 1{,}579\times10^{-5}\ \mathrm{sen}\ (100\pi t)\ \text{Wb}$$

**Paso 5 — Fem autoinducida.** Faraday en las $N$ vueltas de la propia bobina, derivando el seno ($\dfrac{d}{dt}\mathrm{sen}\ (100\pi t) = 100\pi\cos(100\pi t)$):

$$\mathcal E = -N\frac{d\phi}{dt} = -2000\cdot1{,}579\times10^{-5}\cdot100\pi\cos(100\pi t)\ \text{V} = -9{,}92\cos(100\pi t)\ \text{V}$$

Es lo mismo que $\mathcal E = -L\dfrac{di}{dt}$, porque $N\phi = Li$.

</details>

</details>

**Respuesta:** a) $L = 15{,}8$ mH; b) $\mathcal E(t) = 200\pi L\cos(100\pi t)$ (en módulo, ≈ 9,9 V × cos(100πt))

</details>

---

Continúa en la [parte 2](guia-de-ejercicios-6-induccion-2.md) (ejercicios 36 a 44 y 56).

---

[← Unidad 5](guia-de-ejercicios-5-magnetostatica.md) · [Índice de la guía de ejercicios](guia-de-ejercicios.md) · [Unidad 7 →](guia-de-ejercicios-7-alterna.md)
