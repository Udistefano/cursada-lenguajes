# 🟣 Computabilidad — Temas 14, 15 y 16 (resumen extenso y claro)

> Los temas "morados" del curso: **¿Cómo se llega a una computadora?** (14), **Intro a Computabilidad** (15) y **Juntando Todo** (16).
> Este archivo explica, uno por uno: computabilidad, Entscheidungsproblem, Turing y Church, halting problem, teorema de Rice y Turing-completitud.
> Leyenda: 🧠 mnemotécnico · ⚠️ distinción fina · 💎 frase para citar en el oral

---

## 0. La pregunta que abre los tres temas

Hasta el tema 13 construimos Lox de arriba para abajo (léxico → sintaxis → semántica → bytecode). Los temas morados hacen el camino inverso y preguntan:

💎 *"¿Qué es una computadora y cuáles son sus límites? ¿Hay algún problema que ninguna computadora va a poder resolver jamás?"*

Y la tesis cultural del curso: 💎 *"La computación no se inventa: se **descubre**, como la matemática. La computadora no es un invento tradicional con una línea 'A se inspiró en B'; es un límite inherente a cualquier sistema suficientemente poderoso. No va a llegar el día en que alguien invente una computadora que pueda hacer 'más' que lo que ya se puede hacer."*

---

## 1. La cadena histórica (Tema 14) — cómo se llega a una computadora

No es linealidad: son **islas que convergen** en el mismo constructo.

| Año | Quién | Qué aporta |
|---|---|---|
| 1822 | **Babbage** | Difference Engine: calculadora mecánica de tablas. ⚠️ NO es computadora: un propósito, un dominio, un algoritmo mecanizado |
| 1837 | **Babbage** | **Analytical Engine**: procesador (unidad aritmética), memoria (1000 números de 40 dígitos ¡decimales!), control de flujo (saltos, bucles, condicionales), I/O (tarjetas perforadas + impresora). 💎 *"Una computadora Turing-completa, 100 años antes de que exista la idea"* — nunca construida |
| 1843 | **Lovelace** | Primer programa (imaginario): números de Bernoulli. El salto conceptual: 💎 *"Al manipular símbolos mediante reglas precisas es posible automatizar el procesamiento de **cualquier tipo** de información"* — pensamiento simbólico, no solo aritmética |
| 1854 | **Boole** | **Álgebra booleana**: los silogismos se escriben como fórmulas (`S·M = S`). Dos valores (1/0) + operadores → infinitas combinaciones |
| 1937 | **Shannon** | La relación que faltaba: lo abstracto (1/0) **se materializa en circuitos** — cable con/sin corriente. Compuertas lógicas. 💎 *"Nadie la trazó por casi 100 años"* |

De ahí, con bloques: compuertas + reloj + latch (un OR que se llama a sí mismo) = **flip-flop** = memoria que retiene estado presente y afecta el futuro; sumador de 1 bit = XOR + AND (carry); combinar = ALU, memoria, control → **computadora**.

💎 *"Si tenés un 1 y un 0 y formas de combinarlos, ya tenés compuertas lógicas; y si tenés compuertas lógicas, tenés una computadora"* — la manifestación física es indiferente: electricidad, vapor, piedras, lápiz y papel.

**Las 3 ramas de la teoría de la computación** (para ubicarse):

| Rama | Pregunta |
|---|---|
| **Lenguajes formales y autómatas** | Definir formalmente los modelos computacionales y sus atributos (la base de todo) |
| **Computabilidad** | ¿La solución **existe**? ¿Se puede resolver el problema, aunque sea con tiempo/memoria infinitos? |
| **Complejidad computacional** | De los resolubles, ¿cuáles son **fáciles** y cuáles **difíciles**? (P vs NP — todavía abierto) |

⚠️ Orden lógico: primero necesitás un modelo formal de computación; recién después podés preguntar qué es resoluble; y recién después, qué tan difícil.

---

## 2. Computabilidad — qué es, exactamente

**Computabilidad** = la rama que estudia **qué problemas tienen solución algorítmica y cuáles no**, sin importar el tiempo ni la memoria. Modeliza la computación en sí: reduce a cuáles son las instrucciones más básicas que hay que seguir para resolver un problema.

🧠 Pregunta guía: *"¿Se puede?"* (no "¿qué tan rápido?").

### El problema que motivó todo: ecuaciones diofánticas

- **Diofanto** (~250 d.C.): ecuaciones donde se buscan soluciones enteras.
- `X² + Y² = Z²` → infinitas soluciones (3,4,5). Fácil: pruebo candidatos.
- `X³ + Y³ = Z³` → **no tiene solución** (demostrado).
- **Último teorema de Fermat** (1637): `Xⁿ + Yⁿ = Zⁿ` no tiene soluciones para n > 2. ⚠️ Fermat **nunca lo demostró**: era una **conjetura** (algo supuesto), no un teorema (algo cierto). Se demostró en 1995, 350 años después.

### ⚠️ La distinción clave: solucionabilidad vs decidibilidad

| | Solucionabilidad | Decidibilidad |
|---|---|---|
| **Qué pide** | Un algoritmo que **encuentre** la solución (o None) | Un algoritmo que **solo diga sí/no**: ¿tiene solución? |
| **Para `X²+Y²=Z²`** | devolver (3,4,5) | devolver True |
| **Para `X³+Y³=Z³`** | devolver None | devolver False |
| **Para Fermat general** | devolver n,x,y,z o None | devolver True/False |

Los algoritmos de *solucionabilidad* son fáciles de escribir (fuerza bruta: bucles infinitos anidados buscando) — la pregunta es **si terminan alguna vez**. Los de *decidibilidad* son los difíciles: exigen saber la respuesta **sin** buscar en el infinito.

💎 *"Probar que esta ecuación no tiene soluciones es más difícil (e interesante) que encontrar una solución."*

---

## 3. Entscheidungsproblem — el problema de la decisión

**Pronunciación**: "ENT-shai-dungs-pro-blem" (alemán: "problema de la decisión").

### De dónde sale

1. **Hilbert, 1900**: propone el problema para **cualquier** ecuación diofántica: *"Idear un proceso que, en un número finito de operaciones, determine si la ecuación es resoluble en números enteros"*. Está buscando un **algoritmo** (palabra que no se usaba en su época) — uno de **decidibilidad**, no de solucionabilidad.
2. **Crisis fundacional**: la matemática se creía **consistente** (todo lo que produce el sistema es verdadero — sin contradicciones) y **completa** (todo lo verdadero es producto del sistema). **Russell, 1902**: "el conjunto de todos los conjuntos" no se resuelve dentro del sistema → el globo se pincha.
3. **Programa de Hilbert (1928)**: refundar la matemática — consistente, completa y también **decidible**: 💎 *"We must know, we shall know"*. Si el sistema produce solo verdades y contiene todas las verdades, debería existir un **procedimiento mecánico universal** que distinga lo solucionable de lo irresoluble.

🧠 El Entscheidungsproblem = *"¿existe un oráculo universal que decida preguntas sobre fórmulas/problemas, sin resolverlos?"*

### Gödel lo pincha primero (1931) — incompletitud

- Gödel construye (por numeración/aritmetización) la afirmación: *"Esta afirmación no puede demostrarse dentro de este sistema"*.
- Si el sistema la demostrara → contradicción (un sistema consistente no puede tenerla). Si no la demuestra → es **verdadera pero indemostrable** dentro del sistema.
- **Teorema**: todo sistema consistente y suficientemente expresivo (que contenga aritmética básica) es **incompleto**. 💎 *"No existen las fundaciones que buscaba Hilbert — y vale para todos los tipos de sistemas."*
- ⚠️ Consecuencia que separa dos ideas que creíamos pegadas: **"es cierto" ≠ "puedo demostrar que es cierto"**. Sobre Fermat se abren 3 posibilidades: cierto y demostrable / falso y demostrable / **cierto e indemostrable**.
- 💎 Bonus: Fermat se demostró 350 años después — pero la conclusión sigue: *"no podríamos haber encontrado un algoritmo que determine su solucionabilidad sin trabajar el problema genuinamente. La solución queda desacoplada de su obtención."*

⚠️ Ojo: Gödel mata **dos de las tres** patas de Hilbert (consistencia+completitud). La tercera —la **decidibilidad**— es el Entscheidungsproblem puro, y lo matan Turing y Church en 1936.

---

## 4. Turing y Church — dos caminos al mismo destino

Para resolver el Entscheidungsproblem hacen falta **modelos formales de "procedimiento mecánico"**. Aparecen dos, en paralelo, meses uno del otro, sin saber del otro:

### Alonzo Church — el cálculo lambda (1936)

- *"An Unsolvable Problem of Elementary Number Theory"*.
- Encare **puro/declarativo**: la computación como **funciones** — cajas negras entrada→salida, **sin memoria ni estado**. `λx.x+x`.
- Base de la programación funcional y de LISP (tema 9).

### Alan Turing — la máquina de Turing (1936)

- *"On Computable Numbers, with an Application to the Entscheidungsproblem"*.
- En su época "computador" era **una ocupación**: una persona siguiendo reglas fijas para calcular. Turing se pregunta: 💎 *"¿cuáles son las acciones MÁS elementales que hace un humano al calcular?"* → reduce a dos:
  1. **Leer/escribir** un símbolo (con uno solo basta).
  2. **Decidir** el paso siguiente según el símbolo actual (+ estado interno).
- Reemplaza al humano por una **máquina** que solo pueda hacer eso: una **cinta** infinita procesada de a un símbolo, una **configuración** (tabla de reglas: "si ves un 1, escribí 0 y movete a la derecha"), y arrancar.
- ⚠️ La TM es a la vez: un **modelo preciso de la definición de algoritmo** (cualquier algoritmo es reducible a acciones de TM) y un **objeto manipulable** (la podés codificar como datos — clave para el halting problem).

### Tesis Church-Turing

Demostraron que ambos modelos son **equivalentes en potencia** (todo procedimiento de uno se realiza en el otro, y varios modelos más coinciden). Conclusión conjunta:

> 💎 *"Todo proceso que pueda considerarse **efectivamente calculable** (realizable por un procedimiento mecánico, finito y bien definido) puede ser realizado por una máquina de Turing o, equivalentemente, expresado en el cálculo lambda. Es decir, es un proceso efectivamente **computable**."*

⚠️ **¿Por qué es una *tesis* y no un teorema?** Porque ata una noción **informal** ("efectivamente calculable" = lo que se puede hacer con lápiz y papel) a sistemas **formales** (TM, λ). No se demuestra: se argumenta, y la evidencia es que **todos** los modelos razonables que se propusieron después resultaron equivalentes. 💎 *"Turing y Church unificaron la noción de 'cálculo' humano y 'computación' mecánica — con el mismo límite."*

---

## 5. El Halting Problem — la demostración (contala como historia)

### El planteo

Turing pasa el Entscheidungsproblem al dominio de máquinas. La pregunta reducida:

> 💎 *"¿Existe una máquina H tal que, dada cualquier máquina P y cualquier entrada i, decida si P(i) termina su ejecución o corre para siempre?"*

Si ese oráculo existiera, el Entscheidungsproblem estaría resuelto (podría decidir, en general, propiedades de programas).

### La prueba por absurdo (3 actos)

1. **Supongo H**: un oráculo que **nunca se equivoca** y no ejecuta nada — *predice*. `H(P, i)` → True si termina, False si loop infinito.
   ```python
   def does_halt(programa, entrada):
       # caja negra: no sabemos cómo funciona por dentro
       if ???:  return True
       else:    return False
   ```
2. **Construyo D, la máquina contradictoria**: D recibe un programa, lo pasa por H, y hace **exactamente lo contrario**:
   ```python
   def does_halt_inverse(fn):
       if does_halt(fn, fn):     # ¿H dice que fn(fn) termina?
           while True: pass      #   → entonces YO looppeo
       else:
           return                #   → entonces YO termino
   ```
3. **¿Qué pasa con D(D)?** — D aplicado a sí mismo:
   - Si H predice "D(D) termina" → D entra en bucle infinito → **H mintió**.
   - Si H predice "D(D) looppea" → D retorna → **H mintió otra vez**.
   - Toda respuesta posible equivoca a H ⇒ **H no puede existir**. 💎 *"H, el oráculo que nunca falla, es una máquina imposible de construir."*

### Qué clausura

- El Halting problem de Turing **y** el Entscheidungsproblem de Hilbert: *"el algoritmo universal que nos dice si un programa concluye o no es imposible de armar"*.
- ⚠️ No es un límite de ingeniería ni "todavía no": es **inherente al modelo**, y vale para todo lenguaje (porque todo lenguaje Turing-completo es equivalente a una TM).
- 🧠 La técnica es **autoaplicación/diagonalización**: la misma que la paradoja de Russell (el conjunto de todos los conjuntos) y el truco de Gödel (la frase que habla de sí misma). Tres veces la misma jugada en tres campos.
- 💎 Conclusión del curso: *"No hay atajos. Para resolver problemas hay que trabajarlos. No hay manera de construir un oráculo que me diga de antemano el resultado de un cómputo."*

---

## 6. Teorema de Rice (1951) — la generalización que toca nuestra materia

### El enunciado

> 💎 *"Las **propiedades semánticas no triviales** de un programa son **indecidibles**."* O de otra forma: **dado un programa, sin ejecutarlo, no te puedo asegurar lo que significa.**

Desglose:
- **Propiedad semántica** = algo sobre el *comportamiento* del programa (¿termina?, ¿imprime tal cosa?, ¿es un virus?, ¿tiene bugs?), no sobre su forma (contar líneas sí se puede — eso es sintaxis, no semántica).
- **No trivial** = que no sea "siempre sí" o "siempre no".
- El halting problem es **un caso particular** ("¿termina?" es una propiedad semántica).

### Por qué le importa a la materia (la conexión que vale oro en el oral)

💎 *"Es por eso que no podíamos hacer ejecuciones arbitrarias previas al runtime"*:

- **Análisis semántico**: el Resolver se guarda *"a cuántos saltos está la variable"*, no su valor real. No puedo evaluar `a + b` porque no sé si termina (halting) ni qué significa sin ejecutar (Rice).
- **Optimizaciones**: solo toco lo **garantizado** — `2+3 → 5` (determinístico, sin efectos) — nunca lo general (`a+b`). Constant folding con variables = ejecutar = indecidible.
- 🆚 Si Rice fuera falso: sabríamos si un programa looppea; detectaríamos virus sin heurísticas; resolveríamos **todos los bugs** (un bug ES una propiedad semántica) → "programa perfecto". No existe.
- 💎 La paradoja hermosa: *"Ninguna computadora puede predecir su propio comportamiento — solo hace lo que le pedimos. Pero nosotros no sabemos qué hizo hasta que no la ejecutamos."*

### Y después del límite teórico: complejidad

- La TM responde "¿se puede, con memoria infinita y todo el tiempo del mundo?". En la vida real no tenemos ni una ni otra → **complejidad computacional**: de los resolubles, ¿cuáles son fáciles? Palabra clave: **tractabilidad** ("manejabilidad").
- Clases: **P** (se resuelve en tiempo polinomial), **NP** (se *verifica* en tiempo polinomial), **NP-Hard** (más difícil que NP).
- ⚠️ El halting problem es **NP-Hard**: 💎 *"Incluso si respondemos el gran debate P vs NP, este tipo de problemas nos sigue quedando fuera de lo computable."* Complejidad es un límite *práctico*; computabilidad es el límite *teórico*, y el teórico no se mueve con ingenio.

---

## 7. Turing-completo — qué es y cómo se demuestra

### Definición

Un sistema es **Turing-completo** (o **computacionalmente universal**) si **puede computar toda función computable** — si puede simular una máquina de Turing.

💎 *"Es lo que nos nivela todo: no existe decir que C funciona para más cosas que Python. A lo sumo será más o menos eficiente, pero todo lo que puede hacer uno, lo puede hacer el otro."*

### Cómo se prueba: por reducción

💎 *"La manera más fácil de ver si un sistema es Turing-completo es **simular otro sistema Turing-completo** dentro de él."*

- Si logro correr Python en C → C es al menos tan poderoso como Python.
- Si logro correr Python en Lox → Lox es al menos tan poderoso que Python.
- Si logro simular una TM en mi sistema → mi sistema es universal.

### El caso Lox (lo hicimos en clase)

Con calculadora + variables (asignación, referencias, comparación) teníamos un **DSL con memoria** — faltaba:

1. ✔ Leer/escribir/comparar al menos 2 valores → variables y operadores.
2. ✔ Memoria arbitraria → cadenas concatenables hasta el infinito.
3. ✖ **Moverme según el estado actual** → **control de flujo** (saltos condicionales, bucles).

Al agregar `if`/`while` → **Lox pasa a ser un lenguaje de programación con todas las letras**: Turing-completo. Y por heredar la universalidad, hereda también **sus límites**: en Lox tampoco puedo decidir el halting problem de un programa Lox.

### "(Accidentalmente) Turing-completo"

Con **pocas cosas** ya cruzás el umbral: leer/escribir pocos símbolos + decidir a dónde saltar + repetir. Con codificar lógica booleana, alcanza. Ejemplos del curso:

- El **juego de la vida** (¡y también aparece en *The Art of Code*!): 4 reglas de celdas → universal.
- **Minecraft dentro de Minecraft**, máquinas de Turing **en PowerPoint**, programar en lenguajes no pensados para programar.
- 💎 *"El salto de fe importante: sí, estos sistemas, con tiempo y dedicación, pueden hacer todo lo que una PC puede hacer — desde sumar números hasta jugar Tetris."*

🧠 Regla práctica: *"¿Puedo simular una TM acá adentro? Si sí → es universal, con todo lo bueno (poder) y lo malo (indecidibilidad) que eso trae."*

---

## 8. Juntando Todo (Tema 16) — el isomorfismo que cierra la materia

### Lenguajes formales

Un **lenguaje formal** = la abstracción pura: un **alfabeto** (conjunto finito de símbolos), una **gramática** (reglas de combinación) y las **cadenas válidas** que forman el lenguaje. Sin significado atado (ej: emails — alfabeto teclado, gramática `palabra@palabra.com`, cadenas = emails válidos).

### La escalera de modelos

| Modelo | Memoria | Poder |
|---|---|---|
| **Autómata finito** | Constante (solo sé dónde estoy parado — el "botón") | Léxico |
| **Autómata de pila** | LIFO (recuerdo símbolos: los `(` abiertos) | Sintaxis |
| **Máquina de Turing** | Ilimitada (acceso a todo) | Semántica |

### La tabla final (aprenderla de memoria)

| Fase | Pregunta | Lenguaje (Chomsky) | Autómata | ¿Decidible? | Complejidad |
|---|---|---|---|---|---|
| **Léxico** (scanner) | ¿Palabras válidas? | **Regular** | Finito | ✔ | Lineal |
| **Sintaxis** (parser) | ¿Programa sintácticamente válido? | **Libre de contexto** | De pila | ✔ | Polinomial |
| **Semántica** (runtime) | ¿Programa semánticamente correcto? | **Recursivamente enumerable** | Turing | ✖ **Indecidible** | Ni P ni NP |

Por qué cada escalón necesita más memoria:
- Scanner: carácter por carácter, ¿el estado nuevo es válido? → autómata finito (estados de aceptación/rechazo).
- Parser: `sum(1, sum(2,3))` — hay que acordarse cuántos `(` leí, y el finito solo sabe dónde está parado → pila.
- Runtime: memoria ilimitada → TM.

### La síntesis (frase de cierre del curso)

💎 *"Este isomorfismo tan marcado entre los niveles de las gramáticas (lingüística) y los modelos computacionales (otro campo entero) refuerza la idea original: **la computación es una universalidad que se descubre, no que se inventa**."*

Bonus — la analogía **problemas ↔ lenguajes**: `es_primo(157)` = ¿la cadena "157" pertenece al lenguaje de los primos? 💎 *"Conocer las herramientas con las que armamos lenguajes sirve para encarar problemas: ¿me alcanza una máquina de estados? ¿necesito memoria compleja? No siempre hay que resolver todo con la herramienta más expresiva."*

🧠 El cierre poético: Lox, Python y C son todos Turing-completos ⇒ todos pueden computar lo mismo ⇒ todos chocan contra el mismo techo (halting). La diferencia entre lenguajes es ergonomía y eficiencia, **nunca poder**.

---

## 9. Mini-scripts de 60 segundos (para el oral)

**"¿Qué es computabilidad?"**
> "La rama de la teoría de la computación que pregunta si un problema tiene solución algorítmica —no qué tan rápido, sino si se puede. Para eso primero hace falta un modelo formal de computación; Turing lo dio con su máquina: cualquier algoritmo es reducible a leer/escribir símbolos y decidir pasos. Y la respuesta dura es que hay problemas que NO tienen algoritmo: el halting problem es el ejemplo canónico."

**"¿Qué es el Entscheidungsproblem?"**
> "El problema que planteó Hilbert: ¿existe un procedimiento mecánico universal que decida si una afirmación —por caso, una ecuación diofántica— es resoluble o no? Gödel ya había mostrado que ningún sistema es consistente y completo a la vez; Turing cerró la tercera pata: ese procedimiento no puede existir, y lo demostró con el halting problem."

**"¿Qué son Turing y Church?"**
> "Dos modelos formales de computación, inventados en paralelo en 1936: la máquina de Turing —cinta, símbolos, estados— y el cálculo lambda de Church —funciones puras, sin estado—. Demostraron que son equivalentes en potencia, y la tesis Church-Turing dice que todo lo 'efectivamente calculable' cae en esos modelos. Es tesis, no teorema, porque ata una noción informal a sistemas formales. De ahí salen las dos ramas de la programación: imperativa (Turing) y funcional (Church, LISP)."

**"¿Qué es el halting problem?"**
> "La pregunta: ¿existe una máquina H que decida, para cualquier programa y entrada, si termina o looppea? Turing prueba por absurdo que no: supongo H, construyo D que pregunta H(P,P) y hace lo contrario. Si D corre sobre sí misma, cualquier predicción de H la equivoca. Conclusión: no existe oráculo universal del comportamiento de programas."

**"¿Qué es el teorema de Rice?"**
> "Generaliza el halting: toda propiedad semántica no trivial de un programa es indecidible — sin ejecutar, no te puedo asegurar lo que significa. Es la razón teórica por la que el análisis semántico no ejecuta código y las optimizaciones solo tocan lo garantizado: `2+3` sí, `a+b` no."

**"¿Qué es Turing-completo?"**
> "Un sistema que puede simular una máquina de Turing — puede computar toda función computable. Se prueba por reducción: simulo un sistema ya universal dentro del mío. Lox lo es desde que agregamos control de flujo: variables daban memoria y comparación, faltaban los saltos condicionales. Y serlo nivela todo: C, Python y Lox pueden lo mismo; cambia la eficiencia, no el poder — ni el techo, porque con la universalidad viene la indecidibilidad."

---

## 10. Errores típicos a no cometer ⚠️

1. Confundir **solucionabilidad** con **decidibilidad** — son las dos preguntas distintas de Hilbert.
2. Decir que Gödel resolvió el Entscheidungsproblem — Gödel mata consistencia+completitud; **Turing** mata decidibilidad.
3. Llamar "teorema" a la tesis Church-Turing — es tesis (informal↔formal).
4. Creer que el halting es "difícil" — no es difícil: es **imposible**, en principio, para todo programa.
5. Decir que NP-Hard = "no computable" — el halting es NP-Hard **y** indecidible; P vs NP no lo arregla.
6. Pensar que Turing-completo = "poderoso/mejor" — es un **umbral**, no una carrera: arriba del umbral todos pueden lo mismo.
7. Olvidar que la semántica es indecidible *en general*: los casos particulares (mi programa concreto) sí se pueden decidir ejecutándolo — lo que no existe es el algoritmo universal.

---

## 11. Notas de borde (detalles de las láminas que conviene tener)

1. **Los dos programitas de TM de la clase** — tras definir la TM, el profe muestra en acción (video `youtu.be/E3keLeMwfHY` y el playground `turingmachine.io`) dos ejemplos mínimos: **incrementar un número binario** (cinta `1011` → `1100`) y **escribir 0s y 1s infinitamente**. Útiles como ejemplo oral: *"con un alfabeto de DOS símbolos y una tabla de reglas ya se puede computar cualquier cosa — y hasta un programa tan simple como 'looppear' ya muestra el lado indecidible: saber si el tuyo hace eso es el halting problem"*.

2. **¿Lovelace/Babbage cuentan como "el comienzo de la computación"?** — pregunta retórica de la lámina, sin respuesta oficial, pero la postura defendible es doble: **conceptualmente sí** (máquina universal + programa + pensamiento simbólico, ~100 años antes del formalismo), **causalmente no** (la Analytical Engine nunca se construyó, sus ideas no tuvieron seguimiento, y se re-canonizan recién en los 1930s). Sirve para mostrar que entendés la diferencia entre *descubrir* una verdad y *fundar* una tradición — coherente con la tesis "la computación se descubre, no se inventa".

3. **"Modelos arriba de modelos" = la meta-tesis del curso** — 💎 *"Es un camino infinito: abstracciones trabajando arriba de abstracciones, y todo con conceptos que nacen hace miles de años. Cada granito de arena es un '¿y si esto lo represento de esta otra manera?'"*. Es el hilo que ata TODO: Boole representa lógica como álgebra → Shannon la representa como circuitos → Lox se representa como tokens → AST → bytecode → CPython bytecode → código máquina. Cada fase de la montañita es una re-representación del MISMO significado. Si te piden "conectá los temas morados con el resto de la materia", esta es la frase puente.

4. **La Analytical Engine era decimal — y eso importa** — 1000 números de **40 dígitos decimales** (no binarios). El binarismo de Boole/Shannon no es obligatorio, es *conveniente*: dos valores es lo mínimo que distingue estados (y eléctrico: corriente/no corriente). Refuerza 💎 *"si tenés un 1 y un 0 y formas de combinarlos, ya tenés una computadora"* — pero al revés también: podés tener una computadora universal en base 10 (vapor mediante). La manifestación es indiferente; lo que importa es la **estructura lógica**.

