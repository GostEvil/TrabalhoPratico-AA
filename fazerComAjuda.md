# Fazer o trabalho com ajuda: guia passo a passo

## Como usar este guia

1. Criem um notebook novo, por exemplo `meu_trabalho.ipynb`, na pasta `TrabalhoPratico`, ao lado dos `.csv`.
2. Cada bloco de código numerado (**Passo X.Y**) vai para **uma célula nova**. Copiem, colem e corram com `Shift+Enter`.
3. Em cada passo há três partes:
   - **O que faz**: lê-o antes de correr.
   - **✅ Deves ver**: confirma o resultado. Se for muito diferente, há um erro.
   - **📝 Para o Markdown**: notas para a célula de texto que vão escrever depois.
4. Os passos marcados com **(opcional)** são experiências. Dão conteúdo ao relatório, mas não são obrigatórios para o notebook funcionar.
5. No fim: **Kernel → Restart Kernel → Run All**. Tem de correr tudo sem erros.

> **Regras que este código já cumpre:**
> - Não usa Pipelines nem Regressão Linear simples (grau 1).
> - Não usa Random Forest, SVM ou redes neuronais.
> - Não usa `feature_importances_`.
> - Não apaga nem reordena linhas do `just_features.csv`.
> - Só usa funções dadas nos slides e nos exercícios.

---

## Nível 1: Carregar e explorar os dados

### Passo 1.1: Imports
```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sea
```
**O que faz:** carrega as 4 bibliotecas dadas nos slides 2.1 a 2.3. O nome `sea` é o mesmo que se usa nos exercícios.
**✅ Deves ver:** nada. Se aparecer `ModuleNotFoundError`, instala o que falta com `pip install seaborn scikit-learn`.

### Passo 1.2: Ler o dataset
```python
df = pd.read_csv("dataset.csv", sep=";")
df.head()
```
**O que faz:** lê o CSV. O separador é `;`, por isso é preciso indicar `sep=";"`.
**✅ Deves ver:** uma tabela com 12 colunas, de `id` a `consumo_kwh`.

### Passo 1.3: Dimensão
```python
df.shape
```
**✅ Deves ver:** `(70000, 12)`

### Passo 1.4: Tipos e valores em falta
```python
df.info()
```
**✅ Deves ver:** 4 colunas com menos de 70000 valores "non-null": `area_util`, `idade_habitacao`, `nivel_isolamento` e `horas_presenca_diaria`.
**📝 Para o Markdown:** há valores omissos (NaN) nestas 4 colunas e vão ter de ser tratados.

### Passo 1.5: Estatísticas
```python
df.describe()
```
**O que faz:** mostra a média, o desvio padrão, o mínimo, os quartis e o máximo de cada coluna.
**✅ Deves ver:** valores **impossíveis** nas linhas `min` e `max`. Procura estes:

| Coluna | Valor impossível |
|---|---|
| area_util | -45 e 1800 m² |
| numero_residentes | 0 e 45 |
| idade_habitacao | -12 e 900 anos |
| temperatura_media_exterior | -90 e 95 °C |
| horas_presenca_diaria | -4 e 36 h |
| numero_eletrodomesticos | -3 e 100 |
| aquecimento_eletrico | 3 (só pode ser 0 ou 1) |
| ar_condicionado | -1 |
| agua_quente_eletrica | 2 |

**📝 Para o Markdown:** copia esta tabela e explica por que razão cada valor é impossível.

### Passo 1.6: Ver os valores das colunas discretas
```python
for coluna in ["numero_residentes", "nivel_isolamento", "aquecimento_eletrico", "ar_condicionado", "agua_quente_eletrica"]:
    print(df[coluna].value_counts().sort_index())
    print()
```
**O que faz:** conta quantas vezes aparece cada valor. Serve para encontrar os códigos estranhos (3, -1, 2…).
**✅ Deves ver:** por exemplo, `aquecimento_eletrico` com os valores 0 e 1 e meia dúzia de 3.

### Passo 1.7: Tirar o `id` e contar omissos e duplicados
```python
df = df.drop(columns="id")
print(df.isnull().sum())
print("Linhas duplicadas:", df.duplicated().sum())
```
**O que faz:** o `id` só identifica a casa e não ajuda a prever, por isso sai. Depois conta os NaN e as linhas repetidas.
**✅ Deves ver:** NaN só nas 4 colunas já referidas, e `Linhas duplicadas: 0`.

---

## Nível 2: Gráficos de exploração

### Passo 2.1: Mapa de correlações
```python
plt.figure(figsize=(10, 8))
sea.heatmap(df.corr(), vmin=-1, vmax=1, annot=True, fmt=".2f", cmap="PiYG")
plt.show()
```
**O que faz:** mostra a correlação entre todos os pares de variáveis (slide 2.3). Verde é correlação positiva e rosa é negativa.
**✅ Deves ver:** a linha `consumo_kwh` com cores mais fortes em `temperatura_media_exterior` (negativa), `aquecimento_eletrico` e `agua_quente_eletrica` (positivas).

### Passo 2.2: Ranking da correlação com o consumo
```python
df.corr()["consumo_kwh"].abs().sort_values(ascending=False)
```
**✅ Deves ver:** temperatura e aquecimento nos primeiros lugares.
**📝 Para o Markdown:** a correlação só mede relações **lineares**. A importância real de cada variável é medida mais à frente, no nível 8.

### Passo 2.3: Temperatura contra consumo, separado por aquecimento elétrico
```python
amostra = df.sample(3000, random_state=1)
sea.relplot(x="temperatura_media_exterior", y="consumo_kwh", hue="aquecimento_eletrico", data=amostra)
plt.show()
```
**O que faz:** usa uma amostra de 3000 pontos, porque com 70000 o gráfico fica ilegível. Pinta os pontos conforme a casa tenha ou não aquecimento elétrico.
**✅ Deves ver:** nas casas **com** aquecimento elétrico, o consumo sobe muito quando está frio. Nas casas **sem** aquecimento elétrico, a temperatura quase não altera o consumo. A relação **não é uma reta** e depende de duas variáveis ao mesmo tempo.
**📝 Para o Markdown:** este gráfico justifica a escolha da **regressão polinomial**. O `PolynomialFeatures` cria o termo `temperatura × aquecimento` e consegue captar esta interação.

### Passo 2.4: Distribuição do consumo
```python
plt.hist(df["consumo_kwh"], bins=100)
plt.xlabel("Consumo (kWh)")
plt.ylabel("Frequência")
plt.title("Distribuição do consumo")
plt.show()
```
**✅ Deves ver:** a maior parte das casas entre 150 e 500 kWh, e uma cauda longa para a direita (casas que gastam muito).

### Passo 2.5 (opcional): Consumo médio por nível de isolamento
```python
sea.catplot(x="nivel_isolamento", y="consumo_kwh", data=amostra, kind="bar")
plt.show()
```

---

## Nível 3: Tratar os valores inválidos e omissos

### Passo 3.1: Função que transforma os valores impossíveis em NaN
```python
def marcar_invalidos(dados):
    dados = dados.copy()
    dados.loc[(dados.area_util < 15) | (dados.area_util > 600), "area_util"] = np.nan
    dados.loc[(dados.numero_residentes < 1) | (dados.numero_residentes > 20), "numero_residentes"] = np.nan
    dados.loc[(dados.idade_habitacao < 0) | (dados.idade_habitacao > 150), "idade_habitacao"] = np.nan
    dados.loc[(dados.nivel_isolamento < 1) | (dados.nivel_isolamento > 4), "nivel_isolamento"] = np.nan
    dados.loc[(dados.temperatura_media_exterior < -15) | (dados.temperatura_media_exterior > 45), "temperatura_media_exterior"] = np.nan
    dados.loc[(dados.horas_presenca_diaria < 0) | (dados.horas_presenca_diaria > 24), "horas_presenca_diaria"] = np.nan
    dados.loc[(dados.numero_eletrodomesticos < 0) | (dados.numero_eletrodomesticos > 30), "numero_eletrodomesticos"] = np.nan
    dados.loc[(dados.aquecimento_eletrico != 0) & (dados.aquecimento_eletrico != 1), "aquecimento_eletrico"] = np.nan
    dados.loc[(dados.ar_condicionado != 0) & (dados.ar_condicionado != 1), "ar_condicionado"] = np.nan
    dados.loc[(dados.agua_quente_eletrica != 0) & (dados.agua_quente_eletrica != 1), "agua_quente_eletrica"] = np.nan
    return dados
```
**O que faz:** para cada coluna, as linhas com valores fora do intervalo válido passam a NaN. Usa a indexação booleana com `loc` do slide 2.2.
**Porque é uma função:** o `just_features.csv` tem os mesmos problemas e precisa **exatamente** do mesmo tratamento.
**Porque não se apagam as linhas:** o enunciado obriga a prever as 30000 linhas do `just_features.csv`, por isso lá não se pode apagar nenhuma. Transformar os valores em NaN e preenchê-los funciona nos dois ficheiros.
**✅ Deves ver:** nada, porque só define a função.
**📝 Para o Markdown:** faz uma tabela com os limites e justifica cada um. Por exemplo, uma casa com mais de 600 m² é muito improvável, e uma temperatura média mensal abaixo de -15 °C não existe em Portugal. Podes mudar os limites se achares que outros fazem mais sentido.

### Passo 3.2: Separar X e y e aplicar a função
```python
X = df.drop(columns="consumo_kwh")
y = df["consumo_kwh"]

X = marcar_invalidos(X)
X.isnull().sum()
```
**✅ Deves ver:** mais NaN do que no passo 1.7, porque agora os valores impossíveis também contam como omissos. Por exemplo, `aquecimento_eletrico` passa de 0 para alguns NaN.

---

## Nível 4: Dividir em treino, validação e teste

### Passo 4.1: Dividir os dados
```python
from sklearn.model_selection import train_test_split

Xtrain, Xresto, ytrain, yresto = train_test_split(X, y, test_size=0.4, random_state=1)
Xval, Xtest, yval, ytest = train_test_split(Xresto, yresto, test_size=0.5, random_state=1)
del Xresto, yresto

print(Xtrain.shape, Xval.shape, Xtest.shape)
```
**O que faz:** chama o `train_test_split` **duas vezes**, como no slide 3.2:
- a primeira separa 60% para treino e 40% para o resto;
- a segunda divide esse resto a meio, 20% para validação e 20% para teste.

O `random_state=1` faz com que a divisão seja sempre a mesma. O `del` apaga as variáveis que já não são precisas, como no slide.

Cada conjunto tem a sua função:
- **treino**: o modelo aprende com estes dados;
- **validação**: serve para escolher os hiperparâmetros (o grau, o k…);
- **teste**: só se usa **uma vez, no fim**, para medir o desempenho real.

**✅ Deves ver:** `(42000, 10) (14000, 10) (14000, 10)`

### Passo 4.2: Preencher os NaN (com valores calculados só no treino)
```python
categoricas = ["nivel_isolamento", "aquecimento_eletrico", "ar_condicionado", "agua_quente_eletrica"]
numericas = [c for c in X.columns if c not in categoricas]

def valores_substitutos(dados):
    valores = dados[numericas].median()
    for c in categoricas:
        valores[c] = dados[c].mode()[0]
    return valores

substitutos = valores_substitutos(Xtrain)
print(substitutos)

Xtrain = Xtrain.fillna(substitutos)
Xval = Xval.fillna(substitutos)
Xtest = Xtest.fillna(substitutos)

print(Xtrain.isnull().sum().sum(), Xval.isnull().sum().sum(), Xtest.isnull().sum().sum())
```
**O que faz:**
- Nas **numéricas** usa a **mediana**, que, ao contrário da média, não é afetada por valores extremos.
- Nas **categóricas e binárias** usa a **moda** (o valor mais frequente). A média de uma variável 0/1 daria 0.37, que não é um valor válido.
- Os valores de substituição são calculados **só com o treino**. Se usasse também a validação e o teste, o modelo estaria a "espreitar" dados que não devia ver (data leakage).

**✅ Deves ver:** a lista dos valores de substituição e depois `0 0 0`.

---

## Nível 5: Outliers do consumo

### Passo 5.1: Contar os outliers com os dois métodos do slide 2.5
```python
z = (ytrain - ytrain.mean()) / ytrain.std()
outliers_z = abs(z) > 3
print("Outliers Z-score:", outliers_z.sum())

q1, q3 = np.percentile(ytrain, [25, 75])
outliers_tukey = (ytrain < q1 - 1.5 * (q3 - q1)) | (ytrain > q3 + 1.5 * (q3 - q1))
print("Outliers Tukey:", outliers_tukey.sum())
```
**O que faz:**
- **Z-score**: um valor é outlier se estiver a mais de 3 desvios padrão da média.
- **Tukey Fences**: um valor é outlier se ficar a mais de 1.5×(Q3−Q1) dos quartis.

**✅ Deves ver:** cerca de 718 pelo Z-score e 1830 pelo Tukey.

### Passo 5.2: Os outliers devem sair? (testar antes de decidir)
Este passo usa a normalização e o modelo do nível 6. Vem antes porque a decisão tem de ser tomada aqui. Corre-o tal como está.
```python
from sklearn.preprocessing import StandardScaler, PolynomialFeatures
from sklearn.linear_model import LinearRegression
from sklearn import metrics

def r2_polinomial_validacao(Xtr, ytr, grau):
    sc = StandardScaler()
    sc.fit(Xtr)
    pf = PolynomialFeatures(degree=grau)
    modelo = LinearRegression()
    modelo.fit(pf.fit_transform(sc.transform(Xtr)), ytr)
    prev = modelo.predict(pf.transform(sc.transform(Xval)))
    return metrics.r2_score(yval, prev)

print("Sem remover    :", r2_polinomial_validacao(Xtrain, ytrain, 3))
print("Remover Z-score:", r2_polinomial_validacao(Xtrain[~outliers_z], ytrain[~outliers_z], 3))
print("Remover Tukey  :", r2_polinomial_validacao(Xtrain[~outliers_tukey], ytrain[~outliers_tukey], 3))
```
**O que faz:** treina o mesmo modelo três vezes (sem remover nada, removendo pelo Z-score e removendo pelo Tukey) e compara o R² no conjunto de validação. O `~` significa "não", ou seja, fica com as linhas que **não** são outliers.
**✅ Deves ver:** cerca de 0.867 sem remover, 0.858 com o Z-score e 0.838 com o Tukey. **Não remover é o melhor.**
**📝 Para o Markdown:** os consumos altos não são erros. São casas reais com aquecimento elétrico em meses frios. Ao removê-las, o modelo deixa de saber prever precisamente esses casos.

---

## Nível 6: Normalizar e escolher o modelo

### Passo 6.1: Normalizar com o StandardScaler
```python
scaler = StandardScaler()
scaler.fit(Xtrain)

Xtrain_n = scaler.transform(Xtrain)
Xval_n = scaler.transform(Xval)
Xtest_n = scaler.transform(Xtest)
```
**O que faz:** põe cada variável com média 0 e desvio padrão 1 (normalização Z-score, slide 2.5). O `fit` é feito **só no treino** e o `transform` aplica-se aos três conjuntos.
**Porquê:** com graus altos, o `PolynomialFeatures` eleva os valores a potências. Por exemplo, uma área de 400 elevada a 4 dá 25 600 000 000, e números destes causam problemas numéricos. O KNN também precisa de normalização, porque usa distâncias.

### Passo 6.2: Funções auxiliares para treinar e avaliar o polinomial
```python
def treinar_polinomial(Xtr, ytr, grau):
    pf = PolynomialFeatures(degree=grau)
    modelo = LinearRegression()
    modelo.fit(pf.fit_transform(Xtr), ytr)
    return pf, modelo

def avaliar(pf, modelo, Xav, yav):
    prev = modelo.predict(pf.transform(Xav))
    r2 = metrics.r2_score(yav, prev)
    rmse = np.sqrt(metrics.mean_squared_error(yav, prev))
    return r2, rmse
```
**O que faz:** junta os passos do exercício 17 numa função, para não repetir código.
- O `PolynomialFeatures` cria as colunas x², x³, … e os produtos entre variáveis.
- O `LinearRegression` ajusta os coeficientes dessas colunas. **O resultado é um polinómio, ou seja, regressão polinomial.**
- O RMSE é a raiz do MSE (slide 2.4).

### Passo 6.3 (opcional, mas recomendado): Comparar com o KNN
```python
from sklearn.neighbors import KNeighborsRegressor
from sklearn.model_selection import GridSearchCV

parametros_knn = {"n_neighbors": [5, 10, 15, 20, 30], "weights": ["uniform", "distance"]}
grid_knn = GridSearchCV(KNeighborsRegressor(), parametros_knn, cv=5)
grid_knn.fit(Xtrain_n, ytrain)

print("KNN - melhores parâmetros:", grid_knn.best_params_)
print("KNN - R² validação:", grid_knn.best_estimator_.score(Xval_n, yval))
```
**O que faz:** experimenta todas as combinações de `k` e de pesos com validação cruzada de 5 partes (exercício 21, slide 3.2). Demora 1 a 2 minutos.
**✅ Deves ver:** cerca de `{'n_neighbors': 15, 'weights': 'distance'}` e um R² de cerca de 0.82.

### Passo 6.4 (opcional, mas recomendado): Comparar com a Árvore de Decisão
```python
from sklearn.tree import DecisionTreeRegressor

parametros_arvore = {"max_depth": [6, 8, 10, 12, 15, 20], "min_samples_leaf": [1, 5, 10, 20]}
grid_arvore = GridSearchCV(DecisionTreeRegressor(random_state=1), parametros_arvore, cv=5)
grid_arvore.fit(Xtrain, ytrain)

print("Árvore - melhores parâmetros:", grid_arvore.best_params_)
print("Árvore - R² validação:", grid_arvore.best_estimator_.score(Xval, yval))
```
**O que faz:** o mesmo que o passo anterior, mas para a árvore (exercício 19). Aqui usa-se o `Xtrain` **sem normalizar**, porque as árvores não precisam de normalização (slide 3.2).
**✅ Deves ver:** cerca de `{'max_depth': 12, 'min_samples_leaf': 10}` e um R² de cerca de 0.82.

### Passo 6.5: Modelo polinomial base (grau 2)
```python
pf_base, modelo_base = treinar_polinomial(Xtrain_n, ytrain, 2)
print("Polinomial grau 2 - R² validação:", avaliar(pf_base, modelo_base, Xval_n, yval)[0])
```
**✅ Deves ver:** cerca de 0.813

### Passo 6.6: Escolher o grau (afinação)
```python
graus = [2, 3, 4, 5]
r2_treino = []
r2_val = []

for grau in graus:
    pf, modelo = treinar_polinomial(Xtrain_n, ytrain, grau)
    r2_treino.append(avaliar(pf, modelo, Xtrain_n, ytrain)[0])
    r2_val.append(avaliar(pf, modelo, Xval_n, yval)[0])
    print("grau", grau, "- R² treino:", round(r2_treino[-1], 4), "- R² validação:", round(r2_val[-1], 4))

melhor_grau = graus[np.argmax(r2_val)]
print("Melhor grau:", melhor_grau)
```
**O que faz:** treina um modelo para cada grau e guarda o R² no treino e na validação. O `np.argmax` devolve a posição do maior R² na validação. O grau 1 não entra, porque seria regressão linear, que é proibida.
**✅ Deves ver:**

| Grau | R² treino | R² validação |
|---|---|---|
| 2 | 0.812 | 0.813 |
| 3 | 0.866 | 0.867 |
| 4 | 0.877 | **0.871** |
| 5 | 0.887 | 0.850 |

e depois `Melhor grau: 4`.

### Passo 6.7: Gráfico da afinação
```python
plt.plot(graus, r2_treino, "o-", label="treino")
plt.plot(graus, r2_val, "o-", label="validação")
plt.xlabel("Grau do polinómio")
plt.ylabel("R²")
plt.xticks(graus)
plt.legend()
plt.title("Escolha do grau")
plt.show()
```
**✅ Deves ver:** as duas linhas a subir juntas até ao grau 4. No grau 5, o treino continua a subir e a validação desce.
**📝 Para o Markdown:**
- **Underfitting** no grau 2: o modelo é demasiado simples e tem R² baixo no treino e na validação.
- **Overfitting** no grau 5: o modelo decora o treino e piora com dados novos (slide 3.1).
- O grau 4 é o melhor equilíbrio. Junta uma tabela que compare o KNN (0.82), a Árvore (0.82) e o polinomial (0.87).

---

## Nível 7: Avaliação final no teste

### Passo 7.1: Treinar com treino + validação e avaliar no teste
```python
Xtv = pd.concat([Xtrain, Xval])
ytv = pd.concat([ytrain, yval])

scaler_tv = StandardScaler()
scaler_tv.fit(Xtv)
Xtv_n = scaler_tv.transform(Xtv)
Xtest_n2 = scaler_tv.transform(Xtest)

pf_tv, modelo_tv = treinar_polinomial(Xtv_n, ytv, melhor_grau)
r2_teste, rmse_teste = avaliar(pf_tv, modelo_tv, Xtest_n2, ytest)
print("Teste - R²:", round(r2_teste, 4), "- RMSE:", round(rmse_teste, 1), "kWh")
```
**O que faz:** com o grau já escolhido, a validação deixa de ser precisa como conjunto à parte e junta-se ao treino (`pd.concat`, slide 2.2) para o modelo ter mais dados. O teste é usado aqui **pela primeira e única vez**.
**✅ Deves ver:** `Teste - R²: 0.8804 - RMSE: 54.4 kWh`
**📝 Para o Markdown:** um R² de 0.88 quer dizer que o modelo explica 88% da variação do consumo. Em média, a previsão erra cerca de 54 kWh.

### Passo 7.2: Gráfico do real contra o previsto
```python
yprev = modelo_tv.predict(pf_tv.transform(Xtest_n2))

plt.plot(ytest, yprev, ".b", markersize=2)
plt.plot([ytest.min(), ytest.max()], [ytest.min(), ytest.max()], "r-")
plt.xlabel("Consumo real (kWh)")
plt.ylabel("Consumo previsto (kWh)")
plt.title("Real vs previsto (teste)")
plt.show()
```
**✅ Deves ver:** os pontos azuis encostados à linha vermelha. Quanto mais encostados, melhor.

---

## Nível 8: Importância das variáveis (obrigatório)

### Passo 8.1: Retirar uma variável de cada vez
```python
pf, modelo = treinar_polinomial(Xtrain_n, ytrain, melhor_grau)
r2_todas = avaliar(pf, modelo, Xval_n, yval)[0]
print("R² com todas as variáveis:", round(r2_todas, 4))

perdas = {}
for i, coluna in enumerate(X.columns):
    Xtr_sem = np.delete(Xtrain_n, i, axis=1)
    Xval_sem = np.delete(Xval_n, i, axis=1)
    pf_sem, modelo_sem = treinar_polinomial(Xtr_sem, ytrain, melhor_grau)
    r2_sem = avaliar(pf_sem, modelo_sem, Xval_sem, yval)[0]
    perdas[coluna] = r2_todas - r2_sem
    print(coluna, "-> perda de R²:", round(perdas[coluna], 4))
```
**O que faz** (é exatamente o que o enunciado pede):
1. Em cada volta, o `np.delete(..., i, axis=1)` cria uma **cópia** sem a coluna `i`, e os dados originais ficam iguais.
2. Volta a **treinar** o modelo sem essa variável.
3. Volta a **avaliar** e guarda `perda = R² com todas − R² sem esta`.
4. Na volta seguinte parte outra vez do `Xtrain_n` completo, por isso a variável retirada é "reposta" automaticamente.

Usa-se a **validação** e não o teste, porque o teste está reservado para a avaliação final.
**✅ Deves ver:** temperatura ≈ 0.32, aquecimento ≈ 0.30 e água quente ≈ 0.12. As restantes ficam abaixo de 0.03, e a `idade_habitacao` dá cerca de **-0.001** (negativa).
Demora cerca de 30 segundos.

### Passo 8.2: Gráfico da importância relativa
```python
importancia = pd.Series(perdas).clip(lower=0)
importancia = (importancia / importancia.sum() * 100).sort_values()

plt.figure(figsize=(8, 5))
plt.barh(importancia.index, importancia.values)
plt.xlabel("Importância relativa (%)")
plt.title("Importância relativa das variáveis")
plt.show()
```
**O que faz:** converte as perdas em percentagens do total, para se compararem mais facilmente. As perdas negativas passam a 0 (`clip`), porque uma variável que piora o modelo não tem importância.
**✅ Deves ver:** barras horizontais, com a temperatura e o aquecimento em cima, cada uma com cerca de 35–37%.
**📝 Para o Markdown:**
- Em dias frios, as casas com aquecimento elétrico gastam muito, por isso a temperatura e o aquecimento dominam.
- A água quente elétrica é o terceiro fator.
- A `idade_habitacao` não tem importância: retirá-la até melhora ligeiramente o modelo.

### Passo 8.3 (opcional): Vale a pena tirar a `idade_habitacao`?
```python
i = list(X.columns).index("idade_habitacao")
pf_s, modelo_s = treinar_polinomial(np.delete(Xtrain_n, i, axis=1), ytrain, melhor_grau)
r2_sem_idade = avaliar(pf_s, modelo_s, np.delete(Xval_n, i, axis=1), yval)[0]

print("R² validação com todas :", round(r2_todas, 4))
print("R² validação sem idade :", round(r2_sem_idade, 4))
```
**✅ Deves ver:** um R² ligeiramente maior sem a idade (cerca de +0.001). A diferença é pequena. Podes decidir tirá-la (modelo mais simples) ou mantê-la (a diferença é desprezável). As duas opções são válidas, desde que a justifiques.
O resto do guia **mantém** todas as variáveis. Se quiseres tirá-la, avisa e ajusto os passos 9.1 e 9.2.

---

## Nível 9: Modelo final e previsões

### Passo 9.1: Treinar o modelo final com os 70000 dados
```python
substitutos_total = valores_substitutos(X)
X_total = X.fillna(substitutos_total)

scaler_final = StandardScaler()
scaler_final.fit(X_total)
X_total_n = scaler_final.transform(X_total)

pf_final, modelo_final = treinar_polinomial(X_total_n, y, melhor_grau)
```
**O que faz:** a avaliação está feita, por isso o modelo final aproveita **todos** os dados. As medianas, as modas e o scaler são recalculados com os 70000 registos.

### Passo 9.2: Prever o `just_features.csv`
```python
novas = pd.read_csv("just_features.csv", sep=";")
print(novas.shape)

novas = novas.drop(columns="id")
novas = marcar_invalidos(novas)
novas = novas[X.columns]
novas = novas.fillna(substitutos_total)
novas_n = scaler_final.transform(novas)

previsoes = modelo_final.predict(pf_final.transform(novas_n))
previsoes = np.clip(previsoes, 0, None)
print("Mínimo:", previsoes.min(), "Máximo:", previsoes.max())
```
**O que faz:** aplica **exatamente** o mesmo tratamento: tirar o `id`, marcar os inválidos, preencher com os valores do dataset e normalizar com o scaler do dataset. Não se apaga nenhuma linha. O `np.clip` garante que não há consumos negativos.
**✅ Deves ver:** `(30000, 11)`, um mínimo à volta de 96 e um máximo à volta de 1600–1900.

### Passo 9.3: Gravar o CSV
```python
resultado = pd.DataFrame({"consumo_kwh": np.round(previsoes, 1)})
resultado.to_csv("consumos_estimados.csv", sep=";", index=False)

print(resultado.shape)
resultado.head()
```
**✅ Deves ver:** `(30000, 1)` e os primeiros valores `200.5`, `394.1` e `216.0`.

### Passo 9.4: Verificação final do ficheiro
```python
verificar = pd.read_csv("consumos_estimados.csv", sep=";")
print("Linhas:", len(verificar))
print("Colunas:", list(verificar.columns))
print("NaN:", verificar.isnull().sum().sum())
print("Negativos:", (verificar.consumo_kwh < 0).sum())
```
**✅ Deves ver:** `Linhas: 30000`, `Colunas: ['consumo_kwh']`, `NaN: 0` e `Negativos: 0`.

---

## Nível 10: Entrega

1. **Restart Kernel → Run All.** Confirma que corre sem erros e que os gráficos aparecem.
2. **Markdown:** usa as notas 📝 deste guia para escrever, por cima de cada bloco de código, uma célula de texto com:
   - o que o bloco faz e porquê;
   - o que o resultado mostra.
   Começa por um título e uma introdução (o objetivo e as fases do processo KDD do slide 3.1) e acaba com uma conclusão.
3. **Anonimato:** nada de nomes ou números de aluno no notebook nem no CSV.
4. **`autores.txt`:** uma linha por aluno, no formato `número Primeiro Último`:
   ```
   12345 Nome Apelido
   67890 Nome Apelido
   ```
5. **Renomear:** o notebook tem de se chamar `solucao.ipynb`.
6. **Submeter** três anexos separados (`solucao.ipynb`, `consumos_estimados.csv`, `autores.txt`), enviados **só por um** dos elementos do grupo.

---

## 🎤 Treino para a defesa oral

Tenta responder sem olhar. As respostas estão nas notas 📝 e nas explicações "O que faz".

1. Porque é que este problema é de **regressão** e não de classificação?
2. O que é o R²? E o RMSE? Em que unidades está o RMSE?
3. Porque é que os valores para preencher os NaN e o scaler são calculados só com o treino?
4. Porque é que não se apagaram as linhas com valores inválidos?
5. Porque é que se mantiveram os outliers do consumo?
6. O que é overfitting? Onde aparece no gráfico do passo 6.7?
7. Porque é que a regressão polinomial usa a classe `LinearRegression`?
8. Porque é que o KNN precisa de normalização e a árvore não?
9. Como é que se calculou a importância das variáveis? Porque é que não se usou o `feature_importances_`?
10. Qual é a variável mais importante e porquê, explicado como se fosse a alguém sem formação técnica?
11. Porque é que o R² no teste (0.880) ficou um pouco acima do da validação (0.871)? (Pista: com quantos dados foi treinado o modelo avaliado no teste?)
