# Iris Model Comparison — Projeto Final

Trabalho final com **script, notebook e documentação em PDF** para comparar diferentes modelos supervisionados no dataset **Iris**.

## Problema resolvido

Avaliar se modelos clássicos e redes neurais melhoram o desempenho de classificação no conjunto Iris.

## Abordagem

- leitura do dataset Iris local;
- testes com regressão logística, SVC, SVR, Árvore de Decisão, Random Forest e rede neural densa;
- comparação de acurácia e inspeção das previsões.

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

Notebook:

```bash
jupyter notebook notebooks/iris-model-comparison-final-project.ipynb
```

## Resultado esperado

O projeto imprime a acurácia dos modelos comparados, mostra previsões versus classes reais e inclui o PDF original do trabalho em `docs/`.
