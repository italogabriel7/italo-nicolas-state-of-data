# State of Data Brazil 2024–2025 — O que mais influencia o salário em dados?

**Integrantes:** Ítalo Gabriel Oliveira Gomes · Nicolas Alexandrino  
**Disciplina:** Probabilidade e Estatística  

🔗 **Dashboard (Looker Studio):** 
 https://datastudio.google.com/reporting/92a89374-6bc5-4f42-946f-3cf88d6fd8fd

---

## Pergunta central

> **Quais fatores mais influenciam o salário de um profissional de dados no Brasil em 2024?**

## Resposta

A análise dos 4.863 respondentes com salário válido do State of Data Brazil 2024–2025 indica que a **senioridade é o fator de maior peso** sobre o salário: a mediana **quadruplica** de Júnior (R$ 3.500) para Sênior (R$ 14.000) — uma amplitude de 300% e correlação de Spearman de 0,734. Nenhum outro fator analisado produz variação tão grande. Em segundo plano aparecem fatores **estruturais**: região (Sudeste/Sul com mediana de R$ 10.000 vs Nordeste/Norte/Centro-Oeste com R$ 7.000, diferença de 43%) e setor de atuação (amplitude semelhante).

A diferença salarial por **gênero** mostra um padrão revelador ao ser controlada por senioridade: nos níveis **Júnior e Pleno o gap é de 0%** — homens e mulheres ganham a mesma mediana. Porém, no nível **Sênior o gap salta para 40%** (homens R$ 14.000 vs mulheres R$ 10.000). Isso indica que a desigualdade não está na entrada da carreira, mas se concentra nos cargos mais altos. A análise por **raça** segue padrão semelhante: a diferença entre profissionais brancos (R$ 12.403) e pretos (R$ 9.785) é de 27% nas médias.

Em resumo, para um profissional planejando carreira, o caminho mais previsível de crescimento salarial passa por **avançar em senioridade** e, secundariamente, por considerar **setor e localização** — fatores com impacto consistente nos dados de 2024.

## Principais decisões de limpeza

- **Faixas salariais → ponto médio.** A coluna de salário é texto (ex.: `"de R$ 4.001/mês a R$ 6.000/mês"`). Convertemos cada faixa no seu ponto médio numérico (ex.: → R$ 5.000) via regex. Faixas abertas (`"Menos de R$ 1.000"`, `"Acima de R$ 40.001"`) usam o limite informado. **Limitação:** assume distribuição uniforme dentro da faixa.
- **Missings em gênero e raça não foram imputados.** A não-resposta é uma escolha do respondente e, por si só, uma informação. Imputar mascararia o viés de não-resposta.
- **Salário como variável-alvo.** Descartamos apenas linhas sem salário válido (4.863 de 5.217); demais nulos foram mantidos.
- **Padronização de senioridade.** Valores normalizados por mapeamento explícito (ex.: "jr" → "Júnior"). Os 1.045 respondentes sem senioridade informada são gestores (Gerente, Diretor, C-level), cujos cargos estão acima da escala Jr/Pl/Sr.
- **Renomeação de colunas.** As colunas crípticas (`2.g_nivel`, `1.b_genero`, etc.) foram renomeadas a partir do dicionário oficial.

Todas as decisões estão documentadas em células Markdown no notebook.

## Estrutura do repositório

```
italo-nicolas-state-of-data/
├── README.md
├── notebook/
│   └── italo-nicolas-analise.ipynb
├── relatorio/
│   └── italo-nicolas-relatorio.pdf
└── dados/
    └── README.md   (instruções de download — o CSV NÃO é versionado)
```

## Como reproduzir

1. Baixe a base no Kaggle (veja `dados/README.md`).
2. Abra `notebook/italo-nicolas-analise.ipynb` no Google Colab.
3. Rode a célula de configuração e use a **Opção A** (upload do CSV).
4. Execute as células em ordem. A última exporta `state_of_data_tratado.csv` para alimentar o dashboard.

## Referências

- **Base de dados:** State of Data Brazil 2024–2025 — Data Hackers + Bain & Company. Kaggle: https://www.kaggle.com/datasets/datahackers/state-of-data-brazil-20242025
- **Dicionário de dados:** disponível na página do dataset no Kaggle.
- **Bibliotecas:** pandas, numpy, matplotlib, seaborn, scipy.
- **Dashboard:** Google Looker Studio.
