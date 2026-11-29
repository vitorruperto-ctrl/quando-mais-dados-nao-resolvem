**Português (Brasil)** · [English](README.en.md)

# Quando mais dados não resolvem

*Em busca do menor desenho amostral funcional para três modelos de comportamento do consumidor.*

**Vitor Ruperto · Pesquisa independente · P1**  
Economia Comportamental Operante · Simulação de Monte Carlo · Desenho amostral

Uma empresa pode ter centenas de registros de venda e ainda assim ter pouca informação para estimar como a demanda responde ao preço. A P1 investiga **quanto dado é necessário e como ele precisa estar distribuído** para estimar parâmetros de três modelos usados no estudo do comportamento do consumidor.

> **Resultado em destaque:** na simulação exploratória da curva de Hursh, 20 observações com uma faixa de preços mais ampla recuperaram os dois parâmetros em **90,9%** das repetições. Com 80 observações e faixa mais estreita, foram **72,3%**.

## Resultados em 30 segundos

| Modelo | O que a P1 encontrou | Como testei |
| --- | --- | --- |
| **Igualação** | Com 16 participantes e contraste de reforço de 2:1, passar de 90 para 105 oportunidades por pessoa elevou a recuperação conjunta das médias populacionais de **89,4% para 91,6%**. | Mantive fixos o número de participantes e o contraste de reforço e variei as oportunidades de escolha por pessoa. |
| **Demanda de Hursh** | Com as mesmas 20 observações em quatro níveis de preço, a recuperação conjunta foi de **81,5%** na faixa de 5:1 e **90,9%** na de 8:1. | Mantive o tamanho da amostra e o número de níveis fixos para isolar o efeito da amplitude de preços na recuperação dos parâmetros. |
| **Multinível** | Com os mesmos 20 grupos × 10 medidas, reduzir de 95% para 5% a parcela de variação do log-preço dentro dos grupos elevou o erro do coeficiente intragrupo de **0,079 para 0,344** (RMSE). | Mantive o total de observações fixo e redistribuí a variação de preço entre os níveis intragrupo e entre grupos. |

**Como ler as razões da tabela.** Na Igualação, **2:1** significa que uma alternativa teve o dobro do reforço da outra. Pense, por exemplo, em 20 recompensas para uma opção e 10 para a outra. O modelo estima como as escolhas respondem a essa diferença; a razão não é uma contagem de escolhas. Em Hursh, **5:1** significa que o maior preço testado é cinco vezes o menor (por exemplo, R$ 50 e R$ 10); **8:1** significa oito vezes. Os valores em reais são só exemplos.

*Resultados de simulações nos cenários estudados. Os indicadores não são comparáveis entre modelos. Nenhum resultado estabelece um mínimo universal ou demonstra causalidade no varejo.*

## Por que o desenho importou em Hursh

Para separar a faixa de preços do número de linhas, comparei desenhos de **20 observações**, distribuídas igualmente em quatro níveis, mantendo o centro geométrico da faixa e a escala de ruído.

| Maior preço ÷ menor preço | Recuperação conjunta de Q₀ e α |
| --- | ---: |
| 5:1 | 81,5% |
| 8:1 | 90,9% |
| 12:1 | 96,2% |

Cada linha resume 1.200 repetições. Uma repetição contou como sucesso quando **ambos** os parâmetros ficaram entre o valor verdadeiro dividido por 1,20 e o valor verdadeiro multiplicado por 1,20. Q₀ é o nível previsto de demanda a custo zero; α governa a queda da demanda com o preço. Essas faixas são contrastes sintéticos, não recomendações de preço.

## Como avaliei os modelos

- **Defini o que precisava recuperar.** Na Igualação, o alvo eram as médias populacionais de sensibilidade ao reforço e de viés de escolha, não os parâmetros de cada indivíduo. No multinível, separei o coeficiente de preço dentro dos grupos do coeficiente entre grupos.
- **Usei uma referência conhecida.** Na simulação, os parâmetros verdadeiros são definidos na geração dos dados. Isso permite distinguir uma curva que ajusta os dados de estimativas que de fato recuperam os parâmetros.
- **Quantifiquei a incerteza.** No contraste entre 20 observações na faixa de 8:1 e 80 na faixa de 2:1, a diferença foi de **18,58 pontos percentuais** na comparação pareada (IC Monte Carlo nominal de 95%: 15,73 a 21,44; sem ajuste por multiplicidade). Esse intervalo descreve a incerteza da comparação simulada, não a resposta ao preço de uma loja.
- **Separei reprodução de confirmação.** A reexecução histórica dos **32.400 ajustes** da grade principal de Hursh reproduziu os resumos numéricos. Reusar as mesmas sementes verifica o cálculo; o achado continua exploratório.

## Conclusão

A pergunta central da P1 foi: **qual é o menor desenho amostral funcional para cada modelo?** Por funcional, entendo um desenho que permite estimar os parâmetros de interesse com erro aceitável segundo o critério de cada análise. Os contrastes acima mostram por que essa busca considera tanto quantas observações fazer quanto como distribuí-las. Os resultados ajudam a delimitar essa busca nos cenários testados, sem estabelecer um mínimo universal.

A P1 mostrou como separar **volume de dados** de **informação útil para estimar cada parâmetro**. Ao comparar desenhos controlados, identifiquei três fontes distintas de informação: oportunidades de escolha na Igualação, amplitude de preços em Hursh e variação intragrupo no multinível. Essa distinção permite avaliar desenhos de coleta pelo que acrescentam à análise, mesmo quando têm o mesmo número de linhas.

## Referências selecionadas

### Economia Comportamental Operante

- [Foxall, G. R. (org., 2016). *The Routledge Companion to Consumer Behavior Analysis*. Routledge](https://www.routledge.com/The-Routledge-Companion-to-Consumer-Behavior-Analysis/Foxall/p/book/9780415729925). Cap. 6, Sigurdsson e Foxall, sobre Igualação do laboratório ao mercado; cap. 8, Oliveira-Castro e Foxall, sobre dimensões da elasticidade; cap. 9, Yan e Foxall, sobre valor essencial e o BPM; cap. 10, Rogers, Morgan e Foxall, como exemplo de análise hierárquica do consumo.

### Igualação

- [Baum (1974). *On two types of deviation from the matching law: Bias and undermatching*](https://pmc.ncbi.nlm.nih.gov/articles/PMC1333261/). Formulação generalizada que separa sensibilidade ao reforço e viés de escolha.
- [Schmitt (1974). *Effects of reinforcement rate and reinforcer magnitude on choice behavior of humans*](https://pmc.ncbi.nlm.nih.gov/articles/PMC1333213/) e [Rasmussen e Newland (2008). *Asymmetry of reinforcement and punishment in human choice*](https://pmc.ncbi.nlm.nih.gov/articles/PMC2251321/). Precedentes experimentais para contrastes entre alternativas, não para importar tamanhos amostrais ou parâmetros de varejo.

### Demanda de Hursh

- [Hursh e Silberberg (2008). *Economic demand and essential value*](https://doi.org/10.1037/0033-295X.115.1.186). Fonte da curva exponencial e da interpretação de Q₀ e α.
- [Yan, Foxall e Doyle (2012). *Patterns of Reinforcement and the Essential Value of Brands: II. Evaluation of a Model of Consumer Choice*](https://doi.org/10.1007/BF03395809). Aplicação às compras de marcas substituíveis, usada como referência de interpretação, sem transportar os coeficientes para a simulação.
- [Raue et al. (2009). *Structural and practical identifiability analysis of partially observed dynamical models by exploiting the profile likelihood*](https://doi.org/10.1093/bioinformatics/btp358). Referência metodológica para o diagnóstico de identificabilidade prática por perfis, não para definir o critério de recuperação de Hursh.

### Multinível e econometria de painéis

- [Maas e Hox (2005). *Sufficient sample sizes for multilevel modeling*](https://joophox.net/publist/methodology05.pdf). Precedente para cruzar número e tamanho dos grupos e avaliar efeitos fixos e componentes de variância separadamente.
- [Oliveira-Castro, Foxall e Schrezenmaier (2006). *Consumer brand choice: Individual and group analyses of demand elasticity*](https://doi.org/10.1901/jeab.2006.51-04). Referência empírica, no consumo, para distinguir níveis de análise da resposta ao preço.
- [Cameron, Gelbach e Miller (2008). *Bootstrap-based improvements for inference with clustered errors*](https://doi.org/10.1162/rest.90.3.414) e [Cameron e Miller (2015). *A practitioner's guide to cluster-robust inference*](https://facultysites.dss.ucdavis.edu/research/Cameron_Miller_JHR_2015_February.pdf). Contexto para inferência com dependência e poucos grupos. Não são a fonte do estimador multinível usado nem de um corte de tamanho amostral.

### Estatística de simulação

- [Morris, White e Crowther (2019). *Using simulation studies to evaluate statistical methods*](https://doi.org/10.1002/sim.8086). Planejamento e relato de simulações, separação de métricas como viés, erro e cobertura, e quantificação da incerteza Monte Carlo.
- [Kang, Schwartz e Verotta (2004). *A sample size computation method for non-linear mixed effects models with applications to pharmacokinetics models*](https://pubmed.ncbi.nlm.nih.gov/15287084/). Precedente de outro domínio para estudar onde medir, além de quantas medições obter. A P1 não importa seus cortes de potência ou desenhos.


Esta vitrine apresenta resultados selecionados de uma pesquisa em preparação. Não inclui código, bases de dados, manuscrito ou pacote de reprodução.
