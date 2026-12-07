# 🎤 Mock Examen Oral — Simulacros

> Cómo usar: cronometrá **máx. 20 min por simulacro**. Respondé en voz alta, sin mirar.
> Después compará con la "guía de respuesta". El profe arranca con un disparador y **tira del hilo según lo que respondas** — por eso cada simulacro incluye las追问s probables.
> ⭐ = anunciado textualmente por el profe en la lámina de evaluación.

---

## Simulacro 1 — La montañita ⭐

**Disparador**: *"Explicame la montañita en tus palabras."*

Guía de respuesta (2-3 min):
- Empezamos con texto crudo: caracteres sin sentido.
- Subida = análisis: escaneo (léxico, qué palabras usó), parseo (sintaxis, qué estructura forman), llegamos a la cúpula = AST: ya entendimos qué quiso programar.
- Ahí bifurco: intérprete tree-walk ejecuta el árbol desde acá; compilador sigue bajando: emite una IR (bytecode) cada vez más cerca de la máquina, y la VM lo ejecuta.
- Transversal: cada etapa es una traducción y la regla de oro es no perder el significado.

Posibles seguimientos:
1. *¿Dónde queda el análisis semántico en ese dibujo?* → entre parseo y ejecución; pasadas extra sobre el AST; no es front ni back exactamente: middle-end si optimiza.
2. *¿gcc recorre toda la montañita?* → no: se queda en emisión (compila, no ejecuta). CPython: baja hasta bytecode y ejecuta en VM. tsc: transpila (lenguaje→lenguaje, sin ejecutar). Markdown: puro intérprete.
3. *¿Por qué la bajada se llama "más bajo nivel" si el AST es un árbol y el bytecode lineal?* → nivel = cercanía a lo que entiende la máquina, no complejidad estructural. El AST está más cerca de la intención del programador.
4. *¿Qué pasa si corto el intérprete a la mitad?* → no me queda nada en mano (IR acoplada); si corto un compilador, me queda un chunk/IR desacoplada.

---

## Simulacro 2 — Parejas ⭐

**Disparador**: *"Compará y explicame: compilador vs intérprete."*
Luego: *"¿Y esto lo hace a Python 'no interpretado'?"*

Puntos a tocar: técnico vs coloquial; CPython compila + interpreta (mismo comando); "lenguaje compilado/interpretado" no existe — hay implementaciones con o sin fase de compilación; no hay que un compilador sea más rápido per se; distinguir lenguaje de implementación ("Python es conciso" vs "CPython es rápido").

**Disparador**: *"Statements vs expresiones."*
Seguimientos probables:
- *¿Asignación, expresión o statement?* → Depende del lenguaje: Lox/C = expresión (efecto + valor, permite `x = y = 2`); Python = statement (walrus como excepción reciente).
- *¿Entonces por qué necesitamos expression statements?* → funciones/oraciones que producen efectos donde me da igual el valor; el `;` promociona.
- *¿Y por qué `1+2+3;` no imprime en el REPL?* → statement: SE 0, valor descartado (OP_POP en ploxb).
- *¿Qué se pierde con los expression statements?* → idempotencia/pureza: no sé si llamar dos veces hace lo mismo (efectos secundarios, mutabilidad).

**Disparador**: *"AST vs bytecode."*
Seguimientos:
- *Ambos son IRs — ¿qué otras conocés?* → código máquina, assembly, CFG, SSA, three-address code (mencionadas como extra).
- *¿Por cuál me conviene optimizar?* → bytecode/IR más baja da instrucciones concretas; AST da estructura — la regla: optimizar en el nivel de abstracción más ALTO da más impacto (matar código ahí evita compilarlo entero).
- *¿El usuario sabe cuál uso?* → no: implementación escondida; mismo Lox, mismo output (regla de oro).

---

## Simulacro 3 — Las tres esferas y closures ⭐

**Disparador**: *"¿Qué es el léxico, la sintaxis y la semántica de un lenguaje?"*
Vincular con Chomsky (regular / libre de contexto) y con scanner/parser/interpreter. Mencionar: token = lexema + tipo (+ literal); maximal munch; precedencia/asociatividad como problema sintáctico; truthiness y orden de evaluación como problemas semánticos.

**Disparador**: *"¿Qué es el scope, los bindings, los entornos y cómo funcionan los closures?"*
Guía: binding = par nombre-valor; entorno = estructura de datos (dict + enclosing, árbol); scope = conjunto estático de bindings, región léxica (no necesito ejecutar); closure = función captura el entorno de la DECLARACIÓN, y la invocación lo usa de enclosing del entorno nuevo.
Seguimientos:
1. *¿Por qué en la declaración y no en la invocación?* → scope léxico; ejemplo de las dos opciones (printx con x declarada después); "no quiero depender del runtime".
2. *¿Shadowing pisa la variable?* → no: nueva variable, mismo nombre; la vieja sigue viva, inaccesible desde ese scope.
3. *¿Dónde está el bug del closure en plox y cómo se arregla?* → entorno global mutable capturado por referencia → se vuelve dinámico; arreglo: Resolver, distancias.
4. *¿Rust o Python cómo lo manejan?* → Rust captura el binding específico (nombre+valor); Python captura el nombre y resuelve al último momento.
5. *¿Y eso en bytecode cómo se hace?* → upvalues (capturar antes del OP_RETURN), closures como objetos de runtime sobre Functions del pool, call frames.

---

## Simulacro 4 — Halting ⭐

**Disparador**: *"¿Qué es el halting problem?"*
Contalo como historia de 3 actos: oráculo H(programa, entrada) que nunca falla → D(fn): si H dice que termina, entro en bucle; si no, retorno → ¿qué hace D(D)? → cualquier respuesta contradice a H → paradoja → H es imposible de construir.
Seguimientos:
1. *¿Qué problema resolvió esto del mundo real?* → Entscheidungsproblem de Hilbert: no existe procedimiento mecánico universal que decida validez/solucionabilidad. Conectarlo con Gödel (incompletitud: verdad ≠ demostrabilidad) y con Church (λ-cálculo, equivalencia, tesis Church-Turing — por qué es "tesis": ata informal a formal).
2. *¿Y esto qué tiene que ver con la materia?* → teorema de Rice: no puedo saber el significado sin ejecutar → por eso el análisis semántico no ejecuta, por eso las optimizaciones solo tocan lo trivial, por eso los linters son heurísticas. Ejemplo Lox: `if (False) print(x)` — eso lo veo; pero `secretamente entra en bucle infinito` no.
3. *¿P vs NP entonces?* → pregunta de complejidad (¿fácil o difícil?), posterior a la de computabilidad (¿se puede?). El halting es NP-Hard: resolver P vs NP no lo vuelve resoluble.
4. *¿Un lenguaje es Turing-completo cuándo?* → cuando puede simular una TM (reducción). ¿Qué le faltaba a nuestra calculadora con estado? → control de flujo (moverme según estado).

---

## Simulacro 5 — "¿Por qué no…?" ⭐

**Disparador**: *"¿Por qué no puedo ejecutar código en el análisis semántico?"*
Guía completa (esta es casi una respuesta de 5 min para encadenar todo):
- El análisis semántico es previa al runtime: paso sobre el AST SIN control de flujo ni efectos.
- Para obtener el valor de `a + b` tendría que ejecutar el programa entero, y no tengo garantías: ¿termina? (halting), ¿mutó el estado entre medias?, ¿efectos observables?
- Gödel/Rice: a cierta expresividad no puedo extraer significado estático de programas arbitrarios.
- Lo que SÍ hago: cosas garantizadas — tipos en lenguajes estáticos, variables sin usar, constant folding (`2+3`→5: determinístico, sin efectos), resolución de scopes (distancia de saltos).
- Diseño: el Resolver NO se guarda el entorno real (eso implicaría ejecutar `sum(1,2)`), solo información estructural estática.
- Trade-off: todo lo que resuelvo acá es ahorro de runtime (misma filosofía que locales vs globales en ploxb).

Seguimientos: ¿por qué no lo resuelve el parser? (estructura ≠ significado) · ¿por qué el global queda dinámico? (flexible/maleable, lo quiere el runtime) · ¿y en ploxb? (globales late-bound; locales y saltos backpatcheados resueltos al compilar).

---

## Simulacro 6 — Diseño de lenguajes (probable si el oral se desvía a "decisiones")

Preguntas posibles y respuestas núcleo:
1. *¿Qué cosas le agregarían a Lox y dónde tocarían?* → operador de potencia: scanner (¿nuevo token?), parser (¿precedencia entre `*` y unarias?), interpreter (¿float `2 ** 0.5`?) o compiler (¿nueva instrucción o desugar a multiplicaciones?). Demostrá que sabés recorrer las fases.
2. *¿Print statement o función?* → statement es decisión de Lox; lo usual = librería estándar. Trade-off: simple pedagógico vs extensible.
3. *¿Sintaxis C-like o LISP-like?* → LISP: gramática trivial, homoiconicidad, macros; C-like: legibilidad, pero necesito parser con precedencia. "Different things look different", consistencia = código idiomático.
4. *¿Asignación expresión? ¿Y `var x` sin inicializar? ¿Tipos?* → todo son decisiones con trade-offs; lo importante es **especificar** (huecos = comportamiento dependiente de implementación = candidatos a bug entre plox/ploxb).
5. *¿for con variables globales?* → en plox/ploxb el `for` introduce su propio scope/bloque (el `var i` vive solo ahí) — shadowing + entorno anidado; en ploxb los slots locales del bloque.
6. *¿Cómo agregamos POO sobre lo que tenemos?* → closures ya capturan estado (una función con entorno es un objeto minimalista); clases = factory de instancias + métodos como funciones con `this` en el entorno; herencia = encadenar entornos (¡como enclosing!). Mencionar capítulos 12-13 de Crafting Interpreters.

---

## Simulacro 7 — Bytecode y VM (si el oral va por la parte de compilación)

1. *¿Qué es un chunk y por qué el pool de constantes?* — instrucciones de tamaño fijo/chico; los valores van aparte y se referencian por índice.
2. *¿Stack effect de `print 2+2;`?* — expresión +1, `OP_PRINT` −1 → neto 0. ¿Y de `x = 2;`? — SET deja el valor (+1) y el statement popea (−1) → neto 0.
3. *¿Por qué OP_JUMP_IF_FALSE hace peek y no pop?* — la condición queda en la pila para que la compile el cuerpo… el branch lo popea; así ambos caminos (then/else) balancean. [Ojo: explicalo vos — si dudás, decí el principio: cada camino de un statement debe dejar el stack como lo encontró.]
4. *¿Cómo sabés el offset de un salto con single-pass?* — backpatching (placeholder + 2 bytes + volver a escribir).
5. *¿Por qué call frames?* — un solo stack, múltiples funciones → posiciones relativas al tope de la llamada; OP_RETURN restaura.
6. *¿Problema de los closures en bytecode?* — locals mueren en OP_RETURN y la ventana del frame no ve lo anterior → upvalues (capturar refer vivas antes de desapilar).
7. *¿Cómo medirías si tu VM está rápida?* — benchmarks (hyperfine) por faceta, cProfile/line_profiler, dispatch table vs match, confirmar correctitud + sin regresiones. (Esto es método, no dato: demostralo).
8. *¿Lox en Lox?* — bootstrapping: como gcc en C; necesito una primera semilla.

---

## Simulacro 8 — Computabilidad e historia (la otra mitad del cronograma)

1. *¿La Analytical Engine era una computadora?* — tenía procesador, memoria, control de flujo, I/O: Turing-completa en diseño, 100 años antes del concepto; pero nunca se construyó (por eso las ideas se re-canonizan en los 30s). Lovelace = software: manipular símbolos con reglas = automatizar cualquier información.
2. *¿De Boole a la CPU en 4 pasos?* — Boole (lógica → álgebra, 1854) → Shannon (álgebra → circuitos, 1937) → compuertas (XOR+AND = half adder; latch = flip-flop = memoria con reloj) → combinar = ALU + memoria + control = computadora.
3. *¿Por qué binario y no ternario?* — no es límite físico: dos valores es lo mínimo que distingue estados (corriente/no). La manifestación es indiferente (vapor, electricidad): lo importante es la estructura lógica.
4. *¿Qué es una TM?* — cinta + cabezal + tabla de reglas sobre símbolo actual; minimaliza las acciones del "computador" humano (leer/escribir 1 símbolo, moverse, decidir). Modelo preciso de algoritmo.
5. *Tesis Church-Turing, ¿por qué tesis y no teorema?* — ata una noción informal ("efectivamente calculable") a un formalismo; no se demuestra, se argumenta (y todos los modelos independientes llegan al mismo poder).
6. *LISP en este relato* — el cálculo lambda de Church vive en LISP: sin estado, funciones puras; y la equivalencia con imperativo la muestra que ambos son Turing-completos.
7. *Gödel en 1 frase* — todo sistema consistente y suficientemente expresivo es incompleto: hay verdades no demostrables dentro del sistema. (La frase autorreferencial "no puedo demostrarme".)
8. *Rice en 1 frase* — propiedades semánticas no triviales de programas son indecidibles (sin ejecutar, no te aseguro lo que significa).

---

## Cómo saber si estás listo ✅

- [ ] Contás la montañita en 2 minutos sin trabarte, incluyendo dónde caen plox y ploxb.
- [ ] Explicás el bug de closures en 3 actos (qué debería, qué imprime, por qué) + el arreglo con distancias.
- [ ] Contás el halting como historia (H → D → D(D)) y lo conectás con Hilbert, Gödel, Rice y el Resolver.
- [ ] Hacés la tabla Chomsky↔autómatas↔fases de memoria y decís un ejemplo Lox por fila.
- [ ] Respondés cualquier "por qué" con trade-off + ejemplo, no con "porque así está hecho".
- [ ] Usás el vocabulario preciso (binding, late-bound, stack effect, backpatching, homoiconicidad…) sin definirlo cada vez.
- [ ] Sabés decir "no lo sé, pero lo razonaría así…" — en un oral de conceptos, razonar en voz alta vale más que adivinar.
