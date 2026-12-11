# Pronto Socorro Heap or Quick

Trabalho de Algoritmos e Estruturas de Dados II (UFPR, 2025/2), feito em dupla por Isadora Rodrigues e [Isabella Stuart](https://github.com/isabellasstuart).

O programa tem dois modos:

1. **Pronto Socorro:** uma fila de espera de pacientes organizada como MaxHeap. A enfermeira pode inserir e remover pacientes, alterar prioridades e ordenar a fila com HeapSort.
2. **Análise de algoritmos:** gera um vetor aleatório de 1024 elementos e compara QuickSort (com pivô pela mediana de três), HeapSort e SelectSort em número de comparações e trocas.

📄 **[Relatório completo, código e logs do Valgrind](https://isarodriguese.github.io/pronto-socorro-heap/)**

## Como rodar

```bash
cd codigosC
make
./main
```

## Demonstração

![Menu do pronto socorro](docs/assets/imagens/menu-inicial.png)
![Análise dos algoritmos de ordenação](docs/assets/imagens/opcao2.png)

## O que aprendi

- Implementar um heap com alocação dinâmica (`malloc`/`realloc`) sobre um vetor de structs
- Reduzir o risco do pior caso do QuickSort com a mediana de três
- Verificar vazamentos de memória com Valgrind