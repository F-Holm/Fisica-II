# Guía de resolución del 2º Parcial · Unidad 4: Capacitores

Los tipos 1 y 20 de la guía de resolución. La [sección 0](guia-de-resolucion.md#0-kit-mínimo-lo-que-am2-no-te-dio) (conceptos desde cero, las seis leyes y sus deducciones) y la tabla de cobertura están en el [índice](guia-de-resolucion.md).

[Índice y sección 0](guia-de-resolucion.md) · [Unidad 5: Magnetostática →](guia-de-resolucion-5-magnetostatica.md)

---

## 1. Capacitores con llaves: energía disipada

**Qué está pasando (desde cero).** Un capacitor funciona como un tanque de carga: dos placas que se cargan con $+Q$ y $-Q$. Cuanta más carga tiene, mayor es la tensión entre sus placas: $V = Q/C$. Una llave es un interruptor: abierta corta el cable, cerrada lo conecta. "Transcurrido un tiempo muy largo" significa que la corriente ya dejó de circular, porque el capacitor se cargó hasta tener la misma tensión que la fuente.

Los cables reales tienen algo de resistencia, y mientras circula corriente parte de la energía se pierde ahí en forma de calor. Lo que pregunta este tipo de ejercicio es cuánta energía se pierde. El resultado sorprende: esa pérdida no depende de cuánto valga la resistencia, solo de las capacidades y de las tensiones del principio y del final. Por eso la piden sin dar R.

**Cómo reconocerlo.** Circuito con fuente, capacitores y dos llaves que se abren y cierran en orden. Piden cargas finales y energía disipada "en las resistencias" (las de los cables).

**De dónde sale.** [Ley 5, capacitores](guia-de-resolucion.md#09-ley-5-capacitores): $U = \int v\ dq$ y conservación de la carga.

**Receta.**

1. **Etapa de carga** (fuente conectada a $C_1$): $Q_0 = C_1V$. Se disipa $E_1 = \tfrac12C_1V^2$ (la mitad de lo que entrega la fuente, ver [0.9](guia-de-resolucion.md#09-ley-5-capacitores)).
2. **Etapa de reparto** (fuente desconectada, $C_1$ cargado se conecta en paralelo con capacitores descargados): la carga **se conserva** y todos terminan a la misma tensión:

$$V_f = \frac{Q_0}{C_1 + C_{\text{resto}}} \qquad Q_i = C_iV_f$$

3. Energía disipada en el reparto: $E_2 = U_{\text{antes}} - U_{\text{después}}$.
4. Total: $E_1 + E_2$.

### Ejemplo — 1er Recuperatorio 12/12/2024, Ej. 1

> En el circuito de la figura, inicialmente los capacitores se hallan descargados y las llaves se encuentran abiertas. Se cierra la llave 1 y, transcurrido un tiempo muy largo, se abre la llave 1 y a continuación se cierra la llave 2. Calcular la energía disipada en las resistencias en la evolución completa del sistema. **Datos:** V=60 V; C₁=20 μF; C₂=30 μF.

![Figura](img/2024-12-12-ej1.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Etapa 1: carga de $C_1$.**

$$Q_0 = C_1V = 20\cdot60\ \mu\text{C} = 1200\ \mu\text{C} \qquad U_0 = \tfrac12C_1V^2 = 36\ \text{mJ} \qquad W_{fuente} = Q_0V = 72\ \text{mJ}$$

Disipado: $E_1 = 72 - 36 = 36$ mJ.

**Paso 2 — Etapa 2: reparto.** Sin fuente, la carga se conserva y los dos quedan con la misma tensión:

$$V_f = \frac{Q_0}{C_1 + C_2} = \frac{1200}{50}\ \text{V} = 24\ \text{V} \qquad U_f = \tfrac12(C_1 + C_2)V_f^2 = 14{,}4\ \text{mJ}$$

Disipado: $E_2 = 36 - 14{,}4 = 21{,}6$ mJ. Cargas finales: $Q_1 = 20\cdot24 = 480\ \mu\text{C}$ y $Q_2 = 30\cdot24 = 720\ \mu\text{C}$.

**Paso 3 — Total.** $E = E_1 + E_2 = 57{,}6$ mJ.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Fuente de 60 V; $C_1 = 20\ \mu\text{F}$ y $C_2 = 30\ \mu\text{F}$, los dos descargados al principio.
- **Etapa 1:** se cierra la llave 1 y $C_1$ se carga desde la fuente hasta 60 V.
- **Etapa 2:** se abre la llave 1, así que la fuente queda desconectada, y se cierra la llave 2. $C_1$, cargado, queda conectado con $C_2$, descargado. Parte de la carga de $C_1$ pasa a $C_2$, hasta que los dos tienen la misma tensión.
- **Qué piden:** la "energía disipada en la evolución completa", o sea la energía que se convirtió en calor en las dos etapas.
- **Plan:** sumar la energía perdida en la etapa 1 y la perdida en la etapa 2.

**La idea, aplicada a este ejercicio.**

El "tanque" de carga de este ejercicio es $C_1$. En la **etapa 1** la fuente de 60 V lo llena: entra carga hasta que la tensión de $C_1$ llega a 60 V, y mientras tanto se pierde calor en los cables. En la **etapa 2** la fuente ya no está, así que la carga de $C_1$ no puede aumentar ni desaparecer: solo puede repartirse con $C_2$. Es como dos tanques de agua que se conectan por abajo y quedan al mismo nivel; acá "mismo nivel" quiere decir misma tensión. En ese reparto también se pierde energía, aunque la carga total no cambie. La energía perdida en cada etapa se calcula como "lo que había (o lo que entregó la fuente) menos lo que quedó".

**Deducción de las energías.**

- *Energía guardada* (atajo: $U = \tfrac12CV^2 = \dfrac{Q^2}{2C}$). Para llevar una carga $dq$ de una placa a la otra cuando la tensión es $v = q/C$ hace falta $v\ dq$. Integrando de 0 a $Q$:

$$U = \int_0^Q\frac qC\ dq = \frac{Q^2}{2C} = \tfrac12CV^2$$

- *Energía que entrega la fuente* (atajo: $QV$, el doble de lo guardado). La fuente mantiene su tensión $V$ **fija** mientras pasa toda la carga, así que $W = \displaystyle\int_0^QV\ dq = QV = CV^2$. La diferencia $CV^2 - \tfrac12CV^2 = \tfrac12CV^2$ se disipa en las resistencias, valgan lo que valgan.
- *Reparto.* Con la fuente desconectada, la carga de C₁ no tiene a dónde ir más que a C₂: se conserva. Al final C₁ y C₂ quedan conectados entre sí, en paralelo, con la misma tensión $V_f$, así que $Q_0 = C_1V_f + C_2V_f$. Lo que falta de energía se disipó en el camino.

**Carga.** $Q_0 = 20\ \mu\text{F}\cdot60\ \text{V} = 1200\ \mu\text{C}$. Energía en C₁: $U_0 = \tfrac12\cdot20\times10^{-6}\cdot3600 = 36$ mJ. La fuente entregó $Q_0V = 72$ mJ, así que se disiparon $E_1 = 36$ mJ.

**Reparto.**

$$V_f = \frac{1200\ \mu\text{C}}{50\ \mu\text{F}} = 24\ \text{V} \qquad U_f = \tfrac12\cdot50\times10^{-6}\cdot24^2\ \text{J} = 14{,}4\ \text{mJ} \qquad E_2 = 36 - 14{,}4 = 21{,}6\ \text{mJ}$$

**Total.** $E = 36 + 21{,}6 = 57{,}6$ mJ. (Cargas finales: $Q_1 = 480\ \mu\text{C}$, $Q_2 = 720\ \mu\text{C}$.)

</details>

</details>

**Respuesta:** Energía disipada en total $E = 57{,}6$ mJ (36 mJ al cargar y 21,6 mJ en el reparto). Cargas finales $Q_1 = 480\ \mu\text{C}$ y $Q_2 = 720\ \mu\text{C}$.

</details>

**Variantes.** [2º Parcial 28/11/2024, Ej. 1](2024-11-28-2do-parcial.md#ejercicio-1): igual, pero en la etapa de reparto C₁ se conecta con $C_2\parallel C_3$ (se suman: 80 μF).

[Ejercicio de capacitores con polaridades opuestas](ejercicios-extra.md#ejercicio-1): no hay fuente en la etapa de reparto, sino **dos capacitores ya cargados** (300 y 400 μC) unidos $+$ con $-$. La carga de cada isla es la **diferencia**, $400 - 300 = 100$ μC, y se reparte con la misma tensión: $V_f = 100/70 = 1{,}43$ V. Si después se da vuelta uno, se repite con la nueva diferencia ($71{,}4 - 28{,}6 = 42{,}9$ μC). Si al suponer las polaridades finales la suma de cargas da negativa, la suposición era la equivocada.

**Del 1er Parcial** (antes de 2024): [1er Parcial 19/08/2021, Ej. 2](capacitores-de-primeros-parciales.md#ejercicio-1), solo el reparto de carga entre dos columnas de capacitores en serie, sin energía.

**Para practicar** (ejercicios ⭐ de la práctica): [Capacitores, Ej. 1](../4%20-%20Capacitores%20y%20Diel%C3%A9ctricos/practica.md#ejercicio-1) · [Capacitores, Ej. 5](../4%20-%20Capacitores%20y%20Diel%C3%A9ctricos/practica.md#ejercicio-5) · [Capacitores, Ej. 6](../4%20-%20Capacitores%20y%20Diel%C3%A9ctricos/practica.md#ejercicio-6) · [Capacitores, Ej. 3 (base)](../4%20-%20Capacitores%20y%20Diel%C3%A9ctricos/practica.md#ejercicio-3)

---

## 20. Capacitor en un circuito con resistencias: carga en estado estacionario

**Qué está pasando (desde cero).** Un capacitor son dos placas separadas por un aislante: la corriente no puede atravesarlo. Cuando se cierra una llave, al principio circula corriente que carga sus placas, pero cuando termina de cargarse ("pasado un tiempo muy largo") la corriente por su rama se corta. A partir de ahí el circuito funciona como si esa rama no existiera. Lo que queda es un circuito de resistencias común, que se resuelve con la ley de Ohm. La tensión del capacitor es la diferencia de potencial entre los dos puntos donde está conectada su rama, y su carga es $Q = CV_C$.

**Cómo reconocerlo.** Circuito con pila, resistencias y un capacitor (no varios capacitores repartiéndose carga), con llaves que se cierran en orden. Piden la carga final del capacitor después de cada maniobra.

**De dónde sale.** [Ley 5, capacitores](guia-de-resolucion.md#09-ley-5-capacitores) ($Q = CV$) y las leyes de Ohm y de Kirchhoff para el resto del circuito.

**Receta.**

1. **Sacar la rama del capacitor** (en estacionario no lleva corriente).
2. **Resolver el circuito que queda**: corrientes y tensiones con Ohm, serie y paralelo.
3. **Tensión del capacitor**: las resistencias de su propia rama no tienen caída (no pasa corriente), así que $V_C$ es la tensión entre los dos nodos donde se conecta la rama.
4. **Carga**: $Q = CV_C$.
5. Si una llave **cortocircuita** los dos nodos de la rama, $V_C = 0$ y el capacitor termina descargado.

### Ejemplo — 2º Parcial 26/11/2026, Ej. 1

> En el circuito de la figura, inicialmente las llaves se hallan abiertas y el capacitor está descargado. **a)** Se cierra la llave 1, manteniendo la llave 2 abierta. Determine la carga final del capacitor. **b)** Pasado un tiempo muy largo luego de cerrar la llave 1, se cierra la llave 2, manteniendo cerrada la llave 1. Determine la carga final del capacitor. **Datos:** V=40 V ; R=6 Ω ; C=20 μF.

![Figura](img/2026-11-26-ej1.png)

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Ítem a, sin la rama del capacitor.** Quedan la pila y dos $R$ en serie (la de abajo y la vertical):

$$I = \frac{V}{2R} = \frac{40}{12}\ \text{A} = 3{,}33\ \text{A}$$

**Paso 2 — Tensión y carga.** La rama del capacitor va entre los mismos nodos que la $R$ vertical, y su $R$ no tiene caída:

$$V_C = RI = \frac V2 = 20\ \text{V} \qquad Q = CV_C = 400\ \mu\text{C}$$

**Paso 3 — Ítem b.** La llave 2 une los dos nodos de la rama: $V_C = 0$ y $Q = 0$.

<details>
<summary>Solución paso a paso desde 0</summary>

**Qué piden, en palabras.**

- Una pila de 40 V, tres resistencias de 6 Ω, un capacitor de 20 μF y dos llaves.
- **a)** La carga del capacitor mucho después de cerrar la llave 1. **b)** La carga final después de cerrar también la llave 2.

**La idea, aplicada a este ejercicio.** Mientras el capacitor se carga circula corriente por su rama, pero al final se corta. Entonces, para el estado final, se borra esa rama del dibujo: queda la pila con la $R$ de abajo y la $R$ vertical en serie. La rama del capacitor está colgada entre el nodo de arriba y la línea de abajo, igual que la $R$ vertical. Su propia $R$ no lleva corriente y no tiene caída ($V = RI = 0$), así que el capacitor ve la misma tensión que la $R$ vertical.

**Resolución explicada.**

**Paso 1 — Corriente.** Dos resistencias en serie con la pila: $I = \frac{V}{2R} = 3{,}33$ A.

**Paso 2 — Tensión de la $R$ vertical.** $RI = \frac V2 = 20$ V: la pila reparte su tensión en partes iguales entre las dos $R$, que son iguales.

**Paso 3 — Carga (ítem a).** $Q = CV_C = 20\ \mu\text{F}\cdot20\ \text{V} = 400\ \mu\text{C}$.

**Paso 4 — Ítem b.** Una llave cerrada es un cable: une el nodo de arriba con la línea de abajo, y la tensión entre ellos pasa a ser cero. El capacitor se descarga por su $R$ y por la llave hasta quedar con $V_C = 0$, es decir $Q = 0$.

</details>

</details>

**Respuesta:** a) $Q = CV/2 = 400\ \mu\text{C}$; b) $Q = 0$.

</details>

**Variantes.**

- Los mismos datos con otros números en el Tema 2 de ese examen (60 V, 4 Ω, 30 μF: 900 μC y 0).
- [1er Recuperatorio 10/12/2026, Ej. 1](2026-12-10-1er-recuperatorio-2do-parcial.md#ejercicio-1): dos capacitores en ramas distintas, y además piden la potencia de la batería **justo después** de cerrar la llave. En ese instante los capacitores están descargados ($V_C = 0$) y se reemplazan por **cables**; al final, por ramas **abiertas**. Con la $R$ izquierda en paralelo con la $2R$: $R_{eq} = \frac53R$ y $P = \frac{3V^2}{5R}$. Al final no circula corriente por ningún lado: $Q_1 = CV$ y $Q_2 = 0$. Está en la guía de ejercicios como [Ej. 57](guia-de-ejercicios-4-capacitores.md#ejercicio-57).
- Del 1er Parcial (antes de 2024): [1er Recuperatorio del 1er Parcial 16/12/2021, Ej. 1](capacitores-de-primeros-parciales.md#ejercicio-2), un capacitor en serie con una resistencia, colgado de un circuito de resistencias con amperímetro.

**Para practicar** (ejercicios con capacitores en estado estacionario de la práctica de Electrodinámica): [Electrodinámica, Ej. 11](../3%20-%20Electrodin%C3%A1mica/practica.md#ejercicio-11) · [Electrodinámica, Ej. 14](../3%20-%20Electrodin%C3%A1mica/practica.md#ejercicio-14) · [Electrodinámica, Ej. 15](../3%20-%20Electrodin%C3%A1mica/practica.md#ejercicio-15) · [Electrodinámica, Ej. 17](../3%20-%20Electrodin%C3%A1mica/practica.md#ejercicio-17)

---

[Índice y sección 0](guia-de-resolucion.md) · [Unidad 5: Magnetostática →](guia-de-resolucion-5-magnetostatica.md)
