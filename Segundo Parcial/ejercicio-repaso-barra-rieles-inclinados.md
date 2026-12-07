# 2º Parcial — Ejercicio de repaso: barra sobre rieles inclinados con B vertical (sin fecha)

[Enunciado, hoja 1 (foto)](Aula%20Virtual/Ejercicio%20de%20repaso%20-%20barra%20en%20rieles%20inclinados%20-%20Enunciado%20(1).jpeg) · [Enunciado, hoja 2 (foto)](Aula%20Virtual/Ejercicio%20de%20repaso%20-%20barra%20en%20rieles%20inclinados%20-%20Enunciado%20(2).jpeg) · [Resolución del pizarrón (foto)](Aula%20Virtual/Ejercicio%20de%20repaso%20-%20barra%20en%20rieles%20inclinados%20-%20Resoluci%C3%B3n%20(pizarr%C3%B3n).jpeg) · Tema: fem de movimiento y velocidad terminal de una barra que cae por un plano inclinado.

> **De dónde sale.** No es de un parcial: es un ejercicio de repaso hecho en clase, copiado de un cuaderno junto con la foto del pizarrón donde se resolvió. Es literal y está resuelto en forma literal, sin números. Se resuelve con el mismo método que la resolución del pizarrón.

Cada ejercicio tiene un botón **Solución** con la respuesta y, adentro, un botón **Solución paso a paso** con la resolución corta (fórmulas y cuentas). Dentro de ese está **Solución paso a paso desde 0**, que traduce el enunciado, explica la teoría desde cero y deduce cada fórmula. El resultado coincide con el de la resolución del pizarrón.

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

Volver al [índice de parciales](README.md).
