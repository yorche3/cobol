# Algorithms Pure — COBOL

Implementación de la especificación [Algorithms Pure](../../../../docs/core/algorithms/README.md) en **COBOL**, con un enfoque manual y minimalista.

---

## 📂 Módulos / Modules

| Módulo | Estado | Descripción |
|--------|--------|-------------|
| [`naive_sort/`](naive_sort/) | ✅ | **Ordenamiento elemental**: `selection_sort`, `bubble_sort`, `insertion_sort` ($O(n^2)$) |
| [`data_structures_basics/`](data_structures_basics/) | ✅ | **Estructuras enlazadas**: `Node`, `LinkedList`, `Stack`, `Queue` con memoria dinámica |
| [`data_structures_advanced/`](data_structures_advanced/) | ✅ | **Estructuras avanzadas**: `TreeNode`, `BinaryTree`, `Graph` con memoria dinámica |
| [`efficient_sort/`](efficient_sort/) | ✅ | **Ordenamientos eficientes**: `quick_sort`, `merge_sort`, `heap_sort` y `red_black_tree_sort` (LLRB con contador) |

---

## 🚀 Compilación y ejecución / Build & Run

Cada módulo contiene sus propios comandos de compilación y ejecución. Por ejemplo:

```bash
cd cobol/core/algorithms/naive_sort
make clean && make
./run_tests

cd cobol/core/algorithms/data_structures_basics
make clean && make
./run_tests

cd cobol/core/algorithms/data_structures_advanced
make clean && make
./run_tests

cd cobol/core/algorithms/efficient_sort
make clean && make
./run_tests
```

---

## 📝 Notas de implementación / Implementation Notes

**ES:** COBOL es un lenguaje orientado a procedimientos. Los algoritmos de `naive_sort` y las estructuras se implementaron de forma iterativa; `efficient_sort` usa subprogramas `RECURSIVE` con `LOCAL-STORAGE` para quick, merge y el árbol LLRB, y un heap iterativo. El manejo de arrays se realiza con cláusulas OCCURS; para secuencias y estructuras enlazadas se usa memoria dinámica (`ALLOCATE`/`FREE`) con tipos `BASED` y `USAGE POINTER`. Unas operaciones devuelven un código de retorno (RETURN-CODE) o un indicador numérico; `efficient_sort` devuelve secuencias por puntero, con `NULL` como ausencia.

**EN:** COBOL is a procedural language. The `naive_sort` algorithms and the structures were implemented iteratively; `efficient_sort` uses `RECURSIVE` subprograms with `LOCAL-STORAGE` for quick, merge and the LLRB tree, and an iterative heap. Arrays use OCCURS clauses; sequences and linked structures use dynamic memory (`ALLOCATE`/`FREE`) with `BASED` types and `USAGE POINTER`. Some operations return a return code (RETURN-CODE) or a numeric indicator; `efficient_sort` returns sequences through pointers, with `NULL` as absence.

**ES:** Este proyecto también está implementado en otros lenguajes. Explora el repositorio principal para consultar las demás versiones.

**EN:** This project is also implemented in other languages. Explore the main repository to see the other versions.