---
marp: true
paginate: true
lang: pt-BR
---

<style>
:root {
  --ink: #102A43;
  --body: #486581;
  --muted: #9FB3C8;
  --accent: #C2410C;
  --panel: #F2F5F8;
  --rule: #DCE4EC;
}

section {
  font-family: "Segoe UI", "Helvetica Neue", Arial, sans-serif;
  font-size: 23px;
  color: var(--body);
  background: #fff;
  padding: 46px 64px 54px 64px;
  position: relative;
}
section::after {
  color: var(--muted);
  font-size: 14px;
  right: 36px;
  bottom: 26px;
}

/* ---- título ---- */
h2 {
  margin: 0 0 28px 0;
  font-size: 32px;
  line-height: 1.15;
  font-weight: 600;
  color: var(--ink);
}
h2::before {
  content: "";
  display: block;
  width: 46px;
  height: 3px;
  background: var(--accent);
  margin-bottom: 14px;
}

/* ---- área de conteúdo ---- */
.body > * + * { margin-top: 20px; }

ul { margin: 0; padding-left: 22px; }
li { margin: 12px 0; line-height: 1.4; }
strong { color: var(--ink); font-weight: 600; }
code {
  background: var(--panel);
  color: var(--ink);
  padding: 1px 6px;
  border-radius: 3px;
  font-size: 0.87em;
}
img { display: block; margin: 0 auto; }

/* ---- capa e encerramento ---- */
section.dark { background: var(--ink); overflow: hidden; }
section.dark::after { color: #41607F; }

/* malha do RN sangrando pela borda */
.art {
  position: absolute;
  width: 668px;
  top: 50%;
  right: 16px;
  transform: translateY(-50%);
}
.art.esq { right: auto; left: 16px; }

.capa {
  position: absolute;
  top: 0; bottom: 0;
  left: 64px;
  width: 498px;
  display: flex;
  flex-direction: column;
  justify-content: center;
  z-index: 2;
}
.capa.dir { left: auto; right: 64px; }
.capa .tag {
  color: var(--accent);
  font-size: 16px;
  letter-spacing: 0.17em;
  text-transform: uppercase;
  font-weight: 600;
}
.capa .tag::after {
  content: "";
  display: block;
  width: 40px;
  height: 3px;
  background: var(--accent);
  margin-top: 14px;
}
.capa .regua {
  width: 40px;
  height: 3px;
  background: var(--accent);
}
.capa .regua + h1 { margin-top: 22px; }
.capa h1 {
  font-size: 41px;
  line-height: 1.17;
  color: #fff;
  margin: 24px 0 0 0;
  font-weight: 600;
  letter-spacing: -0.01em;
}
.capa .sub {
  color: #A8C0D6;
  font-size: 21px;
  line-height: 1.45;
  margin-top: 18px;
}
/* encerramento: titulo grande */
/* encerramento: blocos proximos uns dos outros */
.capa.fim .regua { width: 58px; height: 4px; }
.capa.fim h1 {
  font-size: 86px;
  line-height: 1;
  letter-spacing: -0.025em;
  margin-top: -2px;
}
.capa.fim .sub { font-size: 30px; margin-top: -12px; }
.capa.fim .meta {
  margin-top: 34px;
  padding-top: 0;
  border-top: none;
}
.capa .meta {
  color: #7B99B8;
  font-size: 17px;
  margin-top: 40px;
  padding-top: 22px;
  border-top: 1px solid #27455F;
  line-height: 1.75;
}
.capa .meta b { color: #C8DAEA; font-weight: 600; }

/* ---- grids ---- */
.two { display: grid; grid-template-columns: 1fr 1fr; gap: 34px; align-items: center; }
.g32 { display: grid; grid-template-columns: 3fr 2fr; gap: 34px; align-items: center; }
.g23 { display: grid; grid-template-columns: 2fr 3fr; gap: 34px; align-items: center; }

/* ---- números em destaque ---- */
.stats { display: flex; gap: 20px; }
.stat {
  flex: 1;
  background: var(--panel);
  border-top: 3px solid var(--accent);
  padding: 28px 24px;
}
.stat b {
  display: block;
  font-size: 46px;
  color: var(--ink);
  font-weight: 600;
  line-height: 1.05;
}
.stat span { display: block; font-size: 18px; color: var(--body); margin-top: 7px; }

/* ---- cartões ---- */
.cards { display: grid; grid-template-columns: repeat(4, 1fr); gap: 16px; }
.card { background: var(--panel); padding: 22px 20px; }
.card b { display: block; color: var(--ink); font-size: 20px; margin-bottom: 8px; }
.card span { font-size: 17px; line-height: 1.32; display: block; }

/* ---- linha de conclusão ---- */
.nota {
  border-left: 3px solid var(--accent);
  padding: 6px 0 6px 18px;
  color: var(--ink);
  font-size: 22px;
  line-height: 1.4;
}
.legenda { font-size: 15px; color: var(--muted); text-align: center; margin-top: 8px; }

/* ---- citação da pergunta ---- */
.pergunta {
  font-size: 30px;
  line-height: 1.34;
  color: var(--ink);
  font-weight: 300;
}

table { border-collapse: collapse; width: 100%; font-size: 19px; }
th {
  text-align: left;
  color: var(--ink);
  font-weight: 600;
  padding: 11px 10px;
  border-bottom: 2px solid var(--rule);
}
td { padding: 10px 10px; border-bottom: 1px solid #EDF1F5; }
</style>

<!-- _class: dark -->
<!-- _paginate: false -->

<img class="art" src="img/malha_rn.png" />

<div class="capa">

<div class="tag">Projeto Final · 2026.2</div>

# Agrupamento de trechos rodoviários federais no RN

<div class="sub">510 trechos de 2 km, a partir de 11.294 ocorrências da PRF entre 2019 e 2026.</div>

<div class="meta">

<b>Aprendizado Não-Supervisionado</b> · 2026.2
Heittor Vinicius da Costa Silva
Glenio Chaves Queiroz Filho
Newton Fernando Ruck Neto
Vinicius de Azevedo Ferreira

</div>

</div>

---

## A pergunta

<div class="body">

<div class="pergunta">

Os trechos das rodovias federais do RN formam **grupos distintos** segundo gravidade, horário, clima e características da via?

</div>

- O dataset **não tem rótulos**: não existe classificação oficial de trecho.
- Precisamos descobrir se os perfis existem e **quão separados** eles são.

<div class="nota">

"Os dados não têm a estrutura esperada" também é uma resposta — se as métricas sustentarem.

</div>

</div>

---

## Os dados

<div class="body">

<div class="stats">
<div class="stat"><b>535.025</b><span>ocorrências no Brasil</span></div>
<div class="stat"><b>11.294</b><span>ocorrências no RN</span></div>
<div class="stat"><b>8 anos</b><span>2019 a 2026</span></div>
</div>

<ul>
<li>Dados Abertos da PRF — boletins agrupados por ocorrência.</li>
<li>Download automático a partir dos links oficiais.</li>
</ul>

</div>

---

## A unidade é o trecho, não o acidente

<div class="body">
<div class="g23">
<div>

- Segmentos de **2 km**, chave `(uf, br, km_inicio)`
- Mínimo de **3 ocorrências** por trecho
- Resultado: **510 trechos**

<div class="nota">

Com 1 ou 2 registros, qualquer percentual vira 0% ou 100%.

</div>

</div>
<div>

![width:520px](img/c14_1.png)

</div>
</div>
</div>

---

## 12 features por trecho

<style scoped>
table { display: table; }
</style>

<div class="body">

<div class="two">
<div>

| Feature | O que mede no trecho |
|---|---|
| `n_ocorrencias` | Ocorrências de 2019 a 2026 |
| `pct_noite` | % de noite ou ao anoitecer |
| `pct_fim_semana` | % no sábado ou domingo |
| `pct_chuva` | % com chuva ou garoa |
| `pct_curva` | % em curva |
| `pct_pista_simples` | % em pista simples |

</div>
<div>

| Feature | O que mede no trecho |
|---|---|
| `pct_fatal` | % com ao menos um morto |
| `pct_grave_ou_fatal` | % com morto ou ferido grave |
| `media_mortos` | Média de mortos por ocorrência |
| `media_feridos` | Média de feridos por ocorrência |
| `media_veiculos` | Média de veículos por ocorrência |
| `media_pessoas` | Média de pessoas por ocorrência |

</div>
</div>

<div class="nota">

`br`, município e coordenadas ficam fora do ajuste — só voltam na interpretação.

</div>

</div>

---

## Pré-processamento

<div class="body">
<div class="g23">
<div>

**1. Correlação**
Só um par redundante: `pct_fatal` × `media_mortos` (r = 0,91).

**2. Assimetria**
`log1p` em 7 features. Máxima: **5,30 → 1,80**.

**3. Padronização**
`StandardScaler` → `X_scaled` (510 × 12).

</div>
<div>

![width:560px](img/c29_1.png)

</div>
</div>

<div class="nota">

A mesma representação para todos os algoritmos comparados.

</div>

</div>

---

## PCA: a dimensionalidade é alta

<div class="body">

<div class="two">
<div>

![width:640px](img/c32_1.png)

</div>
<div>

- **PC1 + PC2 = 39,7%** da variância
- **7 componentes** para chegar a 80%
- Sem cotovelo no scree plot

</div>
</div>

<div class="stats">
<div class="stat"><b>PC1</b><span>gravidade × volume</span></div>
<div class="stat"><b>PC2</b><span>porte da ocorrência</span></div>
<div class="stat"><b>&lt; 0,20</b><span>cargas do perfil temporal</span></div>
</div>

</div>

---

## UMAP: blocos que não são estáveis

<div class="body">
<div class="g32">
<div>

![width:620px](img/c37_1.png)

</div>
<div>

- O PCA mostra nuvem contínua. O UMAP mostra blocos.
- O número de blocos **muda** com `n_neighbors`.
- Só o contraste por **volume** se mantém.

<div class="nota">

Usado apenas para visualizar — nunca como entrada do clustering.

</div>

</div>
</div>
</div>

---

## Quatro famílias, uma representação

<div class="body">

<div class="cards">
<div class="card"><b>Centroides</b><span>K-Means, k de 2 a 10</span></div>
<div class="card"><b>Hierárquico</b><span>ward, complete, average, single</span></div>
<div class="card"><b>Probabilístico</b><span>GMM: spherical, tied, diag, full</span></div>
<div class="card"><b>Densidade</b><span>DBSCAN e HDBSCAN</span></div>
</div>

<div class="stats">
<div class="stat"><b>Silhouette ↑</b><span>coesão contra separação</span></div>
<div class="stat"><b>Davies-Bouldin ↓</b><span>dispersão sobre distância</span></div>
<div class="stat"><b>DBCV ↑</b><span>densidade, penaliza ruído</span></div>
</div>

</div>

---

## Resultado da comparação

<div class="body">

| Família | Modelo | Clusters | Ruído | Silhouette | Davies-Bouldin | DBCV |
|---|---|---:|---:|---:|---:|---:|
| Centroides | `K-Means (k=3)` | 3 | 0,0% | **0,1708** | **1,9141** | −0,4483 |
| Probabilístico | `GMM tied (k=3)` | 3 | 0,0% | 0,1682 | 1,9471 | −0,4231 |
| Hierárquico | `Ward (k=3)` | 3 | 0,0% | 0,1598 | 1,9954 | −0,4334 |
| Densidade (raio fixo) | `DBSCAN (1.8, 8)` | 5 | 60,4% | 0,1793 | **1,3313** | −0,0074 |
| Densidade (variável) | `HDBSCAN (15, 3)` | 4 | **63,9%** | **0,2089** | 1,5587 | **+0,0331** |

<div class="nota">

Silhouette de 0,17: os grupos existem, mas não são bem separados.

</div>

</div>

---

## As famílias concordam entre si

<div class="body">
<div class="g23">
<div>

- `K-Means`, `Ward` e `GMM`: **ARI de 0,60 a 0,70**
- `k = 3` não depende de um só método
- `single` e `average` sofrem *chaining*
- GMM `diag` e `full` colapsam nos zeros

</div>
<div>

![width:470px](img/ari.png)

</div>
</div>
</div>

---

## Sensibilidade

<div class="body">

<div class="stats">
<div class="stat"><b>1,00</b><span>ARI em 30 sementes<br>(k = 3, n_init = 10)</span></div>
<div class="stat"><b>0,51–0,61</b><span>ARI com k ≥ 4<br>e n_init = 1</span></div>
<div class="stat"><b>0,93</b><span>ARI entre 12D e PCA-7<br>(mesma partição)</span></div>
</div>

<ul>
<li><code>k = 3</code> é estável; a partir de <code>k = 4</code> o algoritmo passa a cair em mínimos locais.</li>
<li>Reduzir para 7 componentes não melhora o Silhouette (0,168 contra 0,171).</li>
</ul>

</div>

---

## Os três perfis

<div class="body top">

![width:1000px](img/c60_1.png)

<ul>
<li><strong>C0 — Pista simples letal</strong> (205): baixo volume, <strong>29,7% fatais</strong>.</li>
<li><strong>C1 — Urbano/duplicado</strong> (98): <strong>78,9 ocorrências</strong> por 2 km, 4,8% fatais.</li>
<li><strong>C2 — Pista simples não fatal</strong> (207): mais curvas, <strong>1,85% fatais</strong>.</li>
</ul>

</div>

---

## No mapa do RN

<div class="body">
<div class="two">
<div>

![width:560px](img/mapa_kmeans.png)

</div>
<div>

- **C1** desenha a Grande Natal e o anel de Mossoró.
- **C0** e **C2** se alternam nos corredores rurais.

**Não é um grupo por BR:**

- `BR-101` → 61,3% em C1
- `BR-405` → 71,7% em C0
- `BR-427` → 75,7% em C2

<div class="nota">

Os grupos refletem o tipo de via, não a rodovia em si.

</div>

</div>
</div>
</div>

---

## Ruído e casos atípicos

<div class="body">

<div class="stats">
<div class="stat"><b>63,9%</b><span>dos trechos fora<br>dos núcleos densos</span></div>
<div class="stat"><b>47,1%</b><span>das ocorrências fatais<br>estão nesse ruído</span></div>
<div class="stat"><b>25</b><span>trechos atípicos,<br>todos com ≤ 8 ocorrências</span></div>
</div>

<ul>
<li>O ruído é a <strong>cauda de baixo volume</strong>: 90,1% dos trechos com 3 ocorrências, 2,1% dos com 50 ou mais.</li>
<li>Exigindo <code>n ≥ 6</code>, o melhor <code>k</code> passa de 3 para 2.</li>
</ul>

</div>

---

## Limitações

<div class="body">

- **Estrutura contínua** — Silhouette 0,17; `k = 3` e `k = 2` diferem em 0,002.
- **Pequeno denominador** — 198 trechos têm 5 ou menos ocorrências.
- **Sem exposição** — não há fluxo de tráfego para normalizar o volume.
- **Sazonalidade rasa** — só `pct_noite` e `pct_fim_semana`.
- **Unidade fixa** — 2 km corta concentrações em fronteiras arbitrárias.
- **Sem verdade-terreno** — `BR` e município não são rótulos de risco.

</div>

---

## Conclusão

<div class="body">

<div class="pergunta">Resposta: <strong>em parte.</strong></div>

<ul>
<li>Não há grupos separados — há um <strong>gradiente contínuo em torno de três arquétipos</strong>.</li>
<li>O que diferencia é <strong>volume, tipo de pista e letalidade</strong>.</li>
<li><strong>Horário, fim de semana e clima quase não distinguem</strong> os perfis.</li>
<li>O contraste mais robusto é <strong>urbano/duplicado × pista simples rural</strong>.</li>
<li>Ruído e atípicos refletem <strong>poucos registros</strong>, não trechos mais perigosos.</li>
</ul>

</div>

---

<!-- _class: dark -->
<!-- _paginate: false -->

<img class="art esq" src="img/malha_rn.png" />

<div class="capa dir fim">

<div class="regua"></div>

# Obrigado

<div class="sub">Perguntas?</div>

<div class="meta">

github.com/NewtonRuck/rn-road-safety-clustering

</div>

</div>
