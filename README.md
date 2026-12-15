# Algoritmos e estruturas de dados

**Português** · [English](README.en.md)

Implementações de estudo de algoritmos e estruturas de dados em C, Java e TypeScript.

![C](https://img.shields.io/badge/C-A8B9CC?logo=c&logoColor=black)
![Java](https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)

> **Status:** três arquivos em C usam funções antes de declará-las. Os dois `Tree234.c` só compilam no GCC 14 ou mais recente com a opção `-fpermissive`, e `trees/full_strict_binary_tree.c` ainda não compila.

## Conteúdo

| Pasta | O que tem |
|---|---|
| `linked-list/` | Listas simples, duplamente encadeada, circular e circular dupla |
| `stack/` | Pilha com vetor e com lista encadeada |
| `queue/` | Fila e deque, circulares e com lista encadeada |
| `hash/` | Tabelas hash em C e Java |
| `trees/` | Árvores binárias, de busca, AVL, B+, Patricia e Trie |
| `trees/self-balancing/` | AVL, rubro-negra e 2-3-4, em versão completa e simplificada |
| `sorting/` | Bubble, heap, insertion, merge, quick e selection sort |
| `searching/` | Busca linear e binária |
| `data-compression/` | RLE, Shannon-Fano, Huffman, LZ77, LZ78 e LZW |

A diferença entre as versões completas e simplificadas está em [`trees/self-balancing/readme.md`](trees/self-balancing/readme.md).

## Como executar

```bash
git clone https://github.com/maria-brito15/algorithms-and-data-structures.git
cd algorithms-and-data-structures
```

Cada arquivo em C é independente e tem sua própria função `main`:

```bash
gcc -o quick_sort sorting/quick_sort.c
./quick_sort
```

---

Desenvolvido por [Maria Brito](https://mariabdev.netlify.app/)
