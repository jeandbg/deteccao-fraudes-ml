# Detecção de fraudes em transações com cartão

Projeto de estudo em ciência de dados e aprendizado de máquina para identificar transações fraudulentas em uma base altamente desbalanceada. O notebook explora preparação dos dados, comparação de classificadores, métricas adequadas à classe minoritária e explicabilidade com SHAP.

## Objetivo

Investigar como modelos de classificação se comportam quando fraudes são raras e comparar estratégias para detectá-las. O foco está em *recall*, *precision* e F1-score da classe fraude, pois a acurácia isolada pode parecer alta mesmo quando o modelo deixa de identificar a maioria das fraudes.

## Dados

O notebook carrega o arquivo `creditcard.csv` diretamente da URL pública usada no código: [`storage.googleapis.com/download.tensorflow.org/data/creditcard.csv`](https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv). A base contém 284.807 transações, com 492 fraudes (aproximadamente 0,17%).

As colunas `V1` a `V28` são variáveis transformadas por PCA na base de origem; `Time` representa o tempo em relação à primeira transação do conjunto, `Amount` é o valor da transação e `Class` é o rótulo (`0` para não fraude e `1` para fraude).

## Etapas do projeto

- Análise da distribuição das classes e discussão do desbalanceamento.
- Criação de `Amount_log` e `Amount_scaled`.
- Separação treino/teste estratificada, com 30% para teste e `random_state=692`.
- Comparação de Regressão Logística, Random Forest com `class_weight="balanced"` e XGBoost com `scale_pos_weight=10`.
- Avaliação com relatório de classificação, curva ROC/AUC e curva Precision-Recall.
- Demonstrações de undersampling e SMOTE.
- Busca de hiperparâmetros com `GridSearchCV` e análise de importância de variáveis e SHAP.

## Resultados registrados

Os valores abaixo são os relatórios impressos no notebook para a classe fraude (`Class = 1`), no conjunto de teste:

| Modelo | Precision | Recall | F1-score |
| --- | ---: | ---: | ---: |
| Regressão Logística, `max_iter=1000` | 0,87 | 0,66 | 0,75 |
| Regressão Logística, `max_iter=8000` | 0,90 | 0,59 | 0,72 |
| Pipeline com StandardScaler e Regressão Logística | 0,89 | 0,59 | 0,71 |
| Regressão Logística com threshold 0,3 | 0,85 | 0,65 | 0,74 |
| Random Forest balanceada | 0,83 | 0,78 | 0,81 |
| XGBoost (`scale_pos_weight=10`) | **0,92** | **0,78** | **0,85** |

Na execução registrada, o XGBoost teve o maior F1-score entre os modelos comparados. A Regressão Logística com threshold 0,3 mostra a troca entre precision e recall. A AUC ROC registrada para a Regressão Logística foi 0,9687.

O `GridSearchCV` procura `max_depth` e `n_estimators` usando recall e registra `{'max_depth': 5, 'n_estimators': 100}` como melhor combinação. No notebook, essa busca não substitui nem reavalia o XGBoost usado na tabela acima; portanto, as métricas da tabela pertencem ao modelo configurado anteriormente.

## Como reproduzir

1. Clone este repositório e entre na pasta do projeto.

   ```bash
   git clone <URL-DESTE-REPOSITORIO>
   cd <PASTA-DO-REPOSITORIO>
   ```

2. Crie e ative um ambiente virtual (opcional, mas recomendado) e instale as dependências:

   ```bash
   python -m venv .venv
   source .venv/bin/activate  # Linux/macOS
   # No Windows PowerShell: .venv\Scripts\Activate.ps1
   python -m pip install pandas numpy scikit-learn matplotlib imbalanced-learn xgboost shap jupyter
   ```

3. Inicie o Jupyter e abra `Projeto_dio_fraudes.ipynb`:

   ```bash
   jupyter notebook
   ```

4. Execute as células em ordem. O notebook baixa os dados da URL indicada na seção **Dados**, então é necessário acesso à internet para carregar a base.

## Observações sobre o experimento

- A base é fortemente desbalanceada; por isso, a acurácia não deve ser interpretada sozinha.
- O notebook cria `Amount_log` e `Amount_scaled`, mas mantém ambas no conjunto de atributos usado nos modelos.
- O `StandardScaler` aplicado à coluna `Amount` é ajustado antes da divisão treino/teste. Assim, essa transformação usa estatísticas calculadas sobre a base completa.
- As demonstrações de undersampling e SMOTE são feitas sobre os dados, mas os conjuntos resultantes não são usados na comparação principal dos classificadores.
- Os resultados apresentados são os outputs salvos no notebook e podem variar com versões de bibliotecas ou mudanças na fonte dos dados.

Este repositório documenta um estudo exploratório e não constitui um sistema de decisão para transações reais.

## Estrutura

```text
├── Projeto_dio_fraudes.ipynb  # análise, modelos e explicabilidade
├── README.md                  # documentação do projeto
└── LICENSE                    # licença MIT
```

## Licença

O código deste repositório está sob a licença MIT. Consulte [LICENSE](LICENSE) para os termos completos.
