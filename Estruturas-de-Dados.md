# Variáveis

Variáveis são as primeiras estruturas de dados que todo programador aprende. São caracterizadas por ter um nome e armazenar um valor em memória. 

Cada dialeto de Portugol tem sua maneira particular de enunciar variáveis. No Portugol IDE e no Portugol Studio, variáveis podem ser declaradas a qualquer momento no código do programa. Já no VisualG, a declaração se dá após a palavra reservada `var`, no começo do programa.

Para declarar variáveis no Portugol Studio e no Portugol IDE, o começo da linha deve ter o [tipo de dados](https://github.com/leonelsanchesdasilva/portugol-padroes/wiki/Tipos-de-Dados) desejado seguido pela(s) variável(is) que se deseja declarar. 

## Exemplos de Declaração de Variáveis

## Portugol Studio e Portugol IDE

    inteiro n1
    real r1, r2, r3

## VisualG

    Var
        n1: inteiro
        r1, r2, r3: real

Declaradas as variáveis, seus valores podem ser mudados durante o restante do código. Importante dizer que a variável existe depois da declaração: nunca antes. Se houver o uso da variável antes da declaração, o compilador deve apontar um erro. 

Para mudar o valor de uma variável, usa-se o [operador de atribuição](https://github.com/leonelsanchesdasilva/portugol-padroes/wiki/Operadores#atribui%C3%A7%C3%A3o). 

## Exemplos de Atribuição de Valores a Variáveis

### Portugol IDE

    inteiro numero
    numero <- 10
    escrever numero // Deverá escrever '10' no console
    numero <- numero + 30
    escrever numero // Deverá escrever '40' no console

### VisualG

### Portugol Studio

    inteiro numero
    numero = 10
    escreva(numero) // Deverá escrever '10' no console
    numero = numero + 30
    escreva(numero) // Deverá escrever '40' no console

## Vetores

Vetores são variáveis com capacidade de armazenar 0 ou mais valores. São úteis em ocasiões em que é necessário executar uma lógica com múltiplos valores. 

A declaração de um vetor é semelhante a uma variável simples, com a diferença de que um número de posições deve ser informado entre colchetes, após o nome da variável.

### Exemplos de Declaração de Vetores

#### Portugol Studio e Portugol IDE

    inteiro vetor[10]

#### VisualG