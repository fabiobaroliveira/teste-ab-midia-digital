# Teste A/B de mídia digital: o anúncio vende ou só aparece?

<img src="imagens/01_conversao_por_grupo.png" alt="Quem viu o anúncio comprou 43% mais" width="600">

## Resumo

O anúncio aumentou a conversão de **1,79% para 2,55%** (+0,77 ponto, IC 95% de 0,60 a 0,94). Das 14.423 compras do grupo que viu o anúncio, cerca de **4.343 (30%) foram causadas por ele**. As outras teriam acontecido de qualquer jeito. O ganho se concentra em quem viu entre 26 e 200 anúncios. Para 73% do público, que viu até 25, o efeito foi zero.

**Recomendação:** manter a campanha, medir o retorno pelas vendas incrementais (não pelo total) e testar uma nova distribuição de frequência.

## Contexto e motivação

Relatórios de mídia costumam creditar ao anúncio todas as vendas de quem o viu. Isso superestima o resultado, porque parte dessas pessoas compraria mesmo sem anúncio. A única forma de separar o efeito real é um experimento com grupo de controle. Este projeto responde à pergunta que um gestor de marketing faria antes de renovar a verba: **a campanha funcionou, e quanto das vendas veio de fato dela?**

## Dados

Base pública [Marketing A/B Testing](https://www.kaggle.com/datasets/faviovaz/marketing-ab-testing) (Kaggle), com 588.101 usuários:

| Coluna | Descrição |
|---|---|
| `test_group` | `ad` viu o anúncio da marca; `psa` (controle) viu um anúncio de utilidade pública no mesmo espaço |
| `converted` | se o usuário comprou |
| `total_ads` | quantos anúncios o usuário viu |
| `most_ads_day`, `most_ads_hour` | dia e hora em que mais viu anúncios |

A divisão é proposital: 96% no anúncio e 4% no controle. A base não tem receita nem custo de mídia.

## Método

1. **Qualidade da base:** sem nulos e sem usuários repetidos.
2. **Teste de SRM (Sample Ratio Mismatch):** conferir se a divisão dos grupos é confiável antes de ler o resultado.
   - Contra a proporção de 96/4: passou (p = 0,9998). Como a base não informa o plano, essa proporção foi inferida dos próprios dados.
   - Por dia e por hora: a fatia do controle varia de 3,5% (sábado) a 4,7% (quinta), p < 0,001. Os grupos foram expostos em ritmos diferentes ao longo da semana.
3. **Diferença de conversão:** teste z de duas proporções e intervalo de confiança de 95%.
4. **Conferência por estrato:** a diferença recalculada dentro de cada dia da semana, para descontar o desequilíbrio do SRM.
5. **Impacto em vendas e receita**, com ticket médio suposto.
6. **Ganho por frequência de exposição** (`total_ads`).

## Resultados

| Métrica | Valor |
|---|---|
| Conversão do controle | 1,79% (420 de 23.524) |
| Conversão do anúncio | 2,55% (14.423 de 564.577) |
| Diferença | +0,77 p.p. (IC 95%: 0,60 a 0,94) |
| Aumento relativo | +43% |
| Teste z | z = 7,37, p < 0,000001 |
| Diferença ajustada por dia | +0,78 p.p. (IC 95%: 0,60 a 0,95) |
| Vendas causadas pelo anúncio | 4.343 (entre 3.360 e 5.326) |
| Fatia das compras causada pelo anúncio | 30% (entre 23% e 37%) |

- O ajuste por dia quase não muda o resultado (0,78 contra 0,77): o desequilíbrio encontrado no SRM não distorce a conclusão.
- O anúncio ganhou do controle nos 7 dias da semana.
- Com ticket médio suposto de R$ 200, as vendas incrementais somam cerca de R$ 869 mil, e a campanha se paga se custar até **R$ 1,54 por pessoa impactada**.
- O controle teve um custo: cerca de 181 vendas deixaram de acontecer. Foi o preço de saber que a campanha causou 4,3 mil vendas, e não 14 mil.

<img src="imagens/02_ganho_por_frequencia.png" alt="O ganho só aparece a partir de 26 anúncios por pessoa" width="600">

| Anúncios vistos | Usuários | Ganho do anúncio |
|---|---|---|
| 1 a 10 | 260.775 | −0,07 p.p. |
| 11 a 25 | 169.247 | +0,02 p.p. |
| 26 a 50 | 89.013 | +0,88 p.p. |
| 51 a 100 | 46.002 | +5,86 p.p. |
| 101 a 200 | 17.112 | +7,04 p.p. |
| Mais de 200 | 5.952 | +0,07 p.p. (inconclusivo, IC de −4,4 a +4,6) |

## Recomendação

1. **Manter a campanha.** O efeito é real e positivo em todos os recortes testados.
2. **Medir o retorno pelas vendas incrementais.** Usar cerca de 4,3 mil vendas no cálculo de ROI, e não as 14,4 mil do grupo. Comparar o custo real por pessoa impactada com o teto de R$ 1,54 (ajustar para a margem, e não o ticket, quando houver o dado).
3. **Revisar a distribuição de frequência.** A maior parte do público viu poucos anúncios e não respondeu. Próximo passo: um novo teste A/B sorteando a frequência (por exemplo, limite de 20 contra limite de 80 anúncios por pessoa) para provar se mais exposição causa mais venda.
4. **Não extrapolar para uma verba maior.** O ganho de 0,77 ponto vale para o nível de exposição do teste. Mais verba significa mais frequência ou públicos menos interessados, com retorno provavelmente menor (saturação).
5. **Conferir a entrega da mídia por dia e hora.** O SRM mostrou que controle e anúncio foram entregues em ritmos diferentes ao longo da semana. Em testes futuros, vale garantir a mesma entrega nos dois grupos.

## Limitações

- A divisão planejada (96/4) foi inferida dos dados, porque a base não a documenta.
- Receita calculada com ticket médio suposto (R$ 200) e sobre o ticket, não sobre a margem. Não há custo de mídia, então o ROI não foi calculado, só o custo máximo para empatar.
- A análise por frequência é correlacional: ninguém sorteou quantos anúncios cada pessoa veria, e quem navega mais tende a comprar mais.
- `most_ads_day` e `most_ads_hour` registram comportamento posterior ao sorteio, por isso o desequilíbrio por dia foi tratado como aviso e conferido por estrato, e não como defeito do sorteio.

## Como reproduzir

1. Baixe o `marketing_AB.csv` no link do Kaggle acima e coloque em `dados/`.
2. Instale as dependências: `pip install -r requirements.txt`
3. Rode `notebooks/01_teste_ab.ipynb` do início ao fim.

## Estrutura

```
ab_test_midia/
├── dados/               base do Kaggle (fora do repositório)
├── notebooks/           01_teste_ab.ipynb
├── imagens/             gráficos do README
├── README.md
└── requirements.txt
```

**Ferramentas:** Python, pandas, NumPy, SciPy, Matplotlib, Jupyter.
