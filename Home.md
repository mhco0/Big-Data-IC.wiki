# Diário de Pesquisa 

## 20-08-2020 Reunião (NF, MO, PF)
- Apresentação de NF sobre mergeable data sketches para estatísticas de ordem.
- Discussão sobre objetivos do projeto.

### To do
- MO: Leitura de [1].
- Criar repositório GitHub.
- Marcar próxima reunião para 1ª. semana de Setembro.

## 03-09-2020 Reunião (NF, MO, PF)
- Apresentação do algoritmo de Morris. 
- Analise do algoritmo citado acima, sua corretude e complexidade.

### To do
- NF: Compartilhar as notas do Jelani Nelson
- PF: Compartilhar as notas de aula.
- MO: Revisar as notas e compreender as contas principais.
- MO: Implementações simples para testar o algoritmo principal e seus variantes.
- MO: Leitura de [2] e [3].

## 10-09-2020 Reunião (NF, MO, PF)
- Revisão do algoritmo de Morris. 
- Revisão das leituras passadas da semana.

### To do
- NF: Compartilhar as notas para a próxima semana.
- MO: Ler e compreender as notas [4] e [5].
- MO: Mostrar uma implementação de Morris sem o delta fixo.

## 21-09-2020 Reunião (NF, MO, PF)
- Revisão do que foi visto em [4] e [5], a ideia geral do algoritmo de FM.

### To do
- MO: Implementação simples do algoritmo visto em [4] e [5] (se possível até o dia 24-09-2020).
- NF: Revisão dos cálculos do algoritmo de FM em [4] e a razão do termo '1/2' na aproximação.

## 01-10-2020 Reunião (NF, MO, PF)
- Prova das equações de aula do professor Jelani Nelson.
- Estudo da ideia geral da constante usada no algoritmo de FM não idealizado e refinado.
- Liberação do arquivo [6] para o estudo de funções k-wise independentes. 

### To do
- MO: Continuar implementação do algoritmo visto em [4] e [5].

## 08-10-2020 Reunião (NF, MO, PF)
- Apresentação da implementação do algoritmo de FM feito por MO.
- Visualização das novas notas do Jelani Nelson ([7]).
- Revisão dos cálculos do algoritmo.

### To do
- MO: Ler as notas em [7] e corrigir alguns erros de implementação.

## 15-10-2020 Reunião (NF, MO, PF)
- Apresentação do modelo de Linear Sketch
- Apresentação e uso do modelo de Linear Sketch para o algoritmo do Tug-of-War Sketch.

### To do
- MO: Leitura do capítulo 7 e tópico 6.1 das notas de aula de Dartmouth [5].

## 22-10-2020 Reunião (NF, MO, PF)
- Prova dos cálculos apresentados no algoritmo da aula passada e uma revisão na logica do mesmo.

### To do
- MO: Fazer uma implementação do algoritmo mostrado nas notas de aula e revisar o que foi mostrado.

## 29-10-2020 Reunião (NF, MO, PF)
- Apresentação do código feito por MO para os algoritmos do Tug-Of-War [Plus/Plus Plus].

### To do
- MO: Leitura e implementação do algoritmo da seção 4.1 de [8].

## 05-11-2020 Reunião (NF, MO, PF)
- Discussão do algoritmo do Q-Digest e apresentação da implementação feita por MO.

### To do
- MO: Adicionar o uso do buffer para os casos específicos do algoritmo e a leitura da seção 4.2 de [8].

## 12-11-2020 Reunião (NF, MO, PF)
- MO: Apresentação da implementação do algoritmo Q-Digest.
- PF: Apresentação do algoritmo GK da seção 4.2 de [8].

### To do 
- MO,PF,NF : Revisão do algoritmo GK da seção 4.2 de [8] e verificar os conceitos abordados. 

## 19-11-2020 Reunião (NF, MO, PF)
- Discussão do algoritmo GK, e revisão dos conceitos matemáticos abordados.
- Parte dos conceitos da aula de [8] não aparentavam estar sendo atendidos, então foi necessário fazer uma nova pesquisa sobre o algoritmo.

### To do
- MO,PF,NF : Reler novas notas sobre GK e procurar a o paper do algoritmo original.

### 4-12-2020 Reunião (MO, PF)
- Apresentação do código feito por MO sobre o algoritmo GK.

### To do
- MO,PF,NF : Leitura do algoritmo KLL apresentado em [8].
- MO : Busca e leitura sobre unidades de teste em c++.

### 10-12-2020 Reunião (NF, MO, PF)
- Apresentação e provas matemáticas do algoritmo KLL.

### To do
- MO : Implementação do algoritmo KLL.

## 17-12-2020 Reunião (NF, MO, PF)
- Apresentação da implementação do algoritmo do KLL e organização dos testes.

### To do
- MO : Leitura do algoritmo do DCS e organização melhor da estrutura do projeto.

## 7-01-2021 Reunião (NF, MO)
- Apresentação e provas matemáticas do algoritmo DCS.

### To do 
- MO : Implementação do DCS e do Count Sketch, que é usado pelo DCS, e testes sobre ambos os algoritmos.

## 14-01-2021 Reunião (NF, MO, PF)
- MO : Apresentação da implementação do DCS e discussão sobre os testes feitos por MO.

### To do
- MO : Melhoria dos testes, buscar ter melhores dúvidas sobre os problemas e saber o que se perguntar eficientemente de uma algoritmo e realizar os gráficos propostos, além de mudar a entrada com diferentes distribuições. 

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