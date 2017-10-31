## Aula 13: 25/10/2017

As respostas para as perguntas abaixo foram baseadas no seguinte resultado([aqui](https://next.sonarqube.com/sonarqube/dashboard?id=org.sonarsource.java%3Ajava)) 

##### Esse projeto cujo link foi fornecido possui quantas linhas de código? 
65.729 linhas de códigos
##### Quantos “bugs” conhecidos?
Zero bugs
##### Há “code smells”?
Há 184 "code smells"
##### Quantos testes fazem parte do projeto?
2.322
##### Há muito código duplicado? 
Considerado a quantidade de linhas de todo código, que é 65.729, a presença de 1.433 linhas de código duplicado acaba sendo considerado baixo, pois representa esse valor representa menos de 2% ( exatamente 1,4%) do total do código. Porém, essa afirmação depende muita da métrica estabelecida, por exemplo em uma empresa onde tem adotado de forma rígida que se a porcentagem de código duplicado for maior maior que 1% do total , porém outra empresa pode adotar como métrica que deverá ter no máximo 5% de código duplicado, nesse mesmo contexto ambas empresas podem ter o mesmo número de linha de código duplicado e em uma esse valor ser muito e em outra baixo( ou o esperado).

#### Localize alguma duplicidade e verifique o que poderia ser feito para eliminar essa duplicidade.
A classe "BadAbstractClassNameCheck.java" tem as linhas 46-62 duplicada com a classe "BadClassNameCheck.java" linha 37 a 58, além da duplicação nas classes "BadInterfaceNameCheck.java" e "BadInterfaceNameCheck.java" o que poderia ser feito é criar uma classe interface, onde conterá apenas assinatura dos métodos, nesse caso o "ScanFile", e sua implementação seria de responsabilidade da classe que o invocasse.

#### Qual a classe testada que possui o maior percentual de cobertura mas que é menor que 100%? 
A classe "BaseTreeVisitor.java" possui 99.5%.