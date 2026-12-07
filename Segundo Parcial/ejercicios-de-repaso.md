# 2º Parcial — Ejercicios de repaso de clase (sin fecha)

No son de un parcial: son ejercicios de repaso hechos en clase y resueltos en el pizarrón (fotos del 20/11/2026). Se resuelven con el mismo método que el pizarrón.

| Ejercicio | Tema | Fotos |
|---|---|---|
| [1](#ejercicio-1) | Barra sobre rieles inclinados con B vertical: velocidad terminal | [enunciado, hoja 1](Aula%20Virtual/Ejercicio%20de%20repaso%20-%20barra%20en%20rieles%20inclinados%20-%20Enunciado%20(1).jpeg) · [hoja 2](Aula%20Virtual/Ejercicio%20de%20repaso%20-%20barra%20en%20rieles%20inclinados%20-%20Enunciado%20(2).jpeg) · [pizarrón](Aula%20Virtual/Ejercicio%20de%20repaso%20-%20barra%20en%20rieles%20inclinados%20-%20Resoluci%C3%B3n%20(pizarr%C3%B3n).jpeg) |
| [2](#ejercicio-2) | Transformador con núcleo de hierro: autoinductancias e inductancia mutua | [pizarrón 1](Aula%20Virtual/Ejercicio%20de%20repaso%20-%20transformador%20-%20Resoluci%C3%B3n%20(pizarr%C3%B3n%201).jpeg) · [pizarrón 2](Aula%20Virtual/Ejercicio%20de%20repaso%20-%20transformador%20-%20Resoluci%C3%B3n%20(pizarr%C3%B3n%202).jpeg) |

> **De dónde sale cada enunciado.** El del Ejercicio 1 está copiado de un cuaderno; es literal y se resuelve sin números. Del Ejercicio 2 solo está el pizarrón (dibujo, datos y cuentas), así que el enunciado está **reconstruido** a partir de lo que se calcula ahí.

Cada ejercicio tiene un botón **Solución** con la respuesta y, adentro, un botón **Solución paso a paso** con la resolución corta (fórmulas y cuentas). Dentro de ese está **Solución paso a paso desde 0**, que traduce el enunciado, explica la teoría desde cero y deduce cada fórmula. Los resultados coinciden con los del pizarrón.

Volver al [índice de parciales](README.md).

---

### Ejercicio 1

Una barra conductora de masa m y longitud ℓ está apoyada sobre 2 rieles conductores paralelos que no presentan rozamiento y que forman un ángulo θ con la horizontal. Los rieles se unen por arriba a través de una resistencia R. Existe un campo magnético B uniforme orientado verticalmente hacia abajo. Se libera la barra desde el reposo. Calcule la velocidad terminal alcanzada por la barra.

![Barra sobre rieles inclinados un ángulo θ, unidos arriba por una resistencia R, con g y B verticales hacia abajo](img/repaso-barra-rieles-inclinados.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Flujo.** Sea $x$ la distancia de la barra a la resistencia, medida a lo largo de los rieles. El circuito encierra el área $A = \ell x$, que está sobre el plano inclinado. La normal a ese plano forma un ángulo $\theta$ con la vertical, que es la dirección de $\vec B$:

$$\phi = \vec B\cdot\vec A = B\ell x\cos\theta$$

**Paso 2 — Fem y corriente.** Con $v = \frac{dx}{dt}$, la velocidad de la barra a lo largo de los rieles:

$$\lvert\mathcal E\rvert = \left\lvert\frac{d\phi}{dt}\right\rvert = B\ell v\cos\theta \qquad I = \frac{\lvert\mathcal E\rvert}{R} = \frac{B\ell v\cos\theta}{R}$$

**Paso 3 — Fuerza magnética.** $\vec F_M = I\vec\ell\times\vec B$. La barra es horizontal y $\vec B$ es vertical, así que son perpendiculares y la fuerza es **horizontal**, de módulo:

$$F_M = I\ell B = \frac{B^2\ell^2v\cos\theta}{R}$$

Por Lenz, frena a la barra: apunta horizontalmente hacia el lado de la subida.

**Paso 4 — Newton a lo largo del plano.** El peso aporta $mg\ \mathrm{sen}\ \theta$ hacia abajo del plano. De la fuerza magnética horizontal, solo cuenta su componente sobre el plano, $F_M\cos\theta$, hacia arriba. La normal no aporta.

$$mg\ \mathrm{sen}\ \theta - F_M\cos\theta = ma \quad\Rightarrow\quad mg\ \mathrm{sen}\ \theta - \frac{B^2\ell^2\cos^2\theta}{R}v = ma$$

**Paso 5 — Velocidad terminal.** Es la velocidad a la que $a = 0$:

$$⭐\ v_T = \frac{mgR\ \mathrm{sen}\ \theta}{B^2\ell^2\cos^2\theta}$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Dos rieles paralelos, inclinados un ángulo θ, unidos arriba por una resistencia $R$. Sobre ellos, una barra de masa $m$ y largo ℓ que puede deslizar sin rozamiento.
- Hay un campo $B$ **vertical**, hacia abajo: no es perpendicular al plano de los rieles.
- Se suelta la barra en reposo. **Qué piden:** la velocidad máxima que alcanza, que es la **velocidad terminal**.

**La idea, desde cero.** La barra, los rieles y la resistencia forman una espira cerrada. Al bajar la barra, el área de esa espira cambia, y con ella el **flujo magnético** $\phi = \vec B\cdot\vec A$. Por la **ley de Faraday**, un flujo que cambia induce una fem $\mathcal E = -\frac{d\phi}{dt}$, y la fem hace circular corriente por la resistencia. Sobre un cable con corriente en un campo actúa la fuerza $\vec F = I\vec\ell\times\vec B$. Por la **ley de Lenz**, esa fuerza siempre se opone al movimiento que la produce: frena a la barra.

Cuanto más rápido baja, más fem, más corriente y más frenado. Al principio gana el peso y la barra acelera. La velocidad crece hasta que el frenado iguala al peso **a lo largo del plano**. Desde ahí la aceleración es cero y la velocidad ya no cambia: esa es la velocidad terminal.

Lo nuevo respecto de la barra con B perpendicular al plano: como $B$ es vertical, aparece $\cos\theta$ **dos veces**. Una vez en el flujo, porque solo cuenta la parte de $B$ perpendicular al plano. Otra vez en la fuerza, porque la fuerza magnética es horizontal y solo frena su parte a lo largo del plano.

**Resolución explicada.**

**Paso 1 — El área y su normal.** Se llama $x$ a la distancia entre la resistencia y la barra, a lo largo de los rieles. La espira es un rectángulo de lados ℓ y $x$: $A = \ell x$. El vector área es perpendicular al plano de los rieles. Si el plano está inclinado θ respecto de la horizontal, su normal está inclinada θ respecto de la vertical.

**Paso 2 — Flujo.** $\vec B$ es vertical, así que el ángulo entre $\vec B$ y $\vec A$ es θ:

$$\phi = BA\cos\theta = B\ell x\cos\theta$$

Si $B$ fuera perpendicular a los rieles, sería $\phi = B\ell x$; el $\cos\theta$ es la parte de $B$ que atraviesa la espira.

**Paso 3 — Fem.** $B$, ℓ y θ no cambian; solo cambia $x$, a razón $\frac{dx}{dt} = v$:

$$\lvert\mathcal E\rvert = \frac{d\phi}{dt} = B\ell\cos\theta\frac{dx}{dt} = B\ell v\cos\theta$$

**Paso 4 — Corriente.** La resistencia es la única del circuito (rieles y barra ideales): por la **ley de Ohm**, $I = \frac{\mathcal E}{R} = \frac{B\ell v\cos\theta}{R}$.

**Paso 5 — Sentido (Lenz).** Al bajar la barra, $x$ crece y entra más flujo hacia abajo. La corriente inducida circula de modo de crear un campo hacia arriba adentro de la espira, para oponerse a ese aumento. Con ese sentido de corriente, la fuerza sobre la barra frena la bajada.

**Paso 6 — Fuerza magnética.** $\vec F = I\vec\ell\times\vec B$. La barra es horizontal (va de un riel al otro) y $\vec B$ es vertical: el ángulo entre ellos es 90°, así que $F = I\ell B$. El producto vectorial es perpendicular a los dos, o sea **horizontal** y perpendicular a la barra, apuntando hacia el lado de la subida:

$$F_M = I\ell B = \frac{B\ell v\cos\theta}{R}\ell B = \frac{B^2\ell^2v\cos\theta}{R}$$

**Paso 7 — Proyectar sobre el plano.** La barra solo se mueve a lo largo de los rieles, así que se usa la segunda ley de Newton en esa dirección.

- El peso $mg$ es vertical: su componente a lo largo del plano es $mg\ \mathrm{sen}\ \theta$, hacia abajo.
- La fuerza magnética es horizontal: forma un ángulo θ con el plano, así que su componente a lo largo del plano es $F_M\cos\theta$, hacia arriba. La otra componente, $F_M\ \mathrm{sen}\ \theta$, empuja la barra contra los rieles y la compensa la normal.
- La normal es perpendicular al plano: no aporta a lo largo de él.

$$mg\ \mathrm{sen}\ \theta - \frac{B^2\ell^2\cos^2\theta}{R}v = ma$$

**Paso 8 — Velocidad terminal.** Se iguala $a = 0$ y se despeja $v$:

$$\frac{B^2\ell^2\cos^2\theta}{R}v_T = mg\ \mathrm{sen}\ \theta \quad\Rightarrow\quad v_T = \frac{mgR\ \mathrm{sen}\ \theta}{B^2\ell^2\cos^2\theta}$$

**Paso 9 — Cómo llega a $v_T$** (no lo piden). La ecuación del paso 7 es $m\frac{dv}{dt} = mg\ \mathrm{sen}\ \theta - kv$, con $k = \frac{B^2\ell^2\cos^2\theta}{R}$. Partiendo del reposo, su solución es:

$$v(t) = v_T\left(1 - e^{-t/\tau}\right) \qquad \tau = \frac{m}{k} = \frac{mR}{B^2\ell^2\cos^2\theta}$$

La velocidad se acerca a $v_T$ sin pasarla nunca.

**Paso 10 — Controles.**

- **Unidades.** $\frac{B\ell v}{R}$ es una corriente y $I\ell B$ es una fuerza, así que $\frac{B^2\ell^2}{R}v$ es una fuerza. Entonces $v_T = \frac{mg\ \mathrm{sen}\ \theta}{B^2\ell^2\cos^2\theta/R}$ es una fuerza dividida por (fuerza/velocidad): una velocidad.
- **B perpendicular a los rieles.** Si en vez de vertical el campo fuera perpendicular al plano, desaparecerían los dos $\cos\theta$: $v_T = \frac{mgR\ \mathrm{sen}\ \theta}{B^2\ell^2}$. Con rieles verticales ($\theta = 90°$) da $\frac{mgR}{B^2\ell^2}$, el resultado de la [barra que cae](../6%20-%20Inducci%C3%B3n%20Magn%C3%A9tica/practica.md#ejercicio-11).
- **Plano casi vertical con B vertical.** Si θ se acerca a 90°, $\cos\theta \to 0$: casi no hay flujo ni frenado, y $v_T$ se hace enorme. Tiene sentido: la barra cae casi en caída libre.

</details>

</details>

**Respuesta:** $v_T = \dfrac{mgR\ \mathrm{sen}\ \theta}{B^2\ell^2\cos^2\theta}$, a lo largo de los rieles, hacia abajo.

> **Ojo con el pizarrón.** En el renglón de $a = 0$ quedó escrito $B^3$; es $B^2$, como en el renglón anterior y en el resultado final (la fuerza es $I\ell B$ con $I \propto B$).

</details>

**Ejercicios parecidos.**

- [Ej. 11 de la práctica de Inducción](../6%20-%20Inducci%C3%B3n%20Magn%C3%A9tica/practica.md#ejercicio-11): la misma barra con rieles verticales; da $v_T = \frac{mgR}{B^2\ell^2}$.
- [Ej. 10 de la práctica de Magnetostática](../5%20-%20Magnetost%C3%A1tica/practica.md#ejercicio-10): plano inclinado con B vertical, pero con la corriente impuesta por una fuente. Ahí aparece la misma proyección $F\cos\theta$ de la fuerza horizontal.
- En los parciales, la barra sobre rieles es el [tipo 10 de la guía de resolución](guia-de-resolucion-6-induccion.md#10-barra-sobre-rieles).

---

### Ejercicio 2

*(Enunciado reconstruido.)* Un núcleo de hierro cerrado, de permeabilidad relativa μ<sub>r</sub>=4000, longitud media ℓ<sub>m</sub>=0,5 m y sección S=2 cm², tiene dos bobinados. El primario, de N<sub>1</sub>=500 vueltas, se conecta a una fem ℰ=20 V a través de una resistencia R=100 Ω y una llave. El secundario, de N<sub>2</sub>=1000 vueltas, tiene sus bornes A y B abiertos.
**a)** Calcule la autoinductancia de cada bobinado.
**b)** Calcule la inductancia mutua.
**c)** *(Agregado: el pizarrón no llega hasta acá, pero usa los datos ℰ y R.)* Se cierra la llave. Calcule la corriente final del primario, la constante de tiempo y la tensión entre A y B justo después de cerrar.

![Transformador: núcleo de hierro con el primario de N1 vueltas conectado a ℰ, R y una llave, y el secundario de N2 vueltas con bornes A y B abiertos](img/repaso-transformador.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Campo en el núcleo (Ampère para H).** Por el camino medio del núcleo, de largo $\ell_m$, se enlaza $N_1$ veces la corriente $I_1$:

$$H\ell_m = N_1I_1 \quad\Rightarrow\quad H = \frac{N_1I_1}{\ell_m} \qquad B = \mu H = \mu_0\mu_r\frac{N_1I_1}{\ell_m}$$

**Paso 2 — Autoinductancia del primario.** $L_1I_1 = N_1\phi_1 = N_1BS$:

$$L_1 = \frac{\mu_0\mu_rN_1^2S}{\ell_m} = \frac{4\pi\times10^{-7}\cdot4000\cdot500^2\cdot2\times10^{-4}}{0{,}5}\ \text{H} = 0{,}5027\ \text{H}$$

**Paso 3 — Autoinductancia del secundario.** Igual, con $N_2$:

$$L_2 = \frac{\mu_0\mu_rN_2^2S}{\ell_m} = 4L_1 = 2{,}0106\ \text{H}$$

**Paso 4 — Inductancia mutua (ítem b).** Todo el flujo del primario pasa por el núcleo y atraviesa las $N_2$ vueltas del secundario: $MI_1 = N_2BS$.

$$⭐\ M = \frac{\mu_0\mu_rN_1N_2S}{\ell_m} = \sqrt{L_1L_2} = 1{,}0053\ \text{H}$$

**Paso 5 — Ítem c.** Con el secundario abierto, el primario es un circuito RL:

$$I_\infty = \frac{\mathcal E}{R} = 0{,}2\ \text{A} \qquad \tau = \frac{L_1}{R} = 5{,}03\ \text{ms} \qquad \lvert V_{AB}(0)\rvert = M\frac{\mathcal E}{L_1} = \frac{N_2}{N_1}\mathcal E = 40\ \text{V}$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Un anillo de hierro (el núcleo) con dos bobinas enrolladas: es un **transformador**. La primera, de 500 vueltas, está en un circuito con una pila de 20 V, una resistencia de 100 Ω y una llave. La segunda, de 1000 vueltas, tiene los cables sueltos (A y B).
- **a)** Cuánto vale la autoinductancia de cada bobina. **b)** Cuánto vale la inductancia mutua entre las dos.
- **c)** Qué pasa al cerrar la llave: hacia qué corriente va el primario, en cuánto tiempo, y qué tensión aparece en A-B.

**La idea, desde cero.** Una bobina con corriente produce un campo magnético. Si está enrollada sobre hierro, el hierro **multiplica** el campo por su permeabilidad relativa $\mu_r$: $B = \mu_r B_0$, donde $B_0$ es el campo que habría en el vacío. Es lo mismo que hace un dieléctrico con el campo eléctrico, pero al revés: el dieléctrico lo divide por $\kappa$ y el hierro lo multiplica por $\mu_r$.

Para no arrastrar el $\mu_r$ se usa el vector $\vec H = \frac{\vec B}{\mu}$, con $\mu = \mu_0\mu_r$. $H$ depende solo de las corrientes externas (las de los bobinados), y cumple la **ley de Ampère** sin el $\mu$: la circulación de $H$ por un camino cerrado es la corriente que ese camino enlaza.

El núcleo es cerrado, así que el campo queda adentro del hierro y recorre todo el anillo. Eso tiene dos consecuencias:

- todo el flujo que produce una bobina pasa por la otra (acoplamiento perfecto);
- el núcleo se comporta como un solenoide doblado sobre sí mismo, de largo $\ell_m$ (la longitud media del anillo).

La **autoinductancia** $L$ es el flujo que una bobina se manda a sí misma por cada ampere: $LI = N\phi$. La **inductancia mutua** $M$ es el flujo que una bobina le manda a la otra por cada ampere: $MI_1 = N_2\phi_1$.

**Resolución explicada.**

**Paso 1 — Ampère para H.** Se toma como camino la línea media del núcleo, de largo $\ell_m$. Por simetría, $H$ tiene el mismo valor en todo el camino y apunta a lo largo de él: la circulación es $H\ell_m$. El camino atraviesa las $N_1$ vueltas del primario, cada una con $I_1$: enlaza $N_1I_1$. Entonces $H = \frac{N_1I_1}{\ell_m}$ y $B = \mu_0\mu_r\frac{N_1I_1}{\ell_m}$.

Es la fórmula del solenoide, $B = \mu_0 nI$ con $n = \frac{N_1}{\ell_m}$, multiplicada por $\mu_r$.

**Paso 2 — Flujo por vuelta.** $B$ es uniforme y perpendicular a la sección $S$ del núcleo: $\phi_1 = BS = \mu_0\mu_r\frac{N_1I_1}{\ell_m}S$.

**Paso 3 — $L_1$.** El primario tiene $N_1$ vueltas y cada una abraza $\phi_1$: $L_1I_1 = N_1\phi_1$. Se simplifica $I_1$:

$$L_1 = \frac{\mu_0\mu_rN_1^2S}{\ell_m}$$

Cuentas: $\mu_0\mu_r = 4\pi\times10^{-7}\cdot4000 = 5{,}027\times10^{-3}$ T·m/A. $N_1^2 = 250000$. $S = 2\ \text{cm}^2 = 2\times10^{-4}\ \text{m}^2$. Resultado: $L_1 = \frac{5{,}027\times10^{-3}\cdot250000\cdot2\times10^{-4}}{0{,}5} = 0{,}5027$ H.

**Paso 4 — $L_2$.** Mismo razonamiento con una corriente $I_2$ en el secundario: $L_2 = \frac{\mu_0\mu_rN_2^2S}{\ell_m}$. Como $N_2 = 2N_1$ y $L$ va con $N^2$, $L_2 = 4L_1 = 2{,}0106$ H.

**Paso 5 — $M$.** El flujo $\phi_1$ del primario recorre todo el núcleo y pasa por las $N_2$ vueltas del secundario: $MI_1 = N_2\phi_1 = N_2\mu_0\mu_r\frac{N_1I_1}{\ell_m}S$. Se simplifica $I_1$:

$$M = \frac{\mu_0\mu_rN_1N_2S}{\ell_m} = 1{,}0053\ \text{H}$$

**Paso 6 — Control: $M = \sqrt{L_1L_2}$.** Multiplicando las fórmulas de $L_1$ y $L_2$: $L_1L_2 = \left(\frac{\mu_0\mu_rS}{\ell_m}\right)^2N_1^2N_2^2$, cuya raíz es justo $M$. Esto pasa solo cuando **todo** el flujo de una bobina atraviesa a la otra (acoplamiento perfecto, $k = 1$). En general $M = k\sqrt{L_1L_2}$ con $k \le 1$. $\sqrt{0{,}5027\cdot2{,}0106} = 1{,}0053$ H ✓.

**Paso 7 — Ítem c: el primario.** Los bornes A-B están abiertos, así que por el secundario no circula corriente y no afecta al primario. El primario es una pila, una resistencia y una bobina en serie (circuito **RL**). Por la ley de mallas, $\mathcal E = RI_1 + L_1\frac{dI_1}{dt}$. Su solución, partiendo de $I_1 = 0$:

$$I_1(t) = \frac{\mathcal E}{R}\left(1 - e^{-t/\tau}\right) \qquad \tau = \frac{L_1}{R}$$

La corriente sube hasta $\frac{\mathcal E}{R} = \frac{20}{100} = 0{,}2$ A, con $\tau = \frac{0{,}5027}{100} = 5{,}03$ ms.

**Paso 8 — Ítem c: la tensión en A-B.** Mientras $I_1$ cambia, cambia el flujo en el secundario y aparece una fem: $\lvert\mathcal E_2\rvert = M\frac{dI_1}{dt}$. Derivando $I_1(t)$: $\frac{dI_1}{dt} = \frac{\mathcal E}{L_1}e^{-t/\tau}$. Justo al cerrar ($t = 0$):

$$\lvert V_{AB}(0)\rvert = M\frac{\mathcal E}{L_1} = \frac{N_2}{N_1}\mathcal E = 2\cdot20\ \text{V} = 40\ \text{V}$$

Después decae como $40e^{-t/\tau}$ V. Cuando la corriente llega a 0,2 A y deja de cambiar, $V_{AB} = 0$: un transformador **no transforma corriente continua**; solo hay tensión en el secundario mientras la corriente del primario cambia. El signo de $V_{AB}$ depende del sentido de los bobinados, que el dibujo no deja claro.

</details>

</details>

**Respuesta:**
- a) $L_1 = 0{,}5027$ H y $L_2 = 2{,}0106$ H
- b) $M = 1{,}0053$ H $= \sqrt{L_1L_2}$
- c) $I_\infty = 0{,}2$ A; $\tau = 5{,}03$ ms; $\lvert V_{AB}(0)\rvert = 40$ V, que decae a cero

</details>

**Ejercicios parecidos.** En los parciales, la autoinductancia y la inductancia mutua son el [tipo 13 de la guía de resolución](guia-de-resolucion-6-induccion.md#13-autoinductancia-e-inductancia-mutua-de-solenoides), con solenoides en el aire. Este ejercicio es lo mismo con dos cambios: el solenoide está doblado en un anillo de largo $\ell_m$, y el hierro multiplica todo por $\mu_r$.

---

Volver al [índice de parciales](README.md).
