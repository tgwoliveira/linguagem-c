# 🔵 Linguagem C — Revisão e Estudos

Repositório de revisão da linguagem C, cobrindo desde fundamentos até recursos avançados como ponteiros, alocação dinâmica e manipulação de arquivos.

> **Stack:** C (GCC/Clang) · Makefile · VSCode / GDB

---

## 📁 Estrutura

```
linguagem-c/
├── 01-fundamentos/        # Tipos, variáveis, operadores, controle de fluxo
├── 02-ponteiros/          # Ponteiros, aritmética de ponteiros, arrays
├── 03-structs/            # Structs, unions, enums, typedef
├── 04-alocacao-dinamica/  # malloc, calloc, realloc, free
├── 05-arquivos/           # Leitura e escrita de arquivos (fopen, fread...)
└── 06-preprocessador/     # Macros, #define, #include, compilação condicional
```

---

## 🗺️ Roadmap

- [x] Estrutura criada
- [ ] 01 · Fundamentos — tipos, operadores, if/else, loops, funções
- [ ] 02 · Ponteiros — declaração, dereferência, aritmética, ponteiros para funções
- [ ] 03 · Structs — structs simples, aninhadas, typedef
- [ ] 04 · Alocação dinâmica — heap vs stack, malloc/free, memory leak
- [ ] 05 · Arquivos — texto e binário, fseek, fflush
- [ ] 06 · Preprocessador — macros com parâmetros, guards de header

---

## ⚙️ Como compilar

```bash
gcc -Wall -Wextra -o programa arquivo.c
./programa

# Com debug
gcc -g -o programa arquivo.c
gdb ./programa
```

---

## 📚 Referências

- [The C Programming Language — K&R](https://en.wikipedia.org/wiki/The_C_Programming_Language)
- [cppreference.com — C reference](https://en.cppreference.com/w/c)
- [Beej's Guide to C Programming](https://beej.us/guide/bgc/)
