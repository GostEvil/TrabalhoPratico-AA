# O que foi usado nos diapositivos (e nos exercícios)

Levantamento de todas as bibliotecas, classes, funções, técnicas e ferramentas que aparecem nos diapositivos 1.1 a 3.3. No fim há uma secção com o que os exercícios (`exercise/exercise/*.py`) usam a mais.

Serve para confirmar que o trabalho prático só usa matéria dada.

---

## 0. Ambiente e ferramentas

| Ferramenta | Onde | Notas |
|---|---|---|
| Python 3 | 1.1 | Linguagem base |
| Anaconda | 1.1 | Distribuição que já inclui NumPy, Pandas, Matplotlib, Seaborn e scikit-learn |
| Jupyter Notebook (`.ipynb`) | 1.1 | Células, `Shift+Enter`, menu Run, **reiniciar o Kernel e correr tudo por ordem**, exportar para `.py` |
| VS Code + extensões Python, Jupyter e Pylance | 1.1 | IDE adotado na UC |

---

## 1. Python base (1.1 a 1.4)

### Sintaxe e tipos
- Comentários com `#`; `print()`; `input()` (devolve sempre uma string)
- Constantes, números inteiros, de vírgula flutuante e complexos; variáveis sem declaração; distinção entre maiúsculas e minúsculas
- Linha física e linha lógica (`;` e `\`)
- Indentação como forma de definir blocos
- Operadores `not`, `and`, `or`, `**`, `/`, `//`

### Strings
- São imutáveis e usam UTF-8; aspas simples, duplas e triplas; sequências de escape; raw strings (`r"..."`)
- Método `str.format()` com especificadores (`{0:.3f}`, `{0:_^11}`, argumentos por nome)
- **f-strings** (`f'{nome} tem {idade}'`)
- `.replace()` e os restantes métodos (`help(str)`)

### Estruturas de dados nativas
- **Lista** `[...]` (`help(list)`), **tuplo** `(...)`, incluindo devolver dois valores e trocar variáveis, **dicionário** `{k: v}` com `.items()`, **set** `set()` e `{...}` com subconjunto e interseção
- Sequências: operadores `in` e `not in`, indexação, **slicing** (também usado para copiar)
- Referências: atribuir não copia o objeto

### Módulos e packages
- `import`, `from ... import ...`
- Módulo `sys` (`sys.argv`, `sys.path`, versão do Python); ficheiros `.pyc` (bytecode)
- `__name__ == "__main__"`, `dir()`, packages com `__init__.py`, subpackages
- Biblioteca standard: `re`, `argparse`, `datetime`, `pdb` (apenas referidos)

### Programação orientada a objetos (1.3 e 1.4)
- `class`, `self`, `pass`; construtor `__init__`
- Métodos especiais: `__del__`, `__str__`, `__lt__` (e outros operadores), `__getitem__`, `__len__`, `__eq__`
- `==` e `is` (igualdade e identidade)
- Iteradores (`__next__`, `StopIteration`) e iteráveis (`__iter__`, `iter()`)
- **Funções geradoras** com `yield`
- Atributos de objeto e atributos de classe; `@classmethod` (`cls`) e `@staticmethod`; docstrings (`__doc__`)
- Herança, incluindo múltipla: `class Sub(Base)`, `super().__init__()`; `object` é a classe mãe de todas
- Convenções de visibilidade: `_privado`, `__name_mangling`, `__especial__`

### Outros
- Ficheiros: `open()`, `read()`, `readline()`, `write()`, `close()`, modos `r/w/a/t/b`, `with open(...) as f:`
- Persistência de objetos com **`pickle`**
- **Listas por compreensão** (com filtro `if`) e expressões geradoras
- Funções **`lambda`**, `map()`, `filter()`

---

## 2. NumPy (2.1): `import numpy as np`

- `ndarray`; `np.array()`, `np.arange()`, `np.zeros()`, `np.ones()`, `np.full()`, `np.random.random()`, `np.eye()`, `np.diag()`
- `.reshape()` (com `-1`), alterar `.shape`, transposta `.T` / `.transpose()`
- Indexação, **indexação booleana** e slicing em várias dimensões
- Operações elemento a elemento (`**`, `+`, `np.add`, `np.subtract`, `np.multiply`, `np.divide`), `np.dot()`, valores próprios
- Broadcasting
- `np.matrix`, `np.asmatrix()`, `np.asarray()`
- Funções de agregação (`axis=0/1`): `sum`, `min`, `max`, `mean`, `average`, `product`, `median`, `std`, `var`, `cumprod`, `cumsum`, `corrcoef`
- Ordenação com `np.sort()` e `np.argsort()`
- Cópias: por referência, `view()` (superficial) e `copy()` (em profundidade)
- `ravel()` (2.4)
- **`np.percentile()`**, usado nos quartis do Tukey Fences (2.5)

---

## 3. Pandas (2.2 e 2.5): `import pandas as pd`

- **`Series`**: índices personalizados, `loc` e `iloc`, slicing
- Séries temporais: `pd.date_range()`, `freq='D'/'H'/'W'/'M'/'Y'`
- **`DataFrame`**: criação a partir de dicionário ou de listas; **`pd.read_csv()`** (também `read_excel()` e `read_json()`)
- Atributos `index`, `columns`, `values` e método `set_index()`
- `head()`, `tail()`, **`describe()`**
- Seleção de colunas por nome ou por atributo; **`loc`** e **`iloc`** (o `loc` inclui o limite superior); slicing de linhas e colunas
- **Indexação booleana** (máscaras); `at` e `iat`
- `transpose()` / `T`
- `sort_index()`, `sort_values()` (`ascending`, `axis=1`), `inplace=True`
- `apply()`, `applymap()`, `copy()` (`deep=`)
- `insert()`, **`drop()`** (colunas e linhas, `inplace`), inserir linha com `loc`
- **`pd.concat([df1, df2])`**
- `pd.crosstab()` (`normalize=True`), agregação por categoria (`groupby`)
- Operações sobre strings em colunas
- Limpeza (2.5):
  - **`isnull().sum()`**
  - **`fillna()`** com média, mediana ou moda
  - **`dropna()`** (`subset=`)
  - **`duplicated()`** (`keep=False/'first'/'last'`) e **`drop_duplicates()`** (`keep`, `subset`)
  - `.index` com condição e depois `drop()` para remover linhas inválidas
- One-hot e dummies: **`pd.get_dummies()`** (`drop_first=True`) (3.2)

---

## 4. Matplotlib (2.3): `import matplotlib.pyplot as plt`

- `plt.plot()`: linhas, sobreposição de funções, dispersão com formato (`'ro'`, `'.b'`, `'*g'`)
- `plt.title()`, `plt.xlabel()`, `plt.ylabel()`, `plt.legend()` (`label=`), `plt.show()`, `plt.axis()` para fixar a escala
- `plt.style.use('ggplot')`
- **`plt.bar()`** (`alpha=`), `plt.xticks()` (rótulos na vertical)
- `plt.pie()` (`autopct`, `explode`)
- `plt.scatter()` com cor e tamanho variáveis (gráficos de bolhas)
- **`plt.subplot()`** (`235` ou `2,3,5`), `plt.axes()`

---

## 5. Seaborn (2.3): `import seaborn as sea`

| Função | Para quê |
|---|---|
| `sea.set_style()` / estilo predefinido | Aspeto dos gráficos |
| `sea.distplot()` | Distribuição de **1 variável numérica** |
| `sea.catplot()` | Frequências de 1 variável categórica; numérica contra categórica (barras, *strip*); parâmetros `hue`, `col` e `kind` |
| `sea.relplot()` | Dispersão de **2 numéricas** (+ `hue` ou `col` para a categórica) |
| **`sea.heatmap()`** | Correlação entre 3 ou mais numéricas (paleta verde/rosa) |
| `sea.load_dataset()`, `sea.get_dataset_names()` | Datasets de exemplo (Titanic, ...) |

---

## 6. scikit-learn (2.4, 2.5, 3.1 a 3.3)

### Datasets
- `sklearn.datasets`: `load_iris()` (`feature_names`, `data`, `target_names`, `target`), cancro da mama, diabetes, dígitos, vinhos

### Particionamento e afinação: `sklearn.model_selection`
- **`train_test_split()`** (`test_size`, `random_state`, `stratify`), **chamado duas vezes** para obter treino, validação e teste (3.2)
- **`GridSearchCV`** (dicionário de hiperparâmetros, `cv=`, `scoring=`), **`best_params_`**, **`best_estimator_`** (3.2)
- `RandomizedSearchCV`, a alternativa mais rápida (3.2)
- Validação cruzada K-folds (K=10 é o habitual); estratificada no caso da classificação

### Pré-processamento: `sklearn.preprocessing`
- **`MinMaxScaler`**: normalização min-max (`fit_transform()`) (2.5)
- **`StandardScaler`**: normalização Z-score (2.5)
- `OrdinalEncoder`: variáveis ordinais (3.2)
- `OneHotEncoder` (`drop='first'` para dummies): variáveis nominais (3.2)
- As variáveis binárias **não** precisam de codificação, porque já estão na forma dummy (3.2)

### Modelos

| Classe | Módulo | Tipo | Onde |
|---|---|---|---|
| `LinearRegression` | `sklearn.linear_model` | Regressão | 2.4 |
| `KNeighborsClassifier` / **`KNeighborsRegressor`** | `sklearn.neighbors` | Classificação / regressão | 3.2 |
| `DecisionTreeClassifier` / **`DecisionTreeRegressor`** | `sklearn.tree` | Classificação / regressão | 3.2 |
| Random Forest (`n_jobs`) | `sklearn.ensemble` | Ambos | 3.3 (**proibido no TP**) |
| SVM, redes neuronais | — | Ambos | 3.2, só mencionados (**proibidos no TP**) |

- Métodos comuns: **`fit()`**, **`predict()`**, **`score()`** (dá o R² nos regressores e a taxa de acerto nos classificadores)
- Hiperparâmetros referidos:
  - KNN: `n_neighbors` (K) e a votação ponderada pela distância
  - Árvore: `criterion` (gini/entropia, MSE na regressão), `max_depth`
  - RF: número de árvores, profundidade, número de variáveis por nó

### Métricas: `sklearn.metrics`
- **Regressão**: **MSE**, **RMSE** (`mean_squared_error`; o slide menciona o parâmetro `squared`), **R²** (`score()` / `r2_score`)
- **Classificação**: matriz de confusão, VP/FP/FN/VN, taxa de erro, acurácia, precisão, sensibilidade (recall), especificidade, F-medida/F1 (`scoring='f1_macro'`), curva ROC e AUC

### Persistência do modelo
- `pickle` e `joblib` (2.4)

---

## 7. Técnicas e conceitos

- **Processo KDD**: Seleção, Pré-processamento, Transformação, Data Mining, Interpretação e Avaliação (3.1)
- Tipos de aprendizagem: supervisionada, não supervisionada e por reforço; modelos descritivos e preditivos; classificação e regressão (3.1)
- **Divisão treino / validação / teste**: o teste é usado uma única vez, no fim (3.1, 3.2)
- **Overfitting e underfitting**; generalização; trade-off entre variância e enviesamento (3.1, 3.3)
- Parâmetros (aprendidos no treino) e **hiperparâmetros** (afinados por nós) (3.2)
- Limpeza dos dados (2.5):
  - NaN: eliminar a linha, substituir (média, mediana, moda) ou, como último recurso, eliminar a coluna
  - Duplicados
  - **Valores inválidos**: identificar com uma condição e remover
  - **Outliers**: **Z-score** (`|z| > 3`) e **Tukey Fences** (`Q1 − 1.5·IQR`, `Q3 + 1.5·IQR`)
- Normalização min-max e Z-score: necessária quando os atributos têm amplitudes muito diferentes. **As árvores não precisam dela.** (2.5, 3.2)
- Variáveis categóricas: ordinais (inteiros ordenados) e nominais (one-hot ou dummies) (3.2)
- **Algoritmos supervisionados apresentados** (3.2): **Regressão Linear ou Polinomial**, Regressão Logística, KNN, Árvores de Decisão, Random Forest, SVM e Redes Neuronais
- Importância das variáveis: referida como capacidade da RF (3.3). No TP **tem de ser calculada retirando uma variável de cada vez e retreinando**.

---

## 8. Usado nos exercícios e não detalhado nos slides

| O quê | Exercício | Notas |
|---|---|---|
| **`PolynomialFeatures(degree=n)`** + `fit_transform()` + `get_feature_names_out()` | 17 | **É assim que se faz a Regressão Polinomial dada nas aulas** |
| `LinearRegression` sobre as features polinomiais | 17 | O modelo que se treina depois do `PolynomialFeatures` |
| `LogisticRegression` | 18 | Classificação |
| `metrics.roc_auc_score`, `metrics.RocCurveDisplay`, F1 | 18 | Classificação |
| `StandardScaler` com `.fit()`, `.transform()` e `.inverse_transform()` (aplicado ao X e ao y) | 22 | Ajustado só com os dados de treino |
| `SVR` (`sklearn.svm`) | 22 | **Proibido no TP** |
| `RandomForestRegressor` | 19 | **Proibido no TP** |
| `feature_importances_` | 19 | **Proibido no TP** |
| `sea.set_theme()`, `sea.load_dataset()` | vários | |
| `pd.set_option()` / `pd.reset_option()`, `.sample()`, `.map()`, `.replace()`, `.groupby()`, `.value_counts()` | vários | |
| `np.c_`, `np.exp`, `np.round` | vários | |
| `from math import log2` | 2–4 | Entropia |

---

## 9. O que se pode usar no trabalho prático

Regras do enunciado: só Regressão **Polinomial** (Linear não), KNN ou Árvore de Decisão; sem pipelines; sem RF, SVM ou redes neuronais; sem `feature_importances_` nem funções de importância do sklearn.

| Fase | Permitido |
|---|---|
| Carregar e explorar | `pd.read_csv(sep=';')`, `head`, `info`, `describe`, `isnull().sum()`, `duplicated`, `value_counts`, `corr` + `sea.heatmap`, `sea.relplot`, `sea.catplot`, `sea.distplot`, `plt.*` |
| Limpar | `fillna` (média, mediana, moda), `dropna` (só no dataset de treino, **nunca** no `just_features.csv`), máscaras booleanas, Z-score, Tukey (`np.percentile`) |
| Partir | `train_test_split` duas vezes (treino, validação, teste) |
| Escalar | `StandardScaler` / `MinMaxScaler` (`fit` no treino, `transform` no resto) |
| Modelar | **`PolynomialFeatures` + `LinearRegression`** (= regressão polinomial, como no ex. 17), `KNeighborsRegressor`, `DecisionTreeRegressor` |
| Afinar | `GridSearchCV`, `best_params_`, `best_estimator_`, ou um ciclo manual sobre o conjunto de validação |
| Avaliar | `score()` / `metrics.r2_score`, `metrics.mean_squared_error` → RMSE |
| Importância | Ciclo que retira uma variável de cada vez, retreina e compara o R²; gráfico com `plt.bar` / `plt.barh` |
| Guardar | `DataFrame.to_csv(sep=';', index=False)`; `pickle` / `joblib` (opcional) |
