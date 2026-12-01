# Agrupamento de Trechos Rodoviários Federais no RN (PRF, 2019–2026)

Projeto Final da disciplina de **Aprendizado Não-Supervisionado (2026.2)**.

## Problema Investigado

Este projeto investiga **padrões de sinistralidade, perfil operacional e condições ambientais** nas rodovias federais (BRs) do **Rio Grande do Norte (RN)** entre **2019 e 2026**, utilizando técnicas de aprendizado não-supervisionado.

**Pergunta central:**
> Os trechos das rodovias federais do RN se organizam em grupos distintos segundo a gravidade dos acidentes, o horário/sazonalidade, as condições climáticas e as características da via (traçado e tipo de pista)?

## Dataset e Unidade de Análise

- **Fonte:** Dados Abertos da Polícia Rodoviária Federal (PRF) — *Boletins de Acidente de Trânsito (BAT) agrupados por ocorrência* (2019–2026): https://www.gov.br/prf/pt-br/acesso-a-informacao/dados-abertos/dados-abertos-da-prf
- **Volume bruto:** 535.025 ocorrências no Brasil (2019–2026), das quais **11.294 ocorrências** ocorreram no **RN**.
- **Agregação espacial:** Em vez de `1 linha = 1 acidente`, os registros foram agregados por segmentos espaciais de **2 km** (`(uf, br, km_inicio)`), mantendo trechos com pelo menos **3 ocorrências** no período.
- **Base processada (`data/processed/trechos_rn_2km.csv`):** **510 trechos** × **20 colunas**:
  - **8 colunas de metadados** (não entram no ajuste dos modelos): `trecho_id`, `uf`, `br`, `km_inicio`, `km_fim`, `municipio_predominante`, `lat_media`, `lon_media`.
  - **12 features numéricas contínuas**: `n_ocorrencias`, `pct_noite`, `pct_chuva`, `pct_curva`, `pct_pista_simples`, `pct_fim_semana`, `pct_fatal`, `pct_grave_ou_fatal`, `media_veiculos`, `media_pessoas`, `media_mortos`, `media_feridos`.

## Estrutura do Repositório

```text
├── data/
│   ├── raw/                  # Arquivos anuais originais da PRF (datatran2019.zip .. datatran2026.zip)
│   └── processed/
│       ├── trechos_rn_2km.csv                # Base agregada por trechos de 2 km (510 x 20)
│       ├── trechos_rn_2km_preprocessado.csv  # Features padronizadas + PCA (7 comp.) + UMAP 2D (510 x 29)
│       └── trechos_rn_2km_clusters.csv       # Base pré-processada + rótulos dos modelos de clustering (510 x 35)
├── rn_road_clustering.ipynb  # Notebook principal (coleta, preparação, EDA, pré-processamento, redução de dimensionalidade, clustering e interpretação)
├── Projeto_Final_-_Aprendizado_No-Supervisionado_-_2026.2.pdf
└── README.md
```

## Como Executar

1. Crie/ative um ambiente Python (ou abra `rn_road_clustering.ipynb` no Google Colab).
2. Instale as dependências principais:
   ```bash
   pip install pandas numpy scipy scikit-learn matplotlib seaborn umap-learn gdown beautifulsoup4 requests jupyter
   ```
3. Execute todas as células de `rn_road_clustering.ipynb` em ordem. Caso os arquivos em `data/raw/` não estejam presentes, o notebook realiza o download automático a partir dos links oficiais da PRF.

> As seções 8–9, 10 e 11 são autocontidas: elas leem diretamente os CSVs em `data/processed/` (`trechos_rn_2km.csv`,
> `trechos_rn_2km_preprocessado.csv` e `trechos_rn_2km_clusters.csv`), então é possível executá-las sem repetir o
> download e a agregação das seções 3 a 7.

## Pré-processamento e Representação dos Dados

As 12 features numéricas passam pelas seguintes etapas antes de qualquer agrupamento (seção 8 do notebook):

1. **Verificação de qualidade:** sem duplicatas, sem valores ausentes e sem features constantes. Único ponto
   de atenção registrado: 1 trecho com `br = 0` (rodovia não informada no boletim original).
2. **Análise de correlação:** a base tem pouca redundância. A exceção é o par `pct_fatal` × `media_mortos`
   (r = +0,91); as duas features foram mantidas, com a decisão documentada no notebook.
3. **Tratamento de assimetria:** `log1p` nas 7 features com assimetria positiva acima de 1. A assimetria
   máxima cai de **5,30 para 1,80**, e o número de features com `|assimetria| > 1` cai de 8 para 3.
4. **Padronização:** `StandardScaler` nas 12 features, gerando a matriz `X_scaled` (510 × 12) — a
   **representação comum** sobre a qual todos os algoritmos de clustering serão comparados.

Os metadados (`trecho_id`, `br`, `municipio_predominante`, coordenadas) nunca entram no ajuste dos modelos;
ficam reservados para a interpretação dos agrupamentos.

## Redução de Dimensionalidade — Resultados Parciais

A seção 9 aplica PCA (linear) e UMAP (não linear). Os resultados obtidos até aqui:

- **A dimensionalidade efetiva é alta.** O scree plot não tem "joelho": a variância decai gradualmente de
  24,4% (PC1) a 0,9% (PC12). **PC1 + PC2 explicam apenas 39,7%**, e são necessários **7 componentes para 80%**
  da variância. Por isso o espaço de 12 dimensões é mantido como representação principal, com a projeção de
  7 componentes guardada como alternativa.
- **Eixos interpretáveis:** PC1 (24,4%) é um eixo de **gravidade × volume**, opondo trechos de pista simples
  com poucos acidentes mas alta letalidade a trechos urbanos com muitos acidentes e baixa letalidade;
  PC2 (15,3%) é um eixo de **porte da ocorrência** (veículos e pessoas envolvidos).
- **O perfil temporal varia pouco:** `pct_noite` e `pct_fim_semana` têm cargas abaixo de 0,20 nos três
  primeiros componentes — primeiro indício contrário à hipótese de que horário/sazonalidade organize os grupos.
- **PCA e UMAP discordam:** o PCA 2D mostra uma nuvem contínua sem fronteiras, enquanto o UMAP mostra blocos
  separados. Como o número de blocos do UMAP **não é estável** entre `n_neighbors = 10, 15 e 30`, essa
  separação pode ser artefato do método. O único contraste consistente nas duas visões é o **volume de ocorrências**.

As projeções de UMAP/t-SNE são usadas **apenas para visualização**, nunca como entrada do clustering, porque
distorcem distâncias e densidades globais.

## Modelagem, Comparação de Famílias e Sensibilidade (Seção 10)

A seção 10 compara **quatro famílias distintas de algoritmos de clustering** sobre a mesma matriz padronizada `X_scaled` (510 × 12) — **K-Means**, **Hierárquico Aglomerativo** (`ward`, `complete`, `average`, `single`), **Gaussian Mixture Models — GMM** (`spherical`, `tied`, `diag`, `full`) e **baseados em densidade** (**DBSCAN** e **HDBSCAN**) — usando **Silhouette**, **Davies-Bouldin** e **DBCV** (*Density-Based Clustering Validation*, Moulavi et al., 2014):

| Família | Modelo Representativo | Nº Clusters | % Ruído | Silhouette* | Davies-Bouldin* | DBCV |
|---|---|---:|---:|---:|---:|---:|
| **Centroides** | `K-Means (k=3)` | 3 | 0,0% | **0,1708** | **1,9141** | −0,4483 |
| **Probabilístico** | `GMM tied (k=3)` | 3 | 0,0% | 0,1682 | 1,9471 | −0,4231 |
| **Hierárquico** | `Agglomerative Ward (k=3)` | 3 | 0,0% | 0,1598 | 1,9954 | −0,4334 |
| **Densidade (variável)** | `HDBSCAN (mcs=15, ms=3)` | 4 | **63,9%** | **0,2089** | **1,5587** | **+0,0331** |

*\*Nos métodos baseados em densidade, Silhouette e Davies-Bouldin são medidos sobre os pontos agrupados (`label != -1`), enquanto o DBCV avalia toda a base penalizando proporcionalmente o ruído.*

Principais achados metodológicos:

- **Estrutura contínua com polos densos:** o Silhouette modesto mesmo no melhor `k = 3` (`0,1708`) e os `63,9%` de pontos de transição/ruído no HDBSCAN (`DBCV = +0,0331`) confirmam a leitura do PCA da seção 9 — a malha forma um **gradiente contínuo em torno de arquétipos densos**, e não ilhas desconectadas como sugerido visualmente pelo UMAP.
- **Convergência entre famílias:** `K-Means (k=3)`, `Ward (k=3)` e `GMM tied (k=3)` convergem para a mesma estrutura macro (`ARI` entre `0,60` e `0,70`). Em contrapartida, ligações `single`/`average` sofrem *chaining* (`[509, 1]`) e GMMs irrestritos (`diag`/`full`) colapsam sobre features zero-inflacionadas.
- **Sensibilidade à semente e a hiperparâmetros:** em 30 sementes aleatórias do K-Means (e 20 do GMM), `k = 3` com `n_init = 10` atinge estabilidade perfeita (`ARI = 1,0000`), enquanto `k >= 4` oscila entre mínimos locais (`ARI` cai para `0,51–0,61` em `n_init = 1`).
- **Espaço completo (`12D`) vs. `PCA-7` (`84,8%` da variância):** ajustar o K-Means (`k = 3`) sobre `coords_pca_80` produz praticamente a mesma partição (`ARI = 0,928`) e o mesmo Silhouette avaliado em 12D (`0,1676` vs. `0,1708`), justificando manter `X_scaled` como representação principal.

As partições representativas são exportadas em `data/processed/trechos_rn_2km_clusters.csv`.

## Interpretação dos Agrupamentos e Validação Externa (Seção 11)

Somente após o ajuste dos modelos (etapa explicitamente identificada no notebook), os metadados retidos (`br`, `municipio_predominante`, coordenadas) e as projeções `UMAP 2D` são usados para interpretar os agrupamentos:

- **`C0 — Pista Simples de Alta Letalidade` (`205` trechos, `40,2%`):** baixo volume (média `6,84` ocorrências), `97,8%` em pista simples, mas **severidade extrema** (`29,7%` fatais, `56,6%` graves/fatais e `0,35` morto/ocorrência — 7× a taxa urbana).
- **`C1 — Corredores Urbanos/Duplicados de Alto Volume` (`98` trechos, `19,2%`):** predomínio de pista dupla/múltipla (`26,2%` pista simples), **média de `78,9` ocorrências por 2 km** (~10× os demais) e baixa letalidade relativa (`4,8%` fatais). No mapa do RN, desenha a **Grande Natal** e o **anel urbano/duplicado de Mossoró**.
- **`C2 — Pista Simples Não-Fatal` (`207` trechos, `40,6%`):** pista simples (`96,8%`), baixo volume (`8,90` ocorrências), maior proporção em curvas (`13,3%`) e letalidade quase nula (`1,85%` fatais, mediana `0%`).
- **Refinamento pelos 4 núcleos densos do `HDBSCAN`:** `Núcleo 0` (`34/34`) cai integralmente em `C2` (reta seca sem óbitos), `Núcleo 1` (`108` trechos) concentra o polo urbano (`70/98` de `C1`), e `Núcleos 2` (`27/27`, diurno) e `3` (`15/15`, **subperfil noturno hiper-letal**, com `58,1%` à noite e `30,1%` fatais) caem integralmente em `C0`. No nível global do `K-Means`, porém, `pct_noite` e `pct_fim_semana` pouco diferenciam os grupos (`|z| <= 0,23`).
- **Corredores vs. regime operacional:** os agrupamentos não correspondem a "um grupo por BR", mas refletem o padrão construtivo/urbano de cada corredor — **`BR-101`** tem `61,3%` em `C1`, **`BR-405`** lidera em letalidade com `71,7%` em `C0`, **`BR-427`** (Seridó) concentra `75,7%` em `C2`, e **`BR-304`** (bem como municípios extensos como Mossoró e Macaíba) divide-se entre perímetro urbano/duplicado (`C1`) e pista simples rural (`C0`/`C2`). A seção inclui ainda os trechos reais mais próximos de cada centroide como exemplos representativos.

## Próximas Etapas

- [x] Pré-processamento numérico (tratamento de assimetria e padronização) — seção 8
- [x] Redução de dimensionalidade (PCA e UMAP) — seção 9
- [x] Comparação de algoritmos de clustering de famílias diferentes (K-Means, Hierárquico, GMM, DBSCAN/HDBSCAN) — seção 10
- [x] Métricas internas (Silhouette, Davies-Bouldin, DBCV), sensibilidade a hiperparâmetros/sementes e teste em PCA-7 — seção 10
- [x] Interpretação dos agrupamentos, mapas espaciais, validação externa e exemplos representativos — seção 11
- [ ] Análise dos pontos de ruído e casos atípicos — seção 12
- [ ] Conclusões respondendo à pergunta central e limitações da análise — seção 13
- [ ] Slides da apresentação em PDF no repositório
