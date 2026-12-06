# Tema 2 — Electrostática: ejercicios resueltos (parte 2)

Ejercicios 13 a 25. [← Parte 1](practica.md) (ejercicios 1 a 12, con la introducción y el índice de ejercicios). Sigue en la [parte 3](practica-3.md) (ejercicios 26 a 36).

---

### Ejercicio 13

La configuración de cargas de la figura consiste en un anillo de radio *R,* uniformemente cargado con densidad de carga *λ<sub>1</sub>* (*λ<sub>1</sub>>0*) y un alambre de longitud *2L* que pasa por el centro del anillo y está cargado con densidad de carga variable, de la forma *λ<sub>2</sub>= β λ<sub>0</sub> x<sup>2</sup>*. (β es un coeficiente de valor unidad y dimensiones m<sup>−2</sup>, que se incorpora al solo efecto de ajustar las unidades). Sabiendo que la carga total de la configuración vale cero, halle la expresión de λ<sub>0</sub> en función del radio *R* del anillo, de *L* y de λ<sub>1</sub>.

![Figura del ejercicio 13](img/ej-13.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Carga del anillo.** $Q_1 = \lambda_1\cdot2\pi R$.

**Paso 2 — Carga del alambre** (de $-L$ a $L$):

$$Q_2 = \int_{-L}^{L}\beta\lambda_0x^2\ dx = \beta\lambda_0\ \frac{2L^3}{3}$$

**Paso 3 — Carga total nula.**

$$2\pi R\lambda_1 + \frac{2\beta\lambda_0L^3}{3} = 0 \quad\Rightarrow\quad \lambda_0 = -\frac{3\pi R\lambda_1}{\beta L^3}$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Un anillo de radio $R$ con carga uniforme $\lambda_1 > 0$ y un alambre de largo $2L$ que lo atraviesa, con densidad $\lambda_2 = \beta\lambda_0x^2$.
- **Qué piden:** el valor de $\lambda_0$ para que la carga total sea cero.

**La idea, desde cero.** La carga de un objeto con densidad lineal $\lambda$ es la suma de las cargas de sus pedacitos: $Q = \int\lambda\ dl$. Si $\lambda$ es constante, es $\lambda$ por la longitud. Si varía, hay que integrar. La carga total es la suma de las dos.

**Resolución explicada.**

**Paso 1 — Anillo.** Densidad constante por longitud $2\pi R$: $Q_1 = 2\pi R\lambda_1$.

**Paso 2 — Alambre.** $Q_2 = \int_{-L}^{L}\beta\lambda_0x^2\ dx = \beta\lambda_0\frac{x^3}{3}\Big|_{-L}^{L} = \frac{2\beta\lambda_0L^3}{3}$.

**Paso 3 — Suma nula.** $2\pi R\lambda_1 + \frac{2\beta\lambda_0L^3}{3} = 0$, de donde $\lambda_0 = -\frac{3\pi R\lambda_1}{\beta L^3}$. Sale negativo: el alambre tiene que tener la carga opuesta a la del anillo.

</details>

</details>

**Respuesta:** $\lambda_0 = -3\pi R\lambda_1/(\beta L^3)$

</details>

---

### Ejercicio 14

La partícula de la figura, de masa *m* y carga *q* > 0 se halla frente a un plano infinito cargado con distribución uniforme de carga de densidad *σ* > 0 y en el vacío. Halle la expresión de la aceleración de la partícula. (No tenga en cuenta la acción del campo gravitatorio sobre la partícula. Para ello puede pensar que se halla sobre un plano horizontal sin rozamiento y que el plano infinito es perpendicular al plano horizontal).

![Figura del ejercicio 14](img/ej-14.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Campo del plano.** Es uniforme, perpendicular al plano y alejándose de él (σ > 0): $E = \dfrac{\sigma}{2\varepsilon_0}$.

**Paso 2 — Newton.** $ma = qE$:

$$a = \frac{q\sigma}{2\varepsilon_0 m}$$

Es constante: la partícula se aleja del plano con MRUV.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Una partícula de masa $m$ y carga $q > 0$ frente a un plano infinito con carga uniforme $\sigma > 0$. Sin gravedad.
- **Qué piden:** su aceleración.

**La idea, desde cero.** El campo de un plano infinito con carga uniforme es el mismo en todos los puntos: $E = \frac{\sigma}{2\varepsilon_0}$, perpendicular al plano (ejercicio 12). Sobre la carga hace una fuerza $F = qE$, y por la segunda ley de Newton $a = F/m$.

**Resolución explicada.**

**Deducción del campo del plano** (atajo: $E = \frac{\sigma}{2\varepsilon_0}$). Con **Gauss**: un cilindro que atraviesa el plano, con tapas de área $A$ a cada lado. Por simetría el campo es perpendicular al plano, así que solo pasa flujo por las tapas: $2EA$. La carga encerrada es $\sigma A$. Entonces $2EA = \frac{\sigma A}{\varepsilon_0}$ y $E = \frac{\sigma}{2\varepsilon_0}$.

**Paso 1 — Fuerza.** $F = \frac{q\sigma}{2\varepsilon_0}$, alejándose del plano (los dos son positivos).

**Paso 2 — Aceleración.** $a = \frac{q\sigma}{2\varepsilon_0m}$. Como el campo no cambia con la distancia, la aceleración es constante: la partícula se aleja con movimiento uniformemente acelerado.

</details>

</details>

**Respuesta:** $a = \dfrac{q\sigma}{2\varepsilon_0 m}$, perpendicular al plano y alejándose de él.

</details>

---

### Ejercicio 15

Un cuerpo puntual de masa *m* = 20g se encuentra suspendido de un hilo que forma un ángulo α = 37<sup>0</sup> con respecto a una placa plana (que puede considerarse infinita) cargada con densidad uniforme *σ* = 8,85 μC/m<sup>2</sup>. Calcule el valor de la carga *q.*

![Figura del ejercicio 15](img/ej-15.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Equilibrio.** Igual que en el ejercicio 2: $T\sin\alpha = qE$ y $T\cos\alpha = mg$, así que $qE = mg\tan\alpha$.

**Paso 2 — Campo de la placa:** $E = \dfrac{\sigma}{2\varepsilon_0}$.

**Paso 3 — Despeje.**

$$q = \frac{2\varepsilon_0\ mg\tan\alpha}{\sigma}$$

**Paso 4 — Cálculo.**

$$q = \frac{2\cdot8{,}85\times10^{-12}\cdot0{,}02\cdot9{,}8\cdot\tan37^\circ}{8{,}85\times10^{-6}}\ \text{C} = 2\times10^{-6}\cdot0{,}196\cdot0{,}754\ \text{C} = 2{,}95\times10^{-7}\ \text{C} \approx 3\times10^{-7}\ \text{C}$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Un cuerpo de 20 g y carga $q$ cuelga de un hilo, junto a una placa infinita con $\sigma = 8{,}85$ μC/m². El hilo forma 37° con la placa (vertical).
- **Qué piden:** la carga $q$.

**La idea, desde cero.** Es como el ejercicio 2, pero la fuerza eléctrica la hace la placa, con un campo uniforme $E = \frac{\sigma}{2\varepsilon_0}$ horizontal. Las fuerzas son: peso abajo, tensión a lo largo del hilo y $qE$ horizontal. En equilibrio suman cero.

**Resolución explicada.**

**Paso 1 — Equilibrio.** Vertical: $T\cos\alpha = mg$. Horizontal: $T\ \mathrm{sen}\ \alpha = qE$. Dividiendo: $qE = mg\tan\alpha$.

**Paso 2 — Campo.** $E = \frac{8{,}85\times10^{-6}}{2\cdot8{,}85\times10^{-12}}\ \frac{\text{N}}{\text{C}} = 5\times10^5\ \frac{\text{N}}{\text{C}}$.

**Paso 3 — Carga.** $q = \frac{mg\tan\alpha}{E} = \frac{0{,}02\cdot9{,}8\cdot0{,}754}{5\times10^5}\ \text{C} = 2{,}95\times10^{-7}\ \text{C}$.

</details>

</details>

**Respuesta:** $q \approx 3\times10^{-7}$ C

</details>

---

### Ejercicio 16

La carga puntual *q* del ejercicio anterior (cuya masa es m=20g) se coloca ahora entre dos planos (a los efectos prácticos, ambos infinitos). La distancia entre la carga puntual a cada plano es d=25cm. El hilo forma un ángulo α con la vertical. Para *σ* = 8,85 μC/m<sup>2</sup> y *q*= 3×10<sup>−7</sup> C,

a) halle el valor del ángulo α;

b) discuta si el ángulo se modifica al duplicar la distancia entre las placas.

![Figura del ejercicio 16](img/ej-16.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Campo entre los planos.** Plano izquierdo ($+\sigma$): su campo apunta alejándose de él, hacia la derecha, con módulo $\sigma/(2\varepsilon_0)$. Plano derecho ($-2\sigma$): su campo apunta hacia él, también hacia la derecha, con módulo $2\sigma/(2\varepsilon_0)$. Se suman:

$$E = \frac{\sigma}{2\varepsilon_0} + \frac{2\sigma}{2\varepsilon_0} = \frac{3\sigma}{2\varepsilon_0}$$

**Paso 2 — Equilibrio.** $\tan\alpha = \dfrac{qE}{mg}$:

$$\tan\alpha = \frac{3\sigma q}{2\varepsilon_0\ mg} \qquad\Longleftrightarrow\qquad q = 2\varepsilon_0\ \frac{mg\tan\alpha}{3\sigma}$$

**Paso 3 — Cálculo.**

$$\tan\alpha = \frac{3\cdot8{,}85\times10^{-6}\cdot3\times10^{-7}}{2\cdot8{,}85\times10^{-12}\cdot0{,}02\cdot9{,}8} = \frac{7{,}97\times10^{-12}}{3{,}47\times10^{-12}} = 2{,}30 \quad\Rightarrow\quad \alpha = 66^\circ$$

**Paso 4 — Ítem b.** El campo de un plano infinito **no depende de la distancia**. Duplicar la separación no cambia $E$, ni la fuerza, ni el ángulo.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- La misma carga ($q = 3\times10^{-7}$ C, 20 g) colgada entre dos placas infinitas, una con $+\sigma$ y otra con $-2\sigma$, a 25 cm de cada una.
- **a)** El ángulo del hilo con la vertical. **b)** Si cambia al alejar las placas.

**La idea, desde cero.** Cada placa produce un campo uniforme de módulo $\frac{\lvert\sigma\rvert}{2\varepsilon_0}$: si es positiva apunta alejándose de ella, y si es negativa, hacia ella. Entre las dos placas los campos se suman como vectores. Después, el equilibrio es como en el ejercicio 15: $\tan\alpha = \frac{qE}{mg}$.

**Resolución explicada.**

**Paso 1 — Sentidos.** La placa positiva (izquierda) empuja el campo hacia la derecha. La negativa (derecha) lo tira hacia sí misma, también hacia la derecha. Se suman: $E = \frac{\sigma}{2\varepsilon_0} + \frac{2\sigma}{2\varepsilon_0} = \frac{3\sigma}{2\varepsilon_0} = 1{,}5\times10^6$ N/C.

**Paso 2 — Ángulo (ítem a).** $\tan\alpha = \frac{qE}{mg} = \frac{3\times10^{-7}\cdot1{,}5\times10^6}{0{,}196} = 2{,}30$, entonces $\alpha = 66°$.

**Paso 3 — Ítem b.** El campo de un plano infinito no depende de la distancia. Separar las placas no cambia nada: el ángulo sigue igual.

</details>

</details>

**Respuesta:** a) $q = 2\varepsilon_0\dfrac{mg\tan\alpha}{3\sigma} \Rightarrow \alpha = 66^\circ$; b) la fuerza (y luego el ángulo) es independiente de la distancia de la carga a los planos.

</details>

---

### Ejercicio 17

Sea la configuración de cargas de la figura, formada por dos hilos conductores paralelos de longitud *2L*, separados una distancia *a*, ambos con densidad de carga λ. Todo el sistema se halla en el mismo plano y en el vacío.

a) apelando a razonamientos de simetría puede inferirse cuál o cuáles son las componentes del campo sobre el eje Z. Dibuje las líneas de campo eléctrico a lo largo de este eje;

b) indique cuánto vale el campo eléctrico en el origen de coordenadas;

c) calcule el valor del campo eléctrico ***E*** en todo punto del eje *Z* (observe que los alambres se extienden entre −L y +L); asuma L>>a.

![Figura del ejercicio 17](img/ej-17.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Geometría.** Hilos paralelos al eje Y, en $x = \pm a/2$, $z = 0$, entre $y = -L$ y $y = L$. Punto $(0; 0; z)$.

**Paso 1 — Simetría (ítem a).** Para cada elemento de un hilo en $y$ hay otro en $-y$: se cancelan las componentes $y$. Además, los dos hilos son simétricos respecto del plano $x = 0$: se cancelan las componentes $x$. Solo sobrevive $E_z$. Para $\lambda > 0$, las líneas sobre el eje Z se alejan del plano de los hilos.

**Paso 2 — Origen (ítem b).** En el origen también se anula $E_z$ (todo está en el plano $z = 0$). Las fuerzas sobre una carga de prueba se cancelan de a pares: $\vec E(0) = 0$.

**Paso 3 — Campo de un hilo finito en su mediatriz.** El punto $(0;0;z)$ está sobre la mediatriz de cada hilo, a una distancia $d = \sqrt{a^2/4 + z^2}$. Con el resultado de la [teoría](teoria.md#hilo-finito-en-un-punto-fuera-de-su-eje) (longitud $2L$):

$$E_{hilo} = \frac{2k\lambda}{d}\ \frac{L}{\sqrt{L^2 + d^2}}\quad(\text{dirigido del hilo al punto})$$

**Paso 4 — Componente Z de cada hilo y suma.** La componente $z$ es $E_{hilo}\cdot\dfrac{z}{d}$. Los dos hilos aportan lo mismo:

$$E_z = 2\cdot\frac{2k\lambda L}{d\sqrt{L^2 + d^2}}\cdot\frac{z}{d} = \frac{4k\lambda Lz}{d^2\sqrt{d^2 + L^2}}$$

$$\vec E = k_0\lambda\left(0;\ 0;\ \frac{4Lz}{\left(\frac{a^2}{4} + z^2\right)\sqrt{\frac{a^2}{4} + z^2 + L^2}}\right)$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Dos hilos paralelos de largo $2L$, separados $a$, con la misma densidad $\lambda$, en un plano. El eje $Z$ es perpendicular a ese plano y pasa por el medio.
- **a)** Qué componentes del campo sobreviven en el eje $Z$, por simetría. **b)** El campo en el origen. **c)** El campo en todo el eje $Z$.

**La idea, desde cero.** Antes de integrar, la **simetría** dice qué componentes se cancelan: si a cada pedacito le corresponde otro espejado respecto del punto, sus empujes laterales son opuestos. Para el módulo se usa el campo de un hilo finito en su mediatriz, que se obtiene sumando sus pedacitos (como en el ejercicio 7): $E = \frac{2k\lambda L}{d\sqrt{L^2 + d^2}}$, apuntando del hilo al punto.

**Resolución explicada.**

**Paso 1 — Simetría (ítem a).** Cada pedacito en $y$ tiene uno en $-y$: se cancela lo que va a lo largo de los hilos. El hilo de la derecha y el de la izquierda empujan en $x$ para lados opuestos: se cancela $E_x$. Queda solo $E_z$, alejándose del plano si $\lambda > 0$.

**Paso 2 — Origen (ítem b).** Ahí todo está en el mismo plano, así que ni siquiera hay componente $z$: los empujes se cancelan de a pares y $\vec E = 0$.

**Paso 3 — Distancia a cada hilo.** El punto $(0;\ 0;\ z)$ está a $d = \sqrt{a^2/4 + z^2}$ de cada hilo, sobre su mediatriz.

**Paso 4 — Proyectar y sumar (ítem c).** El campo de cada hilo apunta del hilo al punto; su componente $z$ es $E_{hilo}\cdot\frac{z}{d}$. Los dos aportan igual:

$$E_z = \frac{4k\lambda Lz}{d^2\sqrt{d^2 + L^2}}$$

</details>

</details>

**Respuesta:**

- a) La simetría especular respecto del eje Y permite inferir que la única componente que puede sobrevivir es $E_z$ (en el plano XY las componentes se cancelan de a pares).
- b) Una carga de prueba en el origen tiene fuerzas aplicadas de a pares iguales y opuestos. Luego, debe ser $E(z = 0) = 0$.
- c) $\vec E = k_0\lambda\left(0;\ 0;\ \dfrac{4Lz}{\left(\frac{a^2}{4} + z^2\right)\sqrt{\frac{a^2}{4} + z^2 + L^2}}\right)$

</details>

---

### Ejercicio 18

Dada la configuración de la figura (un alambre semicircular cargado con densidad uniforme λ<sub>0</sub> y dos cargas puntuales) calcule el campo eléctrico ***E*** en todo punto del eje que pasa por el punto C y es perpendicular al plano del dibujo. Considere puntuales a las cargas de los extremos. Discuta si el aro se halla en una posición de equilibrio, y de no ser así indique la dirección y sentido de la fuerza que debería aplicarse al aro para evitar que se desplace. Asuma *q* > 0, λ<sub>0</sub> > 0.

![Figura del ejercicio 18](img/ej-18.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Geometría.** C en el origen. Arco de radio $R$ a la izquierda: $\phi \in [\pi/2;\ 3\pi/2]$. Cargas $q$ en $(R; R; 0)$ y $(R; -R; 0)$. Punto $(0; 0; z)$.

**Paso 1 — Campo del arco.** Elemento en $R(\cos\phi; \sin\phi; 0)$, $\delta q = \lambda_0R\ d\phi$, vector al punto $(-R\cos\phi; -R\sin\phi; z)$, distancia $\sqrt{R^2 + z^2}$:

$$\vec E_\lambda = \frac{k_0\lambda_0R}{(R^2 + z^2)^{3/2}}\int_{\pi/2}^{3\pi/2}(-R\cos\phi;\ -R\sin\phi;\ z)\ d\phi$$

- $\int\cos\phi\ d\phi = \sin\frac{3\pi}{2} - \sin\frac{\pi}{2} = -2$, entonces la componente $x$ vale $+2R$.
- $\int\sin\phi\ d\phi = 0$.
- $\int z\ d\phi = \pi z$.

$$\vec E_\lambda = \frac{k_0\lambda_0}{(R^2 + z^2)^{3/2}}\left(2R^2\ \hat e_x + \pi Rz\ \hat e_z\right)$$

**Paso 2 — Campo de las dos cargas.** Vectores al punto: $(-R; \mp R; z)$, distancia $\sqrt{2R^2 + z^2}$. Las componentes $y$ se cancelan:

$$\vec E_q = \frac{2k_0q}{(2R^2 + z^2)^{3/2}}\left(-R\ \hat e_x + z\ \hat e_z\right)$$

**Paso 3 — ¿Equilibrio del aro?** El arco (positivo) repele a las cargas $q$ (positivas): el arco está a la izquierda, así que las empuja hacia $+x$. Las componentes $y$ se cancelan por simetría. Por acción y reacción, las cargas empujan al arco hacia $-x$. El aro **no** está en equilibrio: tiende a desplazarse hacia $-\hat e_x$. Para mantenerlo quieto hay que aplicarle una fuerza en dirección X, sentido $+\hat e_x$.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Un alambre semicircular de radio $R$ con carga uniforme $\lambda_0 > 0$ y centro C, y dos cargas puntuales $q > 0$ en los extremos opuestos.
- **Qué piden:** el campo en el eje que pasa por C perpendicular al dibujo, y si el aro está en equilibrio (si no, qué fuerza hay que hacerle para que no se mueva).

**La idea, desde cero.** Por **superposición**, el campo total es el del arco más el de las dos cargas. Para el arco se suman sus pedacitos $dq = \lambda_0R\ d\phi$, todos a la misma distancia $\sqrt{R^2 + z^2}$ del punto; lo que cambia es la dirección. Para el equilibrio se usa la tercera ley de Newton: si el arco empuja a las cargas, las cargas empujan al arco con fuerza opuesta.

**Resolución explicada.**

**Paso 1 — Arco.** Componente $z$: todos los pedacitos aportan lo mismo, $\frac{k\ dq}{R^2 + z^2}\cdot\frac{z}{\sqrt{R^2 + z^2}}$; con la carga total $\pi R\lambda_0$ da $\frac{\pi k\lambda_0Rz}{(R^2 + z^2)^{3/2}}$. Componente $y$: los pedacitos de arriba y de abajo se cancelan. Componente $x$: todos están a la izquierda y empujan hacia la derecha, sumando $\frac{2k\lambda_0R^2}{(R^2 + z^2)^{3/2}}$ (la integral de $-\cos\phi$ sobre la mitad izquierda da 2).

**Paso 2 — Cargas.** Cada una está a $\sqrt{2R^2 + z^2}$, a la derecha. Sus componentes $y$ se cancelan; las $x$ apuntan hacia la izquierda y las $z$ hacia arriba.

**Paso 3 — Equilibrio.** El arco positivo repele a las cargas positivas, que están a su derecha: las empuja hacia $+x$. Por acción y reacción, ellas empujan al arco hacia $-x$. Para mantenerlo quieto hay que hacerle una fuerza hacia $+x$.

</details>

</details>

**Respuesta:** $\vec E = \vec E_\lambda + \vec E_q$ ($\vec E_\lambda$ es el campo del alambre y $\vec E_q$ el generado por las cargas puntuales), con

$$\vec E_\lambda = \frac{k_0\lambda_0}{(R^2 + z^2)^{3/2}}(2R^2\ \hat e_x + \pi Rz\ \hat e_z) \qquad \vec E_q = \frac{2k_0q}{(2R^2 + z^2)^{3/2}}(-R\ \hat e_x + z\ \hat e_z)$$

El aro tiende a desplazarse en la dirección $-\hat e_x$; hay que aplicarle una fuerza en $+\hat e_x$.

</details>

---

### Ejercicio 19

El campo eléctrico que ingresa a una región del espacio (un cubo de 25m de arista) es constante en el tiempo, tiene la dirección del eje ***x***, apunta en el sentido positivo de dicho eje y decrece desde *E<sub>1</sub>* = 560 N/C en *x<sub>1</sub>* = 0 hasta *E<sub>2</sub>* = 410 N/C en *x<sub>2</sub>* = 25 m. Calcule el valor de la carga eléctrica encerrada en la región cúbica, sabiendo que dos de sus caras son perpendiculares a la dirección del campo, una de ellas está ubicada en el plano *yz* y la otra del lado positivo del eje *x*. (*ε<sub>0</sub>* = 8,85.10<sup>-12</sup> C<sup>2</sup>/N.m<sup>2</sup>).

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Flujo por cada cara.** El campo es paralelo al eje X, así que las cuatro caras laterales no tienen flujo ($\vec E\perp\hat n$).

- Cara en $x = 0$: $\hat n = -\hat e_x$ (hacia afuera), $\phi_1 = -E_1A$.
- Cara en $x = 25$ m: $\hat n = +\hat e_x$, $\phi_2 = +E_2A$.

**Paso 2 — Gauss.**

$$\frac{Q}{\varepsilon_0} = \phi_1 + \phi_2 = (E_2 - E_1)\ A \quad\Rightarrow\quad Q = \varepsilon_0\ [E(x = 25\text{ m}) - E(x = 0)]\ (25\text{ m})^2$$

**Paso 3 — Cálculo.**

$$Q = 8{,}85\times10^{-12}\cdot(410 - 560)\cdot625\ \text{C} = -8{,}3\times10^{-7}\ \text{C} = -0{,}83\ \mu\text{C}$$

Tiene sentido: entra más flujo del que sale, así que adentro hay carga negativa (sumideros de líneas).

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Un cubo de 25 m de arista en una región con campo en dirección $+x$, que baja de 560 N/C en $x = 0$ a 410 N/C en $x = 25$ m.
- **Qué piden:** la carga encerrada en el cubo.

**La idea, desde cero.** El **flujo** de un campo por una superficie mide cuántas líneas de campo la atraviesan: $\phi = \int\vec E\cdot\hat n\ dA$, con $\hat n$ hacia afuera. Si el campo es uniforme sobre una cara plana, es $E_nA$. La **ley de Gauss** dice que el flujo por una superficie cerrada es la carga encerrada sobre $\varepsilon_0$: $\phi = \frac{Q}{\varepsilon_0}$. Las líneas nacen en cargas positivas y mueren en negativas: si entran más de las que salen, adentro hay carga negativa.

**Resolución explicada.**

**Paso 1 — Caras laterales.** El campo es paralelo a ellas: no las atraviesa, flujo cero.

**Paso 2 — Cara en $x = 0$.** La normal hacia afuera apunta a $-x$, contra el campo: $\phi_1 = -560\cdot625 = -350000$ N m²/C (el flujo entra).

**Paso 3 — Cara en $x = 25$ m.** La normal apunta a $+x$: $\phi_2 = 410\cdot625 = 256250$ N m²/C (sale).

**Paso 4 — Gauss.** $Q = \varepsilon_0(\phi_1 + \phi_2) = 8{,}85\times10^{-12}\cdot(-93750)$ C $= -8{,}3\times10^{-7}$ C. Negativa, como se esperaba.

</details>

</details>

**Respuesta:** $Q = \varepsilon_0[E(x = 25\text{ m}) - E(x = 0)]\ (25\text{ m})^2 = -0{,}83\ \mu\text{C}$

</details>

---

### Ejercicio 20

Una carga puntual *q* = 3 μC se halla en el centro de una esfera de 1 cm de radio. Calcule:

a) el valor del campo eléctrico en los puntos situados en la superficie de la esfera;

b) el valor del flujo del campo eléctrico debido a la carga puntual a través de la superficie de la esfera;

c) el valor del flujo del campo eléctrico debido a la misma carga puntual pero a través de la superficie de un cubo de arista 2cm cuyo centro coincide con el centro de la esfera;

d) a la luz del resultado anterior, discuta cómo varía el flujo si

d1) se duplica el área de la superficie que encierra a la carga;

d2) se duplica el valor de la carga encerrada;

e) discuta si el valor del flujo varía si la carga puntual es desplazada del centro de simetría (pero se mantiene dentro de la superficie cerrada);

f) discuta si el valor del campo eléctrico sobre la superficie de la esfera varía si la carga puntual es desplazada del centro de simetría (pero se mantiene dentro de la superficie cerrada).

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Campo (ítem a).** $E = \dfrac{kq}{r^2}$, radial:

$$E = \frac{9\times10^9\cdot3\times10^{-6}}{(0{,}01)^2}\ \tfrac{\text{N}}{\text{C}} = 2{,}7\times10^8\ \tfrac{\text{N}}{\text{C}}$$

**Paso 2 — Flujo (ítem b).** Por Gauss, $\phi = q/\varepsilon_0$ (también sale de $E\cdot4\pi r^2$):

$$\phi = \frac{3\times10^{-6}}{8{,}85\times10^{-12}}\ \tfrac{\text{N m}^2}{\text{C}} = 3{,}39\times10^5\ \tfrac{\text{N m}^2}{\text{C}}$$

**Paso 3 — Ítems c a e.** El flujo depende **solo de la carga encerrada**, no de la forma, el tamaño de la superficie ni la posición de la carga adentro:

- c) cubo: el mismo valor, $3{,}39\times10^5$ N m²/C;
- d1) duplicar el área: no varía;
- d2) duplicar la carga: el flujo se duplica;
- e) mover la carga adentro: no varía.

**Paso 4 — Ítem f.** El **campo** sí depende de la distancia a la carga: si la carga se corre del centro, cada punto de la esfera queda a distinta distancia y $E$ deja de ser uniforme sobre la superficie (aunque el flujo total siga igual).

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Una carga de 3 μC en el centro de una esfera de 1 cm de radio.
- **Qué piden:** el campo en la superficie, el flujo por la esfera y por un cubo, cómo cambia el flujo si cambian el área, la carga o la posición de la carga, y si cambia el campo al mover la carga.

**La idea, desde cero.** El campo de una carga puntual es $E = \frac{kq}{r^2}$, radial. El **flujo** por una superficie cerrada cuenta las líneas que salen. La **ley de Gauss** dice que ese flujo es $\frac{Q_{enc}}{\varepsilon_0}$: todas las líneas que salen de la carga atraviesan la superficie, sea cual sea su forma o tamaño. El flujo es un número total; el campo, en cambio, es punto a punto.

**Resolución explicada.**

**Paso 1 — Campo (ítem a).** $E = \frac{9\times10^9\cdot3\times10^{-6}}{0{,}01^2}$ N/C $= 2{,}7\times10^8$ N/C, hacia afuera.

**Paso 2 — Flujo (ítem b).** Como el campo es perpendicular a la esfera e igual en todos sus puntos, $\phi = E\cdot4\pi r^2$. Reemplazando $E$, el $r^2$ se cancela y queda $\frac{q}{\varepsilon_0} = 3{,}39\times10^5$ N m²/C: eso es la ley de Gauss.

**Paso 3 — Ítems c a e.** El cubo encierra la misma carga: mismo flujo. Más área: mismo flujo (las líneas son las mismas, más repartidas). El doble de carga: el doble de líneas y el doble de flujo. Mover la carga adentro: todas las líneas siguen saliendo, mismo flujo.

**Paso 4 — Ítem f.** El campo sí cambia: si la carga se corre, algunos puntos de la esfera quedan más cerca (campo mayor) y otros más lejos (menor).

</details>

</details>

**Respuesta:** a) $\vec E = 2{,}7\times10^8$ N/C $\hat e_r$; b) $\phi_E = 3{,}39\times10^5$ N m²/C; c) $3{,}39\times10^5$ N m²/C; d1) no varía; d2) se duplica; e) el valor del flujo no varía; f) se modifica y deja de ser homogéneo sobre la superficie.

</details>

---

### Ejercicio 21

Regrese al ejercicio 5 y calcule:

a) el potencial (respecto del infinito) de las cargas *q<sub>1</sub>* y *q<sub>2</sub>* en el punto (3;2) (donde se halla *q<sub>3</sub>*);

b) el trabajo que realiza la fuerza eléctrica cuando se transporta la carga *q<sub>3</sub>* desde su posición hasta el punto (0; 2).

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Potencial de cargas puntuales.** $V = \sum\dfrac{kq_i}{r_i}$ (escalar: se suma sin vectores).

**Paso 2 — Distancias.**

- Al punto (3; 2): desde $q_1$, $\sqrt{13} = 3{,}606$ m; desde $q_2$, 2,5 m.
- Al punto (0; 2): desde $q_1$, 2 m; desde $q_2$, $\sqrt{4{,}5^2 + 2^2} = 4{,}924$ m.

**Paso 3 — Potenciales (ítem a).**

$$V_{q_1}(3;2) = \frac{9\times10^9\cdot2\times10^{-6}}{3{,}606}\ \text{V} = 4992{,}3\ \text{V} \qquad V_{q_2}(3;2) = \frac{9\times10^9\cdot(-3\times10^{-6})}{2{,}5}\ \text{V} = -10800\ \text{V}$$

$$V(3;2) = -5807{,}7\ \text{V}$$

**Paso 4 — Trabajo de la fuerza eléctrica (ítem b).** $W_{el} = -q_3\ \Delta V = -q_3\ [V_{final} - V_{inicial}]$:

$$V(0;2) = \frac{18000}{2} - \frac{27000}{4{,}924} = 9000 - 5483 = 3517{,}1\ \text{V}$$

$$W_{el} = -10^{-6}\ [3517{,}1 - (-5807{,}7)]\ \text{J} = -9{,}32\times10^{-3}\ \text{J}$$

Es negativo: hay que "empujar" a $q_3$ (positiva) hacia una zona de mayor potencial.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Las cargas del ejercicio 5: $q_1 = 2$ μC en el origen, $q_2 = -3$ μC en $(4{,}5;\ 0)$ y $q_3 = 1$ μC en $(3;\ 2)$.
- **a)** El potencial de $q_1$ y $q_2$ en $(3;\ 2)$. **b)** El trabajo de la fuerza eléctrica al llevar $q_3$ hasta $(0;\ 2)$.

**La idea, desde cero.** El **potencial** es la energía potencial por unidad de carga. Para una carga puntual, tomando cero en el infinito, es $V = \frac{kq}{r}$. Es un número, no un vector: el de varias cargas es la suma con signo. La fuerza eléctrica es conservativa, así que su trabajo no depende del camino: $W_{el} = -q\Delta V$.

**Resolución explicada.**

**Deducción de $V = \frac{kq}{r}$.** El potencial en un punto es menos el trabajo por unidad de carga del campo al traer la carga desde el infinito: $V(r) = -\int_\infty^r\frac{kq}{r'^2}dr' = \frac{kq}{r}$.

**Paso 1 — Potencial en $(3;\ 2)$ (ítem a).** Distancias: 3,606 m a $q_1$ y 2,5 m a $q_2$. $V = \frac{18000}{3{,}606} - \frac{27000}{2{,}5} = 4992{,}3 - 10800 = -5807{,}7$ V.

**Paso 2 — Potencial en $(0;\ 2)$.** Distancias: 2 m y 4,924 m. $V = 9000 - 5483 = 3517{,}1$ V.

**Paso 3 — Trabajo (ítem b).** $W_{el} = -q_3(V_f - V_i) = -10^{-6}\cdot9324{,}8$ J $= -9{,}32\times10^{-3}$ J. Negativo: la carga positiva sube de potencial, así que el campo se opone.

</details>

</details>

**Respuesta:**

- a) $V_{q_1}(3;2) = 4992{,}3$ V; $V_{q_2}(3;2) = -10800$ V; $V(3;2) = -5807{,}3$ V
- b) $V(0;2) = 3517{,}1$ V y $W_{el} = -q_3[V(0;2) - V(3;2)] = -9{,}32\times10^{-3}$ J

</details>

---

### Ejercicio 22

a) regrese al ejercicio 6 y calcule el potencial que genera el alambre en el punto (3;2) respecto del infinito. Compare este valor con el obtenido para el potencial de la carga *q<sub>1</sub>* en el ejercicio anterior. Discuta a qué se debe la diferencia.

b) a partir del valor del potencial del alambre, calcule el trabajo que debe efectuarse en contra de la fuerza eléctrica para transportar la carga *q<sub>3</sub>* desde el infinito hasta su posición final, en presencia del alambre y la carga *q<sub>2</sub>*.

Ayuda de la guía:

$$\int_0^L\frac{dx}{\sqrt{(x - 3)^2 + 4}} = \int_{-3}^{L-3}\frac{du}{\sqrt{u^2 + 4}} = \ln\left[u + \sqrt{u^2 + 4}\right]_{-3}^{-2{,}75}$$

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Potencial del alambre.** Elemento $\lambda\ dx$ en $(x; 0)$, distancia al punto $\sqrt{(x - 3)^2 + 4}$:

$$V_{al} = k\lambda\int_0^L\frac{dx}{\sqrt{(x - 3)^2 + 4}} = k\lambda\ \ln\left[u + \sqrt{u^2 + 4}\right]_{-3}^{-2{,}75}$$

**Paso 2 — Cálculo.**

$$\ln\left(-2{,}75 + \sqrt{11{,}5625}\right) - \ln\left(-3 + \sqrt{13}\right) = \ln(0{,}6504) - \ln(0{,}6056) = 0{,}07140$$

$$V_{al} = 9\times10^9\cdot8\times10^{-6}\cdot0{,}07140\ \text{V} = 5140{,}7\ \text{V}$$

Es mayor que los 4992,3 V de la carga puntual: parte de la carga del alambre está **más cerca** del punto que el origen, y el potencial $1/r$ pesa más las cargas cercanas.

**Paso 3 — Trabajo externo (ítem b).** Llevar $q_3$ desde el infinito (donde $V = 0$) sin variar su energía cinética:

$$W_{ext} = q_3\ [V(3;2) - V(\infty)] = q_3\ (V_{al} + V_{q_2})$$

$$W_{ext} = 10^{-6}\ (5140{,}7 - 10800)\ \text{J} = -5{,}66\times10^{-3}\ \text{J}$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- La varilla del ejercicio 6 (de 0 a 0,25 m, 8 μC/m).
- **a)** Su potencial en $(3;\ 2)$, comparado con el de la carga puntual $q_1$. **b)** El trabajo externo para traer $q_3$ desde el infinito hasta $(3;\ 2)$, con la varilla y $q_2$ presentes.

**La idea, desde cero.** El potencial de una carga repartida es la suma de los potenciales de sus pedacitos, $dV = \frac{k\ dq}{r}$. Como es un número (no un vector), no hay que descomponer nada: solo integrar. El trabajo externo para traer una carga desde el infinito a velocidad constante es $W_{ext} = q(V_f - V_\infty) = qV_f$.

**Resolución explicada.**

**Paso 1 — Planteo.** El pedacito $\lambda\ dx$ en $(x;\ 0)$ está a $\sqrt{(x - 3)^2 + 4}$ del punto. Con $u = x - 3$ la primitiva es $\ln\left(u + \sqrt{u^2 + 4}\right)$ (la de la ayuda).

**Paso 2 — Valor (ítem a).** $V_{al} = k\lambda\cdot0{,}0714 = 72000\cdot0{,}0714$ V $= 5140{,}7$ V. Es un poco más que los 4992,3 V de la carga puntual: los pedacitos de la varilla están más cerca del punto que el origen, y el potencial pesa más a las cargas cercanas.

**Paso 3 — Trabajo (ítem b).** $W_{ext} = q_3(V_{al} + V_{q_2}) = 10^{-6}(5140{,}7 - 10800)$ J $= -5{,}66\times10^{-3}$ J. Negativo: la atracción de $q_2$ trae a $q_3$ sola, y hay que frenarla.

</details>

</details>

**Respuesta:** a) $V_{al} = 5140{,}7$ V; b) $W = -5{,}66\times10^{-3}$ J

</details>

---

### Ejercicio 23

Sea la configuración de cargas de la figura, en la que cuatro cargas puntuales, de valor *q* las superiores y *−q* las inferiores, se hallan en los vértices de un cuadrado de lado *2L* y en el vacío. El punto *A* se halla en el centro del cuadrado, y el punto *B* a cierta distancia de *A* sobre la mediatriz del lado derecho del cuadrado. Halle:

a) la expresión del vector campo eléctrico generado por la configuración en el punto *A*.

b) el trabajo mecánico requerido para llevar una carga puntual de valor *Q* desde *A* hasta *B*, con energía cinética constante y en contra sólo de la fuerza eléctrica.

![Figura del ejercicio 23](img/ej-23.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Distancias.** Cada vértice está a $\sqrt2\ L$ de A (media diagonal). Módulo del campo de cada carga en A:

$$E_i = \frac{1}{4\pi\varepsilon_0}\frac{q}{2L^2}$$

**Paso 2 — Direcciones.** Las cargas de arriba ($+q$) generan campo que se aleja de ellas: apunta hacia abajo en diagonal. Las de abajo ($-q$) generan campo hacia ellas: también hacia abajo en diagonal. Las componentes horizontales se cancelan de a pares y las verticales se suman. Cada componente vertical es $E_i\cos45^\circ = E_i/\sqrt2$:

$$E_A = 4\cdot\frac{1}{4\pi\varepsilon_0}\frac{q}{2L^2}\cdot\frac{1}{\sqrt2} = \frac{1}{4\pi\varepsilon_0}\frac{\sqrt2}{L^2}\ q$$

**Paso 3 — Potenciales (ítem b).** $W = Q\ (V_B - V_A)$.

- En A las cuatro cargas están a la misma distancia y suman cero: $V_A = 0$.
- B está en la mediatriz horizontal, así que equidista de cada $q$ y de la $-q$ que tiene debajo: sus potenciales se anulan de a pares. $V_B = 0$.

Entonces $W_{AB} = 0$.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Cuatro cargas en los vértices de un cuadrado de lado $2L$: $+q$ arriba y $-q$ abajo. A es el centro; B está sobre la recta horizontal que pasa por A, a la derecha.
- **a)** El campo en A. **b)** El trabajo para llevar una carga $Q$ de A a B a velocidad constante.

**La idea, desde cero.** El campo de cada carga puntual es $\frac{kq}{r^2}$, alejándose de las positivas y apuntando hacia las negativas; el total es la suma vectorial. El trabajo externo a velocidad constante es $W = Q(V_B - V_A)$, con el potencial $V = \sum\frac{kq_i}{r_i}$, que se suma con signo y sin vectores.

**Resolución explicada.**

**Paso 1 — Distancias.** Cada vértice está a media diagonal del centro: $\sqrt2L$. Cada campo vale $\frac{kq}{2L^2}$.

**Paso 2 — Direcciones.** Las de arriba (positivas) empujan hacia abajo en diagonal. Las de abajo (negativas) tiran hacia abajo en diagonal. Las componentes horizontales se cancelan de a pares; quedan las verticales, todas hacia abajo, cada una con un factor $\cos45° = \frac{1}{\sqrt2}$:

$$E_A = 4\cdot\frac{kq}{2L^2}\cdot\frac{1}{\sqrt2} = \frac{\sqrt2kq}{L^2}\quad\text{hacia }-y$$

**Paso 3 — Potencial en A.** Cuatro cargas a la misma distancia que suman cero: $V_A = 0$.

**Paso 4 — Potencial en B.** B está a la misma altura que A, en el medio entre la fila de arriba y la de abajo. Cada $+q$ está a la misma distancia de B que la $-q$ que tiene debajo: se anulan de a pares, $V_B = 0$.

**Paso 5 — Trabajo (ítem b).** $W = Q(0 - 0) = 0$. Esa recta es una equipotencial: el campo es perpendicular a ella.

</details>

</details>

**Respuesta:**

- a) $\vec E_A = -\dfrac{1}{4\pi\varepsilon_0}\dfrac{\sqrt2}{L^2}\ q\ \hat e_y$
- b) $V_A = V_B = 0$, debido a que A equidista de las cuatro cargas, que suman cero, y en B se anula el potencial de $q_1$ con el de $q_3$ y el de $q_2$ con el de $q_4$. En consecuencia $W_{AB} = 0$.

</details>

---

### Ejercicio 24

Dos cargas puntuales *q<sub>1</sub>* y *q<sub>2</sub> = −3q<sub>1</sub>* se hallan separadas una distancia *d*=1m. Halle los puntos sobre la recta que une a las cargas en los que se anula el potencial asociado a estas cargas y en los que se anula el campo eléctrico. Discuta cuánto vale el potencial de esta configuración en el infinito.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Sistema.** $q_1$ en $x = 0$, $q_2 = -3q_1$ en $x = 1$ m. Se usa $|q_2| = 3|q_1|$.

**Paso 1 — Potencial nulo.** $\dfrac{kq_1}{|x|} - \dfrac{3kq_1}{|x - 1|} = 0$, es decir $|x - 1| = 3|x|$.

- Entre las cargas ($0 < x < 1$): $1 - x = 3x$, entonces $x = 0{,}25$ m.
- A la izquierda ($x < 0$): $1 - x = -3x$, entonces $x = -0{,}5$ m. (Verificación: $\frac{1}{0{,}5} - \frac{3}{1{,}5} = 0$ ✓.)
- A la derecha ($x > 1$): $x - 1 = 3x$ da $x = -0{,}5$, fuera de la región. No hay solución.

**Paso 2 — Campo nulo.** Entre cargas de signo opuesto los campos se suman, así que el punto está **afuera**, del lado de la carga menor ($q_1$), es decir $x < 0$:

$$\frac{k|q_1|}{x^2} = \frac{3k|q_1|}{(1 - x)^2} \quad\Rightarrow\quad 1 - x = \sqrt3\ |x| = -\sqrt3\ x \quad\Rightarrow\quad x = -\frac{1}{\sqrt3 - 1} = -1{,}366\ \text{m}$$

**Paso 3 — Infinito.** Lejos, el potencial se comporta como $k(q_1 + q_2)/r \to 0$.

> La guía lista $V = 0$ solo en $x = 0{,}25$ m: le falta $x = -0{,}5$ m. Para $E = 0$ agrega $x = 0{,}366$ m, que es la raíz espuria de la ecuación cuadrática: cae entre las cargas, donde los campos se suman.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Dos cargas a 1 m: $q_1$ y $q_2 = -3q_1$.
- **Qué piden:** sobre la recta que las une, dónde vale cero el potencial y dónde el campo, y cuánto vale el potencial en el infinito.

**La idea, desde cero.** El **potencial** es un número con signo, $V = \sum\frac{kq_i}{r_i}$: se anula donde el aporte positivo compensa el negativo, lo cual puede pasar en varios puntos. El **campo** es un vector: para anularse, los dos campos tienen que tener igual módulo y sentidos opuestos. Con cargas de signo opuesto, entre ellas los campos apuntan para el mismo lado; el punto tiene que estar afuera, del lado de la carga más chica.

**Resolución explicada.**

**Paso 1 — Potencial nulo.** $\frac{q_1}{\lvert x\rvert} = \frac{3q_1}{\lvert x - 1\rvert}$, es decir: el punto está tres veces más lejos de $q_2$ que de $q_1$. Entre las cargas: $1 - x = 3x$, $x = 0{,}25$ m. A la izquierda: $1 - x = -3x$, $x = -0{,}5$ m. A la derecha no hay solución (siempre está más cerca de $q_2$).

**Paso 2 — Campo nulo.** A la izquierda de $q_1$, con $x < 0$: $\frac{1}{x^2} = \frac{3}{(1 - x)^2}$, entonces $1 - x = \sqrt3\lvert x\rvert = -\sqrt3x$ y $x = -\frac{1}{\sqrt3 - 1} = -1{,}366$ m.

**Paso 3 — Infinito.** Muy lejos, las dos distancias son casi iguales y el potencial es $\frac{k(q_1 + q_2)}{r}\to0$. Tomar cero en el infinito es justamente la convención de $V = \frac{kq}{r}$.

</details>

</details>

**Respuesta:** Si $x_{q_1} = 0$ y $x_{q_2} = 1$ m: $V = 0$ en $x = 0{,}25$ m y en $x = -0{,}5$ m (la guía solo da 0,25 m); $E = 0$ en $x = -1{,}366$ m (la guía agrega 0,366 m, que no es válido). En el infinito el potencial se anula.

</details>

---

### Ejercicio 25

Sean cuatro cargas puntuales *q<sub>1</sub>* = 10<sup>−4</sup> C, *q<sub>2</sub>* = −2×10<sup>−4</sup> C, *q<sub>3</sub>* = 3×10<sup>−4</sup> C, *q<sub>4</sub>* = 2×10<sup>−4</sup> C, ubicadas en los vértices de un cuadrado de 1m de lado.

a) calcule el potencial de la configuración en el centro del cuadrado;

b) justifique si el intercambio de posiciones de las cargas modifica el valor del potencial en el centro del cuadrado;

c) justifique si el valor hallado en (a) vale para todo punto del cuadrado.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Planteo.** Todas las cargas están a la misma distancia del centro, la media diagonal $r = \dfrac{\sqrt2}{2}$ m:

$$V = \frac{k}{r}\ (q_1 + q_2 + q_3 + q_4)$$

**Paso 2 — Cálculo.** $\sum q = (1 - 2 + 3 + 2)\times10^{-4} = 4\times10^{-4}$ C:

$$V = \frac{9\times10^9\cdot4\times10^{-4}}{0{,}7071}\ \text{V} = 5{,}09\times10^6\ \text{V} = 50{,}9\times10^5\ \text{V}$$

**Paso 3 — Ítems b y c.** El resultado depende solo de la **suma** de las cargas y de la distancia común. Intercambiarlas no cambia nada. En otros puntos las distancias son distintas para cada carga, así que el valor solo vale en el centro.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Cuatro cargas ($1$, $-2$, $3$ y $2$, por $10^{-4}$ C) en los vértices de un cuadrado de 1 m de lado.
- **a)** El potencial en el centro. **b)** Si cambia al intercambiar las cargas. **c)** Si vale lo mismo en todo el cuadrado.

**La idea, desde cero.** El potencial de varias cargas es la suma (con signo) de $\frac{kq_i}{r_i}$. No es un vector, así que no importa en qué dirección esté cada carga, solo su distancia.

**Resolución explicada.**

**Paso 1 — Distancia.** El centro está a media diagonal de cada vértice: $r = \frac{\sqrt2}{2} = 0{,}7071$ m. Es la misma para las cuatro.

**Paso 2 — Suma (ítem a).** Como la distancia es común, se saca factor: $V = \frac{k}{r}\sum q = \frac{9\times10^9\cdot4\times10^{-4}}{0{,}7071}$ V $= 5{,}09\times10^6$ V.

**Paso 3 — Ítem b.** Intercambiar las cargas no cambia la suma ni la distancia: el potencial queda igual.

**Paso 4 — Ítem c.** En otro punto cada carga está a distinta distancia y ya no se puede sacar factor común: el valor cambia.

</details>

</details>

**Respuesta:** a) $V = 50{,}9\times10^5$ V; b) el potencial es invariante frente al intercambio de cargas; c) no, solo vale en el centro porque para otros puntos varían las distancias a las cargas.

</details>

---

Continúa en la [parte 3](practica-3.md) (ejercicios 26 a 36).

---

[← Parte 1](practica.md) (ejercicios 1 a 12, con la introducción y el índice de ejercicios).
