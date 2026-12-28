# LibraryF: coda thread-safe in C

*Thread-safe queue library in C11 (pthreads) with FIFO, LIFO and priority scheduling. The priority policy uses aging to prevent starvation. University project for Real-Time Embedded Systems.*

Libreria statica in C11 che permette a più thread di condividere una coda. La politica di scheduling si sceglie all'inizializzazione. Progetto universitario per Real-Time Embedded Systems.

## Politiche di scheduling

| Politica | Quale elemento esce per primo |
|---|---|
| `FIFO` | Il primo inserito |
| `LIFO` | L'ultimo inserito |
| `PRIORITY` | Quello con la priorità più alta (massimo 10) |

Con `PRIORITY` un elemento poco importante rischierebbe di non uscire mai. Per evitarlo, un thread dedicato fa invecchiare gli elementi in attesa: a ogni ciclo, circa 1 ms, l'età sale di 1. Arrivata a 10 torna a zero e la priorità aumenta di 1.

## Compilazione

Servono CMake 3.10 o superiore, un compilatore C11 e pthread.

```bash
cmake -S . -B build
cmake --build build
```

Su Windows con MinGW aggiungi `-G "MinGW Makefiles"` al primo comando. Altri dettagli in [building.md](building.md).

## Uso

```c
#include <stdio.h>
#include "libraryF.h"

int main(void) {
    Queue q;
    int a = 1, b = 2;

    queue_init(&q, FIFO);
    queue_push(&q, &a, 0);         // la priorità conta solo con PRIORITY
    queue_push(&q, &b, 0);

    int* primo = queue_pull(&q);   // a: è entrato per primo
    printf("%d\n", *primo);

    queue_destroy(&q);
    return 0;
}
```

| Funzione | Cosa fa |
|---|---|
| `queue_init` | Inizializza la coda con la politica scelta |
| `queue_push` | Inserisce un elemento con la sua priorità |
| `queue_pull` | Estrae un elemento, oppure restituisce `NULL` se la coda è vuota |
| `queue_to_array` | Copia lo stato della coda in un array, che va liberato con `free` |
| `print_queue_state` | Stampa il contenuto della coda |
| `queue_destroy` | Libera gli elementi rimasti nella coda |

La coda conserva puntatori: la memoria dei dati resta a carico di chi la usa. Le stampe di debug, comprese quelle dell'aging, presuppongono che i dati siano `int`.

## Test

`queue_test` chiede quale politica usare, poi avvia 5 thread che eseguono 7 inserimenti ciascuno, alternati a estrazioni, e stampa lo stato della coda a ogni passo.

```bash
./build/queue_test
```

## Struttura

| Percorso | Contenuto |
|---|---|
| `include/libraryF.h` | L'header da includere |
| `src/queue.c` | Coda e thread di aging |
| `src/scheduling_policy.c` | Inserimento ed estrazione per ogni politica |
| `src/thread_safety.c` | Mutex |
| `tests/queue_test_threads.c` | Test con più thread |
| `presentation.pptx` | Presentazione del progetto |
