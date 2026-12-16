# 1er Recuperatorio del 2º Parcial — 10/12/2026

[Enunciado original (PDF)](Aula%20Virtual/2026-12-10%20-%201er%20Recuperatorio%202do%20Parcial.pdf) · [Resolución del profesor (PDF)](Aula%20Virtual/2026-12-10%20-%201er%20Recuperatorio%202do%20Parcial%20-%20Resoluci%C3%B3n.pdf) · Temas: capacitores en un circuito con resistencias y una llave, barra que gira con B(t) y alrededor de un punto interior, tres hilos paralelos (punto de campo nulo).

Cada ejercicio tiene un botón **Solución** con la respuesta y, adentro, un botón **Solución paso a paso** con la resolución corta (fórmulas y cuentas). Dentro de ese está **Solución paso a paso desde 0**, que traduce el enunciado, explica la teoría desde cero y deduce cada fórmula. Los resultados coinciden con la resolución del profesor.

Volver al [índice de parciales](README.md).

---

### Ejercicio 1

En el circuito de la figura, inicialmente la llave se halla abierta y los capacitores están descargados.
**a)** Determine la potencia entregada por la batería, inmediatamente después de cerrar la llave.
**b)** Calcule la carga final que adquieren los capacitores.
**Datos:** V, R, C.

![Circuito: a la izquierda una R; en el medio R, la batería V, C1 = C y la llave en serie; a la derecha 2R y C2 = 2C en serie](img/2026-12-10-ej1.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Ítem a: capacitores como cables.** Recién cerrada la llave, los capacitores están descargados: $V_C = Q/C = 0$, así que se comportan como cables. La rama del medio (R y la batería) alimenta a la $R$ de la izquierda y a la $2R$ de la derecha, que quedan en paralelo:

$$R_\parallel = \frac{R\cdot2R}{R + 2R} = \frac23R \qquad R_{eq} = R + \frac23R = \frac53R$$

**Paso 2 — Corriente y potencia.**

$$I = \frac{V}{R_{eq}} = \frac{3V}{5R} \qquad ⭐\ P = VI = \frac{3V^2}{5R}$$

**Paso 3 — Ítem b: estado final.** Las ramas del medio y de la derecha tienen un capacitor, así que al final no llevan corriente. La $R$ de la izquierda no puede formar ninguna malla sin pasar por un capacitor: tampoco lleva corriente. Sin corriente, ninguna $R$ tiene caída.

- Entre los dos nodos la tensión es la de la $R$ izquierda: $0$.
- Rama del medio: $V = V_{C_1}$, así que $Q_1 = CV$.
- Rama de la derecha: $V_{C_2} = 0$, así que $Q_2 = 0$.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Un circuito con tres ramas entre dos nodos (arriba y abajo):
  - a la izquierda, una resistencia $R$;
  - en el medio, una $R$, la batería $V$, un capacitor $C_1 = C$ y la llave;
  - a la derecha, una $2R$ y un capacitor $C_2 = 2C$.
- Los capacitores empiezan descargados y la llave abierta.
- **a)** La potencia de la batería justo después de cerrar la llave. **b)** La carga de cada capacitor cuando pasó mucho tiempo.

**La idea, desde cero.** Un capacitor son dos placas separadas por un aislante. Su tensión es $V_C = \frac{Q}{C}$: depende de la carga que tiene.

- **Justo al cerrar**, todavía no tiene carga: $V_C = 0$. No tiene tensión, igual que un cable. Entonces, en ese instante, **se lo reemplaza por un cable**.
- **Después de mucho tiempo**, ya se cargó y la corriente por su rama se cortó (el aislante no la deja pasar). Entonces, al final, **se lo reemplaza por una rama abierta**.

La potencia que entrega una batería es $P = VI$, con $I$ la corriente que pasa por ella.

**Resolución explicada.**

**Paso 1 — El circuito justo al cerrar.** Con los capacitores como cables y la llave cerrada, la rama del medio es la batería con su $R$. Por los nodos de arriba y de abajo, la corriente que sale de esa rama se divide entre la $R$ de la izquierda y la $2R$ de la derecha. Esas dos están conectadas entre los mismos nodos: están en **paralelo**.

**Paso 2 — Resistencia equivalente.** Dos resistencias en paralelo equivalen a $\frac{R_aR_b}{R_a + R_b}$: $\frac{R\cdot2R}{3R} = \frac23R$. Ese paralelo está en serie con la $R$ del medio, porque toda la corriente de la batería pasa por las dos: $R_{eq} = R + \frac23R = \frac53R$.

**Paso 3 — Potencia (ítem a).** Por la ley de Ohm, la corriente de la batería es $I = \frac{V}{R_{eq}} = \frac{3V}{5R}$. La potencia: $P = VI = \frac{3V^2}{5R}$.

**Paso 4 — El circuito al final.** Las ramas del medio y de la derecha están cortadas por sus capacitores. La $R$ de la izquierda solo podría llevar corriente si hubiera un camino cerrado, y cualquier camino cerrado que pase por ella sigue por la rama del medio o la de la derecha. Entonces **no circula corriente por ningún lado**, y ninguna resistencia tiene caída ($V = RI = 0$).

**Paso 5 — Tensión entre los nodos.** Entre el nodo de arriba y el de abajo está la $R$ izquierda, sin caída: los dos nodos quedan al mismo potencial.

**Paso 6 — Carga de $C_1$.** Recorriendo la rama del medio de un nodo al otro: la $R$ no tiene caída, la batería sube $V$, y el capacitor tiene que bajar lo mismo para volver al mismo potencial. Entonces $V_{C_1} = V$ y $Q_1 = CV$.

**Paso 7 — Carga de $C_2$.** En la rama de la derecha, la $2R$ no tiene caída y los extremos están al mismo potencial: $V_{C_2} = 0$ y $Q_2 = 0$. $C_2$ se carga un poco al principio, pero después se descarga por la $R$ de la izquierda.

</details>

</details>

**Respuesta:** a) $P = \dfrac{3V^2}{5R}$; b) $Q_1 = CV$ y $Q_2 = 0$.

</details>

---

### Ejercicio 2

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

### Ejercicio 3

Tres hilos muy largos se hallan dispuestos de forma paralela y coplanar, separados por una distancia D entre hilos adyacentes. Todos transportan la misma corriente I dirigida en el mismo sentido en todos los casos. ¿Existen puntos donde el campo magnético sea nulo? En caso afirmativo, determine uno cualquiera de ellos, expresando la solución únicamente en términos de D e **indicando la ubicación claramente**. En caso negativo, justifique claramente.

![Tres hilos paralelos verticales, separados D, con la misma corriente I hacia arriba](img/2026-12-10-ej3.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Zonas.** Se numeran las zonas del plano de izquierda a derecha: ① a la izquierda de todo, ② entre el hilo izquierdo y el central, ③ entre el central y el derecho, ④ a la derecha de todo. En ① y ④ los tres hilos están del mismo lado, sus campos tienen el mismo sentido y no se pueden anular.

**Paso 2 — Zona ②.** Sea $x$ la distancia al hilo central. El hilo izquierdo, a $D - x$, da campo de un sentido; el central, a $x$, y el derecho, a $D + x$, dan el opuesto. Con $B = \frac{\mu_0I}{2\pi d}$:

$$\frac{\mu_0I}{2\pi(D - x)} = \frac{\mu_0I}{2\pi x} + \frac{\mu_0I}{2\pi(D + x)} \quad\Rightarrow\quad \frac{1}{D - x} - \frac{1}{D + x} = \frac1x$$

**Paso 3 — Despeje.**

$$\frac{2x}{D^2 - x^2} = \frac1x \quad\Rightarrow\quad 2x^2 = D^2 - x^2 \quad\Rightarrow\quad ⭐\ x = \frac{D}{\sqrt3} \approx 0{,}577D$$

Por simetría, en la zona ③ pasa lo mismo: hay otra recta de campo nulo a $\frac{D}{\sqrt3}$ a la derecha del hilo central.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Tres cables rectos y largos, paralelos y en un mismo plano, separados $D$. Los tres llevan la misma corriente $I$, hacia el mismo lado.
- **Qué piden:** si hay algún lugar donde el campo magnético total sea cero, y si lo hay, dónde, solo en función de $D$.

**La idea, desde cero.** Un hilo largo con corriente produce un campo que da vueltas alrededor del hilo, de módulo $B = \frac{\mu_0I}{2\pi d}$, donde $d$ es la distancia al hilo. Se debilita al alejarse. En el plano de los hilos, el campo de cada hilo es perpendicular al plano: sale de un lado del hilo y entra del otro (regla de la mano derecha: pulgar en el sentido de la corriente, los dedos dan el giro del campo).

El campo total es la **suma** de los tres (**superposición**). Para que dé cero, los campos tienen que tener sentidos opuestos y compensarse en módulo.

**Resolución explicada.**

**Paso 1 — Dónde no puede ser.** Con las corrientes hacia arriba, a la derecha de un hilo el campo entra al plano y a la izquierda sale. En la zona ①, a la izquierda de los tres, los tres campos salen: se suman y no se anulan. En la zona ④, los tres entran. Tampoco.

**Paso 2 — Dónde puede ser.** En la zona ②, el hilo izquierdo queda a la izquierda del punto (su campo entra), y los otros dos quedan a la derecha (sus campos salen). Hay sentidos opuestos, así que puede haber compensación.

**Paso 3 — Ecuación.** Sea $x$ la distancia del punto al hilo central. Distancias: al izquierdo, $D - x$; al central, $x$; al derecho, $D + x$. Lo que entra tiene que igualar a lo que sale. Simplificando el factor común $\frac{\mu_0I}{2\pi}$:

$$\frac{1}{D - x} = \frac1x + \frac{1}{D + x}$$

**Paso 4 — Despeje.** Se pasa $\frac{1}{D + x}$ restando y se usa denominador común: $\frac{1}{D - x} - \frac{1}{D + x} = \frac{(D + x) - (D - x)}{(D - x)(D + x)} = \frac{2x}{D^2 - x^2}$. Queda $\frac{2x}{D^2 - x^2} = \frac1x$. Multiplicando en cruz: $2x^2 = D^2 - x^2$, o sea $3x^2 = D^2$, y $x = \frac{D}{\sqrt3}$ (la distancia es positiva).

**Paso 5 — Control.** $\frac{D}{\sqrt3} \approx 0{,}577D$ está entre 0 y $D$: cae dentro de la zona ②, como se supuso. Está más cerca del hilo izquierdo ($0{,}42D$) que del central: tiene sentido, porque el izquierdo tiene que compensar solo a dos hilos.

**Paso 6 — El otro punto.** El dibujo es simétrico respecto del hilo central: en la zona ③ pasa lo mismo a $\frac{D}{\sqrt3}$ a la derecha del central. Como los hilos son infinitos, en realidad son dos **rectas** de campo nulo, paralelas a los hilos.

</details>

</details>

**Respuesta:** Sí. El campo se anula en el plano de los hilos, a $\dfrac{D}{\sqrt3} \approx 0{,}577D$ del hilo central, entre el hilo central y cualquiera de los otros dos (son dos rectas paralelas a los hilos, una a cada lado del central).

</details>

---

Volver al [índice de parciales](README.md).
