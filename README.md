# Mineração de Padrões em Licitações Públicas

Análise de dados de licitações da UFTM (setembro/2024 – março/2025) com técnicas de mineração de dados: agrupamento K-Means e regras de associação com algoritmo Apriori.

Trabalho de Conclusão de Curso — Ciência de Dados · UEPB · 2025

---

## Sobre o projeto

Este projeto investiga padrões nos processos licitatórios da Universidade Federal do Triângulo Mineiro (UFTM) a partir de dados públicos do Portal da Transparência.
A análise cobre desde a limpeza e exploração dos dados até a aplicação de algoritmos não supervisionados para identificar perfis de licitações e padrões de associação entre modalidade, categoria de valor e economia obtida.

---

## Etapas do projeto

**1. Coleta e limpeza de dados**
- Leitura de CSV com dados de licitações (set/2024 – mar/2025)
- Padronização de colunas, remoção de duplicatas
- Conversão de valores monetários (R$) para formato numérico

**2. Análise exploratória (EDA)**
- Total estimado vs. total homologado
- Percentual de economia por licitação
- Distribuição por modalidade (Pregão, Dispensa, outros)
- Visualizações: gráficos de barra, pizza, heatmap de correlação

**3. Engenharia de features**
- Criação das colunas `economia`, `percentual_economia`
- Categorização por faixa de valor: Pequena / Média / Grande / Muito Grande

**4. Clustering com K-Means**
- Padronização com `StandardScaler`
- Agrupamento em 3 clusters por perfil financeiro
- Visualização dos centroides e dispersão dos grupos

**5. Regras de associação com Apriori**
- Transformação em matriz binária (`get_dummies`)
- Geração de itemsets frequentes (`min_support=0.1`)
- Extração de regras por confiança (`min_threshold=0.6`) e lift

---

## Tecnologias utilizadas

- Python 3
- Pandas · NumPy
- Scikit-learn (KMeans, StandardScaler)
- mlxtend (apriori, association_rules)
- Matplotlib · Seaborn

---

## Como executar

```bash
# Clone o repositório
git clone https://github.com/emillyhino/data-mining-licitacoes-publicas.git

# Instale as dependências
pip install -r requirements.txt

# Abra o notebook
jupyter notebook tcc.ipynb
```

---

## Resultados principais

- **19 licitações analisadas** (set/2024 – mar/2025), todas na modalidade Pregão e com status Homologado
- **Valor total estimado:** R$ 7.123.811,39
- **Valor total homologado:** R$ 4.459.092,57
- **Economia total obtida:** R$ 2.664.718,82 (**37,4%** do valor estimado); economia média por licitação de **34,2%**
- **Distribuição por faixa de valor:** Pequena 42,1% · Grande 26,3% · Média 21,1% · Muito Grande 10,5%
- **K-Means identificou 3 perfis de licitação:**
  - *Pequenas com alta economia:* valor estimado médio de R$ 130,5 mil e economia média de 51,1%
  - *Grandes com economia relevante:* valor estimado médio de R$ 1,54 milhão e economia média de 40,2%
  - *Baixa economia:* valor estimado médio de R$ 199,5 mil e economia média de apenas 2,9%
- **Limitação:** como todas as licitações do período são Pregão, as regras de associação (Apriori) não revelaram padrões discriminantes entre modalidade e faixa de valor (lift = 1). Ampliar a base para outras modalidades é o próximo passo natural.

---

## Autora

**Emilly Noriko Hino**
Tecnóloga em Ciência de Dados — Universidade Estadual da Paraíba (UEPB)
[LinkedIn](https://www.linkedin.com/in/emillynoriko) · emillynorikohino@gmail.com
