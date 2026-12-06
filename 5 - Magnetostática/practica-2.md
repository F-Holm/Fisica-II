# Tema 5 — Magnetostática: ejercicios resueltos (parte 2)

Ejercicios 15 a 27. [← Parte 1](practica.md) (ejercicios 1 a 14, con la introducción y el índice de ejercicios).

---

### Ejercicio 15

⭐ **Sirve para el 2º Parcial** (parecido a ejercicios de parcial): practica el [tipo 6: Hilo doblado: Biot-Savart por tramos](../Segundo%20Parcial/guia-de-resolucion-5-magnetostatica.md#6-hilo-doblado-biot-savart-por-tramos) de la guía de resolución.

La figura muestra un alambre recto semiinfinito circulado por una corriente de intensidad *i*. Por comodidad se ha hecho coincidir al cable con el semieje positivo Z. Calcule el campo magnético generado por este alambre en puntos a una distancia *R* enfrentados al semieje que contiene al cable (por ejemplo, el punto P<sub>1</sub> de la figura) y puntos a una distancia *R* enfrentados al semieje que no contiene corrientes (como el punto P<sub>2</sub> de la figura).

![Figura del ejercicio 15](img/ej-15.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Fórmula del hilo finito.** Con $\theta$ medido desde la perpendicular al hilo que pasa por el punto:

$$B = \frac{\mu_0 i}{4\pi R}(\sin\theta_2 - \sin\theta_1)$$

**Paso 2 — Ángulos.** El punto está a altura $z_0$ y distancia $R$ del eje. El hilo va de $z = 0$ a $z = \infty$.

- Extremo en el infinito: $\sin\theta_2 = 1$.
- Extremo en el origen, que está a una altura $-z_0$ respecto del punto: $\sin\theta_1 = \dfrac{-z_0}{\sqrt{R^2 + z_0^2}}$.

**Paso 3 — Resultado.**

$$B = \frac{\mu_0 i}{4\pi R}\left(1 + \frac{z_0}{\sqrt{R^2 + z_0^2}}\right) = \frac{\mu_0 i}{4\pi R}\left(1 + \frac{\text{sg}(z_0)}{\sqrt{1 + R^2/z_0^2}}\right)$$

- Para P₁ ($z_0 > 0$, enfrentado al cable) el campo es **mayor** que el de un hilo semiinfinito visto desde su extremo; para $z_0 \to \infty$ tiende al del hilo infinito, $\mu_0 i/(2\pi R)$.
- Para P₂ ($z_0 < 0$) es menor y tiende a 0 al alejarse.
- La dirección es $\hat e_\phi$ (circula alrededor del eje Z según la mano derecha).

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Un alambre semiinfinito sobre el semieje $z > 0$, con corriente $i$.
- **Qué piden:** el campo a distancia $R$ del eje, tanto en puntos enfrentados al alambre ($z_0 > 0$) como en puntos enfrentados a la parte sin cable ($z_0 < 0$).

**La idea, desde cero.** El campo de un cable es la suma de lo que aporta cada pedacito, según Biot-Savart: $d\vec B = \dfrac{\mu_0 i}{4\pi}\dfrac{d\vec l\times\hat r}{r^2}$, con $\hat r$ apuntando del pedacito al punto. Para un tramo recto, con el punto a distancia $R$ de su recta y $x$ medido desde el pie de la perpendicular, $\lvert d\vec l\times\hat r\rvert = \dfrac{R\ dx}{\sqrt{x^2 + R^2}}$, y la integral da

$$B = \frac{\mu_0 i}{4\pi}\int_{x_1}^{x_2}\frac{R\ dx}{(x^2 + R^2)^{3/2}} = \frac{\mu_0 i}{4\pi R}\left[\frac{x}{\sqrt{x^2 + R^2}}\right]_{x_1}^{x_2} = \frac{\mu_0 i}{4\pi R}(\sin\theta_2 - \sin\theta_1)$$

(primitiva con $x = R\tan u$). $\theta$ es el ángulo con que el punto ve cada extremo, medido desde la perpendicular y con signo. Un tramo que apunta directo hacia el punto no aporta nada, porque ahí $d\vec l\parallel\hat r$. Acá un extremo está en el infinito ($\sin\theta_2 = 1$) y el otro en el origen, que visto desde el punto está a una altura $-z_0$.

**Resolución explicada.**

**Deducción de la integral del tramo recto.** Con el punto a distancia $R$ de la recta del cable y $x$ la posición de un pedacito medida desde el pie de la perpendicular: la distancia es $r = \sqrt{x^2 + R^2}$ y $\lvert d\vec l\times\hat r\rvert = dx\ \mathrm{sen}\ \phi = dx\ R/r$. Biot-Savart queda $dB = \dfrac{\mu_0 i}{4\pi}\dfrac{R\ dx}{(x^2 + R^2)^{3/2}}$. Con la sustitución $x = R\tan u$ ($dx = R\sec^2u\ du$ y $x^2 + R^2 = R^2\sec^2u$), el integrando queda $\cos u\ du/R$, cuya primitiva es $\mathrm{sen}\ u/R = \dfrac{x}{R\sqrt{x^2 + R^2}}$. Por eso:

$$B = \frac{\mu_0 i}{4\pi R}\left[\frac{x}{\sqrt{x^2 + R^2}}\right]_{x_1}^{x_2}$$

**Paso 1 — Coordenadas.** El cable va de $z = 0$ a $z = \infty$. El punto está a altura $z_0$, así que la posición de cada pedacito respecto del pie de la perpendicular es $x = z - z_0$: va de $x_1 = -z_0$ a $x_2 = \infty$.

**Paso 2 — Evaluar.** En el infinito, $\dfrac{x}{\sqrt{x^2 + R^2}}\to1$. En $x_1 = -z_0$ vale $\dfrac{-z_0}{\sqrt{z_0^2 + R^2}}$:

$$B = \frac{\mu_0 i}{4\pi R}\left(1 + \frac{z_0}{\sqrt{z_0^2 + R^2}}\right)$$

**Paso 3 — Los dos casos.**

- P₁ ($z_0 > 0$): el segundo término suma. Si $z_0\to\infty$, tiende a $1 + 1 = 2$ y queda el hilo infinito, $\mu_0 i/2\pi R$: lejos del extremo, el cable "parece" infinito.
- P₂ ($z_0 < 0$): el segundo término resta. Si $z_0\to-\infty$, tiende a $1 - 1 = 0$: el cable queda todo de un lado y lejos.
- En $z_0 = 0$ (frente al extremo) vale $\mu_0 i/4\pi R$: la mitad del hilo infinito.

**Paso 4 — Dirección.** Cada $d\vec l\times\hat r$ es perpendicular al cable y a la recta hacia el punto: el campo gira alrededor del eje Z ($\hat e_\phi$), según la mano derecha.

</details>

</details>

**Respuesta:** $\vec B(R) = \dfrac{\mu_0 i}{4\pi R}\left(1 + \dfrac{\text{sg}(z_0)}{\sqrt{1 + \frac{R^2}{z_0^2}}}\right)\hat e_\phi$

</details>

---

### Ejercicio 16

⭐ **Sirve para el 2º Parcial** (parecido a ejercicios de parcial): practica el [tipo 6: Hilo doblado: Biot-Savart por tramos](../Segundo%20Parcial/guia-de-resolucion-5-magnetostatica.md#6-hilo-doblado-biot-savart-por-tramos) de la guía de resolución.

La figura muestra un segmento rectilíneo de alambre, de longitud *L*, que conduce una corriente de intensidad *i* (no se muestran los alambres que completan el circuito y que a los efectos de este cálculo pueden ser ignorados). Calcule el campo magnético que la corriente genera en un punto *P* ubicado a una distancia *R* del alambre, y a una distancia *h>L/2* del centro del mismo.

![Figura del ejercicio 16](img/ej-16.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Ubicar los extremos respecto del punto.** P está a una altura $h$ por encima del centro del segmento. Los extremos están en $\pm L/2$, es decir a alturas $-(h - L/2)$ y $-(h + L/2)$ respecto de P: **los dos por debajo**.

**Paso 2 — Senos de los ángulos.** Con la fórmula $B = \frac{\mu_0 i}{4\pi R}(\sin\theta_2 - \sin\theta_1)$:

$$\sin\theta_2 = \frac{-(h - L/2)}{\sqrt{R^2 + (h - L/2)^2}} \qquad \sin\theta_1 = \frac{-(h + L/2)}{\sqrt{R^2 + (h + L/2)^2}}$$

**Paso 3 — Resultado.**

$$\vec B = \frac{\mu_0 i}{4\pi R}\left[\frac{h + L/2}{\left(R^2 + (h + L/2)^2\right)^{1/2}} - \frac{h - L/2}{\left(R^2 + (h - L/2)^2\right)^{1/2}}\right]\hat e_\phi$$

Es positivo, porque el primer término es mayor.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Un segmento recto de largo $L$ con corriente $i$, y un punto P a distancia $R$ de su recta y a una altura $h > L/2$ del centro del segmento: el pie de la perpendicular cae **afuera** del segmento.
- **Qué piden:** el campo en P.

**La idea, desde cero.** El campo de un cable es la suma de lo que aporta cada pedacito, según Biot-Savart: $d\vec B = \dfrac{\mu_0 i}{4\pi}\dfrac{d\vec l\times\hat r}{r^2}$, con $\hat r$ apuntando del pedacito al punto. Para un tramo recto, con el punto a distancia $R$ de su recta y $x$ medido desde el pie de la perpendicular, $\lvert d\vec l\times\hat r\rvert = \dfrac{R\ dx}{\sqrt{x^2 + R^2}}$, y la integral da

$$B = \frac{\mu_0 i}{4\pi}\int_{x_1}^{x_2}\frac{R\ dx}{(x^2 + R^2)^{3/2}} = \frac{\mu_0 i}{4\pi R}\left[\frac{x}{\sqrt{x^2 + R^2}}\right]_{x_1}^{x_2} = \frac{\mu_0 i}{4\pi R}(\sin\theta_2 - \sin\theta_1)$$

(primitiva con $x = R\tan u$). $\theta$ es el ángulo con que el punto ve cada extremo, medido desde la perpendicular y con signo. Un tramo que apunta directo hacia el punto no aporta nada, porque ahí $d\vec l\parallel\hat r$. Como el pie de la perpendicular cae afuera del segmento, los dos extremos quedan del mismo lado: los dos senos tienen el mismo signo y se **restan**.

**Resolución explicada.**

**Deducción de la integral** (la misma del ejercicio 15). Biot-Savart con $x$ medido desde el pie de la perpendicular y $x = R\tan u$ da $B = \dfrac{\mu_0 i}{4\pi R}\left[\dfrac{x}{\sqrt{x^2 + R^2}}\right]_{x_1}^{x_2}$.

**Paso 1 — Coordenadas de los extremos.** El pie de la perpendicular desde P está a una altura $h$ sobre el centro del segmento. Midiendo $x$ desde ahí, los extremos del segmento están en $x_1 = -(h + L/2)$ y $x_2 = -(h - L/2)$. Como $h > L/2$, los dos son negativos: todo el cable queda del mismo lado del pie.

**Paso 2 — Evaluar la primitiva.**

$$B = \frac{\mu_0 i}{4\pi R}\left[\frac{-(h - L/2)}{\sqrt{(h - L/2)^2 + R^2}} - \frac{-(h + L/2)}{\sqrt{(h + L/2)^2 + R^2}}\right]$$

Ordenando:

$$B = \frac{\mu_0 i}{4\pi R}\left[\frac{h + L/2}{\sqrt{R^2 + (h + L/2)^2}} - \frac{h - L/2}{\sqrt{R^2 + (h - L/2)^2}}\right]$$

**Paso 3 — Por qué se restan.** Cuando el pie cae dentro del segmento, los extremos están a lados opuestos y los dos términos suman. Acá están del mismo lado: el aporte del extremo lejano y el del cercano se restan. El resultado es positivo porque $x/\sqrt{x^2 + R^2}$ crece con $x$.

**Paso 4 — Dirección.** Perpendicular al cable y a la recta hacia P: alrededor del cable ($\hat e_\phi$), por la mano derecha.

</details>

</details>

**Respuesta:** $\vec B = \dfrac{\mu_0 i}{4\pi R}\left[\dfrac{h + (L/2)}{\left(R^2 + \left(h + \frac L2\right)^2\right)^{1/2}} - \dfrac{h - (L/2)}{\left(R^2 + \left(h - \frac L2\right)^2\right)^{1/2}}\right]\hat e_\phi$

</details>

---

### Ejercicio 17

⭐ **Sirve para el 2º Parcial** (parecido a ejercicios de parcial): practica el [tipo 3: Fuerza entre hilos](../Segundo%20Parcial/guia-de-resolucion-5-magnetostatica.md#3-fuerza-entre-hilos) y [tipo 6: Hilo doblado: Biot-Savart por tramos](../Segundo%20Parcial/guia-de-resolucion-5-magnetostatica.md#6-hilo-doblado-biot-savart-por-tramos) de la guía de resolución.

Por el alambre de la figura, en forma de U abierta, cuyo lado vertical mide L, circula una corriente *i*. Las ramas horizontales son rectas. En tal caso halle la expresión

a) de la fuerza que por unidad de longitud el alambre horizontal superior ejerce sobre el horizontal inferior (NO considere el alambre vertical);

b) del valor del campo magnético generado por la corriente *i* en un punto P situado a una distancia D a la izquierda del alambre vertical y a una altura L/2 del alambre inferior (en el plano del cuadro).

![Figura del ejercicio 17](img/ej-17.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Geometría.** Esquina superior derecha en el origen. Rama superior: semiinfinita hacia la izquierda, a $y = L$ (relativo a la rama inferior), con corriente $+x$. Lado vertical en $x = 0$, con corriente hacia abajo. Rama inferior: semiinfinita, a $y = 0$, con corriente $-x$.

**Paso 1 — Ítem a.** Sugerencia de la guía: usar el ejercicio 15 con $\text{sg}(z_0) = 1$ (el punto de la rama inferior está enfrentado a la rama superior) y hacer $z_0\to\infty$ (lejos de la esquina):

$$B = \frac{\mu_0 i}{4\pi L}\left(1 + \frac{1}{\sqrt{1 + L^2/z_0^2}}\right)\xrightarrow{z_0\to\infty}\frac{\mu_0 i}{2\pi L}$$

Las corrientes son antiparalelas, así que se repelen. Sobre el alambre inferior la fuerza va hacia abajo:

$$\frac{\vec F}{\ell} = i\ B\ (-\hat e_y) = \frac{\mu_0 i^2}{2\pi L}\ (-\hat e_y)$$

**Paso 2 — Ítem b: ramas horizontales.** P está a $L/2$ de cada rama, enfrentado a ellas (el pie de la perpendicular cae sobre el alambre, a una distancia $D$ de su extremo). Con el ejercicio 15, $R = L/2$, $z_0 = D$:

$$B_{rama} = \frac{\mu_0 i}{4\pi(L/2)}\left(1 + \frac{1}{\sqrt{1 + \frac{L^2}{4D^2}}}\right)$$

Sentidos: rama superior (corriente $+x$, P abajo): $\hat e_x\times(-\hat e_y) = -\hat e_z$. Rama inferior (corriente $-x$, P arriba): $(-\hat e_x)\times\hat e_y = -\hat e_z$. Se suman.

**Paso 3 — Ítem b: lado vertical.** P está en la mediatriz del segmento de longitud $L$, a distancia $D$:

$$B_{vert} = \frac{\mu_0 i}{4\pi D}\cdot2\cdot\frac{L/2}{\sqrt{L^2/4 + D^2}} = \frac{\mu_0 i}{\pi}\ \frac{L}{4D\sqrt{\frac{L^2}{4} + D^2}}$$

Sentido: corriente $-\hat e_y$, P a la izquierda: $(-\hat e_y)\times(-\hat e_x) = -\hat e_z$.

**Paso 4 — Suma.**

$$\vec B = \frac{\mu_0 i}{\pi}\left[\frac1L\left(1 + \frac{1}{\sqrt{1 + \frac{L^2}{4D^2}}}\right) + \frac{L}{4D\sqrt{\frac{L^2}{4} + D^2}}\right]\ (-\hat e_z)$$

> La guía escribe $\dfrac2L$ en lugar de $\dfrac1L$ y $\sqrt{L^2/(4D^2)}$ en lugar de $\sqrt{1 + L^2/(4D^2)}$. Con el resultado del ejercicio 15, cada rama aporta $\frac{\mu_0 i}{2\pi L}(1 + \dots)$ y las dos juntas $\frac{\mu_0 i}{\pi L}(1 + \dots)$.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Un alambre en forma de U abierta: dos ramas horizontales semiinfinitas separadas $L$, unidas por un lado vertical de largo $L$, con corriente $i$.
- **a)** La fuerza por metro que la rama de arriba hace sobre la de abajo, lejos de la esquina. **b)** El campo en un punto P a distancia $D$ a la izquierda del lado vertical, a media altura.

**La idea, desde cero.** El campo de un cable es la suma de lo que aporta cada pedacito, según Biot-Savart: $d\vec B = \dfrac{\mu_0 i}{4\pi}\dfrac{d\vec l\times\hat r}{r^2}$, con $\hat r$ apuntando del pedacito al punto. Para un tramo recto, con el punto a distancia $R$ de su recta y $x$ medido desde el pie de la perpendicular, $\lvert d\vec l\times\hat r\rvert = \dfrac{R\ dx}{\sqrt{x^2 + R^2}}$, y la integral da

$$B = \frac{\mu_0 i}{4\pi}\int_{x_1}^{x_2}\frac{R\ dx}{(x^2 + R^2)^{3/2}} = \frac{\mu_0 i}{4\pi R}\left[\frac{x}{\sqrt{x^2 + R^2}}\right]_{x_1}^{x_2} = \frac{\mu_0 i}{4\pi R}(\sin\theta_2 - \sin\theta_1)$$

(primitiva con $x = R\tan u$). $\theta$ es el ángulo con que el punto ve cada extremo, medido desde la perpendicular y con signo. Un tramo que apunta directo hacia el punto no aporta nada, porque ahí $d\vec l\parallel\hat r$. Para la fuerza: lejos de la esquina, la rama de arriba se ve como un hilo infinito, y las corrientes en las dos ramas van en sentidos opuestos, así que se repelen. Para el campo en P: se suman los tres tramos (dos semiinfinitos y uno finito), cada uno con su sentido.

**Resolución explicada.**

**Deducción que se usa** (ejercicio 15). Un cable semiinfinito visto desde un punto a distancia $R$ de su recta, cuyo pie está a una distancia $z_0$ del extremo y del lado del cable, da $B = \dfrac{\mu_0 i}{4\pi R}\left(1 + \dfrac{z_0}{\sqrt{z_0^2 + R^2}}\right)$. Un tramo finito visto desde su mediatriz a distancia $D$ da $B = \dfrac{\mu_0 i}{4\pi D}\cdot\dfrac{2(L/2)}{\sqrt{(L/2)^2 + D^2}}$ (primitiva entre $-L/2$ y $L/2$).

**Paso 1 — Ítem a): campo de la rama de arriba sobre la de abajo.** Un punto de la rama de abajo, lejos de la esquina, está a distancia $L$ de la rama de arriba y con el pie muy adentro de ella ($z_0\to\infty$). La fórmula tiende a $\frac{\mu_0 i}{4\pi L}\cdot2 = \frac{\mu_0 i}{2\pi L}$: lejos de la esquina la rama se ve como un hilo infinito.

**Paso 2 — Ítem a): fuerza.** Sobre un largo $\ell$ de la rama de abajo, $F = i\ell B$. Las corrientes de las dos ramas van en sentidos opuestos (la U da la vuelta), así que se repelen: la fuerza sobre la de abajo va hacia abajo.

$$\frac{\vec F}{\ell} = \frac{\mu_0 i^2}{2\pi L}\ (-\hat e_y)$$

**Paso 3 — Ítem b): cada rama horizontal.** P está a $L/2$ de cada rama. El pie de la perpendicular cae sobre la rama, a una distancia $D$ de la esquina: $R = L/2$ y $z_0 = D$.

$$B_{rama} = \frac{\mu_0 i}{4\pi(L/2)}\left(1 + \frac{D}{\sqrt{D^2 + L^2/4}}\right) = \frac{\mu_0 i}{2\pi L}\left(1 + \frac{1}{\sqrt{1 + \frac{L^2}{4D^2}}}\right)$$

Sentidos con $\vec B \propto (\text{corriente})\times(\text{hacia el punto})$: la de arriba ($+\hat e_x$, P abajo) da $\hat e_x\times(-\hat e_y) = -\hat e_z$; la de abajo ($-\hat e_x$, P arriba) da $(-\hat e_x)\times\hat e_y = -\hat e_z$. Las dos apuntan igual: se suman, y juntas dan el doble.

**Paso 4 — Ítem b): lado vertical.** P está en su mediatriz, a distancia $D$:

$$B_{vert} = \frac{\mu_0 i}{4\pi D}\cdot\frac{L}{\sqrt{L^2/4 + D^2}}$$

Corriente hacia abajo, P a la izquierda: $(-\hat e_y)\times(-\hat e_x) = -\hat e_z$. También suma.

**Paso 5 — Total.** Los tres apuntan a $-\hat e_z$ (entrante):

$$B = \frac{\mu_0 i}{\pi L}\left(1 + \frac{1}{\sqrt{1 + \frac{L^2}{4D^2}}}\right) + \frac{\mu_0 i\ L}{4\pi D\sqrt{\frac{L^2}{4} + D^2}}$$

</details>

</details>

**Respuesta:**

- a) $\dfrac{\vec F}{\ell} = \dfrac{\mu_0 i^2}{2\pi L}(-\hat e_y)$
- b) $\vec B = \dfrac{\mu_0 i}{\pi}\left[\dfrac1L\left(1 + \dfrac{1}{\sqrt{1 + \frac{L^2}{4D^2}}}\right) + \dfrac{L}{4D\sqrt{\frac{L^2}{4} + D^2}}\right]\ (-\hat e_z)$ (la guía: $\dfrac{\mu_0 i}{\pi}\left[\dfrac2L\left(1 + \dfrac{1}{\sqrt{L^2/4D^2}}\right) + \dfrac{L}{4D\sqrt{L^2/4 + D^2}}\right]\ (-\hat e_z)$; ver nota)

</details>

---

### Ejercicio 18

⭐ **Sirve para el 2º Parcial** (parecido a ejercicios de parcial): practica el [tipo 5: Espiras: campo en el centro](../Segundo%20Parcial/guia-de-resolucion-5-magnetostatica.md#5-espiras-campo-en-el-centro) de la guía de resolución.

Calcule el campo magnético generado en su centro por una espira cuadrada de lado *L* circulada por una corriente eléctrica de intensidad *i*.

![Figura del ejercicio 18](img/ej-18.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Un lado.** Está a $L/2$ del centro, con $\theta_1 = -45^\circ$ y $\theta_2 = 45^\circ$:

$$B_{lado} = \frac{\mu_0 i}{4\pi(L/2)}\left(\sin45^\circ - \sin(-45^\circ)\right) = \frac{\mu_0 i}{2\pi L}\sqrt2$$

**Paso 2 — Cuatro lados.** Todos aportan lo mismo y en el mismo sentido:

$$B = 4\ B_{lado} = 2\sqrt2\ \frac{\mu_0 i}{\pi L}$$

**Paso 3 — Sentido.** En la figura la corriente circula en sentido **horario** (en el lado superior va hacia la derecha), así que el campo en el centro es **entrante**: $-\hat e_z$.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Una espira cuadrada de lado $L$ con corriente $i$.
- **Qué piden:** el campo en su centro.

**La idea, desde cero.** El campo de un cable es la suma de lo que aporta cada pedacito, según Biot-Savart: $d\vec B = \dfrac{\mu_0 i}{4\pi}\dfrac{d\vec l\times\hat r}{r^2}$, con $\hat r$ apuntando del pedacito al punto. Para un tramo recto, con el punto a distancia $R$ de su recta y $x$ medido desde el pie de la perpendicular, $\lvert d\vec l\times\hat r\rvert = \dfrac{R\ dx}{\sqrt{x^2 + R^2}}$, y la integral da

$$B = \frac{\mu_0 i}{4\pi}\int_{x_1}^{x_2}\frac{R\ dx}{(x^2 + R^2)^{3/2}} = \frac{\mu_0 i}{4\pi R}\left[\frac{x}{\sqrt{x^2 + R^2}}\right]_{x_1}^{x_2} = \frac{\mu_0 i}{4\pi R}(\sin\theta_2 - \sin\theta_1)$$

(primitiva con $x = R\tan u$). $\theta$ es el ángulo con que el punto ve cada extremo, medido desde la perpendicular y con signo. Un tramo que apunta directo hacia el punto no aporta nada, porque ahí $d\vec l\parallel\hat r$. Cada lado es un tramo recto visto desde su mediatriz, a distancia $L/2$, y ve sus extremos a $\pm45^\circ$. Los cuatro lados aportan lo mismo y en el mismo sentido (perpendicular al plano), así que se multiplica por 4.

**Resolución explicada.**

**Deducción del tramo recto** (atajo: $B = \frac{\mu_0 i}{4\pi R}(\mathrm{sen}\ \theta_2 - \mathrm{sen}\ \theta_1)$). Es la integral de Biot-Savart de la idea, con la sustitución $x = R\tan u$; $\mathrm{sen}\ \theta = x/\sqrt{x^2 + R^2}$ en cada extremo.

**Paso 1 — Un lado.** El centro está a $R = L/2$ de cada lado, enfrentado a su punto medio. Los extremos están en $x = \pm L/2$, y desde el centro se ven a $\pm45^\circ$:

$$\mathrm{sen}\ \theta_2 = \frac{L/2}{\sqrt{L^2/4 + L^2/4}} = \frac{1}{\sqrt2} \qquad \mathrm{sen}\ \theta_1 = -\frac{1}{\sqrt2}$$

$$B_{lado} = \frac{\mu_0 i}{4\pi(L/2)}\cdot\frac{2}{\sqrt2} = \frac{\sqrt2\ \mu_0 i}{2\pi L}$$

**Paso 2 — Sentido de cada lado.** Mano derecha (pulgar en la corriente de cada lado): con la corriente horaria, los cuatro lados dan campo entrante en el centro. Ninguno se cancela.

**Paso 3 — Total.**

$$B = 4\cdot\frac{\sqrt2\ \mu_0 i}{2\pi L} = \frac{2\sqrt2\ \mu_0 i}{\pi L}\quad\text{entrante}$$

Comparación: una espira circular de diámetro $L$ da $\mu_0 i/L = 1\cdot\mu_0 i/L$; la cuadrada da $0{,}9\ \mu_0 i/L$, apenas menos.

</details>

</details>

**Respuesta:** $\vec B = 2\sqrt2\ \dfrac{\mu_0 i}{\pi L}\ (-\hat e_z)$

</details>

---

### Ejercicio 19

⭐ **Sirve para el 2º Parcial** (parecido a ejercicios de parcial): practica el [tipo 6: Hilo doblado: Biot-Savart por tramos](../Segundo%20Parcial/guia-de-resolucion-5-magnetostatica.md#6-hilo-doblado-biot-savart-por-tramos) de la guía de resolución.

La figura muestra un sector de un conductor recto y de gran longitud, por el que circula una corriente continua y estacionaria de intensidad *i* = 8 A, y que está doblado en ángulo recto. Halle el vector inducción magnética en el punto ***P*** de coordenadas (0; 0; 0,5 m) generado por la corriente *i.*

![Figura del ejercicio 19](img/ej-19.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Dos tramos semiinfinitos.** Tramo 1: sobre el eje X, la corriente viene desde $+\infty$ hacia el origen ($d\vec\ell\parallel-\hat e_x$). Tramo 2: sobre el eje Y, sale del origen hacia $+\infty$ ($d\vec\ell\parallel+\hat e_y$). P está sobre el eje Z, a distancia $R = 0{,}5$ m de ambos, y el pie de cada perpendicular es el **extremo** (el origen).

**Paso 2 — Módulo de cada tramo.** Para un hilo semiinfinito visto desde su extremo ($\theta$ de 0 a 90°):

$$B_1 = B_2 = \frac{\mu_0 i}{4\pi R}$$

**Paso 3 — Direcciones.** $\hat r$ apunta desde el hilo hacia P, es decir aproximadamente $+\hat e_z$:

- Tramo 1: $(-\hat e_x)\times\hat e_z = \hat e_y$.
- Tramo 2: $\hat e_y\times\hat e_z = \hat e_x$.

$$\vec B = \frac{\mu_0 i}{4\pi R}(\hat e_x + \hat e_y)$$

**Paso 4 — Cálculo.**

$$\frac{\mu_0 i}{4\pi R} = \frac{10^{-7}\cdot8}{0{,}5}\ \text{T} = 1{,}6\times10^{-6}\ \text{T} \qquad \vec B = 1{,}6\times10^{-6}\ \text{T}\ (\hat e_x + \hat e_y)$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Un cable largo doblado en ángulo recto en el origen: llega por el eje X y sale por el eje Y, con 8 A.
- **Qué piden:** el campo (vector) en el punto P = (0; 0; 0,5 m), sobre el eje Z.

**La idea, desde cero.** El campo de un cable es la suma de lo que aporta cada pedacito, según Biot-Savart: $d\vec B = \dfrac{\mu_0 i}{4\pi}\dfrac{d\vec l\times\hat r}{r^2}$, con $\hat r$ apuntando del pedacito al punto. Para un tramo recto, con el punto a distancia $R$ de su recta y $x$ medido desde el pie de la perpendicular, $\lvert d\vec l\times\hat r\rvert = \dfrac{R\ dx}{\sqrt{x^2 + R^2}}$, y la integral da

$$B = \frac{\mu_0 i}{4\pi}\int_{x_1}^{x_2}\frac{R\ dx}{(x^2 + R^2)^{3/2}} = \frac{\mu_0 i}{4\pi R}\left[\frac{x}{\sqrt{x^2 + R^2}}\right]_{x_1}^{x_2} = \frac{\mu_0 i}{4\pi R}(\sin\theta_2 - \sin\theta_1)$$

(primitiva con $x = R\tan u$). $\theta$ es el ángulo con que el punto ve cada extremo, medido desde la perpendicular y con signo. Un tramo que apunta directo hacia el punto no aporta nada, porque ahí $d\vec l\parallel\hat r$. Cada tramo es semiinfinito y P está frente a su extremo (el origen), así que el corchete vale $1 - 0$ y cada uno aporta $\mu_0 i/(4\pi R)$. Pero los dos aportes apuntan en direcciones distintas, porque los tramos están sobre ejes distintos: hay que sumarlos como vectores.

**Resolución explicada.**

**Deducción del tramo semiinfinito visto desde su extremo** (atajo: $\mu_0 i/4\pi R$). En la integral de Biot-Savart del tramo recto, $B = \frac{\mu_0 i}{4\pi R}\left[\frac{x}{\sqrt{x^2 + R^2}}\right]_{x_1}^{x_2}$, con $x$ medido desde el pie de la perpendicular. Si el pie es el extremo del cable, $x$ va de 0 a $\infty$ y el corchete vale $1 - 0 = 1$.

**Paso 1 — Los tramos.** Tramo 1 sobre el eje X: la corriente llega desde $+\infty$ al origen ($d\vec l$ hacia $-\hat e_x$). Tramo 2 sobre el eje Y: sale del origen hacia $+\infty$ ($d\vec l$ hacia $+\hat e_y$). P = (0; 0; 0,5) está sobre el eje Z: la perpendicular desde P a cada eje cae en el origen, que es el extremo de cada tramo, y la distancia es $R = 0{,}5$ m.

**Paso 2 — Módulos.** Por la deducción, cada uno da $\dfrac{\mu_0 i}{4\pi R} = \dfrac{10^{-7}\cdot8}{0{,}5}\ \text{T} = 1{,}6\times10^{-6}\ \text{T}$.

**Paso 3 — Direcciones** ($d\vec l\times\hat r$, con $\hat r$ del pedacito a P). Para un pedacito cerca del origen, $\hat r$ es casi $+\hat e_z$; la dirección es la misma para todos los pedacitos del tramo.

- Tramo 1: $\hat e_x\times\hat e_z = -\hat e_y$, así que $(-\hat e_x)\times\hat e_z = \hat e_y$.
- Tramo 2: $\hat e_y\times\hat e_z = \hat e_x$.

**Paso 4 — Suma vectorial.** Los dos aportes son perpendiculares, así que no se suman los módulos sino los vectores:

$$\vec B = 1{,}6\times10^{-6}\ \text{T}\ (\hat e_x + \hat e_y) \qquad \lvert\vec B\rvert = 1{,}6\times10^{-6}\sqrt2 = 2{,}26\times10^{-6}\ \text{T}$$

</details>

</details>

**Respuesta:** $\vec B = \dfrac{\mu_0 i}{4\pi R}(\hat e_x + \hat e_y) = 1{,}6\times10^{-6}$ T $(\hat e_x + \hat e_y)$

</details>

---

### Ejercicio 20

⭐ **Sirve para el 2º Parcial** (parecido a ejercicios de parcial): practica el [tipo 4: Campo en 3D (anillo + hilo) y fuerza sobre una carga](../Segundo%20Parcial/guia-de-resolucion-5-magnetostatica.md#4-campo-en-3d-anillo--hilo-y-fuerza-sobre-una-carga) de la guía de resolución.

a) halle la expresión general del campo magnético generado por un anillo de radio *R,* circulado por una corriente de intensidad *i,* en cada punto de su eje de revolución (eje Z en la figura);

b) a partir de (a), calcule el campo generado por la media espira derecha a lo largo del eje Z;

c) escriba ahora la expresión que permite calcular el campo generado por un anillo de abertura arbitraria a lo largo del eje de revolución de la espira completa.

![Figura del ejercicio 20](img/ej-20.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Biot-Savart.** Elemento en $\vec r' = R(\cos\phi';\ \sin\phi';\ 0)$, con $d\vec\ell = R\ d\phi'(-\sin\phi';\ \cos\phi';\ 0)$. Vector del elemento al punto $(0;0;z)$: $(-R\cos\phi';\ -R\sin\phi';\ z)$, de módulo $\sqrt{R^2 + z^2}$.

**Paso 2 — Producto vectorial.**

$$d\vec\ell\times(\vec r - \vec r') = R\ d\phi'\ (z\cos\phi';\ z\sin\phi';\ R)$$

$$\vec B(z) = \frac{\mu_0 i}{4\pi}\int\frac{(Rz\cos\phi';\ Rz\sin\phi';\ R^2)}{(R^2 + z^2)^{3/2}}\ d\phi'$$

**Paso 3 — Ítem a (de 0 a 2π).** Las integrales de $\cos\phi'$ y $\sin\phi'$ se anulan:

$$\vec B(z) = \frac{\mu_0 i}{4\pi}\ \frac{2\pi R^2}{(R^2 + z^2)^{3/2}}\ \hat e_z = \frac{\mu_0 i}{2}\ \frac{R^2}{(R^2 + z^2)^{3/2}}\ \hat e_z$$

**Paso 4 — Ítem b (de 0 a π).** $\int_0^\pi\cos\phi' = 0$, $\int_0^\pi\sin\phi' = 2$, $\int_0^\pi d\phi' = \pi$:

$$\vec B(z) = \frac{\mu_0 i}{4\pi(R^2 + z^2)^{3/2}}\left(2Rz\ \hat e_y + \pi R^2\ \hat e_z\right)$$

Ahora aparece una componente perpendicular al eje, porque la media espira no es simétrica. La componente $z$ es la mitad de la del anillo completo, como era de esperar.

**Paso 5 — Ítem c.** Basta con cambiar los límites de integración por $\phi_1$ y $\phi_2$.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Un anillo de radio $R$ con corriente $i$, en el plano XY.
- **a)** El campo en cualquier punto del eje Z. **b)** El campo de la mitad derecha del anillo. **c)** La expresión para un arco de cualquier abertura.

**La idea, desde cero.** Biot-Savart: cada pedacito del anillo aporta $d\vec B = \dfrac{\mu_0 i}{4\pi}\dfrac{d\vec l\times\vec r}{r^3}$, con $\vec r$ del pedacito al punto. Se parametriza el anillo con el ángulo $\phi'$, se escriben $d\vec l$ y $\vec r$ en componentes, se hace el producto vectorial y se integra en $\phi'$. En el anillo completo, las componentes perpendiculares al eje se cancelan de a pares (pedacitos opuestos) y queda solo la componente a lo largo del eje. En la media espira ya no hay pares opuestos, y aparece una componente perpendicular.

**Resolución explicada.**

**Paso 1 — Parametrizar el anillo.** Un punto del anillo es $\vec r' = R(\cos\phi';\ \mathrm{sen}\ \phi';\ 0)$. Derivando respecto de $\phi'$, un pedacito es $d\vec l = R\ d\phi'(-\mathrm{sen}\ \phi';\ \cos\phi';\ 0)$. El vector que va del pedacito al punto $(0;\ 0;\ z)$ es $\vec r = (-R\cos\phi';\ -R\ \mathrm{sen}\ \phi';\ z)$, de módulo $\sqrt{R^2 + z^2}$ (el mismo para todos los pedacitos).

**Paso 2 — Producto vectorial, componente por componente.** Con $d\vec l = R\ d\phi'(a;\ b;\ 0)$, $a = -\mathrm{sen}\ \phi'$, $b = \cos\phi'$:

- $x$: $b\cdot z - 0 = z\cos\phi'$
- $y$: $0 - a\cdot z = z\ \mathrm{sen}\ \phi'$
- $z$: $a(-R\ \mathrm{sen}\ \phi') - b(-R\cos\phi') = R(\mathrm{sen}^2\phi' + \cos^2\phi') = R$

$$d\vec l\times\vec r = R\ d\phi'\ (z\cos\phi';\ z\ \mathrm{sen}\ \phi';\ R)$$

**Paso 3 — Biot-Savart.** $d\vec B = \dfrac{\mu_0 i}{4\pi}\dfrac{d\vec l\times\vec r}{r^3}$, con $r^3 = (R^2 + z^2)^{3/2}$ constante:

$$\vec B = \frac{\mu_0 i}{4\pi(R^2 + z^2)^{3/2}}\int(Rz\cos\phi';\ Rz\ \mathrm{sen}\ \phi';\ R^2)\ d\phi'$$

**Paso 4 — Ítem a), de 0 a $2\pi$.** $\int_0^{2\pi}\cos = \int_0^{2\pi}\mathrm{sen} = 0$: las componentes horizontales de pedacitos opuestos se cancelan. Queda $\int_0^{2\pi}R^2\ d\phi' = 2\pi R^2$:

$$\vec B = \frac{\mu_0 i\ R^2}{2(R^2 + z^2)^{3/2}}\ \hat e_z$$

En el centro ($z = 0$) da $\mu_0 i/2R$.

**Paso 5 — Ítem b), de 0 a $\pi$.** $\int_0^\pi\cos\phi'\ d\phi' = 0$, $\int_0^\pi\mathrm{sen}\ \phi'\ d\phi' = 2$, $\int_0^\pi d\phi' = \pi$:

$$\vec B = \frac{\mu_0 i}{4\pi(R^2 + z^2)^{3/2}}\left(2Rz\ \hat e_y + \pi R^2\ \hat e_z\right)$$

La componente $z$ es la mitad de la del anillo. La componente $y$ aparece porque ya no hay pedacito opuesto que la cancele.

**Paso 6 — Ítem c).** Para un arco de $\phi_1$ a $\phi_2$ se usa la misma integral con esos límites.

</details>

</details>

**Respuesta:**

- a) $\vec B(z) = \dfrac{\mu_0 i}{4\pi}\displaystyle\int_0^{2\pi}\dfrac{(Rz\cos\phi';\ Rz\sin\phi';\ R^2)}{(R^2 + z^2)^{3/2}}\ d\phi' = \dfrac{\mu_0 i}{2}\ \dfrac{R^2}{(R^2 + z^2)^{3/2}}\ \hat e_z$
- b) $\vec B(z) = \dfrac{\mu_0 i}{4\pi}\displaystyle\int_0^{\pi}\dfrac{(Rz\cos\phi';\ Rz\sin\phi';\ R^2)}{(R^2 + z^2)^{3/2}}\ d\phi' = \dfrac{\mu_0 i}{4\pi(R^2 + z^2)^{3/2}}\left(2Rz\ \hat e_y + \pi R^2\ \hat e_z\right)$
- c) $\vec B(z) = \dfrac{\mu_0 i}{4\pi}\displaystyle\int_{\phi_1}^{\phi_2}\dfrac{(Rz\cos\phi';\ Rz\sin\phi';\ R^2)}{(R^2 + z^2)^{3/2}}\ d\phi'$

(La guía escribe en b el factor $\dfrac{\mu_0 i}{4(R^2 + z^2)^{3/2}}$, sin $\pi$ en el denominador. Así, la componente $z$ quedaría $\pi/2$ veces la del anillo completo, cuando tiene que ser la mitad: falta el $\pi$.)

</details>

---

### Ejercicio 21

⭐ **Sirve para el 2º Parcial** (parecido a ejercicios de parcial): practica el [tipo 6: Hilo doblado: Biot-Savart por tramos](../Segundo%20Parcial/guia-de-resolucion-5-magnetostatica.md#6-hilo-doblado-biot-savart-por-tramos) de la guía de resolución.

Halle la expresión del vector ***B*** en el centro *C* de las siguientes configuraciones de semiespiras (recuerde que un segmento recto de alambre circulado por una corriente *i* genera campo nulo en su prolongación). La configuración (d) es una sucesión infinita de semiespiras concéntricas, de radios *R<sub>n</sub>*= *r<sub>a</sub>* /(2*n*) (*n* ≥1). La corriente que circula por cada espira decrece (por efecto de la resistencia) como *i <sub>n</sub>*= *i<sub>0</sub>* / *n*<sup>2</sup>. En cada caso discuta qué sucede si se invierte el sentido de la corriente

(tenga en cuenta que $\sum_1^\infty\frac{(-1)^n}{n} = -\ln2$ )

![Figura del ejercicio 21](img/ej-21.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Herramientas.**

- Los tramos rectos están alineados con C: no aportan campo.
- Cada semiespira de radio $R$ aporta $\dfrac{\mu_0 i}{4R}$ en C: saliente ($+\hat e_z$) si la corriente la recorre en sentido antihorario y entrante ($-\hat e_z$) si la recorre en sentido horario.

**Paso 2 — (a).** La semiespira exterior $R_2$ se recorre en sentido horario ($-\hat e_z$) y la interior $R_1$ en sentido antihorario ($+\hat e_z$):

$$\vec B = \frac{\mu_0 i}{4}\left(\frac{1}{R_1} - \frac{1}{R_2}\right)\hat e_z$$

**Paso 3 — (b).** La semiespira superior $R_2$ y la inferior $R_1$ se recorren ambas en sentido horario:

$$\vec B = \frac{\mu_0 i}{4}\left(\frac{1}{R_2} + \frac{1}{R_1}\right)(-\hat e_z)$$

**Paso 4 — (c).** $R_3$ (abajo) y $R_1$ (arriba) en sentido antihorario; $R_2$ en sentido horario:

$$\vec B = \frac{\mu_0 i}{4}\left(\frac{1}{R_3} + \frac{1}{R_1} - \frac{1}{R_2}\right)\hat e_z$$

**Paso 5 — (d).** Las semiespiras consecutivas se recorren alternadamente en un sentido y en el otro. Cada una aporta

$$\frac{\mu_0 i_n}{4R_n} = \frac{\mu_0\ (i_0/n^2)}{4\ r_a/(2n)} = \frac{\mu_0 i_0}{2r_a}\cdot\frac1n$$

con signos alternados $(-1)^n$:

$$\vec B = \frac{\mu_0 i_0}{2r_a}\sum_{n=1}^\infty\frac{(-1)^n}{n}\ \hat e_z = \frac{\mu_0 i_0}{2r_a}(-\ln2)\ \hat e_z = \frac{\mu_0 i}{2r_a}\ln2\ (-\hat e_z)$$

**Paso 6 — Invertir la corriente.** En todos los casos el campo cambia de sentido (el módulo no cambia).

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Varias configuraciones de semicircunferencias concéntricas unidas por tramos rectos que apuntan al centro C, más una sucesión infinita (d).
- **Qué piden:** el campo en C en cada caso.

**La idea, desde cero.** Dos herramientas. (1) Un tramo recto cuya prolongación pasa por C no aporta campo en C, porque cada pedacito apunta hacia C ($d\vec l\parallel\hat r$). (2) Una semicircunferencia de radio $R$ centrada en C aporta $\dfrac{\mu_0 i}{4R}$. Sale de Biot-Savart: cada pedacito está a distancia $R$ y es perpendicular al radio, así que $B = \dfrac{\mu_0 i}{4\pi}\displaystyle\int_0^\pi\frac{R\ d\varphi}{R^2} = \dfrac{\mu_0 i}{4R}$. El sentido sale de la mano derecha: recorrida antihoraria → saliente; horaria → entrante. Después se suma con signos.

**Resolución explicada.**

**Deducción del arco** (atajo: semiespira $\mu_0 i/4R$). En C, cada pedacito del arco está a distancia $R$ y $d\vec l$ es perpendicular al radio, así que $\lvert d\vec l\times\hat r\rvert = dl = R\ d\varphi$. Biot-Savart: $B = \dfrac{\mu_0 i}{4\pi}\displaystyle\int\frac{R\ d\varphi}{R^2} = \dfrac{\mu_0 i\ \theta}{4\pi R}$; para media vuelta, $\theta = \pi$ y $B = \mu_0 i/4R$.

**Deducción de los tramos rectos.** Si la prolongación de un tramo pasa por C, cada $d\vec l$ apunta hacia C: $d\vec l\parallel\hat r$ y $d\vec l\times\hat r = 0$. No aportan.

**Paso 1 — Regla de signos.** Mano derecha con los dedos siguiendo la corriente: si el arco se recorre antihorario, el pulgar sale de la hoja ($+\hat e_z$); si es horario, entra ($-\hat e_z$).

**Paso 2 — (a).** $R_1$ antihoraria ($+$) y $R_2$ horaria ($-$):

$$\vec B = \left(\frac{\mu_0 i}{4R_1} - \frac{\mu_0 i}{4R_2}\right)\hat e_z$$

Como $R_1 < R_2$, gana la interior: sale positivo.

**Paso 3 — (b).** Las dos horarias: se suman, $\vec B = \dfrac{\mu_0 i}{4}\left(\dfrac{1}{R_1} + \dfrac{1}{R_2}\right)(-\hat e_z)$.

**Paso 4 — (c).** $R_1$ y $R_3$ antihorarias, $R_2$ horaria: $\vec B = \dfrac{\mu_0 i}{4}\left(\dfrac{1}{R_1} - \dfrac{1}{R_2} + \dfrac{1}{R_3}\right)\hat e_z$.

**Paso 5 — (d).** La semiespira $n$ tiene radio $R_n = r_a/(2n)$ y corriente $i_n = i_0/n^2$. Su aporte:

$$\frac{\mu_0 i_n}{4R_n} = \frac{\mu_0\ i_0/n^2}{4\ r_a/(2n)} = \frac{2n\ \mu_0 i_0}{4n^2\ r_a} = \frac{\mu_0 i_0}{2r_a}\cdot\frac1n$$

Los sentidos se alternan, así que cada término lleva $(-1)^n$, y con la suma dada en el enunciado:

$$\vec B = \frac{\mu_0 i_0}{2r_a}\sum_{n=1}^\infty\frac{(-1)^n}{n}\ \hat e_z = -\frac{\mu_0 i_0}{2r_a}\ln2\ \hat e_z$$

**Paso 6 — Invertir la corriente.** Todos los arcos cambian de sentido de recorrido: cada término cambia de signo y el campo se invierte, con el mismo módulo.

</details>

</details>

**Respuesta:**

- a) $\vec B = \dfrac{\mu_0 i}{4}\left(\dfrac{1}{R_1} - \dfrac{1}{R_2}\right)(\hat e_z)$
- b) $\vec B = \dfrac{\mu_0 i}{4}\left(\dfrac{1}{R_2} + \dfrac{1}{R_1}\right)(-\hat e_z)$
- c) $\vec B = \dfrac{\mu_0 i}{4}\left(\dfrac{1}{R_3} + \dfrac{1}{R_1} - \dfrac{1}{R_2}\right)(\hat e_z)$
- d) $\vec B = \dfrac{\mu_0 i}{2r_a}\ln2\ (-\hat e_z)$
- Si se invierte la corriente, en todos los casos el campo cambia de sentido.

</details>

---

### Ejercicio 22

Suponga que al anillo del ejercicio 19 está construido con un alambre muy fino y aislado (por ejemplo con un barniz) y se le superpone otro anillo idéntico. Se hace circular la misma corriente por las dos espiras.

a) discuta cómo se modifican los resultados del ejercicio 20(a);

b) en función del resultado anterior ¿es válido postular que al superponerse N espiras, el campo en el eje de revolución común es N veces el de una espira, cualquiera sea N?

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Ítem a.** Por superposición, dos espiras idénticas en el mismo lugar con la misma corriente generan el doble de campo: $B$ se duplica.

**Paso 2 — Ítem b.** Con $N$ espiras ya no están todas "en el mismo lugar": forman un paquete de espesor $\sim Nd$ ($d$ = diámetro del alambre), y cada espira está a una distancia distinta del punto. El factor $N$ es una buena aproximación solo si el punto está lejos comparado con el espesor del paquete ($z \gg Nd$). Si no, hay que integrar como en un solenoide (ejercicio 23).

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Se superponen dos anillos iguales, del mismo alambre fino, con la misma corriente.
- **a)** Cómo cambia el campo en el eje. **b)** Si con $N$ anillos el campo es siempre $N$ veces el de uno.

**La idea, desde cero.** **Superposición:** el campo de varias corrientes es la suma de los campos de cada una. Dos anillos idénticos en el mismo lugar dan el doble. Pero $N$ anillos reales no pueden estar todos en el mismo lugar: forman un paquete con espesor, y cada uno queda a una distancia distinta del punto.

**Resolución explicada.**

**Paso 1 — Ítem a).** Biot-Savart es lineal en la corriente: el campo de dos corrientes es la suma de los campos. Dos anillos idénticos, en el mismo lugar y con la misma corriente, dan cada uno $\dfrac{\mu_0 iR^2}{2(R^2 + z^2)^{3/2}}$; juntos, el doble. Es lo mismo que un anillo con corriente $2i$.

**Paso 2 — Ítem b).** Con $N$ espiras de alambre de diámetro $d$, una al lado de la otra, el paquete ocupa un largo de unos $Nd$. La espira $k$ está en $z_k$ distinto, y su aporte es $\dfrac{\mu_0 iR^2}{2(R^2 + (z - z_k)^2)^{3/2}}$, distinto del de las otras.

- Si el punto está lejos del paquete ($z \gg Nd$), todas las $z - z_k$ son casi iguales y el total es casi $N$ veces una espira.
- Si no, hay que sumar (integrar) espira por espira, como se hace con el solenoide en el ejercicio 23.

</details>

</details>

**Respuesta:** a) el campo B se duplica; b) NO, es una buena aproximación si el punto $z$ donde se calcula el campo está muy alejado del paquete de espiras, o sea, si $z \gg Nd$ ($d$ es el diámetro del cable de cada espira).

</details>

---

### Ejercicio 23

En términos de la respuesta al ejercicio anterior, cuando se tiene un conjunto extendido de espiras de radio *r<sub>a</sub>*, lo más razonable parece ser dividir la longitud total del arreglo en elementos diferenciales de longitud que contengan *dn* espiras cada uno (*n* es la densidad de espiras, *n=N/L*, con *N* número total de espiras y *L* la longitud del arreglo). Demuestre que la integración de estos elementos resulta en la expresión del campo magnético en el interior de un *solenoide* como el de la figura en la forma

$$\vec B(z) = \frac{\mu_0 n i}{2}\left(\frac{z}{(r_a^2 + z^2)^{1/2}} + \frac{L - z}{(r_a^2 + (L - z)^2)^{1/2}}\right)\hat e_z$$

o, equivalentemente

$$\vec B(z) = \frac{\mu_0 n i}{2}(\cos\phi_I + \cos\phi_D)\ \hat e_z$$

(Observe que este resultado es válido para puntos dentro o fuera del solenoide, pero siempre sobre su eje de simetría axial).

![Figura del ejercicio 23](img/ej-23.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Un elemento.** Una rebanada de espesor $dz'$ en la posición $z'$ contiene $n\ dz'$ espiras: equivale a un anillo con corriente $di = n\ i\ dz'$. Su campo en $z$ (ejercicio 20a):

$$dB = \frac{\mu_0\ n\ i\ dz'}{2}\ \frac{r_a^2}{\left(r_a^2 + (z - z')^2\right)^{3/2}}$$

**Paso 2 — Integrar de 0 a L.** Con $u = z' - z$ y la primitiva $\displaystyle\int\frac{du}{(u^2 + r_a^2)^{3/2}} = \frac{u}{r_a^2\sqrt{u^2 + r_a^2}}$:

$$B(z) = \frac{\mu_0 n i\ r_a^2}{2}\left[\frac{u}{r_a^2\sqrt{u^2 + r_a^2}}\right]_{-z}^{L - z} = \frac{\mu_0 n i}{2}\left(\frac{L - z}{\sqrt{r_a^2 + (L - z)^2}} + \frac{z}{\sqrt{r_a^2 + z^2}}\right)$$

**Paso 3 — Forma con ángulos.** $\dfrac{z}{\sqrt{r_a^2 + z^2}}$ es el coseno del ángulo $\phi_I$ con que se ve el borde del extremo izquierdo desde el punto, y $\dfrac{L - z}{\sqrt{r_a^2 + (L - z)^2}}$ el de $\phi_D$:

$$\vec B(z) = \frac{\mu_0 n i}{2}(\cos\phi_I + \cos\phi_D)\ \hat e_z\ ✓$$

Afuera del solenoide uno de los cosenos resulta negativo y la expresión sigue valiendo.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Un solenoide (muchas espiras de radio $r_a$, $n$ por metro, a lo largo de un largo $L$).
- **Qué piden:** demostrar la fórmula del campo en el eje integrando el campo de los anillos.

**La idea, desde cero.** Un solenoide es una pila de anillos. Una rebanada de espesor $dz'$ contiene $n\ dz'$ espiras, o sea que equivale a un anillo con corriente $n\ i\ dz'$. Su campo en el eje es el del anillo (ejercicio 20), y sumando (integrando) todas las rebanadas sale el campo del solenoide.

**Resolución explicada.**

**Paso 1 — Rebanar.** Se corta el solenoide en rebanadas de espesor $dz'$. Con $n$ espiras por metro, una rebanada tiene $n\ dz'$ espiras, cada una con corriente $i$: es como un solo anillo con corriente $n\ i\ dz'$.

**Paso 2 — Campo de una rebanada.** Es el del anillo (ejercicio 20a), con $R = r_a$, la corriente $n\ i\ dz'$ y la distancia al punto $z - z'$:

$$dB = \frac{\mu_0\ n\ i\ dz'}{2}\cdot\frac{r_a^2}{\left(r_a^2 + (z' - z)^2\right)^{3/2}}$$

**Paso 3 — Primitiva.** Con $u = z' - z$, hace falta $\int\dfrac{du}{(u^2 + r_a^2)^{3/2}}$. Con $u = r_a\tan t$: $du = r_a\sec^2t\ dt$ y $(u^2 + r_a^2)^{3/2} = r_a^3\sec^3t$, así que el integrando queda $\dfrac{\cos t\ dt}{r_a^2}$, cuya primitiva es $\dfrac{\mathrm{sen}\ t}{r_a^2} = \dfrac{u}{r_a^2\sqrt{u^2 + r_a^2}}$.

**Paso 4 — Límites.** $z'$ va de 0 a $L$, así que $u$ va de $-z$ a $L - z$:

$$B = \frac{\mu_0 n i\ r_a^2}{2}\cdot\frac{1}{r_a^2}\left[\frac{u}{\sqrt{u^2 + r_a^2}}\right]_{-z}^{L - z} = \frac{\mu_0 n i}{2}\left(\frac{L - z}{\sqrt{r_a^2 + (L - z)^2}} + \frac{z}{\sqrt{r_a^2 + z^2}}\right)$$

**Paso 5 — Con ángulos.** Desde el punto, el borde izquierdo del solenoide está a una distancia horizontal $z$ y a una altura $r_a$: el coseno del ángulo con que se lo ve es $z/\sqrt{r_a^2 + z^2} = \cos\phi_I$. Lo mismo con el derecho: $\cos\phi_D$. Queda $B = \frac{\mu_0 ni}{2}(\cos\phi_I + \cos\phi_D)$. Si el punto está afuera, una de las distancias es negativa, su coseno también, y la fórmula sigue valiendo.

</details>

</details>

**Respuesta:** Queda demostrado integrando anillos de corriente $di = n\ i\ dz'$ a lo largo de la longitud del solenoide.

</details>

---

### Ejercicio 24

⭐ **Sirve para el 2º Parcial** (parecido a ejercicios de parcial): practica el [tipo 14: Solenoide: campo, inductancia, energía y longitud](../Segundo%20Parcial/guia-de-resolucion-6-induccion.md#14-solenoide-campo-inductancia-energ%C3%ADa-y-longitud) de la guía de resolución.

A partir del ejercicio anterior, calcule el campo magnético en cada punto del eje de simetría de un solenoide infinito y de un toroide. Discuta cuál es la condición para que un solenoide pueda ser considerado infinito y cuál es la condición para que la expresión valga para un toroide.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Solenoide infinito.** Si los extremos están muy lejos del punto comparados con el radio, $\phi_I, \phi_D \to 0$ y ambos cosenos valen 1:

$$\vec B_{sol} = \mu_0\ n\ i\ \hat e_z$$

Condición: $L \gg r_{espira}$ (y el punto lejos de los extremos).

**Paso 2 — Toroide.** Es un solenoide "doblado" sobre sí mismo: no tiene extremos. Si su radio es mucho mayor que el de las espiras, localmente se ve como un solenoide infinito, con el campo a lo largo del toro:

$$\vec B_{tor} = \mu_0\ n\ i\ \hat e_\phi$$

Condición: $R_{tor} \gg r_{espira}$ (y $n = N/(2\pi R_{tor})$).

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- A partir del ejercicio 23: el campo de un solenoide infinito y el de un toroide (un solenoide doblado en forma de rosca).
- **Qué piden:** esos campos, y cuándo se puede considerar infinito un solenoide.

**La idea, desde cero.** En la fórmula del ejercicio 23 aparecen los cosenos de los ángulos con que el punto ve los bordes del solenoide. Si el solenoide es muy largo comparado con su radio, esos ángulos son casi cero, los cosenos valen 1 y queda $B = \mu_0 ni$, uniforme. El mismo resultado sale de Ampère con un rectángulo con un lado adentro y otro afuera: solo aporta el lado de adentro, $B\ell' = \mu_0 n\ell' i$. Un toroide no tiene extremos; si su radio es mucho mayor que el de las espiras, cada pedazo se ve como un solenoide infinito.

**Resolución explicada.**

**Paso 1 — Solenoide infinito desde la fórmula del ejercicio 23.** $B = \frac{\mu_0 ni}{2}\left(\frac{z}{\sqrt{r_a^2 + z^2}} + \frac{L - z}{\sqrt{r_a^2 + (L - z)^2}}\right)$. Si el punto está lejos de los dos extremos comparado con el radio ($z \gg r_a$ y $L - z \gg r_a$), cada fracción tiende a 1:

$$B = \frac{\mu_0 ni}{2}(1 + 1) = \mu_0 n i$$

**Paso 2 — El mismo resultado por Ampère.** Se toma un rectángulo con un lado de largo $\ell'$ adentro del solenoide, paralelo al eje, y el lado opuesto afuera. Afuera de un solenoide largo el campo es casi cero, y en los lados perpendiculares al eje $\vec B\perp d\vec l$. Solo aporta el lado de adentro: $\oint\vec B\cdot d\vec l = B\ell'$. La corriente que atraviesa el rectángulo es la de las $n\ell'$ espiras que corta: $n\ell' i$. Entonces $B\ell' = \mu_0 n\ell' i$ y $B = \mu_0 ni$.

**Paso 3 — Toroide.** Es un solenoide cerrado sobre sí mismo, sin extremos. Ampère con una circunferencia de radio $R_{tor}$ por adentro del tubo: la atraviesan las $N$ espiras, así que $B\ 2\pi R_{tor} = \mu_0 Ni$ y $B = \dfrac{\mu_0 Ni}{2\pi R_{tor}} = \mu_0 ni$, con $n = N/(2\pi R_{tor})$. Vale como uniforme si el radio del tubo es chico frente a $R_{tor}$; si no, $B$ cambia de adentro hacia afuera del tubo.

</details>

</details>

**Respuesta:** $\vec B_{sol} = \mu_0 n i\ \hat e_z$ (válido si $L \gg r_{espira}$); $\vec B_{tor} = \mu_0 n i\ \hat e_\phi$ (válido si $R_{tor} \gg r_{espira}$)

</details>

---

### Ejercicio 25

Calcule el campo magnético en un punto sobre el eje, y a 8 cm de uno de los extremos, de un solenoide de 14 cm de longitud, 420 vueltas y espiras de 6 cm de radio cada una, circulado por una corriente de 200 mA. Compare los resultados que se obtienen con la expresión exacta (ejercicio 24) y la aproximada (ejercicio 25).

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Datos.** $n = \dfrac{420}{0{,}14\ \text{m}} = 3000$ m⁻¹, $i = 0{,}2$ A, $r_a = 0{,}06$ m. El punto está dentro del solenoide, a $z = 0{,}08$ m de un extremo y $L - z = 0{,}06$ m del otro.

**Paso 2 — Expresión exacta (la del ejercicio 23).**

$$B_{exacto} = \frac{\mu_0 n i}{2}\left(\frac{z}{\sqrt{r_a^2 + z^2}} + \frac{L - z}{\sqrt{r_a^2 + (L - z)^2}}\right)$$

**Paso 3 — Expresión aproximada (solenoide infinito).** $B_{aprox} = \mu_0\ n\ i$.

**Paso 4 — Cálculo.**

$$\mu_0 n i = 4\pi\times10^{-7}\cdot3000\cdot0{,}2\ \text{T} = 7{,}54\times10^{-4}\ \text{T}$$

$$\frac{0{,}08}{\sqrt{0{,}0036 + 0{,}0064}} = 0{,}8 \qquad \frac{0{,}06}{\sqrt{0{,}0036 + 0{,}0036}} = 0{,}707$$

$$B_{exacto} = \frac{7{,}54\times10^{-4}}{2}\ (0{,}8 + 0{,}707)\ \text{T} = 5{,}68\times10^{-4}\ \text{T}$$

La diferencia es grande (≈ 25 %): el solenoide **no es largo** comparado con el radio de sus espiras (14 cm contra 6 cm), así que la aproximación de solenoide infinito no es buena.

> La guía da $B_{EXACTO} = 5{,}49\times10^{-4}$ T. Con los datos del enunciado la fórmula da $5{,}68\times10^{-4}$ T; la diferencia parece de redondeo o de cálculo en la guía.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Un solenoide **corto**: 14 cm de largo, 420 vueltas, espiras de 6 cm de radio, 200 mA. El punto está en el eje, a 8 cm de un extremo.
- **Qué piden:** el campo con la fórmula exacta y con la aproximada del solenoide infinito, y compararlos.

**La idea, desde cero.** La fórmula exacta (ejercicio 23) tiene en cuenta que el solenoide termina: los extremos debilitan el campo. La aproximada, $\mu_0 ni$, supone que es infinito. La aproximación solo es buena si el largo es mucho mayor que el radio; acá 14 cm contra 6 cm no lo es.

**Resolución explicada.**

**Paso 1 — Densidad de espiras.** $n = N/L = 420/0{,}14 = 3000$ espiras por metro.

**Paso 2 — Aproximado.** La fórmula del solenoide infinito, $\mu_0 ni$ (Ampère, ejercicio 24):

$$B_{aprox} = 4\pi\times10^{-7}\cdot3000\cdot0{,}2\ \text{T} = 7{,}54\times10^{-4}\ \text{T}$$

**Paso 3 — Exacto.** La fórmula del ejercicio 23 (integral de anillos). El punto está a $z = 0{,}08$ m de un extremo y a $L - z = 0{,}06$ m del otro, con $r_a = 0{,}06$ m:

$$\frac{0{,}08}{\sqrt{0{,}06^2 + 0{,}08^2}} = \frac{0{,}08}{0{,}1} = 0{,}8 \qquad \frac{0{,}06}{\sqrt{0{,}06^2 + 0{,}06^2}} = \frac{1}{\sqrt2} = 0{,}707$$

$$B_{exacto} = \frac{7{,}54\times10^{-4}}{2}\cdot(0{,}8 + 0{,}707)\ \text{T} = 5{,}68\times10^{-4}\ \text{T}$$

**Paso 4 — Comparar.** El exacto es un 25 % menor. Los cosenos (0,8 y 0,7) están lejos de 1: desde el punto, los bordes se ven bastante inclinados, porque el radio (6 cm) es comparable con las distancias a los extremos. El solenoide no se puede tratar como infinito.

</details>

</details>

**Respuesta:** $B_{EXACTO} \approx 5{,}68\times10^{-4}$ T (guía: $5{,}49\times10^{-4}$ T); $B_{APROX} = 7{,}53\times10^{-4}$ T

</details>

---

### Ejercicio 26

Repita el cálculo del ejercicio anterior suponiendo ahora que el radio de las espiras es de 0,6 cm. Discuta por qué ahora los resultados son similares.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Exacto** con $r_a = 0{,}006$ m:

$$\frac{0{,}08}{\sqrt{0{,}006^2 + 0{,}08^2}} = 0{,}9972 \qquad \frac{0{,}06}{\sqrt{0{,}006^2 + 0{,}06^2}} = 0{,}9950$$

$$B_{exacto} = \frac{7{,}54\times10^{-4}}{2}\ (0{,}9972 + 0{,}9950)\ \text{T} = 7{,}5\times10^{-4}\ \text{T}$$

**Paso 2 — Aproximado:** $B_{aprox} = \mu_0 n i = 7{,}53\times10^{-4}$ T, como antes.

**Paso 3 — Por qué coinciden.** Ahora el radio (0,6 cm) es mucho menor que la longitud y que la distancia a los extremos: los dos cosenos son casi 1 y el solenoide se comporta como infinito.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- El mismo solenoide del ejercicio 25, pero con espiras de 0,6 cm de radio.
- **Qué piden:** comparar otra vez la fórmula exacta con la aproximada, y explicar por qué ahora coinciden.

**La idea, desde cero.** Ahora el radio es 23 veces menor que el largo. Desde el punto, los bordes se ven casi de frente (ángulos casi cero, cosenos casi 1), y la fórmula exacta se acerca a la del solenoide infinito.

**Resolución explicada.**

**Paso 1 — Exacto con $r_a = 0{,}006$ m.** Misma fórmula del ejercicio 23:

$$\frac{0{,}08}{\sqrt{0{,}006^2 + 0{,}08^2}} = 0{,}9972 \qquad \frac{0{,}06}{\sqrt{0{,}006^2 + 0{,}06^2}} = 0{,}9950$$

$$B_{exacto} = \frac{7{,}54\times10^{-4}}{2}\cdot(0{,}9972 + 0{,}9950)\ \text{T} = 7{,}5\times10^{-4}\ \text{T}$$

**Paso 2 — Aproximado.** No depende del radio: sigue siendo $\mu_0 ni = 7{,}54\times10^{-4}$ T.

**Paso 3 — Por qué ahora coinciden.** Las distancias a los extremos (8 y 6 cm) son 10 a 13 veces el radio. Desde el punto, los bordes se ven casi de frente, los cosenos son casi 1, y la fórmula exacta se vuelve $\frac{\mu_0 ni}{2}(1 + 1)$. Regla práctica: un solenoide es "infinito" cuando el radio es mucho menor que la distancia del punto a los extremos.

</details>

</details>

**Respuesta:** $B_{EXACTO} = 7{,}5\times10^{-4}$ T; $B_{APROX} = 7{,}53\times10^{-4}$ T. Son similares porque ahora $L \gg r_{espira}$.

</details>

---

### Ejercicio 27

⭐ **Sirve para el 2º Parcial** (concepto base): ejercicio más simple que ayuda a entender el [tipo 7: Movimiento de una carga en un campo magnético](../Segundo%20Parcial/guia-de-resolucion-5-magnetostatica.md#7-movimiento-de-una-carga-en-un-campo-magn%C3%A9tico) de la guía de resolución. Practica conceptos que se toman: la fuerza magnética no cambia la energía cinética, y entre hilos con corrientes opuestas los campos se suman.

Indique cuáles son las dos proposiciones correctas del siguiente conjunto de enunciados

- el CM generado por dos corrientes antiparalelas se anula en algún punto entre los alambres
- el campo magnético generado por una carga acelerada es proporcional a su aceleración.
- la energía cinética de un cuerpo de carga Q y masa m que se mueve a lo largo del eje de simetría axial de un anillo circulado por una corriente *i* es invariante.
- una carga eléctrica siempre se acelera en presencia de un campo magnético.
- el CM de un solenoide es homogéneo y constante en todo punto de su interior.
- el teorema de Ampere sólo es válido para configuraciones de corriente de muy alta simetría.
- Dos corrientes por alambres rectos infinitos paralelos se atraen si circulan en sentido opuesto.
- una corriente estacionaria genera un campo magnético estacionario y no necesariamente uniforme.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

- "Antiparalelas: el CM se anula entre los alambres": **falso**. Entre ellos los campos se suman.
- "El campo de una carga acelerada es proporcional a su aceleración": **falso** (fuera del alcance de la materia; el campo de una carga en movimiento lento depende de su velocidad).
- "La energía cinética de una carga en el eje de un anillo con corriente es invariante": **verdadero**. En el eje, $\vec B$ es paralelo a la velocidad, así que $\vec F = 0$; y en general la fuerza magnética no hace trabajo.
- "Una carga siempre se acelera en un campo magnético": **falso**. Si está en reposo o se mueve paralela a $\vec B$, no hay fuerza.
- "El CM de un solenoide es homogéneo en todo su interior": **falso**. Solo en el solenoide ideal infinito; cerca de los extremos disminuye.
- "Ampère solo es válido con alta simetría": **falso**. Vale siempre; la simetría hace falta para despejar $B$.
- "Hilos con corrientes opuestas se atraen": **falso**. Se repelen.
- "Una corriente estacionaria genera un campo estacionario y no necesariamente uniforme": **verdadero**.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Ocho afirmaciones sobre campos magnéticos; dos son correctas.

**La idea, desde cero.** Lo que hay que tener presente: la fuerza magnética $q\ \vec v\times\vec B$ es perpendicular a la velocidad, así que nunca cambia la energía cinética, y es nula si la carga está quieta o se mueve paralela al campo. Entre dos hilos con corrientes opuestas los campos se suman (nunca se anulan ahí), y las corrientes opuestas se repelen. Ampère vale siempre, pero solo sirve para despejar $B$ cuando hay mucha simetría. El campo de un solenoide real no es uniforme cerca de los extremos.

**Resolución explicada**, afirmación por afirmación.

1. *Antiparalelas, campo nulo entre los hilos.* Mano derecha: con corrientes opuestas, entre los hilos los dos campos apuntan igual y se suman. Se anulan afuera. **Falsa**.
2. *Campo proporcional a la aceleración.* El campo de una carga en movimiento lento depende de su velocidad (Biot-Savart para una carga: $\vec B \propto q\ \vec v\times\hat r/r^2$). **Falsa**.
3. *Energía cinética en el eje del anillo.* En el eje, el campo del anillo es paralelo al eje (ejercicio 20), igual que la velocidad: $\vec v\times\vec B = 0$. Y aunque no lo fuera, la fuerza magnética es perpendicular a $\vec v$ y su trabajo $\int\vec F\cdot\vec v\ dt$ es cero. **Verdadera**.
4. *Siempre se acelera.* Si la carga está quieta ($\vec v = 0$) o va paralela al campo, $q\ \vec v\times\vec B = 0$. **Falsa**.
5. *Solenoide homogéneo en todo su interior.* La fórmula exacta (ejercicio 23) cambia cerca de los extremos: en el borde es la mitad. **Falsa**.
6. *Ampère solo con simetría.* $\oint\vec B\cdot d\vec l = \mu_0 I$ vale para cualquier curva y corriente estacionaria; la simetría solo sirve para poder sacar $B$ de la integral. **Falsa**.
7. *Opuestas se atraen.* $i_2\ \vec\ell\times\vec B_1$ con corrientes opuestas apunta hacia afuera: se repelen. **Falsa**.
8. *Estacionaria, campo estacionario no uniforme.* Si la corriente no cambia, Biot-Savart da un campo que no cambia en el tiempo, pero que depende de la posición (por ejemplo $\mu_0 i/2\pi r$). **Verdadera**.

</details>

</details>

**Respuesta:**

- La energía cinética de un cuerpo de carga Q y masa m que se mueve a lo largo del eje de simetría axial de un anillo circulado por una corriente $i$ es invariante.
- Una corriente estacionaria genera un campo magnético estacionario y no necesariamente uniforme.

</details>

---

[← Parte 1](practica.md) (ejercicios 1 a 14, con la introducción y el índice de ejercicios).
