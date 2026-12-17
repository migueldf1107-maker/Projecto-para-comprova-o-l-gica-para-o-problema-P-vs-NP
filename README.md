# Olheiro + Redutor — Otimizador para o Problema do Caixeiro-Viajante (TSP)

> **Status:** protótipo experimental em evolução — V3.0  
> **Idioma:** português  
> **Objetivo:** estudar uma estratégia cooperativa para encontrar ciclos de baixo custo em grafos ponderados.

## 1. Visão geral

O **Olheiro + Redutor** é um projeto experimental de otimização para o **Problema do Caixeiro-Viajante (TSP)** (*Traveling Salesperson Problem*). Dado um grafo ponderado, o objetivo é construir um ciclo que visite cada vértice uma única vez e retorne ao vértice de origem, minimizando o custo total das arestas utilizadas.

A proposta central é dividir a tomada de decisão entre dois componentes cooperativos:

- **Olheiro:** observa a estrutura do grafo e procura identificar escolhas que possam tornar a construção inviável.
- **Redutor:** compara as opções disponíveis e prioriza caminhos com potencial de produzir uma rota de menor custo, preservando alternativas para as próximas etapas.

O projeto evoluiu de uma construção predominantemente gulosa, na V2.0, para uma estratégia híbrida com retrocesso limitado, na V3.0.

## 2. Problema que o projeto procura resolver

Em um TSP sobre grafo ponderado, uma solução válida precisa:

1. começar em um vértice de origem;
2. visitar todos os vértices exatamente uma vez;
3. utilizar somente arestas existentes no grafo;
4. fechar o percurso retornando à origem.

O desafio não é apenas escolher a aresta mais barata em cada passo. Uma escolha localmente barata pode retirar opções necessárias mais adiante, criar um bloqueio ou impedir o fechamento do ciclo. O projeto procura equilibrar custo imediato, continuidade e viabilidade estrutural.

## 3. Ideia e responsabilidades dos dois agentes

### 3.1 Olheiro

O Olheiro atua como avaliador estrutural. Entre os sinais considerados no protótipo estão:

- conectividade entre partes ainda relevantes do grafo;
- grau residual dos vértices, isto é, quantas conexões úteis ainda permanecem disponíveis;
- risco de deixar um vértice sem opções suficientes;
- risco de bloquear uma das frentes de construção;
- possibilidade de completar e fechar o ciclo.

O Olheiro não escolhe simplesmente a aresta de menor peso. Sua função é ajudar a evitar decisões que comprometam a viabilidade da rota.

### 3.2 Redutor

O Redutor avalia e ordena as opções de continuação. A ideia é considerar mais do que o peso imediato da aresta:

- custo da conexão candidata;
- estimativa de custo para continuar;
- quantidade de alternativas futuras;
- grau residual e risco de consumir conexões importantes.

A intenção é reduzir o custo da rota sem sacrificar prematuramente a possibilidade de terminar o ciclo.

### 3.3 Cooperação

A arquitetura atual mantém somente **Olheiro e Redutor**. Os agentes anteriormente considerados com os nomes “Guloso” e “Explorador” foram retirados da arquitetura proposta. A ordenação de candidatos continua existindo como parte do trabalho do Redutor, mas não como um terceiro agente independente.

## 4. Construção em duas frentes

Uma das estratégias estudadas é construir o percurso a partir da origem em duas frentes. Cada frente cresce a partir de uma das pontas disponíveis. Ao final, as partes são combinadas, respeitando a ordem dos caminhos, e o ciclo é fechado na origem.

Essa abordagem procura ampliar as possibilidades de construção e evitar que toda a rota seja determinada por uma única sequência linear. A montagem final precisa inverter corretamente a segunda frente quando necessário, para que a ordem das arestas permaneça consistente.

## 5. Evolução das versões

### V1 — Formulação inicial

A primeira etapa foi a formulação da ideia de dois componentes trabalhando em conjunto: um responsável por observar a estrutura e outro por reduzir o custo das escolhas. A arquitetura e o problema foram definidos antes da implementação do mecanismo de recuperação.

### V2.0 — Olheiro + Redutor com múltiplas tentativas

A V2.0 consolidou uma primeira implementação executável. Seus elementos incluem:

- geração e representação de grafos ponderados;
- construção de rotas usando duas frentes;
- avaliação estrutural pelo Olheiro;
- pontuação e ordenação de candidatos pelo Redutor;
- múltiplas tentativas com condições iniciais diferentes e variação na pontuação;
- melhoria local por **2-opt**, aceitando somente mudanças que utilizem arestas existentes e reduzam o custo;
- comparação com busca exata por força bruta em instâncias pequenas.

**Limitação identificada na V2.0:** durante uma construção individual, o algoritmo era predominantemente guloso. As novas tentativas permitiam explorar condições iniciais diferentes, mas isso não equivalia a desfazer uma decisão recente e experimentar explicitamente a próxima alternativa daquela decisão.

### V3.0 — Sistema híbrido com retrocesso

A V3.0 foi planejada para lidar com bloqueios de construção por meio de uma recuperação limitada. O comportamento definido é:

1. o Olheiro detecta que a construção ficou bloqueada ou que uma escolha deixou de ser viável;
2. o algoritmo retorna a uma decisão recente;
3. o Redutor tenta a próxima alternativa ainda não utilizada naquela decisão;
4. o processo pode realizar no máximo **5 retrocessos por tentativa**;
5. quando a tentativa não consegue continuar dentro desse limite, ela é encerrada e outra tentativa começa com uma condição inicial diferente;
6. o histórico de falhas é preservado entre reinícios, para permitir análise posterior.

**Importante:** o limite é de cinco retrocessos em cada tentativa, e não cinco tentativas totais.

O protótipo V3.0 implementa snapshots do estado da construção, histórico de decisões, lista ordenada de alternativas e contador de retrocessos. A recuperação restaura um estado anterior e tenta uma alternativa ainda não testada. A V3.0 também coleta métricas e diagnósticos para analisar onde as tentativas falham.

## 6. Diagnósticos e métricas

O projeto considera importante registrar não apenas o custo final, mas também o comportamento do algoritmo durante a construção.

### Métricas por execução

- quantidade de vértices;
- validade da rota encontrada;
- custo total da rota;
- tempo de execução;
- número de retrocessos;
- número de reinícios;
- quantidade de candidatos avaliados.

### Métricas agregadas

- custo médio das rotas;
- tempo médio por grafo;
- taxa de sucesso (execuções que produziram uma rota válida);
- comparação de custo e tempo entre versões;
- *gap* em relação ao ótimo, somente quando o ótimo for conhecido por um método exato ou por uma referência confiável.

### Categorias de diagnóstico propostas

| Código | Situação observada |
|---|---|
| F01 | Isolamento ou falta de conexões úteis |
| F02 | Bloqueio de uma das frentes de construção |
| F03 | Impossibilidade de fechar o ciclo com as opções restantes |
| F04 | Escolha que conduz a um custo elevado |
| F05 | Perda de alternativas futuras |
| F06 | Limite de tentativas ou de retrocessos atingido |
| F07 | Tempo limite de execução atingido |

Essas categorias são rótulos de diagnóstico do projeto. Uma ocorrência de bloqueio durante uma heurística não prova, por si só, que o grafo não possui ciclo Hamiltoniano. O relatório deve distinguir uma falha da estratégia de uma impossibilidade matemática demonstrada.

## 7. Experimentos e resultados registrados

Os resultados abaixo pertencem a experimentos de escopos diferentes. Eles não devem ser combinados como se fossem uma única campanha de testes.

### 7.1 Experimento histórico da V2.0 — grafos pequenos

Foi registrado anteriormente um benchmark com a seguinte configuração:

| Parâmetro | Configuração registrada |
|---|---:|
| Grafos | 200 |
| Vértices por grafo | 8 |
| Densidade | 0,7 |
| Pesos das arestas | 10 a 50 |
| Seeds | 0 a 199 |
| Tentativas por grafo | 40 |
| Verificação de ótimo | Força bruta |

**Resultados históricos reportados:** 200/200 rotas válidas (100%) e 198/200 soluções ótimas (99%). O *gap* médio foi reportado como 0,01% após arredondamento.

Esses números são resultados históricos registrados no desenvolvimento. Não foram reexecutados de forma independente durante a preparação deste documento. O valor de *gap* deve ser interpretado com cautela, especialmente por ter sido apresentado arredondado.

### 7.2 Experimento histórico da V2.0 — grafos de 50 vértices

Também foi registrado um experimento separado com:

| Parâmetro | Configuração registrada |
|---|---:|
| Grafos | 20 |
| Vértices por grafo | 50 |
| Densidade adicional | 0,30 |
| Pesos das arestas | 10 a 50 |
| Seeds | 0 a 19 |
| Tentativas por grafo | 40 |
| Origem | Vértice 1 |

**Resultados reportados no registro anterior:** 20 rotas válidas (100%), custo médio 798,7, menor custo 729, maior custo 873, tempo médio de 1,65 s e tempo total aproximado de 32,98 s.

A força bruta não foi utilizada para determinar o ótimo nessas instâncias de 50 vértices. Portanto, esse experimento não demonstra otimalidade nem permite calcular um *gap* confiável. Os valores ainda precisam ser reproduzidos em uma execução documentada e controlada.

### 7.3 Teste piloto comparativo — V2.0 × V3.0

Foi executado um teste piloto comparando as versões nos mesmos cinco grafos, com as mesmas seeds e 12 tentativas por grafo.

| Parâmetro | Configuração |
|---|---:|
| Grafos | 5 |
| Vértices por grafo | 50 |
| Seeds | 0 a 4 |
| Tentativas por grafo | 12 |
| Densidade | 0,30 |
| Pesos | 10 a 50 |

**Resultados medidos no teste piloto:**

| Métrica | V2.0 | V3.0 |
|---|---:|---:|
| Grafos com rota válida | 5/5 (100%) | 5/5 (100%) |
| Custo médio | 802,6 | 794,6 |
| Tempo médio por grafo | 0,378 s | 0,477 s |

Na amostra, o custo médio da V3.0 foi aproximadamente **1,0% menor** que o da V2.0. O tempo médio foi aproximadamente **26,2% maior**. A execução da V3.0 registrou **185 retrocessos** e **26 reinícios automáticos** no total.

Uma verificação adicional do limite de recuperação confirmou que o máximo observado foi de cinco retrocessos por tentativa e que não houve violações do limite. Nessa verificação, a V3.0 também encontrou rota nos cinco grafos.

**Interpretação:** o resultado é promissor como teste de funcionamento do mecanismo de retrocesso, mas a amostra de cinco grafos é pequena. A diferença de custo não demonstra superioridade geral, significância estatística ou otimalidade. O aumento de tempo sugere que o mecanismo de recuperação acrescenta custo computacional e precisa ser otimizado.

### 7.4 Testes ampliados ainda pendentes

Foi planejada uma próxima campanha para avaliar a estabilidade em amostras maiores:

- 50 grafos de 50 vértices;
- depois, 20 grafos de 100 vértices;
- comparação entre V2.0 e V3.0 nas mesmas instâncias e seeds;
- registro de custo, tempo, taxa de sucesso, retrocessos e reinícios.

Esses testes ampliados **ainda não foram concluídos**. Não há resultados a reportar para essa campanha.

## 8. Estrutura de arquivos do protótipo

Os arquivos produzidos durante os testes desta etapa foram:

```text
olheiro-redutor/
├── README.md
├── olheiro_redutor_v3.py
├── olheiro_redutor_otimizador_v2.py
├── resultados_v3.csv
└── diagnosticos_v3.json
```

- `olheiro_redutor_v3.py`: protótipo da V3.0 com retrocesso limitado e coleta de métricas.
- `olheiro_redutor_otimizador_v2.py`: implementação-base V2.0 utilizada como dependência/comparação.
- `resultados_v3.csv`: resultados tabulares do teste piloto comparativo.
- `diagnosticos_v3.json`: registros estruturados de diagnóstico da execução.

Os arquivos de código V2.0 e V3.0 precisam permanecer no mesmo diretório para que o import da dependência V2 utilizado pela V3.0 funcione, conforme a organização atual do protótipo.

> Antes de publicar, confira se esses quatro arquivos estão realmente incluídos no repositório e se os resultados CSV/JSON correspondem à versão final do código. Este README documenta os resultados reportados durante o desenvolvimento; ele não substitui a reprodução independente dos experimentos.

## 9. Limitações conhecidas

1. **Amostras pequenas:** o teste comparativo V3.0 × V2.0 utilizou apenas cinco grafos.
2. **Sem ótimo conhecido em instâncias grandes:** não há prova de otimalidade para os resultados de 50 vértices.
3. **Custo computacional:** o retrocesso e as avaliações estruturais aumentaram o tempo no teste piloto.
4. **Protótipo em revisão:** a implementação de snapshots e a lógica de recuperação precisam de testes adicionais, revisão de casos extremos e validação independente.
5. **Diagnóstico não é prova:** um bloqueio da heurística não significa necessariamente que não existe solução para o grafo.
6. **Reprodutibilidade:** é necessário registrar versão do código, ambiente, parâmetros, seeds e comando de execução em cada campanha.

## 10. Próximos passos

1. Revisar e testar casos extremos do mecanismo de retrocesso, especialmente restauração de estado, alternância entre frentes e fechamento do ciclo.
2. Executar a campanha ampliada de 50 grafos com 50 vértices.
3. Executar a campanha de 20 grafos com 100 vértices, caso o tempo de execução permita.
4. Otimizar as avaliações repetidas de conectividade, grau residual e custo de rota.
5. Adicionar testes automatizados para validade do ciclo, ausência de vértices repetidos, uso exclusivo de arestas existentes e retorno à origem.
6. Comparar versões usando exatamente os mesmos grafos e seeds.
7. Incluir algoritmos de referência e calcular o *gap* somente em instâncias nas quais o ótimo seja conhecido.
8. Documentar o ambiente, instruções de instalação e comandos de execução após estabilizar a interface dos scripts.
9. Iniciar uma trilha teórica separada: estudar P, NP, reduções polinomiais e NP-completude; formalizar as propriedades do Olheiro + Redutor; registrar conjecturas e tentar refutá-las com contraexemplos antes de propor demonstrações.

## 11. Princípios para avaliação científica

Para evitar conclusões exageradas, os experimentos devem:

- diferenciar resultados medidos de estimativas e resultados históricos;
- informar quantidade de grafos, número de vértices, densidade, faixa de pesos, seeds e número de tentativas;
- comparar as versões nos mesmos grafos;
- relatar tanto qualidade da rota quanto tempo de execução;
- não chamar uma solução de ótima sem comparação exata ou prova;
- disponibilizar código, parâmetros e dados de saída sempre que possível.

O objetivo atual é avaliar se o sistema cooperativo consegue produzir rotas válidas e de baixo custo com desempenho prático. Ainda não há evidência suficiente para afirmar que o método supera heurísticas estabelecidas ou resolve o TSP de forma ótima em grafos grandes.

## 12. Objetivo teórico de longo prazo: investigar P versus NP

Além do desenvolvimento prático do otimizador, o autor tem um objetivo teórico de longo prazo: **estudar se é possível construir uma demonstração matemática rigorosa relacionada ao problema P versus NP**, usando lógica, propriedades de grafos e o TSP como campo de investigação.

Esse objetivo é uma direção de pesquisa, não uma afirmação de que o projeto já resolveu — ou está perto de resolver — o problema. A formulação correta é **P versus NP** (e não apenas “N versus NP”). O problema pergunta, em termos simplificados, se todo problema cuja solução pode ser verificada em tempo polinomial também pode ser resolvido em tempo polinomial. A questão continua em aberto; a [página oficial do Clay Mathematics Institute](https://www.claymath.org/millennium/p-vs-np/) apresenta o problema e sua descrição formal.

### 12.1 Relação com o TSP

O TSP oferece uma conexão natural com essa investigação. É importante separar duas versões:

- **TSP de decisão:** dado um grafo ponderado e um limite de custo `B`, perguntar se existe um ciclo que visita cada vértice uma única vez, retorna à origem e tem custo total menor ou igual a `B`. A versão geral de decisão do TSP é NP-completa.
- **TSP de otimização:** encontrar um ciclo válido de custo mínimo. Essa versão é NP-difícil.

Uma rota proposta pode ser verificada em tempo polinomial: basta conferir as arestas, a visita única a cada vértice, o fechamento do ciclo e o custo total. Isso mostra por que o TSP se encaixa na discussão sobre problemas cujas respostas podem ser verificadas eficientemente. A descrição oficial de Stephen Cook explica as classes P e NP e a relação entre problemas NP-completos e a pergunta P versus NP: [documento oficial](https://www.claymath.org/wp-content/uploads/2022/06/pvsnp.pdf).

### 12.2 Pergunta de pesquisa do projeto

A pergunta exploratória que orienta essa linha de trabalho é:

> **As propriedades estruturais investigadas pelo Olheiro e pelo Redutor podem ser formalizadas em argumentos matemáticos gerais que ajudem a compreender a complexidade do TSP e, eventualmente, contribuam para investigar P versus NP?**

Para transformar essa pergunta em pesquisa matemática, será necessário definir precisamente as propriedades usadas pelos agentes, formular lemas e teoremas, demonstrar cada afirmação para todas as instâncias abrangidas e verificar se as conclusões realmente implicam algo sobre a complexidade no pior caso — e não apenas sobre os grafos testados.

### 12.3 O que seria necessário para uma demonstração

Uma investigação séria deve distinguir pelo menos dois caminhos possíveis:

1. **Investigar P = NP:** seria necessário apresentar um algoritmo determinístico que resolvesse uma versão NP-completa, como o TSP de decisão, em tempo polinomial para todas as instâncias, e provar formalmente seu limite de tempo e sua correção.
2. **Investigar P ≠ NP:** seria necessário provar que nenhum algoritmo determinístico de tempo polinomial resolve todas as instâncias de um problema NP-completo, dentro de um modelo formal de computação. Testes experimentais, mesmo em grafos muito grandes, não são suficientes para estabelecer essa impossibilidade.

O resultado conhecido de teoria da complexidade é que, se um problema NP-completo estiver em P, então P = NP. Por isso, uma prova válida para o TSP de decisão teria consequências para toda a classe NP. Isso não significa, porém, que melhorar uma heurística ou resolver muitas instâncias seja equivalente a provar P = NP ou P ≠ NP.

### 12.4 Como o Olheiro + Redutor pode contribuir sem exagerar as conclusões

O protótipo pode servir como ambiente experimental para:

- identificar padrões de bloqueio, conectividade, graus residuais e preservação de alternativas;
- formular conjecturas sobre quais condições estruturais garantem ou impedem a existência de um ciclo Hamiltoniano;
- comparar conjecturas com grafos construídos para tentar refutá-las;
- separar propriedades que valem para uma família específica de grafos daquelas que poderiam valer para todos os grafos;
- estimar o custo computacional da implementação e analisar seu pior caso;
- converter observações em definições, lemas e provas verificáveis independentemente.

**Limite atual:** a V3.0 é uma heurística experimental para construir rotas. Seus resultados atuais não estabelecem um algoritmo polinomial para o TSP, não provam que ele encontra sempre a rota ótima e não fornecem uma demonstração de P = NP ou P ≠ NP. A pesquisa teórica permanece um objetivo em aberto do projeto.

## 13. Autoria e uso de inteligência artificial

A concepção do projeto, a ideia de separar a análise estrutural (Olheiro) da avaliação de alternativas (Redutor), a escolha da cooperação entre esses dois componentes e as decisões de evolução da arquitetura foram desenvolvidas pelo autor do projeto.

Ferramentas de inteligência artificial foram utilizadas como apoio para programação, organização do código, revisão conceitual, documentação e análise dos resultados. A participação da IA deve ser descrita como assistência, sem atribuir a ela a autoria das decisões e da concepção original do projeto.

O autor informou ter **14 anos** durante o desenvolvimento. Essa informação é opcional na apresentação pública do repositório e pode ser removida caso o autor prefira preservar sua privacidade.

## 14. Aviso de estado do projeto

Este repositório documenta uma pesquisa e um protótipo em desenvolvimento. Os números apresentados são limitados às configurações descritas. Não constituem garantia de desempenho em outros grafos nem prova de que o algoritmo encontra a solução ótima do TSP.

---

**Resumo:** o Olheiro + Redutor começou como uma proposta de dois agentes cooperativos, evoluiu para uma implementação V2.0 com múltiplas tentativas e melhoria 2-opt, e chegou à V3.0 com retrocesso limitado a cinco decisões por tentativa. O primeiro teste comparativo da V3.0 mostrou rotas válidas nos cinco grafos testados, uma pequena redução do custo médio e aumento do tempo de execução. Em paralelo, o autor pretende investigar, em uma linha teórica de longo prazo, se propriedades estruturais do projeto podem contribuir para o estudo de P versus NP. Essa intenção ainda não é uma prova nem uma solução do problema. Os próximos objetivos são ampliar os testes, revisar a implementação, melhorar sua eficiência e desenvolver a investigação matemática com definições e demonstrações formais.
