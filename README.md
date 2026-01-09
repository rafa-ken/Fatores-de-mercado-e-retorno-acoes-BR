# Fatores de mercado e retorno — ações BR

## Objetivo
Testar se fatores simples (momentum, volatilidade, liquidez) têm poder preditivo sobre retorno diário das principais ações brasileiras e construir uma estratégia cross-sectional long top 20% equal-weighted.

## Dados
- Preços e volumes: Yahoo Finance (`yfinance`) — tickers: PETR4.SA, VALE3.SA, ITUB4.SA, BBDC4.SA, WEGE3.SA, ABEV3.SA, B3SA3.SA, LREN3.SA, MGLU3.SA, GGBR4.SA
- Benchmark: IBOV (`^BVSP`)
- Período: 2018-01-01 → 2026-01-09

## Metodologia
1. Construção de features por ativo (momentum 5/21/63, vol_21, sma_cross, rsi_14, volume z-score).
2. Target: retorno log diário no **próximo dia** (next day).
3. Estratégia cross-sectional: para cada dia, treinar modelo com histórico até o dia anterior, prever next-day returns para todos os ativos, rankear e montar portfólio long top 20% (equal weight).
4. Modelo: Ridge (baseline linear regularizado). Avaliação: cumulative returns, Sharpe ratio (simplificado), directional accuracy.

## Entregáveis
- Notebook com EDA, features e código cross-sectional
- Gráficos: heatmap de correlações e performance cumulativa da estratégia vs IBOV
- README com limitações e próximos passos

## Limitações
- Não considera custos de transação, slippage, ou restrições operacionais.
- Possível survivorship bias se tickers fixos forem usados sem ajustar mudanças no universo.
- Modelo simples — objetivo é prova de conceito (research), não produção.

## Cloncusão
Neste projeto, foi implementado um pipeline quantitativo completo para o mercado acionário brasileiro, utilizando fatores técnicos e uma estratégia cross-sectional em regime walk-forward. Os resultados mostraram que, no horizonte diário e para o conjunto de ativos analisado, a estratégia não apresentou evidência de edge consistente, com desempenho inferior ao benchmark em alguns períodos.

Esse resultado reforça a dificuldade de prever retornos de curto prazo e destaca a importância de testes rigorosos e avaliação crítica de hipóteses em pesquisa quantitativa. O projeto cumpre seu objetivo como prova de conceito e fornece uma base sólida para extensões futuras, como a ampliação do universo de ativos, o uso de horizontes de previsão mais longos e a inclusão de ajustes operacionais.