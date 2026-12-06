# Projeto Avaliativo M1 — Pipeline de Limpeza de Dados (Saúde Cardiovascular)

## 📌 Objetivo do Projeto
Desenvolver uma pipeline reprodutível em Python utilizando Programação Orientada a Objetos (POO) para realizar a leitura, inspeção exploratória, limpeza, divisão (treino e teste) e exportação de uma base com mais de 250 mil registros sobre saúde cardiovascular, preservando a variável alvo `HeartDiseaseorAttack` sem vazamento de dados (*data leakage*).

## 📊 Origem e Obtenção dos Dados
* **Fonte original:** Pesquisa anual BRFSS 2015 (*Behavioral Risk Factor Surveillance System* — CDC).
* **Download da base da disciplina:** Acesse a pasta oficial no Google Drive da disciplina, baixe o arquivo `.csv` original e salve-o localmente no diretório `dados/brutos/`.
* **Dicionário de variáveis:** Consulte o arquivo `Anotacoes_Saude_Cardiovascular.docx` disponível na mesma pasta.

## 🗂️ Estrutura do Repositório
```text
projeto-avaliativo-m1-saude-cardiovascular/
├── README.md                  # Documentação principal do projeto
├── requirements.txt           # Dependências e versões utilizadas
├── main.py                    # Script principal de execução da pipeline
├── dados/
│   ├── brutos/                # Dados originais (.csv) antes da limpeza
│   └── processados/           # Saídas geradas (treino_limpo.csv e teste_limpo.csv)
├── pipeline_limpeza/          # Pacote com as classes da pipeline (POO)
├── docs/
│   └── decisoes_limpeza.md    # Registro detalhado e justificativas das decisões
├── logs/
│   └── pipeline.log           # Log de execução, timestamps e contagens
└── saidas/
    └── graficos/              # Gráficos gerados na inspeção exploratória
