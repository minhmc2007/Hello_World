# Hello World in Many Languages

This repository contains "Hello, World!" programs in various programming languages.

## Languages

* C
* C++
* Go
* HTML
* Java
* JavaScript
* Python
* Rust
* x86-64 Assembly (raw binary)

## How to Run

### C

```bash
gcc hello.c -o hello_c
./hello_c
```

### C++

```bash
g++ hello.cpp -o hello_cpp
./hello_cpp
```

### Go

```bash
go run hello.go
```

### HTML

Open `hello.html` in a web browser.

### Java

```bash
javac hello.java
java hello
```

### JavaScript

```bash
node hello.js
```

### Python

```bash
python3 hello.py
```

### Rust

```bash
rustc hello.rs
./hello
```

### x86-64 Assembly

This is a raw binary file containing the machine code for a "Hello, World!" program for Linux.

To assemble and run from the `.asm` file:
```bash
nasm -f elf64 hello.asm -o hello.o
ld hello.o -o hello_asm
./hello_asm
```
The `hello.bin.txt` contains the binary representation of the machine code.
