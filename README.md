# 📚 Estudio Final — Lenguajes y Compiladores (FIUBA)

Guía de estudio armada a partir del material de la cátedra (Federico del Mazo).
Pensada para el **examen oral virtual** (máx. 20 min, conceptos, NO código del TP).

## Archivos

| Archivo | Para qué |
|---|---|
| [`resumen-completo.md`](resumen-completo.md) | TODO el contenido importante de la materia, tema por tema, con tablas, ejemplos y "preguntas trampa" |
| [`chuleta.md`](chuleta.md) | Resumen de 1 página para la repaso final (definencias exprés, vocabulario, jerarquía de Chomsky) |
| [`mock-examen.md`](mock-examen.md) | Simulacros de oral con las preguntas exactas que anunció el profe + posibles seguimiento |

## Cómo estudiar (plan sugerido)

1. **Primera pasada**: leer `resumen-completo.md` entero, sin memorizar, entendiendo la narrativa (la montañita va de arriba para abajo y vos la recorrés dos veces: primero comprendiendo, después traduciendo).
2. **Regla de oro como hilo conductor**: cada vez que aprendas una técnica, pregúntate *cómo preserva el significado del programa*. Es la respuesta universal a la mitad de las preguntas del oral.
3. **Practicá en voz alta**: el oral es un diálogo. Usá `mock-examen.md`, cronometrate, y respondé SIN mirar. Si tartamudeás un concepto, volvés al resumen.
4. **Anotate los "contrastes"**: al profe le encanta que digas cómo lo hace otro lenguaje (C, Python, Rust, LISP, Perl, Java). El resumen ya te los marca con 🆚.
5. **Último repaso**: `chuleta.md` el día antes. Y las **ayudas mnemotécnicas** están marcadas con 🧠.

## Los 4 disparadores confirmados por el profe

Sacados textual de la lámina de evaluación — si dominás estos 4 temas, el examen fluye:

1. Explicar **la montañita** en tus palabras
2. Comparar: compilador/intérprete · statements/expresiones · AST/Bytecode
3. Definir: léxico/sintaxis/semántica · scope/bindings/entornos/closures · halting problem
4. Razonar: ¿por qué no puedo ejecutar código en el análisis semántico?
