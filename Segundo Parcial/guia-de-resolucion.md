# Guía de resolución del 2º Parcial

Esta guía es para quien ya aprobó Análisis Matemático II (integrales de línea, de superficie, Stokes, producto vectorial) pero **no sabe nada de Física II**. No hace falta haber leído la teoría del repo: todo lo necesario está acá.

Se revisaron los 51 ejercicios de los 12 exámenes del 2º Parcial de esta carpeta y se agruparon en **20 tipos**, ordenados por unidad de la materia (4. Capacitores, 5. Magnetostática, 6. Inducción, 7. Corriente alterna). Para cada tipo hay:

- **Qué está pasando (desde cero)**: la física de la situación en palabras, sin fórmulas.
- **Cómo reconocerlo** en el enunciado.
- **Receta**: los pasos que siempre se siguen.
- **Ejemplo resuelto**: un ejercicio real de parcial, elegido como representante del tipo, con el formato de los exámenes: la consigna y un botón **Solución** con la respuesta. Adentro hay otro botón, **Solución paso a paso**, con la resolución corta (fórmulas y cuentas). Y dentro de ese, **Solución paso a paso desde 0**, que traduce el enunciado (**Qué piden, en palabras**), cuenta la teoría del tipo aplicada a ese ejercicio (**La idea, aplicada a este ejercicio**) y resuelve deduciendo cada fórmula en el momento en que se usa, con el atajo al lado.
- **Para practicar**: los ejercicios de la práctica (marcados con ⭐) que sirven para ese tipo. Los que dicen "(base)" son más simples y ayudan a entender los conceptos antes de hacer los parecidos al parcial.
- **Variantes**: los demás ejercicios del mismo tipo, con lo que cambia respecto del ejemplo.

Primero conviene leer la [sección 0](#0-kit-mínimo-lo-que-am2-no-te-dio). Ahí está la idea central de la guía: todo el 2º Parcial sale de [seis leyes](#04-las-seis-leyes-lo-único-que-hay-que-memorizar), y cada fórmula que se usa en los ejercicios se deduce de una de ellas con una integral o una derivada. Después se puede ir directo al tipo que interese.

Para practicar de a poco, con ejercicios que van de fácil a difícil, está la [guía de ejercicios](guia-de-ejercicios.md).

Volver al [índice de parciales](README.md).

---

## Índice

**[0. Kit mínimo](#0-kit-mínimo-lo-que-am2-no-te-dio)**: [conceptos desde cero](#00-conceptos-desde-cero) (carga, corriente, tensión, campo, flujo, fem, capacitor, bobina), unidades, regla de la mano derecha, las seis leyes de las que se deducen todas las fórmulas y la [tabla de atajos para el día del parcial](#011-atajos-para-el-día-del-parcial).

**Unidad 4. Capacitores (en el 2º Parcial desde 2024)**

1. [Capacitores con llaves: energía disipada](guia-de-resolucion-4-capacitores.md#1-capacitores-con-llaves-energía-disipada)

20\. [Capacitor en un circuito con resistencias: carga en estado estacionario](guia-de-resolucion-4-capacitores.md#20-capacitor-en-un-circuito-con-resistencias-carga-en-estado-estacionario) (agregado en 2026, por eso lleva el último número)

**Unidad 5. Magnetostática (campos y fuerzas que producen las corrientes)**

2. [Hilos paralelos: campo en un punto y punto de campo nulo](guia-de-resolucion-5-magnetostatica.md#2-hilos-paralelos-campo-en-un-punto-y-punto-de-campo-nulo)
3. [Fuerza entre hilos](guia-de-resolucion-5-magnetostatica.md#3-fuerza-entre-hilos)
4. [Campo en 3D (anillo + hilo) y fuerza sobre una carga](guia-de-resolucion-5-magnetostatica.md#4-campo-en-3d-anillo--hilo-y-fuerza-sobre-una-carga)
5. [Espiras: campo en el centro](guia-de-resolucion-5-magnetostatica.md#5-espiras-campo-en-el-centro)
6. [Hilo doblado: Biot-Savart por tramos](guia-de-resolucion-5-magnetostatica.md#6-hilo-doblado-biot-savart-por-tramos)
7. [Movimiento de una carga en un campo magnético](guia-de-resolucion-5-magnetostatica.md#7-movimiento-de-una-carga-en-un-campo-magnético)

**Unidad 6. Inducción (fem que aparece cuando cambia el flujo, inductancia y energía magnética)**

8. [Bobina en un campo que varía con el tiempo](guia-de-resolucion-6-induccion.md#8-bobina-en-un-campo-que-varía-con-el-tiempo)
9. [Espira junto a un hilo: flujo con integral](guia-de-resolucion-6-induccion.md#9-espira-junto-a-un-hilo-flujo-con-integral)
10. [Barra sobre rieles](guia-de-resolucion-6-induccion.md#10-barra-sobre-rieles)
11. [Barra que se mueve junto a un hilo](guia-de-resolucion-6-induccion.md#11-barra-que-se-mueve-junto-a-un-hilo)
12. [Barra que gira](guia-de-resolucion-6-induccion.md#12-barra-que-gira)
13. [Autoinductancia e inductancia mutua de solenoides](guia-de-resolucion-6-induccion.md#13-autoinductancia-e-inductancia-mutua-de-solenoides)
14. [Solenoide: campo, inductancia, energía y longitud](guia-de-resolucion-6-induccion.md#14-solenoide-campo-inductancia-energía-y-longitud)

**Unidad 7. Corriente alterna**

15. [RLC serie a partir de mediciones](guia-de-resolucion-7-alterna.md#15-rlc-serie-a-partir-de-mediciones)
16. [RLC serie con la frecuencia de resonancia como dato](guia-de-resolucion-7-alterna.md#16-rlc-serie-con-la-frecuencia-de-resonancia-como-dato)
17. [Dos capacitores posibles (corregir el factor de potencia)](guia-de-resolucion-7-alterna.md#17-dos-capacitores-posibles-corregir-el-factor-de-potencia)
18. [Diagrama de fasores: identificar los elementos](guia-de-resolucion-7-alterna.md#18-diagrama-de-fasores-identificar-los-elementos)
19. [Afirmaciones verdaderas o falsas sobre RLC](guia-de-resolucion-7-alterna.md#19-afirmaciones-verdaderas-o-falsas-sobre-rlc)

**[Tabla de cobertura](#tabla-de-cobertura)**: a qué tipo corresponde cada ejercicio de cada examen.

---

## 0. Kit mínimo (lo que AM2 no te dio)

### 0.0 Conceptos desde cero

Se supone que sabés Física I: fuerza, leyes de Newton, energía, trabajo y movimiento circular. Esta tabla es todo lo de electricidad y magnetismo que la guía usa sin volver a explicar.

| Concepto | Qué es, en palabras | Unidad |
|---|---|---|
| **Carga** $q$ | Propiedad de las partículas que las hace atraerse o repelerse. Hay positiva y negativa: iguales se repelen, distintas se atraen. | C (coulomb) |
| **Corriente** $I$ | Cuánta carga pasa por un cable por segundo: $I = dq/dt$. Por convención, su sentido es el que seguirían cargas positivas. | A = C/s |
| **Tensión** o **diferencia de potencial** $V$ | Energía que gana o pierde cada coulomb al ir de un punto a otro. Es como la diferencia de altura para el agua: por fuera de la fuente, la corriente "cae" del potencial alto al bajo. | V = J/C |
| **Fuente** (pila, batería, generador) | Mantiene una tensión entre sus dos bornes y así empuja la corriente por el circuito. | |
| **Resistencia** $R$ | Cuánto se opone un elemento al paso de la corriente. Ley de Ohm: $V = RI$. La energía que pierde la corriente al atravesarla se convierte en calor (efecto Joule). | Ω (ohm) |
| **Potencia** $P$ | Energía por segundo. En cualquier elemento $P = VI$. En una resistencia, $P = I^2R$. | W = J/s |
| **Serie** y **paralelo** | En serie, los elementos están uno detrás del otro y los atraviesa la misma corriente. En paralelo, están conectados a los mismos dos puntos y tienen la misma tensión. | |
| **Campo magnético** $\vec B$ | Una flecha asociada a cada punto del espacio. Indica qué fuerza sentiría ahí una carga en movimiento. Lo producen las corrientes (y los imanes). | T (tesla) |
| **Líneas de campo** | Curvas que en cada punto son tangentes a $\vec B$. Alrededor de un hilo recto son circunferencias centradas en el hilo. | |
| **Flujo magnético** $\phi$ | Cuánto campo atraviesa una superficie. Si el campo es uniforme y perpendicular a la superficie, es $B\cdot\text{área}$. | Wb = T m² |
| **Fem** (fuerza electromotriz) $\mathcal E$ | Una tensión que empuja corriente por un circuito. La de una pila sale de la química. La **inducida** aparece cuando cambia el flujo magnético que atraviesa el circuito. Pese al nombre, es una tensión, no una fuerza. | V |
| **Capacitor** | Dos placas conductoras separadas por un aislante. Conectado a una fuente, una placa se carga con $+Q$ y la otra con $-Q$. La corriente no lo atraviesa: solo lo carga. Guarda energía. La **capacidad** $C = Q/V$ es cuánta carga guarda por cada volt. | F (farad) |
| **Bobina**, **inductor** o **solenoide** | Alambre enrollado en muchas vueltas. Con corriente produce adentro un campo magnético, como un imán. Se opone a los cambios de su propia corriente. La **inductancia** $L$ mide cuánto. | H (henry) |
| **Corriente alterna** | La tensión del enchufe no es fija: oscila como $V_0\ \mathrm{sen}\ (\omega t)$, 50 veces por segundo en Argentina. | Hz |

### 0.1 Unidades y constantes

| Magnitud | Símbolo | Unidad |
|---|---|---|
| Corriente | $I$ | A (ampere) |
| Campo magnético | $\vec B$ | T (tesla). 1 μT = $10^{-6}$ T |
| Flujo magnético | $\phi$ | T m² = Wb (weber) |
| Fuerza electromotriz (fem), tensión | $\mathcal E$, $V$ | V (volt) |
| Inductancia | $L$, $M$ | H (henry) |
| Capacidad | $C$ | F (farad). 1 μF = $10^{-6}$ F |
| Resistencia, reactancia, impedancia | $R$, $X$, $Z$ | Ω (ohm) |

- **Permeabilidad del vacío:** $\mu_0 = 4\pi\times10^{-7}$ T m/A. Atajo muy útil: $\dfrac{\mu_0}{2\pi} = 2\times10^{-7}$ y $\dfrac{\mu_0}{4\pi} = 10^{-7}$.
- **Permitividad del vacío** (solo para capacitores): $\varepsilon_0 = 8{,}85\times10^{-12}$ F/m.
- Todo en el SI: los centímetros se pasan a metros **antes** de reemplazar.

### 0.2 Notación de los dibujos

- ⊙ = vector **saliente** de la hoja (hacia el lector), ⊗ = **entrante**.
- Ejes habituales: $\hat x$ (o $\hat\imath$) a la derecha, $\hat y$ (o $\hat\jmath$) hacia arriba, $\hat z$ (o $\hat k$) saliente. Es una terna derecha: $\hat x\times\hat y = \hat z$, $\hat y\times\hat z = \hat x$, $\hat z\times\hat x = \hat y$ (y cambian de signo al invertir el orden).

### 0.3 La regla de la mano derecha (para el sentido del campo)

Casi todos los ejercicios piden **módulo, dirección y sentido**. El módulo sale de las fórmulas; el sentido, de una de estas dos reglas:

- **Hilo recto:** pulgar en el sentido de la corriente; los dedos curvados indican cómo gira $\vec B$ alrededor del hilo. Las líneas de campo son circunferencias centradas en el hilo.
  Ejemplo: hilo vertical con corriente hacia arriba → a su **derecha** el campo es **entrante** (⊗) y a su **izquierda**, **saliente** (⊙).
- **Espira, arco o solenoide:** los dedos siguen la corriente; el pulgar da $\vec B$ en el centro. Corriente **antihoraria** (vista desde el lector) → campo **saliente**; **horaria** → **entrante**.

Equivalente analítico: el campo de un elemento de corriente apunta según $d\vec l\times\hat r$, donde $\hat r$ va **del elemento al punto**.

### 0.4 Las seis leyes (lo único que hay que memorizar)

Las fórmulas del 2º Parcial no son 20 fórmulas independientes. Todas salen de **seis leyes**, cada una una integral o una derivada, más alguna simetría. Esta es la tabla para memorizar:

| # | Ley | Ecuación | Qué da |
|---|---|---|---|
| 1 | Biot-Savart | $d\vec B = \dfrac{\mu_0 I}{4\pi}\ \dfrac{d\vec l\times\hat r}{r^2}$ | el campo de **cualquier** cable (integral de línea) |
| 2 | Ampère | $\displaystyle\oint\vec B\cdot d\vec l = \mu_0 I_{enc}$ | atajo para hilo infinito y solenoide |
| 3 | Fuerza magnética | $d\vec F = I\ d\vec l\times\vec B$ (una carga: $\vec F = q\ \vec v\times\vec B$) | fuerza sobre cargas y cables |
| 4 | Faraday | $\mathcal E = -\dfrac{d\Phi}{dt}$, con $\Phi = \displaystyle\iint\vec B\cdot d\vec A$ | toda la inducción, L, M y energía magnética |
| 5 | Capacitor | $q = Cv$, energía $U = \displaystyle\int v\ dq$ | capacitores con llaves |
| 6 | Elementos de un circuito | $v_R = Ri$, $\ v_L = L\dfrac{di}{dt}$, $\ v_C = \dfrac qC$ | toda la corriente alterna |

En $d\vec l\times\hat r$, $d\vec l$ apunta en el sentido de la corriente y $\hat r$ es el versor que va **del elemento de cable al punto P**. Constante: $\mu_0 = 4\pi\times10^{-7}$ T m/A.

Las secciones 0.5 a 0.10 deducen de estas seis todo lo que se usa en los ejercicios. Cada deducción es una integral de AM2 de pocas líneas. Al final de cada sección hay una tabla de lo que sale de esa ley. No hace falta memorizar esas tablas: sirven para **reconocer** el caso y saber cómo se deduce.

**Atajos para el día del parcial:** están todos juntos en [0.11](#011-atajos-para-el-día-del-parcial). Son 10 y evitan todas las integrales de los parciales. Los tres que aparecen en casi todos los exámenes son hilo infinito $\dfrac{\mu_0 I}{2\pi d}$, espira circular en el centro $\dfrac{\mu_0 I}{2R}$ y solenoide $\mu_0 nI$.

---

### 0.5 Ley 1: Biot-Savart (campo de cualquier cable)

$$\vec B(P) = \frac{\mu_0 I}{4\pi}\int_{\text{cable}}\frac{d\vec l\times\hat r}{r^2}$$

Es una integral de línea vectorial sobre el cable. El **sentido** de cada aporte es el de $d\vec l\times\hat r$ (o la mano derecha, 0.3). Para el módulo, en todos los casos del parcial alcanza con tres integrales: tramo recto, arco centrado en P y anillo visto desde su eje.

**Caso 0: P sobre la prolongación de un tramo recto.** Ahí $d\vec l\parallel\hat r$, así que $d\vec l\times\hat r = \vec0$:

$$B = 0$$

**Caso A: tramo recto.** Se pone el cable sobre el eje $x$, con el origen en el **pie de la perpendicular** trazada desde P (P queda a distancia $d$). Para el elemento en $x$: $\vec r = (-x,\ d)$, $r = \sqrt{x^2 + d^2}$ y

$$d\vec l\times\hat r = dx\ \hat x\times\frac{-x\hat x + d\hat y}{r} = \frac{d\ dx}{r}\ \hat z$$

$$B = \frac{\mu_0 I}{4\pi}\int_{x_1}^{x_2}\frac{d\ dx}{(x^2 + d^2)^{3/2}} = \frac{\mu_0 I}{4\pi d}\left[\frac{x}{\sqrt{x^2 + d^2}}\right]_{x_1}^{x_2}$$

(La primitiva sale con $x = d\tan u$, o se verifica derivando.) El corchete evaluado en cada extremo es el seno del ángulo con que P ve ese extremo, medido desde la perpendicular, **con signo** (negativo si el extremo está del otro lado del pie). Hay que acordarse de la integral, no de los casos:

| Caso | Límites | Resultado |
|---|---|---|
| Hilo infinito | $x_1 = -\infty$, $x_2 = +\infty$ (corchete: $1 - (-1)$) | $\dfrac{\mu_0 I}{2\pi d}$ |
| Semi-infinito, P frente a su extremo | $x_1 = 0$, $x_2 = \infty$ (corchete: $1 - 0$) | $\dfrac{\mu_0 I}{4\pi d}$ |
| Lado de una espira visto desde su mediatriz (largo $\ell$) | $\pm\ell/2$ | $\dfrac{\mu_0 I}{4\pi d}\cdot\dfrac{\ell}{\sqrt{(\ell/2)^2 + d^2}}$ |
| Espira rectangular $a\times b$ en el centro | sumar los 4 lados ($d = b/2$ para los lados de largo $a$ y viceversa) | $\dfrac{2\mu_0 I\sqrt{a^2 + b^2}}{\pi ab}$ |
| Espira cuadrada de lado $D$ | rectángulo con $a = b = D$ | $\dfrac{2\sqrt2\ \mu_0 I}{\pi D}$ |

Cuenta del rectángulo: los dos lados de largo $a$ están a $b/2$ y cada uno da $\dfrac{\mu_0 I}{4\pi(b/2)}\cdot\dfrac{a}{\sqrt{a^2 + b^2}/2}$. Sumando los cuatro lados:

$$B = \frac{\mu_0 I}{\pi\sqrt{a^2 + b^2}}\left(\frac ab + \frac ba\right)\cdot 2 = \frac{2\mu_0 I}{\pi\sqrt{a^2 + b^2}}\cdot\frac{a^2 + b^2}{ab} = \frac{2\mu_0 I\sqrt{a^2 + b^2}}{\pi ab}$$

**Caso B: arco de radio $R$ centrado en P.** Cada elemento está a distancia $R$ y es perpendicular al radio, así que $\lvert d\vec l\times\hat r\rvert = dl = R\ d\varphi$:

$$B = \frac{\mu_0 I}{4\pi}\int_0^\theta\frac{R\ d\varphi}{R^2} = \frac{\mu_0 I\ \theta}{4\pi R}$$

| Caso | $\theta$ | Resultado |
|---|---|---|
| Espira circular en el centro | $2\pi$ | $\dfrac{\mu_0 I}{2R}$ |
| Semicircunferencia | $\pi$ | $\dfrac{\mu_0 I}{4R}$ |
| Cualquier arco | el que recorra (en radianes) | $\dfrac{\mu_0 I\ \theta}{4\pi R}$ |

**Caso C: anillo de radio $R$, en un punto de su eje a distancia $z$.** Todos los elementos están a $r = \sqrt{R^2 + z^2}$ y son perpendiculares a $\vec r$, así que cada uno da $dB = \dfrac{\mu_0 I\ dl}{4\pi r^2}$. Por simetría, las componentes perpendiculares al eje se cancelan de a pares (elementos opuestos del anillo). Sobrevive la componente axial, que es $dB\cdot\dfrac Rr$:

$$B = \frac{\mu_0 I}{4\pi r^2}\cdot\frac Rr\int dl = \frac{\mu_0 I}{4\pi r^3}R\cdot2\pi R = \frac{\mu_0 IR^2}{2(R^2 + z^2)^{3/2}}$$

Control: con $z = 0$ da $\dfrac{\mu_0 I}{2R}$, igual que el caso B con $\theta = 2\pi$.

**Superposición.** Un cable con varias partes (tramos rectos y arcos) o varios cables: se calcula cada parte con su caso y se suman los vectores. Esto resuelve los tipos [2](guia-de-resolucion-5-magnetostatica.md#2-hilos-paralelos-campo-en-un-punto-y-punto-de-campo-nulo) a [6](guia-de-resolucion-5-magnetostatica.md#6-hilo-doblado-biot-savart-por-tramos).

---

### 0.6 Ley 2: Ampère (atajo cuando hay simetría)

$$\oint_{\mathcal C}\vec B\cdot d\vec l = \mu_0 I_{enc}$$

Es una circulación, como en el teorema de Stokes: $I_{enc}$ es la corriente que atraviesa cualquier superficie con borde $\mathcal C$. Solo permite **despejar** $B$ si se elige una curva donde $\vec B$ sea tangente y de módulo constante (o perpendicular, o nulo).

| Caso | Curva $\mathcal C$ | Cuenta | Resultado |
|---|---|---|---|
| Hilo infinito | circunferencia de radio $d$ centrada en el hilo | $B\cdot2\pi d = \mu_0 I$ | $B = \dfrac{\mu_0 I}{2\pi d}$ |
| Solenoide largo ($n = N/\ell$ vueltas por metro) | rectángulo con un lado de largo $\ell'$ adentro, paralelo al eje, y el opuesto afuera | adentro aporta $B\ell'$; afuera $B \approx 0$; los lados perpendiculares no aportan. Encierra $n\ell'$ vueltas: $B\ell' = \mu_0 n\ell' I$ | $B = \mu_0 nI$ (uniforme) |

El hilo infinito también sale de Biot-Savart (caso A con límites infinitos). Que dos caminos den lo mismo sirve de control.

---

### 0.7 Ley 3: fuerza magnética

$$d\vec F = I\ d\vec l\times\vec B \qquad (\text{para una carga puntual: } \vec F = q\ \vec v\times\vec B)$$

Es la misma ley: una corriente es carga en movimiento ($I\ d\vec l = dq\ \vec v$).

| Caso | Cómo sale | Resultado |
|---|---|---|
| Carga puntual | directo; si $\vec v\parallel\vec B$ da 0, si $\vec v\perp\vec B$ da $\lvert q\rvert vB$ | $\vec F = q\ \vec v\times\vec B$ (**con el signo de $q$**) |
| Tramo recto en campo uniforme | integrar $d\vec l$ a lo largo del tramo | $\vec F = I\ \vec\ell\times\vec B$ |
| Entre dos hilos paralelos | el hilo 2 está en el campo del 1 (Ampère): $F = I_2\ell\cdot\dfrac{\mu_0 I_1}{2\pi D}$ | $\dfrac{F}{\ell} = \dfrac{\mu_0 I_1I_2}{2\pi D}$; paralelas se atraen |
| Carga con $\vec v\perp\vec B$ uniforme | la fuerza es centrípeta: $\lvert q\rvert vB = \dfrac{mv^2}{r}$ | $r = \dfrac{mv}{\lvert q\rvert B}$, período $T = \dfrac{2\pi r}{v} = \dfrac{2\pi m}{\lvert q\rvert B}$ |
| Carga con $\vec v$ oblicua | la componente paralela a $\vec B$ no siente fuerza; la perpendicular gira | hélice de paso $p = v_\parallel T$ |
| Trabajo de la fuerza magnética | $dW = \vec F\cdot\vec v\ dt = (q\ \vec v\times\vec B)\cdot\vec v\ dt = 0$ | **nunca** cambia el módulo de la velocidad |

---

### 0.8 Ley 4: Faraday (toda la inducción sale de acá)

$$\mathcal E = -\frac{d\Phi}{dt} \qquad \Phi = \iint_S\vec B\cdot d\vec A$$

El flujo es una integral de superficie sobre cualquier superficie con borde en el circuito. Si el circuito tiene $N$ vueltas, el flujo total es $N$ veces el de una. El **sentido** de la corriente inducida lo da la **ley de Lenz**: se opone al cambio de flujo (si el flujo entrante crece, la corriente genera campo saliente, o sea que circula en sentido antihorario; si decrece, en sentido horario). En la práctica se calcula $\lvert d\Phi/dt\rvert$ y el sentido se saca con Lenz. La corriente es $I = \mathcal E/R$.

El flujo puede cambiar porque cambia $B$, porque cambia el área o porque el circuito se mueve dentro de un campo no uniforme. Cada ejercicio de inducción es uno de estos casos:

| Caso | Flujo | Derivando | Tipo |
|---|---|---|---|
| Bobina quieta con $B(t)$ uniforme | $N\Phi = NA\ B(t)$ | $\mathcal E = NA\ \dfrac{dB}{dt}$ | [8](guia-de-resolucion-6-induccion.md#8-bobina-en-un-campo-que-varía-con-el-tiempo) |
| Espira rectangular junto a un hilo (lado paralelo $c$, de $x_1$ a $x_2$) | franjas de ancho $dx$: $\displaystyle\int_{x_1}^{x_2}\frac{\mu_0 I}{2\pi x}c\ dx = \frac{\mu_0 Ic}{2\pi}\ln\frac{x_2}{x_1}$ | derivar $I(t)$, o $x_1(t)$ y $x_2(t)$ con regla de la cadena | [9](guia-de-resolucion-6-induccion.md#9-espira-junto-a-un-hilo-flujo-con-integral) |
| Barra sobre rieles (separación $\ell$, posición $x$), $B$ uniforme | $\Phi = B\ell x$ | $\mathcal E = B\ell v$ | [10](guia-de-resolucion-6-induccion.md#10-barra-sobre-rieles) |
| Barra sobre rieles con $B(x)$ | $\Phi = \displaystyle\int_0^xB(x')\ \ell\ dx'$ | Teorema fundamental del cálculo: $\mathcal E = B(x)\ \ell v$ | [10](guia-de-resolucion-6-induccion.md#10-barra-sobre-rieles) |
| Barra que gira alrededor de un extremo | barre un sector de área $\tfrac12r_0^2\theta$: $\Phi = \tfrac12Br_0^2\theta$ | $\mathcal E = \tfrac12B\omega r_0^2$ | [12](guia-de-resolucion-6-induccion.md#12-barra-que-gira) |

**Fem de movimiento (misma ley vista desde la barra).** Cuando una barra se mueve **sola**, sin un circuito cerrado, no hay un "área" evidente. Ahí se usa que sobre cada carga de la barra actúa $q\ \vec v\times\vec B$, que hace el papel de un campo eléctrico $\vec v\times\vec B$. La fem es su integral de línea a lo largo de la barra:

$$\mathcal E = \int_{\text{barra}}(\vec v\times\vec B)\cdot d\vec l$$

El extremo hacia el que apunta $\vec v\times\vec B$ queda a **mayor potencial**. Da lo mismo que Faraday (por ejemplo, la barra que gira: $v = \omega r$ y $\displaystyle\int_0^{r_0}B\omega r\ dr = \tfrac12B\omega r_0^2$). Con el campo de un hilo, $B = \dfrac{\mu_0 I}{2\pi r}$, sale $\mathcal E = \dfrac{\mu_0 Iv}{2\pi}\ln\dfrac{d + \ell}{d}$ (tipo [11](guia-de-resolucion-6-induccion.md#11-barra-que-se-mueve-junto-a-un-hilo)).

**Inductancias: Faraday aplicado al propio circuito.** Si el flujo $N\Phi$ que atraviesa una bobina es proporcional a una corriente, la constante de proporcionalidad es una inductancia:

$$N\Phi_{\text{propio}} = LI \qquad N_2\Phi_{2\leftarrow1} = MI_1$$

Y Faraday da directamente la fem autoinducida: $\mathcal E = -\dfrac{d(LI)}{dt} = -L\dfrac{dI}{dt}$.

| Caso | Cuenta (con $B = \mu_0 nI$ de Ampère, $A = \pi R^2$) | Resultado |
|---|---|---|
| L de un solenoide | $N\Phi = N\cdot\mu_0\dfrac N\ell I\cdot A$ | $L = \dfrac{\mu_0 N^2A}{\ell} = \mu_0 n^2A\ell$ |
| M de dos solenoides coaxiales | el campo del **exterior** atraviesa las $N_1$ vueltas del interior, de área $A_1$ (la **menor**) | $M = \dfrac{\mu_0 N_1N_2A_1}{\ell}$ |

**Energía magnética: integrar la potencia.** Para hacer crecer la corriente hay que vencer la fem autoinducida, que exige una potencia $P = \mathcal E I = LI\dfrac{dI}{dt}$. Integrando:

$$U = \int_0^IL\ i\ di = \tfrac12LI^2$$

Reemplazando $L$ y $B$ del solenoide: $\tfrac12\mu_0 n^2A\ell\ I^2 = \dfrac{(\mu_0 nI)^2}{2\mu_0}A\ell = \dfrac{B^2}{2\mu_0}\cdot\text{volumen}$. La energía está repartida en el volumen con densidad $\dfrac{B^2}{2\mu_0}$ (tipo [14](guia-de-resolucion-6-induccion.md#14-solenoide-campo-inductancia-energía-y-longitud)).

---

### 0.9 Ley 5: capacitores

$$q = Cv \qquad U = \int_0^Qv\ dq = \int_0^Q\frac qC\ dq = \frac{Q^2}{2C} = \tfrac12CV^2$$

| Caso | Cómo sale | Resultado |
|---|---|---|
| Energía que entrega una fuente de tensión fija $V$ | $W = \displaystyle\int V\ dq = QV = CV^2$ | el doble de lo que guarda: **la mitad se disipa** en las resistencias, sin importar cuánto valgan |
| Capacitor aislado que se conecta a otros descargados | la carga no tiene a dónde ir: se conserva. Terminan en paralelo, con la misma tensión | $V_f = \dfrac{Q_0}{\sum C}$; energía disipada $=U_{antes} - U_{después}$ |
| Capacitores en paralelo / en serie | misma $v$, se suman las $q$ / misma $q$, se suman las $v$ | $C_{eq} = \sum C_i$ / $\dfrac{1}{C_{eq}} = \sum\dfrac{1}{C_i}$ |
| Capacitor cilíndrico (radios $a < b$, largo $\ell$) | Gauss: $E = \dfrac{\lambda}{2\pi\varepsilon_0 r}$; $\ V = \displaystyle\int_a^bE\ dr = \frac{\lambda}{2\pi\varepsilon_0}\ln\frac ba$; $\ C = \dfrac{\lambda\ell}{V}$ | $C = \dfrac{2\pi\varepsilon_0\ell}{\ln(b/a)}$ |

---

### 0.10 Ley 6: corriente alterna (una sola ecuación compleja)

Las relaciones entre tensión y corriente en cada elemento son:

$$v_R = Ri \qquad v_L = L\frac{di}{dt} \qquad v_C = \frac qC,\ \text{con } i = \frac{dq}{dt}$$

(La de la bobina es Faraday: es la fem autoinducida.)

**El truco: la derivada se convierte en un producto.** Con el generador $v(t) = V_0\ \mathrm{sen}\ (\omega t)$, todas las tensiones y corrientes oscilan a la misma $\omega$. Se escriben como parte imaginaria de exponenciales complejas, $i = I_0e^{j\omega t}$ (en electricidad $j = \sqrt{-1}$, porque $i$ ya es la corriente). Entonces:

$$\frac{di}{dt} = j\omega\ i \qquad q = \int i\ dt = \frac{i}{j\omega}$$

y las tres relaciones quedan como una ley de Ohm con una "resistencia" compleja, la **impedancia**:

$$v_R = R\ i \qquad v_L = (j\omega L)\ i \qquad v_C = \frac{1}{j\omega C}\ i = \left(-\frac{j}{\omega C}\right)i$$

En serie la corriente es la misma y las tensiones se suman:

$$v = \underbrace{\left[R + j\left(\omega L - \frac{1}{\omega C}\right)\right]}_{Z}\ i = \left[R + j(X_L - X_C)\right]i \qquad X_L = \omega L,\ \ X_C = \frac{1}{\omega C}$$

**Todo lo de alterna es leer este número complejo $Z$:**

| Qué | Cómo sale de $Z$ | Resultado |
|---|---|---|
| Relación de amplitudes | módulo: $V_0 = \lvert Z\rvert I_0$ | $Z = \sqrt{R^2 + (X_L - X_C)^2} = \dfrac{V_0}{I_0} = \dfrac{V_{EF}}{I_{EF}}$ |
| Desfasaje | argumento: $v = \lvert Z\rvert e^{j\varphi}i$ | $\tan\varphi = \dfrac{X_L - X_C}{R}$, $\ \cos\varphi = \dfrac RZ$. Si $\varphi > 0$ la tensión adelanta |
| Inductivo o capacitivo | signo de la parte imaginaria | $X_L > X_C$: inductivo (la tensión adelanta). $X_C > X_L$: capacitivo (la corriente adelanta) |
| Resonancia | parte imaginaria nula: $\omega L = \dfrac{1}{\omega C}$ | $\omega_0 = \dfrac{1}{\sqrt{LC}}$. Por debajo de $\omega_0$ domina $X_C$ (capacitivo); por encima, $X_L$ (inductivo) |
| Reactancia con $\omega_0$ como dato | reemplazar $C = 1/(\omega_0^2L)$ | $X_L - X_C = L\ \dfrac{\omega^2 - \omega_0^2}{\omega}$ |
| Tensión en un solo elemento | módulo de su impedancia por $I$ | $V_R = RI$, $\ V_L = X_LI$, $\ V_C = X_CI$ (no se suman como números: se suman como vectores del plano complejo) |

Es el **triángulo de impedancias**: catetos $R$ y $X_L - X_C$, hipotenusa $Z$, ángulo $\varphi$.

**Valores eficaces: un promedio integral.** El valor eficaz es la raíz del valor medio del cuadrado. Los amperímetros y voltímetros miden eficaces; "de pico" o "máximo" es la amplitud.

$$V_{EF}^2 = \frac1T\int_0^TV_0^2\ \mathrm{sen}^2(\omega t)\ dt = \frac{V_0^2}{2} \quad\Rightarrow\quad V_{EF} = \frac{V_0}{\sqrt2}$$

**Potencia activa: otro promedio integral.** Con $v = V_0\ \mathrm{sen}\ (\omega t)$ e $i = I_0\ \mathrm{sen}\ (\omega t - \varphi)$, y usando $\mathrm{sen}\ a\ \mathrm{sen}\ b = \tfrac12[\cos(a - b) - \cos(a + b)]$:

$$P = \frac1T\int_0^Tv\ i\ dt = \frac{V_0I_0}{2}\cdot\frac1T\int_0^T\left[\cos\varphi - \cos(2\omega t - \varphi)\right]dt = \frac{V_0I_0}{2}\cos\varphi = V_{EF}I_{EF}\cos\varphi$$

Como $\cos\varphi = R/Z$ y $V_{EF} = ZI_{EF}$, también $P = I_{EF}^2R$: solo la resistencia consume energía en promedio. Multiplicando los lados del triángulo de impedancias por $I_{EF}^2$ salen las otras dos potencias:

| Potencia | Lado del triángulo × $I_{EF}^2$ | Fórmula | Unidad |
|---|---|---|---|
| Activa | $R$ | $P = I_{EF}^2R = V_{EF}I_{EF}\cos\varphi$ | W |
| Reactiva | $X_L - X_C$ | $Q = I_{EF}^2(X_L - X_C) = V_{EF}I_{EF}\ \mathrm{sen}\ \varphi$ | VAR |
| Aparente | $Z$ | $S = I_{EF}^2Z = V_{EF}I_{EF}$ | VA |

$\cos\varphi$ se llama **factor de potencia**.

**Truco central de casi todos los ejercicios de alterna:** con los datos se obtienen $Z$ y $R$ (o $Z$ y $\varphi$), y de ahí $\lvert X_L - X_C\rvert = \sqrt{Z^2 - R^2} = Z\ \mathrm{sen}\ \varphi$. Lo que diga el enunciado sobre la fase o la resonancia decide el **signo** de $X_L - X_C$.


---

### 0.11 Atajos para el día del parcial

Con estos **10 atajos** se evitan todas las integrales que aparecen en los 11 parciales. Cada uno está deducido en la sección de su ley y en el ejemplo del tipo correspondiente. Las leyes, estos atajos y las constantes, sin deducciones, están juntos en el [formulario](formulario.md).

| # | Atajo | Integral que ahorra | Tipos |
|---|---|---|---|
| 1 | **Tramo recto:** $B = \dfrac{\mu_0 I}{4\pi d}(\mathrm{sen}\ \beta_2 - \mathrm{sen}\ \beta_1)$. Casos particulares: hilo infinito $\dfrac{\mu_0 I}{2\pi d}$, semi-infinito con P frente a su extremo $\dfrac{\mu_0 I}{4\pi d}$, P sobre la prolongación $0$ | Biot-Savart en una recta ([0.5, caso A](#05-ley-1-biot-savart-campo-de-cualquier-cable)) | [2](guia-de-resolucion-5-magnetostatica.md#2-hilos-paralelos-campo-en-un-punto-y-punto-de-campo-nulo), [3](guia-de-resolucion-5-magnetostatica.md#3-fuerza-entre-hilos), [4](guia-de-resolucion-5-magnetostatica.md#4-campo-en-3d-anillo--hilo-y-fuerza-sobre-una-carga), [5](guia-de-resolucion-5-magnetostatica.md#5-espiras-campo-en-el-centro), [6](guia-de-resolucion-5-magnetostatica.md#6-hilo-doblado-biot-savart-por-tramos), [9](guia-de-resolucion-6-induccion.md#9-espira-junto-a-un-hilo-flujo-con-integral), [11](guia-de-resolucion-6-induccion.md#11-barra-que-se-mueve-junto-a-un-hilo) |
| 2 | **Arco centrado en P:** $B = \dfrac{\mu_0 I\theta}{4\pi R}$. Espira circular $\dfrac{\mu_0 I}{2R}$, semicircunferencia $\dfrac{\mu_0 I}{4R}$ | Biot-Savart en un arco ([0.5, caso B](#05-ley-1-biot-savart-campo-de-cualquier-cable)) | [5](guia-de-resolucion-5-magnetostatica.md#5-espiras-campo-en-el-centro), [6](guia-de-resolucion-5-magnetostatica.md#6-hilo-doblado-biot-savart-por-tramos) |
| 3 | **Anillo en su eje:** $B = \dfrac{\mu_0 IR^2}{2(R^2 + z^2)^{3/2}}$ | Biot-Savart con simetría ([0.5, caso C](#05-ley-1-biot-savart-campo-de-cualquier-cable)) | [4](guia-de-resolucion-5-magnetostatica.md#4-campo-en-3d-anillo--hilo-y-fuerza-sobre-una-carga) |
| 4 | **Solenoide:** $B = \mu_0 nI$ | circulación de Ampère ([0.6](#06-ley-2-ampère-atajo-cuando-hay-simetría)) | [13](guia-de-resolucion-6-induccion.md#13-autoinductancia-e-inductancia-mutua-de-solenoides), [14](guia-de-resolucion-6-induccion.md#14-solenoide-campo-inductancia-energía-y-longitud) |
| 5 | **Hilo y logaritmo:** flujo en una espira $\Phi = \dfrac{\mu_0 Ic}{2\pi}\ln\dfrac{x_2}{x_1}$; barra junto al hilo $\mathcal E = \dfrac{\mu_0 Iv}{2\pi}\ln\dfrac{d + \ell}{d}$ | flujo o fem con un campo no uniforme ([0.8](#08-ley-4-faraday-toda-la-inducción-sale-de-acá)) | [9](guia-de-resolucion-6-induccion.md#9-espira-junto-a-un-hilo-flujo-con-integral), [11](guia-de-resolucion-6-induccion.md#11-barra-que-se-mueve-junto-a-un-hilo) |
| 6 | **Barra que gira:** $\mathcal E = \tfrac12B\omega r_0^2$ | $\int(\vec v\times\vec B)\cdot d\vec l$ con $v = \omega r$ ([0.8](#08-ley-4-faraday-toda-la-inducción-sale-de-acá)) | [12](guia-de-resolucion-6-induccion.md#12-barra-que-gira) |
| 7 | **Energía magnética:** $U = \tfrac12LI^2 = \dfrac{B^2}{2\mu_0}\cdot\text{volumen}$ | $\int L\ i\ di$ ([0.8](#08-ley-4-faraday-toda-la-inducción-sale-de-acá)) | [14](guia-de-resolucion-6-induccion.md#14-solenoide-campo-inductancia-energía-y-longitud) |
| 8 | **Energía de un capacitor:** $U = \tfrac12CV^2 = \dfrac{Q^2}{2C}$; la fuente entrega $QV$, así que se disipa la mitad | $\int v\ dq$ ([0.9](#09-ley-5-capacitores)) | [1](guia-de-resolucion-4-capacitores.md#1-capacitores-con-llaves-energía-disipada) |
| 9 | **Eficaces y potencia:** $V_{EF} = \dfrac{V_0}{\sqrt2}$, $\ P = V_{EF}I_{EF}\cos\varphi = I_{EF}^2R$ | promedios en un período ([0.10](#010-ley-6-corriente-alterna-una-sola-ecuación-compleja)) | [15](guia-de-resolucion-7-alterna.md#15-rlc-serie-a-partir-de-mediciones) a [18](guia-de-resolucion-7-alterna.md#18-diagrama-de-fasores-identificar-los-elementos) |
| 10 | **Capacitor cilíndrico:** $C = \dfrac{2\pi\varepsilon_0\ell}{\ln(b/a)}$ | Gauss y $\int E\ dr$ ([0.9](#09-ley-5-capacitores)) | [16](guia-de-resolucion-7-alterna.md#16-rlc-serie-con-la-frecuencia-de-resonancia-como-dato) (apareció una sola vez) |

Los imprescindibles son el **1**, el **2** y el **4**: entre los tres aparecen en casi todos los parciales.

**Lo que no hace falta memorizar** porque sale con álgebra o con una derivada, sin integrar:

| Fórmula | Cómo sale en una línea |
|---|---|
| Fuerza entre hilos $\dfrac F\ell = \dfrac{\mu_0 I_1I_2}{2\pi D}$ | campo del hilo 1 (atajo 1) por $I_2\ell$; paralelas se atraen |
| Fuerza sobre una carga o un cable | $\vec F = q\ \vec v\times\vec B$, $\ \vec F = I\vec\ell\times\vec B$ (la ley misma) |
| Radio y período $r = \dfrac{mv_\perp}{\lvert q\rvert B}$, $T = \dfrac{2\pi m}{\lvert q\rvert B}$; paso $p = v_\parallel T$ | fuerza magnética = fuerza centrípeta $\dfrac{mv^2}{r}$ |
| Barra sobre rieles $\mathcal E = B\ell v$ | derivar $\Phi = B\ell x$ |
| Bobina con $B(t)$: $\mathcal E = NA\dfrac{dB}{dt}$ | derivar $\Phi = NAB(t)$ |
| $L = \mu_0\dfrac{N^2}{\ell}A$, $\ M = \mu_0\dfrac{N_1N_2}{\ell}A_{\text{menor}}$, $\ \mathcal E = -L\dfrac{dI}{dt}$ | $N\Phi = LI$ con el solenoide (atajo 4) |
| Espira rectangular $\dfrac{2\mu_0 I\sqrt{a^2 + b^2}}{\pi ab}$ | sumar 4 lados con el atajo 1 |
| Reparto de carga $V_f = \dfrac{Q_0}{\sum C}$ | la carga se conserva y terminan en paralelo |
| $Z = \sqrt{R^2 + (X_L - X_C)^2}$, $\ X_L = \omega L$, $\ X_C = \dfrac{1}{\omega C}$ | $d/dt\to j\omega$ en $v_L$ y $v_C$, y sumar en serie |
| $\cos\varphi = \dfrac RZ$, $\ \lvert X_L - X_C\rvert = Z\ \mathrm{sen}\ \varphi$ | parte real e imaginaria de $Z$ |
| $\omega_0 = \dfrac{1}{\sqrt{LC}}$ | parte imaginaria de $Z$ igual a 0 |
| $X_L - X_C = L\ \dfrac{\omega^2 - \omega_0^2}{\omega}$ | reemplazar $C = \dfrac{1}{\omega_0^2L}$ |
| $S = V_{EF}I_{EF}$, $\ Q = V_{EF}I_{EF}\ \mathrm{sen}\ \varphi$ | lados del triángulo de impedancias por $I_{EF}^2$ |

**Ojo: a veces piden la demostración.** En [20/11/2015, Ej. 1](2015-11-20-2do-parcial.md#ejercicio-1) piden demostrar el campo de una espira rectangular, y en [09/12/2021, Ej. 2](2021-12-09-1er-recuperatorio-2do-parcial.md#ejercicio-2) piden "justifique la fórmula utilizada" para L y M. Conviene saber deducir al menos los atajos 1, 2 y 4 y la $L$ del solenoide.

---

## Tabla de cobertura

Cada ejercicio de los 12 exámenes, con el tipo de esta guía que lo resuelve. En negrita, los que se usaron como ejemplo.

| Examen | Ej. 1 | Ej. 2 | Ej. 3 | Ej. 4 | Ej. 5 |
|---|---|---|---|---|---|
| [Simulacro](simulacro-2do-parcial.md) | 3 + 2 | **8** | 14 | 5 | **17** |
| [20/11/2015](2015-11-20-2do-parcial.md) | 5 | 6 | **12** | 15 | — |
| [03/12/2020](2020-12-03-2do-parcial.md) | 2 | 5 | **10** | 6 | **15** |
| [19/02/2021](2021-02-19-2do-recuperatorio-2do-parcial.md) | 6 | **4** | **9** | 17 | **19** |
| [25/11/2021](2021-11-25-2do-parcial.md) | 2 + 9 | **5** | **7** | **16** | — |
| [09/12/2021](2021-12-09-1er-recuperatorio-2do-parcial.md) | **2** | **13** | 4 | 15 + 17 | — |
| [18/02/2022](2022-02-18-2do-recuperatorio-2do-parcial.md) | 5 | 7 | 11 | 13 | 16 |
| [28/11/2024](2024-11-28-2do-parcial.md) | 1 | 2 | **14** | 17 | — |
| [12/12/2024](2024-12-12-1er-recuperatorio-2do-parcial.md) | **1** | **6** | 16 | **11** | — |
| [27/11/2025](2025-11-27-2do-parcial-tema-2.md) | 6 | **3** | 10 | **18** | — |
| [26/11/2026](2026-11-26-2do-parcial.md) | **20** | 6 | 10 | 15 | — |
| [10/12/2026](2026-12-10-1er-recuperatorio-2do-parcial.md) | 20 | 12 | 2 | — | — |

**Lo que más se repite** (aparece en casi todos los exámenes): un ejercicio de hilos o espiras (tipos 2-6), uno de inducción (8-12) y uno de RLC serie (15-17). Desde 2024 se suma uno de capacitores: con llaves (1) o dentro de un circuito con resistencias (20).

Volver al [índice de parciales](README.md).
