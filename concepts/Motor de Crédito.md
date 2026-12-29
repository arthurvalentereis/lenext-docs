---
title: Motor de Crédito
tags: [concept, credit]
last_reviewed: 2026-12-29
---

# Motor de Crédito

Microserviço [credit-engine](../services/credit-engine/Credit Engine.md) — hub de birôs e consultas.

## Capacidades

- Consultas PF/PJ multi-bureau
- Normalização JSON/XML
- Score, limite sugerido, indicadores de risco

## Processamento

- Síncrono via API
- Assíncrono via fila `credit-engine-worker`

## Resultado por métrica

O modal "Avaliação do motor de crédito" do [[LMS Web]] mostra uma etapa por métrica, na ordem da política, e o resultado final por último. A regra vale para PJ e PF.

A cor do pin segue a primeira condição atendida:

| Ordem | Condição | Pin |
|-------|----------|-----|
| 1 | Métrica não avaliada (sem dado ou submétrica não acionada) | Cinza |
| 2 | Faixa com ação **Recusar** / **Alerta** / **Aprovar automaticamente** | Vermelho / amarelo / verde |
| 3 | Sem ação: percentual da faixa até o mínimo da política | Vermelho |
| 4 | Sem ação: acima do mínimo e até o máximo | Amarelo |
| 5 | Sem ação: acima do máximo | Verde |

- Valor fora de todas as faixas soma 0 ponto: pin vermelho com o aviso "Fora das faixas".
- O percentual da faixa vem do resultado gravado: `finalResult ÷ peso × 100`.
- O resultado final usa a ação de maior prioridade (Recusar, Alerta, Aprovar). Sem ação, usa a pontuação contra o mínimo e o máximo (padrão 45 e 60).
- A etapa cuja ação definiu o resultado aparece como "Definiu o resultado".

### Limitações

- A API devolve a política atual, não a da época da análise. A ação e os pontos são os gravados; faixas, mínimo e máximo são os de hoje. Se a faixa não explicar mais os pontos, o modal avisa em vez de destacar uma faixa errada.
- Em política por média, a pontuação final é dividida pelo número de métricas. O mínimo e o máximo podem não estar na mesma escala do percentual da faixa.

## Relacionado

- [[Credit Analytics]]
- [[Análise de Crédito]]
