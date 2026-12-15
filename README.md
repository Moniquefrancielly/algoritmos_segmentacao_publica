# Segmentação de consumidores com aprendizado não supervisionado

Identificação de perfis de consumidores no comércio eletrônico a partir de dados transacionais (Online Retail II), comparando os algoritmos **K-Means** e **DBSCAN** sobre variáveis **RFM** (Recência, Frequência e Valor Monetário).

Este repositório contém a parte de **implementação e análise computacional** do artigo: limpeza dos dados, construção do RFM, normalização, agrupamento, métricas de avaliação, estabilidade, perfis dos grupos e análise de robustez.

📄 **Artigo (IEEE):** pasta [`artigo/`](artigo/) · 🗒️ **Registro dos procedimentos:** [`registro.md`](registro.md)

---

## Pergunta de pesquisa

Como diferentes algoritmos de aprendizado não supervisionado identificam e diferenciam perfis de comportamento de consumo a partir de dados transacionais do comércio eletrônico?

---

## Principais resultados

- O **K-Means** com k = 4 gerou quatro perfis interpretáveis (alto valor, ativos recentes, em risco e inativos), estáveis à inicialização (ARI 0,995) e à reamostragem dos clientes (ARI 0,961 ± 0,034), e moderadamente estáveis a mudanças nas variáveis (ARI de 0,36 a 0,71). Os índices internos favoreceram k = 2, e a escolha de k = 4 foi uma decisão dos autores, motivada pela interpretabilidade.
- O **DBSCAN** separou os clientes de compra única e isolou **66 clientes de valor muito elevado** como ruído, mas não dividiu a base ativa. Seu resultado é muito sensível ao `eps` e pouco sensível ao `min_samples`.
- Os dois algoritmos concordam pouco (ARI 0,150): enxergam estruturas diferentes. Neste estudo, o K-Means foi mais útil para segmentar a base, e o DBSCAN, para detectar clientes atípicos.

![Projeção em PCA dos grupos do K-Means (esquerda) e do DBSCAN (direita)](outputs/figures/clusters_pca.png)

*Projeção dos 5.878 clientes em duas componentes principais (PCA). À esquerda, os quatro grupos do K-Means (k = 4); à direita, os grupos do DBSCAN, onde `-1` marca o ruído. As cores não correspondem entre os dois painéis: cada painel usa a sua própria legenda.*

Observações sobre a figura:

- No **K-Means**, os quatro grupos aparecem como regiões vizinhas de uma única nuvem contínua, sem vazios nítidos entre elas, o que combina com os valores modestos de Silhouette.
- No **DBSCAN**, há uma massa principal (grupo 0), um grupo à esquerda (grupo 1, compra única) e os pontos de ruído (`-1`) espalhados nas bordas externas da nuvem, onde estão os clientes de valores extremos.
- A projeção reduz três variáveis a duas e serve **apenas à visualização**: os algoritmos rodam nas três dimensões, e a projeção pode ocultar separações.

> **Aviso:** os nomes dos perfis (como "alto valor" ou "em risco") são interpretações dos autores a partir das medianas, não categorias produzidas pelos algoritmos. A escolha de k = 4 foi decisão dos autores (o Silhouette indicou k = 2), e os grupos não são nitidamente separados.

### Métricas

| Algoritmo | Nº grupos | Ruído (%) | Silhouette | Davies-Bouldin | Calinski-Harabasz |
|---|---|---|---|---|---|
| K-Means (k = 4) | 4 | 0,0 | 0,365 | 0,930 | 5.061,7 |
| K-Means (k = 2) | 2 | 0,0 | 0,438 | 0,874 | 6.188,3 |
| DBSCAN | 2 | 1,12 | 0,279 | 1,008 | 2.904,3 |

Para o DBSCAN, as métricas consideram apenas os pontos que não são ruído. O K-Means com k = 2 tem o mesmo número de grupos do DBSCAN e é a comparação mais equilibrada. Valores de Silhouette, Davies-Bouldin e Calinski-Harabasz tendem a favorecer valores pequenos de k.

<details>
<summary><b>Perfis dos grupos (medianas)</b></summary>

#### K-Means (k = 4)

| Grupo | Clientes | Recência (dias) | Frequência | Monetary (£) | Interpretação |
|---|---|---|---|---|---|
| 0 | 1.188 | 16,5 | 13 | 5.126,8 | Alto valor / fiéis |
| 3 | 1.251 | 24 | 3 | 743,2 | Ativos recentes, valor moderado |
| 2 | 1.465 | 185 | 5 | 1.509,0 | Em risco |
| 1 | 1.974 | 404 | 1 | 283,6 | Inativos / compra única |

#### DBSCAN

| Grupo | Clientes | Recência (dias) | Frequência | Monetary (£) | Interpretação |
|---|---|---|---|---|---|
| -1 (ruído) | 66 | 23 | 35 | 35.008,2 | Outliers de altíssimo valor |
| 0 | 4.196 | 60 | 5 | 1.376,3 | Base principal, sem diferenciação interna |
| 1 | 1.616 | 388 | 1 | 231,8 | Compra única / inativos |

#### K-Means (k = 2)

| Grupo | Clientes | Recência (dias) | Frequência | Monetary (£) | Interpretação |
|---|---|---|---|---|---|
| 0 | 2.352 (40,0%) | 24 | 8 | 2.871,5 | Clientes mais engajados |
| 1 | 3.526 (60,0%) | 295,5 | 2 | 418,1 | Clientes menos engajados |

A partição com k = 4 não é uma simples subdivisão da de k = 2: os grupos 0 (alto valor) e 1 (inativos) de k = 4 estão contidos integralmente em cada metade de k = 2, mas os grupos intermediários (2 e 3) distribuem-se entre as duas.

Os rótulos de interpretação são leituras dos autores com base nas medianas, não saídas dos algoritmos.

</details>

<details>
<summary><b>Escolha de k</b></summary>

Resultados do K-Means para k de 2 a 8 (`outputs/tables/escolha_k_completa.csv`). O ARI de reamostragem compara a partição obtida com todos os clientes com as obtidas em 20 subamostras de 80%.

| k | Inércia | Silhouette | Davies-Bouldin | Calinski-Harabasz | ARI reamostragem |
|---|---|---|---|---|---|
| 2 | 8.588,8 | 0,438 | 0,874 | 6.188,3 | 0,972 ± 0,018 |
| 3 | 6.352,0 | 0,348 | 1,036 | 5.217,5 | 0,954 ± 0,026 |
| 4 | 4.918,6 | 0,365 | 0,930 | 5.061,7 | 0,961 ± 0,034 |
| 5 | 4.097,8 | 0,342 | 0,951 | 4.850,1 | 0,926 ± 0,051 |
| 6 | 3.553,0 | 0,334 | 0,962 | 4.654,4 | 0,876 ± 0,040 |
| 7 | 3.184,8 | 0,305 | 0,979 | 4.439,3 | 0,784 ± 0,138 |
| 8 | 2.891,6 | 0,297 | 0,988 | 4.275,4 | 0,829 ± 0,125 |

A inércia decresce de forma gradual, sem cotovelo nítido. A estabilidade é semelhante para k = 2, 3 e 4 e tende a diminuir a partir de k = 5. Entre k ≥ 3, k = 4 tem o maior Silhouette e o menor Davies-Bouldin, mas por margens pequenas. Os resultados sugerem que os dados RFM não apresentam um número natural de grupos.

</details>

<details>
<summary><b>Estabilidade, concordância e robustez</b></summary>

- **K-Means entre sementes:** ARI = 0,995 ± 0,002 (10 sementes, comparadas à execução base).
- **K-Means por reamostragem de clientes (k = 4):** ARI = 0,961 ± 0,034 (20 subamostras de 80%).
- **K-Means × DBSCAN:** ARI = 0,150 (baixa concordância; os algoritmos capturam estruturas diferentes).
- **DBSCAN e `min_samples`** (eps = 0,5): de 4 a 12, manteve-se a solução de 2 grupos, com 1,00% a 1,55% de ruído e Silhouette entre 0,278 e 0,279.

**DBSCAN e `eps`** (min_samples = 6, `outputs/tables/sensibilidade.csv`):

| eps | Grupos | Ruído (%) | Silhouette |
|---|---|---|---|
| 0,2 | 20 | 12,04 | −0,019 |
| 0,3 | 6 | 4,29 | 0,023 |
| 0,4 | 2 | 1,96 | 0,279 |
| 0,5 | 2 | 1,12 | 0,279 |
| 0,6 | 1 | 0,70 | indefinido |

**K-Means (k = 4) ao trocar o conjunto de variáveis** (`outputs/tables/robustez_variaveis.csv`), ARI em relação ao RFM base:

| Variáveis | ARI |
|---|---|
| RF (sem Monetary) | 0,604 |
| RM (sem Frequency) | 0,706 |
| FM (sem Recency) | 0,356 |
| RFM + ticket médio | 0,430 |
| RFM + produtos distintos | 0,686 |

A omissão da Recência foi a que mais alterou os grupos, o que sugere que essa variável é a principal responsável pela separação dos perfis (hipótese, não testada diretamente). O ticket médio é função de variáveis já presentes, então o ARI menor reflete mudança de pesos, não informação nova. A tabela de sensibilidade a k e eps descreve como as métricas variam, mas não mede, por si só, se as partições se mantêm.

</details>

---

## Dataset

- **Online Retail II**, do UCI Machine Learning Repository
- Link: https://archive.ics.uci.edu/dataset/502/online+retail+ii
- Licença: [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/legalcode)
- Transações de uma empresa britânica de e-commerce, de 01/12/2009 a 09/12/2011
- Aproximadamente 1,07 milhão de registros, cada um representando um produto em uma fatura
- Alterações feitas por nós: remoção de registros sem cliente, cancelamentos e valores inválidos; agregação por cliente (Recência, Frequência e Valor Monetário); transformação `log1p` e padronização. Os arquivos em `data/processed/` são resultado dessas alterações.

> O dataset **não está no repositório** (é pesado). Baixe-o e salve como `data/raw/online_retail_II.xlsx`.

---

<details>
<summary><b>Estrutura do repositório</b></summary>

```
.
├── artigo/                       # artigo (IEEE) em PDF
├── data/
│   ├── raw/                      # online_retail_II.xlsx (baixar da UCI, não versionado)
│   └── processed/                # dados intermediários e resultados dos grupos
│       ├── limpo.csv             # dados limpos (não versionado)
│       ├── rfm.csv               # tabela RFM por cliente
│       ├── X.npy                 # matriz normalizada (não versionada)
│       └── rfm_clusters.csv      # RFM + rótulos de K-Means e DBSCAN
├── outputs/
│   ├── figures/                  # gráficos (PNG)
│   └── tables/                   # tabelas de métricas e perfis (CSV)
├── src/
│   ├── 01_limpeza.py
│   ├── 02_rfm.py
│   ├── 03_clustering.py
│   ├── 04_avaliacao.py
│   ├── 05_robustez.py
│   ├── 06_k2.py
│   └── 07_escolha_k.py
├── registro.md                   # registro de procedimentos e parâmetros executados
├── requirements.txt
├── .gitignore
├── CITATION.cff
├── LICENSE
└── README.md
```

</details>

<details>
<summary><b>O que faz cada script</b></summary>

| Script | Função resumida | Entrada | Saída |
|---|---|---|---|
| `01_limpeza.py` | Lê as duas abas do Excel, remove registros sem cliente, cancelamentos e quantidades/preços inválidos, cria `TotalPrice` | `data/raw/online_retail_II.xlsx` | `data/processed/limpo.csv` |
| `02_rfm.py` | Calcula Recência, Frequência e Valor Monetário por cliente | `limpo.csv` | `data/processed/rfm.csv` |
| `03_clustering.py` | Aplica `log1p` + `StandardScaler`, escolhe k (cotovelo e Silhouette), executa K-Means e DBSCAN | `rfm.csv` | `X.npy`, `rfm_clusters.csv`, `kmeans_escolha_k.csv`, 2 figuras |
| `04_avaliacao.py` | Calcula métricas, estabilidade, concordância entre algoritmos, perfis dos grupos e gráficos | `rfm_clusters.csv`, `X.npy` | tabelas e figuras finais |
| `05_robustez.py` | Testa a sensibilidade do DBSCAN ao `min_samples` e a estabilidade do K-Means (k = 4) ao trocar as variáveis (ARI) | `rfm_clusters.csv`, `limpo.csv`, `X.npy` | `robustez_min_samples.csv`, `robustez_variaveis.csv` |
| `06_k2.py` | Calcula o perfil (medianas) do K-Means com k = 2 e o cruzamento com os grupos de k = 4 | `rfm_clusters.csv`, `X.npy` | impressão no terminal |
| `07_escolha_k.py` | Calcula, para k de 2 a 8, as métricas internas e a estabilidade por reamostragem (20 subamostras de 80%, ARI) | `X.npy` | `escolha_k_completa.csv` |

#### Definição das variáveis RFM

- **Recency:** dias entre a data de referência (10/12/2011, um dia após a última transação) e a última compra do cliente
- **Frequency:** número de faturas distintas do cliente
- **Monetary:** soma de `Quantity × UnitPrice` do cliente

</details>

<details>
<summary><b>Como rodar</b></summary>

#### 1. Pré-requisitos

- Python 3.10 ou superior (desenvolvido com Python 3.14)
- Git

#### 2. Clonar e preparar o ambiente

```bash
git clone https://github.com/Moniquefrancielly/algoritmos_segmentacao_publica.git
cd algoritmos_segmentacao_publica

python -m venv .venv
```

Ativar o ambiente virtual:

```bash
# Windows (PowerShell)
.venv\Scripts\activate

# Linux / macOS
source .venv/bin/activate
```

Instalar as dependências:

```bash
pip install -r requirements.txt
```

#### 3. Baixar o dataset

1. Acesse https://archive.ics.uci.edu/dataset/502/online+retail+ii e clique em **Download**
2. Extraia o `.zip`
3. Coloque `online_retail_II.xlsx` em `data/raw/`

#### 4. Criar as pastas de saída

Os scripts não criam pastas sozinhos. Se elas não existirem, crie antes de rodar.

```powershell
# Windows (PowerShell)
mkdir data\raw, data\processed, outputs\figures, outputs\tables
```

```bash
# Linux / macOS
mkdir -p data/raw data/processed outputs/figures outputs/tables
```

#### 5. Executar os scripts, em ordem

Rode **um de cada vez**, esperando terminar. Cada um depende de arquivos gerados pelos anteriores.

```bash
python src/01_limpeza.py
python src/02_rfm.py
python src/03_clustering.py
python src/04_avaliacao.py
python src/05_robustez.py
python src/06_k2.py
python src/07_escolha_k.py
```

#### O que esperar ao rodar

**`01_limpeza.py`** (leva de 30 s a alguns minutos, a leitura do Excel é lenta)

```
Registros brutos: 1067371
Sem cliente removidos: 243007
Cancelamentos removidos: 18744
Qtd/preço inválidos: 71
Registros finais: 805549 | Clientes: 5878
```

**`02_rfm.py`** imprime estatísticas descritivas (`count`, `mean`, `min`, `max`...) de Recency, Frequency e Monetary, com 5.878 clientes.

**`03_clustering.py`**

```
k pelo Silhouette: 2
 k  Silhouette
 2      0.4381
 3      0.3478
 4      0.3653
 5      0.3421
 6      0.3336
 7      0.3052
 8      0.2970
 9      0.2913
10      0.2918
k usado nos perfis: 4
percentil 80: 0.196
percentil 90: 0.262
percentil 95: 0.344
percentil 97: 0.422
percentil 99: 0.663
DBSCAN
 0    4196
 1    1616
-1      66
```

(`-1` indica ruído no DBSCAN.)

**`04_avaliacao.py`** imprime a tabela de métricas, o ARI de estabilidade do K-Means (≈ 0,995 ± 0,002), o ARI entre K-Means e DBSCAN (≈ 0,150) e os perfis dos grupos. Pode aparecer um `Pandas4Warning` sobre MultiIndex; é apenas um alerta de versão e não afeta os resultados.

**`05_robustez.py`** imprime duas tabelas: a sensibilidade do DBSCAN ao `min_samples` (sempre 2 grupos, de 4 a 12) e o ARI do K-Means ao trocar as variáveis (a linha do RFM base deve dar 1,000).

**`06_k2.py`** imprime o perfil dos dois grupos de k = 2 (2.352 e 3.526 clientes) e a tabela cruzada com os quatro grupos de k = 4.

**`07_escolha_k.py`** imprime a tabela de escolha de k e a salva em `outputs/tables/escolha_k_completa.csv`.

> Os resultados devem coincidir com os acima, pois as sementes aleatórias são fixas (`random_state=42`). Versões diferentes das bibliotecas podem causar diferenças na última casa decimal.

</details>

<details>
<summary><b>Arquivos gerados</b></summary>

#### Tabelas (`outputs/tables/`)

| Arquivo | Conteúdo |
|---|---|
| `kmeans_escolha_k.csv` | Inércia e Silhouette do K-Means para k de 2 a 10 |
| `metricas.csv` | Nº de grupos, % de ruído, Silhouette, Davies-Bouldin e Calinski-Harabasz de cada algoritmo |
| `sensibilidade.csv` | Métricas do K-Means variando k (2 a 8) e do DBSCAN variando eps (0,2 a 0,6) |
| `perfil_KMeans.csv` | Média e mediana de R, F e M, e tamanho de cada grupo do K-Means |
| `perfil_DBSCAN.csv` | Idem, para o DBSCAN (inclui o grupo de ruído `-1`) |
| `robustez_min_samples.csv` | Sensibilidade do DBSCAN ao `min_samples` (4 a 12, com eps = 0,5) |
| `robustez_variaveis.csv` | ARI do K-Means (k = 4) ao trocar o conjunto de variáveis |
| `escolha_k_completa.csv` | Inércia, Silhouette, Davies-Bouldin, Calinski-Harabasz e ARI de reamostragem (média e desvio-padrão) para k de 2 a 8 |

#### Figuras (`outputs/figures/`)

| Arquivo | Conteúdo |
|---|---|
| `kmeans_escolha_k.png` | Método do cotovelo e Silhouette por k |
| `dbscan_kdistance.png` | Gráfico k-distance, usado para escolher o `eps` |
| `clusters_pca.png` | Grupos de K-Means e DBSCAN projetados em 2 dimensões (PCA) |
| `boxplot_rfm_kmeans.png` | Distribuição de R, F e M (em log) por grupo do K-Means |

</details>

<details>
<summary><b>Parâmetros utilizados</b></summary>

| Item | Valor |
|---|---|
| Transformação | `log1p` seguida de `StandardScaler` |
| Semente aleatória | 42 |
| K-Means | `n_init=10`; k testado de 2 a 10; **k adotado = 4** |
| DBSCAN | `eps=0.5`, `min_samples=6`, distância euclidiana |
| Estabilidade a sementes | ARI entre execuções do K-Means com sementes de 1 a 10 |
| Estabilidade a reamostragem | 20 subamostras de 80% dos clientes, para k de 2 a 8 |
| Robustez | `min_samples` de 4 a 12; subconjuntos RF, RM, FM e RFM com ticket médio ou produtos |

**Sobre a escolha de k:** o Silhouette indica k = 2 (0,438), mas adotou-se k = 4 pela interpretabilidade dos perfis (Silhouette 0,365). Essa é uma decisão dos autores, documentada no `registro.md`. Para trocar o k, edite a linha `k_final = 4` em `src/03_clustering.py` e rode novamente os scripts 03 e 04.

**Sobre o eps:** o valor 0,5 foi escolhido a partir do gráfico k-distance e dos percentis da distância ao 6º vizinho. Ele corresponde a cerca de 1,1% de ruído. O `min_samples = 6` segue a regra prática de 2 × número de dimensões (2 × 3 variáveis).

</details>

<details>
<summary><b>Solução de problemas</b></summary>

| Erro | Causa | Solução |
|---|---|---|
| `FileNotFoundError` em `online_retail_II.xlsx` | Dataset não está em `data/raw/` | Baixar e salvar com o nome exato |
| `OSError: Cannot save file into a non-existent directory` | Pastas de saída não existem | Executar os comandos `mkdir` do passo 4 |
| `ModuleNotFoundError` | Ambiente virtual inativo ou dependências não instaladas | Ativar o `.venv` e rodar `pip install -r requirements.txt` |
| `Microsoft Visual C++ 14.0 or greater is required` ao instalar | Versão do Python muito nova, sem pacotes prontos para alguma dependência | Usar Python 3.12 ou 3.13, ou instalar só o essencial: `pip install pandas numpy scikit-learn matplotlib seaborn openpyxl` |
| Script 02 em diante falha por falta de arquivo | Scripts rodados fora de ordem | Rodar na ordem 01 a 07 |

Execute sempre os comandos a partir da **raiz do repositório**, pois os caminhos nos scripts são relativos a ela.

</details>

---

## Reprodutibilidade

Para validar do zero: apague `data/processed/` e `outputs/`, recrie as pastas e rode os sete scripts em ordem. Os números devem coincidir com os deste README e do `registro.md`.

## Tecnologias

Python, Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn e OpenPyXL.

## Documentação complementar

O arquivo [`registro.md`](registro.md) detalha todos os procedimentos e parâmetros efetivamente executados, e serve de base para a seção de metodologia do artigo.

---

## Autores

Monique Francielly da Silva Santos e Eduardo da Silva Duarte, UNIMA Afya, Ciência da Computação.

## Licenças

- **Código** (`src/`): [MIT](LICENSE)
- **Artigo** (`artigo/`): [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **Dados originais** (Online Retail II): CC BY 4.0, ver a seção Dataset

## Como citar

Use o botão **"Cite this repository"** (lado direito da página), gerado a partir do arquivo [`CITATION.cff`](CITATION.cff).