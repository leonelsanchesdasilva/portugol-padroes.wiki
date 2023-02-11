Este Wiki se dedica a discutir as variações de implementação da linguagem Portugol e tentar um padrão em uma versão canônica.

Este projeto de padrões do Portugol é uma espécie de hobby, já que queria aprender Portugol nas horas vagas mas descobri que [preciso pagar um curso pra isso](https://www.udemy.com/course/programacao-para-iniciantes/?LSNPUBID=fYpq/jRpw*8&ranEAID=fYpq/jRpw*8&ranMID=39197&ranSiteID=fYpq_jRpw.8-jtdZSH71d.tH15H67j_1zQ). 

A ideia aqui é definir um ou mais padrões de linguagem, mas de forma que qualquer pessoa possa escrever um compilador ou um interpretador para ela.

A linguagem tem, oficialmente, três criadores: António Manso, do [Instituto Politécnico de Tomar](https://ipt.pt), Claudio Morgado de Souza e [Antonio Carlos Nicolodi](https://visualg3.com.br/o-professor-antonio/), várias instituições, e a primeira versão, segundo a Wikipédia, data de 1983. No entanto, nenhum dos autores se propôs a estabelecer um padrão, e entendo que pode não ser um objetivo estimular um padrão, mas é fato que as diferentes decisões de linguagem podem causar confusão, especialmente para quem está aprendendo a usar plataformas diferentes.

Por ser uma linguagem mais voltada ao ensino de programação, as implementações mais populares são dentro de ambientes integrados de desenvolvimento (IDEs), como o [VisualG](https://visualg3.com.br/baixar-o-visualg3-0/), o [Portugol Studio](https://univali-lite.github.io/Portugol-Studio/) e o [Portugol IDE](http://orion.ipt.pt/~manso/Portugol/download/23/portugol23.zip). Nestes casos não há geração de binários, o código não é compilado. O que existe é a interpretação do código em um ambiente fácil de depuração (_debug_).

No entanto, há outras implementações baseadas em C, usando Flex e Bison, para definir a gramática e juntá-la à implementação de cada instrução, estas como compiladores, ou seja, com geração de binários, e ainda transpiladores, que transformam um programa em Portugol em outro escrito em outra linguagem, como JavaScript, por exemplo. 

Aqui me dedico a estudar todas essas implementações, bem como mapear variações entre elas e, finalmente, propor um padrão para o desenvolvimento de futuras ferramentas.

# Dialetos de Portugol

Portugol possui uma variedade de dialetos cujas diferenças só podem ser observadas ao se usar interpretadores e compiladores diferentes. Cada dialeto se parece com outras linguagens de programação que já existem, como C, Delphi e Java. Portanto, escrever um código em Portugol em uma IDE faz este código automaticamente incompatível com qualquer outra IDE.

Um dos objetivos dessa documentação é também conseguir definir uma gramática natural, o mais próximo possível do português.

Dialetos conhecidos de Portugol são: 

## [VisuAlg](https://visualg3.com.br)

VisuAlg é um dialeto baseado em Pascal e Delphi. Um exemplo de implementação está abaixo:

```
algoritmo "ola-mundo"
var a: inteiro
inicio
para a de 1 ate 20 faca
escreva (a:3)
fimpara
fimalgoritmo
```

Espaços e indentação foram removidos para demonstrar, de maneira minimalista, o que um algoritmo em VisuAlg precisa ter para funcionar. 

O avaliador sintático é sensível a quebras de linha. Por exemplo, escrevendo o exemplo anterior numa linha só causa erros:

```
algoritmo "ola-mundo" var a: inteiro inicio para a de 1 ate 20 faca escreva (a:3) fimpara fimalgoritmo
```

Da mesma forma, certas expressões requerem palavras-chave e identificadores na mesma linha. Por exemplo, `algoritmo <identificador>`:

```
algoritmo
"ola-mundo" // Levanta erro
```

```
algoritmo "ola-mundo" // Funciona sem erros
```

O ponto-e-vírgula é opcional. 

## [Portugol Studio/LITE UNIVALI](http://lite.acad.univali.br/portugol/)

Portugol Studio é um dialeto baseado em Java, e escrito em Java. Um exemplo de implementação está abaixo:

```
programa 
{ 
    funcao inicio () 
    {
        escreva("Olá Mundo!\n")
    } 
}
```

O mínimo que o dialeto requer é uma estrutura como a abaixo, que não executa coisa alguma mas funciona sem problemas:

```
programa 
{ 
    funcao inicio () 
    {  } 
}
```

Portugol Studio não é sensível a quebras de linha. O seguinte programa funciona sem problemas:

```
programa { funcao inicio () { escreva("Olá Mundo!\n") } }
```

Não há delimitação de linhas, como ponto-e-vírgula. 

## [Portugol IPT](http://orion.ipt.pt/~manso/Portugol/index.html)

Portugol IPT é um dialeto de Portugol criado pelo professor António Manso, do [Instituto Politécnico de Tomar](https://www.ipt.pt/), em Portugal. Possui seu próprio editor, escrito em Java. Um exemplo de implementação está abaixo:

```
inicio
  escrever "Olá Mundo"
fim
```

Assim como VisuAlg, é sensível a quebras de linha. O seguinte programa causa erro:

```
inicio escrever "Olá Mundo" fim
```

## [G-Portugol](https://en.calameo.com/read/0004099991ff5c615c566)