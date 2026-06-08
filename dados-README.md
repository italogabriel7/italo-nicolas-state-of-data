# Dados

 **O arquivo CSV da base NÃO está versionado neste repositório**, conforme exigido no enunciado.

## Fonte

**State of Data Brazil 2024–2025** — o maior mapeamento do mercado de trabalho em dados e inteligência artificial do Brasil, realizado pela comunidade Data Hackers em parceria com a Bain & Company. 5.217 respondentes, 400+ colunas.

## Como baixar

1. Acesse o dataset no Kaggle:  
   https://www.kaggle.com/datasets/datahackers/state-of-data-brazil-20242025
2. Clique em **Download** (é necessário estar logado no Kaggle).
3. Descompacte o `.zip`. Você terá um arquivo `.csv`.

### Alternativa — via API do Kaggle

```bash
kaggle datasets download -d datahackers/state-of-data-brazil-20242025 --unzip -p ./dados
```

(Requer `kaggle.json` — veja a documentação do Kaggle.)

## Como reproduzir a análise

1. Abra `notebook/italo-nicolas-analise.ipynb` no Google Colab.
2. Rode a primeira célula (configuração das bibliotecas).
3. Na célula de carregamento, escolha a **Opção A (upload manual)** e selecione o CSV baixado.
4. Execute de cima para baixo. A última célula exporta `state_of_data_tratado.csv` para o dashboard.
