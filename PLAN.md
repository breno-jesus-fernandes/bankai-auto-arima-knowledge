# Plano Mestre Vivo — Ecossistema `bankai-auto-arima` (Biblioteca, Benchmark e Artigos)

> **Status Global:** `Em Execução` · **Última atualização:** `19/12/2026`  
> **Próxima Etapa Ativa:** **[Etapa 1 — Correções Algorítmicas, Determinismo e API de Ordem Fixa no Rust](#etapa-1--correções-algorítmicas-determinismo-e-api-de-ordem-fixa-no-rust)**  
> **Repositórios Coordenados:**
> - **Conhecimento (Bússola):** [`breno-jesus-fernandes/bankai-auto-arima-knowledge`](https://github.com/breno-jesus-fernandes/bankai-auto-arima-knowledge) *(privado)*
> - **Biblioteca:** [`breno-jesus-fernandes/bankai-auto-arima`](https://github.com/breno-jesus-fernandes/bankai-auto-arima)
> - **Benchmark:** [`breno-jesus-fernandes/bankai-auto-arima-benchmark`](https://github.com/breno-jesus-fernandes/bankai-auto-arima-benchmark)
> - **Artigo & Seminário:** [`brunolbcavalcante/Working_paper_ML_optimization`](https://github.com/brunolbcavalcante/Working_paper_ML_optimization)

---

## Como Usar e Evoluir Este Documento (Regras de Governança Viva)

1. **Fonte única de direção:** toda sessão de trabalho começa lendo a **Próxima Etapa Ativa** deste `PLAN.md` e avança apenas pelos itens pendentes (`- [ ]`), respeitando a ordem dos portões técnicos.
2. **Critério estrito de conclusão:** nenhum item ou etapa pode ser marcado como `[x]` sem registrar o link, hash de commit, tabela ou artefato exigido na seção **4. Evidência de que foi cumprida com sucesso**.
3. **Adaptação dinâmica a novas descobertas:** este plano **não é estático**. Sempre que um resultado empírico (ex.: paridade contra o R, resultado da ablação ou piloto do estudo de caso) alterar uma premissa, devemos:
   - Reorganizar imediatamente as etapas seguintes neste `PLAN.md`;
   - Registrar a mudança, a data e o motivo na tabela **[Registro Vivo de Mudanças de Premissas](#registro-vivo-de-mudanças-de-premissas)** ao final do arquivo.
4. **Escopo protegido (cortes da Análise Crítica):** ficam **fora do Paper 1** (adiados para pós-submissão) o painel brasileiro IPCA/SGS, o histórico contínuo de benchmark em páginas públicas, a submissão JOSS (horizonte 2027) e o Paper 2 sobre porte replicado por LLM.

---

## Visão Rápida das Etapas

| Etapa | Foco Principal | Repositório Alvo | Status |
| :--- | :--- | :--- | :---: |
| **[Etapa 0](#etapa-0--auditoria-red-team-e-benchmark-justo-nas-séries-leves)** | Auditoria Red-Team e benchmark justo inicial nas 8 bases leves (4.469 séries) | `bankai-auto-arima` + `knowledge` | `CONCLUÍDA` |
| **[Etapa 1](#etapa-1--correções-algorítmicas-determinismo-e-api-de-ordem-fixa-no-rust)** | Alinhamento canônico com o R, determinismo intra-série e API de ordem fixa no Rust | `bankai-auto-arima` | `PRÓXIMA` |
| **[Etapa 2](#etapa-2--motor-r-canônico-memória-física-pss-e-métricas-estatísticas-blindadas)** | Worker R `forecast::auto.arima`, medição física `PSS`/cgroup e testes `TOST`/`MCB`/`MSIS`/`MCS` | `bankai-auto-arima-benchmark` | `PENDENTE` |
| **[Etapa 3](#etapa-3--ablação-fatorial-paridade-contra-o-r-e-pré-registro-científico)** | Ablação fatorial, paridade de ordem fixa contra o R, definição da tese final e pré-registro | `bankai-auto-arima-benchmark` + `knowledge` | `PENDENTE` |
| **[Etapa 4](#etapa-4--piloto-e-execução-do-estudo-de-caso-com-orçamento-igual)** | Piloto decisório (Origem Móvel + MCS vs Hierarquia M5 42.840 nós) e estudo de caso | `bankai-auto-arima-benchmark` | `PENDENTE` |
| **[Etapa 5](#etapa-5--congelamento-da-release-estável-governança-mit-e-suíte-diferencial)** | Release estável única, proveniência clean-room MIT, suíte diferencial pública e auditoria Git | `bankai-auto-arima` | `PENDENTE` |
| **[Etapa 6](#etapa-6--campanha-definitiva-em-escala-2ª-arquitetura-arm-replicação-1-comando-e-doi)** | Campanha final AWS (AMD 32c + ARM64), casos de borda, exportador `.tex`/`.pdf` e DOI Zenodo | `bankai-auto-arima-benchmark` | `PENDENTE` |
| **[Etapa 7](#etapa-7--adaptação-e-redação-do-manuscrito-e-seminário-no-repositório-latex)** | Escrita na ordem estrita das tabelas às seções em `paper.tex` + slides `seminar.tex` | `Working_paper_ML_optimization` | `PENDENTE` |
| **[Etapa 8](#etapa-8--estratégia-double-blind-submissão-ao-ijf-e-artigos-derivados)** | Verificação double-blind Elsevier/arXiv, submissão principal ao IJF e derivado *Foresight* | `Working_paper_ML_optimization` + `knowledge` | `PENDENTE` |

---

## Etapa 0 — Auditoria Red-Team e Benchmark Justo nas Séries Leves
**Status:** `CONCLUÍDA` (18–19/12/2026) · **Repositórios:** `bankai-auto-arima` e `bankai-auto-arima-knowledge`

### 1. Atividade a ser cumprida
Eliminar a assimetria metodológica do benchmark local (`approximation` incompatível e aquecimento unilateral), rodar todas as 8 bases leves completas (`M1`, `M3` e `Tourism` = 4.469 séries) para diagnosticar a diferença real entre `bankai-auto-arima` e `statsforecast`, auditar criticamente o Esqueleto e o Plano inicial, e inaugurar o repositório privado de conhecimento.

### 2. Quais itens precisam ser feitos para alcançar
- [x] Parear explicitamente `approximation=False` (modo `EXACT`) e `approximation=True` (modo `APPROX`) nos dois motores em `benchmarks/bench_foresight_vs_statsforecast.py` e `benchmarks/ci_gate.py`, com teste TDD em `tests/test_fair_benchmark.py`.
- [x] Implementar aquecimento simétrico dos dois motores antes do cronômetro e reportar `MASE`, `sMAPE`, `WAPE`, `Bias%`, `VN1 Score` e vitórias/derrotas/empates série a série.
- [x] Rodar as 8 bases leves completas (4.469 séries no Apple M1 8 cores) nos modos `EXACT` e `APPROX` e inspecionar as séries mais divergentes.
- [x] Realizar auditoria *red-team* completa do Esqueleto e do Plano Estratégico, gerando PDF revisado e inicializando o repositório privado `bankai-auto-arima-knowledge`.

### 3. Quais itens do Esqueleto ela cumpre
- **Seção 6 (Equivalência de acurácia — diagnóstico preliminar):** explicou a origem do antigo sinal desfavorável em bases mensais (vinha da mistura `CSS` vs `MLE exato`) e descobriu 3 bugs de tradução no porte manual `statsforecast/arima.py` (`ndiffs` cortando `diff[1:]` na linha 1348, `maInvert` com condição invertida na linha 276 e `nsdiffs` bloqueando `len <= 2*m` na linha 1466).
- **Seção 7 (Ablação — prévia em ARM 8 cores) & Crítica #1 dos revisores (*"A baseline é injusta"*):** separou pela primeira vez o speedup puro de MLE exato do ganho adicional da triagem CSS.

### 4. Evidência de que foi cumprida com sucesso
- Commit [`a5b7961`](https://github.com/breno-jesus-fernandes/bankai-auto-arima/commit/a5b7961) na `main` do `bankai-auto-arima` com 31 testes Rust + 29 testes Python (99% de cobertura) + `cargo deny` aprovados.
- Tabelas completas de 4.469 séries documentadas em [`benchmarks/RESULTS.md`](https://github.com/breno-jesus-fernandes/bankai-auto-arima/blob/main/benchmarks/RESULTS.md) (`bankai` vencendo em `MASE` em 6/8 bases no modo `EXACT` e 6/8 + 1 empate no modo `APPROX`).
- Repositório privado [`bankai-auto-arima-knowledge`](https://github.com/breno-jesus-fernandes/bankai-auto-arima-knowledge) criado com `docs/Analise Critica Esqueleto e Plano Bankai AutoARIMA.pdf` (commit `d2d9cce`).

---

## Etapa 1 — Correções Algorítmicas, Determinismo e API de Ordem Fixa no Rust
**Status:** `PRÓXIMA` · **Repositório:** `bankai-auto-arima`

### 1. Atividade a ser cumprida
Resolver as 4 dívidas ocultas identificadas na auditoria do código Rust/PyO3 (`src/fast_arima.rs` e `src/lib.rs`) para que o algoritmo padrão do `bankai-auto-arima` seja 100% fiel à regra canônica de Hyndman & Khandakar (2008), invariante entre chamadas de série única e painel, e capaz de estimar modelos ARIMA de **ordem fixa** com inspeção completa de parâmetros e verossimilhança.

### 2. Quais itens precisam ser feitos para alcançar
- [ ] **TDD 1.1 — Alinhar heurística `approximation=None` ao R canônico:** alterar `src/fast_arima.rs:880` de `n > 150 || (m >= 12 && n >= 60)` para `n > 150 || m > 12` (igual ao `forecast::auto.arima`), atualizando docstring/README onde essa regra é descrita.
- [ ] **TDD 1.2 — Garantir invariância *first-improvement* entre série única e painel:** ajustar o ramo `parallel_candidates` em `src/fast_arima.rs:1075–1109` (ou o default de `AutoARIMA.fit`) para que, mesmo avaliando lotes em paralelo, a transição stepwise escolha o **primeiro vizinho na ordem canônica** que melhore `cur_score`, garantindo resultado bit-a-bit idêntico entre `AutoARIMA().fit(y, n_jobs=-1)` e `StatsForecast(n_jobs=-1).fit(df)`.
- [ ] **TDD 1.3 — Expor estimador público de ordem fixa (`ARIMA` / `fit_arima_fixed`) e metadados do ajuste:**
  - Adicionar em Rust e Python ajuste com ordem fixada `order=(p, d, q)` e `seasonal_order=(P, D, Q, m)`, controle explícito `include_mean` / `include_drift` e `method ∈ {"CSS-ML", "ML", "CSS"}` (incluindo o ramo `ML` puro partindo de `x0 = 0` sem pré-otimização CSS).
  - Expor em `FittedAutoArima` (e em método tabular de `FittedPanel`) os vetores `ar`, `ma`, `sar`, `sma`, `constant`, `has_constant`, `llf`, `sigma2`, `aic`, `aicc`, `bic` e `n_models_evaluated` (contador real de candidatos avaliados na busca).
- [ ] **TDD 1.4 — Auditar parametrização de `drift` e intervalos analíticos (`80%` e `95%`):** escrever testes comparando log-verossimilhança, previsão pontual e limites `lo-80/hi-80/lo-95/hi-95` em modelos `(1,1,1)+drift`, `(0,1,1)(0,1,1)[12]+drift` e `Box-Cox` (`blambda`, `biasadj`) contra valores de referência do R `forecast::Arima` / `forecast::forecast`.

### 3. Quais itens do Esqueleto ela cumpre
- **Seção 3 (Desenho do software):** elimina divergências acidentais não justificadas e instrumenta o contador de modelos para a Tabela de Divergências vs R e `statsforecast`.
- **Seção 6 & Tabela 2 (*"Estimador correto"* e *"Intervalos calibrados"*):** viabiliza o teste formal de paridade do estimador com ordens fixadas (`|Δ log L|` e `|Δ previsão|`) e valida a matemática dos intervalos de 80% e 95%.
- **Crítica #9 dos revisores (*"Código escrito por LLM: como sabem que está certo?"*):** entrega inspeção transparente de todos os parâmetros estimados e invariância determinística entre APIs.

### 4. Evidência de que foi cumprida com sucesso
- Novos testes unitários e de paridade em `tests/` e `src/` passando com `cargo test --locked`, `uv run --no-sync pytest -q --cov=bankai_auto_arima` (cobertura Python $\ge 95\%$) e `cargo deny`.
- Teste automatizado provando `0.0` de diferença máxima entre `AutoARIMA().fit(y, n_jobs=-1)` e `StatsForecast(n_jobs=-1).fit(df)` em painel de 50 séries sazonais.
- Teste automatizado de ordem fixa reproduzindo log-verossimilhança (`|Δ llf| < 1e-2`) e intervalos de 80%/95% contra valores tabulados do R `forecast::Arima`.
- Commit enviado à `main` do `bankai-auto-arima` registrado neste plano.

---

## Etapa 2 — Motor R Canônico, Memória Física (`PSS`) e Métricas Estatísticas Blindadas
**Status:** `PENDENTE` · **Repositório:** `bankai-auto-arima-benchmark`

### 1. Atividade a ser cumprida
Atualizar a infraestrutura do repositório `bankai-auto-arima-benchmark` para corrigir todas as vulnerabilidades metodológicas apontadas na crítica: inclusão justa do R `forecast::auto.arima`, pareamento explícito de `approximation` + warmup nos 3 motores, medição física real de memória no Linux (`PSS` / `cgroup`) e implementação rigorosa das métricas e testes estatísticos (`MASE`, `MSIS`, `TOST` robusto, `MCB` e `MCS`).

### 2. Quais itens precisam ser feitos para alcançar
- [ ] **2.1 — Integrar worker R canônico (`forecast::auto.arima`):**
  - Instalar R + pacote `forecast` no `Dockerfile` (`linux/amd64` e `linux/arm64`).
  - Implementar worker R mantendo **`stepwise = TRUE`** (nunca usar `auto.arima(..., parallel=TRUE)`, que desliga `stepwise`!) e paralelizando **no nível das séries** via `parallel::mclapply(..., mc.cores = threads)` com `OMP_NUM_THREADS=1` e `OPENBLAS_NUM_THREADS=1`.
  - Cronometrar tanto o tempo total quanto o tempo puro de ajuste/previsão (separando serialização/conversão de `DataFrame`), com warmup explícito dos **3 motores** (`bankai`, `statsforecast` e `R forecast`).
- [ ] **2.2 — Parear modos de aproximação e intervalos no runner:**
  - Suportar perfis explícitos de método: `bankai_exact`, `bankai_approx`, `bankai_auto`, `sf_exact`, `sf_approx`, `sf_auto`, `r_exact`, `r_approx`, `r_auto`, além de orçamento configurável `nmodels` e geração de intervalos `level=[80, 95]`.
- [ ] **2.3 — Corrigir medição de memória no Linux (`PSS` + `cgroup` + por processo):**
  - Substituir/complementar a soma bruta de `RSS` dos workers em `runner.py` pela soma do **PSS (`Proportional Set Size`)** lido de `/proc/[pid]/smaps_rollup` e pelo pico do container (`memory.peak` do cgroup v2), além de registrar o RSS do processo mestre e a média por worker filho.
- [ ] **2.4 — Implementar pacote completo de métricas e inferência estatística (Seção 6):**
  - **Pontual:** `MASE` (universal), mais métrica oficial por competição (`sMAPE`/`OWA` em M1/M3/M4/Tourism; `WAPE`/`WRMSSE` na M5; `VN1 Score = WAPE + |Bias%|` na VN1).
  - **Intervalar (80% e 95%):** cobertura empírica, largura média escalada e **MSIS (Mean Scaled Interval Score — Winkler escalado)**.
  - **Testes formais de comparação em painel:**
    1. **TOST pareado (Schuirmann, 1987)** sobre $\Delta\text{MASE}_s$ tanto paramétrico (com erro-padrão robusto) quanto não-paramétrico (**Hodges–Lehmann / Wilcoxon TOST** sobre a mediana pareada, imune a outliers curtos $I(2)$) — **proibindo TOST sobre `sMAPE` em bases intermitentes (M5 e VN1)**;
    2. **MCB (Multiple Comparisons with the Best — Koning et al., 2005)** baseado em ranks de Friedman/Nemenyi de `MASE` por série;
    3. **MCS (`bankai-fast-mcs`, Barde 2025 / Hansen et al. 2011)** com protocolo formalizado de reamostragem cross-sectional ($b=1$ / clusterizado por grupo, nunca block bootstrap dependente da ordem arbitrária de `unique_id`!) e temporal nas bases/janelas alinhadas.

### 3. Quais itens do Esqueleto ela cumpre
- **Seção 4 (Protocolo experimental):** processo isolado, aquecimento declarado dos 3 motores, métricas pontuais e intervalares completas.
- **Tabela 2 (*"Menos memória"*, *"Acurácia equivalente"*, *"Intervalos calibrados"*) & Críticas #1, #2, #4, #6 e #8 dos revisores:** inclui referência canônica R, elimina inflação de memória por contagem múltipla de páginas compartilhadas, adiciona intervalos 80%/95% com MSIS e corrige a econometria dos testes em painel.

### 4. Evidência de que foi cumprida com sucesso
- Suíte `pytest` do `bankai-auto-arima-benchmark` passando com testes unitários verificados para `PSS` parser, worker R, `MSIS`, `TOST` (paramétrico + Wilcoxon), `MCB` e `MCS`.
- Execução local/containerizada de `make smoke` rodando os 3 motores (`bankai`, `statsforecast`, `R forecast`) em uma base sazonal completa (`M1-Quarterly` ou `TourismSmall`) com JSONs válidos contendo `pss_peak_mib`, `msis_80`, `msis_95`, `tost_p_value` e `mcb_ranks`.

---

## Etapa 3 — Ablação Fatorial, Paridade contra o R e Pré-Registro Científico
**Status:** `PENDENTE` · **Repositórios:** `bankai-auto-arima-benchmark` e `bankai-auto-arima-knowledge`

### 1. Atividade a ser cumprida
Executar os dois experimentos fundacionais que **definem a narrativa científica do artigo antes de qualquer campanha gigante ou redação**: (1) a paridade de ordem fixa e auditoria das divergências contra o R canônico, e (2) a ablação fatorial decompondo o speedup em *runtime*, *paralelismo* e *algoritmo (triagem CSS + orçamento `nmodels`)* — seguidos do pré-registro formal das margens e hipóteses.

### 2. Quais itens precisam ser feitos para alcançar
- [ ] **3.1 — Experimento de Paridade de Ordem Fixa (`bankai` vs `R forecast::Arima` vs `statsforecast`):**
  - Rodar grade representativa de ordens fixadas `(p,d,q)(P,D,Q)_m` (com e sem constante/drift, `CSS-ML` e `ML`) em séries reais de M1, M3, M4, Tourism e VN1.
  - Medir distribuição de $|\Delta \log L|$, $|\Delta \text{AICc}|$, $|\Delta \hat{y}_{t+h}|$ e $|\Delta \text{IC}_{95\%}|$.
  - Confirmar empiricamente contra o R os 3 bugs identificados no `statsforecast` (`Y49`/`Y168` em `M3-Yearly`, `Y172` em `maInvert`, `vic-hol` em `TourismSmall`).
- [ ] **3.2 — Experimento de Ablação Fatorial e Fronteira de Pareto (Seção 7):**
  - Em subconjunto estratificado cobrindo todas as sazonalidades (`M3` completas + `M4 Monthly 5k` + `M5 1k` + `VN1 1k`):
    - **Fator Runtime (1 core vs 1 core, `approximation=False`):** `R` vs `statsforecast` (Numba) vs `bankai` (Rust).
    - **Fator Algoritmo (`approximation=False` vs `True` vs `Auto`):** medir ganho de tempo e impacto em `MASE`/`MSIS` nos 3 motores (isolando também o efeito do refit MLE top-3 do `bankai` vs top-1 do `statsforecast`).
    - **Fator Arquitetura Paralela (`1 → 32 cores`):** Rayon memória compartilhada zero-copy vs `multiprocessing` Python vs `mclapply` R.
    - **Fronteira de Pareto Tempo × `MASE`:** variando `nmodels ∈ {10, 20, 40, 60, 94}` com CSS ligado e desligado nos 3 motores.
- [ ] **3.3 — Decisão de Posicionamento e Pré-Registro Datado (`PREREGISTRATION.md`):**
  - Com os números da ablação em mãos, fixar em documento de decisão no `bankai-auto-arima-knowledge` o posicionamento exato do Título, Resumo e Seção 1.
  - Publicar e commitar com timestamp no `bankai-auto-arima-benchmark` o arquivo `PREREGISTRATION.md` travando: margens de equivalência $\Delta_{\text{TOST}}$ para `MASE` e métricas nativas, nível $\alpha = 0,05$, protocolo de repetições escalonadas (**5 repetições** para células com mediana $< 5\text{ min}$; **3 repetições** com timeout de 4h para células multi-hora) e regras de exclusão de runs $< 1\text{ s}$ das faixas de speedup.

### 3. Quais itens do Esqueleto ela cumpre
- **Seção 1 (Pendência: definir posicionamento depois da ablação), Seção 3 (Figura do fluxo e Tabela de divergências), Seção 6 (Paridade com ordens fixadas) e Seção 7 inteira (De onde vem o ganho — ablação).**
- **Tabela 2 (*"Estimador correto"* e *"Origem do ganho"*) & Ideia Adicional (*"Margens pré-registradas"* e *"Fronteira de Pareto"*).**

### 4. Evidência de que foi cumprida com sucesso
- CSVs e tabelas da Ablação Fatorial e da Paridade de Ordem Fixa salvos e auditados, mostrando a fração exata do speedup por fator (`runtime`, `paralelismo`, `CSS`).
- Nota de decisão `decisions/01-posicionamento-pos-ablacao.md` gravada no `bankai-auto-arima-knowledge` (e este `PLAN.md` reorganizado caso algum número mude premissas!).
- Arquivo `PREREGISTRATION.md` commitado no `bankai-auto-arima-benchmark` **com data anterior** aos timestamps dos JSONs da campanha definitiva da Etapa 6.

---

## Etapa 4 — Piloto e Execução do Estudo de Caso com Orçamento Igual
**Status:** `PENDENTE` · **Repositório:** `bankai-auto-arima-benchmark`

### 1. Atividade a ser cumprida
Garantir uma **Seção 8 forte e irrefutável para o IJF** (eliminando o risco do Esqueleto de *"reduzir a 1 parágrafo se não mudar"*): rodar um piloto rápido entre os dois desenhos candidatos, escolher aquele em que o ganho de velocidade/memória **comprovadamente altera a decisão ou acurácia de previsão sob orçamento fixo de máquina**, e executar o estudo de caso completo.

### 2. Quais itens precisam ser feitos para alcançar
- [ ] **4.1 — Piloto Decisório Rápido (máx. 2–3 horas de máquina):**
  - *Candidato A (Origem Móvel + Estabilidade de Seleção — Tashman, 2000):* sob o mesmo orçamento de tempo de parede $B$ (ex.: o tempo que `statsforecast` leva para rodar $K=1$ origem fixa em `M4 Monthly` e `VN1`), o `bankai` roda $K \in \{10, 12\}$ origens móveis; medir a redução na variância/instabilidade do conjunto vencedor do MCS (`bankai-fast-mcs`) ao avaliar em janela de teste independente.
  - *Candidato B (Hierarquia Completa M5 — 42.840 séries em 12 níveis):* sob orçamento fixo de tempo e RAM, comparar estimação direta + reconciliação bottom-up/MinT em todos os 42.840 nós com `bankai` contra o que cabe no mesmo orçamento com `statsforecast` (ex.: ajuste apenas nos níveis agregados + desagregação top-down por proporções históricas).
- [ ] **4.2 — Execução Completa do Caso Vencedor:**
  - Selecionar o candidato (ou combinação enxuta) com evidência empírica mais nítida, rodar com protocolo isolado e exportar tabela + figura prontas para a Seção 8.

### 3. Quais itens do Esqueleto ela cumpre
- **Seção 8 (Estudo de caso: o que o speedup compra), Tabela 2 (*"Utilidade prática"*) e Ideia Adicional (*"Reconciliação hierárquica na M5"*).**
- **Críticas #3 (*"É engenharia. Qual é a contribuição científica?"*) e #13 (*"ARIMA é método antigo. Por que importa?"*).**

### 4. Evidência de que foi cumprida com sucesso
- Registro do piloto em `decisions/02-estudo-de-caso-secao8.md` no `bankai-auto-arima-knowledge`.
- Artefatos brutos (CSVs/JSONs) e gráfico vetorial demonstrando ganho substantivo de estabilidade de seleção ou de acurácia hierárquica sob orçamento computacional idêntico.

---

## Etapa 5 — Congelamento da Release Estável, Governança MIT e Suíte Diferencial
**Status:** `PENDENTE` · **Repositório:** `bankai-auto-arima`

### 1. Atividade a ser cumprida
Com toda a matemática, defaults e paridade contra o R já validados nas Etapas 1–3 (sem risco de retrabalho!), promover o `bankai-auto-arima` de Alpha para **versão estável única**, blindar a proveniência *clean-room* MIT, empacotar a suíte diferencial pública e extrair os dados objetivos do processo de desenvolvimento para a Seção 9.

### 2. Quais itens precisam ser feitos para alcançar
- [ ] **5.1 — Proveniência Limpa e Documentação de Escopo:**
  - Criar `PROVENANCE.md` declarando explicitamente a implementação *clean-room* em Rust puro a partir da literatura matemática publicada — Hyndman & Khandakar (2008), Gardner, Harvey & Phillips (1980, AS 154) e Cleveland et al. (1990, STL) — e o uso de `statsforecast` (Apache-2.0) e saídas numéricas tabuladas exclusivamente como oráculo de teste diferencial (zero derivação de código GPL como R `forecast` ou `rustima`).
  - Documentar com precisão na API/docs o que é compatível com Nixtla `StatsForecast` e o que **não é suportado** nesta versão (ex.: regressores exógenos `X`/`X_df` no motor Rust).
- [ ] **5.2 — Maturidade Open-Source e Docs Hospedadas:**
  - Adicionar `CONTRIBUTING.md`, `CHANGELOG.md`, `CITATION.cff` e política de manutenção.
  - Publicar documentação limpa (GitHub Pages / MkDocs) com guia rápido, referência de API, fluxo do algoritmo e relatório verificável de cobertura Rust + Python.
- [ ] **5.3 — Suíte de Testes Diferenciais Pública & Auditoria Objetiva do Git (Seção 9):**
  - Estruturar a suíte de paridade diferencial (ordens fixadas, `ndiffs` KPSS/ADF/PP, `nsdiffs` STL/OCSB/CH, intervalos e invariantes de painel) com comando documentado para reuso por terceiros.
  - Extrair por script a partir do histórico real de commits/PRs/tags (`v0.1.0a1` → release estável): linhas de Rust/Python, número de testes diferenciais e **tabela objetiva das classes de bugs capturadas pelo oráculo diferencial** (sem inventar "horas humanas" retroativas!), contrastando com os 3 bugs silenciosos achados na baseline manual.
- [ ] **5.4 — Publicar Release Estável Única (`v0.2.0` ou `v1.0.0`):**
  - Remover status Alpha (`Development Status :: 5 - Production/Stable`), publicar no PyPI via Trusted Publishing e congelar o hash/versão para a Etapa 6.

### 3. Quais itens do Esqueleto ela cumpre
- **Seção 3 (API compatível e não-suportados), Seção 4 (Pendência: versão única do pacote) e Seção 9 (Processo de desenvolvimento com LLM + Oráculo Diferencial).**
- **Tabela 2 (*"Processo com LLM auditável"*), Críticas #9, #10 (*"Proveniência e licença"*) e #11 (*"Pacote em alfa, 1 mantenedor, 26 commits"*), além dos pré-requisitos formais da trilha JMLR MLOSS.**

### 4. Evidência de que foi cumprida com sucesso
- Release estável publicada no PyPI e no GitHub Releases com classificador `5 - Production/Stable`, `cargo deny` limpo e URL da documentação hospedada no ar.
- Arquivos `PROVENANCE.md`, `CONTRIBUTING.md`, `CITATION.cff` e `CHANGELOG.md` presentes na `main`.
- CSV/tabela auditável de evolução de commits e taxonomia de bugs gerada por script e salva para a Seção 9.

---

## Etapa 6 — Campanha Definitiva em Escala, 2ª Arquitetura ARM, Replicação 1-Comando e DOI
**Status:** `PENDENTE` · **Repositório:** `bankai-auto-arima-benchmark`

### 1. Atividade a ser cumprida
Rodar a **campanha científica definitiva** usando **exclusivamente a versão estável congelada na Etapa 5**, seguindo estritamente o `PREREGISTRATION.md` da Etapa 3, cobrindo todas as bases completas + R + `statsforecast` (exato e aproximado), segunda arquitetura ARM64, casos de borda, geração 100% automatizada de tabelas `.tex` e figuras `.pdf`, e arquivamento imutável com DOI no Zenodo.

### 2. Quais itens precisam ser feitos para alcançar
- [ ] **6.1 — Campanha Principal em `c7a.8xlarge` (32 núcleos físicos AMD EPYC, SMT off):**
  - Executar todas as bases completas (`M1` Y/Q/M, `M3` Y/Q/M, `Tourism` S/L, `M4` Q/M, `M5 Full` 30.490 séries e `VN1 Full` 15.053 séries — **retirando os subconjuntos `1k` do agregado principal**, movendo-os apenas para diagnóstico/apêndice).
  - Aplicar o protocolo pré-registrado de repetições (5 repetições para células $< 5\text{ min}$, 3 repetições para células multi-hora, reportando **mediana e IQR**).
  - Incluir `bankai` (auto/exato/aprox), `statsforecast` (exato e aproximado) e `R forecast::auto.arima` (com timeout pré-registrado documentado caso alguma célula multi-hora do R exceda 4h).
- [ ] **6.2 — Escala de Núcleos, Casos de Borda, 2ª Arquitetura ARM64 e Custo Financeiro:**
  - Reexecutar curva `[1, 2, 4, 8, 16, 32]` cores na versão estável.
  - Rodar subconjunto completo de generalização de hardware em **ARM64** (Apple Silicon 8 cores local + AWS Graviton `c7g`).
  - Executar bateria dedicada de **robustez em casos de borda** ($n \in [1, 10]$, séries constantes, degraus, intermitência extrema com zeros, outliers e `NaN`s nas pontas/interior), medindo taxa de falha nos 3 motores.
  - Calcular custo direto em **USD por 1.000 séries** (e núcleos-segundo por série) a preços públicos sob demanda da AWS.
- [ ] **6.3 — Automação "Zero Número Manual", Réplica Limpa e DOI Zenodo:**
  - Criar pipeline `make replicate-paper` (ou comando único containerizado) que lê os CSVs/JSONs brutos da campanha e **exporta automaticamente todos os fragmentos `tables/*.tex` e gráficos vetoriais `figures/*.pdf`** prontos para o repositório LaTeX, além de atualizar o `README.md` do benchmark sem nenhuma divergência texto/tabela.
  - Testar a replicação do relatório a partir do zero e emitir release arquivada no **Zenodo com DOI**.

### 3. Quais itens do Esqueleto ela cumpre
- **Seção 4 (Comando único de replicação), Seção 5 inteira (Tempo, memória e escala), Seção 6 inteira (Tabelas finais de TOST, MCB, MCS, concordância de ordens e cobertura/MSIS 80% e 95%) e Material Suplementar.**
- **Todos os itens pendentes da Tabela 2 (*"Mais rápido em escala"*, *"Menos memória"*, *"Escala com núcleos"*, *"Robustez"*, *"Replicável"*) e Críticas #5, #6, #7 e #12 dos revisores.**

### 4. Evidência de que foi cumprida com sucesso
- Diretório de verificação final no `bankai-auto-arima-benchmark` onde **100% dos JSONs** exibem exatamente o mesmo `version` estável do `bankai-auto-arima` e timestamps posteriores ao `PREREGISTRATION.md`.
- Script de geração produzindo todos os arquivos `tables/*.tex` e `figures/*.pdf` sem edição manual, com teste automatizado conferindo consistência numérica.
- DOI público/reservado do Zenodo registrado.

---

## Etapa 7 — Adaptação e Redação do Manuscrito e Seminário no Repositório LaTeX
**Status:** `PENDENTE` · **Repositório:** `Working_paper_ML_optimization`

### 1. Atividade a ser cumprida
Adaptar o template modular LaTeX/Overleaf `brunolbcavalcante/Working_paper_ML_optimization` para a arquitetura de ~20 páginas do artigo e escrever o manuscrito (`paper.tex`) e os slides 16:9 (`seminar.tex`) **estritamente na ordem inversa recomendada pelo Esqueleto** (das tabelas e resultados para a introdução e o resumo).

### 2. Quais itens precisam ser feitos para alcançar
- [ ] **7.1 — Infraestrutura LaTeX e Bibliografia Conferida:**
  - Configurar `shared/metadata.tex`, macros SARIMA/Kalman/métricas em `shared/math.tex` e reorganizar `paper/sections/` para as seções do artigo + Apêndices A, B e C.
  - Popular `shared/references.bib` com todas as 24+ referências do Esqueleto + Gneiting & Raftery (2007, MSIS), **conferindo manualmente volume, número, páginas e DOI** de cada entrada não marcada com `(v)` antes de citar.
- [ ] **7.2 — Ordem Estrita de Escrita (Zero Número sem Tabela/Figura):**
  1. Integrar `tables/*.tex` e `figures/*.pdf` exportados pela Etapa 6 + construir a **Figura vetorial do fluxo de busca** e a **Tabela de divergências algorítmicas (`R` vs `statsforecast` vs `bankai`)**;
  2. Redigir **Seções 7 (Ablação)**, **6 (Equivalência, MCB/MCS, Intervalos e análise dos bugs da baseline)**, **5 (Tempo, Memória PSS e Escala)** e **8 (Estudo de Caso)**;
  3. Redigir **Seções 3 (Desenho do Software)**, **4 (Protocolo Experimental)** e **9 (Verificação por Oráculo Diferencial & Declaração de IA)**;
  4. Redigir **Seções 10–11 (Limitações francas e Conclusão em 3 frases fiéis às tabelas)**;
  5. Redigir **Seções 1 (Introdução)** e **2 (Contexto e Trabalhos Relacionados, incluindo tabela comparativa `forecast`, `statsforecast`, `pmdarima`, `sktime`, `fable`)**;
  6. Redigir **Título (pelo problema, não pela linguagem)** e **Resumo em 4 frases (~150 palavras)**.
- [ ] **7.3 — Sincronizar Apresentação Beamer (`seminar.tex`) e Auditoria Anti-Revisor:**
  - Popular `presentation/sections/01..07.tex` e `backup/backup.tex` reutilizando os mesmos fragmentos `tables/*.tex` e `figures/*.pdf`.
  - Testar compilação limpa em **ambos os modos** (`\anonymousfalse` e `\anonymoustrue`) sem nenhum `\placeholder{...}`, warning de citação indefinida ou vazamento de autoria no modo anônimo.

### 3. Quais itens do Esqueleto ela cumpre
- **Seção 1 inteira do Esqueleto (Título/Resumo, Seções 1 a 11, Apêndices/Suplemento e Ordem de Escrita) e Seção 5 do Esqueleto (Leituras conferidas).**

### 4. Evidência de que foi cumprida com sucesso
- `paper.pdf` (~20 páginas com referências) e `seminar.pdf` (16:9) compilando sem erros nem placeholders, com 100% dos números do texto rastreáveis aos fragmentos `tables/*.tex`.
- Checklist completo das 13 críticas da página 3 do Esqueleto + 12 furos da Análise Crítica marcado item por item com a página/tabela exata do PDF que neutraliza cada ponto.

---

## Etapa 8 — Estratégia Double-Blind, Submissão ao IJF e Artigos Derivados
**Status:** `PENDENTE` · **Repositórios:** `Working_paper_ML_optimization` e `bankai-auto-arima-knowledge`

### 1. Atividade a ser cumprida
Executar a submissão científica sem violar regras de revisão duplo-cega, colher validação técnica externa no momento adequado e destravar os artigos derivados de curto prazo (*Foresight* e planos de contingência *JSS* / *JMLR MLOSS*).

### 2. Quais itens precisam ser feitos para alcançar
- [ ] **8.1 — Verificação Formal das Regras Vigentes do IJF (Double-Blind × Preprint):**
  - Reler na semana da submissão o *Guide for Authors* do *International Journal of Forecasting* (Elsevier): confirmar a regra exata sobre preprints no arXiv sob revisão duplo-cega e preparar pacote suplementar de código/dados **100% anonimizado** para a equipe de reprodutibilidade (Boylan et al., 2015).
- [ ] **8.2 — Submissão Principal ao IJF (e Preprint / Revisão Amigável no Timing Compatível):**
  - Converter/formatar para o modelo Elsevier do IJF (enxugando Seção 3 em 2 páginas e mantendo Seções 6, 7 e 8 como centro), protocolar a submissão e, respeitando a política confirmada em 8.1, publicar o Working Paper no arXiv + enviar nota construtiva/PR aos mantenedores do `statsforecast` reportando os bugs encontrados e propondo integração opcional upstream.
- [ ] **8.3 — Preparar Derivado Prático (*Foresight* — IIF) e Contingência Rápida (*JSS* / *MLOSS*):**
  - Após o preprint público, redigir versão aplicada de 1.500–4.500 palavras **sem equações** focada em custo em dólares/horas e backtests/hierarquias em escala para a *Foresight (IIF)*.
  - Manter mapeado o corte rápido para *JSS* (longo) ou *JMLR MLOSS* (4 páginas) caso o editor do IJF redirecione por escopo de software.

### 3. Quais itens do Esqueleto ela cumpre
- **Seção 4 do Esqueleto (Periódicos e como adaptar o paper a cada um) e Ideias Adicionais (*"Revisão amigável"* e *"Adoção a montante"*).**

### 4. Evidência de que foi cumprida com sucesso
- Comprovante de submissão protocolado no sistema editorial do IJF com suplemento reprodutível anexado.
- Preprint público no arXiv (no momento compatível com o item 8.1) e rascunho derivado da *Foresight* iniciado no repositório.

---

## Registro Vivo de Mudanças de Premissas

| Data | Origem da Mudança | Premissa Antiga | Nova Diretriz Adotada no Plano |
| :--- | :--- | :--- | :--- |
| `18/12/2026` | Benchmark justo nas 8 bases leves (`a5b7961`) | O `bankai` teria `sMAPE`/`MASE` sistematicamente pior em 10/13 bases e erro próprio no `M3-Yearly`. | Em igualdade de `approximation`, o `bankai` vence em `MASE` em 6/8 bases leves; divergências em `M3-Yearly`/`TourismSmall` decorrem de 3 bugs de tradução no `statsforecast/arima.py` + default `approximation=False` no wrapper Python. |
| `19/12/2026` | Auditoria Red-Team (`Analise Critica...pdf`) | Lançar `v1.0.0` e MkDocs na Fase 1 *antes* de rodar o R e a Ablação; usar soma de `RSS`, TOST em `sMAPE` nas 13 bases e 5 repetições em runs de 3 horas. | **Ordem invertida corrigida:** primeiro corrigir `m > 12` + determinismo + ordem fixa (Etapa 1), integrar R + `PSS` + `MCB`/`MSIS`/TOST em `MASE` (Etapa 2) e rodar Ablação + Pré-Registro (Etapa 3); só congelar release estável na Etapa 5. Repetições escalonadas (5 reps `< 5 min`, 3 reps multi-hora) e corte de IPCA/SGS do Paper 1. |
