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
│   └── processed/            # Base agregada por trechos de 2 km (trechos_rn_2km.csv)
├── rn_road_clustering.ipynb  # Notebook principal (coleta, preparação, agregação espacial e EDA inicial)
├── Projeto_Final_-_Aprendizado_No-Supervisionado_-_2026.2.pdf
└── README.md
```

## Como Executar

1. Crie/ative um ambiente Python (ou abra `rn_road_clustering.ipynb` no Google Colab).
2. Instale as dependências principais:
   ```bash
   pip install pandas numpy scikit-learn matplotlib seaborn gdown beautifulsoup4 requests jupyter
   ```
3. Execute todas as células de `rn_road_clustering.ipynb` em ordem. Caso os arquivos em `data/raw/` não estejam presentes, o notebook realiza o download automático a partir dos links oficiais da PRF.

## Próximas Etapas

- Pré-processamento numérico (tratamento de assimetria e padronização)
- Redução de dimensionalidade (PCA e UMAP/t-SNE)
- Comparação de algoritmos de clustering de famílias diferentes (ex.: K-Means, DBSCAN/HDBSCAN, Hierárquico/GMM)
- Avaliação de métricas internas, sensibilidade a hiperparâmetros/sementes e interpretação dos agrupamentos e ruídos
