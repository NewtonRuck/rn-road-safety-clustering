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
│       └── trechos_rn_2km_preprocessado.csv  # Features padronizadas + PCA (7 comp.) + UMAP 2D (510 x 29)
├── rn_road_clustering.ipynb  # Notebook principal (coleta, preparação, EDA, pré-processamento e redução de dimensionalidade)
├── Projeto_Final_-_Aprendizado_No-Supervisionado_-_2026.2.pdf
└── README.md
```

## Como Executar

1. Crie/ative um ambiente Python (ou abra `rn_road_clustering.ipynb` no Google Colab).
2. Instale as dependências principais:
   ```bash
   pip install pandas numpy scikit-learn matplotlib seaborn umap-learn gdown beautifulsoup4 requests jupyter
   ```
3. Execute todas as células de `rn_road_clustering.ipynb` em ordem. Caso os arquivos em `data/raw/` não estejam presentes, o notebook realiza o download automático a partir dos links oficiais da PRF.

> As seções 8 e 9 são autocontidas: elas leem `data/processed/trechos_rn_2km.csv` diretamente, então é possível
> executá-las sem repetir o download e a agregação das seções 3 a 7.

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

## Próximas Etapas

- [x] Pré-processamento numérico (tratamento de assimetria e padronização) — seção 8
- [x] Redução de dimensionalidade (PCA e UMAP) — seção 9
- [ ] Comparação de algoritmos de clustering de famílias diferentes (ex.: K-Means, DBSCAN/HDBSCAN, Hierárquico/GMM)
- [ ] Métricas internas (silhouette, Davies-Bouldin, DBCV) e sensibilidade a hiperparâmetros/sementes
- [ ] Interpretação dos agrupamentos e análise dos pontos de ruído/atípicos
- [ ] Conclusões respondendo à pergunta central
- [ ] Slides da apresentação em PDF no repositório
