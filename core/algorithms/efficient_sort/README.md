# Efficient Sort — COBOL

Implementación de la especificación [08 — Efficient Sort](../../../../docs/core/algorithms/08_Efficient_Sort.md) en **COBOL**, con un enfoque manual y minimalista.

**ES:** El módulo implementa `quick_sort`, `merge_sort`, `heap_sort` y `red_black_tree_sort` sobre secuencias de enteros con memoria dinámica (`ALLOCATE`/`FREE`) en GnuCOBOL 3.2 en formato libre. Cada operación y cada ayuda de inspección es un subprograma independiente (`PROGRAM-ID`); las pruebas son un programa COBOL con aserciones artesanales y contadores propios.

**EN:** The module implements `quick_sort`, `merge_sort`, `heap_sort`, and `red_black_tree_sort` over integer sequences with dynamic memory (`ALLOCATE`/`FREE`) in free-format GnuCOBOL 3.2. Each operation and inspection helper is an independent subprogram (`PROGRAM-ID`); tests are a COBOL program with hand-rolled assertions and counters.

---

## 📂 Archivos y estructura / Files & Structure

| Archivo / Directory | Propósito / Purpose |
|---|---|
| `src/lib/efficient_sort.cbl` | Todos los subprogramas: las cuatro operaciones del contrato, la superficie de prueba (`HEAP-BUILD`, `SIFT-DOWN`, `RB-*`) y los ayudantes internos recursivos / All subprograms: the four contract operations, the test surface (`HEAP-BUILD`, `SIFT-DOWN`, `RB-*`) and the internal recursive helpers |
| `src/copybooks/EFFICIENT-SORT-PARAMS.cpy` | Tipos de dominio compartidos: `ES-SEQUENCE` y `ES-VALUES` (`BASED`), `ES-RB-NODE`, `ES-RB-TREE` y `ES-RB-SNAPSHOT` / Shared domain types |
| `test/RUN-TESTS.cbl` | Programa de pruebas con aserciones artesanales y contadores de resultados / Test program with hand-rolled assertions and result counters |
| `Makefile` | Reglas de compilación, ejecución de pruebas y limpieza / Build, test and clean rules |
| `.gitignore` | Excluye el ejecutable `run_tests` y artefactos generados / Excludes the `run_tests` executable and generated artifacts |

**Nota de desviación / Deviation note:** La especificación propone `src/efficient_sort.ext` y `test/efficient_sort_test.ext` + `test/run_tests.ext`. En COBOL el código fuente único con varios `PROGRAM-ID` y el runner `test/RUN-TESTS.cbl` son el layout homologado del repositorio; el copybook de tipos vive en `src/copybooks/` (mismo patrón que `naive_sort` y `data_structures_basics`). La desviación se declara aquí y en _Adaptaciones idiomáticas_.

## 🛠️ Enfoque y construcción / Approach & Build

**ES:** El proyecto se creó manualmente. Los cuatro algoritmos, sus comparaciones y el árbol rojo-negro (LLRB 2-3) se implementan a mano; no se delega el ordenamiento ni el árbol balanceado a bibliotecas. El contenedor `ES-SEQUENCE` es un registro `BASED` con longitud y puntero a los valores; los valores se ven a través de `ES-VALUES` (`OCCURS ... DEPENDING ON ES-LENGTH`). Las vistas `BASED` se activan con `SET ADDRESS OF <registro> TO <puntero>` y nunca se desreferencia un puntero `NULL`.

**EN:** The project was created manually. The four algorithms, their comparisons and the red-black tree (2-3 LLRB) are implemented by hand; neither sorting nor the balanced tree is delegated to libraries. The `ES-SEQUENCE` container is a `BASED` record with a length and a pointer to the values; values are viewed through `ES-VALUES` (`OCCURS ... DEPENDING ON ES-LENGTH`). `BASED` views are activated with `SET ADDRESS OF <record> TO <pointer>` and a `NULL` pointer is never dereferenced.

## 📄 Configuración clave / Key Configuration

El `Makefile` compila el runner primero (debe ser el `main` sin `USING`) y después el fuente del módulo:

```bash
cobc -x -free -Isrc/copybooks -Itest -o run_tests test/RUN-TESTS.cbl src/lib/efficient_sort.cbl
```

Las banderas `-Isrc/copybooks` y `-Itest` dejan que las directivas `COPY "EFFICIENT-SORT-PARAMS"` resuelvan el copybook desde cualquiera de los dos archivos. El formato libre (`-free`) suprime la restricción de columnas. El compilador es GnuCOBOL 3.2 (`cobc`). El catálogo del repositorio no declara verificador para COBOL (`-`): la comprobación es la compilación y la propia suite.

## 🚀 Compilación y ejecución / Build & Run

```bash
cd cobol/core/algorithms/efficient_sort
make clean && make
./run_tests
# o bien / or
make test
# desde la raíz del monorepo / from the monorepo root (comando del catálogo / catalogue command)
bash scripts/data/cobol_test.sh
```

**Salida real / Actual output** (cola de la última ejecución `/ tail of the last run`):

```text
SUMMARY:
  Total:    00828
  Passed:   00828
  Failed:   00000

=========================================
 GLOBAL RESULTS
=========================================
  >>> ALL TESTS PASSED <<<
COBOL tests: 828/828 passed across 1 summaries
```

**ES:** La suite emite 828 aserciones en un único programa; el acta completa, con el commit del submódulo y la salida íntegra, está en [`cobol.md`](../../../../docs/evidence/algorithms/efficient_sort/cobol.md).

**EN:** The suite emits 828 assertions in a single program; the full record, with the submodule commit and the complete output, is under [`cobol.md`](../../../../docs/evidence/algorithms/efficient_sort/cobol.md).

## 🧠 Algoritmos y operaciones / Algorithms & Operations

| Operación / Operation | Entrada → salida / Input → output | Complejidad / Complexity | Notas / Notes |
|---|---|---|---|
| `QUICK-SORT` | `POINTER → POINTER` | `O(n log n)` promedio / average, `O(n²)` peor / worst | In-place; devuelve el mismo puntero / in-place; returns the same pointer |
| `MERGE-SORT` | `POINTER → POINTER` | `O(n log n)` en todos los casos / all cases | Contenedor nuevo; preserva la entrada / new container; preserves input |
| `HEAP-SORT` | `POINTER → POINTER` | `O(n log n)` peor / worst | In-place; heap plano con `SIFT-DOWN` iterativo / in-place; flat heap with iterative `SIFT-DOWN` |
| `RED-BLACK-TREE-SORT` | `POINTER → POINTER` | `O(n log(d+1))` construir + `Θ(n)` emitir / build + emit | Contenedor nuevo, LLRB con contador / new container, counted LLRB |
| `HEAP-BUILD` *(superficie de prueba / test surface)* | `POINTER → POINTER` | `O(n)` | Construcción bottom-up sobre la secuencia; `NULL` si inválida / bottom-up build; `NULL` if invalid |
| `SIFT-DOWN` *(superficie de prueba / test surface)* | `POINTER, active, root → POINTER` | `O(log n)` | Exige `0 <= root < active <= length`; `NULL` si inválida / guards bounds; `NULL` if invalid |
| `RB-INIT`, `RB-INSERT`, `RB-TO-SEQUENCE`, `RB-FREE`, `RB-ROOT`, `RB-INSPECT` *(superficie de prueba / test surface)* | `POINTER …` | — | Árbol opaco y snapshots de solo lectura para verificar invariantes / opaque tree and read-only snapshots for invariants |

**ES:** **Quick** usa Hoare con pivote en el índice central (fijo durante la partición y reelegido en cada subproblema): dos recorridos separan `<= pivot` de `>= pivot` e intercambian los elementos fuera de lado; `partition` devuelve una frontera, no la posición final del pivote. La recursión se hace sobre la partición **menor** y se itera sobre la mayor, de modo que la pila queda en `O(log n)` aunque una partición sea desbalanceada. Un ejemplo: `[12, 11, 13, 5, 6, 7]` se parte en torno al pivote central y termina en `[5, 6, 7, 11, 12, 13]` sin necesidad de fusión.

**EN:** **Quick** uses Hoare with the middle-index pivot (fixed during a partition and reselected per subproblem): two scans separate `<= pivot` from `>= pivot` and swap out-of-place items; `partition` returns a boundary, not the pivot's final position. Recursion goes on the **smaller** partition while iterating over the larger, keeping the stack at `O(log n)` even for a lopsided split. Example: `[12, 11, 13, 5, 6, 7]` splits around the middle pivot and ends as `[5, 6, 7, 11, 12, 13]` with no merge step.

**ES:** **Merge** divide por mitades hasta tramos trivialmente ordenados y fusiona dos tramos ya ordenados; en la comparación, el tramo izquierdo gana los empates, así la fusión es estable. El buffer auxiliar evita desplazamientos repetidos y la salida es un contenedor nuevo que copia los valores de la entrada sin escribirla. **Heap** construye un max-heap plano bottom-up (`i = n/2 - 1 … 0` con `SIFT-DOWN`) y extrae el máximo intercambiándolo con el final del tramo activo; la invariante es «prefijo heap, sufijo ordenado y todo valor del prefijo `<=` todo valor del sufijo». Con `[2, 1, 3]`: heap `[3, 1, 2]`, luego `[2, 1 | 3]` y `[1 | 2, 3]`.

**EN:** **Merge** halves down to trivially sorted runs and merges two already sorted runs; ties prefer the left run, so the merge is stable. The auxiliary buffer avoids repeated shifting and the output is a new container that copies input values without writing the input. **Heap** builds a flat bottom-up max-heap (`i = n/2 - 1 … 0` via `SIFT-DOWN`) and extracts the maximum by swapping it with the end of the active range; the invariant is “heap prefix, sorted suffix, every prefix value `<=` every suffix value.” For `[2, 1, 3]`: heap `[3, 1, 2]`, then `[2, 1 | 3]`, finally `[1 | 2, 3]`.

**ES:** **Rojo-negro** es LLRB 2-3: se inserta en rojo, se normaliza con rotaciones (derecha roja a la izquierda, dos rojos izquierdos a la derecha), se dividen colores y se pinta negra la raíz al cerrar la inserción. Cada clave distinta es un nodo con contador; un duplicado solo incrementa `count`. El recorrido in-order emite cada clave `count` veces, con salida preasignada para costar `Θ(n)`. Ejemplo: insertar `1` y luego `2` deja raíz negra `2` con hijo izquierdo rojo `1` (rotación izquierda); insertar `2` otra vez solo sube su contador.

**EN:** **Red-black** is 2-3 LLRB: insert red, normalize with rotations (red-right to the left, two red-lefts to the right), flip colors, and blacken the root when insertion completes. Each distinct key is a node with a counter; a duplicate only increments `count`. In-order traversal emits each key `count` times, with preallocated output so it costs `Θ(n)`. Example: inserting `1` then `2` leaves black root `2` with red left child `1` (left rotation); inserting `2` again only bumps its counter.

## 🧩 Decisiones de diseño / Design decisions

| Decisión / Decision | Alternativa considerada / Alternative | Razón / Reason |
|---|---|---|
| Ausencia = puntero `NULL`; vacío presente = contenedor reservado con longitud 0 | Centinela numérico (`-1`) / numeric sentinel | COBOL no tiene nulos nativos; el puntero distingue ausencia de `[]` sin colisionar con un entero válido / COBOL has no native nullable; the pointer separates absent from `[]` without clashing with a valid integer |
| `QUICK-SORT`/`HEAP-SORT` in-place; `MERGE-SORT`/`RED-BLACK-TREE-SORT` contenedor nuevo | Copiar siempre / always copy | La especificación pide in-place para quick/heap y preservar la entrada en merge/rojo-negro / the spec requires in-place for quick/heap and input preservation for merge/red-black |
| Un solo fuente con varios `PROGRAM-ID` y runner propio | Un archivo por subprograma / one file per subprogram | Layout homologado del repositorio para COBOL y compilación simple / the repository's homologated COBOL layout and simple compilation |
| Suite en Vía B (helpers de inspección en el contrato) | Acceso a internos / internal access | `test/` está separado de `src/`; los helpers de solo lectura permiten verificar invariantes sin exponer una API de dominio / `test/` is separate from `src/`; read-only helpers verify invariants without exposing a domain API |

## 🔀 Adaptaciones idiomáticas / Idiomatic adaptations

| Especificación / Specification | Adaptación / Adaptation | Justificación / Justification |
|---|---|---|
| `absent` conceptual | Puntero de secuencia `NULL` / `NULL` sequence pointer | COBOL no tiene nulos; el puntero `NULL` es la ausencia y un contenedor de longitud 0 es el vacío presente / COBOL has no nulls; `NULL` is absence and a length-0 container is present empty |
| Índices desde cero | Índices conceptuales desde cero (parámetros `COMP-5`) sobre subíndices 1-based internos / zero-based conceptual indices over internal 1-based subscripts | COBOL indexa desde 1; las ayudas de prueba reciben `active`/`root` desde cero y el código desplaza con `+ 1` / COBOL is 1-based; test helpers take zero-based `active`/`root` and the code offsets with `+ 1` |
| Quick/heap in-place; merge/rojo-negro nueva secuencia | Igual, pero la nueva secuencia la libera el llamador / same, but the caller frees the new sequence | Memoria manual; el contrato declara la propiedad / manual memory; the contract states ownership |
| Ubicación esperada `src/…` + `test/…` | `src/lib/`, `src/copybooks/`, `test/RUN-TESTS.cbl` | Convención COBOL del repositorio / repository COBOL convention |

## 🚨 Indicadores de fallo / Failure indicators

| Operación / Operation | Situación de fallo / Failure situation | Indicador / Indicator | Ejemplo / Example |
|---|---|---|---|
| `QUICK-SORT`, `MERGE-SORT`, `HEAP-SORT`, `RED-BLACK-TREE-SORT` | Entrada ausente / absent input | Resultado `NULL` / `NULL` result | `NULL` |
| `HEAP-BUILD` | Secuencia ausente / absent sequence | `NULL`, sin mutar / no mutation | `NULL` |
| `SIFT-DOWN` | Secuencia ausente o `root`/`active` fuera de rango / absent sequence or out-of-range `root`/`active` | `NULL`, sin mutar / no mutation | `NULL` |
| `RB-INSERT` | Árbol ausente / absent tree | `NULL` | `NULL` |
| `RB-TO-SEQUENCE` | Árbol ausente / absent tree | `NULL` | `NULL` |
| `RB-ROOT` | Árbol ausente o vacío / absent or empty tree | `NULL` | `NULL` |
| `RB-INSPECT` | Nodo ausente / absent node | `NULL` | `NULL` |

**ES:** Ninguna operación usa códigos numéricos ni booleanos de éxito. La ausencia se distingue de una salida vacía presente porque el vacío es un contenedor reservado con longitud 0, no `NULL`.

**EN:** No operation uses numeric or boolean success codes. Absence is distinguished from a present empty output because empty is an allocated length-0 container, not `NULL`.

## ✅ Cobertura de pruebas / Test coverage

**ES:** Todas las operaciones del contrato se ejecutan en `test/RUN-TESTS.cbl` con un runner propio; la organización es `unidad/variante → casos → grupo lógico → runner`. La suite agrega 828 aserciones.

**EN:** Every contract operation runs in `test/RUN-TESTS.cbl` with its own runner; the organisation is `unit/variant → cases → logical group → runner`. The suite aggregates 828 assertions.

| Caso de la especificación / Specification case | Cubierto / Covered | Prueba / Test | Notas / Notes |
|---|---|:--:|---|
| Secuencia desordenada `[12,11,13,5,6,7]` | Sí / Yes | `TEST-SORT-ALGORITHMS` (4 algoritmos / algorithms) | orden, longitud, frecuencias y propiedad / order, length, frequencies, ownership |
| Secuencia con duplicados `[4,10,3,5,1,4]` | Sí / Yes | `TEST-SORT-ALGORITHMS` | duplicados preservados / duplicates preserved |
| Todos iguales `[5,5,5]` | Sí / Yes | `TEST-SORT-ALGORITHMS` | — |
| Ascendente `[1,2,3,4,5]` | Sí / Yes | `TEST-SORT-ALGORITHMS` | caso ya ordenado / already sorted |
| Inversa `[9,8,7,6,5,4]` | Sí / Yes | `TEST-SORT-ALGORITHMS` | — |
| Tamaño impar `[3,1,2]` y par `[4,2,1,3]` | Sí / Yes | `TEST-SORT-ALGORITHMS` | dos subcasos / two sub-cases |
| Negativos `[0,-5,7,-2,3]` | Sí / Yes | `TEST-SORT-ALGORITHMS` | incluye cero / includes zero |
| Dos elementos `[2,1]`, `[1,2]`, `[1,1]` | Sí / Yes | `TEST-SORT-ALGORITHMS` | tres subcasos / three sub-cases |
| Negativos repetidos `[-1,0,-1]` | Sí / Yes | `TEST-SORT-ALGORITHMS` | — |
| Un elemento `[1]` y vacía `[]` | Sí / Yes | `TEST-SORT-ALGORITHMS` | vacío presente ≠ ausente / present empty ≠ absent |
| Entrada ausente | Sí / Yes | `TEST-ABSENT-INPUT` | distinto de `[]`, `[0]`, `[-1]` |
| Heap: `parent >= children` tras construir y tras cada extracción | Sí / Yes | `TEST-HEAP-BUILD-AND-EXTRACTION` | además sufijo ordenado y `prefix <= suffix` |
| Heap: llamadas inválidas | Sí / Yes | `TEST-HEAP-INVALID-CALLS` | `NULL`, sin mutación / no mutation |
| Árbol: `[1,2]`, `[3,2,1]`, `[3,1,2]`, `[1..7]`, `[7..1]`, `[2,2,1,3,2]` | Sí / Yes | `TEST-TREE-INSERTIONS` | invariantes tras cada inserción / invariants after each insert |
| Árbol vacío y ausente | Sí / Yes | `TEST-TREE-EMPTY-AND-ABSENT` | `init`/`root`/`to-sequence`/`insert` |

## ⚠️ Limitaciones conocidas / Known limitations

| Limitación / Limitation | Impacto / Impact | Alternativa o plan / Workaround or plan |
|---|---|---|
| GnuCOBOL 3.2 no permite convertir un fallo de `ALLOCATE` (agotamiento de memoria) en `absent` | Afecta solo a memoria agotada, fuera del dominio representable / only under memory exhaustion | El runtime aborta; no se simula un centinela / the runtime aborts; no sentinel is simulated |
| `SIFT-DOWN` es una base, no una cola de prioridad completa | No cubre inserción con restauración hacia arriba / no upward-restore insertion | Llave para ejercicios futuros (Dijkstra) / key for future exercises |
| Liberación manual de memoria | El llamador debe liberar secuencias nuevas y árboles / caller must free new sequences and trees | `RB-FREE` pone el puntero a `NULL`; `FREE-SEQUENCE` en la suite / sets the pointer to `NULL` |

## 📝 Notas de implementación / Implementation Notes

**ES:** Los ayudantes recursivos (`QUICK-REC`, `MERGE-REC`, `LLRB-INSERT`, `RB-COUNT`, `RB-EMIT`, `RB-FREE-NODES`) llevan la cláusula `RECURSIVE` y usan `LOCAL-STORAGE` para tener un marco por invocación; GnuCOBOL no garantiza optimización de cola, por eso `QUICK-REC` recurre sobre la partición menor. La disciplina de punteros es explícita: una sola vista `ES-RB-NODE` apunta siempre al nodo actual y cada párrafo la restaura al terminar, de modo que no queda un nodo obsoleto. `RB-FREE` libera nodos y árbol y deja el puntero del llamador en `NULL` para evitar el doble `FREE`. `RB-TO-SEQUENCE` cuenta los valores con `RB-COUNT`, reserva la salida y la llena con `RB-EMIT` en `Θ(n)`. Las secuencias nuevas (`MERGE-SORT`, `RED-BLACK-TREE-SORT`) son propiedad del llamador; `QUICK-SORT` y `HEAP-SORT` devuelven el mismo puntero de entrada.

**EN:** The recursive helpers (`QUICK-REC`, `MERGE-REC`, `LLRB-INSERT`, `RB-COUNT`, `RB-EMIT`, `RB-FREE-NODES`) carry the `RECURSIVE` clause and use `LOCAL-STORAGE` for a per-invocation frame; GnuCOBOL does not guarantee tail-call optimisation, which is why `QUICK-REC` recurses on the smaller partition. Pointer discipline is explicit: a single `ES-RB-NODE` view always points at the current node and each paragraph restores it on exit, so no stale node is left. `RB-FREE` frees nodes and tree and sets the caller's pointer to `NULL` to avoid a double `FREE`. `RB-TO-SEQUENCE` counts values with `RB-COUNT`, allocates the output and fills it with `RB-EMIT` in `Θ(n)`. New sequences (`MERGE-SORT`, `RED-BLACK-TREE-SORT`) are owned by the caller; `QUICK-SORT` and `HEAP-SORT` return the input pointer.

**ES:** Este proyecto también está implementado en otros lenguajes. Explora el repositorio principal para consultar las demás versiones.

**EN:** This project is also implemented in other languages. Explore the main repository to see the other versions.

## 🔍 Checklist de validación / Validation checklist

- [x] **ES:** La suite nativa se ejecutó y su salida real está copiada en este README. / **EN:** The native suite ran and its real output is copied in this README.
- [x] **ES:** _Algoritmos y operaciones_ incluye explicación teórica e ejemplo razonado. / **EN:** _Algorithms & Operations_ includes theoretical explanation and a worked example.
- [x] **ES:** Cada caso de la especificación tiene su fila en _Cobertura de pruebas_. / **EN:** Every specification case has its row in _Test coverage_.
- [x] **ES:** Cada desviación del pseudocódigo, representación o ubicación está en _Adaptaciones idiomáticas_. / **EN:** Every deviation from pseudocode, representation, or expected location is in _Idiomatic adaptations_.
- [x] **ES:** Cada operación con fallo posible y coste real/mutabilidad está en _Indicadores de fallo_ y _Algoritmos y operaciones_. / **EN:** Every fallible operation and actual cost/mutability is in _Failure indicators_ and _Algorithms & Operations_.
- [x] **ES:** No hay rutas absolutas del autor, credenciales ni salidas inventadas. / **EN:** No author absolute paths, credentials, or invented outputs.
- [x] **ES:** Los enlaces relativos resuelven dentro del repositorio y el documento es bilingüe. / **EN:** Relative links resolve inside the repository and the document is bilingual.
- [x] **ES:** Ninguna sección repite en bloque lo que ya dice la especificación. / **EN:** No section copies the specification verbatim.

## 📚 Referencias / References

| Tipo / Kind | Referencia / Reference |
|---|---|
| Especificación / Specification | [`08_Efficient_Sort.md`](../../../../docs/core/algorithms/08_Efficient_Sort.md) |
| Guía por familias / Family guide | [`08_Efficient_Sort.md`](../../../../docs/implementations/08_Efficient_Sort.md) |
| Primera base del lenguaje / First language reference | `data_structures_basics` — [`README.md`](../data_structures_basics/README.md) |
| Segunda base del lenguaje / Second language reference | `numbers` — [`README.md`](../../foundations/numbers/README.md) |
| Acta de evidencia / Evidence record | [`cobol.md`](../../../../docs/evidence/algorithms/efficient_sort/cobol.md) |
| Guía de inicialización / Initialisation guide | [`00_Project_Initialization_Guide.md`](../../../../docs/core/00_Project_Initialization_Guide.md) |
| Adaptaciones idiomáticas / Idiomatic adaptations | [`AGENT_Template.md`](../../../../docs/AGENT_Template.md) |
| Validación de la documentación / Documentation validation | [`WORKFLOW.md`](../../../../docs/WORKFLOW.md) |
| Documentación oficial del lenguaje / Language official docs | [GnuCOBOL](https://gnucobol.sourceforge.io/) |
