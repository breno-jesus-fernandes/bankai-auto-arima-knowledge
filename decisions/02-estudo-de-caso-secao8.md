# Decisão 02 — Estudo de Caso da Seção 8 com Orçamento Igual (Etapa 4)

> **Data:** `22/12/2026`  
> **Melhoria atendida:** `[MELHORIA SOBRE A PROPOSTA ORIGINAL — Furo #16]`  
> **Artefatos brutos:** `bankai-auto-arima-benchmark/verification/case-study-etapa4-local/` (`pilot_results.json`, `candidate_a_rolling_origin.csv`, `candidate_b_hierarchy.csv`, `summary.md`, `figure_section8_case_study.pdf`).

---

## 1. Resultado do Piloto Decisório (Candidato A vs Candidato B)

Executamos ambos os desenhos sob **orçamento computacional idêntico** (Apple M1, 8 núcleos):

1. **Candidato A — Origem Móvel + Estabilidade de MCS (`M3 Monthly`, $N=200$, $h=6$):**
   - `statsforecast` ($K=1$ origem): `31,57 s` vs `bankai` ($K=10$ origens móveis): `26,43 s` (`1,19×` mais rápido mesmo avaliando `10×` mais origens).
   - **Porém, impacto decisório fraco:** como o `AutoARIMA` domina com folga os baselines simples (`SeasonalNaive`, `Drift`, etc., `MASE 0,557`), até $K=1$ acerta o modelo vencedor em `100%` das origens com estabilidade Jaccard `1,000` do MCS. **Descartado como caso principal** (evitando o risco de uma Seção 8 vazia).

2. **Candidato B — Estimação Direta + Reconciliação Hierárquica Completa (`TourismLarge`, 555 nós, 8 níveis, $h=12$) — VENCEDOR:**
   - Sob orçamento computacional **inferior** (`bankai` ajustando **todos os 555 nós** em **`15,13 s`** contra `statsforecast` ajustando **apenas os 35 nós agregados superiores** em **`24,51 s`** — `bankai` ainda sobra `38%` de orçamento!):
   - **Erro global (`Overall MASE`, 555 nós):**
     - `sf Top-Down` (35 nós agregados + proporções históricas): **`1,0396`**
     - `bankai All-555 Bottom-Up`: **`0,8974`** (**`-13,7%`** de redução de erro!)
     - `bankai All-555 MinT (WLS-struct)`: **`0,9410`** (**`-9,5%`** de redução de erro!)
   - **Erro nos níveis intermediários e base (`Bottom`, 304 nós):**
     - `Bottom (304)`: `bankai Bottom-Up` = **`0,8971`** vs `sf Top-Down` = `0,9896` (**`-9,3%`**).
     - `Country/State (7)`: `MinT (WLS)` = **`0,8981`** vs `sf Top-Down` = `1,2622` (**`-28,8%`**).
     - `Country/State/Zone (27)`: `MinT (WLS)` = **`0,8855`** vs `sf Top-Down` = `1,1884` (**`-25,5%`**).
     - `Country/Purpose (4)`: `MinT (WLS)` = **`0,8976`** vs `sf Top-Down` = `1,6364` (**`-45,1%`**).

---

## 2. Decisão para a Seção 8 do Manuscrito

**Vencedor oficial: Candidato B (Reconciliação Hierárquica Completa sob Orçamento Computacional Igual).**
- A parte local em **`TourismLarge` (555 nós)** já entrega resultado substantivo forte, figura vetorial (`figure_section8_case_study.pdf`) e tabela por nível prontas para a Seção 8.
- Quando a conta AWS estiver disponível (`[TODO — requer conta AWS]`), replicaremos o mesmo desenho exato na hierarquia completa da **`M5` (42.840 nós em 12 níveis)** para escalar o argumento em 2 ordens de grandeza no manuscrito final.
