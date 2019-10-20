# Atribuição

O operador de atribuição tem como função definir valores para variáveis declaradas no escopo do programa. 

Há pouco consenso sobre como esses operadores devem ser em Portugol. Nas implementações do Portugol IDE e VisualG, o operador de atribuição é o sinal de menor (`<`) seguido de hífen (`-`), formando uma seta da direita para a esquerda (`<-`). O VisualG também aceita o mesmo operador do Delphi para atribuição, um sinal de dois-pontos seguido de igual (`:=`).

Nas implementações do Portugol Studio e em alguns compiladores de Portugol, o operador de atribuição é o símbolo de igual (`=`).

No VisualG, variáveis não podem ser inicializadas no momento da declaração. No Portugol IDE e Portugol Studio, as variáveis podem.

No VisualG, apenas uma variável pode ser atribuída por linha. Ainda que uma construção como:

    var
        a, b: inteiro
    inicio
        a <- 2, b <- 4
        escreva(a, b)

não apresente erros na hora de executar, ao imprimir, o resultado será:

    2 0

No Portugol Studio e Portugol IDE, não há esse tipo de restrição.

## Exemplos

### Portugol IDE

    inteiro numero
    numero <- 10
    inteiro n1 <- 1, n2 <- 2, n3 <- 3

### VisualG

    var
        numero: inteiro
        n1, n2, n3: inteiro
    inicio
        numero := 10
        n1 <- 1
        n2 := 2
        n3 <- 3

### Portugol Studio

    inteiro numero
    numero = 10
    inteiro n1 = 1, n2 = 2, n3 = 3

# Aritméticos

Operadores aritméticos, como o nome sugere, vêm de um ramo clássico e elementar da matemática. Estão presentes em quase todas as linguagens de programação.

Diferentemente da atribuição, todas as IDEs seguem o mesmo padrão, o da notação matemática para computadores, sendo a multiplicação representada por um asterisco (`*`) e a divisão representada por barra (`/`). 

Outra operação que é muito popular na aritmética computacional é a operação de módulo - o resto da divisão de um número por outro. Módulo é representada por um sinal de percentual (`%`).

## Adição

A adição funciona com pelo menos dois operandos, que podem ser inteiros e/ou reais. O resultado de uma adição é um número que corresponde à soma desses operados. Este número pode ser do tipo `inteiro`, se os dois operandos são do tipo `inteiro`, ou `real`, se pelo menos um operando é `real`. 

### Exemplos

    12 + 34 // Retorna 46, `inteiro`
    12 + 34.5 // Retorna 46.5, `real`
    12.5 + 34.5 // Retorna 47, `real`

## Subtração

Assim como a adição, a subtração funciona com dois operandos, sendo o resultado um número que representa a quantidade subtraída do primeiro operando pelo segundo operando, portanto, a subtração não é uma operação comutativa (a ordem dos operandos normalmente provoca resultados diferentes).

### Exemplos

    25 - 15 // Retorna 10, `inteiro`
    25 - 12.5 // Retorna 9.5, `real`
    25.5 - 27 // Retorna -1.5, `real`
    25.5 - 17.5 // Retorna 8, `real`

## Multiplicação

A multiplicação funciona com dois operandos e o resultado é igual à soma do primeiro operando um número de vezes igual ao segundo operando. A multiplicação é comutativa como a adição.

### Exemplos

    2 * 3 // Retorna 6, `inteiro`
    2 * 5.5 // Retorna 11, `real`
    7.5 * 4.5 // retorna 33.75, `real`

## Divisão

A divisão funciona com dois operandos e o resultado é igual ao número que separa o primeiro operando em partes iguais um número de vezes igual ao segundo operando. 

Na divisão usando operandos inteiros, o resultado será inteiro, havendo ou não resto da divisão, e o resto da divisão não é obtido como resultado. Na divisão usando pelo menos um operando real, o resultado será real e poderá ter uma parte decimal infinita ou não.

### Exemplos

    10 / 5 // Retorna 2, `inteiro`
    10 / 3.0 // Retorna 3.3333333333333335, `real`

## Módulo

A operação de módulo funciona com dois operandos e o resultado é igual ao resto da divisão do primeiro operando pelo segundo. 

A operação de módulo trabalha apenas com números inteiros.

### Exemplos

    8 % 2 // Retorna 0, `inteiro`
    5 % 3 // Retorna 2, `inteiro`

# Lógicos

Operadores lógicos vêm de outro ramo da matemática: a álgebra, especialmente a álgebra elementar, que rege os princípios básicos da programação. Todas as linguagens de programação implementam, seja por formas primitivas ou sofisticadas, algum nível de lógica matemática. Em lógica matemática, a resolução de uma expressão pode resultar em apenas dois valores possíveis: verdadeiro e falso. Considerando que a implementação física de estruturas computacionais é feita considerando dois estados - passando corrente elétrica ou não em um circuito, estrutura magnetizada ou não em uma unidade de armazenamento de dados, etc -, pode-se dizer que a implementação física de um computador segue à risca os modelos clássicos de lógica matemática.

Para cada operador apresentado, será discutido também os princípios de cada operação lógica.

## Disjunção (`E`)

Em lógica, uma operação de disjunção terá resultado verdadeiro se os dois operandos forem verdadeiros. O resultado da operação será falso se pelo menos um dos operandos for falso. 

Suponha duas sentenças:

"O universo é infinito" e "O ser humano é mortal". Se construirmos uma frase juntando as duas primeiras frases: 

> "O universo é infinito e o ser humano é mortal."

a frase é logicamente verdadeira. Agora, se montarmos uma frase modificando o primeiro operando (frase) para ser falso, teremos:

> "O universo é finito e o ser humano é mortal."

Por mais que "o ser humano é mortal" seja uma afirmação logicamente verdadeira, a afirmação como um todo é logicamente falsa.

Da mesma forma, em Portugol, suponha dois operandos do tipo [Lógico](https://github.com/leonelsanchesdasilva/portugol-padroes/wiki/Tipos-de-Dados#l%C3%B3gico--logico), `universoInfinito` e `serHumanoMortal`. Atribuímos a eles o valor `verdadeiro` e podemos usar o operador `e` da seguinte forma:

### Portugol IDE

    logico universoInfinito <- verdadeiro, serHumanoMortal <- verdadeiro
    escrever universoInfinito e serHumanoMortal

### Portugol Studio

    logico universoInfinito = verdadeiro, serHumanoMortal = verdadeiro
    escreva(universoInfinito e serHumanoMortal)

### Resposta em Console

    verdadeiro

Ainda, podemos definir outras duas variáveis, `nenhumMamiferoBotaOvos` ([falso](https://pt.wikipedia.org/wiki/Ornitorrinco)) e `virusSaoMaioresQueBacterias` (falso) e combiná-las a título de exemplo.

### Portugol IDE

    logico universoInfinito <- verdadeiro, serHumanoMortal <- verdadeiro
    logico nenhumMamiferoBotaOvos <- falso, virusSaoMaioresQueBacterias <- falso
    escrever universoInfinito e serHumanoMortal
    escrever universoInfinito e nenhumMamiferoBotaOvos
    escrever virusSaoMaioresQueBacterias e serHumanoMortal
    escrever virusSaoMaioresQueBacterias e nenhumMamiferoBotaOvos

### Portugol Studio

    logico universoInfinito = verdadeiro, serHumanoMortal = verdadeiro
    logico nenhumMamiferoBotaOvos = falso, virusSaoMaioresQueBacterias = falso
    escreva(universoInfinito e serHumanoMortal)
    escreva(universoInfinito e nenhumMamiferoBotaOvos)
    escreva(virusSaoMaioresQueBacterias e serHumanoMortal)
    escreva(virusSaoMaioresQueBacterias e nenhumMamiferoBotaOvos)


### Resposta em Console

    verdadeiro
    falso
    falso
    falso

## Conjunção (`OU`)

Em lógica, uma operação de conjunção terá resultado verdadeiro se pelo menos um dos dois operandos for verdadeiro. O resultado da operação será falso se ambos os operandos forem falsos. 

Supondo as mesmas sentenças usadas como exemplo no operador de disjunção: 

> "O universo é infinito" (verdadeiro)
> "O ser humano é mortal" (verdadeiro)
> "Nenhum mamífero bota ovos" (falso)
> "Vírus são maiores que bactérias" (falso)

Se montarmos uma frase da seguinte forma: 

> "[Ou] o universo é infinito, ou nenhum mamífero bota ovos."

Por mais que "Nenhum mamífero bota ovos" seja uma afirmação falsa, o resultado combinado das duas afirmações ainda é verdadeiro, porque "O universo é infinito" é uma afirmação verdadeira. 

### Portugol IDE

    logico universoInfinito <- verdadeiro, serHumanoMortal <- verdadeiro
    logico nenhumMamiferoBotaOvos <- falso, virusSaoMaioresQueBacterias <- falso
    escrever universoInfinito ou serHumanoMortal
    escrever universoInfinito ou nenhumMamiferoBotaOvos
    escrever virusSaoMaioresQueBacterias ou serHumanoMortal
    escrever virusSaoMaioresQueBacterias ou nenhumMamiferoBotaOvos

### Portugol Studio

    logico universoInfinito = verdadeiro, serHumanoMortal = verdadeiro
    logico nenhumMamiferoBotaOvos = falso, virusSaoMaioresQueBacterias = falso
    escreva(universoInfinito ou serHumanoMortal)
    escreva(universoInfinito ou nenhumMamiferoBotaOvos)
    escreva(virusSaoMaioresQueBacterias ou serHumanoMortal)
    escreva(virusSaoMaioresQueBacterias ou nenhumMamiferoBotaOvos)


### Resposta em Console

    verdadeiro
    verdadeiro
    verdadeiro
    falso

## Negação (`nao`)

Uma operação de negação, em lógica matemática, recebe um operando - que pode ser também uma expressão que resulta em um valor lógico, ou seja, `verdadeiro` ou `falso` - e inverte o seu valor. 

### Portugol IDE

    logico minhaVariavel <- falso
    escrever nao minhaVariavel

### Portugol Studio

    logico minhaVariavel = falso
    escreva(nao(minhaVariavel))

### Resposta em Console

    verdadeiro