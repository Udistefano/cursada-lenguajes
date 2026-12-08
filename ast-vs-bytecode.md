# 🌲 AST vs Bytecode 🔷 — Las dos implementaciones, lado a lado

> Para el oral: esta es LA comparación entre plox (tree-walk interpreter) y ploxb (bytecode compiler + VM).
> Leyenda: 🧠 = mnemotécnico · ⚠️ = trampa a evitar · 💎 = frase para citar

---

## 0. El punto de partida es IDÉNTICO

```
texto ──► SCANNER ──► tokens
```

Ambos implementaciones **reusan el mismo Scanner** (mismo lenguaje fuente, mismo léxico). La bifurcación aparece recién después de los tokens.

---

## 1. 🟢 plox — Tree-walk interpreter (el camino del AST)

```
tokens ──► PARSER ──► AST ──► (RESOLVER) ──► INTERPRETADOR recorre el árbol y EJECUTA
```

El parser **construye una jerarquía de nodos** (objetos `BinaryExpr(left, op, right)`, `LiteralExpr(valor)`, `PrintStmt(expr)`…) y el intérprete la **recorre** con recursión:

```python
def evaluate(self, expression):
    match tipo_del_nodo:
        case BinaryExpr:
            left  = self.evaluate(expression.left)    # ← RECURSIÓN
            right = self.evaluate(expression.right)   # ← RECURSIÓN
            return aplicar(left, op, right)
```

### Ejemplo: `6 / 3 - 1`

El AST (estructura = orden de ejecución):
```
        ( - )
       /     \
    ( / )      1
    /   \
   6     3
```
"Ejecutar" = caer por las ramas hasta las hojas y subir devolviendo valores (recorrido **post-order**). El interpreter de Lox es *el mismo patrón de siempre*: un `match` por tipo de nodo.

### Propiedades clave

- **El AST nunca es código**: es una estructura de datos en memoria que solo cobra sentido porque hay un programa de Python (el Interpreter) parado encima, mirándola nodo por nodo.
- **El orden de ejecución es IMPLÍCITO**: es la estructura del árbol + la recursión del código de Python.
- **El control de flujo es prestado de Python**: el `if` de Lox se ejecuta con un `if` de Python, el `while` de Lox con un `while` de Python.
- **Los resultados intermedios viven en el stack de llamadas de Python** (cada `evaluate()` guarda su `left`/`right` en variables locales) — no tenemos un stack propio.
- **Casi todo se resuelve en runtime**, en cada visita: cada referencia a variable vuelve a buscar en el entorno (salvo las locales, cuya *distancia* anotó el Resolver en el análisis semántico).
- **Multi-pass**: scanner pasa 1, parser pasa 2, resolver pasa 3, interpreter pasa 4 — cada uno sobre su propia estructura.

### En la montañita

Subís: texto → tokens → AST, y **te quedás en la cúpula**. No hay emisión de código en ningún lenguaje: 💎 *"Es exclusivamente un intérprete"*. La bajada hacia la máquina la hace CPython por vos — plox **es** un programa de Python, y ese es el techo de su performance: Lox lento sobre Python lento sobre C.

---

## 2. 🔵 ploxb — Bytecode compiler + VM (el camino de la cinta)

```
tokens ──► COMPILER ──► CHUNK (bytes + pool de constantes) ──► VM lo corre linealmente
```

**No se construye AST**: el compiler hace parseo y emisión **en un solo paso** (single-pass, con Pratt parser). 💎 *"Parseamos el código en el orden que está escrito, y emitimos las instrucciones en el orden que tienen que ser ejecutadas"*.

### El mismo ejemplo: `6 / 3 - 1;`

```
== COMPILETIME ==                    pool (CONST): [6.0, 3.0, 1.0]
0000| OP_CONSTANT <6.0>
0002| OP_CONSTANT <3.0>
0004| OP_DIVIDE
0005| OP_CONSTANT <1.0>
0007| OP_SUBTRACT
0008| OP_POP        ← era un statement: SE 0, descarta el resultado
0009| OP_RETURN

== RUNTIME (stack de la VM) ==
0000| [6.0]
0002| [6.0, 3.0]
0004| [2.0]          ← pop 3.0 y 6.0, push 6/3
0005| [2.0, 1.0]
0007| [1.0]          ← pop 1.0 y 2.0, push 2-1
0008| []
```

Mirá: **el árbol desapareció**, se aplanó a una cinta de bytes. La jerarquía `((6/3)-1)` se convirtió en *posición en la cinta*: la división va ANTES que la resta porque la resta necesita su operando ya depositado en la pila.

💎 *"Llegamos a una serialización compacta de nuestro AST: redujimos toda la jerarquía de clases de Expr.py y Stmt.py a solamente dos arrays"* (bytes + constants).

### La ejecución: un loop sin recursión

```python
while self.ip < len(chunk.bytes):
    byte = READ()                      # leo el byte en ip; ip += 1
    match byte:
        case OpCode.OP_CONSTANT:
            self.push(chunk.constants[READ()])
        case OpCode.OP_DIVIDE:
            b, a = self.pop(), self.pop()
            self.push(a / b)
```

- **El orden de ejecución es EXPLÍCITO**: es literalmente la posición del byte y el puntero `ip`.
- **El control de flujo se codea a mano**: un `if` no usa el `if` de Python → es `OP_JUMP_IF_FALSE<offset>` (**backpatching**: emito placeholder `0xFFFF`, compilo el cuerpo, y vuelvo a escribir el offset cuando conozco el destino). Un `while` → `OP_LOOP<-N>` que retrocede el ip.
- **El estado vive en un stack EXPLÍCITO nuestro** (`self.stack`, más `self.globals`): la pila de valores temporarios, igual que los chips reales. Con funciones, **call frames**: posiciones *relativas* al tope de la llamada.
- **Mucho trabajo se resolvió ANTES de correr**: a qué constante apunta cada instrucción (índice al pool), en qué slot vive cada variable local (`OP_GET_LOCAL<@n>`, el compilador lleva un "stack falso"), cuánto salta cada jump. 💎 *"Todo lo que hagamos en el compilador es trabajo que le ahorramos al runtime"*.
- ⚠️ **Stack effects** como invariante: `OP_CONSTANT` +1, `OP_ADD` −1, **toda expresión SE +1, todo statement SE 0**. La cinta nunca se desbalancea.

### En la montañita

Subís igual, pero **bajás un escalón más**: emitís una IR ejecutable (bytecode) y la VM la corre. Es el camino de CPython: 💎 *"compilamos el código a otro lenguaje, y luego interpretamos el código resultante, todo bajo el mismo comando"* — ploxb **no es exclusivamente un compilador**. Acá la barrera compilación/ejecución se vuelve tangible (en plox era difusa).

---

## 3. Frente a frente (la tabla para el oral)

| | 🟢 plox (AST / tree-walk) | 🔵 ploxb (bytecode / VM) |
|---|---|---|
| **IR** | Árbol de objetos anidados | Secuencia lineal de bytes + pool de constantes |
| **¿Quién ejecuta?** | El Interpreter (un método por tipo de nodo, recursivo) | La VM (loop + dispatch por OpCode, sin recursión) |
| **Orden de ejecución** | Implícito: estructura del árbol + recursión de Python | Explícito: posición en la cinta + saltos (`ip`) |
| **Pila de datos** | La de Python (variables locales de `evaluate()`) | La nuestra: `self.stack` + call frames |
| **Control de flujo** | Prestado de Python (`if`/`while` reales) | Codeado a mano (JUMP / JUMP_IF_FALSE / LOOP + backpatching) |
| **¿Cuándo se resuelve qué?** | Casi todo en runtime, en cada visita | Slots, offsets e índices al compilar; globales y bindings, en runtime |
| **Variables** | Entornos (dict anidado con `enclosing`), búsqueda por nombre | Locales = slot del stack; globales = tabla de la VM; upvalues para closures |
| **Si lo cortás a mitad** | No te queda nada en mano (AST en memoria, acoplado a la ejecución) | Te queda un chunk: IR desacoplada, serializable, optimizable |
| **Pasadas** | Multi-pass (scan, parse, resolve, interpret) | Single-pass (parse+emit fusionados) |
| **Performance** | Lenta: punteros dispersos, objetos, sin localidad de caché | Más rápida: lectura lineal, datos compactos, menos decisión en runtime |
| **Portabilidad** | Súper portable (corre donde corre Python) | Portable también: donde corra la VM |
| **Barreras que introdujo** | Ninguna nueva | El bug de las 256 args (operando de `OP_CALL` es 1 byte) ⚠️ |

---

## 4. 🧠 Las imágenes mentales

- **plox = traductor simultáneo**: escucha la oración y la va ejecutando a la vez, anidándose en sub-oraciones. Entiende el idioma completo → por eso un nodo por cada idea y recursión para bajar.
- **ploxb = traduce la oración a un lenguaje tonto y se lo pasa a un obrero**: la VM no *entiende* Lox, no sabe qué es una "expresión": solo obedece bytes. Toda la comprensión quedó atrás, en el compiler.
- 🧠 AST = **árbol** (ramas, anidación, objetos); Bytecode = **cinta** (de a un byte, lineal, como casete).
- 🧠 *"La división va antes porque su resultado ES el operando de la resta"* → el bytecode no representa el árbol, representa **la receta de cómo computarlo**.

## 5. ⚠️ La trampa a evitar en el oral

**No digas "uno compila y el otro interpreta" como diferencia de especie.**

- Ambos interpretan al final: plox interpreta un AST, ploxb interpreta bytecode (su VM es un `while True` + switch — *el mismo patrón de siempre*: scanner, parser, interpreter, VM).
- 💎 *"No existe tal cosa como 'este lenguaje es compilado/interpretado'"* — son **técnicas** dentro de una implementación.
- La diferencia real es **dónde ponés la estructura del programa** (¿árbol vivo que un método visita, o cinta plana que un puntero recorre) y **cuánto resolveste antes del runtime** (trade-off compilación vs ejecución).
- Y ojo: **ninguno llegó al metal** — ploxb sigue corriendo sobre Python (la VM está escrita en Python). Para eso existe la branch `to-x86`: el siguiente escalón de la montañita sería compilar a assembly, donde la VM desaparece y la CPU física hace de "runtime".

## 6. Bonus: por qué el bytecode es más rápido (el argumento de las láminas)

1. **Localidad espacial**: una cinta de bytes se lee secuencialmente y llena el caché; un AST son objetos de Python esparcidos por memoria (cada nodo = puntero a otros nodos = cache misses). 💎 El profe lo dice textual: el AST tiene *"solamente objetos dispersos, sin ningún tipo de localidad espacial y ningún uso del caché"*.
2. **Menos decisión en runtime**: el tree-walk vuelve a preguntar "¿qué nodo sos?" en cada visita; el bytecode ya venía "planeado" — la VM solo avanza.
3. **Estructura plana = optimizable**: mover/reordenar/eliminar bytes es trivial (peephole, dead code); mover nodos por un árbol es un infierno.
4. **Trade-off honesto**: la compilación extra se paga una vez (por instrucción emitida), la ejecución se paga N veces. 💎 *"La versión final se compila una vez y se ejecuta miles"*.

## 7. Mini-script de 60 segundos (por si te lo piden así)

> *"En el tree-walk, el parser arma un AST y el intérprete lo recurre: cada nodo se evalúa con el código de Python correspondiente, los resultados intermedios viven en el stack de Python y el control de flujo está prestado del lenguaje anfitrión. El programa se ejecuta 'en la cúpula' de la montañita, sin emitir nunca otro lenguaje. En el compilador, en cambio, los tokens se traducen directo —single pass, Pratt— a un chunk: una secuencia lineal de instrucciones con un pool de constantes, una IR parecida a assembly pero inventada. Su VM la corre con un loop y un puntero, sobre su propio stack; el if dejó de ser el if de Python y pasó a ser un salto con backpatching; las variables locales dejaron de ser búsquedas por nombre y pasaron a ser posiciones en el stack. El costo: aparecieron limitaciones de la técnica, como las 256 args. El beneficio: trabajo movido del runtime a la compilación, localidad de memoria, y una IR donde se puede optimizar. Ninguno rompió la regla de oro: `6/3-1` da 1 en los dos, y el usuario no sabe — ni debería saber — cuál corrió."*
