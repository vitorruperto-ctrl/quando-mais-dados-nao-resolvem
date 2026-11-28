# P1 | Quando mais dados não resolvem

**Vitor Ruperto · Pesquisa independente**  
Economia Comportamental Operante · Simulação de Monte Carlo · Desenho amostral

Uma empresa pode ter centenas de registros de venda e ainda assim ter pouca informação para estimar como a demanda responde ao preço. A P1 investiga **quanto dado é necessário e como ele precisa estar distribuído** para estimar parâmetros de três modelos usados no estudo do comportamento do consumidor.

> **Resultado em destaque:** na simulação exploratória da curva de Hursh, 20 observações com uma faixa de preços mais ampla recuperaram os dois parâmetros em **90,9%** das repetições. Com 80 observações e faixa mais estreita, foram **72,3%**.

## Resultados em 30 segundos

| Modelo | O que a P1 encontrou | O que eu verificaria na coleta |
| --- | --- | --- |
| **Igualação** | Com 16 participantes e contraste de reforço de 2:1, passar de 90 para 105 oportunidades por pessoa elevou a recuperação conjunta das médias populacionais de **89,4% para 91,6%**. | Se foram registradas as alternativas disponíveis em cada oportunidade de escolha. O histórico de compras sozinho não descreve o que estava disponível. |
| **Demanda de Hursh** | Com as mesmas 20 observações em quatro níveis de preço, a recuperação conjunta foi de **81,5%** na faixa de 5:1 e **90,9%** na de 8:1. | Se os preços cobrem trechos da curva que ajudam a distinguir seu nível inicial da velocidade de queda. |
| **Multinível** | Com os mesmos 20 grupos × 10 medidas, reduzir de 95% para 5% a parcela de variação do log-preço dentro dos grupos elevou o erro do coeficiente intragrupo de **0,079 para 0,344** (RMSE). | Se há variação de preço dentro de cada grupo. Diferenças de preço entre grupos não substituem essa informação. |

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

Antes de pedir mais dados, eu verificaria **qual parâmetro a decisão exige** e **qual variação permite estimá-lo**. Na Igualação, importa observar escolhas e contrastes de reforço; em Hursh, onde os preços caem na curva; no multinível, se a variação está dentro ou entre os grupos. Assim, a pergunta muda de “quantas linhas temos?” para “quais observações trazem informação nova para essa decisão?”.

## Referências

- [Hursh & Silberberg (2008), *Economic demand and essential value*](https://doi.org/10.1037/0033-295X.115.1.186).
- [Morris, White & Crowther (2019), *Using simulation studies to evaluate statistical methods*](https://doi.org/10.1002/sim.8086).

Esta vitrine apresenta resultados selecionados de uma pesquisa em preparação. Não inclui código, bases de dados, manuscrito ou pacote de reprodução.
