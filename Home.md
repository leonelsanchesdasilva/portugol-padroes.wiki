Este Wiki se dedica a discutir as variações de implementação da linguagem Portugol e tentar um padrão em uma versão canônica.

Este projeto de padrões do Portugol é uma espécie de hobby, já que queria aprender Portugol mas descobri que [preciso pagar um curso pra isso](https://www.udemy.com/course/programacao-para-iniciantes/?LSNPUBID=fYpq/jRpw*8&ranEAID=fYpq/jRpw*8&ranMID=39197&ranSiteID=fYpq_jRpw.8-jtdZSH71d.tH15H67j_1zQ). 

A ideia aqui é definir um padrão de linguagem universal, que já é implementado no [Portugol Studio](http://lite.acad.univali.br/portugol/), por exemplo, mas de forma que qualquer pessoa possa escrever um compilador ou um interpretador para ela.

A linguagem tem, oficialmente, dois criadores: [António Manso], do [Instituto Politécnico de Tomar](https://ipt.pt), e [Antonio Carlos Nicolodi](https://visualg3.com.br/o-professor-antonio/), várias instituições, e a primeira versão, segundo a Wikipédia, data de 1983.

Por ser uma linguagem mais voltada ao ensino de programação, as implementações mais populares são dentro de ambientes integrados de desenvolvimento (IDEs), como o [VisualG](https://visualg3.com.br/baixar-o-visualg3-0/) e o Portugol Studio. No entanto, há outras implementações baseadas em C, usando Flex e Bison para definir a gramática e juntá-la à implementação de cada instrução. Aqui me dedico a estudar todas essas implementações, bem como mapear variações entre elas e, finalmente, propor um padrão para o desenvolvimento de futuras ferramentas.