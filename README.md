# Painel de Preços de Ações do Ibovespa

Aplicativo web para consultar o histórico de preços de ações do Ibovespa e comparar o desempenho de uma carteira. Projeto de estudo de Streamlit e de publicação no Streamlit Cloud.

## O que faz

- Baixa do Yahoo Finance os preços de fechamento das ações listadas em `IBOV.csv`, de 2010 a 2024.
- Mostra os preços em um gráfico de linhas.
- Filtra por ação e por período na barra lateral.
- Calcula a variação percentual de cada ação no período.
- Calcula o desempenho de uma carteira com 1.000 unidades investidas em cada ação selecionada.

## Tecnologias

Python, Streamlit, pandas, yfinance

## Como executar

Requer conexão com a internet para baixar os preços.

```bash
git clone https://github.com/Edy-py/stremlitStudy.git
cd stremlitStudy
pip install streamlit pandas yfinance
streamlit run main.py
```

O aplicativo abre em `http://localhost:8501`.

## Estrutura

| Arquivo ou pasta | Conteúdo |
|---|---|
| `main.py` | Aplicativo completo |
| `IBOV.csv` | Códigos e participação das ações do índice |
| `.streamlit/config.toml` | Tema escuro |
| `.devcontainer/` | Ambiente de desenvolvimento em contêiner (o `yfinance` precisa ser instalado à parte) |

## Limitações

- O período é fixo no código e termina em 2024. A lista de ações também é fixa.
- Uma ação sem preço no início do período aparece com desempenho `nan`, o que também afeta o total da carteira.

## Autor

**Edílson Alves da Silva**, Ciência da Computação, Universidade Federal de Catalão (UFCAT).
