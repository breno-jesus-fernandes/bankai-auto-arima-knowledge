# Decisão 01 — Posicionamento Científico Pós-Ablação (Etapa 3.3)

> **Data:** `22/12/2026`  
> **Base empírica:** Paridade de ordem fixa (`26.288` ajustes em M1, M3, M4, Tourism e VN1), Auditoria Tripla (`R 4.6.1 / forecast 9.1.0` × `statsforecast 2.1.1` × `bankai 0.2.0a7+6d15e20`), Smoke completo em `M3 Monthly` (1.428 séries) e Ablação Fatorial + Fronteira de Pareto em `M3 Quarterly` (756 séries, 42 trials isolados).  
> **Melhorias atendidas:** `[MELHORIA SOBRE A PROPOSTA ORIGINAL — Furos #01, #02, #04, #05, #13]`

---

## 1. Os Dois Números Separados para o Resumo e a Introdução (Furo #01)

Em vez de um número único de capa ("~10× pelo núcleo nativo"), o manuscrito reportará **sempre dois regimes separados com transparência total**:

1. **Regime A — Igualdade Algorítmica Estrita (`approximation = False`, MLE exato em todo candidato, `nmodels = 94`):**
   - **Decomposição em `M3 Quarterly` (756 séries, ARM64 local):**
     - **Fator Runtime puro (1 core vs 1 core):** `bankai_exact` (`8,69 s`) é **`9,85×`** mais rápido que `sf_exact` (`85,60 s`) e **`6,72×`** mais rápido que `r_exact` (`58,38 s`).
     - **Fator Paralelismo (`1 → 8` cores):** Rayon em processo único escala `3,92×` mantendo RAM plana (`102,4 → 105,4 MiB`), contra `3,19×` do `multiprocessing` Python (RAM `231 → 1.916 MiB`) e `3,34×` do `mclapply` R (RAM `558 → 2.254 MiB`), elevando o speedup estrito em 8 cores para **`12,11×` vs `sf_exact`** e **`7,89×` vs `r_exact`**.
   - **Sazonalidade mensal (`M3 Monthly`, 1.428 séries, `m = 12`, 4 cores):**
     - `bankai_exact` (`122,0 s`) é **`1,99×`** mais rápido que `sf_exact` (`242,7 s`) e **`5,63×`** mais rápido que `r_exact` (`686,4 s`), com `MASE 0,8669` vs `0,8677` do R (`Hodges–Lehmann = 0,0000`, Wilcoxon TOST `p = 1,18e-98`) e **único motor Python/Rust mantido no MCS junto com o R** (`bankai_exact` `p = 1,000`, `r_exact` `p = 0,858`, `sf_exact` eliminado `p = 0,068`).
   - **Memória física (`PSS`):** no container Linux (`TourismSmall` 2–4 workers), a soma de RSS sobreconta em `2,4×–3,44×` no `statsforecast`, e mesmo em `PSS` real o `bankai` mantém vantagem estrutural por rodar em processo único sem replicar interpretadores (`20×+` esperado em 32 cores na Etapa 6).

2. **Regime B — Ganho Combinado com Triagem CSS + Refit MLE Top-3 (`approximation = True` vs default `False` do wrapper Python):**
   - Em `M3 Quarterly` (4 cores): `bankai_approx` (`1,47 s`, `MASE 1,1912`) entrega **`2,21×`** de ganho algorítmico adicional sobre `bankai_exact` (`3,26 s`, `MASE 1,1910`, `ΔMASE = +0,0002`), somando **`22,6×` vs `sf_exact`** (`33,33 s`, `MASE 1,1913`). Em contraste, `sf_approx` degrada `MASE` em `+0,0438` (`1,2351`) por refazer MLE apenas no vencedor único do CSS.
   - Em `M3 Monthly` (4 cores): `bankai_approx` (`33,9 s`, `MASE 0,8813`) entrega **`7,15×` vs `sf_exact`** (`242,7 s`) e **`20,2×` vs `r_exact`** (`686,4 s`), além de bater `sf_approx` em **`2,54×` no tempo** e **`-0,0184` em `MASE`** (`0,8813` vs `0,8997`).
   - **Fronteira de Pareto (`nmodels ∈ {10, 20, 40, 60, 94}`):** `bankai` domina estritamente toda a fronteira — `bankai_exact (nmodels=94)` é mais rápido que `sf_approx (nmodels=10)` e `r_approx (nmodels=10)`.

---

## 2. Nova Narrativa Científica da Seção 6 (Auditoria Tripla — Furos #02, #09, #10 e Item 3.1c)

A auditoria tripla contra **R 4.6.1 (`forecast 9.1.0`)** consolidou uma contribuição substantiva de primeira linha para o IJF:

1. **Paridade numérica do estimador (`bankai` vs R):** em `M1 + M3` (`10.908` ajustes de ordem fixa) e `Tourism + M4 + VN1` (`15.380` ajustes), `bankai` reproduz o `forecast::Arima` com mediana de `|Δ log L| = 1,18e-05` (`ML`) a `1,68e-05` (`CSS-ML`), **86,7%–89,8% dentro de `1e-3`** em M1/M3 e **0 falhas** contra 104 do R e 79 do `statsforecast`.
2. **Alinhamento de diferenciação (`d` e `D`):** após corrigir a guarda `n <= 2*m` em `nsdiffs` (`6d15e20`, item `3.1b`), o `bankai` atinge **100,0% de concordância com o R em `ndiffs` nas 7 bases (689/689 séries)** e **100,0% em `nsdiffs` em `TourismSmall` (89/89)**, superando o `statsforecast` em concordância de ordem completa em **6/7 bases** (ex.: `96,0%` vs `85,0%` em `M3 Yearly`, `86,5%` vs `71,9%` em `TourismSmall`).
3. **Causa-raiz provada da divergência do `statsforecast` (item `3.1c`):**
   - **Bug crítico de mutação in-place (`statsforecast/arima.py`):** `armafn` passa `mod["Pn"]` por referência ao kernel C++ `_arima.arima_like`, que sobrescreve `Pn` in-place; na chamada seguinte, `upARIMA` restaura apenas o bloco estacionário `Pn[:r, :r]`, deixando o bloco difuso `Pn[r:, r:]` (originalmente `kappa = 1e6`) zerado (`~1e-23`)!
   - Isso explica simultaneamente: (i) **`status = 2` do `scipy.optimize.minimize(BFGS)` em 92%–100% dos ajustes com `d + D >= 1`** e estagnação em zero no modo `ML` puro (descontinuidade artificial entre `f(x0)` e `f(x0 + eps)`), e (ii) **inflação espúria de `+0,50` em `log L` por `d=1` e `+14..20` em `D=1, m=52`** nas séries intermitentes da `VN1` (`nu` passa indevidamente de `n - d - sD` para `n`).
   - Somam-se os dois bugs já confirmados em `M3 Yearly` (`Y49`, `Y168`): `ndiffs` cortando `diff[1:]` na linha 1348 (reduzindo concordância com o R para `95%` em `M3 Yearly`) e `maInvert` com condição invertida na linha 276.

---

## 3. Decisão de Congelamento para o Pré-Registro (`PREREGISTRATION.md`)

Os números da ablação confirmam que a margem de equivalência **`±0,02` em `MASE`** (para comparações `exact` vs `exact`) e **`±0,05` em `MASE`** (para comparações `approx` vs `exact`, mantendo `±0,05` como teto universal conservador) é estatisticamente justa e cientificamente defensável, combinada com o protocolo escalonado de repetições (`5 reps` para `< 5 min`; `3 reps` com timeout de 4h para multi-hora) gravado em `PREREGISTRATION.md` antes da Etapa 6.
