# EP2

Comparação de árvore binária de busca (BST) e árvore AVL em C: inserção, altura e fator de balanceamento.

EP-2 de Estrutura de Dados — Bacharelado em Ciência da Computação, Senac Santo Amaro.

## Objetivo

Comparar a BST e a AVL no mesmo cenário: inserir os mesmos números aleatórios nas duas árvores e medir a altura de cada uma. A AVL mantém a altura menor, então a busca nela tende a ser mais rápida.

## Estrutura do programa

Uma estrutura de nó é compartilhada entre os dois tipos de árvore. As funções inserem elementos, calculam a altura e o fator de balanceamento, e uma função gera o vetor de números aleatórios. Os números gerados são distintos: a faixa de números possíveis é 3 vezes o tamanho do vetor, e cada número gerado é verificado contra os que já existem no vetor.

## Como compilar e rodar

```
gcc main.c arvore.c -o ep2
./ep2
```
