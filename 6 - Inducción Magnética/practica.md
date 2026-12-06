# Tema 6 — Inducción magnética: ejercicios resueltos

Ejercicios de la [Guía de ejercicios de Fenómenos de inducción magnética](Aula%20Virtual/Gu%C3%ADa%20de%20ejercicios%20-%20Inducci%C3%B3n%20magn%C3%A9tica.pdf). Los enunciados están copiados textualmente de la guía.

Cada ejercicio tiene un botón **Solución** con la respuesta. Adentro hay dos niveles de explicación, uno dentro del otro:

- **Solución paso a paso**: la resolución corta, con las fórmulas y las cuentas. Sirve para repasar o para controlar lo que hiciste.
- **Solución paso a paso desde 0** (dentro del anterior): para alguien que no sabe nada del tema. Arranca con **Qué piden, en palabras** (el enunciado traducido) y **La idea, desde cero** (la teoría necesaria, explicada sobre ese ejercicio), y después resuelve explicando cada paso y deduciendo cada fórmula desde su integral o su ley.

Los ejercicios 13 a 24 están en la [parte 2](practica-2.md): en una sola página GitHub no llega a mostrar todas las fórmulas.

Teoría: [resumen del tema](teoria.md). En el aula virtual también está la [resolución manuscrita de la guía](Aula%20Virtual/Resoluci%C3%B3n%20gu%C3%ADa%20-%20Inducci%C3%B3n%20magn%C3%A9tica.pdf). Constante: $\mu_0 = 4\pi\times10^{-7}$ T m/A.

> **Resultado que se usa muchas veces:** flujo del campo de un hilo infinito con corriente $i$ a través de una espira rectangular coplanar, de lado $c$ paralelo al hilo, que se extiende desde una distancia $a$ hasta $a + b$:
>
> $$\phi = \frac{\mu_0 i c}{2\pi}\ln\left(\frac{a + b}{a}\right)$$

**⭐ Para el 2º Parcial:** 15 de los 24 ejercicios están marcados con ⭐. Hay de dos clases: los **parecidos a ejercicios de parcial** y los de **concepto base**, más simples, que sirven para entender lo que después se usa en el parcial. Si estudiás para el 2º Parcial, alcanza con hacer los marcados; los demás se pueden saltear.

| Bloque | Ejercicios |
|---|---|
| Flujo | [1](#ejercicio-1) ⭐ · [2](#ejercicio-2) ⭐ · [3](#ejercicio-3) ⭐ |
| Faraday-Lenz | [4](#ejercicio-4) ⭐ · [5](#ejercicio-5) · [6](#ejercicio-6) ⭐ · [9](#ejercicio-9) ⭐ · [13](practica-2.md#ejercicio-13) ⭐ · [14](practica-2.md#ejercicio-14) ⭐ · [20](practica-2.md#ejercicio-20) ⭐ · [22](practica-2.md#ejercicio-22) |
| Fem de movimiento | [7](#ejercicio-7) ⭐ · [8](#ejercicio-8) ⭐ · [10](#ejercicio-10) ⭐ · [11](#ejercicio-11) · [12](#ejercicio-12) · [15](practica-2.md#ejercicio-15) |
| Inductancia | [16](practica-2.md#ejercicio-16) ⭐ · [17](practica-2.md#ejercicio-17) · [18](practica-2.md#ejercicio-18) · [19](practica-2.md#ejercicio-19) · [21](practica-2.md#ejercicio-21) ⭐ |
| Conceptuales | [23](practica-2.md#ejercicio-23) ⭐ · [24](practica-2.md#ejercicio-24) |

---

### Ejercicio 1

⭐ **Sirve para el 2º Parcial** (parecido a ejercicios de parcial): practica el [tipo 9: Espira junto a un hilo: flujo con integral](../Segundo%20Parcial/guia-de-resolucion-6-induccion.md#9-espira-junto-a-un-hilo-flujo-con-integral) de la guía de resolución.

Por el conductor recto de la figura circula una corriente de 10A. Para los valores ab=cd=5cm; bc=da=2cm; L=1cm

a) calcule el valor del flujo que atraviesa a la espira abcd;

b) discuta si al invertir la corriente se modifica el resultado anterior;

c) calcule el valor del flujo que atraviesa a la espira abcd, pero suponiendo ahora que el lado bc es el que está enfrentado al cable;

d) suponga que en la situación (a) la superficie de la espira se redujera a la mitad ¿el flujo cambia a la mitad o depende de la manera geométrica en que se reduce la superficie?

![Figura del ejercicio 1](img/ej-01.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Por qué hay que integrar.** El campo del hilo, $B = \dfrac{\mu_0 i}{2\pi x}$, no es uniforme: depende de la distancia $x$. Se divide la espira en tiras paralelas al hilo, de ancho $dx$ y largo $c$ (el lado paralelo al hilo); en cada tira $B$ es constante.

$$\phi = \int_a^{a+b}\frac{\mu_0 i}{2\pi x}\ c\ dx = \frac{\mu_0 i c}{2\pi}\ln\left(\frac{a + b}{a}\right)$$

**Paso 2 — Ítem a.** El lado enfrentado al hilo es ab (5 cm, paralelo), a $a = L = 1$ cm, y la espira se extiende $b = 2$ cm:

$$\phi = \frac{4\pi\times10^{-7}\cdot10\cdot0{,}05}{2\pi}\ln\left(\frac{3}{1}\right)\ \text{Wb} = 10^{-7}\cdot1{,}0986\ \text{Wb} = 1{,}1\times10^{-7}\ \text{Wb}$$

**Paso 3 — Ítem b.** Si se invierte la corriente, $\vec B$ cambia de sentido y el flujo cambia de signo. Pero el signo depende de la orientación elegida para $d\vec S$, que también se puede invertir: el **módulo** no cambia.

**Paso 4 — Ítem c.** Ahora el lado paralelo al hilo es bc ($c = 2$ cm) y la espira se extiende $b = 5$ cm, desde $a = 1$ cm hasta 6 cm:

$$\phi = \frac{4\pi\times10^{-7}\cdot10\cdot0{,}02}{2\pi}\ln6\ \text{Wb} = 4\times10^{-8}\cdot1{,}792\ \text{Wb} = 7{,}17\times10^{-8}\ \text{Wb}$$

**Paso 5 — Ítem d.** Como $B$ no es uniforme, el flujo depende de **qué parte** del área se quita. Si se reduce el lado paralelo al hilo a la mitad, el flujo se reduce a la mitad; si se acorta la dimensión perpendicular, no (las partes cercanas al hilo pesan más).

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Un hilo recto con 10 A y, en el mismo plano, una espira rectangular de 5 cm × 2 cm, con su lado más cercano a 1 cm del hilo.
- **a)** El flujo a través de la espira. **b)** Si cambia al invertir la corriente. **c)** El flujo si la espira se gira y queda enfrentado el lado corto. **d)** Si al achicar la espira a la mitad el flujo también se reduce a la mitad.

**La idea, desde cero.** El **flujo magnético** mide cuánto campo atraviesa una superficie: si el campo es uniforme y perpendicular, es $B\cdot\text{área}$. El campo de un hilo infinito a distancia $x$ es $B = \dfrac{\mu_0 i}{2\pi x}$ (de Ampère, con una circunferencia de radio $x$: $B\cdot2\pi x = \mu_0 i$). No es uniforme: es más fuerte cerca del hilo. Por eso el flujo a través de una espira rectangular coplanar no es "$B$ por el área": se corta la espira en tiras paralelas al hilo, de ancho $dx$ y largo $c$, en cada una de las cuales $B$ es constante, y se suma: $\phi = \displaystyle\int_{x_1}^{x_2}\frac{\mu_0 i}{2\pi x}c\ dx = \frac{\mu_0 ic}{2\pi}\ln\frac{x_2}{x_1}$.

**Resolución explicada.**

**Deducción del campo del hilo** (atajo: $B = \mu_0 i/2\pi x$). Por simetría, el campo del hilo es tangente a circunferencias centradas en él y tiene el mismo módulo en toda una circunferencia. Ampère sobre una de radio $x$: $\oint\vec B\cdot d\vec\ell = B\cdot2\pi x = \mu_0 i$, de donde $B = \dfrac{\mu_0 i}{2\pi x}$.

**Paso 1 — Por qué no alcanza con "B por área".** El campo depende de la distancia: cerca del hilo es más fuerte. Se corta la espira en tiras delgadas paralelas al hilo, de largo $c$ (el lado paralelo) y ancho $dx$. En cada tira todos los puntos están a la misma distancia $x$, así que $B$ es constante ahí y su flujo es $d\phi = B(x)\ c\ dx$.

**Paso 2 — Sumar las tiras (integrar).** Desde el lado cercano, en $x = a$, hasta el lejano, en $x = a + b$:

$$\phi = \int_a^{a+b}\frac{\mu_0 i}{2\pi x}\ c\ dx = \frac{\mu_0 ic}{2\pi}\Big[\ln x\Big]_a^{a+b} = \frac{\mu_0 ic}{2\pi}\ln\frac{a+b}{a}$$

**Paso 3 — Ítem a.** El lado ab (5 cm) es el paralelo al hilo: $c = 0{,}05$ m. La espira va desde $a = 1$ cm hasta $a + b = 3$ cm. Con $\mu_0/2\pi = 2\times10^{-7}$:

$$\phi = 2\times10^{-7}\cdot10\cdot0{,}05\cdot\ln3\ \text{Wb} = 1{,}1\times10^{-7}\ \text{Wb}$$

**Paso 4 — Ítem b.** Invertir la corriente invierte $\vec B$ en todos los puntos. El flujo $\int\vec B\cdot d\vec S$ cambia de signo, pero el signo depende de hacia dónde se eligió $d\vec S$, que es arbitrario: el valor (módulo) es el mismo.

**Paso 5 — Ítem c.** Si el lado enfrentado es bc (2 cm), ese es ahora el paralelo: $c = 0{,}02$ m, y la espira se extiende 5 cm, desde 1 cm hasta 6 cm:

$$\phi = 2\times10^{-7}\cdot10\cdot0{,}02\cdot\ln6\ \text{Wb} = 7{,}17\times10^{-8}\ \text{Wb}$$

Aunque el área es la misma, el flujo es menor: ahora gran parte de la espira está lejos del hilo, donde el campo es débil.

**Paso 6 — Ítem d.** Si se reduce $c$ a la mitad, el resultado (que es proporcional a $c$) se reduce a la mitad. Si en cambio se acorta el ancho perpendicular, cambia el logaritmo y no se reduce a la mitad: quitar la tira cercana al hilo resta mucho más flujo que quitar la lejana.

</details>

</details>

**Respuesta:** a) $\phi = 1{,}1\times10^{-7}$ Wb; b) el valor no se modifica porque también puede invertirse $d\vec S$; c) $\phi = 7{,}17\times10^{-8}$ Wb; d) depende de la manera geométrica en que se reduce el área.

</details>

---

### Ejercicio 2

⭐ **Sirve para el 2º Parcial** (parecido a ejercicios de parcial): practica el [tipo 9: Espira junto a un hilo: flujo con integral](../Segundo%20Parcial/guia-de-resolucion-6-induccion.md#9-espira-junto-a-un-hilo-flujo-con-integral) de la guía de resolución.

Una bobina de 50 espiras se halla próxima a dos conductores por los que circulan corrientes de intensidades *i<sub>1</sub>*=50A e *i<sub>2</sub>*=200A, respectivamente. La bobina y los conductores son coplanares. Calcule:

a) el flujo magnético que atraviesa la espira;

b) el valor que tendría que tener *i<sub>2</sub>* para que el flujo fuera nulo.

![Figura del ejercicio 2](img/ej-02.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Sentidos de los campos.**

- $i_1$ (horizontal, hacia la derecha), con la bobina debajo: $\hat e_x\times(-\hat e_y) = -\hat e_z$, **entrante**.
- $i_2$ (vertical, hacia arriba), con la bobina a la izquierda: $\hat e_y\times(-\hat e_x) = +\hat e_z$, **saliente**.

Los flujos se **restan**.

**Paso 2 — Flujo de cada hilo** (resultado del recuadro):

- $i_1$: lado paralelo de 80 cm, desde 10 cm hasta 50 cm: $\phi_1 = \dfrac{\mu_0 i_1\cdot0{,}8}{2\pi}\ln5$.
- $i_2$: lado paralelo de 40 cm, desde 20 cm hasta 100 cm: $\phi_2 = \dfrac{\mu_0 i_2\cdot0{,}4}{2\pi}\ln5$.

$$\phi_{bob} = N\ |\phi_2 - \phi_1| = N\frac{\mu_0\ln5}{2\pi}\ |0{,}4\ i_2 - 0{,}8\ i_1|$$

**Paso 3 — Cálculo.**

$$\phi_{bob} = 50\cdot2\times10^{-7}\cdot1{,}609\cdot|80 - 40|\ \text{Wb} = 6{,}44\times10^{-4}\ \text{Wb}$$

**Paso 4 — Flujo nulo (ítem b).** $0{,}4\ i_2 = 0{,}8\ i_1$, entonces $i_2 = 2i_1 = 100$ A.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Una bobina de 50 vueltas, en el mismo plano que dos hilos con 50 A y 200 A.
- **a)** El flujo total a través de la bobina. **b)** Qué corriente tendría que tener el segundo hilo para que el flujo sea cero.

**La idea, desde cero.** **Superposición:** el campo total es la suma de los campos de cada hilo, y el flujo total es la suma de los flujos. Cada flujo se calcula con la integral en tiras. El campo de un hilo infinito a distancia $x$ es $B = \dfrac{\mu_0 i}{2\pi x}$ (de Ampère, con una circunferencia de radio $x$: $B\cdot2\pi x = \mu_0 i$). No es uniforme: es más fuerte cerca del hilo. Por eso el flujo a través de una espira rectangular coplanar no es "$B$ por el área": se corta la espira en tiras paralelas al hilo, de ancho $dx$ y largo $c$, en cada una de las cuales $B$ es constante, y se suma: $\phi = \displaystyle\int_{x_1}^{x_2}\frac{\mu_0 i}{2\pi x}c\ dx = \frac{\mu_0 ic}{2\pi}\ln\frac{x_2}{x_1}$. Hay que fijarse en el sentido de cada campo dentro de la bobina (mano derecha): si apuntan para lados opuestos, los flujos se restan.

**Resolución explicada.**

**Deducción del flujo de un hilo a través de un rectángulo** (atajo: $\frac{\mu_0 ic}{2\pi}\ln\frac{x_2}{x_1}$). Ampère con una circunferencia de radio $x$ alrededor del hilo da $B\cdot2\pi x = \mu_0 i$, o sea $B = \frac{\mu_0 i}{2\pi x}$. En una tira paralela al hilo, de largo $c$ y ancho $dx$, el campo es constante: $d\phi = \frac{\mu_0 i}{2\pi x}c\ dx$. Sumando desde $x_1$ hasta $x_2$:

$$\phi = \frac{\mu_0 ic}{2\pi}\int_{x_1}^{x_2}\frac{dx}{x} = \frac{\mu_0 ic}{2\pi}\ln\frac{x_2}{x_1}$$

**Paso 1 — Sentido de cada campo dentro de la bobina.** Regla de la mano derecha: el pulgar en el sentido de la corriente, los dedos giran como el campo.

- $i_1$ va hacia la derecha y la bobina está debajo: ahí el campo entra en la hoja.
- $i_2$ va hacia arriba y la bobina está a su izquierda: ahí el campo sale de la hoja.

Como apuntan para lados opuestos, los flujos se restan.

**Paso 2 — Flujo de $i_1$.** El lado de la bobina paralelo a $i_1$ mide 80 cm, y la bobina se extiende desde 10 cm hasta 50 cm de ese hilo:

$$\phi_1 = \frac{\mu_0 i_1\cdot0{,}8}{2\pi}\ln\frac{50}{10} = 2\times10^{-7}\cdot50\cdot0{,}8\cdot\ln5\ \text{Wb}$$

**Paso 3 — Flujo de $i_2$.** El lado paralelo a $i_2$ mide 40 cm, y la bobina va desde 20 cm hasta 100 cm:

$$\phi_2 = \frac{\mu_0 i_2\cdot0{,}4}{2\pi}\ln\frac{100}{20} = 2\times10^{-7}\cdot200\cdot0{,}4\cdot\ln5\ \text{Wb}$$

**Paso 4 — Flujo total por la bobina.** Cada una de las $N = 50$ vueltas es atravesada por la diferencia:

$$\phi_{bob} = N\lvert\phi_2 - \phi_1\rvert = 50\cdot2\times10^{-7}\cdot\ln5\cdot\lvert80 - 40\rvert\ \text{Wb} = 6{,}44\times10^{-4}\ \text{Wb}$$

**Paso 5 — Ítem b.** Para que se anule, los dos flujos tienen que ser iguales: $0{,}4\ i_2 = 0{,}8\ i_1$ (los factores comunes $\mu_0\ln5/2\pi$ se simplifican). Entonces $i_2 = 2\cdot50 = 100$ A.

</details>

</details>

**Respuesta:** a) $\phi = 6{,}44\times10^{-4}$ Wb; b) $i_2 = 100$ A

</details>

---

### Ejercicio 3

⭐ **Sirve para el 2º Parcial** (concepto base): ejercicio más simple que ayuda a entender el [tipo 9: Espira junto a un hilo: flujo con integral](../Segundo%20Parcial/guia-de-resolucion-6-induccion.md#9-espira-junto-a-un-hilo-flujo-con-integral) de la guía de resolución. Practica cuándo el flujo es cero: el campo del hilo queda paralelo a la espira.

Un cable rectilíneo (que puede considerarse infinito) transporta una corriente de intensidad *i*(t) como muestra la figura. Este alambre es perpendicular al plano de la espira cuadrada de lado *L* a la que atraviesa por su centro ¿Cuánto vale la fem inducida en la espira? Justifique su respuesta.

![Figura del ejercicio 3](img/ej-03.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

Las líneas de campo del hilo son circunferencias centradas en él, contenidas en planos perpendiculares al hilo: en este caso, **en el plano de la espira**. Entonces $\vec B\perp\hat n$ en todos los puntos de la espira y el flujo es nulo **en todo momento**, aunque $i(t)$ varíe. Sin variación de flujo no hay fem.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Un hilo con corriente variable atraviesa perpendicularmente una espira cuadrada por su centro.
- **Qué piden:** la fem inducida en la espira.

**La idea, desde cero.** **Ley de Faraday:** si cambia el flujo magnético que atraviesa un circuito, aparece en él una tensión (fem inducida) igual a la rapidez con que cambia ese flujo, $\mathcal E = -\dfrac{d\phi}{dt}$ (por $N$ si hay $N$ vueltas). Si el circuito está cerrado, circula corriente, $i = \mathcal E/R$, sin necesidad de pila. El **flujo** es cuánto campo atraviesa la superficie del circuito: $\phi = \iint\vec B\cdot d\vec A$, que con un campo uniforme y perpendicular es simplemente $B\cdot\text{área}$. **Lenz** da el sentido: la corriente inducida circula de modo de oponerse al cambio. Si el flujo crece, genera campo en contra; si decrece, genera campo a favor. La clave es el **flujo**: el campo del hilo da vueltas alrededor de él, en planos perpendiculares al hilo, o sea en el mismo plano que la espira. Si el campo es paralelo a la superficie, no la atraviesa.

**Resolución explicada.**

**Paso 1 — Cómo es el campo del hilo.** Por simetría, las líneas del campo de un hilo recto son circunferencias centradas en el hilo, en planos perpendiculares a él (Ampère: $B\cdot2\pi x = \mu_0 i$).

**Paso 2 — Dónde está la espira.** El hilo es perpendicular al plano de la espira, así que esos planos perpendiculares al hilo incluyen el plano de la espira: las líneas de campo quedan **acostadas** sobre la espira, sin atravesarla.

**Paso 3 — Flujo.** La normal $\hat n$ de la espira es paralela al hilo, y $\vec B$ es perpendicular al hilo: $\vec B\cdot\hat n = 0$ en todos los puntos. Entonces

$$\phi = \iint\vec B\cdot\hat n\ dA = 0$$

para cualquier valor de la corriente.

**Paso 4 — Fem.** Faraday: $\mathcal E = -\dfrac{d\phi}{dt}$. El flujo vale cero en todo momento, aunque $i(t)$ cambie, así que su derivada es cero y no hay fem.

</details>

</details>

**Respuesta:** Las líneas del campo magnético generado por la corriente del alambre son tangentes al plano de la espira; en consecuencia generan un flujo de inducción magnética igual a cero y constante en el tiempo, por lo tanto la fem inducida en la espira vale cero.

</details>

---

### Ejercicio 4

⭐ **Sirve para el 2º Parcial** (parecido a ejercicios de parcial): practica el [tipo 8: Bobina en un campo que varía con el tiempo](../Segundo%20Parcial/guia-de-resolucion-6-induccion.md#8-bobina-en-un-campo-que-var%C3%ADa-con-el-tiempo) de la guía de resolución.

Un solenoide de 500 vueltas, radio *r<sub>S</sub>*=0,5cm, longitud *L*=20cm, está circulado por una corriente *i*=10A. En el interior del solenoide hay una pequeña bobina de 10 vueltas, radio *r<sub>B</sub>*=0,3cm y resistencia total *R*=0,2Ω. Si el campo de inducción se invierte en 0,2 seg, calcule la cantidad de carga que por unidad de tiempo circula por la bobina interior.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Campo del solenoide.** Como $L \gg r_S$, se lo aproxima por un solenoide infinito:

$$B = \mu_0\frac{N_S}{L}i$$

**Paso 2 — Flujo en la bobina interior.** Su área es $\pi r_B^2$ (está toda dentro del campo):

$$\phi = N_B\ B\ \pi r_B^2$$

**Paso 3 — Variación.** El campo se **invierte**, así que el flujo pasa de $+\phi$ a $-\phi$: $|\Delta\phi| = 2\phi$.

**Paso 4 — Carga por unidad de tiempo.** La fem media es $|\Delta\phi|/\Delta t$, y la corriente (carga por unidad de tiempo) es $I = \mathcal E/R$:

$$I = \frac{2N_B\ \mu_0\frac{N_S}{L}i\ \pi r_B^2}{R\ \Delta t}$$

**Paso 5 — Cálculo.**

$$B = 4\pi\times10^{-7}\cdot\frac{500}{0{,}2}\cdot10\ \text{T} = 0{,}0314\ \text{T} \qquad \phi = 10\cdot0{,}0314\cdot\pi\cdot(0{,}003)^2\ \text{Wb} = 8{,}88\times10^{-6}\ \text{Wb}$$

$$I = \frac{2\cdot8{,}88\times10^{-6}}{0{,}2\cdot0{,}2}\ \text{A} = 4{,}4\times10^{-4}\ \text{A} = 444\ \mu\text{C/s}$$

> La guía da 22,2 μC/s, que no se reproduce con los datos del enunciado (es 20 veces menor). Planteando $I = |\Delta\phi|/(R\ \Delta t)$ con la inversión del campo, sale 444 μC/s.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Un solenoide largo (500 vueltas, 20 cm, 10 A) con una bobina chica adentro (10 vueltas, radio 0,3 cm, 0,2 Ω). El campo del solenoide se invierte en 0,2 s.
- **Qué piden:** la corriente media en la bobina chica (carga por unidad de tiempo).

**La idea, desde cero.** **Ley de Faraday:** si cambia el flujo magnético que atraviesa un circuito, aparece en él una tensión (fem inducida) igual a la rapidez con que cambia ese flujo, $\mathcal E = -\dfrac{d\phi}{dt}$ (por $N$ si hay $N$ vueltas). Si el circuito está cerrado, circula corriente, $i = \mathcal E/R$, sin necesidad de pila. El **flujo** es cuánto campo atraviesa la superficie del circuito: $\phi = \iint\vec B\cdot d\vec A$, que con un campo uniforme y perpendicular es simplemente $B\cdot\text{área}$. **Lenz** da el sentido: la corriente inducida circula de modo de oponerse al cambio. Si el flujo crece, genera campo en contra; si decrece, genera campo a favor. Adentro de un solenoide largo el campo es uniforme, $B = \mu_0\dfrac NLi$ (Ampère con un rectángulo con un lado adentro y otro afuera). La bobina chica está toda dentro de ese campo, así que su flujo es $N_B\cdot B\cdot\pi r_B^2$. "Invertirse" significa pasar de $+B$ a $-B$: el flujo cambia el doble de su valor.

**Resolución explicada.**

**Deducción del campo del solenoide** (atajo: $B = \mu_0\frac NLi$). Se toma un rectángulo con un lado de largo $\ell$ adentro del solenoide, paralelo al eje, y el lado opuesto afuera. Afuera el campo es nulo y en los lados perpendiculares $\vec B\perp d\vec\ell$, así que solo cuenta el lado de adentro: $B\ell$. El rectángulo encierra las vueltas que hay en el largo $\ell$, que son $\frac NL\ell$, cada una con corriente $i$. Ampère: $B\ell = \mu_0\frac NL\ell\ i$, o sea $B = \mu_0\frac NLi$.

**Paso 1 — Campo.** El solenoide mide 20 cm y tiene radio 0,5 cm: es mucho más largo que ancho y vale la aproximación de solenoide infinito:

$$B = 4\pi\times10^{-7}\cdot\frac{500}{0{,}2}\cdot10\ \text{T} = 0{,}0314\ \text{T}$$

**Paso 2 — Flujo en la bobina chica (primero el flujo).** Está toda adentro, donde el campo es uniforme y paralelo al eje, o sea perpendicular a sus vueltas. Cada vuelta tiene flujo $B\cdot\pi r_B^2$, y hay $N_B = 10$:

$$\phi = N_B\ B\ \pi r_B^2 = 10\cdot0{,}0314\cdot\pi\cdot(0{,}003)^2\ \text{Wb} = 8{,}88\times10^{-6}\ \text{Wb}$$

**Paso 3 — Cuánto cambia.** "Se invierte" quiere decir que el campo pasa de $+B$ a $-B$: el flujo pasa de $+\phi$ a $-\phi$, y el cambio total es $\lvert\Delta\phi\rvert = 2\phi$.

**Paso 4 — Fem media.** Faraday con el cambio total en el tiempo total:

$$\mathcal E_{media} = \frac{\lvert\Delta\phi\rvert}{\Delta t} = \frac{2\cdot8{,}88\times10^{-6}}{0{,}2}\ \text{V} = 8{,}88\times10^{-5}\ \text{V}$$

**Paso 5 — Carga por unidad de tiempo.** Eso es la corriente, $I = \mathcal E/R$ (ley de Ohm en la bobina):

$$I = \frac{8{,}88\times10^{-5}}{0{,}2}\ \text{A} = 4{,}4\times10^{-4}\ \text{A} = 444\ \mu\text{C/s}$$

</details>

</details>

**Respuesta:** Como $L \gg r_S$, vale aproximar por solenoide infinito. En esa hipótesis circulan ≈ 444 μC/s (la guía: 22,2 μC/s; ver nota).

</details>

---

### Ejercicio 5

Una bobina de 20 espiras circulares de 1cm de radio está colocada en un campo uniforme y estacionario de intensidad *B* = 0,8 T, de tal forma que el flujo de inducción magnética *Φ<sub>B</sub>* es máximo. La resistencia total del circuito es de 5 Ω. Halle la carga total que circula por dicho circuito si la bobina es rápidamente girada hasta anular el flujo *Φ<sub>B</sub>*.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Relación entre fem, corriente y carga.**

$$|\mathcal E| = N\frac{d\phi}{dt} = iR = \frac{dq}{dt}R$$

**Paso 2 — Integrar.** Se simplifica $dt$: $dq = \dfrac{N}{R}d\phi$, entonces

$$Q = N\frac{\Delta\phi}{R}$$

La carga total **no depende de lo rápido** que se gire la bobina: solo de la variación total de flujo.

**Paso 3 — Variación de flujo.** De máximo ($B\pi r^2$ por espira) a cero:

$$Q = \frac{N\ B\ \pi r^2}{R}$$

**Paso 4 — Cálculo.**

$$Q = \frac{20\cdot0{,}8\cdot\pi\cdot10^{-4}}{5}\ \text{C} = 1\times10^{-3}\ \text{C}$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Una bobina de 20 vueltas (radio 1 cm, circuito de 5 Ω) en un campo de 0,8 T, ubicada de modo que el flujo es máximo. Se la gira rápido hasta que el flujo es cero.
- **Qué piden:** la carga total que circula.

**La idea, desde cero.** **Ley de Faraday:** si cambia el flujo magnético que atraviesa un circuito, aparece en él una tensión (fem inducida) igual a la rapidez con que cambia ese flujo, $\mathcal E = -\dfrac{d\phi}{dt}$ (por $N$ si hay $N$ vueltas). Si el circuito está cerrado, circula corriente, $i = \mathcal E/R$, sin necesidad de pila. El **flujo** es cuánto campo atraviesa la superficie del circuito: $\phi = \iint\vec B\cdot d\vec A$, que con un campo uniforme y perpendicular es simplemente $B\cdot\text{área}$. **Lenz** da el sentido: la corriente inducida circula de modo de oponerse al cambio. Si el flujo crece, genera campo en contra; si decrece, genera campo a favor. La corriente es carga por unidad de tiempo, $i = dq/dt$. Si se combina $i = \mathcal E/R$ con $\mathcal E = N\ d\phi/dt$, el $dt$ se cancela, $dq = \frac NR\ d\phi$, y la carga total depende solo de cuánto cambió el flujo, no de lo rápido que se giró.

**Resolución explicada.**

**Deducción de la carga** (atajo: $Q = N\Delta\phi/R$). Faraday da la fem en cada instante, $\lvert\mathcal E\rvert = N\dfrac{d\phi}{dt}$. Ohm da la corriente, $i = \mathcal E/R$, y la corriente es la carga que pasa por segundo, $i = dq/dt$. Igualando:

$$\frac{dq}{dt} = \frac NR\frac{d\phi}{dt} \quad\Rightarrow\quad dq = \frac NR\ d\phi \quad\Rightarrow\quad Q = \frac NR\lvert\Delta\phi\rvert$$

El tiempo desapareció: si se gira más rápido hay más corriente, pero durante menos tiempo, y la carga total es la misma.

**Paso 1 — Flujo inicial.** El flujo es máximo cuando el campo es perpendicular a las espiras: por espira vale $B\pi r^2 = 0{,}8\cdot\pi\cdot(0{,}01)^2 = 2{,}51\times10^{-4}$ Wb.

**Paso 2 — Flujo final.** Se gira hasta que el campo queda paralelo a las espiras: flujo cero. El cambio por espira es $\Delta\phi = 2{,}51\times10^{-4}$ Wb.

**Paso 3 — Carga.**

$$Q = \frac{N\Delta\phi}{R} = \frac{20\cdot2{,}51\times10^{-4}}{5}\ \text{C} = 1\times10^{-3}\ \text{C}$$

</details>

</details>

**Respuesta:** $Q = N\dfrac{\Delta\phi}{R} = \dfrac{NB\pi r^2}{R} = 1\times10^{-3}$ C

</details>

---

### Ejercicio 6

⭐ **Sirve para el 2º Parcial** (parecido a ejercicios de parcial): practica el [tipo 9: Espira junto a un hilo: flujo con integral](../Segundo%20Parcial/guia-de-resolucion-6-induccion.md#9-espira-junto-a-un-hilo-flujo-con-integral) de la guía de resolución.

La figura, muestra un alambre "infinito" y una bobina rectangular. Indique la dirección de la corriente inducida en cada uno de los siguientes casos

a) la bobina se acerca al cable y la corriente *i* (t) aumenta;

b) la corriente *i* (t) disminuye y la bobina está en reposo respecto del cable;

c) la bobina gira alrededor del cable con velocidad angular constante ω, manteniendo su condición coplanar con el cable y su distancia a él, y la corriente es constante;

d) la bobina se achica, fija en su posición, y la corriente es constante;

e) la bobina se agranda, fija en su posición, y la corriente es constante.

![Figura del ejercicio 6](img/ej-06.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Campo externo.** La corriente sube; a la derecha del cable el campo es **entrante** ($\hat e_y\times\hat e_x = -\hat e_z$).

**Paso 2 — Regla de Lenz.** Si el flujo entrante **crece**, la corriente inducida genera campo **saliente**: sentido **antihorario**. Si **decrece**, genera campo entrante: sentido **horario**.

- a) Acercarse aumenta $B$ y además aumenta $i$: el flujo crece, **antihorario**.
- b) $i$ disminuye: el flujo decrece, **horario**.
- c) Girar alrededor del cable manteniendo la distancia no cambia nada: flujo constante, **no hay corriente**.
- d) Achicarse reduce el área: el flujo decrece, **horario**.
- e) Agrandarse aumenta el área: el flujo crece, **antihorario**.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Un hilo con corriente hacia arriba y una bobina rectangular a su derecha.
- **Qué piden:** el sentido de la corriente inducida en cinco casos: se acerca y la corriente aumenta; quieta y la corriente baja; gira alrededor del hilo a distancia fija; se achica; se agranda.

**La idea, desde cero.** **Ley de Faraday:** si cambia el flujo magnético que atraviesa un circuito, aparece en él una tensión (fem inducida) igual a la rapidez con que cambia ese flujo, $\mathcal E = -\dfrac{d\phi}{dt}$ (por $N$ si hay $N$ vueltas). Si el circuito está cerrado, circula corriente, $i = \mathcal E/R$, sin necesidad de pila. El **flujo** es cuánto campo atraviesa la superficie del circuito: $\phi = \iint\vec B\cdot d\vec A$, que con un campo uniforme y perpendicular es simplemente $B\cdot\text{área}$. **Lenz** da el sentido: la corriente inducida circula de modo de oponerse al cambio. Si el flujo crece, genera campo en contra; si decrece, genera campo a favor. A la derecha del hilo, el campo es **entrante** (mano derecha) y más fuerte cerca del hilo. En cada caso hay que preguntarse si el flujo entrante crece, decrece o queda igual: si crece, la corriente inducida va en sentido antihorario (genera campo saliente); si decrece, en sentido horario; si no cambia, no hay corriente.

**Resolución explicada.**

**Paso 1 — Sentido del campo del hilo a su derecha.** Mano derecha: el pulgar hacia arriba (sentido de la corriente); los dedos, a la derecha del hilo, apuntan hacia adentro de la hoja. Con versores: $\hat e_y\times\hat e_x = -\hat e_z$, entrante. Además el campo vale $\mu_0 i/2\pi x$: más fuerte cuanto más cerca y cuanto más corriente.

**Paso 2 — Regla para el sentido (Lenz).** El flujo entrante es $\phi = \int B\ dA$ sobre la bobina.

- Si crece, la corriente inducida genera campo saliente adentro de la bobina. Por la mano derecha, una corriente que genera campo saliente en su interior circula en sentido **antihorario**.
- Si decrece, genera campo entrante: sentido **horario**.
- Si no cambia, no hay corriente.

**Paso 3 — Caso por caso.**

- **a)** Acercarse lleva la bobina a donde $B$ es mayor, y además $i$ aumenta, así que $B$ crece en todos lados. Flujo entrante creciente: **antihorario**.
- **b)** Bobina quieta y $i$ bajando: $B$ baja en todos lados. Flujo decreciente: **horario**.
- **c)** Girando alrededor del hilo a distancia fija, cada punto de la bobina sigue a la misma distancia del hilo y ve el mismo $B$. Flujo constante: **no hay corriente**.
- **d)** Achicarse con el campo fijo reduce el área atravesada. Flujo decreciente: **horario**.
- **e)** Agrandarse aumenta el área. Flujo creciente: **antihorario**.

</details>

</details>

**Respuesta:**

- a) Sentido antihorario porque el flujo debido al campo externo crece.
- b) Sentido horario porque el flujo debido al campo externo decrece.
- c) No circula corriente inducida porque el flujo es constante.
- d) Sentido horario porque el flujo debido al campo externo decrece.
- e) Sentido antihorario porque el flujo debido al campo externo crece.

</details>

---

### Ejercicio 7

⭐ **Sirve para el 2º Parcial** (concepto base): ejercicio más simple que ayuda a entender el [tipo 10: Barra sobre rieles](../Segundo%20Parcial/guia-de-resolucion-6-induccion.md#10-barra-sobre-rieles) de la guía de resolución. Practica la barra sobre rieles en su versión más simple: el área dentro del campo crece, aparece la fem y la fuerza frena.

La espira rectangular de la figura se introduce a velocidad constante $\vec v = 0{,}25\ cm/seg\ (\hat e_x)$ en una región semiinfinita (idealizada) del espacio en la que existe un campo magnético uniforme $\vec B = 3T\ (-\hat e_z)$. Si la resistencia eléctrica de la espira es de 0,5Ω, calcule:

a) el flujo que atraviesa la espira en función del tiempo;

b) la fem inducida en la espira en función del tiempo;

c) la corriente que se induce en la espira (valor y sentido de circulación);

d) la fuerza que debe realizarse para mantener a la espira en movimiento uniforme.

![Figura del ejercicio 7](img/ej-07.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Datos.** $d = 2$ cm (lado vertical), $a = 4$ cm (lado horizontal), $v = 0{,}25$ cm/s, $B = 3$ T, $R = 0{,}5$ Ω. Se toma $t = 0$ cuando el borde derecho llega al límite de la región.

**Paso 1 — Flujo (ítem a).** Mientras la espira entra, la parte dentro del campo es un rectángulo de $d\times vt$. Termina de entrar en $t_1 = a/v = 16$ s.

$$\phi(t) = B\ d\ v\ t\quad(t \le 16\ \text{s}) \qquad \phi = B\ d\ a\quad(t > 16\ \text{s})$$

**Paso 2 — Fem (ítem b).**

$$|\mathcal E| = \frac{d\phi}{dt} = B\ d\ v\quad(t\le16\ \text{s}) \qquad \mathcal E = 0\quad(t > 16\ \text{s})$$

**Paso 3 — Corriente (ítem c).** $i = \mathcal E/R$. El flujo **entrante crece**, así que la corriente inducida genera campo saliente: sentido **antihorario**.

**Paso 4 — Fuerza (ítem d).** Solo el lado vertical que está dentro del campo siente fuerza neta: $F = i\ d\ B$, frenando, en $-\hat e_x$. El agente externo tiene que hacer una fuerza igual y opuesta.

**Paso 5 — Cálculo.**

$$\mathcal E = 3\cdot0{,}02\cdot0{,}0025\ \text{V} = 1{,}5\times10^{-4}\ \text{V} \qquad i = \frac{1{,}5\times10^{-4}}{0{,}5}\ \text{A} = 0{,}3\ \text{mA}$$

$$F = 3\times10^{-4}\cdot0{,}02\cdot3\ \text{N} = 1{,}8\times10^{-5}\ \text{N}$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Una espira rectangular (2 cm × 4 cm, 0,5 Ω) entra a velocidad constante de 0,25 cm/s en una región con campo entrante de 3 T.
- **a)** El flujo en función del tiempo. **b)** La fem. **c)** La corriente y su sentido. **d)** La fuerza que hay que hacer para que siga a velocidad constante.

**La idea, desde cero.** **Ley de Faraday:** si cambia el flujo magnético que atraviesa un circuito, aparece en él una tensión (fem inducida) igual a la rapidez con que cambia ese flujo, $\mathcal E = -\dfrac{d\phi}{dt}$ (por $N$ si hay $N$ vueltas). Si el circuito está cerrado, circula corriente, $i = \mathcal E/R$, sin necesidad de pila. El **flujo** es cuánto campo atraviesa la superficie del circuito: $\phi = \iint\vec B\cdot d\vec A$, que con un campo uniforme y perpendicular es simplemente $B\cdot\text{área}$. **Lenz** da el sentido: la corriente inducida circula de modo de oponerse al cambio. Si el flujo crece, genera campo en contra; si decrece, genera campo a favor. Mientras la espira entra, la parte dentro del campo crece como un rectángulo de alto $d$ y ancho $vt$, así que el flujo crece linealmente. Cuando termina de entrar, el flujo deja de cambiar y la fem se anula. La corriente inducida circula por el lado que está dentro del campo y siente una fuerza $i\ \vec\ell\times\vec B$ que frena la espira (Lenz); para mantener la velocidad hay que empujar con una fuerza igual.

**Resolución explicada.**

**Datos.** El lado vertical mide $d = 2$ cm y el horizontal $a = 4$ cm; $v = 0{,}25$ cm/s $= 0{,}0025$ m/s; $B = 3$ T entrante; $R = 0{,}5$ Ω. Se mide el tiempo desde que el borde derecho cruza el límite del campo.

**Paso 1 — Flujo (ítem a), primero.** En el instante $t$ el borde derecho avanzó $vt$ dentro del campo. La parte de la espira con campo es un rectángulo de alto $d$ y ancho $vt$, y ahí el campo es uniforme y perpendicular:

$$\phi(t) = B\cdot d\cdot vt$$

Esto vale hasta que la espira entra entera, cuando $vt = a$, o sea $t_1 = 0{,}04/0{,}0025 = 16$ s. Después el flujo queda fijo en $Bda$.

**Paso 2 — Fem (ítem b).** Faraday: la fem es la derivada del flujo.

$$\lvert\mathcal E\rvert = \frac{d\phi}{dt} = Bdv = 3\cdot0{,}02\cdot0{,}0025\ \text{V} = 1{,}5\times10^{-4}\ \text{V}\quad(t\le16\ \text{s})$$

Para $t > 16$ s el flujo es constante y $\mathcal E = 0$.

**Paso 3 — Corriente (ítem c).** Ohm: $i = \mathcal E/R = 1{,}5\times10^{-4}/0{,}5 = 3\times10^{-4}$ A $= 0{,}3$ mA. Sentido: el flujo entrante crece, así que la corriente inducida genera campo saliente dentro de la espira, lo que corresponde a circular en sentido **antihorario**.

**Paso 4 — Fuerza (ítem d).** Sobre cada lado con corriente dentro del campo actúa $\vec F = i\ \vec\ell\times\vec B$.

- Los lados horizontales están parcialmente adentro, con corrientes opuestas: sus fuerzas se cancelan.
- El lado vertical derecho (adentro) lleva corriente hacia arriba (antihorario): $i\ d\ \hat e_y\times B(-\hat e_z) = -idB\ \hat e_x$. Frena la espira.

$$F = idB = 3\times10^{-4}\cdot0{,}02\cdot3\ \text{N} = 1{,}8\times10^{-5}\ \text{N}$$

Para que siga a velocidad constante, la fuerza neta tiene que ser cero: hay que empujar con $1{,}8\times10^{-5}$ N hacia $+\hat e_x$.

</details>

</details>

**Respuesta:**

- a) $\phi(t) = (Bdv)\ t$ para $t \le 16$ s; $\phi(t) = Bda$ para $t > 16$ s
- b) $\mathcal E = Bdv$ para $t \le 16$ s; $\mathcal E = 0$ para $t > 16$ s
- c) $i = 0{,}3$ mA en sentido antihorario para $t \le 16$ s; $i = 0$ para $t > 16$ s
- d) $\vec F = idB\ (-\hat e_x) = 1{,}8\times10^{-5}$ N $(-\hat e_x)$ para $t \le 16$ s (es la fuerza magnética; el agente externo aplica la opuesta)

</details>

---

### Ejercicio 8

⭐ **Sirve para el 2º Parcial** (parecido a ejercicios de parcial): practica el [tipo 12: Barra que gira](../Segundo%20Parcial/guia-de-resolucion-6-induccion.md#12-barra-que-gira) de la guía de resolución.

La barra metálica de longitud *L* de la figura gira con velocidad angular constante ω solidaria al pivote *P*, sumergida en un campo magnético uniforme $\vec B = B_0\ (-\hat e_z)$.

a) halle la expresión de la fem inducida en la barra;

b) indique el sentido de circulación que tendría la corriente inducida en la barra.

![Figura del ejercicio 8](img/ej-08.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Velocidad de cada punto.** Un punto a distancia $r$ del pivote tiene $\vec v = \omega r\ \hat e_\phi$ (gira en sentido antihorario).

**Paso 2 — $\vec v\times\vec B$.** Con $\hat e_\phi\times(-\hat e_z) = -\hat e_R$:

$$\vec v\times\vec B = \omega rB_0\ (-\hat e_R)$$

Apunta **hacia el pivote**.

**Paso 3 — Fem de movimiento.**

$$|\mathcal E| = \int_0^L\omega rB_0\ dr = \frac{B_0L^2\omega}{2}$$

(También sale con el flujo: el área barrida es $\tfrac12\omega L^2t$.)

**Paso 4 — Sentido.** El "campo" $\vec v\times\vec B$ empuja las cargas positivas hacia P: la corriente inducida circularía en sentido radial **entrante**, hacia el pivote.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Una barra de largo $L$ gira con velocidad angular $\omega$ alrededor de un pivote P, en un campo uniforme entrante.
- **a)** La fem entre sus extremos. **b)** El sentido de la corriente inducida.

**La idea, desde cero.** **Fem de movimiento:** cuando un conductor se mueve dentro de un campo magnético, sus cargas libres se mueven con él y sienten la fuerza $q\ \vec v\times\vec B$, que las empuja a lo largo del conductor. Eso equivale a una pila: la fem es $\mathcal E = \int(\vec v\times\vec B)\cdot d\vec l$ a lo largo del conductor. Para una barra recta de largo $L$, perpendicular al campo y a la velocidad, da $BLv$. Es lo mismo que Faraday: la barra va cambiando el área del circuito, y $\dfrac{d(BLx)}{dt} = BLv$. Acá cada punto de la barra va a distinta velocidad: el que está a distancia $r$ del pivote se mueve con $v = \omega r$. Por eso hay que integrar a lo largo de la barra.

**Resolución explicada.**

**Deducción de la fem de movimiento** (atajo: $\mathcal E = \int(\vec v\times\vec B)\cdot d\vec\ell$). Una carga $q$ de la barra se mueve con ella y siente la fuerza magnética $q\ \vec v\times\vec B$. Por unidad de carga, eso es un "campo" $\vec v\times\vec B$ que empuja a lo largo de la barra; su circulación de un extremo al otro es el trabajo por unidad de carga, o sea la fem.

**Paso 1 — Velocidad de cada punto.** La barra gira alrededor de P: un punto a distancia $r$ de P recorre una circunferencia de radio $r$ con rapidez $v = \omega r$, en dirección tangencial $\hat e_\phi$.

**Paso 2 — Fuerza por unidad de carga.** Con $\vec B = -B_0\hat e_z$ y $\hat e_\phi\times\hat e_z = \hat e_R$:

$$\vec v\times\vec B = \omega r\ \hat e_\phi\times(-B_0\hat e_z) = -\omega rB_0\ \hat e_R$$

Es radial y apunta hacia el pivote.

**Paso 3 — Integrar a lo largo de la barra.** $d\vec\ell = dr\ \hat e_R$, desde $r = 0$ hasta $r = L$:

$$\lvert\mathcal E\rvert = \int_0^L\omega rB_0\ dr = \omega B_0\frac{L^2}{2}$$

**Paso 4 — Comprobación con el flujo.** En un tiempo $t$ la barra barre un sector circular de ángulo $\omega t$, cuya área es $\tfrac12L^2\omega t$. El flujo a través de ese sector es $\phi = B_0\tfrac12L^2\omega t$, y su derivada es $\tfrac12B_0L^2\omega$: lo mismo.

**Paso 5 — Sentido (ítem b).** La fuerza sobre las cargas positivas apunta hacia P, así que la corriente circularía por la barra hacia el pivote (radial entrante).

</details>

</details>

**Respuesta:** a) $\mathcal E = B_0L^2\omega/2$; b) en sentido radial entrante, hacia el pivote P.

</details>

---

### Ejercicio 9

⭐ **Sirve para el 2º Parcial** (parecido a ejercicios de parcial): practica el [tipo 8: Bobina en un campo que varía con el tiempo](../Segundo%20Parcial/guia-de-resolucion-6-induccion.md#8-bobina-en-un-campo-que-var%C3%ADa-con-el-tiempo) de la guía de resolución.

La bobina de la figura, de radio *r* =10cm, tiene 5 vueltas y se halla inmersa en un campo magnético espacialmente uniforme $\vec B_{EXT} = \alpha t^2\ \hat e_X$ (***n<sub>S</sub>*** representa la normal a la superficie de la espira). Para *α = 0,04 Tseg<sup>−2</sup>*, calcule la fem inducida en la bobina como función del tiempo.

![Figura del ejercicio 9](img/ej-09.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Flujo.** El campo es uniforme y forma 37° con la normal:

$$\phi = N\ B\ \pi r^2\cos37^\circ = N\ \alpha t^2\ \pi r^2\cos37^\circ$$

**Paso 2 — Fem.**

$$|\mathcal E| = \frac{d\phi}{dt} = 2N\alpha t\ \pi r^2\cos37^\circ$$

**Paso 3 — Cálculo.**

$$|\mathcal E| = 2\cdot5\cdot0{,}04\cdot\pi\cdot0{,}01\cdot0{,}8\ t\ \text{V} = 10^{-2}\ t\ \text{V}$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Una bobina de 5 vueltas y radio 10 cm, en un campo uniforme $B = \alpha t^2$ (hacia $x$) que forma 37° con la normal a la bobina.
- **Qué piden:** la fem en función del tiempo.

**La idea, desde cero.** **Ley de Faraday:** si cambia el flujo magnético que atraviesa un circuito, aparece en él una tensión (fem inducida) igual a la rapidez con que cambia ese flujo, $\mathcal E = -\dfrac{d\phi}{dt}$ (por $N$ si hay $N$ vueltas). Si el circuito está cerrado, circula corriente, $i = \mathcal E/R$, sin necesidad de pila. El **flujo** es cuánto campo atraviesa la superficie del circuito: $\phi = \iint\vec B\cdot d\vec A$, que con un campo uniforme y perpendicular es simplemente $B\cdot\text{área}$. **Lenz** da el sentido: la corriente inducida circula de modo de oponerse al cambio. Si el flujo crece, genera campo en contra; si decrece, genera campo a favor. Si el campo no es perpendicular a la superficie, solo cuenta la componente que la atraviesa: $\phi = BA\cos\theta$, con $\theta$ el ángulo entre el campo y la normal. La bobina está quieta, así que solo cambia $B$, y la fem es $N A\cos\theta\ \dfrac{dB}{dt}$.

**Resolución explicada.**

**Paso 1 — Flujo, primero.** El campo es uniforme, así que el flujo por una vuelta es $\vec B\cdot\hat n\ A = BA\cos\theta$, con $\theta = 37^\circ$ el ángulo entre $\vec B$ y la normal. Solo la componente de $\vec B$ a lo largo de la normal atraviesa la espira. Para las $N$ vueltas:

$$\phi(t) = N\ \alpha t^2\ \pi r^2\cos37^\circ$$

**Paso 2 — Fem.** La bobina no se mueve: el área y el ángulo son fijos y solo cambia $B$. Faraday:

$$\lvert\mathcal E\rvert = \frac{d\phi}{dt} = N\pi r^2\cos37^\circ\ \frac{d(\alpha t^2)}{dt} = 2N\alpha t\ \pi r^2\cos37^\circ$$

**Paso 3 — Números.** $N = 5$, $\alpha = 0{,}04$ T/s², $\pi r^2 = \pi\cdot0{,}01 = 0{,}0314$ m², $\cos37^\circ = 0{,}8$:

$$\lvert\mathcal E\rvert = 2\cdot5\cdot0{,}04\cdot0{,}0314\cdot0{,}8\ t\ \text{V} = 10^{-2}\ t\ \text{V}$$

La fem crece con el tiempo porque el campo crece cada vez más rápido.

</details>

</details>

**Respuesta:** $|\mathcal E| = N\displaystyle\iint\frac{\partial\vec B_{EXT}}{\partial t}\cdot d\vec S = 2N\alpha t\ \pi r^2\cos37^\circ = 10^{-2}\ t$ V

</details>

---

### Ejercicio 10

⭐ **Sirve para el 2º Parcial** (parecido a ejercicios de parcial): practica el [tipo 10: Barra sobre rieles](../Segundo%20Parcial/guia-de-resolucion-6-induccion.md#10-barra-sobre-rieles) de la guía de resolución.

La barra metálica de la figura desliza idealmente en contacto con un cuadro metálico en presencia de un campo magnético externo uniforme $\vec B = 0{,}5T\ (-\hat e_z)$. La resistencia eléctrica del conjunto es de 0,2 Ω, *L*=0,5m y velocidad de la barra es uniforme y vale $\vec v = 4\ m/seg\ (\hat e_x)$.

a) calcule el valor de la fem inducida;

b) indique y justifique el sentido de circulación de la corriente inducida;

c) calcule el valor de la fuerza externa que se requiere para mantener la velocidad constante;

d) calcule la potencia que se disipa por efecto Joule y compárela con la desarrollada por la fuerza externa.

![Figura del ejercicio 10](img/ej-10.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Fem (ítem a).** Barra perpendicular a $\vec B$ y a $\vec v$:

$$\mathcal E = B\ L\ v$$

**Paso 2 — Sentido (ítem b).** El área del circuito (y el flujo **entrante**) crece, así que la corriente genera campo saliente: sentido **antihorario**.

**Paso 3 — Corriente y fuerza (ítem c).**

$$i = \frac{\mathcal E}{R} \qquad F = iLB = \frac{B^2L^2v}{R}$$

La fuerza magnética frena la barra ($-\hat e_x$); la externa tiene que ser igual y en $+\hat e_x$.

**Paso 4 — Potencias (ítem d).** $P_{Joule} = i^2R$ y $P_{ext} = F\ v$. Son iguales: $\dfrac{B^2L^2v^2}{R}$.

**Paso 5 — Cálculo.**

$$\mathcal E = 0{,}5\cdot0{,}5\cdot4\ \text{V} = 1\ \text{V} \qquad i = \frac{1}{0{,}2}\ \text{A} = 5\ \text{A} \qquad F = 5\cdot0{,}5\cdot0{,}5\ \text{N} = 1{,}25\ \text{N}$$

$$P = 5^2\cdot0{,}2\ \text{W} = 5\ \text{W} = 1{,}25\ \text{N}\cdot4\ \text{m/s}$$

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Una barra de 0,5 m desliza a 4 m/s sobre un marco metálico, en un campo entrante de 0,5 T. Resistencia total 0,2 Ω.
- **a)** La fem. **b)** El sentido de la corriente. **c)** La fuerza externa para mantener la velocidad. **d)** La potencia disipada en calor, comparada con la de la fuerza externa.

**La idea, desde cero.** **Fem de movimiento:** cuando un conductor se mueve dentro de un campo magnético, sus cargas libres se mueven con él y sienten la fuerza $q\ \vec v\times\vec B$, que las empuja a lo largo del conductor. Eso equivale a una pila: la fem es $\mathcal E = \int(\vec v\times\vec B)\cdot d\vec l$ a lo largo del conductor. Para una barra recta de largo $L$, perpendicular al campo y a la velocidad, da $BLv$. Es lo mismo que Faraday: la barra va cambiando el área del circuito, y $\dfrac{d(BLx)}{dt} = BLv$. La barra con corriente dentro del campo siente $i\ \vec\ell\times\vec B$, que la frena (Lenz). Para que vaya a velocidad constante, alguien tiene que empujar con una fuerza igual y opuesta. La energía se conserva: el trabajo por segundo del que empuja ($Fv$) termina convertido en calor en la resistencia ($i^2R$).

**Resolución explicada.**

**Paso 1 — Flujo, primero.** Sea $x$ la distancia de la barra al lado fijo del marco. El circuito es un rectángulo de $L\times x$, con campo uniforme y perpendicular:

$$\phi = BLx$$

**Paso 2 — Fem (ítem a).** Faraday, con $dx/dt = v$:

$$\lvert\mathcal E\rvert = \frac{d\phi}{dt} = BL\frac{dx}{dt} = BLv = 0{,}5\cdot0{,}5\cdot4\ \text{V} = 1\ \text{V}$$

(Lo mismo sale con $\int(\vec v\times\vec B)\cdot d\vec\ell$ sobre la barra.)

**Paso 3 — Sentido (ítem b).** La barra se aleja y el área crece: el flujo entrante aumenta. Lenz: la corriente genera campo saliente dentro del circuito, o sea circula en sentido **antihorario**.

**Paso 4 — Corriente.** $i = \mathcal E/R = 1/0{,}2 = 5$ A.

**Paso 5 — Fuerza (ítem c).** La barra con corriente dentro del campo siente $\vec F = i\ \vec L\times\vec B$, de módulo $iLB$, que se opone al movimiento (Lenz):

$$F = iLB = 5\cdot0{,}5\cdot0{,}5\ \text{N} = 1{,}25\ \text{N}$$

Para velocidad constante (aceleración cero), la fuerza externa tiene que equilibrarla: 1,25 N hacia $+\hat e_x$.

**Paso 6 — Potencias (ítem d).** La potencia de una fuerza es fuerza por velocidad, y la de una resistencia es $i^2R$:

$$P_{ext} = Fv = 1{,}25\cdot4\ \text{W} = 5\ \text{W} \qquad P_{Joule} = i^2R = 25\cdot0{,}2\ \text{W} = 5\ \text{W}$$

Son iguales: todo el trabajo del que empuja se convierte en calor (conservación de la energía).

</details>

</details>

**Respuesta:** a) $\mathcal E = 1$ V; b) la corriente inducida circula en sentido antihorario; c) $\vec F = 1{,}25$ N $\hat e_x$; d) $P = 5$ W (igual a la potencia de la fuerza externa).

</details>

---

### Ejercicio 11

La figura muestra una barra metálica móvil que desliza idealmente en contacto con un cuadro metálico en presencia de un campo magnético externo uniforme. La barra tiene masa *M* y cae con velocidad constante *v<sub>0</sub>*. Suponiendo que el cuadro completo tiene resistencia eléctrica *R* (que no varía con el movimiento de la barra).

a) justifique claramente la dirección de la corriente inducida en el cuadro;

b) halle la expresión de la velocidad de caída de la barra (en términos de *M, g, B, L*).

![Figura del ejercicio 11](img/ej-11.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Sentido (ítem a).** Al caer la barra, el área del cuadro **por encima** de ella se achica: el flujo dentro del cuadro disminuye. La corriente inducida tiende a reforzarlo. (Así lo plantea la guía, con el cuadro cerrado por arriba.)

**Paso 2 — Velocidad constante.** Si cae a velocidad constante, la fuerza magnética equilibra el peso:

$$iLB = Mg \qquad i = \frac{\mathcal E}{R} = \frac{BLv_0}{R}$$

**Paso 3 — Despeje (ítem b).**

$$\frac{B^2L^2v_0}{R} = Mg \quad\Rightarrow\quad v_0 = \frac{MgR}{B^2L^2}$$

Es la **velocidad terminal** (ver [teoría](teoria.md#barra-que-cae-rieles-verticales)).

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Una barra de masa $M$ cae por un marco vertical, dentro de un campo uniforme, y lo hace con velocidad constante. Resistencia del cuadro: $R$.
- **a)** El sentido de la corriente inducida. **b)** La velocidad de caída.

**La idea, desde cero.** **Fem de movimiento:** cuando un conductor se mueve dentro de un campo magnético, sus cargas libres se mueven con él y sienten la fuerza $q\ \vec v\times\vec B$, que las empuja a lo largo del conductor. Eso equivale a una pila: la fem es $\mathcal E = \int(\vec v\times\vec B)\cdot d\vec l$ a lo largo del conductor. Para una barra recta de largo $L$, perpendicular al campo y a la velocidad, da $BLv$. Es lo mismo que Faraday: la barra va cambiando el área del circuito, y $\dfrac{d(BLx)}{dt} = BLv$. Al caer, se induce corriente, y la barra con corriente siente una fuerza magnética que la frena, hacia arriba. Esa fuerza crece con la velocidad, $F = iLB = \dfrac{B^2L^2v}{R}$. La barra se acelera hasta que esa fuerza iguala el peso, y desde ahí cae a velocidad constante (velocidad terminal).

**Resolución explicada.**

**Paso 1 — Flujo, primero.** Sea $y$ la altura del tramo de cuadro con campo encerrado por la barra. El circuito es un rectángulo de $L\times y$ con campo uniforme y perpendicular: $\phi = BLy$.

**Paso 2 — Fem.** La barra cae con velocidad $v_0$, así que $y$ cambia a razón $v_0$:

$$\lvert\mathcal E\rvert = \frac{d\phi}{dt} = BL\left\lvert\frac{dy}{dt}\right\rvert = BLv_0$$

**Paso 3 — Sentido (ítem a).** Con el cuadro cerrado por arriba, al bajar la barra el área encerrada se achica y el flujo disminuye. Lenz: la corriente inducida refuerza el campo dentro del cuadro.

**Paso 4 — Fuerza magnética.** $i = \mathcal E/R = BLv_0/R$. La barra con corriente siente $F = iLB$, y por Lenz esa fuerza se opone al movimiento: apunta hacia arriba.

$$F = \frac{BLv_0}{R}LB = \frac{B^2L^2v_0}{R}$$

**Paso 5 — Equilibrio (ítem b).** Velocidad constante quiere decir aceleración cero, así que la fuerza neta es cero: el peso $Mg$ (hacia abajo) iguala a la fuerza magnética (hacia arriba).

$$\frac{B^2L^2v_0}{R} = Mg \quad\Rightarrow\quad v_0 = \frac{MgR}{B^2L^2}$$

Por qué llega a esa velocidad: si fuera más lento, la fuerza magnética sería menor que el peso y aceleraría; si fuera más rápido, la fuerza magnética ganaría y frenaría.

</details>

</details>

**Respuesta:** a) sentido antihorario porque el flujo dentro del cuadro disminuye y la corriente inducida tiende a reforzarlo; b) $v_0 = \dfrac{MgR}{B^2L^2}$

</details>

---

### Ejercicio 12

El dispositivo de la figura consiste en un marco metálico, uno de cuyos lados forma un ángulo α con la horizontal y puede moverse con velocidad ***v***. El marco está colocado en una región del espacio en la que existe un campo magnético ***B***.

a) indique el sentido en el que circula la corriente inducida en el cuadro si *v*=0 y ***B***(t) = *B<sub>0</sub>* e <sup>–bt</sup> (−***e****<sub>Z</sub>*), b>0;

b) halle la expresión del flujo de campo ∀t>0 si ***B***=*B<sub>0</sub>* (−***e****<sub>z</sub>*) y ***v***= *v<sub>0</sub>* (−***e****<sub>x</sub>*).

c) si la barra tiene resistencia propia *R*, halle la expresión de la fuerza de frenado en función del tiempo.

![Figura del ejercicio 12](img/ej-12.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Ítem a.** El campo es entrante y se extingue exponencialmente: el flujo entrante disminuye. La corriente inducida refuerza el campo entrante: sentido **horario**.

**Paso 2 — Ítem b.** El lado inclinado se mueve horizontalmente con velocidad $v_0$. El área que barre por unidad de tiempo es la de un paralelogramo de altura $L$ y base $v_0\ dt$: $dA = L\ v_0\ dt$ (la inclinación no importa). El flujo varía a razón de

$$\left|\frac{d\phi}{dt}\right| = LB_0v_0$$

La guía lo expresa como $\phi = LB_0v_0\ t$ (la parte del flujo que cambia con el tiempo; como la barra se mueve hacia $-x$, en realidad el área disminuye: $\phi(t) = B_0(A_0 - Lv_0t)$).

**Paso 3 — Corriente.** $i = \dfrac{\mathcal E}{R} = \dfrac{LB_0v_0}{R}$ (constante).

**Paso 4 — Fuerza (ítem c).** La barra inclinada tiene longitud $L/\sin\alpha$ y dirección $(\cos\alpha;\ \sin\alpha)$. La fuerza es $\vec F = i\ \vec\ell\times\vec B$:

$$\vec F = i\ \frac{L}{\sin\alpha}(\cos\alpha;\ \sin\alpha;\ 0)\times(0;\ 0;\ -B_0) = iLB_0\ (\pm1;\ \mp\cot\alpha)$$

(el signo global depende del sentido de la corriente). Con $i = LB_0v_0/R$:

$$\vec F = \frac{L^2B_0^2v_0}{R}\ (\hat e_x - \cot\alpha\ \hat e_y)$$

La componente $x$ se opone a la velocidad ($-\hat e_x$): frena la barra. No depende del tiempo.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Un marco metálico con un lado inclinado (ángulo $\alpha$) que puede moverse.
- **a)** Sentido de la corriente si el marco está quieto y el campo se apaga exponencialmente. **b)** El flujo si el campo es fijo y el lado se mueve a $v_0$. **c)** La fuerza que frena ese lado.

**La idea, desde cero.** **Ley de Faraday:** si cambia el flujo magnético que atraviesa un circuito, aparece en él una tensión (fem inducida) igual a la rapidez con que cambia ese flujo, $\mathcal E = -\dfrac{d\phi}{dt}$ (por $N$ si hay $N$ vueltas). Si el circuito está cerrado, circula corriente, $i = \mathcal E/R$, sin necesidad de pila. El **flujo** es cuánto campo atraviesa la superficie del circuito: $\phi = \iint\vec B\cdot d\vec A$, que con un campo uniforme y perpendicular es simplemente $B\cdot\text{área}$. **Lenz** da el sentido: la corriente inducida circula de modo de oponerse al cambio. Si el flujo crece, genera campo en contra; si decrece, genera campo a favor. El flujo puede cambiar porque cambia el campo (ítem a) o porque cambia el área (ítem b). Si el lado inclinado se mueve horizontalmente, en un tiempo $dt$ barre un paralelogramo de altura $L$ y base $v_0\ dt$: la inclinación no cambia el área barrida. La fuerza sobre el lado inclinado es $i\ \vec\ell\times\vec B$, con $\vec\ell$ a lo largo del lado.

**Resolución explicada.**

**Paso 1 — Ítem a: flujo con el campo variable.** El marco está quieto ($v = 0$) y el campo es uniforme y entrante: $\phi(t) = B_0e^{-bt}A$, con $A$ el área del marco. Como $b > 0$, el flujo entrante disminuye. Lenz: la corriente inducida genera campo entrante dentro del marco, o sea circula en sentido **horario**.

**Paso 2 — Ítem b: flujo con el lado móvil.** Ahora el campo es fijo y el lado inclinado se mueve horizontalmente. En un tiempo $dt$ ese lado se desplaza $v_0\ dt$ y barre un paralelogramo de base $v_0\ dt$ y altura $L$ (la distancia vertical entre los rieles). El área de un paralelogramo es base por altura, sin importar la inclinación: $dA = Lv_0\ dt$. Como se mueve hacia $-x$, el área disminuye:

$$\phi(t) = B_0(A_0 - Lv_0t) \qquad \left\lvert\frac{d\phi}{dt}\right\rvert = LB_0v_0$$

**Paso 3 — Fem y corriente.** $\lvert\mathcal E\rvert = LB_0v_0$, y con la resistencia de la barra $R$: $i = \dfrac{LB_0v_0}{R}$, constante.

**Paso 4 — Fuerza (ítem c).** El lado inclinado mide $L/\mathrm{sen}\ \alpha$ (es la hipotenusa de un triángulo de cateto vertical $L$) y apunta en la dirección $(\cos\alpha;\ \mathrm{sen}\ \alpha)$. La fuerza es $\vec F = i\ \vec\ell\times\vec B$:

$$\vec F = i\frac{L}{\mathrm{sen}\ \alpha}(\cos\alpha;\ \mathrm{sen}\ \alpha;\ 0)\times(0;\ 0;\ -B_0) = i\frac{LB_0}{\mathrm{sen}\ \alpha}(-\mathrm{sen}\ \alpha;\ \cos\alpha;\ 0)$$

salvo el signo global, que depende del sentido de la corriente. Por Lenz la componente $x$ se opone a la velocidad (que va hacia $-x$), así que va hacia $+x$:

$$\vec F = \frac{L^2B_0^2v_0}{R}\left(\hat e_x - \cot\alpha\ \hat e_y\right)$$

No depende del tiempo, porque la corriente es constante.

</details>

</details>

**Respuesta:**

- a) Circula en sentido horario, tratando de reforzar el campo en el interior de la espira, que se extingue.
- b) $\phi = LB_0v_0\ t$ (variación del flujo con el tiempo)
- c) $\vec F = L^2B_0^2v_0\ (\hat e_x - \cot\alpha\ \hat e_y)/R$

</details>

---

Continúa en la [parte 2](practica-2.md) (ejercicios 13 a 24).
