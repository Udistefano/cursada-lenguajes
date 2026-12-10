# 📝 Quiz del Oral — 70 preguntas multiple choice

> Cubre lo que el profe puede tomar: montañita, regla de oro, escaneo, parseo, estado, closures, análisis semántico, LISP, bytecode/VM, optimizaciones y computabilidad.
> **No mires el final**: las respuestas (con explicación corta) están al último.
> Marcá tu respuesta y anotá cuántas acertás; las que falles van directo al `resumen-completo.md`.

---

## Compiladores, intérpretes y la montañita (1-6)

**1.** "Python es interpretado, C es compilado". Según la materia, esta frase…
- A) es correcta: son propiedades de cada lenguaje
- B) es incorrecta: compilar/interpretar son técnicas de una implementación, no identidades del lenguaje
- C) es correcta solo si hablamos de CPython y gcc
- D) es indecidible según el teorema de Rice

**2.** Coloquialmente, un "compilador" es lo que…
- A) ejecuta el código línea por línea
- B) traduce el código pero no lo ejecuta
- C) traduce y ejecuta en un solo paso
- D) optimiza un binario ya generado

**3.** CPython "interpreta" Python, pero internamente…
- A) nunca traduce: evalúa el texto crudo
- B) compila a bytecode y ejecuta ese bytecode en una VM
- C) compila directo a código máquina
- D) delega la ejecución a la JVM

**4.** La Regla de Oro de toda implementación dice que…
- A) el programa debe correr lo más rápido posible
- B) el AST debe preservarse hasta la ejecución
- C) siempre hay que preservar el significado original del programa
- D) un compilador debe ser intercambiable por un intérprete

**5.** ¿Cuál de estos NO forma parte del "significado" de un programa (según la definición del curso)?
- A) El output y los efectos secundarios
- B) Los errores que termina lanzando
- C) Los nombres de las variables y la estructura interna del código
- D) El comportamiento ante cada input

**6.** gcc, CPython, tsc y Markdown, ordenados por qué hacen con el programa del usuario:
- A) los cuatro ejecutan; solo cambia la velocidad
- B) gcc emite sin ejecutar; CPython emite y ejecuta; tsc transpila sin ejecutar; Markdown interpreta en runtime
- C) todos emiten código en otro lenguaje antes de ejecutar
- D) gcc y CPython ejecutan; tsc y Markdown no

## Escaneo y léxico (7-9)

**7.** Un token es…
- A) lo mismo que un lexema
- B) la secuencia más pequeña de caracteres, sin metadata
- C) un lexema + su tipo (+ el valor literal si aplica)
- D) una palabra reservada del lenguaje

**8.** En el scanner, el *lookahead* consiste en…
- A) consumir el próximo caracter para avanzar más rápido
- B) mirar el próximo caracter sin consumirlo, y consumir solo cuando sé qué token armo
- C) retroceder un caracter ante un error
- D) leer el programa completo antes de tokenizar

**9.** Si el scanner lee `var truemanshow`, por *maximal munch* debe producir…
- A) `VAR`, `TRUE`, identificador `manshow`
- B) `VAR`, identificador `truemanshow`
- C) `VAR`, keyword `true`, keyword `man`, identificador `show`
- D) error léxico: dos keywords pegadas

## Chomsky, gramáticas y AST (10-12)

**10.** Según la jerarquía de Chomsky aplicada a la materia: el léxico es un lenguaje ___ y la sintaxis uno ___
- A) libre de contexto / regular
- B) regular / libre de contexto
- C) recursivamente enumerable / regular
- D) regular / recursivamente enumerable

**11.** Que la sintaxis requiera recursión y memoria (ej: contar anidación en `1+(2*(3+1)))` implica que…
- A) el parser será más difícil que el scanner
- B) el scanner necesita un árbol de sintaxis
- C) hace falta una máquina de Turing para parsear
- D) la gramática léxica es libre de contexto

**12.** BNF (Backus-Naur Form) nació formalizando el lenguaje…
- A) Fortran
- B) LISP
- C) ALGOL
- D) C

## Parseo (13-17)

**13.** Con la gramática DESAMBIGUADA del curso, `6 / 3 - 1` parsea a…
- A) `6 / (3 - 1)`
- B) `(6 / 3) - 1`
- C) ambiguo: depende del parser
- D) error sintáctico

**14.** La asociatividad de las expresiones unarias (`!`, `-`) en Lox es…
- A) de izquierda a derecha
- B) de derecha a izquierda
- C) no tiene: los unarios no se asocian
- D) depende de la precedencia del operando

**15.** ¿Por qué evitamos reglas left-recursive como `factor → factor ("/"|"*") unary | unary`?
- A) porque son gramaticalmente inválidas
- B) porque la función `factor()` que se llama a sí misma sin corte produce stack overflow en recursive descent
- C) porque romperían el maximal munch
- D) porque CPython las prohíbe

**16.** Para el compilador (ploxb), el parsing se hace con…
- A) recursive descent sobre las reglas productivas
- B) un Pratt parser basado en una tabla declarativa de precedencias
- C) un autómata finito sobre los caracteres
- D) LR(1) con mesa generada

**17.** Según las notas de estrategias de parseo: un parser que necesita más lookahead…
- A) hace un parseo más barato
- B) es más costoso — es lo mismo que decir que más backtracking encarece el parseo
- C) no puede manejar expresiones anidadas
- D) requiere máquina de Turing

## Expresiones, statements y estado (18-24)

**18.** En Lox, `x = y = 2` deja a ambas en 2 porque…
- A) el parser desdobla la asignación en dos statements
- B) las asignaciones son EXPRESIONES que resuelven al valor nuevo (heredado de C), y se resuelven de derecha a izquierda
- C) las asignaciones son statements, como en Python
- D) el intérprete re-ejecuta la línea dos veces

**19.** Una expresión seguida de `;` (expression statement)…
- A) es un error sintáctico en Lox
- B) se evalúa por sus efectos y su valor se descarta (OP_POP / SE 0)
- C) se imprime por pantalla
- D) promociona la expresión a función

**20.** Que `print` sea statement es…
- A) una ley universal de los lenguajes
- B) una decisión de Lox: lo usual es que print sea una función de la librería estándar
- C) consecuencia de Turing-completitud
- D) un bug histórico de LISP

**21.** El entorno (Environment) de plox es…
- A) una lista plana de variables globales
- B) una tabla de bindings con puntero al entorno enclosing: un árbol
- C) el stack de la VM
- D) sinónimo de scope

**22.** Que el scope de Lox sea LÉXICO y ESTÁTICO significa…
- A) que se resuelve en runtime según quién llamó a la función
- B) que se puede determinar leyendo el código escrito, sin ejecutar
- C) que todas las variables son globales
- D) que no existe shadowing posible

**23.** Con `var n = 1; { var n = 2; }` y un `print n;` después del bloque…
- A) imprime 2: la declaración interna pisa la externa
- B) imprime 1: adentro hay shadowing — se crea una variable nueva, la vieja sobrevive al salir del bloque
- C) error: no se puede redeclarar
- D) imprime nil: la externa fue destruida

**24.** En Common Lisp, a diferencia de Lox…
- A) las funciones no son ciudadanos de primera clase
- B) variables y funciones conviven en el mismo entorno
- C) variables y funciones viven en entornos separados y el mismo nombre resuelve según el uso
- D) no existen las funciones anónimas

## Closures, funciones y el bug (25-29)

**25.** El entorno de una INVOCACIÓN de función se instancia…
- A) en la declaración, y se reusa en cada llamada
- B) en la llamada, con el closure (entorno capturado en la declaración) como enclosing
- C) en la llamada, con el entorno global como enclosing
- D) en la llamada, con el entorno del invocador como enclosing

**26.** El bug de `closure-bug.lox` (showA imprime "global" y luego "block") ocurre porque…
- A) la función capturó el entorno mutable por referencia y se le modificó en runtime: scope dinámico disfrazado de léxico
- B) el scanner comió la keyword `var`
- C) el `return` no restauraba el stack
- D) Lox tiene asignaciones como expresiones

**27.** El arreglo del bug (el Resolver) se guarda por cada referencia…
- A) el valor de la variable
- B) una referencia directa al entorno
- C) cuántos saltos de entorno tengo que dar para llegar a la declaración (distancia)
- D) el tipo de la variable

**28.** Implementar el `return` del tree-walk con excepciones (`ReturnValue`) sirve porque…
- A) los errores son baratos en Python
- B) un return puede estar anidado en cualquier statement (ifs, whiles) y la excepción escapa de donde sea que estemos
- C) evita usar el stack de la VM
- D) es requisito del análisis semántico

**29.** 🆚 Contra el cierre tardío de Lox, Rust en sus closures…
- A) captura solo el nombre y evalúa al último momento, como Python
- B) captura el binding específico (nombre + valor) en la declaración, jugando seguro
- C) no permite capturar variables externas
- D) captura el entorno global completo

## Análisis semántico (30-32)

**30.** ¿Cuál de estas tareas NO corresponde al análisis semántico previo al runtime?
- A) marcar variables usadas antes de ser definidas
- B) plegar `2 + 3` en `5`
- C) evaluar `a + b` para reemplazarlo por su resultado
- D) resolver a qué entorno pertenece cada referencia local

**31.** No puedo "ejecutar de más" en el análisis semántico principalmente porque…
- A) Python no permite evaluar strings de código
- B) no tengo garantía de terminación: un fragmento arbitrario puede ser un bucle infinito y el compilador quedaría colgado
- C) el AST no guarda los literales
- D) violaría el maximal munch

**32.** El trade-off que justifica todo el análisis semántico (y las locales de ploxb) es…
- A) más memoria a cambio de menos código
- B) todo lo que se resuelve en compilación es trabajo que no hace el runtime
- C) portabilidad a cambio de velocidad
- D) legibilidad a cambio de eficiencia

## LISP (33-36)

**33.** "LISP no tiene sintaxis" significa que…
- A) LISP es un lenguaje natural
- B) su gramática es una sola regla: todo es S-expression — lista o átomo — y todo cierra paréntesis
- C) LISP no puede expresarse en BNF
- D) LISP carece de paréntesis

**34.** `(quote (+ 1 1))` devuelve la lista `(+ 1 1)` y `(eval '(+ 1 2))` la ejecuta. Esto muestra que en LISP…
- A) eval es un bug de seguridad
- B) el código es datos manipulables: la barrera entre operar y ser operado no existe
- C) no existe el concepto de expresión
- D) las macros reemplazan al intérprete

**35.** Homoiconicidad es…
- A) que todo símbolo tiene un único significado
- B) que el código se escribe igual a como se representa internamente: S-expressions ↔ AST
- C) que los átomos son indivisibles
- D) un tipo de error de parseo

**36.** Un evaluador meta-circular es…
- A) un evaluador de LISP escrito en LISP — las semánticas definidas en el propio lenguaje (lis.py de Norvig: ~150 líneas)
- B) un parser circular de expresiones anidadas
- C) una optimización de bucles
- D) una macro que expande sus argumentos

## Bytecode, VM y compilación (37-44)

**37.** Un chunk en ploxb contiene…
- A) solo instrucciones
- B) la secuencia de bytes (instrucciones) y el pool de constantes
- C) el AST serializado
- D) el archivo `.pyc`

**38.** ¿Por qué las constantes NO se guardan dentro de la instrucción?
- A) porque el pool de constantes es más rápido de buscar que la pila
- B) porque valores de tamaño variable desalinean las instrucciones: se guarda un índice al pool
- C) porque la VM no puede acceder a los operandos
- D) porque es requisito de Pratt

**39.** El stack effect de una EXPRESIÓN compilada siempre es…
- A) 0
- B) +1: deja su valor en la pila para quien venga
- C) −1
- D) depende del operador

**40.** `x = "b";` compila a `OP_CONSTANT, OP_SET_GLOBAL, OP_POP`. El POP existe porque…
- A) SET_GLOBAL devuelve nil implícitamente
- B) la asignación es expresión (deja el valor), pero en un statement ese valor debe descartarse para cerrar con SE 0
- C) sin POP la VM hace stack overflow en el próximo print
- D) es una optimización de strength reduction

**41.** El backpatching resuelve que…
- A) los jump offsets no se conocen en single-pass hasta compilar el cuerpo del salto
- B) las constantes se agreguen al pool fuera de orden
- C) los call frames se restauren al revés
- D) un programa con 256 args falle en ploxb

**42.** `OP_LOOP` (while) no necesita backpatching porque…
- A) los saltos hacia atrás siempre son a la instrucción 0
- B) me guardo la posición del inicio ANTES de compilar el cuerpo y computo el offset con la posición actual
- C) el while se desugarea a if + goto
- D) la VM lo convierte en jump forward

**43.** Con funciones aparece el call frame porque…
- A) cada función necesita su propio pool de constantes
- B) hay un solo stack en la VM: ya solo puedo garantizar la posición RELATIVA de cada local respecto al tope en el momento de la llamada
- C) el ip puede ser mayor a 256
- D) los globals se guardan en el stack

**44.** Los upvalues (inspirados en Lua) resuelven que…
- A) las funciones con más de 256 parámetros funcionen
- B) las variables locales externas que una función usa sobrevivan al OP_RETURN que las descartaría del stack
- C) las funciones anónimas no puedan declararse
- D) el pool de constantes no crezca

## Optimizaciones (45-46)

**45.** Constant folding sobre `2 + 3` es seguro, pero aplicar folding a `a * b` no lo es porque…
- A) la multiplicación es más lenta que la suma
- B) no puedo saber si `a` o `b` cambian ni si evaluar el contexto termina: solo plegamos lo garantizado
- C) el bytecode no soporta OP_MULTIPLY
- D) requeriría una máquina de pila

**46.** Sobre optimizar, la perspectiva que cierra el tema dice que…
- A) todas las optimizaciones siempre suman: aplicar el catálogo completo
- B) el orden de aplicarlas es indiferente
- C) conviene resolver en el nivel de abstracción más alto — una optimización en AST tiene más impacto que una en emisión — y hay trade-off compilación/ejecución
- D) si el algoritmo del usuario es cuadrático, un buen compilador lo vuelve lineal igual

## Computabilidad (47-50)

**47.** Decidibilidad vs solucionabilidad: el programa que, dada `Xⁿ+Yⁿ=Zⁿ`, responde True/False (¿tiene solución?) es un algoritmo de…
- A) solucionabilidad
- B) decidibilidad
- C) reduccionibilidad
- D) tractabilidad

**48.** El Entscheidungsproblem de Hilbert pide un procedimiento mecánico universal que decida la resolvibilidad de cualquier fórmula. Quien demuestra que NO existe es…
- A) Russell, con su paradoja de conjuntos
- B) Gödel, con los teoremas de incompletitud
- C) Turing (y Church en paralelo), con el halting problem
- D) Shannon, con la equivalencia circuitos-lógica

**49.** En la prueba del halting problem, la máquina D construida sobre el oráculo H…
- A) ejecuta P y verifica si terminó
- B) pregunta H(P,P) y hace exactamente lo contrario de lo predicho; D(D) contradice a H en ambos casos
- C) enumeration todas las máquinas y las corre en paralelo
- D) convierte P en una máquina de Turing equivalente

**50.** El teorema de Rice es la razón profunda por la que…
- A) los linters usan heurísticas, el análisis semántico no ejecuta, y ninguna optimización puede prometer el significado de `a + b` sin correrlo: las propiedades semánticas no triviales son indecidibles
- B) Rust captura bindings y Python captura nombres
- C) el `for` de Lox es syntactic sugar
- D) los diccionarios de Python no garantizaban orden pre-3.6

---

## Ronda 2 — conceptos principales (51-70)

### La montañita (51-54)

**51.** Según el relato de la montañita, en la **cúpula** tenemos exactamente…
- A) código máquina listo para correr
- B) el programa comprendido (AST): ya sabemos qué quiso expresar el programador, pero todavía no hay nada bajado a la máquina
- C) el stream de tokens ordenado por lexema
- D) el bytecode dentro de la memoria de la VM

**52.** En la montañita, la subida y la bajada son…
- A) subida = traducción; bajada = análisis
- B) subida = del texto crudo al significado (análisis: léxico→sintaxis→semántica); bajada = del significado a instrucciones que entienda la máquina (traducciones)
- C) ambas son análisis; la traducción es otra cosa llamada linking
- D) la bajada solo existe en los intérpretes

**53.** El **front-end** de una implementación se ocupa de…
- A) emitir el código máquina
- B) optimizar preservando el significado
- C) comprender el lenguaje fuente: escaneo y parseo
- D) ejecutar la VM

**54.** Decimos que el tree-walk interpreter "se queda en la cúpula" porque…
- A) no emite código en ningún otro lenguaje: ejecuta el AST directamente
- B) compila pero no optimiza
- C) convierte el AST en bytecode y lo interpreta después
- D) solo tokeniza, sin parsear

### AST vs bytecode (55-59)

**55.** En "el bytecode no representa el árbol, representa la **receta**": la precedencia de `(6/3)-1` queda codificada en…
- A) la anidación de nodos del chunk
- B) el ORDEN/posición de las instrucciones: la división va antes porque la resta necesita su operando ya en la pila
- C) el pool de constantes, que almacena el resultado ya computado
- D) el tipo de OpCode de la resta

**56.** "Si corto plox por la mitad no tengo nada en mano; si corto un compilador me queda un chunk" ilustra que…
- A) el AST es mejor IR que el bytecode
- B) el bytecode desacopla la representación del código de su ejecución, mientras el AST vive acoplado al proceso de interpretarlo
- C) plox tiene un bug de modularidad
- D) un single-pass compiler no puede tener IR

**57.** Una secuencia lineal de bytecode ejecuta mejor que un tree-walk sobre el AST principalmente porque…
- A) requiere menos operaciones lógicas que el AST
- B) aprovecha la localidad espacial y el caché, sin objetos dispersos ni saltos por punteros
- C) el bytecode no necesita VM
- D) el AST es Turing-completo y el bytecode no

**58.** ¿Qué le pasó a la jerarquía de clases de `Expr.py`/`Stmt.py` al compilar en ploxb?
- A) Quedó idéntica dentro de cada OpCode
- B) Se redujo a dos arrays: los bytes de instrucciones y el pool de constantes
- C) Pasó al Scanner
- D) Se convirtió en un único string de Python

**59.** Una limitación del AST como representación que el curso remarca explícitamente es…
- A) que no se parece a la estructura del lenguaje
- B) que es imposible de entender
- C) que tiene poco lugar para optimizaciones: no hay manera fácil de mover nodos libremente
- D) que no es portable

### Entscheidungsproblem (60-62)

**60.** ¿Qué pidió exactamente Hilbert (1900) sobre las ecuaciones diofánticas?
- A) Encontrar las soluciones de cada ecuación por prueba e infinito
- B) Un proceso que, en un número finito de operaciones, DETERMINE si la ecuación es resoluble en enteros
- C) Demostrar que Fermat tenía razón
- D) Un álgebra que represente toda la lógica

**61.** La paradoja de Russell (1902) golpeó al programa de Hilbert porque…
- A) mostró que la matemática no era el sistema consistente y completo que se creía
- B) probó que ninguna máquina de Turing podía existir
- C) demostró que el halting problem era decidible
- D) mostró que las ecuaciones diofánticas no tienen soluciones

**62.** Frente al Entscheidungsproblem: ¿qué aportó cada uno?
- A) Gödel lo resolvió afirmativamente y Turing lo confirmó
- B) Gödel destruyó la esperanza de un sistema consistente y completo; Turing demostró que el procedimiento universal de decisión no puede existir
- C) Church y Turing trabajaron solo sobre λ-cálculo, sin tocar el problema
- D) Turing probó la incompletitud; Gödel definió la máquina

### Halting problem (63-65)

**63.** ¿Por qué H no puede simplemente "correr P con la entrada y ver qué pasa"?
- A) Porque el sistema operativo no permite ejecutar programas ajenos
- B) Porque si P looppea, esa ejecución nunca termina: no puedo devolver False — H tiene que PREDECIR sin ejecutar
- C) Porque P necesita inputs que H no conoce
- D) Porque la VM no tiene memoria suficiente

**64.** ¿Qué técnica comparten Russell (conjuntos), Gödel (afirmaciones) y Turing (D(D))?
- A) La enumeración exhaustiva por fuerza bruta
- B) La autoaplicación/diagonalización: tomar el sistema y dirigirlo sobre sí mismo
- C) La prueba constructiva por inducción
- D) La minimización booleana de circuitos

**65.** Un linter perfecto que, sin ejecutar, garantice "este programa nunca va a lanzar un error para ningún input" es…
- A) factible con suficientes heurísticas y memoria
- B) imposible en general por Rice: es una propiedad semántica no trivial
- C) factible — es exactamente lo que hizo el Resolver
- D) imposible solo en lenguajes dinámicos

### Turing-completitud (66-68)

**66.** Para probar que Minecraft o PowerPoint son Turing-completos conviene…
- A) contar cuántas instrucciones tienen
- B) simular dentro una máquina de Turing (o cualquier sistema universal conocido): reducción
- C) verificar que corren a buenos frames
- D) compilar C sobre ellos

**67.** Lox se volvió Turing-completo cuando agregamos…
- A) strings y concatenación
- B) control de flujo — antes éramos una calculadora con memoria, un DSL
- C) funciones y closures
- D) la fase de compilación a bytecode

**68.** Que dos lenguajes sean ambos Turing-completos implica que…
- A) corren todo a la misma velocidad
- B) computan exactamente las mismas cosas; cambian eficiencia y ergonomía, no el poder (y comparten el techo de la indecidibilidad)
- C) comparten sintaxis y semántica
- D) pueden resolver el halting problem mutuamente

### Teorema de Rice (69-70)

**69.** ¿Cuál de estas propiedades SÍ es decidible sobre un programa arbitrario sin ejecutarlo (Rice no la prohíbe)?
- A) Si va a terminar para toda entrada
- B) Si tiene algún bug
- C) Si su código fuente tiene más de 100 líneas (propiedad sintáctica/trivial)
- D) Si alguna vez va a imprimir "hola"

**70.** Incluso para un plegado obvio como `0 * x → 0`, el curso exige el cuidado de…
- A) ninguno: siempre es válido
- B) que el resultado computado en compilación sea IDÉNTICO al de runtime — misma precisión, mismos casos bordes (flotantes, NaN)
- C) confirmar que la multiplicación es la operación más lenta
- D) verificar que x no sea una función

---

# ✅ Respuestas (no hacer trampa)

| # | Resp | Por qué |
|---|---|---|
| 1 | **B** | Son técnicas; "CPython es rápido" describe una implementación, no el lenguaje |
| 2 | **B** | gcc: traducir y correr son dos pasos distintos (definición coloquial) |
| 3 | **B** | Tokens → AST → bytecode → ceval loop en la VM; CPython compila internamente |
| 4 | **C** | La regla de oro: preservar el significado (comportamiento observable) |
| 5 | **C** | Pokémon Emerald: los nombres se pierden y sigue siendo el mismo programa |
| 6 | **B** | Los 4 caminos de la lámina "Ejemplos" |
| 7 | **C** | Token = tipo + lexeme + literal |
| 8 | **B** | Leo sin consumir; consumo recién cuando sé el token |
| 9 | **B** | Maximal munch: el lexema más largo gana; `truemanshow` es identificador |
| 10 | **B** | Léxico regular (autómata finito), sintaxis libre de contexto (pila) |
| 11 | **A** | La gramática léxica es regular; la sintáctica no, por eso el parser es más difícil |
| 12 | **C** | ALGOL58/60 (Backus y Naur) |
| 13 | **B** | Factor resuelve antes que term: `(6/3)-1` |
| 14 | **B** | Unarios de derecha a izquierda (`!!x`, `-(-x)`) |
| 15 | **B** | Regla válida pero imposible de implementar en recursive descent directo: overflow |
| 16 | **B** | Pratt: tabla declarativa de precedencia/asociatividad |
| 17 | **B** | Lookahead y backtracking son caras: mismo trade-off (Engineering a Compiler) |
| 18 | **B** | Como en C; en Python `(y = 2)` falla |
| 19 | **B** | Expresión SE +1, statement SE 0 → OP_POP |
| 20 | **B** | Decisión de diseño de Lox; usualmente es función de librería estándar |
| 21 | **B** | Dict + enclosing → árbol de entornos |
| 22 | **B** | Atributo léxico: sin ejecutar; dinámico sería lo contrario |
| 23 | **B** | Shadowing esconde, no pisa |
| 24 | **C** | `(print three)` vs `(print (three))` |
| 25 | **B** | El closure (declaración) es el enclosing del entorno nuevo (invocación) |
| 26 | **A** | Dict mutable compartido → scope dinámico no deseado |
| 27 | **C** | Solo la distancia; el valor real es problema del runtime |
| 28 | **B** | Escapa de anidaciones sin flag por cada statement |
| 29 | **B** | Rust = binding específico; Python = solo nombre, late bound (opción A sería Python) |
| 30 | **C** | Evaluar `a+b` requiere ejecutar: control de flujo y efectos |
| 31 | **B** | El bucle infinito colgaría el compilador (halting/Rice) |
| 32 | **B** | El mantra de todo el tramo de compilación |
| 33 | **B** | Una sola regla: cerrar paréntesis |
| 34 | **B** | Code as data; con eval tengo scanner/parser en runtime |
| 35 | **B** | S-expressions = AST; "el código se escribe como se representa" |
| 36 | **A** | El eval de LISP en LISP; Norvig lo muestra en <150 líneas |
| 37 | **B** | Instrucciones + pool; "serialización compacta del AST" |
| 38 | **B** | Bytes de tamaño fijo + pool aparte |
| 39 | **B** | Toda expresión deja su valor |
| 40 | **B** | Asignación = expresión dentro de un statement |
| 41 | **A** | Placeholder `0xFF 0xFF` → patch cuando sé el destino |
| 42 | **B** | Guardo el inicio del bucle; el offset es hacia atrás |
| 43 | **B** | Ventanita del stack desde el tope de la llamada; `OP_GET_LOCAL<@n>` relativo |
| 44 | **B** | Variables locales externas capturadas antes de desapilarse |
| 45 | **B** | Solo plegar lo garantizado; el resultado debe ser idéntico al de runtime |
| 46 | **C** | Nivel más alto = más impacto; el orden importa; bucle cuadrático = reescribir |
| 47 | **B** | Solo decir si tiene solución, sin encontrarla |
| 48 | **C** | Turing lo reduce al halting; Gödel había caído consistencia/completitud |
| 49 | **B** | D hace lo contrario → autoaplicación → paradoja |
| 50 | **A** | Rice: sin ejecutar no aseguro el significado → límites de análisis y optimizaciones |
| 51 | **B** | En la cúpula ya "entendemos qué quiso programar el usuario": el AST |
| 52 | **B** | Subir = dar significado; bajar = traducir hacia la máquina |
| 53 | **C** | Front-end comprende el lenguaje fuente; middle-end optimiza; back-end emite |
| 54 | **A** | Tree-walk = ejecutar el árbol; cero emisión de código |
| 55 | **B** | La jerarquía se convirtió en posición en la cinta |
| 56 | **B** | IR desacoplada vs AST en memoria acoplado al proceso |
| 57 | **B** | El argumento del profe: objetos dispersos, sin localidad, sin caché |
| 58 | **B** | "Serialización compacta del AST: dos arrays" |
| 59 | **C** | Literal de las láminas: el AST tiene poco lugar para optimizaciones |
| 60 | **B** | Decidibilidad, no solucionabilidad: determinar sí/no, finita-mente |
| 61 | **A** | El conjunto de todos los conjuntos pinchó el globo de consistencia+completitud |
| 62 | **B** | Gödel = incompletitud (1931); Turing = indecidibilidad (1936) |
| 63 | **B** | Ejecutar no puede responder "para siempre"; H es oráculo, predice |
| 64 | **B** | La misma jugada en tres campos: el sistema hablándose/se aplicándose a sí mismo |
| 65 | **B** | "No lanzar errores" es semántica no trivial → indecidible; por eso los linters son heurísticas |
| 66 | **B** | Simular otro sistema universal dentro = reducción, el método del curso |
| 67 | **B** | Faltaba "movernos de una parte de la cinta a otra según el estado": saltos |
| 68 | **B** | La universalidad nivela el poder; la velocidad y la experiencia cambian |
| 69 | **C** | Rice solo prohíbe propiedades SEMÁNTICAS no triviales; contar líneas es sintáctica |
| 70 | **B** | El resultado plegado debe ser idéntico: misma precisión y casos bordes |

**Escala sugerida (sobre 70):** 62+ = listo para el oral · 50-61 = repasá los bloques fallados · <50 = vuelta completa al `resumen-completo.md`.
