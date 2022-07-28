# Diário de Pesquisa

### 28-07-2022
- Apresentação da Interface parcial de consulta

### To do:
- Finalizar a interface de consulta.
- Arrumar o scretch da interface.
- Mudar os sliders da interface por SpinBox
- Arrumar o tamanho do TabWidget

### 21-07-2022
- Apresentação da mudança da visualização.

### To do:
- Escrever a proposta do TCC.
- Finalizar a interface de consulta.
- Arrumar o scretch da interface.

### 14-07-2022
- Apresentação dos clusteres finalizados e discussão sobre reformulação da interface e proposta do tcc.

### To do:
- Reformular a interface seguindo as instruções do caderno.

### 23-06-2022 
- Apresentação da nova interface com a visualização do OSM.

### To do:
- Integrar o [K-means](https://github.com/marcoscastro/kmeans).
- Finalizar a apresentação da FACEPE -> [Templates](https://drive.google.com/drive/u/0/folders/1T0L21qSnDQ2BzuB_bH0UTk9qz6qj5uzK).
- Fazer o biding do C++ com o QML. UL: [Dynamic](https://stackoverflow.com/questions/44943947/qml-dynamic-map-object-creation), [Bind](https://stackoverflow.com/questions/41232999/two-way-binding-c-model-in-qml).

### 16-06-2022 

### To do:
- Integrar o [K-means](https://github.com/marcoscastro/kmeans) e o [DBSCAN](https://github.com/CallmeNezha/SimpleDBSCAN).
- Arrumar as funcionalidades da viu agora com o Open Street Map integrado.

### 09-06-2022 Reunião (MO, NF)
- Apresentação das novas funcionalidades da interface.

### To do:
- Deixar os retângulos do KS transparentes.
- Interpolar todos os pontos da distribuição salvando o máximo e o minimo na view.
- Integrar o [MapBox](https://github.com/mapbox/mapbox-gl-js) ou o [Open Street Map](https://doc.qt.io/qt-5/location-plugin-osm.html) na aplicação.
- Integrar o [K-means](https://github.com/marcoscastro/kmeans) e o [DBSCAN](https://github.com/CallmeNezha/SimpleDBSCAN).

### 26-05-2022 Reunião (MO, NF, PF)
- Apresentação da nova interface de visualização do Qt.

### To do: 
- Finalizar o desenvolvimento do K-Medoids. 
- Tentar encaixar os outros algoritmos de clustering (K-Means, Aglomeração).

### 28-04-2022 Reunião (MO, NF, PF)
- Apresentação do desenvolvimento da visualização.

### To do:
- MO: Tirar o fator do 'resolution' por enquanto já que o mapa de NY está fixo.
- MO: Adicionar o combobox com os valores do header do csv adicionado.
- MO: Usar o K-Means como cluster. Talvez o calculo do centro não fique muito claro, nesse caso implementar o [K-medoids](https://www.geeksforgeeks.org/ml-k-medoids-clustering-with-example/) 
- MO: Conseguir fazer com que a aplicação volte desde o inicio. Adicionar um botão de Exit também.
- MO: Respeitar o aspect ratio quando fizer o resize da janela. 

### 31-03-2022 Reunião (MO, PF)
- Apresentação da lista de modelos e atualizações do codigo.

### To do:
- MO: Para os parâmetros double, discretizar os pontos interessantes
- MO: Mudar a AABB da quantile quadtree para ser só a cidade de Nova York, não o estado.
- MO: Focar no desenvolvimento do mapa para a visualização dos dados e os bounds da quantile quadtree por nível.

### 24-03-2022 Reunião (MO, NF, PF)
- Apresentação da correção do teste de KS e modelo com os dados dos taxis

### To do
- MO: Otimizar o teste de KS para uma consulta em log
- MO: Mudar o código para que tenha pares por nível e do mesmo nível.
- MO: Mudar a AABB da quantile quadtree para ser só em Nova York, não no mundo todo.
- MO: Atualizar o teste para que a consulta seja de varias colunas (preço, distância, número de passageiros).
- MO: Mudar os boxplots para ser em relação a diferência entre o valor real e os valores dos sketches.
- MO: Após todas as tasks, focar no desenvolvimento do mapa para a visualização dos dados e os bounds da quantile quadtree por nível.

### 10-03-2022 Reunião (MO, NF, PF)
- Apresentação da distribuição de todos os valores de KS para os diferentes pares dentro e fora dos sketches.

### To do
- MO: Fazer a mesma visualização só que agora para a os diferentes níveis da quantile quadtree.
- MO: Adicionar os valores reais como dataset nos experimentos.(Começar por baixo, pega um mês do dataset dos [taxis amarelos](https://www1.nyc.gov/site/tlc/about/tlc-trip-record-data.page)

### 02-03-2022 Reunião (MO, NF, PF)
- Apresentação do desenvolvimento da semana com as distribuições da cdf dos sketches.

### To do
- MO: Para todos os pares 2-à-2 de distribuições variando a mediana e o desvio padrão calcular o KS dentro e fora do sketch. Para todos os póssiveis valores de ks plotar as duas distribuições, uma para os ks's fora dos sketches e outra com eles dentro.
- MO: Preencher a quantile quadtree e para um determinado nível de resolução, calcular o KS entre dois pares de retângulos (2-à-2 e sendo esses retângulos todas as subdivisões do região nessa resolução) e comparar com o KS real desses pares. 

### 24-02-2022 Reunião (MO, NF, PF)
- Apresentação dos gráficos do erro da cdf.

### To do 
- MO: Preencher 2 distribuições dentro dos sketchs e fora deles. Calcular o valor do KS entre as distribuições e entre os sketches. Verificar o quanto esse valor se distancia.
- MO: Preencher a quantile quadtree e para um determinado nível de resolução, calcular o KS entre dois pares de retângulos (2-à-2 e sendo esses retângulos todas as subdivisões do região nessa resolução) e comparar com o KS real desses pares. 


### 17-02-2022 Reunião (MO, NF, PF)
- Apresentação das novas features dos sketches e codigo dos experimentos com o algoritmo de Kolmogorov Smirnov.

### To do
- MO: Pegar 2 distribuições Gaussianas diferentes e discretizar o tempo para pegar amostras (# >= 10000) e calcular o valor da distância de KS. Despois fazer esse mesmo calculo para os 4 sketchs e verificar o quanto a distância entre os valores da distribuição utilizando os sketchs muda. Lembrar de fazer esse calculo para várias distribuições variando o desvio padrão e média em um determinado intervalo para as distribuições gaussianas. Verificar se o erro da cdf não ultrapassa 2 * epsilon.
- MO: Fixar a profundidade 5 na arvore e calcular a distância de Kolmogorov para a configuração de sketchs nas folhas ou em todos os nós e salvar a distância dos pares de todos os sketchs 1 à 1. Verificar se temos números parecidos nos pares. Fazer um sumário (pode ser por boxplot) dessas distâncias . Entender a similaridade das distâncias para concluir se a ideia do pontoeiro para distribuições parecidas vale a pena.


### 10-02-2022 Reunião (MO, NF)
- Apresentação do GK arrumado e todas os objetivos da semana anterior concluidos. Apresentação das distâncias de [Kullback–Leibler](https://en.wikipedia.org/wiki/Kullback%E2%80%93Leibler_divergence) e [Kolmogorov-Smirnov](https://en.wikipedia.org/wiki/Kolmogorov%E2%80%93Smirnov_test#:~:text=The%20Kolmogorov%E2%80%93Smirnov%20statistic%20quantifies,distribution%20functions%20of%20two%20samples) como uma alternativa para sumarizar distribuições semelhantes pelo mesmo sketch. [15].


### To do
- MO: Arrumar os dados da tabela colocando as unidades mais comuns de tempo e memória e mostrando a relação de crescimento com os fatores de trade-off.
- MO: Para cada sketch fazer a consulta de cdf. cdf(x) = [rank(x) / N]
- MO: Construir uma função onde dado 2 sketchs a função é capaz de retornar a maior distância entre os pontos da cdf (Kolmogorov-Smirnov). A ideia é distretizar no eixo x escolhendo a resolução de discretização e calculando a cdf de cada ponto do eixo para os dois sketchs e salvando a maior distância.
- MO: Pegar 2 distribuições Gaussianas diferentes e discretizar o tempo para pegar amostras (# >= 10000) e calcular o valor da distância de KS. Despois fazer esse mesmo calculo para os 4 sketchs e verificar o quanto a distância entre os valores da distribuição utilizando os sketchs muda.
- MO: Fixar a profundidade 5 na arvore e calcular a distância de Kolmogorov para a configuração de sketchs nas folhas ou em todos os nós e salvar a distância dos pares de todos os sketchs 1 à 1. Verificar se temos números parecidos nos pares. Fazer um sumário (pode ser por boxplot) dessas distâncias . Entender a similaridade das distâncias para concluir se a ideia do pontoeiro para distribuições parecidas vale a pena.

### 03-02-2022 Reunião (MO, NF, PF)
- Apresentação do novo experimento com a taxa de erro menor para os sketchs

### To do
- MO : Arrumar o metodo do quantile do GK. Ele ainda está falhando. Adicionar o tempo de consulta na tabela dos algoritmos. Fazer o mesmo teste mas agora vendo a influencia de se utilizar sketchs em todas as folhas.

### 27-01-2022 Reunião (MO, NF, PF)
- Apresentação dos gráficos corrigidos com o boxplot da distribuição do erro do Elastic e da nossa estrutura.

### To do
- MO : Arrumar a falta do return no quantile do GK. Botar a estrutura para rodar com parâmetros de erro menores para serem comparaveis ao Elasticsearch. Gerar uma tabela ou gráfico em função do erro, memória, velocidade (mostrar os trade-offs, olhar o desenho do caderno para pegar a referencia da tabela). 

### 13-01-2022 Reunião (MO, NF)
- Apresentação dos gráficos com os testes completos do MongoDB com suas respectivas justificativas.

### To do
- MO : Realizar os gráficos de tempo médio de consulta adicionando o desvio padrão neles. Realizar os testes do Elastic com as consultas e por fim criar o gráfico boxplot com a distribuição dos erros para cada quantil em relação  a nossa estrutura e ao elasticsearch (semelhante a figura 12 do paper do QDS [14])

### 16-12-2021 Reunião (MO, NF)
- Apresentação dos gráficos com os testes completos do ElasticSearch. Demonstração de todos os testes do Spark com suas respectivas justificativas.

### To do
- MO : Deixar o Spark de lado por enquanto e realizar testes com o MongoDB. Para o teste do quantil, realizar os 4 quantis (25, 50, 75, 100). Medir também a acurácia das consultas para diferentes quantis e para o nosso dataset. No fim, ter o teste do ElasticSearch e do MongoDB com o mesmo dataset e tendo as mesmas consultas com mais pontos.

### 8-12-2021 Reunião (MO, PF)
- Teste realizado com o ElasticSearch.

### To do
- Mo : Fazer um teste so do update com o ElasticSearch. Depois fazer o update com as consultas. Verificar a diferença entre fazer as queries entre as inserções e apenas após inserir N pontos. Nossa ideia é criar uma biblioteca parecida que lê um json e processa o dado para a quantile quadtree. No Spark: inserir todos os dados, verificar quanto tempo demora, depois verificar quandto tempo demora para inserir todo mundo e fazer as consultas. Após isso, testar como o insertInto() funciona para verificar se ele permite que o codigo fique mais eficiente.

### To do
- MO : Verificar apenas o tempo de update do Spark. Fazer a projeção isometrica entre as coordenada do mapa no ElasticSearch

### 1-12-2021 Reunião (MO, PF)
- Discussão sobre o uso do ElasticSearch e o Spark

### To do
- MO : Verificar apenas o tempo de update do Spark. Fazer a projeção isometrica entre as coordenada do mapa no ElasticSearch

### 25-11-2021 Reunião (NF, MO, PF)
- NF, MO, PF : Apresentação do Spark e do ElasticSearch rodando no servidor do CIn. 

### To do
- NF, PF : Escrita da introdução do paper
- MO : Rodar e medir as consultas e inserções no Spark e no ElasticSearch. Procurar se existem indices espaciais para o Spark e o ElasticSearch.

### 18-11-2021 Reunião (NF, MO)
- NF, MO : Apresentação do uso do ElasticSearch com a interface do Kibana com dados estáticos e dinâmicos. 

### To do
- NF, PF : Escrita da introdução do paper
- MO : Colocar o Spark e o ElasticSearch localmente no servidor do Cin e realizar as operações de quantil com os dados que foram usados na Quantile Quadtree.

### 4-11-2021 Reunião (NF, MO)
- NF, MO : Apresentação dos testes iniciais com o Spark e o Flink. 

### To do
- NF, PF : Escrita da introdução do paper
- MO : Aprender a usar o ElasticSearch de forma estática. Em seguida, carregar os dados de forma dinâmica. Por fim, realizar os testes com as 3 ferramentas com os diferentes datasets e comparar os tempos. Os testes devem ser simples como o tempo de inserção e consulta por exemplo.

### 28-10-2021 Reunião (NF, MO, PF)
- NF, MO, PF : Apresentação da planilha com os softwares de processamento de dados stream encontrados.

### To do
- NF, PF : Escrita da introdução do paper
- MO : Fazer um código simples que carrega os bancos de dados e faz uma consulta de estatistica de ordem com as seguintes ferramentas : Spark, Flink, OpenSearch e Kafka

### 22-10-2021 Reunião (NF, MO, PF)
- NF, MO, PF : Discussão sobre a PMQ e como fazer um paralelo com a Quantile Quadtree

## To do
- NF, PF :  Escrita da introdução do paper
- MO : Pesquisa exploratoria sobre softwares de estatistica de ordem para dados streaming. Compartilhar uma tabela com as informações dos softwares encontrados.

### 14-10-2021 Reunião (NF, MO, PF)
- NF, MO, PF : Retorno e apresentação da segunda parte da IC pela FACEP

## To do
- NF, MO, PF : Leitura do paper do PMQ [13]

### 20-09-2021 Reunião (NF, MO)
- NF : Revisão do texto do relatório final
- MO : Apresentação do novo modelo do relatório

## To do
- MO : Fazer o resumo do CONIC
- MO : Aplicar as alterações necessárias nas imagens e no texto

### 13-09-2021 Reunião (NF, MO)
- MO : Apresentação do desenvolvimento final do relatório.

## To do 
- MO : Leitura de [12]

### 16-08-2021 Reunião (NF, MO, PF)
- MO : Apresentação da parte inicial do desenvolvimento do relatório.

## To do 
- MO : Adicionar uma figura que represente como a nossa estrutura funciona para ser um estilo mais didático.
- MO : Revisar os erros do relatório e fazer a devida correção.

### 09-08-2021 Reunião (NF, MO, PF)
- MO : Apresentação final da interface visual do projeto e versão inicial do relatório.

## To do 
- MO : Mudar a cor da região de consulta amarela para uma cor mais escura.
- MO : Escrever o relatório final.

### 02-08-2021 Reunião (NF, MO, PF)
- MO : Apresentação da modificação da View com a nova funcionalidade, removida a flag, adicionados as opções de visualização, zoom otimizado e posicionamento de diversas queries.

## To do 
- MO : Boxplot ficou faltando.
- MO : Escrever os capitulos 3 e 4 do relatório final.


### 26-07-2021 Reunião (NF, MO, PF)
- MO : Apresentação da estilização nova da quadtree, adicionada a flag de ativar e desativar a visualização do nivel da quadtree e colorida as areas de consulta e dos skeths.

## To do 
- MO : Remover a flag e botar uma box de configurações para as possíveis visualizações como "Raw data", "Quadtree levels", "Heat map".
- MO : Modificar o Widget do Canvas para uma Graphic scene, para poder dar suporte às queries dinâmicas que ficaram faltando.
- MO : Boxplot ficou faltando.
- MO : Movimentar o Canvas com o mouse.

### 19-07-2021 Reunião (NF, MO, PF)
- MO : Apresentação da nova interface com o data source da stream podendo ser feito por um arquivo de configuração JSON ou pela configuração de parametros dos métodos. Adição do zoom ao canvas. Ateração do nome "citys" para "cities". Inserido o nível da quadtree a medida que os pontos são adicionados ao modelo. Informações do sketch também são disponibilizadas na interface.

## To do
- MO : Deixar as bordas da quadtree mais cinzas.
- MO : Adicionar uma flag para ativar ou desativar a visualização do nivel da quadtree.
- MO : Mostrar o boxplot dos elementos de cada query junto a interface. [10]
- MO : Deixar as queries vivas no canvas, podendo redimensionar os elementos da query e botar o boxplot dessa query na interface.
- MO : Poder arrastar o mapa com o mouse.
- MO : Usar as cores para colorir as areas de consulta e os sketchs. [11]

### 12-07-2021 Reunião (NF, MO, PF)
- MO : Apresentação da interface com a fonte de dados stream sendo um arquivo de configuração JSON. Remoção do pontos manuais na interface.

## To do
- MO : Fazer o zoom no canvas que ficou faltando.
- MO : Quando ocorrer a escolha do sketch, os deve aparecer uma caixinha com os parâmetros do sketch escolhido.
- MO : Mudar o nome "citys" para "cities".
- MO : Mostrar o nível da quadtree à medida que ocorre a atualização dos dados. Com o usuario podendo pausar e consultar o estado da quadtree a qualquer momento. Procurar usar os timers do Qt para isso.
- MO : Quando pegar o retângulo de dentro da quadtree, plotar as informações do sketch, quantos elementos tem no sketch, imprimir seu sumário.

## 28-06-2021 Reunião (NF, MO, PF)
- MO : Demonstração da interface inicial do projeto com o uso do Qt e finalização da documentação, só faltando revisão e ajuste.

### To do
- MO : Integrar modelo MVC na interface com o usuário. 
- MO : Criar a geração dos pontos de uma stream, podendo pausar o feeding de dados.
- MO : O Controlador se encarrega de cuidar dessa fonte de dados
- MO : Remover a adição de pontos manuais.
- MO : Poder fazer um zoom no canvas.

## 21-06-2021 Reunião (NF, MO, PF)
- MO : Apresentação dos resultados os experimentos da quantile quadtree com todos os sketchs e os tipos diferentes de stream com altura da arvore 5 e 10, para os casos com os sketchs apenas nas folhas e em todos os nós. Apresentação do avanço da documentação.

### To do 
- MO : Fazer os tutoriais de Qt e integrar a parte grafica com o backend desta estrutura
- MO : Mostrar o erro relativo dos experimentos que ficou faltando
- MO : Terminar a documentação.

## 21-06-2021 Reunião (NF, MO, PF)
- MO : Apresentação dos resultados os experimentos da quantile quadtree com todos os sketchs e os tipos diferentes de stream com altura da arvore 5 e 10,

### To do 
- MO : Rodar os experimentos com os sketchs apenas nas folhas.
- MO : Usar o metodo do allocator ou um sizeof em cada estrutura para ver o tamanho exato de alocação da memoria e comparar o teste com o valgrid.
- MO : Nos plots da distribuição usar a escala log no tempo de consulta.
- MO : Nos experimentos de consulta plotar o desvio padrão.
- MO : Terminar a documentação.

## 07-06-2021 Reunião (NF, MO, PF)
- MO : Apresentação dos calculos teoricos do DCS 

### To do 
- MO : Verificar novamente se o algoritmo do DCS está correto e executar todos os testes do algoritmo para verificar se ta tudo ok.

## 31-05-2021 Reunião (NF, MO, PF)
- MO : Discussão sobre o motivo o kernel ter finalizado o experimento do DCS para dados uniformes com tamanho de apenas 10^7 e profundidade 10 na quadtree.

### To do 
- MO : Dissecar o algoritmo do DCS novamente e verificar se não tem nenhum bug aparente. 
- MO : Atualizar o código dos experimentos mais recentes no git e apresentar um README de como executá-los. 


## 25-05-2021 Reunião (NF, MO, PF)
- MO : Apresentação dos slides com os gráficos de tempo de consulta, tempo de update, tempo de construção da árvore, desvio padrão do tempo de consulta, e diferença entre os ranks reais e aproximados.

### To do 
- MO : Criar um gráfico box plot para representar as diferenças entre os ranks reais e ranks aproximados (erro relativo).
- MO : Criar um gráfico de linhas para representar o erro acumulado das consultas a medida que o tamanho da stream vai aumentando.
- MO : Usar somente as profundidades 5, 10 e 15 na quadtree, no entanto aumentar o tamanho da stream, também rodar os experimentos com os dados uniformes e deixar claro o método de geração, lembrar de contar os pontos à partir de uma stream de 100000, onde os dados são mais relevantes.
- NF : Pedir acesso a uma máquina virtual no cin para rodar mais experimentos se possível.

## 17-05-2021 Reunião (NF, MO, PF)
- MO : Apresentação dos slides do que foi proposto na reunião do dia 10-05-2021, mostrando o código do que foi atualizado e a correção dos bugs com o uso do [Valgrind](https://valgrind.org/) para verificar os leaks de memória.

### To do
- MO : Executar agora todos os algoritmos e os testes dos experimentos e mostrar os gráficos na próxima reunião.  

## 10-05-2021 Reunião (NF, MO, PF)
- MO : Apresentação do slide proposto na reunião do dia 27-04-2021, mostrando os resultados da comparação de ranks, o comportamento do código com o uso do método de cidades com o tamanho da stream aumentada.

### To do
- MO : Corrigir o bug apresentado na query do QDigest e mudar a implementação do DCS.
- MO : Modificar o gráfico do desvio padrão das consultas para ele aparecer junto ao de tempo de consulta.
- MO : Corrigir os seguintes nomes : (construct time -> construction time), (deep -> depth)
- MO : Aumentar os pontos intermediarios que aparecem no gráfico para mostrar o comportamento linear que queremos observar. Para melhorar essa análise, seria bom utilizar uma unica stream de 10^7 elementos e salvar nos testes os pontos importantes (ex: quando a stream chegar a 10^6, 5 * 10^6, etc).
- MO : Quando a escala em algum eixo ficar bem pequena, colocar os dados na forma logaritmica.

## 27-04-2021 Reunião (NF, MO, PF)
- MO : Apresentação do slide proposto na reunião do dia 19-04-2021, mostrando todos os resultados pedidos.

### To do
- MO : Aumentar o tamanho das streams usadas, chegando a ordem de 10 à 100 milhões.
- MO : Criar um código a parte para calcular os ranks reais das streams usadas na força bruta e comparar a resposta que a quantile quadtree da, e plotar tudo isso em um novo gráfico.
- MO : Alterar o gráfico das consultas para mostrar também o desvio padrão do tempo de cada consulta.
- PF : Fazer a mesma bateria de testes para a sua implementação da quantile quadtree, e comparar com os gráficos apresentados.

## 19-04-2021 Reunião (NF, MO, PF)
- MO : Apresentação do profiler usando a nova implementação do Q_Digest e a melhora apresentada.

### To do
- MO : Rodar os dois modelos principais de geração de stream atuais (a das cidades e a uniforme) com diferentes tamanhos de stream e plotar a relação entre o tamanho da stream vs tempo de construção, tempo de consulta e memória usada para cada um dos quantile sketchs.
- MO : Fazer a apresentação dos resultados e de como isso foi feito pela semana de forma mais visual (.ex : power point), lembre-se que as pessoas tem pouco tempo, mostre somente o que é mais interessante. 

## 12-04-2021 Reunião (NF, MO, PF)
- MO : Apresentação do profiler usado no Gk e no KLL dentro da Quantile Quadtree.

### To do
- MO: Separar os testes de construção e consulta para do profiler.
- MO: Fixar a semente do gerador aleatório  nos testes relacionados do profiler.
- MO: Remover as flags de otimização na fase de compilação.
- MO: Tentar transformar a chamada da região de busca em algo iterativo, criando uma função de change box para os bounds do pai, podendo assim subir e descer como na recursão facilmente.
- MO: Reformular os nomes das funções setters/getters, o polimorfismo nesse caso não é uma boa prática.
- MO: Otimizar o código onde for possível, e provar porque a mudança feita foi uma melhoria.  

## 5-04-2021 Reunião (NF, MO, PF)
- MO : Apresentação do uso das ferramentas propostas na reunião do dia 1/04/2021.

### To do
- MO : Focar em uma atividade, ao invés de ficar fazendo varias coisas ao mesmo tempo.
- MO : Finalizar os testes de unidade e de correção.
- MO : Integrar o código otimizado da quantile quadtree na master e ai sim tentar melhorar o desempenho.
- MO : Tirar a criação do novo objeto do ponto na recursão.
- MO : Tentar aplicar o [FlameGraph](https://github.com/brendangregg/FlameGraph) usando o outro esquema de execução. 

## 1-04-2021 Reunião (NF, MO, PF)
- MO : Apresentação dos novos experimentos com a quantile quadtree.
- NF : Apresentação de como discretizar os pontos de uma resolução.
- PF : Apresentação da ferramenta [gprof](https://ftp.gnu.org/old-gnu/Manuals/gprof-2.9.1/html_mono/gprof.html) e [FlameGraph](https://github.com/brendangregg/FlameGraph) para a analise dos experimentos.

### To do
- MO : Voltar a preencher o diário de pesquisa.
- MO : Remodelar os programas dos experimentos para que o arquivo de saida não fique como um atributo do arquivo de entrada.
- MO : Discretizar os pontos de fato (não fazer apenas o cast de double para int) out gerar os pontos da stream já discretizados.
- MO : Adicionar o tipo de consulta para os experimentos (rank, cdf, ou quantile).
- MO : Incomporar o FlameGraph nos experimentos e ver o tempo de execução com os graficos gerados.

## 14-01-2021 Reunião (NF, MO, PF)
- MO : Apresentação da implementação do DCS e discussão sobre os testes feitos por MO.

### To do
- MO : Melhoria dos testes, buscar ter melhores dúvidas sobre os problemas e saber o que se perguntar eficientemente de uma algoritmo e realizar os gráficos propostos, além de mudar a entrada com diferentes distribuições. 

## 7-01-2021 Reunião (NF, MO)
- Apresentação e provas matemáticas do algoritmo DCS.

### To do 
- MO : Implementação do DCS e do Count Sketch, que é usado pelo DCS, e testes sobre ambos os algoritmos.

## 17-12-2020 Reunião (NF, MO, PF)
- Apresentação da implementação do algoritmo do KLL e organização dos testes.

### To do
- MO : Leitura do algoritmo do DCS e organização melhor da estrutura do projeto.

### 10-12-2020 Reunião (NF, MO, PF)
- Apresentação e provas matemáticas do algoritmo KLL.

### To do
- MO : Implementação do algoritmo KLL.

### 4-12-2020 Reunião (MO, PF)
- Apresentação do código feito por MO sobre o algoritmo GK.

### To do
- MO,PF,NF : Leitura do algoritmo KLL apresentado em [8].
- MO : Busca e leitura sobre unidades de teste em c++.

## 19-11-2020 Reunião (NF, MO, PF)
- Discussão do algoritmo GK, e revisão dos conceitos matemáticos abordados.
- Parte dos conceitos da aula de [8] não aparentavam estar sendo atendidos, então foi necessário fazer uma nova pesquisa sobre o algoritmo.

### To do
- MO,PF,NF : Reler novas notas sobre GK e procurar a o paper do algoritmo original.

## 12-11-2020 Reunião (NF, MO, PF)
- MO: Apresentação da implementação do algoritmo Q-Digest.
- PF: Apresentação do algoritmo GK da seção 4.2 de [8].

### To do 
- MO,PF,NF : Revisão do algoritmo GK da seção 4.2 de [8] e verificar os conceitos abordados. 

## 05-11-2020 Reunião (NF, MO, PF)
- Discussão do algoritmo do Q-Digest e apresentação da implementação feita por MO.

### To do
- MO: Adicionar o uso do buffer para os casos específicos do algoritmo e a leitura da seção 4.2 de [8].

## 29-10-2020 Reunião (NF, MO, PF)
- Apresentação do código feito por MO para os algoritmos do Tug-Of-War [Plus/Plus Plus].

### To do
- MO: Leitura e implementação do algoritmo da seção 4.1 de [8].

## 08-10-2020 Reunião (NF, MO, PF)
- Apresentação da implementação do algoritmo de FM feito por MO.
- Visualização das novas notas do Jelani Nelson ([7]).
- Revisão dos cálculos do algoritmo.

### To do
- MO: Ler as notas em [7] e corrigir alguns erros de implementação.

## 01-10-2020 Reunião (NF, MO, PF)
- Prova das equações de aula do professor Jelani Nelson.
- Estudo da ideia geral da constante usada no algoritmo de FM não idealizado e refinado.
- Liberação do arquivo [6] para o estudo de funções k-wise independentes. 

### To do
- MO: Continuar implementação do algoritmo visto em [4] e [5].

## 22-10-2020 Reunião (NF, MO, PF)
- Prova dos cálculos apresentados no algoritmo da aula passada e uma revisão na logica do mesmo.

### To do
- MO: Fazer uma implementação do algoritmo mostrado nas notas de aula e revisar o que foi mostrado.

## 15-10-2020 Reunião (NF, MO, PF)
- Apresentação do modelo de Linear Sketch
- Apresentação e uso do modelo de Linear Sketch para o algoritmo do Tug-of-War Sketch.

### To do
- MO: Leitura do capítulo 7 e tópico 6.1 das notas de aula de Dartmouth [5].

## 21-09-2020 Reunião (NF, MO, PF)
- Revisão do que foi visto em [4] e [5], a ideia geral do algoritmo de FM.

### To do
- MO: Implementação simples do algoritmo visto em [4] e [5] (se possível até o dia 24-09-2020).
- NF: Revisão dos cálculos do algoritmo de FM em [4] e a razão do termo '1/2' na aproximação.

## 10-09-2020 Reunião (NF, MO, PF)
- Revisão do algoritmo de Morris. 
- Revisão das leituras passadas da semana.

### To do
- NF: Compartilhar as notas para a próxima semana.
- MO: Ler e compreender as notas [4] e [5].
- MO: Mostrar uma implementação de Morris sem o delta fixo.

## 03-09-2020 Reunião (NF, MO, PF)
- Apresentação do algoritmo de Morris. 
- Analise do algoritmo citado acima, sua corretude e complexidade.

### To do
- NF: Compartilhar as notas do Jelani Nelson
- PF: Compartilhar as notas de aula.
- MO: Revisar as notas e compreender as contas principais.
- MO: Implementações simples para testar o algoritmo principal e seus variantes.
- MO: Leitura de [2] e [3].

## 20-08-2020 Reunião (NF, MO, PF)
- Apresentação de NF sobre mergeable data sketches para estatísticas de ordem.
- Discussão sobre objetivos do projeto.

### To do
- MO: Leitura de [1].
- Criar repositório GitHub.
- Marcar próxima reunião para 1ª. semana de Setembro.

### Bib

[1] [Babcock et al. Models and Issues in Data Streams](https://dl.acm.org/doi/10.1145/543613.543615)

[2] [CS 229r: Algorithms for Big Data Lecture 1, prof Jelani Nelson](https://github.com/mhco0/Big-Data-IC/blob/master/research/lec1.pdf)

[3] [Estruturas de Dados para Analise Interativa de Big Data no Modelo Streaming](https://github.com/mhco0/Big-Data-IC/blob/master/research/IC_Algoritmos_Big_Data.pdf)

[4] [CS 229r : Algorithms for Big Data Lecture 2, prof Jelani Nelson](https://github.com/mhco0/Big-Data-IC/blob/master/research/lec2.pdf)

[5] [Data Stream Lectures, Dartmouth Cap.2](https://github.com/mhco0/Big-Data-IC/blob/master/research/data-streams-lecnotes.pdf)

[6] [k-wise Independent Hashing and Applications](https://github.com/mhco0/Big-Data-IC/blob/master/research/lec5.pdf)

[7] [Prof Jelani Nelson new notes](https://github.com/mhco0/Big-Data-IC/blob/master/research/notes.pdf)

[8] [Chapter 4: Summaries for Ordered Data](http://dimacs.rutgers.edu/~graham/ssbd/ssbd4.pdf)

[9] [W Noble. A Quick Guide to Organizing Computational Biology Projects](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2709440/)

[10] [Qt Boxplot] (https://www.qcustomplot.com/index.php/demos/statisticaldemo)

[11] [Color Brewer](https://colorbrewer2.org/#type=qualitative&scheme=Paired&n=12) 

[12] [FPCubes] (https://mail-attachment.googleusercontent.com/attachment/u/0/?ui=2&ik=2cddf5ca06&attid=0.1&permmsgid=msg-f:1710814996595223910&th=17be092cd4782d66&view=att&disp=inline&realattid=f_ktj0vmyu0&saddbat=ANGjdJ-AWHrU1rrM6IzpKJcSdpAAOewDcArKIo1R6HrWtNL6_ZEebcySd54SWE360p_UUIoTues_nmY8f6KVkWAP_mZBUZB2hfz-3S4zhFu6XbnwDHx6J0C3tJLF2QXyvIF9w8v4tLdNNn0mI-Fx_ltcbm3D30bXwdcVlPMwN7qMtD88FUHH3QmGsqt-hK3OXDQULEklsBcD590Cv03UOVCoV-unir-l3yZDHKUhgeQGh6HYpqYgVQk6DY3dWBflzr-jUTdk2AUjYN8ukoWIWqbEtk-flmH3tge28uhzVSQgJoqwOWn-6lDSBy87BaibMCNDs-XcPcrz4SMFweSZj3H5u0lHr3XscTvxmF5fVtwNEHYGd4dazd0xC0zxAGhGtX0N0QLZTJxYcxX11rqTZbOd-AAstzW4pDwbvegO--CmrCl1sz145NPpA8nXFKIvWI-f3GnKayeubDjuhwRT81lH04oXClAtuPgBAUHDE38MDFHhH-Gj2uw9dEI39DNyTvPj1TZxakZU3Lyb_tzz_1y3r4260NZ-xsGV3mPoutd5BvlhOYrQpHIEdVscyvEPlz0CeMOAaNbcUTq4C7aXwpCeBm_n4Dtah6YrX55bUrs5pacMyP7Upt46HTC7y50TBr5JRZIuIAlfWsDThkjdzChWAbbxJ38WcYeZPCEmOSUq3mdqYngWM98_4nh5xUQ)

[13] [PMQ] (https://www.sciencedirect.com/science/article/abs/pii/S0097849318301390)

[14] [QDS] (https://www.cin.ufpe.br/~nivan/pdfs/qds.pdf)

[15] [KL vs KS] (https://stats.stackexchange.com/questions/9311/kullback-leibler-vs-kolmogorov-smirnov-distance)