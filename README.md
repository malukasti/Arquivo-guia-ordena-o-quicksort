# ⚡ Quick Sort em C

Repositório criado como um **guia rápido de consulta** sobre o algoritmo de ordenação **Quick Sort**, implementado em linguagem C.

A ideia deste projeto é servir como uma referência pessoal para relembrar rapidamente **como o Quick Sort funciona, como implementar e quais são os principais pontos da lógica**, sem precisar revisar todo o conteúdo teórico novamente.

## 🎯 Objetivo

O objetivo é apresentar uma implementação simples e direta do **Quick Sort**, um dos algoritmos de ordenação mais conhecidos e utilizados no estudo de algoritmos e estruturas de dados.

O código serve principalmente como material de consulta para relembrar:

* Como escolher o pivô
* Como realizar a partição do vetor
* Como utilizar recursividade
* Como dividir o problema em subproblemas
* Como ordenar as partes do vetor
* Como funciona a implementação em C

## 🧠 Como funciona o Quick Sort?

O Quick Sort utiliza a estratégia de **Divisão e Conquista**.

De forma simplificada:

```text
              Vetor
                │
                ▼
          Escolhe o pivô
                │
                ▼
        Faz a partição
          /           \
         ▼             ▼
    Menores que     Maiores que
      o pivô           o pivô
         │             │
         ▼             ▼
      Quick Sort     Quick Sort
         │             │
         └──────┬──────┘
                ▼
          Vetor ordenado
```

O algoritmo escolhe um elemento como **pivô** e reorganiza os elementos de forma que:

* Elementos menores que o pivô ficam de um lado;
* Elementos maiores que o pivô ficam do outro lado;
* O processo é repetido recursivamente para as duas partes.

## 🔄 Exemplo

Considere o seguinte vetor:

```text
[8, 3, 1, 7, 0, 10, 2]
```

Escolhendo `7` como pivô, podemos dividir o vetor em partes menores e maiores:

```text
[3, 1, 0, 2]  7  [8, 10]
```

Depois, o algoritmo aplica novamente o Quick Sort em cada uma das partes até que todo o vetor esteja ordenado.

Resultado:

```text
[0, 1, 2, 3, 7, 8, 10]
```

## 💻 Implementação

A implementação foi feita em **C**, utilizando principalmente:

* Vetores
* Ponteiros
* Funções
* Recursividade
* Troca de elementos

Estrutura básica da lógica:

```text
QuickSort
    │
    ├── Escolher pivô
    │
    ├── Particionar
    │
    ├── QuickSort esquerda
    │
    └── QuickSort direita
```

## ⏱️ Complexidade

A complexidade do Quick Sort depende da forma como o pivô divide o vetor.

| Caso        | Complexidade |
| ----------- | ------------ |
| Melhor caso | O(n log n)   |
| Caso médio  | O(n log n)   |
| Pior caso   | O(n²)        |

O pior caso pode acontecer quando o pivô escolhido gera divisões muito desbalanceadas, por exemplo, quando o vetor já está ordenado e sempre escolhemos o primeiro ou último elemento como pivô.

## 📌 Pontos importantes para lembrar

Ao implementar o Quick Sort, os pontos que mais merecem atenção são:

1. **Escolha do pivô**
2. **Lógica da partição**
3. **Troca dos elementos**
4. **Condição de parada da recursão**
5. **Chamadas recursivas para as duas partes**

A estrutura geral pode ser lembrada como:

```text
QUICKSORT(vetor, início, fim)

    se início < fim:

        posição = PARTIÇÃO(...)

        QUICKSORT(esquerda)

        QUICKSORT(direita)
```

## ⚙️ Compilação

Caso o código possua um arquivo `main.c`, pode ser compilado com:

```bash
gcc main.c -o quicksort
```

Depois:

```bash
./quicksort
```

## 🎓 Contexto

Este repositório foi criado como **material de estudo e consulta rápida** durante os estudos de algoritmos e programação em C.

A implementação é propositalmente simples, priorizando a compreensão da lógica do algoritmo em vez de otimizações avançadas.

## 👨‍💻 Autor

**Ryan Michel Silvério da Silva**

Estudante de Ciência da Computação.

---

⭐ Repositório criado para servir como uma referência rápida sempre que for necessário relembrar a implementação do Quick Sort em C.
