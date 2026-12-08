# Tower of Hanoi (Iterative)

Iterative solution of the **Tower of Hanoi** in Java, using a stack for each peg instead of recursion.

## How it works

The solution needs *2ⁿ − 1* moves. The moves repeat a three-step cycle between the pegs (source ↔ target, source ↔ auxiliary, auxiliary ↔ target), always moving the smaller disk on top. With an even number of disks, the auxiliary and target pegs swap roles.

After each move the program prints the three towers in ASCII art.

## Project structure

```
src/
├── Main.java   # algorithm and tower drawing
└── Pino.java   # a peg, backed by a stack
```

## Running

```bash
javac -d out src/*.java
java -cp out Main
```

The number of disks is set in `Main.java`.

---
University project, Computer Science (IFSULDEMINAS).
