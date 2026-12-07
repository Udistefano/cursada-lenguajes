# Resumen Completo — Lenguajes y Compiladores

> Fuente: material de la cátedra (Federico del Mazo, FIUBA). Todo lo que sigue es lo que el profe puede tomar en el oral.
> Leyenda: 🧠 = ayuda mnemotécnica · 🆚 = contraste con otros lenguajes · ⚠️ = pregunta trampa / distinción fina · 💎 = frase textual del profe que vale citar

---

## Índice

1. [El mapa de la materia](#1-el-mapa-de-la-materia)
2. [Compilación, interpretación y la Montañita](#2-compilación-interpretación-y-la-montañita)
3. [La Regla de Oro y el significado](#3-la-regla-de-oro-y-el-significado)
4. [Escaneo (léxico)](#4-escaneo-léxico)
5. [Representación del código: Chomsky, BNF, AST](#5-representación-del-código-chomsky-bnf-ast)
6. [Parseo (sintaxis)](#6-parseo-sintaxis)
7. [Ejecución básica (semántica)](#7-ejecución-básica-semántica)
8. [Expresiones vs Statements](#8-expresiones-vs-statements)
9. [Estado: entornos, scopes, bloques](#9-estado-entornos-scopes-bloques)
10. [Turing-completitud y DSLs](#10-turing-completitud-y-dsls)
11. [Control de flujo](#11-control-de-flujo)
12. [Funciones y closures](#12-funciones-y-closures)
13. [Análisis semántico y el Resolver](#13-análisis-semántico-y-el-resolver)
14. [Caso de estudio: LISP](#14-caso-de-estudio-lisp)
15. [Compilando a bytecode (ploxb)](#15-compilando-a-bytecode-ploxb)
16. [Compilando variables y control de flujo](#16-compilando-variables-y-control-de-flujo)
17. [Compilando funciones: call frames y upvalues](#17-compilando-funciones-call-frames-y-upvalues)
18. [Optimizaciones](#18-optimizaciones)
19. [Computabilidad: de Boole a Turing](#19-computabilidad-de-bole-a-turing)
20. [El Halting Problem y Gödel](#20-el-halting-problem-y-gödel)
21. [Juntando todo: autómatas ↔ fases](#21-juntando-todo-autómatas--fases)
22. [Vocabulario preciso](#22-vocabulario-preciso)

---

## 1. El mapa de la materia

**Objetivo declaradísimo del curso**: 💎 *"Dejar de ver a la máquina como una caja negra mágica que va a comprender todo lo que le demos"*. Cerrar la brecha entre **cómo nosotros comprendemos un programa escrito** y **cómo la máquina lo comprende**.

Tres temas:
- **Lenguajes**: qué hace que algo sea un lenguaje de programación, qué decisiones de diseño existen, cómo se relacionan con los lenguajes naturales.
- **Interpretación y compilación**: cómo se *implementa* un lenguaje para ejecutarlo, de forma eficiente y estructurada.
- **Computabilidad**: qué es una computadora, sus capacidades y **limitaciones**.

💎 Idea matriz: *"Como todo en la computación, nuestro mayor foco va a estar en **transformar información**"*. Partimos de instrucciones escritas por el programador → llegamos a instrucciones que entiende la computadora. Implementar un lenguaje es **un programa más**: tiene una entrada (el diseño del lenguaje + el texto del programador) y una salida (el comportamiento deseado).

**Bibliografía** (por si pregunta): Nystrom (*Crafting Interpreters*), Thain (*Introduction to Compilers and Language Design*), Aho/Lam/Sethi/Ullman (*Compilers: Principles, Techniques, and Tools* — "el dragón"), y suplementarios: Petzold (*CODE*, *The Annotated Turing*), Padua (*Loveland and Babbage*), Sipser (*Introduction to the Theory of Computation*).

---

## 2. Compilación, interpretación y la Montañita

### Lenguaje vs implementación (distinción #1 del curso)

- **Lenguaje**: el diseño y especificación. Puede existir "en lápiz y papel", sin computadora. *"Cuando el usuario escriba 2+2 el comportamiento esperado es…"*
- **Implementación**: cómo se hace que la computadora entienda ese comportamiento.

⚠️ Cuidado con el lenguaje: *"Python es conciso"* describe el **lenguaje**; *"CPython es rápido"* describe una **implementación**. No mezclar.

### Coloquial vs técnico

| Coloquial | Significa |
|---|---|
| "X es un compilador" | Traduce código pero **no lo ejecuta** (gcc: C → binario, dos pasos) |
| "X es un intérprete" | El código **sí se ejecuta** (REPL de Lisp: transformar y correr es el mismo paso) |

💎 *"No existe tal cosa como 'este lenguaje es compilado' o 'este lenguaje es interpretado'"*.

Razón: son **técnicas**, no identidades. Yo puedo hacer una implementación de C que transforme y ejecute a la vez (un `make` que compila y corre) → ¿C pasó a ser "interpretado"? Y puedo compilar Python por adelantado (`python -m compileall` → ejecutar el `.pyc`) → ¿Python pasó a ser "compilado"? No: los lenguajes no cambian de naturaleza, las implementaciones usan técnicas.

- Técnicamente: una implementación **puede tener fase de compilación, ejecutar código, o ambas**. No son mutuamente excluyentes.
- Ejemplo canónico: **CPython** "interpreta" Python, pero por dentro **lo compila a bytecode** y lo ejecuta en una VM escrita en C.
- **Compilar** = partiendo de un lenguaje, **emitir código en otro lenguaje**. Si después lo ejecutás, es tema tuyo.
- ⚠️ *"No hay nada que diga que un compilador es más rápido que un intérprete, ni que un lenguaje compilado es mejor que uno interpretado. Son solamente técnicas."*


/


### La Montañita (LA pregunta del examen)




<img width="1468" height="680" alt="image" src="https://github.com/user-attachments/assets/0a2e6b5a-617f-4bb1-a41a-68ddd6046a41" />



<img width="1510" height="374" alt="image" src="https://github.com/user-attachments/assets/c0be9fee-1f3a-4700-a639-0b969a9fccb9" />




💎 *"Explicar la montañita en tus palabras"*.

Narrativa para responder (subida y bajada):

1. **Punto de partida**: texto crudo, solo una secuencia de caracteres sin sentido.
2. **Subida (análisis)**: de a poco se transforma, cada vez a **más alto nivel**, hasta llegar a la **cúpula**: el AST / comprensión del programa. Ahí "ya entendemos qué quiso programar el usuario".
   - **Escaneo**: caracteres → tokens (léxico: qué palabras usó).
   - **Parseo**: tokens → AST (sintaxis: qué estructura forman).
   - (opcional) **Análisis semántico**: pasadas extra sobre el AST (resolver bindings, optimizar).
3. **En la cúpula hay una bifurcación**:
   - **Intérprete tree-walk**: me quedo acá y ejecuto el árbol directamente (plox).
   - **Compilador**: **bajada** (traducción): el AST se transforma en algo de cada vez **más bajo nivel** para que la máquina lo entienda: bytecode (ploxb) → o código máquina → y ahí **ejecutar** (o emitir y que otro lo ejecute).
4. **Regla transversal**: cada etapa es una **traducción fiel** — nunca perder el significado (→ sección 3).

Las "casitas" del dibujo: análisis (scanner/parser) en la subida, traducción (compilador) y ejecución (VM/intérprete) en la bajada.

### Front-end / Middle-end / Back-end

| Parte | Se ocupa de | En nuestro curso |
|---|---|---|
| **Front-end** | Comprender el lenguaje fuente: escaneo + parseo | Scanner, Parser, Resolver |
| **Middle-end** | **Optimizar** el programa, preservando el significado | Optimizaciones sobre AST/bytecode |
| **Back-end** | La compilación en sí: convertir en instrucciones ejecutables | Compiler → Chunk; VM |

### Los 4 caminos ejemplo sobre la montañita

- **gcc**: C → escaneo → parseo → IR → **binario en código máquina**. *No hubo ejecución* (puro compilador).
- **CPython**: Python → escaneo → parseo → IR (bytecode) → **ejecución en VM**. (compila + interpreta, híbrido)
- **tsc**: TypeScript → JavaScript (**transpilación**: compila entre lenguajes del mismo nivel, sin ejecutar).
- **Markdown/XML**: lenguajes de dominio específico que se **interpretan en runtime**, sin compilación.

💎 Nuestras dos implementaciones: 🟢 **plox** = tree-walk interpreter (intérprete puro); 🔵 **ploxb** = compilador a bytecode + VM (como CPython: compila y ejecuta bajo el mismo comando). ploxb **no es exclusivamente compilador**.

### ¿Por qué dos implementaciones y por qué mejorar?

plox es un juguete: **muy lento**, porque hay muchísimas capas entre Lox y la computadora (AST de objetos de Python → CPython bytecode → C → código máquina). Trade-off: *mientras más lejos de la CPU, más cómodo de escribir pero más lento*. Lox es más lento que Python, que es más lento que C. Para acelerar sin cambiar de lenguaje de implementación: **introducir una IR (bytecode) entre el programa y su ejecución**.

---

## 3. La Regla de Oro y el significado

💎 **"Una implementación siempre tiene que preservar el significado original del programa."** — la regla de oro, el principio fundamental.

### ¿Qué es el "significado"?

No es el código escrito: es el **comportamiento observable del programa** — input, output y efectos secundarios, **acorde a las reglas semánticas del lenguaje**.

Ejemplo del profe: el **decompile de Pokémon Emerald** — partieron del assembly, ingeniería inversa, llegaron a un código fuente distinto al original (se perdieron nombres de variables, la compilación no es reversible). Pero ambos programas compilan al **mismo assembly** → son las mismas ideas, el mismo significado → ¿son el mismo programa? Sí, a efectos de la regla.

⚠️ Nivel micro también cuenta: *"Si el programador esperaba un error, tiene que terminar en error. Si esperaba un 2.0, no puede dar 2 ni 2.00"*.

### Consecuencias lógicas (para el oral)

- **Un programa no puede tener más de un significado** (`2+2` solo puede dar 4) — si no, no podrías programar.
- **Múltiples programas pueden tener el mismo significado** (`4` viene de `2+2`, `1+3`, …) — **esta es la base de toda optimización y traducción**.

### Implementación como sistema escondido e intercambiable

💎 *"La implementación es algo escondido e intercambiable"*. Un compilador de X en C, uno de X en Y y un intérprete de X en Z deben dar el **mismo output** al mismo programa. Si modifico la intención del programador, **rompo el contrato**.

### Comportamiento no definido (undefined behavior)

- Un error grave del **diseño** es tener comportamiento **no documentado** (huecos sin aclarar).
- Pero SÍ existe el **comportamiento no definido documentado**: lugares donde el lenguaje **explícitamente** deja libertad a la implementación (ej: para que pueda optimizar).
- 🆚 Ejemplo C: variable sin inicializar → la especificación lo documenta como no definido. `gcc ub.c` → imprime un número al azar; `gcc -O1` → imprime 0. Depende de la **implementación**, no del programa → el código del usuario no debería depender de eso.
- 🆚 Ejemplo Python: el orden de los diccionarios estaba *específicamente señalado* como sin garantías pre-3.6; después pasó a ser especificado.
- ⚠️ Frase clave: *"Tener comportamiento no definido no está mal (¡no documentarlo sí!); solamente no lo queremos incorporar en una fase tan temprana de nuestro lenguaje"*.

**Caso emblemático del curso (ploxb, el bug de las 256 args)**: el operando de `OP_CALL` es un byte → máximo 256 argumentos. Un programa con 300 parámetros **anda en plox pero no en ploxb** → 💎 *"¡Rompimos la regla de oro! 🌋"*. Tres alternativas desde el diseño:
1. ✖ Especiﬁcar la limitación en el lenguaje (entonces plox tiene bug por no respetarla).
2. ✖ No hacer nada → código que depende de la implementación.
3. ✔ **Documentarlo como comportamiento no garantizado**: *"el código del usuario no debe recaer en funciones con más de 256 argumentos porque depende de la implementación"*. → Esta es la solución: el diseño del lenguaje tenía un **hueco de especificación**.

---

## 4. Escaneo (léxico)

**Primera fase del front-end.** Objetivo: transformar el stream de caracteres en **tokens**. Es **análisis del léxico**: el vocabulario. ⚠️ Todavía **no** nos interesa cómo se relacionan los tokens entre sí (eso es sintaxis), solo identificarlos: *"el símbolo `!` a esta altura no es negación, es un BANG"*.

### Tokens: nuestros átomos

- **Lexema** = la secuencia **más pequeña** de caracteres que puede significar algo.
- **Token** = lexema + información relevante (tipo + literal). Tres campos: `lexeme` (los caracteres crudos), `token` (qué tipo es), `literal` (el valor ya parseado, si aplica).
- ¿Qué palabras son válidas? **Hay que diseñar el lenguaje**: literales (`1`, `"a"`, `true`, `nil`), operadores (`+ - * /`), palabras clave (`and`, `or`, `var`), identificadores.
- El scanner debe: reconocer palabras válidas, descartar comentarios/espacios, encontrar caracteres inválidos.

### Mecanismo

Loop que pasea carácter por carácter con un **switch gigante** (`match character`):
- ¿Lexema de un solo caracter (`(`, `)`)? → agrego.
- ¿Comienzo de lexema largo (`!`)? → **lookahead** (leo sin consumir el siguiente caracter; lo consumo recién cuando sé en qué token lo convierto).
- Literales: números → parsear a número; strings → escanear entre comillas y **guardar el valor limpio, sin comillas**.
- Cualquier cosa que quede → asumo identificador; si coincide con palabra reservada → la guardo como keyword.

⚠️ **Maximal munch**: si dos interpretaciones posibles de un lexema, me quedo con **la más larga**. Ejemplo del curso: `var truemanshow` → no me puedo comer `true` dentro del identificador; el identificador es `truemanshow`.

🧠 *"El scanner es un autómata finito: estados = qué vengo viendo; transiciones = caracteres"* (esto explota en la sección 21).

### Decisiones de diseño que revela el escaneo (pregunta típica)

💎 *"La fase de escaneo revela una parte importantísima del lenguaje: nos ayuda a definir sutilezas finas del diseño"*.

- ¿Strings multilinea válidos? ¿`-3` es un literal o `-` + literal 3? ¿Números con punto o coma? ¿Variables de 1000 caracteres?
- Cuanto menos lookahead necesite el léxico, **más rápido y sencillo** el escaneo. Elegir `and` como operador ⇒ hasta 2 chars de lookahead; si eligiera símbolos mínimos (`&`) el escaneo es más simple pero el lenguaje menos legible. **Es un balance**: ¿quiero lenguaje legible como natural o minimalista?
- 🆚 Perl: *"different things look different"* — los **sigils** `$scalar @array %hash` obligan a tipar visualmente.
- 🆚 Python: *"in the face of ambiguity, refuse the temptation to guess"* — no adivina tus bloques; si errás la indentación, error.
- 💎 Diseño claro y consistente = patrones = **código idiomático** vs código contra las convenciones. (Si un lenguaje tiene `||`, el usuario intuye que hay `&&`.)

---

## 5. Representación del código: Chomsky, BNF, AST

### Las tres esferas del lenguaje

| Esfera | Pregunta | Ejemplo en Lox |
|---|---|---|
| **1. Léxico** | ¿Qué palabras/tokens son válidos? | `print`, `+`, `x`, `3.5` |
| **2. Sintaxis** | ¿En qué estructuras se agrupan? | `print x + 3;` es una oración válida |
| **3. Semántica** | ¿Qué representa/significa? | buscar `x` en el entorno, sumar, imprimir |

💎 *"Una pipa no es lo mismo que un dibujo de una pipa, y un programa no es lo mismo que el código de ese programa"* (Magritte — la diferencia entre representación y significado).

### Jerarquía de Chomsky (1956)

Formalizó el estudio de los **lenguajes** pensando en cómo se organizan sus componentes. Su foco: las **gramáticas** (maneras de combinar símbolos — puede ser letras, palabras, tokens, lo que sea). Al estudio de las gramáticas **no le importa QUÉ se combina, sino las reglas en sí: cuán complejas son y qué herramientas se requieren para aplicarlas**.

Aplicado a nosotros:
- El **léxico** (scanner) usa reglas tan simples que es una **gramática regular** (el nivel más chico; ¡hasta una regexp lo resolvería! — énfasis del profe en "reg").
- La **sintaxis** (parser) necesita **recursión y memoria** (ej: contar niveles de anidación en `1 + (2 * (3 + 1))`) → **gramática libre de contexto**, un nivel arriba en la jerarquía.

<img width="582" height="426" alt="image" src="https://github.com/user-attachments/assets/76b08dfc-162e-4bfe-a2a5-b31dce6532d5" />


💎 Conclusión de la lámina: *"Hacer un parser va a ser más difícil que hacer un scanner"*.

### Backus-Naur Form (BNF)

Manera de **describir la gramática sintáctica** de un lenguaje de programación. Historia: Fortran (1954) y LISP (1956) no formalizaron su lenguaje; **ALGOL sí** (Backus y Naur, entre ALGOL58 y ALGOL60). 💎 *"Es muy meta que necesitemos armar un lenguaje para definir un lenguaje"*. Recién en los 70 se traza la línea entre lenguajes de programación (BNF) y lingüística (Chomsky).

Ejemplo de gramática "tonta" (sin precedencia):
```
expression → literal | unary | binary | grouping ;
literal    → NUMBER | STRING | "true" | "false" | "nil" ;
grouping   → "(" expression ")" ;
unary      → ( "-" | "!" ) expression ;
binary     → expression operator expression ;
operator   → "==" | "!=" | ... | "+" | "-" | "*" | "/" ;
```
Ejercicio mental del profe: formar `1 + 2` (válida) y ver que `1 +` no se puede formar — *"qué loco, estamos parseando expresiones mentalmente"*.

### AST (Árboles de Sintaxis Abstracta)

Vista la naturaleza **jerárquica y recursiva** del problema → **árbol** ("nuestra estructura favorita").

- Estructura que **representa el código**: fácil de comprender y se asemeja a la estructura del lenguaje.
- ⚠️ *"Es un lindo concepto, pero **tiene poco lugar para optimizaciones**"* — más adelante aparecen otras representaciones (bytecode) que priorizan otras cosas.
- Necesito **un tipo de nodo por cada tipo de expresión** (unaria, binaria, literal, agrupamiento), y el trabajo del parser es saber qué árbol instanciar y cómo. (En plox: `Expr.py`).


<img width="803" height="694" alt="image" src="https://github.com/user-attachments/assets/7069da36-052e-4ffe-8b35-2a275cdaf4da" />


---


/


## 6. Parseo (sintaxis)

**Segunda fase del front-end.** De palabras a oraciones; de tokens a expresiones. El parser tiene **dos trabajos**:
1. Dada una lista de tokens, armar el AST correspondiente.
2. Frente a secuencias inválidas, detectar y levantar errores.

⚠️ El parseo es el **camino inverso** de la generación: la gramática te dice qué expresiones válidas existen (partís de la regla y componés); el parseo tiene una expresión escrita y debe descobrir **qué reglas la generaron**.

### Ambigüedad, precedencia y asociatividad

La gramática tonta es ambigua: ¿`6 / 3 - 1` es `(6/3)-1` o `6/(3-1)`? Nosotros sabemos que es la primera **porque el `/` tiene mayor precedencia**… pero la gramática no lo sabe. → Hay que **codificarle reglas específicas que no den lugar a ambigüedades**.

- **Precedencia**: ante distintos operadores, ¿cuál resuelvo primero? (`6 - 4 / 2` → resuelvo `/` y después `-`).
- **Asociatividad**: ante muchos operadores del mismo tipo, ¿cuál resuelvo primero? (`5 - 3 - 1` → izquierda a derecha: `(5-3)-1`).

Tabla de Lox (de menor a mayor precedencia):

| Nivel | Operadores | Asociatividad |
|---|---|---|
| Equality | `==` `!=` | izq → der |
| Comparison | `<` `<=` `>` `>=` | izq → der |
| Term | `+` `-` | izq → der |
| Factor | `*` `/` | izq → der |
| Unary | `!` `-` | **der → izq** |

La **primaria** (números, cadenas, literales, `(…)`) es la de mayor precedencia: si me cruzo un número, lo resuelvo inmediatamente. La **igualdad** es lo último: hasta no tener ambos valores resueltos, no comparo.

### Gramática desambiguada (una regla = un nivel de precedencia)

```
expression → equality ;
equality   → comparison ( ( "!=" | "==" ) comparison )* ;
comparison → term ( ( ">" | ">=" | "<" | "<=" ) term )* ;
term       → factor ( ( "-" | "+" ) factor )* ;
factor     → unary ( ( "/" | "*" ) unary )* ;
unary      → ( "!" | "-" ) unary | primary ;
primary    → NUMBER | STRING | "true" | "false" | "nil" | "(" expression ")" ;
```

💡 Truco de lectura: cada línea es un nivel de precedencia empezando por el **más bajo**; cada regla resuelve a reglas de **su mismo nivel o mayores**. El `*` (loop) codifica la asociatividad izquierda: `term (- factor)*` va agrupando de a pares de izquierda.

Recorrida del ejemplo `6 / 3 - 1`: expression → equality → comparison → term: primer factor es `6 / unary` → sigo → `(6/3) - factor` → `(6/3) - 1`.

### Recursive Descent (la técnica de plox)

**Top-down parser**: empiezo por la regla de menor precedencia y recursivamente llego a las hojas. Traducción regla→código:
- **Cada regla es una función**.
- El objetivo de la regla es **consumir tokens**.
- Regla que llama a otra → llamada de función. Regla que se llama a sí misma → **recursión**. Muchos caminos (`|`) → **condicional**. Repeticiones (`*`) → **loop**.

Nodos del AST = la gramática vieja (los tipos: unaria, binaria…); la **lógica** para armarlos = la gramática nueva (precedencia/asociatividad).

⚠️ **Left recursion**: al reescribir la gramática evitamos que una regla empiece llamándose a sí misma (`factor → factor ("/"|"*") unary | unary` no la hacemos: la función `factor()` llamando a `factor()` sin condición de corte = **stack overflow**). Las reglas left-recursive son válidas gramaticalmente pero **jodidas de implementar en código** (por eso se reescriben con loops).

### Otras estrategias de parseo (tema "extra" del final)

- **Dirección**: top-down (de la regla más alta a las hojas — recursive descent, LL) vs bottom-up (de lo elemental a porciones mayores — LR, shift-reduce).
- Familia de técnicas nombradas con combinaciones de L y R: **LL(k), LR(1), LALR**, y "bestias exóticas": parser combinators, Earley, shunting-yard, packrat.
- 💡 Insight del profe: **más lookahead ⇒ más costoso el parseo** (o más backtracking — *Engineering a Compiler* p.100). Son la misma moneda: un parser que necesita mirar más adelante paga por eso.
- plox usa recursive descent ("one technique is more than sufficient").
- **ploxb usa Pratt parser**: basado en una **tabla declarativa** que especifica precedencia y asociatividad de cada operador, en vez de re-escribir las reglas productivas como funciones.

---

## 7. Ejecución básica (semántica)

Acá entramos en un **tree-walk interpreter**: recorrer el árbol e ir ejecutando nodos. 💎 Pasamos de esfera: **de la sintaxis a la semántica** — *"ahora que ya tenemos las oraciones válidas, finalmente podemos preguntarles su significado"*.

### Evaluar expresiones = reducirlas al valor que producen

- **Literal** → devolver el valor guardado (hojas del AST).
- **Unaria** → evaluar el hijo, aplicar operador: `-` solo funciona sobre números (si no, RuntimeError); `!` niega la **truthiness** (convierte implícitamente a booleano — ⚠️ `!número` **funciona** en Lox).
- **Binaria** → evaluar ambos hijos **primero** (recorrido **post-order**: primero hijos, después padre) y aplicar el operador.

### Sutilezas semánticas que HAY que definir (fuente de preguntas)

💎 *"Las conversiones implícitas, qué es verdadero y qué es falso, o la noción de igualdad, son cosas que tenemos que definir en NUESTRO lenguaje, sin que necesariamente sean idénticas al lenguaje que tenemos por debajo"*.

🆚 Python vs Lox:
- Python permite sumar cadenas con números → Lox no: `+` exige ambos operandos números **o** ambos strings.
- Python permite comparar cadenas (`"a" > "b"`) → Lox solo permite `>` con números.
- Hay que definir nuestros **truthies/falsies**.
- `-3`: ¿un literal o `-` seguido de `3`? (`3 >= 1` → True; `"a" > "b"` → Runtime Error).
- ⚠️ Bonus del REPL: `> nil` imprime `None` → bug de "traerse" valores de Python: el usuario de Lox no conoce `None`, conoce `nil`. *(El lenguaje de implementación es un detalle escondido.)*

💎 *La consistencia es obligatoria*: "Otro intérprete de nuestro lenguaje no puede comportarse distinto" (mismo orden de evaluación, mismos errores) — otra vez la Regla de Oro.

⚠️ *Mientras más detalle tenga el diseño, menos huecos ambiguos vamos a tener* (→ sección 3).

---

## 8. Expresiones vs Statements

**Disparador confirmado del examen.** Parafraseando al profe:

- **Expresiones**: maneras rebuscadas de **producir valores**. `1 + 2`, `"abc"`, `x = 5` (en Lox), `fib(3)`. No hacen nada con lo que generan.
- **Statements**: usan expresiones para **modificar el mundo a su alrededor** — producir **efectos**: guardar variables, leer input, imprimir, controlar flujo. `print 2 + 2;`, `var x = 2 + 2;`.

💎 *"No me sirve de nada decir 1+2 si el 3 resultante no lo puedo referenciar"*. → Con puras expresiones no se puede manejar estado; hay que **partir la gramática en dos** (dos tipos de oraciones **no intercambiables**).

Test rápido (Python, del curso):
- `"abc"` → expresión · `x = 2` → statement · `2 + 3` → expresión.
- `print(print(1))` → funciona pero raro (el outer imprime None).
- `(x = 2) + 3` → no funciona: la asignación es statement, no hay operando.
- `if True: "abc"` → válido pero sin sentido (el cuerpo de un if debería *hacer* algo).
- `return x = 2` → no funciona: return espera un **valor**, no una acción.

💡 *"Hay lugares donde se espera un valor y lugares donde se espera una acción."*

### Expression statements (el puente)

Una **expresión seguida de `;`** es un statement en Lox: se **evalúa por sus efectos y se descarta su valor**.

- ⚠️ Parecía que "expresiones no producen efectos" — es menos blanco y negro: una **función es híbrida** (devuelve un valor Y puede producir efectos). Ej: `sum(1, 2)` suelta (me importa el efecto) vs `x = sum(1, 2)` (me importa el valor).
- 🧠 Por eso `1 + 2 + 3` en el REPL se ve, pero `1 + 2 + 3;` no imprime nada: el `;` lo promociona a statement y el valor se descarta (OP_POP en ploxb).
- ⚠️ Costado: se pierde la **idempotencia/pureza** de la calculadora — no sé si llamar múltiples veces a una función hace siempre lo mismo. 💎 *"La mutabilidad es un arma de doble filo: flexibilidad enorme, pero puede perjudicar la legibilidad"* (raíz de por qué existe la programación funcional).

### 🆚 Decisiones de diseño: ¿asignación, expresión o statement?

- **Lox** (robado de C): `x = 5` es **expresión** → produce el efecto de modificar **y** resuelve al valor nuevo. Permite `x = y = 2` (parsea `x = (y = 2)`, resuelve der→izq).
- **Python**: asignación es **statement**; `x = (y = 2)` falla → recently el **walrus** `x = (y := 2)` la introdujo como expresión.
- **C**: `while ((line = readline()) != NULL)` — concisión gracias a asignaciones-expresión.
- ⚠️ ¿Está bien que Lox copie a C? El profe deja la duda planteada: son **decisiones**, no verdades.

### Los print como statement es "de Lox nomás"

⚠️ 💎 *"No es usual que el print esté incorporado dentro de un lenguaje: lo más normal es que sea una función de la librería estándar"* (Python3, Java, JS… `print` de Lox es statement por conveniencia pedagógica).

### Gramática de statements

```
program    → statement* EOF ;
statement  → exprStmt | printStmt ;
exprStmt   → expression ";" ;
printStmt  → "print" expression ";" ;
```

**Procedimiento para agregar nueva sintaxis** (reaparece en cada tema — patrón del curso):
1. ¿Hay tokens nuevos? → Scanner.
2. Agregar la lógica a la gramática → Parser.
3. Definir el comportamiento → Interpreter (o, en ploxb, emitir instrucciones → Compiler + VM).

---

## 9. Estado: entornos, scopes, bloques

### Dónde vive el estado: el Entorno (Environment)

💎 *"El entorno es la estructura de datos donde guardamos nuestros **bindings** (las asociaciones entre variables y valores)"*. Es una **tabla glorificada** (dict de Python): claves = lexemas de los nombres, valores = los valores.

Operaciones: `define(name, value)` (⚠️ en Lox `var x = 1; var x = 2;` está permitido — redefine sin quejarse), `get(name)` (si no existe → RuntimeError "Undefined variable"), `assign(name, value)` (solo a variables ya declaradas, y **devuelve el valor** — porque la asignación es expresión).

🧠 *Scope ≠ Entorno*: el **scope** es un concepto del lenguaje (regla estática); el **entorno** es la herramienta de la implementación (estructura de datos en runtime).

### Reglas de scoping de Lox (intuitivas y tradicionales)

1. Si declaro X en un scope, X es visible ahí dentro.
2. También en toda región **anidada** a ese scope.
3. Una **nueva declaración** de X en la región anidada **esconde** (shadowing) a la X externa — ⚠️ no la pisa: la vieja sigue existiendo, inaccesible desde ese scope; al salir del bloque vuelve.

### Léxico vs dinámico (🔑 distinción fina)

💎 *"Es un atributo **léxico**: no depende de nada más que de lo escrito. ¡En ningún momento tuve que ejecutar nada! Es algo enteramente **estático**"*.

- **Scope léxico (estático)**: leyendo el código sé qué variable referencia cada nombre.
- **Scope dinámico**: no sé a qué referencia hasta explorar la **ejecución**. 🆚 Ej del profe: en un lenguaje orientado a objetos, hasta no saber de qué clase es `animal` no sé a qué va `animal.sonido()`.

### Bloques y la estructura de árbol

Por cada scope → un entorno nuevo; cada entorno guarda referencia a su **enclosing** (quien lo incluyó). **No es una estructura lineal**: múltiples scopes pueden ser independientes entre sí → es un **árbol** (el global = raíz sin padre).

- `get(name)`: busco en mi tabla; si no, pregunto al `enclosing`, recursivamente hasta el global; si no, error.
- Ejecutar un bloque: creo `Env(enclosing=self.env)`, ejecuto los statements ahí, y **al salir restauro el entorno previo** (`self.env = previous_env`).
- 💡 *"Para cada nombre, con buscar los `{ }` más cercanos puedo darme cuenta de cuál es la variable referenciada — esto lo podemos hacer solamente leyendo el código, sin ejecutarlo"*.

🧠 Imagen: los entornos son **cajas encadenadas hacia afuera**; las variables son etiquetas pegadas adentro de una caja; buscar = caminar las cajas hacia afuera.

---

## 10. Turing-completitud y DSLs

**Pregunta recurrente del curso**: *"¿Ahora sí tenemos un lenguaje de programación?"*

- Con la calculadora: teníamos un **lenguaje de dominio específico (DSL)** (como JSON, Markdown, CSS, HTML — nada peyorativo, ¡son super útiles!).
- Para lenguaje de **propósito general** hace falta ser **computacionalmente universal = Turing-completo**: 💎 *"puede computar toda función computable"*. *"No existe decir que C funciona para más cosas que Python: a lo sumo será más o menos eficiente, pero todo lo que puede hacer uno lo puede hacer el otro"*.
- **Cómo probarlo**: por **reducción** — si logro **simular otro sistema Turing-completo** (ej: una máquina de Turing) dentro de mi sistema, el mío es al menos tan poderoso.
- Requisitos de la TM y dónde los cubrimos:
  1. ✔ Leer/escribir/comparar al menos 2 valores → asignación, referencias, operadores.
  2. ✔ Memoria arbitraria → cadenas concatenables hasta el infinito.
  3. ✖ **Movernos de un lugar a otro según el estado** → **control de flujo** (lo único que faltaba → tema siguiente).


<img width="1633" height="430" alt="image" src="https://github.com/user-attachments/assets/5a8f414e-e72c-40cc-be25-0d61e771cf1e" />


/


---

## 11. Control de flujo

Poder elegir el **orden de ejecución** más allá del orden escrito, incluso **no ejecutar** statements. Dos tipos: **condicionales** (elegir) y **bucles** (repetir).

Lo que agregamos: `if/else`, `while`, `for`, `and`, `or` (todos con posibilidad de **no evaluar** partes del código escrito).

### Cortocircuito (short-circuit)

- `x and y`: si el primero es **falsy**, nunca evalúo el segundo. `x or y`: si el primero es **truthy**, nunca evalúo el segundo.
- ⚠️ Contraste: en `x + y` SÍ evaluamos ambos operandos antes del operador (si la suma falla por tipos, los efectos de los operandos **ya se produjeron**). Con `and`/`or` no.
- Esto marca el paso de esfera otra vez: el cortocircuito es control de flujo **dentro de una expresión**.

### El `for` como syntactic sugar ⚠️ (pregunta clásica)

💎 *"El for es un **syntactic sugar**: un statement que agregamos solo para que sea más cómodo programar, pero que **no agrega ninguna funcionalidad** que no tengamos"*.

```lox
for (var x = 1; x < 3; x = x + 1) { print(x); }
// equivale a...
var x = 1;
while (x < 3) { print(x); x = x + 1; }
```

Consecuencia práctica: **no hay que agregar nada a Interpreter.py, solo a Parser.py** (el parser desarma el for y arma los ASTs de var/while). Es la primera vez que vemos que dos representaciones distintas dan el mismo comportamiento → preview de las traducciones del compilador. (En ploxb el for también se "desugarea" al compilar, y el usuario nunca se entera — igual que el `for → while` de plox, que es un ejemplo de **IR independiente del origen**.)

---

## 12. Funciones y closures

Ya somos Turing-completos, pero falta **la parte más linda de programar: la reutilización** y la **abstracción** (lógica parametrizada: mismas ideas sobre distinta información).

Sintaxis a agregar: `fun fib(params) { stmts }` (statement), `fib(args)` (expresión), `return expr;` (statement). Los **parámetros** son el nombre de la variable; los **argumentos**, el valor que toma.

### Funciones: ciudadanos de primera clase (decisión de diseño)

En Lox las funciones son valores "normales": se pasan como argumentos, se devuelven, se asignan a variables (`var x = sum; x(5,2)`). 🆚 **C no**: necesito punteros a funciones `int (*p)(int,int) = sum;`. Esto es lo que hace que `get_fn()(3)` sea tan llamable como `fib(3)`.

💡 En la declaración hay **dos operaciones**: crear la función + atarla a un nombre. 🆚 Otros lenguajes permiten anónimas: Python `lambda x: x+1`, JS `(x) => x+1`.

🆚 ⚠️ **Common Lisp** tiene entornos **separados** para funciones y variables (el mismo nombre resuelve a uno u otro según el contexto: `(print three)` → variable, `(print (three))` → función). **Lox** decide que **todo conviva en el mismo entorno** (coherente con primera-clase): `x` resuelve a lo que haya, sea lo que sea.

### Qué es una función en runtime

No solo su código: es **código + el entorno donde se va a ejecutar**. El **entorno de la invocación es nuevo** (encapsulado, sin impactos por fuera): si no, `fib(1)` y `fib(2)` compartirían variables. ⚠️ Se instancia **en la llamada, no en la declaración**.

### ¿Qué enclosing tiene el entorno de una invocación? (léxico, otra vez)

Opción correcta: **el entorno de la DECLARACIÓN** (no el de la invocación). Pista del profe: *"recordemos que estamos en un scope léxico… no quiero depender del runtime"*, y *"pensémoslo con variables: `var x = 2; print x;` (funciona) vs `print x; var x = 2;` (falla)"* → importa el orden **léxico**, o sea, la declaración.

### Closures (concepto #1 de funciones)

Problema: las funciones locales anidadas. `inner` declarada dentro de `outer`: el entorno de `outer` (con sus variables) es **efímero** — se descarta al salir del bloque/invocación, pero `inner` necesita seguir accediendo.

Solución: **la función anidada CAPTURA el entorno al momento de la declaración antes de que el intérprete lo descarte**.

Vocabulario preciso (⚠️ trabalenguas que el profe quiere ver entendido):
- **Enclosing**: propiedad de la *estructura de datos* (todo entorno tiene un padre, menos el global).
- **Closure**: propiedad de la *función* (captura el entorno en su declaración).

Paso a paso (lámina 102, para recitar):
1. Estoy bajo un entorno y declaro una función.
2. Esa función **captura** ese entorno tal cual está.
3. Más adelante, la función es invocada.
4. El cuerpo tiene que correr en su propio entorno.
5. Instancio un entorno nuevo, único para esta invocación.
6. Ese entorno necesita un padre.
7. **Uso el closure de la función como enclosing del entorno de la invocación.**

💎 *"Este es un gran comienzo para lo que luego se puede convertir en POO: al tener una manera de capturar estado en ciertas regiones, podemos tener distintas instancias de clases con su propio estado interno"* (closure = objeto minimalista).

Ejemplo canónico: `counter_factory()` → cada `counter_a` / `counter_b` captura su propia `x`; sobreviven al retorno de la factory e imprimen 1, 2 independientes.

🧠 *"Cada llamado tiene su propia cajita (entorno de invocación), y la función tiene un cable que apunta a la caja grande que existía cuando nació (closure)."*

### Llamadas

En el parser: *busco algo seguido de argumentos entre paréntesis* (cualquier expresión llamable + `(args)`). En la ejecución: chequear que **sea llamable** y que la **aridad** (cantidad de argumentos) sea correcta. 🆚 Hay lenguajes que no chequean aridad: completan con `undefined` o ignoran de más (JS) — decisión de lenguaje.

### Return

- Implementación: **excepción `ReturnValue`** que escapa desde donde estemos (no es prolijo, pero funciona: el `return` puede estar en cualquier lugar, incluso dentro de un `while`). `__call__` hace `try/except ReturnValue: return return_value.value`, y si no saltó nada → `return None` (nil).
- ⚠️ Lox es dinámico: **toda función retorna nulo implícitamente** si no tiene return. 🆚 En un lenguaje estático existen las `void` verdaderas (usar su resultado es error).

### El bug de closures (puente al análisis semántico)

```lox
var a = "global";
{
  fun showA() { print a; }
  showA();          // imprime "global" ✓
  var a = "block";  // shadowing en el bloque... 
  showA();          // ¡imprime "block" ✗! Debería ser "global"
}
```

- **Qué debería imprimir**: global, global. **Qué imprime**: global, block. **Por qué**: se nos **modificó el scope durante la ejecución** — *es un scope dinámico, cuando debería ser estático*. La función capturó **el entorno global por referencia** (mutable), y al declarar `var a` dentro de… (en plox el bug concreto: `var a = "block"` reescribe el diccionario del entorno capturado).
- 🆚 Rust: captura el **binding específico** (nombre+valor) → "global, global". 🆚 Python: captura solo el **nombre** y evalúa al último momento → "global, block". (¡Python tiene el mismo "bug"! — es su semántica declarada; en Lox viola sus propias reglas.)

---

## 13. Análisis semántico y el Resolver

### Qué es y dónde va

💎 *"Entre el parser y el interpreter tenemos una esfera que nos quedó por explorar antes del runtime: la semántica. **Antes de la ejecución ya podemos ir extrayendo el significado** de lo que el programador quiso hacer"*.

Es una **pasada extra (o varias) sobre el AST**, después del parseo y antes del intérprete:

```python
tokens     = scanner.scan(user_input)
statements = parser.parse(tokens)
resolver.resolve(statements)      # ← nuevo
interpreter.interpret(statements)
```

**Qué se puede hacer acá** (ejemplos del curso):
- Chequeo de tipos en lenguajes de tipado estático.
- Errores que no dependen de la ejecución: variables no definidas (`'y' is not defined`), no utilizadas (`'x' is assigned a value but never used`), ramas de control de flujo que no se ejecutan (`if (False) print(x)`).
- Optimizaciones en el AST.
- **Resolver el scope estático** (lo nuestro): 💎 *"No tiene sentido delegarle al runtime que resuelva 100 veces una variable en el mismo bucle, si ya sabemos que siempre resuelve a lo mismo"*.

⚠️ **No es runtime** (disparador #4 del examen): *"Estas pasadas no ejecutan nada. No hay control de flujo ni efectos secundarios. Hay una fina línea entre el análisis semántico previo al runtime y la ejecución en sí"*.

¿Por qué no puedo ejecutar cosas acá?
- ✔ `2 + 3` → lo puedo reemplazar por `5` (determinístico, sin efectos, entorno controlado).
- ✖ `a + b` (variables) → para saber sus valores tendría que **ejecutar**, y no tengo garantía de que termine: *"no tengo manera de saber si secretamente estoy entrando en un bucle infinito: ¡me dejaría el compilador colgado para siempre!"* (→ Halting problem / teorema de Rice, sección 20).

💎 *"Yo no puedo arbitrariamente ejecutar código, solo puedo ocuparme de las expresiones que tengo garantizado saber su resultado"*.

### El Resolver (solución al bug de closures)

**Regla de oro conceptual**: un scope es un conjunto de **bindings** — cada `var` **crea un scope nuevo** (no es que cada bloque = un scope; hay tantos scopes como declaraciones). Nuestro mapeo scopes↔entornos por bloque era incorrecto: el entorno es **dinámico y mutable** (un dict), el scope es **estático**.

**No nos guardamos el scope real** (para eso habría que ejecutar: `var x = sum(1,2)`). Solo nos guardamos una cosa: 💎 ***"¿Cuánto tengo que saltar para llegar a mi variable declarada?"***

```lox
{ var x = 3; print x; }        // x a 0 saltos
{ var y = 3; { print y; } }    // y a 1 salto
var z = 3; print z;            // z está en el GLOBAL → no la resuelve el Resolver
```

Implementación:
- `self.scopes: list[dict[str, bool]]` — una **pila de diccionarios** (solo nombres, con un bool de "ya está definida o todavía no" — sirve para detectar uso antes de declaración). `begin_scope()` = push, `end_scope()` = pop, `define(name)` = meter en el scope actual (si la pila está vacía, es el global: no es responsabilidad del resolver).
- `resolve_variable_expr`: recorro `reversed(self.scopes)`; si encuentro el lexema en la posición `i`, le digo al intérprete `interpreter.resolve_depth(expr, i)`.
- El **interpreter** se guarda esa distancia y, al evaluar la VariableExpr, camina `i` entornos hacia arriba (`enclosing`) en vez de buscar dinámicamente.
- **El scope global queda dinámico a propósito**: *"es algo flexible y maleable que no queremos traernos encima"*.

🧠 Preguntas socráticas del profe que conviene poder responder: *"¿Por qué no lo resuelve el parser?"* → porque el parser solo se ocupa de la **estructura** (gramática); la resolución de bindings es semántica. *"¿Por qué no lo resuelve el interpreter?"* → porque no depende del runtime; resolverlo en análisis es trabajo ahorrado a cada ejecución.

---

## 14. Caso de estudio: LISP

Para poner en jaque los conceptos: otro paradigma, otra sintaxis, otra filosofía.

### Historia y las dos ramas

- **1936 Turing**: define la máquina mínima (cinta, leer/escribir) → énfasis en **procedimientos** y estado.
- **1936 Church** (meses antes, sin saber del otro): **cálculo lambda** — computación en términos de **funciones** puras, **sin memoria ni estado**.
- De Turing (vía von Neumann, 40s) nace la arquitectura de las primeras computadoras → paradigm **imperativo** (describir el **cómo**, control de flujo, manejo de estado). Lox y su implementación son imperativos.
- De Church nace el paradigm **declarativo** / **funcional**: enfocarse en el **qué**; sistema de transformaciones y reemplazos; `map`, `filter`, `reduce`; SQL (pedís el resultado, no el cómo).
- ⚠️ Los paradigmas **no son binarios, son un espectro**: 💎 *"Más que 'este lenguaje es de tal paradigma', pensar 'este problema lo estoy encarando un poco más…'"*. Ejemplo del curso: **nuestro intérprete** es más declarativo que nuestro parser (dispatch por **pattern matching** sobre el tipo de nodo, en vez de condicionales por todos lados). 🆚 Haskell pattern matching (`fib 0 = 0; fib 1 = 1; fib n | n >= 2 = …`).

### LISP (1950s) — ideas

- **Todo es S-Expression** (expresión simbólica): átomos (`1`) y listas (`(+ 2 3)`). 💎 *"LISP 'no tiene sintaxis': es solamente una regla — cerrar los paréntesis abiertos"* ⇒ gramática trivialmente simple:
  ```
  s-expression → list | atom ;
  list         → "(" s-expression ( s-expression )* ")" ;
  atom         → NUMBER | STRING ;
  ```
- **No hay statements, solo expresiones**: todo devuelve valor (definir una función la devuelve; un `if` devuelve su rama; un print devuelve lo que imprime). Todo es combinable. Consecuencia: **todo es expresivo y composición**.
- **Pureza/transparencia referencial**: misma entrada → misma salida, siempre; puedo **reemplazar un llamado por su resultado mentalmente**. La **inmutabilidad** está en los fundamentos. 🆚 `remove_first(lst)` con `.pop()` muta en Python; Common Lisp `(cdr lst)` devuelve sin tocar.
- **Code as Data**: con `quote` ( `' `) el código **no se evalúa** y queda como **lista manipulable**; con `eval` lo ejecuto cuando quiero. `(+ 1 1)` → 2; `(quote (+ 1 1))` → la lista `(+ 1 1)`; puedo `(car ...)` (operador), `(cdr ...)` (operandos), `(cons ...)` (rearmar), `(eval ...)`. 💎 *"Es como si tuviera todo mi scanner y mi parser a disposición, en runtime"* — rompe la separación de fases.
- **Homoiconicidad** ⚠️ término clave: *"el código se escribe de la misma manera que se representa internamente"*: S-expressions (usuario) ↔ AST (intérprete). Ambos son árboles. Bonus: la desambiguación de precedencia del parser de Lox es innecesaria — queda delegada al programador (prefix explícito: `(- (+ 1 (* 2 3)) 4)` — `trace` muestra el orden de evaluación).
- **Meta-programación**: código que modifica código (no el resultado del código). Casos de uso del profe: wantas ajustar una librería JS sin abrir un PR; o un LLM que modifica funciones "a ciegas" sin noción de sintaxis correcta.
- **Macros**: funciones especiales que **reciben código crudo y devuelven código transformadо** — se agregan **nuevas sintaxis** al lenguaje. `my-and-macro` vs `my-and-fn` (la función me obliga a quotear args; el macro no). Extremo: **Racket** propone diseñar un **DSL para cada problema** dentro del mismo lenguaje (ajedrez: no strings sueltos, un DSL de ajedrez). Hay libs de todo: comprehensions, infix, CLOS (objetos), interpolación de strings.
- **Evaluador meta-circular**: un evaluador de LISP **escrito en LISP** — 💎 *"Las semánticas del lenguaje pueden ser definidas usando el mismo lenguaje"*. Con ~7 axiomas se llega a `eval`. **Peter Norvig, `lis.py`: menos de 150 líneas, lenguaje Turing-completo entero.** 🆚 Pedirle lo mismo a C = implementar un parser y compilador enteros.
- REPL con debugger (Common Lisp redefine funciones desde el REPL mismo — ejemplo `evenp` vs `even`) → pensar el programa **"de abajo para arriba"** (piezas chicas combinables) vs descomposición top-down.

---

## 15. Compilando a bytecode (ploxb)

### Por qué: performance y niveles

De Lox al metal: plox ejecuta Python que ejecuta CPython que ejecuta C. Cada pasito agrega tiempo. 💎 *"Mientras más lejos de la CPU, más lenta es mi implementación"* — trade-off entre **overhead mental** (comodidad) y **overhead de velocidad**.

### ¿Dónde ataca ploxb?

Dos mejoras posibles: (1) re-hacer el intérprete en C (visión panorámica); (2) **cambiar las técnicas** (visión particular): nosotros **nunca traducimos** — solo convertimos texto en un AST y lo ejecutamos tal cual. ploxb toma (2): mismo lenguaje de implementación (Python), pero introduce **la traducción**: 💎 *"Una vez que tengo los tokens, ¿cómo emito código?"*.

### Representaciones Intermedias (IRs)

💎 *"Las ideas del usuario las podemos guardar en lo que querramos"*: las IRs son **recortes del programa** con su propia perspectiva (AST = estructura; bytecode = instrucciones ejecutables).

| IR | Pros | Contras |
|---|---|---|
| **AST** | Comprensible, súper portable (corre donde corre Python) | No eficiente (objetos dispersos, sin localidad espacial, sin uso de caché); no se presta a optimizar (difícil mover nodos) |
| **Código máquina** | Lo más rápido que hay | Nada portable (un compilador por arquitectura); insoportable de escribir/leer |
| **Bytecode** (en el medio) | Lineal, bytes **re-ordenables** ⇒ optimizable; ejecución = leer linealmente; portable si implementás la VM | Necesita una VM |

- **Bytecode**: *"conjunto denso de instrucciones binarias, secuencial — una seguidilla de bytes donde a cada uno le damos significado"*. Parecido a assembly pero **inventado**: un **instruction set para una arquitectura de fantasía**. Donde corra la VM, corre mi código: no pierdo portabilidad, no me ahogo en particularidades de cada CPU.
- ⚠️ Diferencia entre el `.s` de C (IR **visible**, paso separado: compilar ≠ ejecutar) y el AST de plox (IR **en memoria, acoplada** a la ejecución: *"si corto mi intérprete por la mitad, no me queda nada en mano"*). ploxb **desacopla almacenamiento del código de su ejecución**.
- Bonus conceptual: la IR ideal no está fuerte-acoplada ni al origen ni al destino → libertad de optimizar mientras preserve lo que el usuario quiso expresar. Ejemplo chico que ya vivimos: `for` se parsea como `while` y el usuario no se entera.
- Al tener generación de código explícita, **la barrera compilación/ejecución se vuelve tangible** (en plox era difusa).

### Estructura del pipeline

```python
tokens = scanner.scan(user_input)     # re-usamos el Scanner del intérprete (mismo lenguaje fuente)
chunk  = compiler.compile(tokens)     # ← Parser + emisión en UN solo paso
VM.run(chunk)
```

- **Single-pass compiler**: pasamos **directamente de tokens a bytecode**, sin AST en el medio. (Alternativa: parser → AST → generador de código; permite ver el programa entero, múltiples pasadas, más optimización — nosotros no.)
- El **Compiler** reemplaza al Parser y tiene **dos responsabilidades**: *parsear los tokens para entender lo que significan* y **emitir las instrucciones que generan**. 💎 *"Parseamos el código en el orden que está escrito, y emitimos las instrucciones en el orden que tienen que ser ejecutadas"*.
- Parsing esta vez con **Pratt parser** (tabla declarativa de precedencias, en vez de funciones por regla).

### Instrucciones, OpCodes y Chunks

- Una instrucción = **1 byte de OpCode** (discriminador: qué operación es) + operandos.
- Los operandos pueden ser **índices**: no guardamos la constante en la instrucción (los valores varían de tamaño → difícil de alinear) → **pool de constantes** en un array aparte, y la instrucción guarda el **índice**.
- **Chunk** = porción entera de bytecode: `bytes` (secuencia de instrucciones) + `constants` (pool). 💎 *"Llegamos a una serialización compacta de nuestro AST: redujimos toda la jerarquía de clases de Expr.py y Stmt.py a solamente dos arrays"*.

### VM

- La ejecución es el patrón de siempre 💎 (*"un while True con un switch gigante… No hay magia: es siempre reconocimiento de patrones y definir comportamiento"*): un **puntero `ip`** a la siguiente instrucción; leo byte, match, ejecuto lógica, sigo.
- **Stack**: reemplaza a las variables de Python donde guardábamos resultados intermedios. 💎 *"Frente a mis instrucciones lineales, busco una estructura lineal — lo que usan los chips por dentro"*. `push`/`pop` (+ underflow error — *"no debería pasar nunca!!"*); la pila ES la memoria de nuestra máquina (cosas de **esta** ejecución).
- **Stack effect (SE)** ⚠️: cada instrucción declara cuánto cambia la pila. `OP_CONSTANT` SE +1 (carga desde el pool); `OP_ADD` SE −1 (toma 2, deja 1). Regla general: **una expresión tiene SE de +1** (siempre se reduce a un valor que queda para quien venga); **un statement tiene SE 0** (efectos, no valores — no hay nada para empujar).
- Ejemplos de emisión:
  - `2 + 2;` → `OP_CONSTANT<2> OP_CONSTANT<2> OP_ADD` (+ lo que sigue).
  - `-7;` → `OP_CONSTANT<7> OP_NEGATE` — ¡el menos **no** es parte del literal!
  - `!true;` → `OP_TRUE OP_NOT` (los booleanos tienen instrucciones dedicadas, ni pasan por el pool).
  - `<expr>;` (expression statement) → compilar expresión + `OP_POP`.
  - `print <expr>;` → la expresión deja el valor, `OP_PRINT` lo imprime **y lo remueve** → `print 2; print 2; print 2;` no agranda ni achica el stack.
  - Todo programa arranca con un `OP_RETURN` implícito.


<img width="880" height="308" alt="image" src="https://github.com/user-attachments/assets/40fda256-8fce-4897-ab82-36bc46930e9f" />


/


---

## 16. Compilando variables y control de flujo

### Variables globales (late-bound)

⚠️ Aunque el scope de Lox es léxico, **las globales son late-bound: se resuelven dinámicamente en runtime → son responsabilidad de la VM, no del compilador**. (Por eso `{ fun f() { print a; } var a = "v"; f(); }` funciona en lox y CPython lo hace similar con su `globals` dict.)

- Colección nueva en runtime: `self.globals = {}`.
- Instrucciones (todas operan sobre **nombres en el pool de constantes**):
  - `var x = "a";` → `OP_CONSTANT<'a'>` (compilar el valor, expresión normal) + `OP_DEFINE_GLOBAL<x>` (pop del valor + binding en tabla).
  - `print x;` → `OP_GET_GLOBAL<x>` (busca en tabla, empuja) + `OP_PRINT`.
  - `x = "b";` → `OP_CONSTANT<'b'>` + `OP_SET_GLOBAL<x>` + **`OP_POP`** — ⚠️ ¿por qué pop? Porque la asignación **es expresión** (deja el valor asignado en la pila, SE +1) pero acá está en un expression statement (SE total 0). Y por eso `x = y = 2` funciona: SET deja el valor.
  - `x = "b";` en una expresión mayor **no** popea: para quien lo use.

### Variables locales (resueltas en compilación)

- **No son late-bound**: igual que con el Resolver de plox, las resolvemos **antes del runtime** ⇒ el trabajo va al compilador, y *"todo lo que hagamos en el compilador es trabajo que le ahorramos al runtime"* (compilación un poco más lenta, programa más rápido). ⚠️ Consecuencia semántica observable: en bloques, **toda variable local debe ser declarada antes de ser usada** (el orden importa en tiempo de compilación).
- ¿Dónde viven? **En el stack**, en posiciones que **el compilador puede conocer exactamente**, porque lleva la cuenta de todas las instrucciones emitidas y sus stack effects: 💎 *"el compilador lleva su propio stack falso — no le importa si 1+2 da 3, solo que va a depositar algo en el stack"*.
- Instrucciones nuevas: `OP_GET_LOCAL<slot>` / `OP_SET_LOCAL<slot>` — operan sobre **una posición arbitraria del stack** (vs OP_ADD que opera en la cima, OP_CONSTANT sobre el pool, OP_DEFINE_GLOBAL sobre la tabla de globales).
- Ejemplo: `{ var x = 0; var y = 1 + 2; print y; }` → al llegar al print, el compilador **asegura** que `y` está en la slot 1 del stack de ese frame; emite `OP_GET_LOCAL<@1>`.
- Contexto del compilador (`CompilerContext.py`): registro de variables locales declaradas y nivel de anidamiento (por los bloques).
- **Bloques** `{ stmts }` → sintaxis para anidar scopes; cada var local ocupa su slot; al salir del bloque se "desapilan" (el contador de locals retrocede).

### Saltos: if, lógicos y while

El modelo mental cambia: el flujo es **concreto** — un puntero `ip` y mecanismos para **posicionarlo en cualquier byte**. (En plox hacíamos `if` con un `if` de Python; acá el salto se codea explícitamente.)

- Instrucciones: `OP_JUMP<N>` y `OP_JUMP_IF_FALSE<N>` (operan sobre **offsets** = N instrucciones a saltar; `READ_WORD()` = 2 bytes).
- `OP_JUMP_IF_FALSE` mira el **tope** del stack (peek, sin pop): si no es truthy, `ip += offset`.
- ⚠️ Problema del single-pass: ¡no sé cuánto saltar cuando emito el salto (todavía no compilé el cuerpo)! Solución: **backpatching**:
  1. Emisión con placeholder (`emit_jump_operand` escribe `0xFF 0xFF` y devuelve la posición).
  2. Sigo compilando el cuerpo/else.
  3. `patch_jump(pos)`: escribo atrás el offset real (`len(chunk) - pos - 2`), dividido en dos bytes (>> 8 y & 0xFF).
  - Por eso el operando son **2 bytes** (un byte no alcanza para saltar cuerpos largos).
- `while`: la misma idea **al revés** — un `OP_LOOP<N>` que **retrocede** el ip. No hace falta backpatching: me guardo la posición del inicio de la condición **antes** de compilar el cuerpo, y computo el offset al final.
- El `if` completo deja la pila balanceada: condición → JUMP_IF_FALSE (deja el valor, la rama lo popea) …
- `for` en ploxb: mismo truco — se **desugarea** a bloque + var + while + asignación al compilar.

---

## 17. Compilando funciones: call frames y upvalues

Con esto ploxb alcanza la misma funcionalidad que plox. ⚠️ *"Acá se nos va a romper muchísimo el modelo mental… pero no tenemos que perder de vista lo básico: VM, chunk, stack, ip"*.

### Múltiples chunks

- Una función = lógica reutilizable + saltar de un chunk a otro y volver. **Cada función compila a su propio chunk** (`Function`: `name`, `chunk`, `arity`). 💎 *"Similar a cómo se compila C a assembly, donde TODO, incluso el script del nivel más alto, es una función"*.
- Al cruzarme `fun`: instancio **un nuevo Compiler dentro del existente**, compilo el cuerpo en el chunk de esa Function, y cuando termina retomo: agrego la función al **pool de constantes** del outer (¡es data estática conocible en compilación, como un literal! — nombre, bytes y aridad no dependen del runtime) y emito `OP_CLOSURE<fn>` + `OP_DEFINE_GLOBAL<'square'>` (o local correspondiente).
- En runtime, `OP_CLOSURE` (sin closures todavía) = "cargar el literal": tomar la función del pool y pushearla.
- El `return` implícito final: si el cuerpo no tuvo return, el compilador emite `OP_NIL OP_RETURN` como failsafe — de nuevo "toda función devuelve nil".

### El bug de los 256 argumentos

`OP_CALL<N args>` — el operando es 1 byte ⇒ límite 256. plox no lo tenía, ploxb sí → mismo programa, distinto resultado → **se rompió la Regla de Oro** (→ sección 3 para el análisis completo de las 3 alternativas).

### Call frames ⚠️ (el problema del stack compartido)

- La VM tiene **UN solo stack** para toda la ejecución, pero ahora salta entre chunks.
- Problema: ya no puedo asegurar la **posición absoluta** de las variables locales — `sum()` puede llamarse en contextos con distintos profundidad de stack (`[a, c, d]` vs `[a, b, c, d]`). Solo puedo asegurar la **posición relativa** respecto al tope en el momento de la llamada.
- Solución: **CallFrame** — al entrar en un chunk, nuevo marco con referencia a dónde estaba el tope del stack de quien llama (`slots_base`), su chunk y su ip propio. La función corre con "una ventanita" del stack: desde la posición de la llamada hacia arriba. `OP_GET_LOCAL<@n>` ahora lee en `stack[slots_base + n]`.
- `OP_RETURN`: desapilo el frame, **restauro el stack** al estado previo a la invocación (evita fugas de locales), puseo el valor de retorno (o nil) y sigo el caller desde donde estaba.
- 🧠 *"Marco análogo a los entornos de plox: una cosa por encima de otra, referenciando a la anterior; todo apilable."*

### Closures compilados: el problema otra vez

Reaparecen las dos necesidades (con formas nuevas):
1. Una función usa variables **declaradas antes** que ella → con call frames, su ventanita del stack **no incluye** lo anterior a la llamada.
2. Una función anidada debe **sobrevivir** al `OP_RETURN` de su outer → pero OP_RETURN **descarta** el stack de la invocación (justo lo que queremos evitar). ⚠️ Y no lo resolvemos "guardando todo": *son pocos los casos, y hacerlo general enlentecería el uso de funciones/variables, que queremos lo más rápido posible*.

Solución (inspirada en la **VM de Lua**):
- Objeto **Closure** = función viva en runtime: envuelve la `Function` cruda del pool. `OP_CLOSURE` ya no es un load trivial: crea el closure y lo llena de información.
- **Upvalues** ⚠️ término clave: 💎 *"desde el punto de vista de una función, un upvalue no es ni una variable local propia, ni una global: es **toda variable local externa que la función usa**"* — variables locales de otros frames.
- Hay que **capturarlos antes de que sean descartados del stack** (el closure guarda una referencia viva al slot).
- En ploxb esto rompe la simetría con plox: el "closure" de plox era un entorno (dict) capturado; acá es una lista de referencias a slots del stack, más `OP_GET_UPVALUE/SET_UPVALUE`.

---

## 18. Optimizaciones

**Definición general**: *"tomar un programa y hacerlo más rápido"* — o más precisamente: **mejorar un programa en UNA dimensión** (tiempo de ejecución, tiempo de compilación, uso de memoria…). Y en nuestro caso hay **dos programas candidatos**: nuestra implementación, y el código del usuario.

### Cómo encarar optimizar la implementación (método)

1. **Es una ciencia empírica** 💎 *premature optimization is the root of all evil* → observar con **profilers** frente a **benchmarks**.
2. **Benchmarks = tests, pero de performance** (no de correctitud). Probar distintas facetas (estado, aritmética, bucles). Y ojo con **regresiones**: puede que mejorar sumas empeore bucles.
3. Apuntar siempre al **cuello de botella** — no optimizar lugares sin impacto tangible.
4. Ejemplo práctico del curso: `loops.lox` → `cProfile` muestra que la VM come todo (esperable: compilar es fracción vs ejecutar); `line_profiler` muestra que el `match` pisa todos los `case` en cada instrucción; → **dispatch table** de instrucciones; → re-benchmark: mejoró; → confirmar pruebas de correctitud y que **otros benchmarks no retrocedieron**. Herramienta citada: `hyperfine`.
5. (Para el TP: gráficos y análisis, comparar contra otras implementaciones y contra la entrega anterior.)

### Optimizar el código del usuario (sobre las IRs)

💎 *"Las optimizaciones son algoritmos que necesitan información del programa, y las IRs son recortes del programa que nos otorgan esa información"*. Proceso iterativo: AST → optimizar → bytecode → optimizar → VM (`ast_optimizer.optimize(statements)` y `bytecode_optimizer.optimize(chunk)` en el pipeline).

⚠️ Regla inquebrantable: **toda optimización preserva el significado** (los tests de correctitud siguen pasando; el programa post-optimización corre *"como si"* fuese el original).

Las técnicas:

| Técnica | Idea | Ejemplo | Cuidados |
|---|---|---|---|
| **Constant folding** | Plegar aritmética de constantes en compilación | `0 * x → 0`; pre-concatenar strings; `SECONDS*MINUTES*HOURS` | Solo si sé que **no se re-asigna**; el resultado debe ser **idéntico** al de runtime (misma precisión, mismos casos bordes — ej: floats) |
| **Strength reduction** | El caso especial es más barato que el genérico | `x**2` como `x*x`; 🆚 C: `x*2 == x<<1`, `x/8 == x>>3`, `x%4 == x&3` | Muy relevante al elegir instrucciones según la **arquitectura objetivo** |
| **Loop unrolling** | Si el overhead del bucle (chequeo+incremento) pesa más que el cuerpo, menos iteraciones con más trabajo cada una | `for x<100` → `for x<100; x+=5` con 5 printf | **No siempre optimiza** — depende del peso del cuerpo; típico flag dedicado; sin heurística simple |
| **Function inlining** | Funciones chicas: copiar el cuerpo y ahorrarse setup de parámetros/instanciación | `square(i)` → `i*i` | No universal; 🆚 Rust permite **hintear** al compilador |
| **Dead code elimination** | Código que nunca se ejecuta → no compilarlo | lo post-return: `char* x = "¿para qué compilarme?";` | Ahorra almacenamiento y overhead |
| **Code hoisting** | Código constante dentro de un bucle → sacarlo afuera | `t = x*y; for… arr[t] = i` | 💎 *"Esta optimización ya la conocemos: es meramente una buena práctica de programación"* — mejor que la haga el programador que esperar al compilador |

⚠️ Insight sobre comportamiento no definido: los huecos de UB son **candidatos ideales para optimizar** — como el lenguaje no dictamina qué pasa, cada compilador puede asumir lo que más le convenga (una optimización que no existiría con reglas estrictas).

### Perspectiva (meta-lecciones — muy orales)

- **Trade-off compilación vs ejecución**: 💎 *"Todo lo que se haga en tiempo de compilación es trabajo que no hay que hacer en tiempo de ejecución"*. El binario final se compila 1 vez y corre miles; pero **en desarrollo** a veces conviene priorizar debugging/tiempo de compilado y dejar las optimizaciones para CI/producción.
- **El orden de aplicar optimizaciones importa** (A→B→C ≠ A→C→B) — problema combinacional sin solución óptima simple. Unas descubren otras.
- 💎 *"Resolver el problema en el **nivel de abstracción más alto posible**"*: una optimización en el AST (sacar código no usado) tiene más impacto que una en la emisión (sacar un byte redundante).
- **El límite**: si el usuario hizo un bucle cuadrático donde había uno lineal, *ninguna* optimización nuestra lo salva — la mejor manera de mejorar su programa es **reescribirlo**. → Esto es hablar de **sistemas**: cada módulo cumpliendo su rol lo mejor posible, dándole a la siguiente fase la información más pulida.

🆚 Videos recomendados del curso (lenguajes productivos): "Demystifying Python's Internals" (Zeeff), "Zig Compiler Internals" (Kelley), "Rust Compiler Overview" (Nethercote), "Understanding the Go Compiler" (Espino), y *"The Art of Code"* (Jakob Strunk).

---

## 19. Computabilidad: de Boole a Turing

### Tesis cultural del curso

💎 *"La computadora no es un invento tradicional: no hay una linealidad 'A se inspiró en B'. La computación es más parecida a la matemática: **algo que se descubre**, no que se inventa"*. Por eso hay un **límite inherente**: no va a llegar el día en que alguien invente una computadora que pueda hacer "más" que lo que ya se puede.

### Lovelace & Babbage (1800s)

- **1822 Difference Engine** (Babbage): calculadora mecánica de tablas — **no** era una computadora: un solo propósito, un solo dominio, un algoritmo mecanizado.
- **1837 Analytical Engine**: máquina a vapor con arquitectura **virtualmente idéntica a una computadora moderna**: procesador (unidad aritmética), memoria (1000 números × 40 dígitos **decimales**), control de flujo (ciclos, condicionales, saltos), I/O (tarjetas perforadas para programa y datos, impresora). 💎 *"¡Es una computadora Turing-completa! 100 años antes de que exista la idea"*.
- **1843 Ada Lovelace**: primer programa (imaginario) — números de Bernoulli. Babbage solo aritmética; Lovelace **abstrajo y generalizó** (pensamiento simbólico): 💎 *"Al manipular símbolos mediante reglas precisas, es posible automatizar el procesamiento de **cualquier tipo** de información"*.
- No tuvieron éxito en su época; recién se re-canonizan en los 1930s.

### Álgebra booleana (1854, George Boole)

- 💎 Codificación de la lógica: los **silogismos aristotélicos se escriben como fórmulas**. (Todas las personas son mortales ∧ Sócrates es persona → Sócrates es mortal = `P·M=P, S·P=S ⊢ S·M=S`.) Boole incentivado por De Morgan (¡mentor de Lovelace!).
- Reinterpretado a **lógica proposicional**: no "una clase contiene otra" sino "una proposición es verdadera" con **dos valores**: 1/0. Ej: `1 AND 0 AND 1 = 0`.
- 🧠 *"Con solamente dos valores y algunos operadores, se pueden hacer infinitas combinaciones"*. Braille, morse, lógica → todo reducible a verdadero/falso.

### Compuertas lógicas (Shannon, 1937)

- Cable con corriente / sin corriente = 1/0 → el álgebra de Boole se **materializa en circuitos**. La relación la trazó **Claude Shannon** (tesis de 1937, *Master's thesis* — la tesis más importante del siglo según EE Times).
- 💎 *"Por más que hoy nos parezca intuitiva, nadie la trazó por casi 100 años"*.
- Compuertas (AND, OR, NOT, y funcionales completas como NAND/NOR) = bloques con los que se arma todo.
- **Sumar 1 bit** = XOR (sum) + AND (carry) — media suma. Encadenando → sumadores de N bits.
- **Memoria** = flip-flop: oscilador (reloj) + un OR que se llama a sí mismo (latch) → 💎 *"retener el estado presente, que afecte el estado futuro"*.
- Procesador + memoria + control de flujo + I/O → computadora. 💎 *"Si tenés un 1 y un 0, y formas de combinarlos, ya tenés compuertas lógicas; y si tenés compuertas lógicas, tenés una computadora"*. Manifestación física indiferente: electricidad, vapor, piedras, lápiz y papel (*"modelos arriba de modelos"*).


<img width="1614" height="654" alt="image" src="https://github.com/user-attachments/assets/6eb45ef2-453e-49d9-8b11-5142690595da" />



### Teoría de la computación — 3 ramas

| Rama | Pregunta |
|---|---|
| **Complejidad computacional** | ¿Qué diferencia los problemas fáciles de los difíciles? (¡todavía no sabemos!) |
| **Computabilidad** | ¿La solución **existe**? Antes de buscar el algoritmo, ¿se puede? Modelo la computación en sí |
| **Lenguajes formales y autómatas** | Definir formalmente los modelos computacionales y estudiar sus atributos |

El punto de partida del curso es la computabilidad; de ahí se ramifica.

---

## 20. El Halting Problem y Gödel

### Contexto matemático

1. **Ecuaciones diofánticas** (~250 d.C. Diofanto): `X² + Y² = Z²` tiene infinitas soluciones (3,4,5); `X³ + Y³ = Z³` no tiene (demostrado); **Último teorema de Fermat** (1637): `Xⁿ + Yⁿ = Zⁿ` no tiene solución para n>2. Fermat **nunca lo demostró** → era una **conjetura** (supuesto), no un teorema (cierto). Probar que NO tiene soluciones es más difícil que encontrar una. 💎 *"¿Qué es lo que hace que un problema sea o no solucionable?"*
2. **Hilbert 1900 — Entscheidungsproblem**: no una ecuación, **todas**: *"idear un proceso que, en un número finito de operaciones, determine si la ecuación es resoluble"*. Ojo: busca un algoritmo de **decidibilidad** (sí/no tiene solución), no de solucionabilidad.
3. Crisis fundacional: la matemática se sentía **consistente** (todo lo que produce es verdadero) y **completa** (todo lo verdadero es producto del sistema). **Russell 1902** (el conjunto de todos los conjuntos) pincha el globo. Hilbert obsesionado: 💎 *"We must know, we will know"* → programa de Hilbert (1928): fundaciones consistentes, completas y **decidibles**.
4. **Gödel 1931 — teoremas de incompletitud**: un sistema lo suficientemente poderoso (que contenga aritmética básica) **no puede ser consistente y completo a la vez**. Construye la frase *"esta afirmación no puede demostrarse dentro de este sistema"*: si el sistema la probara, contradicción; si no, es verdadera pero indemostrable. → No existen las fundaciones que buscaba Hilbert, y vale para **todos los tipos de sistemas**.
5. Consecuencia: se separa **"es cierto"** de **"puedo demostrar que es cierto"** (igual que el programa vs su significado). Sobre Fermat: (a) cierto y demostrable, (b) falso y demostrable, (c) **cierto e indemostrable** — se abrió la tercer posibilidad. 💎 Bonus: Fermat fue demostrado cierto en 1995, 350 años después — pero la conclusión de Gödel sigue en pie: **no podríamos haber encontrado un algoritmo que determine su solucionabilidad** sin trabajar el problema genuinamente. *"La solución queda desacoplada de su obtención"*.

### Turing 1936 y Church

- El trabajo de Gödel no resuelve el Entscheidungsproblem del todo. **Turing** (*On Computable Numbers…*, 1936) demuestra que **ese procedimiento no puede existir**. Church en paralelo llega a la misma conclusión con el **cálculo lambda**.
- Época: *"computador"* era **una ocupación** (persona siguiendo reglas fijas). Turing: desmenuzar lo que hace una computadora humana a **operaciones elementales**: (a) leer/escribir un símbolo (con uno solo basta), (b) tomar decisiones según el símbolo actual y el previamente leído. Máquina = cinta de símbolos + configuración/tabla de reglas + arrancar.
- **Máquina de Turing (TM)**: modelo preciso de "algoritmo". 💎 *"Cualquier algoritmo que se nos pueda ocurrir puede ser reducido a acciones de una TM"*.
- **Tesis Church-Turing**: 💎 *"Todo proceso que pueda considerarse efectivamente calculable puede ser realizado por una máquina de Turing, o expresado en el cálculo lambda"*. Ambos demostraron la **equivalencia en potencia** de sus modelos, y que **capturan** la noción informal de "efectivamente computable". ⚠️ Es una **tesis, no un teorema**, porque ata nociones informales (lo calculable — "lo que se puede hacer en lápiz y papel") a sistemas formales (lo computable).

### El Halting Problem (prueba por absurdo — saberla contar)

Pregunta: 💎 *"¿Esta máquina, frente a cualquier entrada, termina su ejecución?"* (el Entscheidungsproblem traducido al dominio de Turing).

1. Supongamos que existe **H(programa, entrada)**: oráculo que **nunca se equivoca**: devuelve True si el programa termina, False si entra en bucle infinito. (No sabemos cómo, no ejecuta: **predice**.)
2. Construyo **D(fn)**: `if H(fn, fn): while True: pass` `else: return` — D hace **exactamente lo contrario** de lo que H predice.
3. ¿Qué pasa con **D(D)**?
   - Si H dice "D corre para siempre" → D(D) **termina** → H se equivocó.
   - Si H dice "D termina" → D(D) **entra en bucle** → H se equivocó.
4. **Paradoja** → H es **imposible de construir**. Como encontramos al menos un programa sobre el que no podemos decidir, **el método universal no existe**.

Conclusiones:
- 💎 *"Una computadora que hace todo lo que hace una TM es una **máquina universal**: ya puedo computar todos los problemas computables"*.
- Hay problemas que ninguna computadora podrá resolver (Halting, Entscheidungs).
- *"Todo lo calculable por un humano es computable por una máquina y viceversa — pero tienen el mismo límite"*.
- 💎 *"No hay atajos: para resolver problemas hay que trabajarlos. No hay manera de construir un oráculo que me diga de antemano el resultado de un cómputo"*.

### Teorema de Rice (generalización, 🍚 "de más")

**Rice 1951**: 💎 *"Las propiedades semánticas no triviales de un programa son **indecidibles** — dado un programa, sin ejecutarlo, no te puedo asegurar lo que significa"*.
- Explica por qué **no podíamos ejecutar código en el análisis semántico**: el Resolver dice "a cuántos saltos" está la variable, no su valor; las optimizaciones atacan operaciones triviales (`1+2`) no generales (`a+b`).
- Si pudiéramos observar el significado: sabríamos si un programa termina; detectarían virus sin heurísticas; resolveríamos **todos los bugs** (un bug es una propiedad semántica).
- 💎 *"Ninguna computadora puede predecir su propio comportamiento, solo hacen lo que le pedimos. Pero los programadores no sabemos qué hizo la computadora hasta que no la ejecutemos"* (paradoja hermosa).

### Complejidad (cierre)

La TM es un **diseño de fantasía** (memoria infinita, todo el tiempo del mundo). Límite **práctico**: de lo resoluble, ¿hay problemas más difíciles que otros? → clases de complejidad: **P** (resoluble polinomial), **NP** (verificable polinomial), **NP-Hard** (más difícil aún). El Halting problem es NP-Hard: 💎 *"Incluso si resolvemos P vs NP, este tipo de problemas queda fuera de lo computable"*. El curso también menciona "tractability" (manejabilidad).

---

## 21. Juntando todo: autómatas ↔ fases (la lámina final)

**La gran síntesis de la materia** — aparece el isomorfismo entre las 3 fases de nuestra implementación, los 3 modelos computacionales y los 3 niveles de Chomsky:

| Fase | Lenguaje formal (Chomsky) | Autómata mínimo que lo reconoce | ¿Decidible? | Complejidad |
|---|---|---|---|---|
| **Léxico** (scanner) | **Regular** | **Autómata finito** (memoria constante, solo sé dónde estoy parado) | ✔ Decidible | Lineal |
| **Sintaxis** (parser) | **Libre de contexto** | **Autómata de pila** (LIFO: puedo recordar los `(` que leí) | ✔ Decidible | Polinomial |
| **Semántica** (runtime) | **Recursivamente enumerable** | **Máquina de Turing** (memoria ilimitada) | ✖ **Indecidible** | Ni P ni NP |

Cómo contarla:
- **Escaneo = autómata finito**: estados de aceptación/rechazo, recorro carácter por carácter, ¿el nuevo estado es válido? El scanner **es** una máquina de estados (el "botón on/off" es el ejemplo minimalista). Construye el léxico de Lox: un **lenguaje formal** (alfabeto: todos los caracteres del teclado; gramática: léxica de Lox; cadenas: tokens válidos).
- ¿Por qué no alcanza el autómata finito para el parseo? `sum(1, sum(2, 3))`: hay que **acordarse** cuántos `(` leí, y el autómata finito **solo sabe dónde está parado** → necesito la **pila** → autómata de pila (el stack de verdad de nuestros parsers recursivos coincide, otra vez).
- **Semántica = TM**: agregándole memoria ilimitada a la pila. Ejemplo de lenguaje formal acá: alfabeto = oraciones válidas de Lox; cadenas = ASTs (todos los programas escribibles); lenguaje deseado = "el programa es correcto" (semántica). ⚠️ *"Es mucho más abstracto: ¿hace este programa lo que yo quiero que haga? — pregunta abierta"*. Y es **indecidible** (Rice).
- Escalera de modelos = escalera de poder: botón → autómata finito → de pila → TM. **Justo en el umbral** vive la TM: *"el modelo que vive entre lo resoluble definitivamente y lo irresoluble"* (de ahí se despega el estudio de los modelos computacionales y su expresividad — Gödel: cierta expresividad ⇒ no completitud).
- 💎 *"Este isomorfismo tan marcado entre gramáticas (lingüística) y modelos computacionales (¡otro campo!) refuerza nuestra idea original: **la computación se descubre, no se inventa**"*.
- Bonus: analogía **problemas ↔ lenguajes**: `es_primo(157)` no es más que preguntar si la cadena `157` pertenece al lenguaje de los primos. Conocer las herramientas con las que armamos lenguajes sirve para encarar problemas: 💎 *"No siempre tenemos que resolver todo con la herramienta más expresiva"* (¿me alcanza con una máquina de estados? ¿necesito un uso complejo de la memoria?).
- **Accidentalmente Turing-completo**: sistemas no pensados para programar (juego de la vida, Minecraft, Powerpoint) pueden simular una TM y hacer "cualquier cosa". La manera de comprobar universalidad: **intentar simular una TM en el sistema**. Práctico: con codificar lógica booleana + estado + saltos, alcanza.





### La escalera de expresividad, recapitulada (esqueleto del curso entero)

Texto → tokens (regular/autómata finito) → AST (libre de contexto/autómata de pila) → significado (TM/indecidible) → optimizaciones (solo lo decidible) → bytecode/código máquina → VM/CPU. Y en el techo de la montañita: ¿interpreto el AST o traduzco a otra IR? — dos implementaciones, **mismo significado**.

---

## 22. Vocabulario preciso

Palabras que conviene usar con propiedad en el oral (todas aparecen en el material):

- **token / lexema / literal** — trío del escaneo; maximal munch; lookahead (leer sin consumir).
- **gramática (BNF)** / regla productiva / terminales vs no-terminales.
- **precedencia** (qué resuelvo primero entre operadores distintos) / **asociatividad** (entre iguales) — izquierda/der.
- **AST**, **IR (representación intermedia)**, **chunk**, **pool de constantes**, **OpCode**.
- **binding** (asociación nombre↔valor), **entorno (environment)**, **enclosing**, **scope** (léxico/estático vs dinámico), **shadowing**, **late-bound**.
- **expresión** (valor) / **statement** (efecto) / **expression statement** (el puente) / **syntactic sugar**.
- **cierre/closure** (captura en la declaración) / **upvalue** (variable local externa usada por la función) / **aridad** (cantidad de args esperada).
- **tree-walk interpreter** / **single-pass compiler** / **Pratt parser** / **recursive descent** / **backpatching**.
- **stack effect** (+1 expresión, 0 statement, −1 para OP_ADD…), **call frame**, **dispatch table**, **computed goto** (mencionados como extra).
- **cortocircuito** (short-circuit), **truthy/falsy**, **transparencia referencial**, **inmutabilidad**, **idempotencia**.
- **homoiconicidad**, **S-expression**, **quote/eval**, **macro**, **evaluador meta-circular**.
- **optimización**: constant folding, strength reduction, loop unrolling, function inlining, dead code elimination, code hoisting; **profilers/benchmarks**; **regresión**.
- **decidibilidad** (¿puedo determinar sí/no?) vs **solucionabilidad** (¿encontrar la solución?) / **indecidible** / **computable** / **Turing-completo (universal)** / **reducción** (de un problema a otro).
- **sistema consistente / completo** (Gödel), **tesis Church-Turing**, **halting problem**, **teorema de Rice**, **P / NP / NP-Hard**, **tractabilidad**.
- **lenguaje formal** (alfabeto, gramática, cadenas) / **lenguaje regular** / **libre de contexto** / **recursivamente enumerable** / **autómata finito** / **autómata de pila** / **máquina de Turing**.
- **front-end / middle-end / back-end** / **transpilación** (tsc: TS→JS) / **bootstrapping** (gcc escrito en C; C en assembly primero; *"puede existir Lox en Lox"*).
- **comportamiento no definido (documentado)** vs **no documentado** / **dependiente de la implementación**.

🧠 *"Bootstrapping"* → el huevo y la gallina: solo necesito la **primera** versión desde abajo (assembly) para después auto-compilarme.
