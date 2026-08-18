
# CS4501 – Compiler Design Lab

**Chennai Institute of Technology**
Department of Computer Science & Engineering

This repository contains the source code and sample outputs for the Compiler Design laboratory experiments, implemented using **C, LEX, and YACC**.

## 📁 Repository Structure

```
CompilerLab/
├── Exp1/   Symbol Table implementation
├── Exp2/   Lexical Analyzer (token recognition)
├── Exp3/   Valid arithmetic expression recognizer (LEX + YACC)
├── Exp4/   Valid variable name recognizer (LEX + YACC)
├── Exp5/   Valid control structure syntax recognizer (LEX + YACC)
├── Exp6/   Calculator (LEX + YACC)
├── Exp7/   Three Address Code generator (LEX + YACC)
├── Exp8/   Type checking using symbol table
├── Exp9/   Code optimization (constant folding, strength reduction, algebraic simplification)
└── Exp10/  Back-end code generation (TAC → 8086 Assembly)
```

Each experiment folder contains:
- The source file(s) (`.c`, `.l`, `.y`)
- `output.png` — a sample run/output screenshot

## 📋 Experiment List

| No. | Title | CO Mapped |
|-----|-------|-----------|
| 1 | Lexical analyzer using LEX to recognize identifiers, constants, comments, operators; build a symbol table | CO1 |
| 2 | Implement a Lexical Analyzer using LEX Tool | CO1 |
| 3 | Recognize a valid arithmetic expression using +, -, *, / | CO2 |
| 4 | Recognize a valid variable (letter followed by letters/digits) | CO2 |
| 5 | Recognize valid control structure syntax (for, while, if-else, switch-case) | CO2 |
| 6 | Implementation of a calculator using LEX and YACC | CO3 |
| 7 | Generate three address code using LEX and YACC | CO3 |
| 8 | Implement type checking using Lex and Yacc | CO4 |
| 9 | Simple code optimization techniques | CO4 |
| 10 | Compiler back-end: TAC → 8086 assembly code | CO5 |

## 🛠️ Requirements

- `gcc`
- `flex` (or `lex`)
- `bison` (or `yacc`)

On Ubuntu/Debian:
```bash
sudo apt-get install gcc flex bison
```

## ▶️ How to Run

### Plain C programs (Exp1, 2, 8, 9, 10)
```bash
gcc <filename>.c -o <output>
./<output>
```

### LEX + YACC programs (Exp3–7)
```bash
lex <file>.l
yacc -d <file>.y
gcc lex.yy.c y.tab.c -o <output>
./<output>
```

Example for Exp3:
```bash
cd Exp3
lex art_expr.l
yacc -d art_expr.y
gcc lex.yy.c y.tab.c -o art_expr
./art_expr
```


