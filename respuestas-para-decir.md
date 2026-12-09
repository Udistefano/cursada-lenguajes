# 🗣️ Respuestas modelo — listas para decir en el oral

> Respuestas en primera persona, cortadas como se habla, no como se escribe.
> Ajustá el vocabulario a tu boca, pero respetá los términos técnicos (son lo que evalúa).
> ⭐ = disparador anunciado textualmente por el profe.

---

## 1. ⭐ "Explicame la montañita en tus palabras"

> "La montañita es el recorrido que hace un programa desde que lo escribo hasta que se ejecuta. Empiezo en la base con texto crudo: caracteres sin ningún significado. En la subida voy entendiendo: primero **escaneo**, agrupo caracteres en tokens —ahí entiendo qué palabras usó el programador, es el léxico—; después **parseo**, agrupo tokens en una estructura válida —un AST—, y ahí ya sé qué quiso decir sintácticamente. Puede haber una pasada intermedia de **análisis semántico**, donde resuelvo cosas que no dependen de la ejecución, como dónde vive cada variable.
>
> Llego a la **cúpula**: tengo el programa comprendido. Ahí la cosa se bifurca: un **intérprete tree-walk** ejecuta desde acá, recorriendo el árbol nodo por nodo —eso es plox. O bajo del otro lado **traduciendo**: emito una representación intermedia más cercana a la máquina —bytecode, o hasta código máquina— que ejecuta una VM o el hardware —eso es ploxb, y también CPython.
>
> Y lo transversal: cada etapa es una **traducción fiel**. La regla de oro es que el **significado** —el comportamiento observable— se preserve de punta a punta, porque un mismo programa puede bajar por caminos distintos y tiene que dar el mismo resultado."

**Si sigue con** *"¿gcc recorre toda la montañita?"* → "No: sube hasta la IR y emite código máquina, pero **no ejecuta** — la ejecución la hace el SO/CPU después. CPython sube y baja hasta bytecode y ahí sí ejecuta en su VM. Markdown o HTML casi solo suben y ejecutan. Son caminos distintos sobre la misma montaña."

---

## 2a. ⭐ "¿Compilador o intérprete?"

> "Primero, una aclaración que hace la materia misma: esas palabras describen **técnicas de una implementación**, no propiedades del lenguaje. Coloquialmente 'compilador' es lo que traduce y no ejecuta —gcc: `gcc x.c` y después `./binario`, dos pasos— e 'intérprete' es lo que traduce y ejecuta en un solo paso —`python x.py`. Pero técnicamente no son excluyentes: **CPython 'interpreta' Python, pero por dentro compila**: hace tokens, AST, emite bytecode y lo ejecuta en una VM escrita en C. Y lo mismo hicimos nosotros: plox es tree-walk puro —nunca emite código—, y ploxb compila a bytecode y **después interpreta ese bytecode**. La VM es un `while + switch` sobre una pila: también es un intérprete, pero de un lenguaje más chico.
>
> Entonces la pregunta binaria está mal formulada: la buena es *qué técnicas usó cada implementación y dónde corta la montañita*. Ni 'compilado es más rápido' es cierto por definición: es un trade-off — todo lo que resolvió la compilación es trabajo que no hace el runtime, pero la compilación se paga igual. Un caso interesante: PyPy es más rápido que CPython siendo 'los dos interpretados'. Lo único sagrado es la regla de oro: todas las implementaciones del mismo lenguaje tienen que preservar el significado."

**Si sigue con** *"¿Y entonces Python es interpretado?"* → "Es CPython, la implementación de referencia, la que tiene esa fachada; Jython compila Python a Java bytecode y lo corre en la JVM. El lenguaje es la especificación; compilar/interpretar es de las implementaciones."

---

## 2b. ⭐ "Statements vs expresiones"

> "Es una división de la gramática, no del mundo. **Expresiones** son maneras rebuscadas de producir **valores**: se reducen a algo y no hacen nada con eso —`2+2`, `"hola"`, una llamada. **Statements** son maneras de indicar que se ejecute una **acción**: usan expresiones para modificar el mundo —`var x = 2+2;`, `print x;`, control de flujo. Con puras expresiones no manejo estado: decir '2+2' no me sirve si no puedo agarrar el 4. Y hay un puente: en Lox, una **expresión seguida de punto y coma** se promociona a statement —se evalúa por sus efectos y el valor se descarta.
>
> La parte divertida es que los límites son **decisiones de diseño**. La asignación: en Lox es expresión —produce el efecto de modificar y resuelve al valor nuevo, por eso `x = y = 2` funciona—, heredado de C; en Python es statement, `x = (y = 2)` falla, y recién hace poco agregaron el walrus `:=`. Y el `if`: no puedo escribir `x = if ...` en ningún lado porque se espera valor ahí. Cada lenguaje decide su diccionario de qué es combinable con qué.
>
> En bytecode esta distinción se vuelve física: una expresión tiene **stack effect +1** —siempre deja su valor para quien venga—; un statement tiene **stack effect 0** —no deja nada—; por eso `print 2+2;` compila a `...OP_PRINT` (que consume) y `2+2;` a `...OP_POP`. Y ojo: con efectos secundarios se pierde la idempotencia — `sum(1,2)` suelta vs `x = sum(1,2)`—, la mutabilidad es un arma de doble filo."

**Si sigue con** *"¿Por qué el print es statement en Lox?"* → "Decisión de Lox nomás; lo usual en los lenguajes es que print sea función de la librería estándar. Nos convenía pedagógicamente."

---

## 2c. ⭐ "AST vs bytecode"

> "Son dos **representaciones intermedias** del mismo programa, con distintos puntos fuertes. El **AST** es un árbol de nodos —un objeto por expresión—: facilísimo de comprender, se parece a la estructura del lenguaje, y es supernatural para el front-end: análisis, errores, transformaciones. Pero para ejecutar es pesado: son objetos dispersos en memoria, sin localidad espacial, sin uso de caché, y mover nodos para optimizar es un infierno. Además está **acoplado a la ejecución**: si corto plox por la mitad, no me queda nada en mano — el AST vive en memoria y muere ahí.
>
> El **bytecode** aplanó todo eso: una **secuencia lineal de bytes** —opcode más operandos— más un pool de constantes aparte. Es casi assembly pero de una arquitectura inventada por mí: puedo recorrerlo linealmente, reordenar instrucciones, optimizar, serializar. Se desacopla el 'qué' del 'correr': el chunk existe aunque la ejecución no. CPython lo muestra clarísimo: los `.pyc` son bytecode persistido en disco, versionado con un MAGIC_NUMBER para invalidarlos. Contra: ya no es legible, y me obligó a construir la VM que lo entienda.
>
> Y lo más conceptual para mí: el bytecode **no representa el árbol, representa la receta**. `6/3-1`: en el AST, la anidación *es* la precedencia; en bytecode la resta va tercera simplemente porque necesita su operando en la pila antes. La jerarquía se convirtió en **posición**."

**Si sigue con** *"¿cuál usarías para optimizar?"* → "Depende la optimización: las estructurales (dead code, desugaring) van en AST, y tienen más impacto porque se hacen en el nivel de abstracción más alto; las de instrucciones (peephole, fuerza reducida, saltos) van en bytecode. Lo ideal es el circuito: AST → bytecode → optimizar → ejecutar."

---

## 3a. ⭐ "Léxico, sintaxis, semántica"

> "Las tres esferas del lenguaje. El **léxico** es el vocabulario: qué tokens son válidos —literales, operadores, keywords, identificadores—; lo resuelve el scanner agrupando caracteres en lexemas; son reglas tan simples que es una **gramática regular**, modelable con un autómata finito. La **sintaxis** es la estructura: cómo se combinan los tokens en oraciones válidas; la especifico con BNF —una regla por nivel de precedencia— y la resuelve el parser; ya necesita recursión y memoria —contar paréntesis anidados—, así que es **libre de contexto**, con autómata de pila. La **semántica** es el significado: qué hace ese programa sintácticamente válido —qué es truthy, en qué orden se evalúa, dónde vive cada variable—; es dominio del análisis semántico primero y del runtime después; y acá la cosa se pone indecidible: es **recursivamente enumerable**, máquina de Turing.
>
> Lo que me fascinó es que la jerarquía de Chomsky —de un campo, la lingüística— se isomorfiza con la jerarquía de autómatas —de otro— y con las fases del compilador —de un tercero. Y que la escalera tiene un costo: regular se decide en lineal, libre de contexto en polinomial, semántica **no se decide nunca**. Un detalle fino: léxico y sintaxis los puedo decidir leyendo el código; la semántica completa no, y por eso el análisis semántico es 'semántica sin ejecución'."

---

## 3b. ⭐ "Scope, bindings, entornos y closures"

> "Voy de abajo para arriba. Un **binding** es la asociación nombre-valor: `x ↦ 3`. Un **scope** es un conjunto de bindings, estático: la región del código **escrito** donde un nombre refiere a algo —lo decido sin ejecutar nada, es léxico. Un **entorno** es la estructura de datos donde la implementación guarda esos bindings: una tabla con un puntero al entorno que lo encierra; los entornos forman un árbol, el global es la raíz. En plox busco por nombre y camino los enclosing en runtime; en ploxb las locales ni son nombres: son **slot del stack** que el compilador resolvió sabiendo cuántas variables había empujadas —el stack falso.
>
> El **closure** es lo que pasa cuando una función se declara dentro de otra: la función no puede capturar el *nombre* de una variable local externa, porque esa variable vive en un frame que se va a destruir en el OP_RETURN. Entonces la función **captura el entorno tal cual está al momento de su declaración** —no de su invocación: de su **declaración**, que es lo que exige el scope léxico—. Cuando la invoco, creo un entorno nuevo —si no, `fib(1)` y `fib(2)` compartirían variables— y el closure es su enclosing. En bytecode la cosa se concreta: los **upvalues**, capturar las variables que necesito antes de que desaparezcan del stack.
>
> Y acá cierro con un bug que tuvimos: `var a = "global"`, dentro de un bloque `fun showA() { print a }`, después `var a = "block"`. La segunda llamada a `showA()` imprimía "block" cuando debía "global" —porque había capturado el entorno global *por referencia* a un dict mutable: sin querer le había dado scope **dinámico** a un lenguaje léxico. El arreglo es el análisis semántico con el Resolver."

**Si sigue con** *"¿por qué en la declaración y no en la invocación?"* → "Porque el scope es léxico: leyendo el código quiero saber a qué refiere cada nombre. Con la opción invocación, la misma función referiría a cosas distintas según desde dónde la llame, y no puedo armar el entorno mentalmente."

---

## 3c. ⭐ "Halting problem"

> "Turing lo plantea para matar al Entscheidungsproblem de Hilbert. Hilbert buscaba un procedimiento mecánico universal para decidir si cualquier problema tiene solución; Turing lo traduce a máquinas: *¿existe una máquina que, dado cualquier programa y su entrada, diga si eso termina o corre para siempre?*
>
> Prueba por absurdo: supongo **H**, un oráculo que nunca se equivoca —`H(P, i)` devuelve 'termina' o 'no termina' sin ejecutar P. Con H armo **D**: `D(P)` pregunta `H(P, P)`; si H dice que termina, D entra en bucle infinito; si dice que no, D retorna. O sea, D hace **lo contrario** de lo que H predice. Ahora, ¿qué pasa con `D(D)`? Si H dice que D(D) termina, entonces D se puso a looppear — H mintió; si dice que no termina, D retorna — H mintió de nuevo. Toda respuesta equivoca a H, así que **H no puede existir**.
>
> Lo importante no es la técnica — diagonalización/autoaplicación, la misma que Russell con el conjunto de todos los conjuntos— sino qué clausura: hay propiedades del comportamiento de programas que **ninguna computadora puede decidir**, no 'todavía' sino en principio. Y no es un límite de ingeniería: es inherente al modelo, vale para cualquier lenguaje, porque todos son máquinas de Turing. Se conecta con Gödel: 'es verdad' y 'puedo demostrarlo' se separaron — acá, 'hace algo' y 'puedo saber qué hace' también. Y la consecuencia práctica directa para nuestra materia: Rice lo generaliza —propiedades semánticas no triviales, indecidibles—, y ese es el techo de los linters, de los optimizadores... y la razón por la que el análisis semántico no ejecuta."

---

## 4. ⭐ "¿Por qué no puedo ejecutar código en el análisis semántico?"

> "Porque el análisis semántico vive **antes del runtime**, y ahí no me está permitido *ser* el runtime: no controlo el flujo ni quiero producir efectos. Mi trabajo es extraer información **estática**: cosas que se pueden saber leyendo el AST, sin importar qué pase al correr.
>
> Para *ejecutar* `a + b` necesitaría saber qué valen `a` y `b` en el momento dinámico en que se ejecute esa línea: `a` puede ser un parámetro, puede haber sido reasignada en un bucle... y no tengo ninguna garantía de que el programa **termine**: si me pongo a ejecutar fragmentos arbitrarios, el compilador puede quedarse colgado para siempre ante un bucle infinito. No puedo determinar eso, punto: es el halting problem; en su versión general, el **teorema de Rice** —el significado de un programa no es observable sin ejecutarlo.
>
> Lo elegante es que nosotros **diseñamos alrededor de ese límite**: el Resolver no ejecuta ni guarda el scope real — `var x = sum(1,2)` lo obligaría a llamar a `sum`—; guarda solo **cuántos saltos** de entorno separan la referencia de la declaración. Eso es información estructural, se decide estáticamente, y le ahorra al runtime la búsqueda dinámica. Y lo mismo en optimizaciones: plego `2+3` → 5 —determinístico, sin efectos, garantizado— pero no `a+b`. La frontera es: **solo hago ejecuciones donde el resultado está garantizado por construcción**. Lo demás queda para el runtime, o queda sin resolver — pero el lenguaje no puede prometer más de lo que Chomsky/Turing permiten."

**Si sigue con** *"¿y constante global que no se reasigna, no la puedo plegar?"* → "Si puedo, si *garantizo* que no se reasigna — eso es constant folding con análisis de asignaciones. Lo prohibido no es tocar constantes, es ejecutar lo que no sé si termina o produce efectos observables."

---

## 5. 🎬 "Hablame de los videos" (probable)

> "Elegí dos complementarios: el de Dylan Beattie, *The Art of Code*, me respondió el **por qué** —¿es el código arte?—. Y el de Sebastiaan Zeeff, *Demystifying Python's Internals*, me mostró el **cómo**: le implementa un operador pipe a CPython real y recorre la montañita entera: agregar el token, colgar la regla PEG en el nivel de precedencia correcto —exactamente nuestra discusión de precedencia—, agregar el nodo al AST, un opcode nuevo con su **stack effect −1** —igualito que OP_ADD—, y el caso en el evaluation loop de `ceval.c`: pop, top, set top, dispatch. Ver que el corazón de Python es el `while True + switch` que escribimos mil veces me cerró la materia: *no hay magia*. Y un detalle que me encantó: como cambió los opcodes, todos los `.pyc` cacheados quedan inválidos — hay que tocar el MAGIC_NUMBER: el bytecode de CPython es una IR desacoplada y versionada, un compilador escondido adentro del intérprete. Lo complementario del otro video es su tesis: que la programación es una práctica cultural y expresiva —demoscene, esolangs, el Game of Life que es accidentalmente Turing-completo, igual que muestra la cátedra—; el *por qué* vale la pena bajar de la caja negra."

---

## 6. 🔁 "¿Cómo funciona CPython?" (si el oral va por los videos)

> "CPython es una implementación de Python escrita en C que contiene dos cosas: una fase de compilación —source → tokens → AST → bytecode— y una máquina virtual, la evaluation loop de `ceval.c`, que ejecuta ese bytecode sobre una value stack. No es que 'corra en una VM hecha en C': la VM **está escrita en C y es parte de CPython**. Como el propio CPython es C, se compila a código máquina y lo corre la CPU directo.
>
> Cada nivel tiene su VM: la de CPython ejecuta bytecode de Python; la de ploxb, escrita en Python, ejecuta nuestro bytecode —por eso necesita a CPython debajo, que necesita al compilador de C, que necesita a la CPU. Lo mismo pasa cuando corrés `python`: ese comando **es** el binario de CPython, la implementación de referencia — el lenguaje Python no 'corre': corren sus implementaciones; Jython compila a Java bytecode y PyPy le agrega un JIT, y el comportamiento observable es el mismo: regla de oro.
>
> La prueba de que compila es observable: la carpeta `__pycache__` con los `.pyc` — bytecode persistido en disco, desacoplado de la ejecución—, el módulo `dis` que desarma las funciones, y hasta el MAGIC_NUMBER que versiona ese bytecode para invalidar caches."

---

## Reglas de oro del oral (recordatorio final)

1. **Empezá cada respuesta con la definición mínima y después expandí** — si te corta, ya diste el concepto.
2. **Nombrá los términos con precisión** (binding, enclosing, late-bound, IR, stack effect, backpatching) y de inmediato ejemplificá en Lox.
3. **Siempre que puedas, tirá un 🆚** (C/Python/Rust/Jython/LISP): el profe evalúa que veas el espacio de diseños.
4. **Conectá los bloques**: halting → análisis semántico → optimizaciones → CPython → regla de oro → montañita. Es una sola historia; mostrar que la ves entera **es** la nota alta.
5. Si no sabés: "no lo recuerdo exacto, pero lo razonaría así..." — razonar en voz alta vale más que adivinar.
