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
pip install pandas numpy scikit-learn mlxtend matplotlib seaborn
# Abra o notebook
jupyter notebook tcc.ipynb
```
> O dataset utilizado é proveniente do Portal da Transparência (dados públicos).
---
## Resultados principais
- Identificação de 3 perfis distintos de licitações por volume financeiro
- Regras de associação com lift > 1 entre modalidade e categoria de valor
- Economia média obtida calculada em relação ao valor estimado
---
## Autora
**Emilly Hino**  
Tecnóloga em Ciência de Dados
[LinkedIn](https://linkedin.com/in/emillynoriko) · [GitHub](https://github.com/emillyhino)
