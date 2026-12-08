# 🎬 Los Dos Videos del Oral — The Art of Code + Demystifying Python's Internals

> Formato del examen: *"se toman preguntas de 2 videos a elección, hablar de lo que más te llamó la atención y de qué te pareció"*.
> Mis elecciones: **The Art of Code** (Dylan Beattie, `youtu.be/6avJHaC3C2U`) y **Demystifying Python's Internals** (Sebastiaan Zeeff, PyCon US 2022).
> Este archivo: resumen de cada uno, anclas para hablar, y cómo se diferencian + cómo conectarlos con la materia.

---

## 1. 🎨 The Art of Code — Dylan Beattie

**Qué es**: una charla *humanista y filosófica* sobre **por qué programamos y si el código puede ser arte**. Nada de optimizaciones ni benchmarks: es un recorrido por la programación como forma de expresión cultural. (Dato: Beattie es también el creador del lenguaje **Rockstar** — aparece en la charla.)

### Estructura / temas que toca

1. **La pregunta central**: *"¿Es el código arte?"*. Arranca desde lo personal: el primer contacto con una computadora, programar de pibe como juego, y si esa chispa se pierde con los años de trabajo "profesional".
2. **Conway's Game of Life**: reglas diminutas → comportamiento emergente, gloriders, infinita complejidad de un puñado de líneas. El ejemplo de que **un programa puede generar belleza sin que nadie la dibuje**.
   - ⭐ Conexión de oro con el curso: el Juego de la Vida es **Turing-completo** — el profe lo cita textualmente en la lámina "(Accidentalmente) Turing-Completo" (*"jugar dentro del juego de la vida"*).
3. **`10 PRINT chr$(28.5*rnd(-s))`**: el one-liner del Commodore 64 que genera un laberinto infinito. Famoso por "el programa más hermoso jamás escrito": una sola línea, resultado infinito e impredecible. (🆚 con Lox: una línea puede ser statement o expresión — qué elijas *es* diseño, y el diseño tiene estética.)
4. **La demoscene (70s-90s)**: grupos de hackers haciendo intros musicales/gráficas con restricciones absurdas (¿un FPS entero en 96 KB? sí). 💡 **La restricción como motor creativo**: para meter un mundo en 64 KB hay que *entender la máquina a fondo* — exactamente el objetivo de la materia ("dejar de ver la máquina como caja negra mágica").
5. **Lenguajes esotéricos (esolangs)**: Brainfuck, Malbolge, INTERCAL… lenguajes diseñados como **chiste/obra**, no como herramienta. 💡 Sirven para hablar de *diseño de lenguajes*: el léxico, la sintaxis y la semántica de Lox fueron **decisiones**, igual que los esolangs toman las suyas (solo que con otro norte). Conecta con la clase de LISP: *"LISP no tiene sintaxis"* — la gramática también es una elección estética.
6. **Rockstar** (su lenguaje): código que se lee como letra de rock (`take it to the limit`, `if your love is real`). Argumento: la **legibilidad es una propiedad de diseño** del lenguaje — "different things look different", consistencia, convenciones (la clase de escaneo).
7. **FizzBuzz como banda de rock**: su banda toca FizzBuzz como canción. 💡 Programa-perFORMANCE: el código ejecutándose es la obra. Muy citable en el oral.
8. **Cierre**: el código es arte cuando **expresa a quien lo escribió** — la conversación entre programador y máquina (y entre programador y lector). 💎 Es literalmente lo que el profe busca: *"mi mejor manera de ver que entendieron la materia es verlos dialogar con lo que programaron"* (y por eso **prohíbe LLMs**: porque el TP es la obra, no el output).

### Anclas para hablar ("lo que más me llamó la atención") — elegí 3

- **La demoscene y las restricciones**: "me voló la cabeza que el ingenio nace de la limitación — con 64 KB no hay lugar para capas de abstracción; es el mismo espíritu de por qué en la materia pasamos de un AST (cómodo) a un bytecode compacto (eficiente)".
- **El Game of Life**: "un sistema con 4 reglas es Turing-completo: me re-visitó la lámina de '(accidentalmente) Turing-completo' — la universalidad no necesita diseño, a veces emerge".
- **Rockstar / esolangs**: "diseñar un lenguaje ES una decisión estética — si hasta el print de Lox es statement por elección del diseñador, los lenguajes son obras con estilo; el código idiomático vs el código contra las convenciones, que dijimos en escaneo, es una discusión de gusto tanto como de ingeniería".

### ⚠️ Cómo NO venderlo

No intentes hacerla de técnica/pureza matemática (no habla de caches ni SIMD). Su fuerza: **el porqué**. Si te preguntan "¿y eso qué tiene que ver con la materia?", la respuesta: la materia es *cómo* entiende la máquina; esta charla es *por qué vale la pena saberlo*: la magia solo es disfrutable si entendés el truco.

---

## 2. 🐍 Demystifying Python's Internals — Sebastiaan Zeeff (PyCon US 2022)

**Qué es**: una charla *práctica* — 💎 subtítulo: *"Diving into CPython by implementing a pipe operator"*. Agrega un operador inventado **`|>`** (pipe: `1 |> double` = `double(1)`, encadenable) **a CPython mismo** (fork "pypethon"), tocando TODA la cadena de la montañita de un lenguaje productivo, archivo por archivo del repo real.

### El recorrido (espejo perfecto de la materia)


<img width="1239" height="425" alt="image" src="https://github.com/user-attachments/assets/a1d6212f-42b6-4fea-98a4-0a02427d26b4" />


/


**Parte I — del código al AST:**

| Paso del video | Archivo de CPython | Equivalente en plox (nuestra materia) |
|---|---|---|
| Agregar el token `|>` | `Grammar/Tokens` → `make regen-token` | Scanner / TokenType (¡los tokens son el vocabulario!) |
| Agregar regla a la gramática | `Grammar/python.gram` — **PEG parser** | Las reglas BNF de Parser.py |
| Definir el nodo de AST nuevo | `Parser/Python.asdl` → enum `operator = Add \| Sub \| ... \| CallPipe` | Expr.py (`BinaryExpr`) |
| Regenerar parser y compilar | `make regen-pegen` | editar el recursive descent |


<img width="1197" height="505" alt="image" src="https://github.com/user-attachments/assets/22a3cceb-40d1-45e7-8ae4-8c5d09ac2a7d" />


<img width="1189" height="665" alt="image" src="https://github.com/user-attachments/assets/1c1c0a4e-e434-4cf5-a60b-2e7861dc2527" />


/

Detalles buenos para citar:
- La regla PEG: `pipe: | pipe '|>' sum | sum` — y lo *no trivial*: **dónde enganchar la nueva regla en la jerarquía** (la puso entre `shift_expr` y `sum` para heredar la precedencia correcta). 💡 Es EXACTAMENTE nuestra discusión de precedencia/asociatividad: en CPython, agregar un operador es decidir su altitud en la pila de reglas.
- PEG = Parsing Expression Grammar: otro miembro de la familia de estrategias de parseo del tema extra (LL, LR, Pratt, recursive descent...). Nota: CPython pre-3.9 usaba un parser LR hand-written y migró a **PEG** justamente para poder extender la gramática así.
- La *grammar action* `_Py_BinOp(a, CallPipe, b, EXTRA)`: "de un match a un nodo de AST".

**Parte II — del AST a la ejecución ("where the magic happens"):**


<img width="1193" height="482" alt="image" src="https://github.com/user-attachments/assets/b919dc5f-521c-41c6-9a8e-bf2f874d81b6" />




Cierre y detalles finales:
- Compilan CPython modificado y corren: `1 |> double |> double |> double |> double` → `16`. (Con chiste xkcd-303 de "todos los problemas se arreglan recompilando el intérprete".)
- 🧩 **Addendum sobre `.pyc`**: como cambió el set de opcodes, los bytecode cache viejos quedan inválidos → hay que subir el **MAGIC_NUMBER** (`Lib/importlib/_bootstrap_external.py`) que versiona el bytecode. 💡 Joya para el oral: demuestra que el chunk/bytecode es una **IR desacoplada y serializada en disco** — justo lo que dijimos del compilador vs el tree-walk (el AST de plox vive en memoria y muere con él; el bytecode de CPython sobrevive, y por eso hay que *versionarlo*).

### Anclas para hablar — elegí 3

- **"Es el ejercicio del TP hecho en CPython"**: agregar un operador a un lenguaje real = tocar scanner, gramática, AST, opcode, VM — las mismas cinco paradas que hicimos en plox/ploxb, pero en un lenguaje productivo y en C. (El profe usa de ejemplo de mejora "agregar un operador de potencia" en las issues de plox: es LA misma mecánica.)
- **La `ceval.c`**: "me fascinó ver que el corazón de Python es lo mismo que construimos nosotros: un loop que lee opcodes y opera sobre una value stack. 💎 *No hay magia* — lo comprobé en el código del lenguaje que más uso".
- **El MAGIC_NUMBER**: "una detalle que me explotó la cabeza: los .pyc guardan bytecode compilado; si cambiás un opcode, rompen todos los caches — la IR es tan independiente del fuente que necesita *propia versionación*. Eso es lo que ploxb hace en miniatura."


<img width="1031" height="390" alt="image" src="https://github.com/user-attachments/assets/bbc7235d-b9a2-49bb-9138-42f804f71535" />

<img width="1378" height="662" alt="image" src="https://github.com/user-attachments/assets/d6e8c2ef-db57-4369-abaa-25677836fa60" />


/


/


---

## 3. ⚖️ Cómo se diferencian (y por qué son buen duo)

| | 🎨 The Art of Code | 🐍 Demystifying CPython |
|---|---|---|
| **Pregunta que responde** | ¿**Por qué** programamos? ¿Es el código arte? | ¿**Cómo** funciona por dentro un lenguaje productivo? |
| **Tono** | Humanista, histórico, casi poético | Técnico, hands-on, archivo por archivo |
| **Objeto de estudio** | Obras: Game of Life, demoscene, 10 PRINT, esolangs, Rockstar, FizzBuzz-rock | CPython: gramática PEG, AST, opcodes, ceval.c |
| **Código en pantalla** | snippets simbólicos (una línea de BASIC) | diffs reales de un fork de CPython |
| **Qué te deja** | la **motivación**: entender la máquina es lo que vuelve al código expresivo | la **mecánica**: las fases de la montañita existen de verdad en producción |
| **Eje de la materia** | computabilidad + diseño de lenguajes (Turing-completitud emergente, decisiones de gramática) | interpretación/compilación (pipeline AST→bytecode→VM) |

**El discurso-duo para el oral** (60 segundos): *"Elegí dos videos complementarios a propósito: The Art of Code me recordó por qué elegí esta materia — programar como algo expresivo, donde hasta un autómata de 4 reglas es Turing-completo; y Demystifying Python me mostró el engranaje: agregar un operador a CPython es recorrer la montañita entera — token, gramática, AST, opcode, evaluación — la misma ruta de plox a ploxb, en el lenguaje real. Juntos cierran el círculo del objetivo de la materia: la máquina deja de ser una caja negra y pasa a ser un instrumento."*

## 4. Preguntas-probables del profe sobre los videos + respuestas

1. *"¿Qué relación tiene la charla de Beattie con lo que vimos?"* → Game of Life = "(accidentalmente) Turing-completo" (lámina literal del cronograma); demoscene/64KB = el valor de conocer el modelo (máquina de estados ↔ autómata ↔ restricción); esolangs/Rockstar = las esferas léxico/sintaxis/semántica SON decisiones de diseño (clase de escaneo: "¿cuáles son mis nortes en el diseño del lenguaje?").
2. *"¿Y lo de Python?"* → CPython = la montañita de la lámina de ejemplos: escaneo → parseo (PEG) → AST → IR (bytecode) → VM (ceval.c) → ejecución; y su VM es nuestro patrón `while True + switch` + value stack + **stack effects** (¡devuelven −1 para BINARY_PIPE_CALL igual que OP_ADD!). Bonus: el MAGIC_NUMBER muestra IR desacoplada (contraste con el AST de plox que muere en memoria).
3. *"¿Qué harías distinto en Lox ante un operador nuevo?"* → Recorrer fases como en el video: scanner ¿token nuevo? (`|>` o palabra), gramática ¿dónde en la precedencia?, AST nodo nuevo, interpreter un case nuevo / compiler un OpCode nuevo con su stack effect. (Igual que la issue de "operador de potencia".)
4. *"¿Te pareció convincente que el código sea arte?"* → Dá tu opinión genuina, pero anclala a la materia: la **implementación** es escondida e intercambiable (ingeniería); el **programa** del usuario es expresión (arte). La regla de oro protege el significado; el arte está en elegir cuál significado expresar. Y citale lo del TP: sin entender cómo funciona la máquina, "hacer código" es solo pedirle resultados a un oráculo — contra lo que la materia pelea (💎 *"No hay atajos"*).
5. *"¿Qué es un PEG parser y por qué CPython lo usa?"* → Parsing Expression Grammar: reglas ordenadas con elección prioritaria (la primera que matchea gana), backtracking implícito; reemplazó al parser hand-written LR de CPython 3.8 porque la gramática declarativa hace más fácil **agregar/modified reglas** (como `pipe` en el video) — y cada línea de la gramática define un nivel de precedencia, como nuestra gramática desambiguada de Lox.

## 5. 🧠 Mnemotécnico del dúo

- **Art = el ALMA (por qué), CPython = el MOTOR (cómo)**. Si te trabás: "Beattie me devolvió la curiosidad; Zeeff me dio el destornillador".
- **Zeeff = 5 puertas**: Tokens → Gramática → AST → Opcode → ceval. Contalas con los dedos. (Y una extra: MAGIC_NUMBER/.pyc.)
