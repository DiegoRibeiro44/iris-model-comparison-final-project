# Iris Model Comparison — Projeto Final

Trabalho final com **script, notebook e documentação em PDF** para comparar diferentes modelos supervisionados no dataset **Iris**.

**Créditos:** trabalho em grupo, realizado por cinco participantes, listados no início do notebook.

## Problema resolvido

Avaliar se modelos clássicos e redes neurais melhoram o desempenho de classificação no conjunto Iris.

## Abordagem

- leitura do dataset Iris local;
- testes com regressão logística, SVC, SVR, Árvore de Decisão, Random Forest e rede neural densa;
- comparação de acurácia (erro quadrático médio, no caso do SVR) e inspeção das previsões.

## Stack

- Python 3.10+
- pandas, matplotlib, scikit-learn
- TensorFlow / Keras
- Jupyter Notebook

## Estrutura

```text
iris-model-comparison-final-project/
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   └── raw/
│       └── iris_data.csv      # base incluída (versionada)
├── notebooks/
│   └── iris-model-comparison-final-project.ipynb
├── docs/
│   └── trabalho-avaliacao-mb3b.pdf
├── outputs/
└── src/
    └── iris_model_comparison.py
```

## Dados

A base (`data/raw/iris_data.csv`) acompanha o projeto e é versionada — não é preciso baixar nada. Tanto o script quanto o notebook resolvem o caminho de forma relativa.

## Como executar

Script:

```bash
python -m venv .venv
.venv\Scripts\activate          # Windows
# source .venv/bin/activate     # Linux/macOS
pip install -r requirements.txt
python src/iris_model_comparison.py
```

Notebook (requer o Jupyter, que não está no `requirements.txt`):

```bash
pip install notebook
jupyter notebook notebooks/iris-model-comparison-final-project.ipynb
```

## Resultado esperado

O projeto imprime a acurácia dos modelos comparados (e o MSE do SVR), mostra previsões versus classes reais e inclui o PDF original do trabalho em `docs/`.

Regressão logística, SVC, Árvore de Decisão e Random Forest acertam 100 % do conjunto de teste (45 amostras). A rede neural, sem semente fixa, variou entre 0,87 e 1,00 em cinco execuções.

## Limitações

- O conjunto de teste é pequeno e há uma única divisão, sem validação cruzada; 100 % de acerto não garante o mesmo desempenho em dados novos.
- A rede neural usa outra divisão (25 % para teste, 38 amostras) em vez dos 30 % dos demais modelos, então a comparação entre eles não é exata.
