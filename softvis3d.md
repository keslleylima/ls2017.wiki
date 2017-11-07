#### Aula 14: 01/11/2017

## (a) veja exemplos de uso desta ferramenta
Um exemplo prático do uso da ferramenta que está ate no próprio site é a [Code City](http://softvis3d.com/sonar/project/extension/softvis3d/overview_page?id=org.elasticsearch:elasticsearch&metricFootprint=complexity&metricHeight=ncloc&metricColor=none&layout=district&scale=logarithmic&cameraX=0&cameraY=4009&cameraZ=4025), onde por meio de uma visualização 3D é exibido a estrutura hierárquica do projeto, no exemplo em questão são exibidos as pastas/pacotes do [elasticsearch](http://softvis3d.com/sonar/project/extension/softvis3d/overview_page?id=org.elasticsearch:elasticsearch&metricFootprint=complexity&metricHeight=ncloc&metricColor=none&layout=district&scale=logarithmic&cameraX=0&cameraY=4009&cameraZ=4025) em forma de prédios, onde por meio de duas métricas são determinado a altura e a cor do prédio.Ao iniciar o uso da ferramenta em um determinado repositório é apresentado configurações para determinar uma leitura mais especifica do software, que são:
* Profile, onde possui as seguintes opçoes : defaut, leak period, duplicated lines, customize
* Building Color, onde possui as seguintes opções: number of authors, complexity, coverage, issues, new issues, lines of code, open issues, package name
* Layout, onde possui as opções : evostreet, district

Outros exemplos seriam: [City view of Elasticsearch](http://softvis3d.com/sonar/project/extension/softvis3d/overview_page?id=org.elasticsearch:elasticsearch&metricFootprint=complexity&metricHeight=ncloc&metricColor=none&layout=district&scale=logarithmic&cameraX=0&cameraY=4009&cameraZ=4025), [Evostreet layout of sonar server](http://softvis3d.com/sonar/project/extension/softvis3d/overview_page?id=org.sonarsource.sonarqube:sonarqube&metricFootprint=complexity&metricHeight=ncloc&metricColor=none&layout=evostreet&scale=logarithmic&cameraX=0&cameraY=5650&cameraZ=9713)
## (b) para os exemplos observados identifique quais são as informações relevantes que a ferramenta auxilia a obtenção
Por meio do desenho fica mais claro fazer leitura do software do que por meio da leitura das classes, as principais informações que podem ser obtido por meio da ferramenta é: complexidade de determinada pasta/pacote, numero de autores/contribuintes de cada pasta, taxa de cobertura, linhas de códigos. Todas essas informações podem ser usado como parâmetros na determinação de métricas.
## (c) faça uma avaliação de um parágrafo sobre a ferramenta (você pode esclarecer porque considera a ferramenta útil ou não)
A ferramenta é de grande utilidade pois facilita e muito a leitura do software, podendo apontar como principais beneficios do uso da ferramenta:
* A sua instalação é facil
* Possibilita uma análise de risco simples
* Recomendo para visualização de sistemas que está em evolução