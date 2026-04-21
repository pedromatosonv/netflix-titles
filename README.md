# Netflix Titles

Exploração do dataset [Netflix Movies and TV Shows](https://www.kaggle.com/datasets/shivamb/netflix-shows) do Kaggle.

## Pré-requisitos

- Python 3.10+
- Conta no [Kaggle](https://www.kaggle.com/) com token de API configurado (`~/.kaggle/kaggle.json`)

## Configuração do ambiente

```sh
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
```

Caso queira recriar o `requirements.txt` do zero:

```sh
pip install kagglehub ipykernel pandas
pip freeze > requirements.txt
```

## Baixando o dataset

```sh
python download_dataset.py
```

Os arquivos serão salvos em `./data` (por exemplo, `data/netflix_titles.csv`).

## Estrutura do projeto

```
.
├── data/                 # Dataset baixado
├── download_dataset.py   # Script de download via kagglehub
├── requirements.txt      # Dependências Python
└── README.md
```
