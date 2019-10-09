# Atribuição

O operador de atribuição tem como função definir valores para variáveis declaradas no escopo do programa. 

Há pouco consenso sobre como esses operadores devem ser em Portugol. Nas implementações do Portugol IDE e VisualG, o operador de atribuição é o sinal de menor (`<`) seguido de hífen (`-`), formando uma seta da direita para a esquerda (`<-`). 

Nas implementações do Portugol Studio e em alguns compiladores de Portugol, o operador de atribuição é o símbolo de igual (`=`).

## Exemplos

### Portugol IDE

    inteiro numero
    numero <- 10

### VisualG

### Portugol Studio

    inteiro numero
    numero = 10

# Aritméticos

Operadores aritméticos, como o nome sugere, vêm de um ramo clássico e elementar da matemática. Estão presentes em quase todas as linguagens de programação.

## Adição

A adição funciona com pelo menos dois operandos, que podem ser inteiros e/ou reais. O resultado de uma adição é um número que corresponde à soma desses operados. Este número pode ser do tipo `inteiro`, se os dois operandos são do tipo `inteiro`, ou `real`, se pelo menos um operando é `real`. 

    12 + 34 // Retorna 46, `inteiro`
    12 + 34.5 // Retorna 46.5, `real`
    12.5 + 34.5 // Retorna 47, `real`