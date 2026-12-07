# 📄 Chuleta — Repaso Exprés (la noche anterior)

## La frase-paraguas
💎 *"Cerrar la brecha entre cómo nosotros comprendemos el programa escrito y cómo lo comprende la máquina."* Todo lo demás es una consecuencia.

## Las 4 comparaciones madre

| A | vs | B | La diferencia |
|---|---|---|---|
| Compilador | | Intérprete | **Técnicas**, no identidades. Compilar = emitir código en otro lenguaje. CPython interpreta PERO compila a bytecode. No hay "lenguajes compilados/interpretados" |
| Expresión | | Statement | Produce **valor** vs produce **efecto**. `x = 5` es expresión EN LOX (por C); statement en Python. Expression stmt = expr + `;` (descarta valor, queda efecto) |
| AST | | Bytecode | IR comprensible/portable/poco optimizable vs IR lineal/densa/optimizable/VM-dependiente. Serialización: clases → 2 arrays (bytes + constants) |
| Scope | | Entorno | Estático y léxico (regla del lenguaje, se lee sin ejecutar) vs estructura de datos dinámica (dict con enclosing). El bug de closures = usar el segundo como si fuera el primero |

## La Regla de Oro
Preservar el **significado** = comportamiento observable (input, output, efectos, errores, hasta `2.0` vs `2`). Un programa → un significado. Muchos programas → mismo significado (⇒ optimizar es legal). Implementación = escondida e intercambiable. UB documentado permitido; no documentado = error de diseño. Ejemplo: 256 args plox✓/ploxb✗ = hueco de especificación → documentar como comportamiento no garantizado.

## La montañita (recitar)
```
texto → [escaneo: léxico] → tokens → [parseo: sintaxis] → AST → [análisis semántico]
   → bifurcación: tree-walk (interpreto el árbol) | compilar a bytecode/asm → [ejecución: semántica]
```
Front-end (entiende) · Middle-end (optimiza) · Back-end (emite). Cada etapa = traducción.

## Tres esferas ↔ Chomsky ↔ autómatas ← PREGUNTA FINAL PROBABLE

| Nivel | Gramática | Máquina | Decidible | Fase |
|---|---|---|---|---|
| Léxico | Regular | Finito (memoria constante) | ✔ lineal | Scanner |
| Sintaxis | Libre de contexto | De pila (LIFO) | ✔ polinomial | Parser |
| Semántica | Rec. enumerable | Turing (memoria ilimitada) | ✖ | Interpreter/VM |

*"La computación se descubre, no se inventa."*

## Datos duros para soltar con naturalidad

- **Maximal munch**: `var truemanshow` → el identificador gana, no `true`.
- **Lookahead**: leer sin consumir; menos lookahead = escaneo más simple (diseño: `and` vs `&&`).
- **Precedencia** (menor→mayor): `== !=` → `< <= > >=` → `+ -` → `* /` → unarias → primarias. Asociatividad izq→der, excepto unarias (der→izq).
- **Recursive descent**: regla=función, `|`=if, `*`=loop, autorllamado=recursión. Evitar **left recursion** (stack overflow).
- **for** = syntactic sugar de while → solo Parser, no Interpreter.
- **`!número`** funciona (truthiness); **`-cadena`** y **`"a" > "b"`** fallan (definiciones de Lox, no de Python).
- **Closures (plox)**: capturo el entorno en la DECLARACIÓN (scope léxico). `function_env = Env(enclosing=self.closure_env)`.
- **El bug**: global mutable capturado por referencia → segundo `showA()` imprime "block". Arreglo: **Resolver** (análisis semántico) guarda solo la **distancia** (cuántos saltos). Global queda dinámico a propósito.
- **No es runtime**: análisis semántico no ejecuta (no sé si `a+b` termina — Rice/halting). Sí: tipos, variables sin usar, constant folding, resolución de scopes.
- **Chunk** = bytes + pool de constantes. Instrucción = OpCode + operandos (índices al pool).
- **Stack effect**: expresión +1, statement 0. `OP_ADD` −1. Prints no agrandan la pila. `x = "b";` → `OP_SET_GLOBAL + OP_POP`.
- **Globales** late-bound (VM: `globals` dict, `OP_DEFINE/GET/SET_GLOBAL`); **locales** resueltas al compilar (`OP_GET/SET_LOCAL<slot>`, "stack falso" del compilador).
- **Backpatching** para saltos de `if` (single-pass: emito placeholder, escribo el offset cuando sé el destino; 2 bytes). `OP_LOOP` para while (no hace falta: guardo la posición de arriba).
- **Call frames**: un solo stack de la VM → posiciones RELATIVAS al tope de la llamada. `OP_RETURN` desapila y restaura.
- **Upvalues** (idea de Lua): variables locales EXTERNAS que una función usa; se capturan antes del OP_RETURN. Closure = Function cruda del pool + upvalues (runtime).
- **LISP**: todo es S-expression; sin statements (todo devuelve valor); quote/eval; homoiconicidad (código=AST=lista); macros = nueva sintaxis; evaluador meta-circular (Norvig: ~150 líneas); Racket: DSLs.
- **Optimizaciones**: primero perfilar (cuello de botella, benchmarks sin regresiones). Constant folding / strength reduction / unrolling / inlining / DCE / hoisting. Optimizar en el nivel de abstracción MÁS ALTO. Nunca cambiar la semántica. El orden importa.
- **Halting**: H oráculo → D = lo contrario de H(P,P) → ¿D(D)? → contradicción → no existe tal método (decisión). Gödel: consistencia + completitud imposibles. Hilbert: Entscheidungsproblem. Church-Turing: tesis (informal↔formal), equivalencia TM ↔ λ-cálculo.
- **Rice**: propiedades semánticas no triviales indecidibles → por eso los linters/testeos son heurísticas y las optimizaciones solo tocan lo trivial.
- **UB**: C variable sin inicializar = comportamiento no definido DOCUMENTADO (y candidato a optimizar). Python dicts: antes no garantizado, después especificado.
- **Babbage/Lovelace**: Analytical Engine (1837) = arquitectura moderna 100 años antes (processor, memoria, control de flujo, I/O). Lovelace: primer programa, pensamiento simbólico.
- **Boole** 1854 (lógica=álgebra) → **Shannon** 1937 (álgebra=circuitos) → compuertas → half-adder → flip-flop (memoria) → computadora. Electricidad = un medio más: podría ser vapor.
- **Bootstrapping**: gcc en C: 1° C en assembly → v1 en C → compila v2+. Lo mismo: Lox en Lox.

## Mnemotécnicos 🧠

- **Montañita** = "primero entiendo (subo: léxico→sintaxis→semántica), después traduzco (bajo: IR→asm→metal)".
- **Scope = estático** (S con s de script escrito); **Entorno = dinámico** (E con e de execution).
- **Closure = cámara fotográfica**: toma la FOTO del entorno en la DECLARACIÓN, no en la invocación.
- **Chunk** = "chank": un bocado de bytecode + su guarnición de constantes.
- **Backpatching** = "parche a posteriori": dejo `0xFF 0xFF` y vuelvo a coser.
- **LL / LR**: primero el análisis (Left-to-right, Leftmost derivation) vs el armado. LL = top-down (nuestro recursive descent), LR = bottom-up.
- **Chomsky 0-3**: mientras más libre la gramática, más poderosa la máquina, menos decidible.
- **Halting**: H → D → D(D) → boom. Contalo como un chiste de tres actos.

## Las preguntas "por qué" favoritas del profe

1. **¿Por qué no "Python es interpretado"?** → describe una técnica de una implementación, no una propiedad del lenguaje.
2. **¿Por qué el parser es más difícil que el scanner?** → la gramática léxica es regular; la sintáctica es libre de contexto (recursión + memoria).
3. **¿Por qué `x = y = 2` funciona en Lox y en Python no?** → asignación = expresión (efecto + valor), heredado de C.
4. **¿Por qué el closure captura en la declaración?** → scope léxico/estático: quiero saber qué referencia cada nombre leyendo el código.
5. **¿Por qué no ejecuto cosas en el análisis semántico?** → halting/Rice: no tengo garantía de terminación ni de significado sin ejecutar.
6. **¿Por qué backpatching?** → single-pass: cuando emito el salto todavía no conozco su destino.
7. **¿Por qué call frames (posición relativa)?** → un solo stack en la VM; una función no controla desde qué profundidad la llaman.
8. **¿Por qué NO captureo todas las variables locales?** → solo unos pocos casos (recursión, funciones anidadas) lo necesitan; generalizarlo enlentecería funciones, que queremos lo más rápido posible.
9. **¿Por qué toda pasada de la materia es un while True + switch?** → reconocimiento de patrones: escaneo, parseo, ejecución, VM. "No hay magia".
10. **¿Por qué la montañita termina en Chomsky?** → el isomorfismo gramática↔autómata cierra el círculo: las fases del compilador son niveles de la jerarquía de Chomsky.
