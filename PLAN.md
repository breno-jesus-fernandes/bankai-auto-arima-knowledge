# Plano Mestre Vivo — Ecossistema `bankai-auto-arima` (Biblioteca, Benchmark e Artigos)

> **Status Global:** `Em Execução` · **Última atualização:** `22/12/2026` (Etapas 0–6 100% concluídas: campanha definitiva de 534 trials em `bankai-auto-arima==1.0.0` nas 12 bases completas em AMD 32c + Graviton3 ARM64 + Apple M1; pronto para redação na Etapa 7)  
> **Próxima Etapa Ativa:** **[Etapa 7 — Adaptação e Redação do Manuscrito e Seminário no Repositório LaTeX](#etapa-7--adaptação-e-redação-do-manuscrito-e-seminário-no-repositório-latex)**  
> **Repositórios Coordenados:**
> - **Conhecimento (Bússola):** [`breno-jesus-fernandes/bankai-auto-arima-knowledge`](https://github.com/breno-jesus-fernandes/bankai-auto-arima-knowledge) *(privado)*
> - **Biblioteca:** [`breno-jesus-fernandes/bankai-auto-arima`](https://github.com/breno-jesus-fernandes/bankai-auto-arima)
> - **Benchmark:** [`breno-jesus-fernandes/bankai-auto-arima-benchmark`](https://github.com/breno-jesus-fernandes/bankai-auto-arima-benchmark)
> - **Artigo & Seminário:** [`brunolbcavalcante/Working_paper_ML_optimization`](https://github.com/brunolbcavalcante/Working_paper_ML_optimization)

---

## Como Usar e Evoluir Este Documento (Regras de Governança Viva)

1. **Fonte única de direção:** toda sessão de trabalho começa lendo a **Próxima Etapa Ativa** deste `PLAN.md` e avança apenas pelos itens pendentes (`- [ ]`), respeitando a ordem dos portões técnicos.
2. **Identificação explícita de melhorias sobre a proposta original:** todo item ou diretriz que corrige, substitui ou aprimora o que constava originalmente em `Esqueleto paper bankai-auto-arima.pdf` ou na 1ª versão de `Plano Estrategico Bankai AutoARIMA.pdf` está marcado explicitamente com a etiqueta **`[MELHORIA SOBRE A PROPOSTA ORIGINAL — Furo #XX]`** (rastreável ao documento `docs/Catalogo de Furos e Substituicoes Bankai AutoARIMA.pdf` e à matriz de verificação no final deste arquivo).
3. **Critério estrito de conclusão:** nenhum item ou etapa pode ser marcado como `[x]` sem registrar o link, hash de commit, tabela ou artefato exigido na seção **4. Evidência de que foi cumprida com sucesso**.
4. **Log prospectivo obrigatório da Seção 9 (`[MELHORIA SOBRE A PROPOSTA ORIGINAL — Furo #17]`):** *Na proposta original, pedia-se reconstruir horas e sessões passadas de memória e não havia instrumento ativo para as próximas etapas.* Agora, ao encerrar **qualquer sessão de trabalho das Etapas 1 a 7**, é obrigatório adicionar uma linha em [`SESSION_LOG.md`](SESSION_LOG.md) registrando data, etapa, duração real, testes diferenciais criados e eventuais bugs capturados pelo oráculo.
5. **Escopo protegido contra dispersão (`[MELHORIA SOBRE A PROPOSTA ORIGINAL — Furo #16]`):** *Na proposta original, acumulavam-se 11 ideias extras e periódicos incompatíveis com o timing atual.* Ficam **fora do Paper 1** (substituídos por adiamento explícito com destino próprio):
   - **Painel brasileiro (IPCA / SGS)** → adiado para nota técnica aplicada pós-preprint;
   - **Submissão ao JOSS** (inelegível hoje por exigir >6 meses de histórico público ativo e uso externo) → agendada para **2027**;
   - **SoftwareX** (APC de USD 760–970 e menor impacto na área) → substituído pelos planos B gratuitos/abertos **JSS** (longo) e **JMLR MLOSS** (4 páginas);
   - **Série histórica pública de benchmark a cada commit** → mantido apenas `benchmarks/ci_gate.py` como trava automática de regressão no CI;
   - **Experimento replicado 3–5× de porte por LLM** → isolado integralmente como **Paper 2 independente**, iniciado somente após a submissão do Paper 1.
6. **Adaptação dinâmica a novas descobertas:** este plano **não é estático**. Sempre que um resultado empírico alterar uma premissa, reorganizamos imediatamente as etapas seguintes e registramos a mudança em **[Registro Vivo de Mudanças de Premissas](#registro-vivo-de-mudanças-de-premissas)**.

---

## Visão Rápida das Etapas
*(Sequência reordenada — **`[MELHORIA SOBRE A PROPOSTA ORIGINAL — Furo #14]`**: paridade com o R, ablação e estudo de caso vêm **antes** do congelamento da release estável e da documentação hospedada.)*

| Etapa | Foco Principal | Repositório Alvo | Status |
| :--- | :--- | :--- | :---: |
| **[Etapa 0](#etapa-0--auditoria-red-team-e-benchmark-justo-nas-séries-leves)** | Auditoria Red-Team e benchmark justo inicial nas 8 bases leves (4.469 séries) | `bankai-auto-arima` + `knowledge` | `CONCLUÍDA` |
| **[Etapa 1](#etapa-1--correções-algorítmicas-determinismo-e-api-de-ordem-fixa-no-rust)** | Alinhamento canônico com o R, determinismo intra-série e API de ordem fixa no Rust | `bankai-auto-arima` | `CONCLUÍDA` |
| **[Etapa 2](#etapa-2--motor-r-canônico-memória-física-pss-e-métricas-estatísticas-blindadas)** | Worker R `forecast::auto.arima`, medição física `PSS`/cgroup e testes `TOST`/`MCB`/`MSIS`/`MCS` | `bankai-auto-arima-benchmark` | `CONCLUÍDA` |
| **[Etapa 3](#etapa-3--ablação-fatorial-paridade-contra-o-r-e-pré-registro-científico)** | Ablação fatorial, paridade de ordem fixa contra o R, definição da tese final e pré-registro | `bankai-auto-arima-benchmark` + `knowledge` | `CONCLUÍDA` |
| **[Etapa 4](#etapa-4--piloto-e-execução-do-estudo-de-caso-com-orçamento-igual)** | Piloto decisório (Origem Móvel + MCS vs Hierarquia M5 42.840 nós) e estudo de caso | `bankai-auto-arima-benchmark` | `CONCLUÍDA` |
| **[Etapa 5](#etapa-5--congelamento-da-release-estável-governança-mit-e-suíte-diferencial)** | Release estável única (`v1.0.0`), proveniência clean-room MIT, suíte diferencial pública e auditoria Git | `bankai-auto-arima` | `CONCLUÍDA` |
| **[Etapa 6](#etapa-6--campanha-definitiva-em-escala-2ª-arquitetura-arm-replicação-1-comando-e-doi)** | Campanha final AWS (AMD 32c + ARM64), casos de borda, exportador `.tex`/`.pdf` e DOI Zenodo | `bankai-auto-arima-benchmark` | `CONCLUÍDA` |
| **[Etapa 7](#etapa-7--adaptação-e-redação-do-manuscrito-e-seminário-no-repositório-latex)** | Escrita na ordem estrita das tabelas às seções em `paper.tex` + slides `seminar.tex` | `Working_paper_ML_optimization` | `PRÓXIMA` |
| **[Etapa 8](#etapa-8--estratégia-double-blind-submissão-ao-ijf-e-artigos-derivados)** | Verificação double-blind Elsevier/arXiv, submissão principal ao IJF e derivado *Foresight* | `Working_paper_ML_optimization` + `knowledge` | `PENDENTE` |

---

## Etapa 0 — Auditoria Red-Team e Benchmark Justo nas Séries Leves
**Status:** `CONCLUÍDA` (18–19/12/2026) · **Repositórios:** `bankai-auto-arima` e `bankai-auto-arima-knowledge`

### 1. Atividade a ser cumprida
Eliminar a assimetria metodológica do benchmark local (`approximation` incompatível e aquecimento unilateral), rodar todas as 8 bases leves completas (`M1`, `M3` e `Tourism` = 4.469 séries) para diagnosticar a diferença real entre `bankai-auto-arima` e `statsforecast`, auditar criticamente o Esqueleto e o Plano inicial, e inaugurar o repositório privado de conhecimento.

### 2. Quais itens precisam ser feitos para alcançar
- [x] Parear explicitamente `approximation=False` (modo `EXACT`) e `approximation=True` (modo `APPROX`) nos dois motores em `benchmarks/bench_foresight_vs_statsforecast.py` e `benchmarks/ci_gate.py`, com teste TDD em `tests/test_fair_benchmark.py`.
- [x] Implementar aquecimento simétrico dos dois motores antes do cronômetro e reportar `MASE`, `sMAPE`, `WAPE`, `Bias%`, `VN1 Score` e vitórias/derrotas/empates série a série.
- [x] **`[MELHORIA SOBRE A PROPOSTA ORIGINAL — Furo #02]`** Diagnosticar em 4.469 séries as causas reais das divergências de acurácia *(substituindo a premissa defensiva original de que o `bankai` perderia em 10/13 bases pela descoberta de 3 bugs de tradução no porte manual `statsforecast/arima.py`)*.
- [x] Realizar auditoria *red-team* completa do Esqueleto e do Plano Estratégico, gerando os PDFs de crítica e catálogo de 17 substituições no repositório privado `bankai-auto-arima-knowledge`.

### 3. Quais itens do Esqueleto ela cumpre
- **Seção 6 (Equivalência de acurácia — diagnóstico preliminar):** explicou a origem do antigo sinal desfavorável em bases mensais (vinha da mistura `CSS` vs `MLE exato`) e identificou os 3 bugs de `statsforecast/arima.py` (`ndiffs` cortando `diff[1:]` na linha 1348, `maInvert` com condição invertida na linha 276 e `nsdiffs` bloqueando `len <= 2*m` na linha 1466).
- **Seção 7 (Ablação — prévia em ARM 8 cores) & Crítica #1 dos revisores (*"A baseline é injusta"*):** separou pela primeira vez o speedup puro de MLE exato do ganho adicional da triagem CSS.

### 4. Evidência de que foi cumprida com sucesso
- Commit [`a5b7961`](https://github.com/breno-jesus-fernandes/bankai-auto-arima/commit/a5b7961) na `main` do `bankai-auto-arima` com 31 testes Rust + 29 testes Python (99% de cobertura) + `cargo deny` aprovados.
- Tabelas completas de 4.469 séries documentadas em [`benchmarks/RESULTS.md`](https://github.com/breno-jesus-fernandes/bankai-auto-arima/blob/main/benchmarks/RESULTS.md) (`bankai` vencendo em `MASE` em 6/8 bases no modo `EXACT` e 6/8 + 1 empate no modo `APPROX`).
- Repositório privado [`bankai-auto-arima-knowledge`](https://github.com/breno-jesus-fernandes/bankai-auto-arima-knowledge) criado com os PDFs de Análise Crítica e Catálogo de 17 Substituições (commits `d2d9cce`, `e517da0`, `ed284b5`).

---

## Etapa 1 — Correções Algorítmicas, Determinismo e API de Ordem Fixa no Rust
**Status:** `CONCLUÍDA` (19/12/2026) · **Repositório:** `bankai-auto-arima`

### 1. Atividade a ser cumprida
Resolver as 4 dívidas ocultas identificadas na auditoria do código Rust/PyO3 (`src/fast_arima.rs` e `src/lib.rs`) — que não constavam na proposta original — para que o algoritmo padrão do `bankai-auto-arima` seja 100% fiel à regra canônica de Hyndman & Khandakar (2008), invariante entre chamadas de série única e painel, e capaz de estimar modelos ARIMA de **ordem fixa** com inspeção completa de parâmetros e verossimilhança.

### 2. Quais itens precisam ser feitos para alcançar
- [x] **TDD 1.1 — `[MELHORIA SOBRE A PROPOSTA ORIGINAL — Furo #07]` Alinhar heurística `approximation=None` ao R canônico:** *Antes, o código usava `n > 150 || (m >= 12 && n >= 60)` e nem o Esqueleto nem o Plano inicial previam corrigir esse limiar.* Alterar `src/fast_arima.rs:880` para **`n > 150 || m > 12`** (idêntico ao `forecast::auto.arima`), eliminando a perda desnecessária de `~0,013` MASE em séries mensais curtas (60–150 pontos), e atualizar docstring/README.
- [x] **TDD 1.2 — `[MELHORIA SOBRE A PROPOSTA ORIGINAL — Furo #08]` Garantir invariância *first-improvement* entre série única e painel:** *Antes, `AutoARIMA.fit(n_jobs=-1)` escolhia o melhor vizinho do lote paralelo enquanto `StatsForecast.fit(n_jobs=-1)` escolhia o primeiro vizinho que melhorava.* Ajustar `src/fast_arima.rs:1075–1109` para selecionar sempre o **primeiro vizinho na ordem canônica** que melhore `cur_score`, garantindo resultado bit-a-bit idêntico entre as duas APIs.
- [x] **TDD 1.3 — `[MELHORIA SOBRE A PROPOSTA ORIGINAL — Furo #09]` Expor estimador público de ordem fixa (`ARIMA` / `fit_arima_fixed`), ramo `ML` puro e metadados completos:** *A proposta original pedia paridade de ordem fixa sem notar que o código Rust sempre pré-otimizava 35 passos de CSS (`CSS-ML`) e não expunha vetores de coeficientes nem contagem de candidatos.*
  - Adicionar em Rust e Python ajuste com ordem fixada `order=(p, d, q)` e `seasonal_order=(P, D, Q, m)`, controle explícito `include_mean` / `include_drift` e `method ∈ {"CSS-ML", "ML", "CSS"}` (incluindo o ramo **`ML` puro partindo de `x0 = 0`** sem warm-start CSS).
  - Expor em `FittedAutoArima` (e em método tabular `summary()` de `FittedPanel`) os vetores `ar`, `ma`, `sar`, `sma`, `constant`, `has_constant`, `llf`, `sigma2`, `aic`, `aicc`, `bic` e `n_models_evaluated`.
- [x] **TDD 1.4 — `[MELHORIA SOBRE A PROPOSTA ORIGINAL — Furo #10]` Auditar condição inicial de `drift` (vs `xreg = 1:n` do R) e intervalos analíticos (`80%` e `95%`):** *A proposta original assumia equivalência automática do `drift` sem testar a covariância inicial $P_0$ de Gardner (1980).* Escrever testes comparando log-verossimilhança, previsão pontual e limites `lo-80/hi-80/lo-95/hi-95` em modelos `(1,1,1)+drift`, `(0,1,1)(0,1,1)[12]`, `(1,0,0)(0,1,1)[12]+drift` e `Box-Cox` (`blambda`, `biasadj`) contra valores tabulados do R `forecast::Arima` / `forecast::forecast` (R 4.6.1, `forecast 9.1.0`).
- [x] **1.5 — `[MELHORIA SOBRE A PROPOSTA ORIGINAL — Furo #17]` Registrar sessão prospectiva:** gravar em [`SESSION_LOG.md`](SESSION_LOG.md) os dados reais desta etapa (duração, testes diferenciais criados e bugs/divergências capturados).

### 3. Quais itens do Esqueleto ela cumpre
- **Seção 3 (Desenho do software):** elimina divergências acidentais não justificadas e instrumenta o contador de modelos para a Tabela de Divergências vs R e `statsforecast`.
- **Seção 6 & Tabela 2 (*"Estimador correto"* e *"Intervalos calibrados"*):** viabiliza o teste formal de paridade do estimador com ordens fixadas (`|Δ log L|` e `|Δ previsão|`) e valida a matemática dos intervalos de 80% e 95%.
- **Seção 9 & Crítica #9 dos revisores (*"Código escrito por LLM: como sabem que está certo?"*):** entrega inspeção transparente de todos os parâmetros estimados, invariância determinística entre APIs e início do log prospectivo auditável.

### 4. Evidência de que foi cumprida com sucesso
- Commit [`9377034`](https://github.com/breno-jesus-fernandes/bankai-auto-arima/commit/9377034) na `main` do `bankai-auto-arima`: `cargo test --locked` (32 passed), `pytest --cov=bankai_auto_arima` (33 passed, **99% de cobertura Python**), `cargo deny` limpo e `benchmarks/ci_gate.py` aprovado (`4.42x` speedup em 20 séries mensais).
- `tests/test_etapa1_parity_and_fixed_arima.py` comprovou: `0.0` de diferença máxima em médias e intervalos (80%/95%) entre `AutoARIMA().fit(y, n_jobs=-1)` e `StatsForecast(n_jobs=-1).fit(df)` em painel de 50 séries sazonais; paridade contra R `forecast::Arima` (`forecast 9.1.0`) com `|Δ llf| < 5.2e-5` em `WWWusage (1,1,1)+drift` (`CSS-ML` e `ML`), `AirPassengers (0,1,1)(0,1,1)[12]` e `(1,0,0)(0,1,1)[12]+drift`, e `|Δ llf| = 3.0e-3` em Box-Cox (`lambda=0`, `biasadj=False/True`).
- Entrada correspondente registrada em [`SESSION_LOG.md`](SESSION_LOG.md).

---

## Etapa 2 — Motor R Canônico, Memória Física (`PSS`) e Métricas Estatísticas Blindadas
**Status:** `CONCLUÍDA` (19/12/2026) · **Repositório:** `bankai-auto-arima-benchmark` · **Merge na `main`:** [`3ce968b`](https://github.com/breno-jesus-fernandes/bankai-auto-arima-benchmark/commit/3ce968b) via [PR #1](https://github.com/breno-jesus-fernandes/bankai-auto-arima-benchmark/pull/1)

### 1. Atividade a ser cumprida
Atualizar a infraestrutura do repositório `bankai-auto-arima-benchmark` substituindo as medições e testes vulneráveis da proposta original por alternativas blindadas contra pareceristas de sistemas e de econometria: paralelismo correto no R `forecast::auto.arima`, medição física real de memória no Linux (`PSS` / `cgroup`) e inferência formal em painel (`MASE`, `MSIS`, `TOST` robusto, `MCB` e `MCS` cross-sectional).

### 2. Quais itens precisam ser feitos para alcançar
- [x] **2.1 — `[MELHORIA SOBRE A PROPOSTA ORIGINAL — Furo #12]` Integrar worker R canônico preservando `stepwise = TRUE` e separando I/O:** *A proposta original pedia apenas "incluir o R", sem alertar que `auto.arima(..., parallel=TRUE)` desliga `stepwise` nem separar o custo de `DataFrame`.*
  - Instalar R + pacote `forecast` no `Dockerfile` (`linux/amd64` e `linux/arm64`).
  - Implementar worker R mantendo **`stepwise = TRUE`** e paralelizando **entre séries** via `parallel::mclapply(..., mc.cores = threads)` com `OMP_NUM_THREADS=1` e `OPENBLAS_NUM_THREADS=1`.
  - Cronometrar separadamente preparação/conversão de dados e tempo puro de ajuste/previsão, com warmup explícito declarado dos **3 motores** (`bankai`, `statsforecast` e `R forecast`).
- [x] **2.2 — Parear modos de aproximação e intervalos no runner:**
  - Suportar perfis explícitos `bankai_exact`, `bankai_approx`, `bankai_auto`, `sf_exact`, `sf_approx`, `sf_auto`, `r_exact`, `r_approx`, `r_auto`, orçamento `nmodels` configurável e intervalos `level=[80, 95]`.
- [x] **2.3 — `[MELHORIA SOBRE A PROPOSTA ORIGINAL — Furo #11]` Substituir soma bruta de `RSS` por Memória Física Real (`PSS` + `cgroup`):** *O runner antigo somava o `RSS` de 32 processos filhos (contando 33× páginas compartilhadas no Linux), e a proposta original sugeria apenas "reportar total e por processo".*
  - Ler o **PSS (`Proportional Set Size`)** em `/proc/[pid]/smaps_rollup` (que pondera páginas compartilhadas por $1/k$) + o pico físico do container (`memory.peak` do cgroup v2), mantendo também o RSS por processo individual.
- [x] **2.4 — Implementar pacote blindado de métricas e inferência estatística (Seção 6):**
  - **`[MELHORIA SOBRE A PROPOSTA ORIGINAL — Furo #04]` Métrica pontual sem patologia de zeros:** fixar **`MASE`** como métrica universal primária em todas as bases + métrica oficial de cada competição (`sMAPE`/`OWA` apenas em M1/M3/M4/Tourism onde $y_t > 0$; `WAPE`/`WRMSSE` na M5; `VN1 Score = WAPE + |Bias%|` na VN1) — **proibindo TOST sobre `sMAPE` em M5 e VN1** *(na proposta original, o `sMAPE` entrava de forma indiscriminada)*.
  - **`[MELHORIA SOBRE A PROPOSTA ORIGINAL — Furo #06]` Intervalos com *Strictly Proper Scoring Rule*:** além de cobertura empírica e largura média a 80% e 95%, calcular o **MSIS (Mean Scaled Interval Score — Winkler Score escalado pelo naive sazonal)** *(ausente na proposta original)*.
  - **`[MELHORIA SOBRE A PROPOSTA ORIGINAL — Furo #05]` TOST robusto a outliers curtos $I(2)$:** implementar TOST pareado (Schuirmann, 1987) sobre $\Delta\text{MASE}_s$ tanto não-paramétrico (**Hodges–Lehmann / Wilcoxon TOST** sobre a mediana pareada, imune a séries extremas de $n=14$ como `Y49`) quanto paramétrico com decomposição de cauda *(a proposta original não protegia contra caudas pesadas)*.
  - **`[MELHORIA SOBRE A PROPOSTA ORIGINAL — Furo #03]` Comparação múltipla adequada a painéis ($N \gg h$):**
    1. Adicionar **MCB (Multiple Comparisons with the Best — Koning et al., 2005)** sobre ranks de Friedman/Nemenyi de `MASE` por série *(citado nas leituras do Esqueleto, mas esquecido na Seção 6 original)*;
    2. Formalizar o **MCS (`bankai-fast-mcs`, Barde 2025)** com reamostragem cross-sectional ($b=1$ / *cluster bootstrap* por grupo, **nunca** *block bootstrap* dependente da ordem de `unique_id`!) e temporal apenas em eixos longos alinhados;
    3. Remover Diebold–Mariano/HLN série-a-série em horizontes curtos ($h \le 18$).
- [x] **2.5 — `[MELHORIA SOBRE A PROPOSTA ORIGINAL — Furo #17]` Registrar sessão prospectiva** em [`SESSION_LOG.md`](SESSION_LOG.md).

### 3. Quais itens do Esqueleto ela cumpre
- **Seção 4 (Protocolo experimental):** processo isolado, aquecimento declarado dos 3 motores, métricas pontuais e intervalares completas.
- **Tabela 2 (*"Menos memória"*, *"Acurácia equivalente"*, *"Intervalos calibrados"*) & Críticas #1, #2, #4, #6 e #8 dos revisores:** inclui referência canônica R, mede RAM física real sem dupla contagem, avalia intervalos por cobertura + MSIS e blinda a econometria em painel.

### 4. Evidência de que foi cumprida com sucesso
- **Commits (branch `claude/ecstatic-hawking-t8hzmd`):** [`5c73ac6`](https://github.com/breno-jesus-fernandes/bankai-auto-arima-benchmark/commit/5c73ac6) (2.1 worker R), [`77fad0e`](https://github.com/breno-jesus-fernandes/bankai-auto-arima-benchmark/commit/77fad0e) (2.2 perfis pareados), [`a58bbf9`](https://github.com/breno-jesus-fernandes/bankai-auto-arima-benchmark/commit/a58bbf9) (2.3 `PSS`/cgroup), [`81ef6fb`](https://github.com/breno-jesus-fernandes/bankai-auto-arima-benchmark/commit/81ef6fb) (2.4 métricas e inferência), [`1f27bd7`](https://github.com/breno-jesus-fernandes/bankai-auto-arima-benchmark/commit/1f27bd7) (smoke local) e [`6a746b7`](https://github.com/breno-jesus-fernandes/bankai-auto-arima-benchmark/commit/6a746b7) (smoke containerizado no CI).
- **Suíte `pytest`:** **56 testes aprovados** (47 novos) cobrindo parser `PSS` e sobrecontagem de RSS (`tests/test_memory.py`, 7), worker R com `stepwise=TRUE` verificado em execução real nos 3 modos (`tests/test_rengine.py`, 9), perfis pareados e tempos por estágio (`tests/test_engines.py`, 10) e `MSIS`, `OWA`/`Naive2` (validado contra a implementação R de referência da M4, `rtol=1e-10`), `TOST` (Hodges–Lehmann + paramétrico), `MCB` e `MCS` cross-sectional (`tests/test_metrics_inference.py`, 21). Jobs `test` e `container` aprovados no CI: [run `50546139432`](https://github.com/breno-jesus-fernandes/bankai-auto-arima-benchmark/actions/runs/50546139432).
- **Execução containerizada do smoke (job `container` do GitHub Actions, [run `50546139432`](https://github.com/breno-jesus-fernandes/bankai-auto-arima-benchmark/actions/runs/50546139432), imagem `linux/amd64` com R 4.2.2 + `forecast 8.20`):** 9 perfis (`bankai`, `statsforecast` e `R forecast` × `exact`/`approx`/`auto`) na base sazonal completa `TourismSmall` (89 séries, `m=12`, 2 threads), validada por `scripts/check_smoke_evidence.py` (`OK: 9 trials, engines ['bankai', 'r', 'statsforecast'], evidence fields present`). JSONs com `pss_peak_mib`, `msis_80`, `msis_95`; `inference.json` com `tost_wilcoxon_p`, `mcb_ranks` e `MCS` com `block_length = 1`.
  - *Nota de substituição:* a base do smoke passou de `M3 Monthly` para `TourismSmall` porque o `zenodo.org` (fonte do M3 no `datasetsforecast`) não é acessível no ambiente da sessão; `TourismSmall` é igualmente uma base sazonal completa.
- **Números do smoke containerizado (`exact`, 2 threads, 89 séries):**

  | Perfil | Tempo (s) | `PSS` (MiB) | Soma RSS (MiB) | `MASE` | `MSIS` 80 | `MSIS` 95 | Cob. 80 | Cob. 95 |
  | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
  | `bankai_exact` | 0,035 | 85,5 | 113,2 | 1,1154 | 5,258 | 8,414 | 79,5% | 92,6% |
  | `sf_exact` | 8,668 | 232,4 | 551,5 | 1,2204 | 5,493 | 8,175 | 81,6% | 93,4% |
  | `r_exact` | 2,512 | 394,8 | 611,9 | 1,2244 | 5,463 | 8,018 | 82,6% | 94,5% |

  `MCB` (Friedman `p = 0,83`): os 9 perfis ficam no grupo do melhor e todos permanecem no `MCS` (`alpha = 0,10`). `TOST` Wilcoxon sobre $\Delta\text{MASE}$ com margem provisória `±0,05`: `bankai_exact` vs `sf_exact` `p = 0,0506` e vs `r_exact` `p = 0,0908` (Hodges–Lehmann `0,0000` nos dois; `N = 89` é insuficiente para fechar a equivalência a 5%); `sf_exact` vs `r_exact` `p = 3,9e-09`. Tempos do `bankai` abaixo de 1 s: speedups marcados com `*` e fora de qualquer faixa publicável.
- **Sobrecontagem da soma de RSS medida:** `2,4×` no `statsforecast` com 2 workers (`551,5 / 232,4 MiB`) e `3,44×` com 4 workers (`858,0 / 249,5 MiB`, execução local), confirmando o Furo #11.
- Artefatos locais em [`verification/smoke-etapa2-local/`](https://github.com/breno-jesus-fernandes/bankai-auto-arima-benchmark/tree/main/verification/smoke-etapa2-local) e entrada gravada em [`SESSION_LOG.md`](SESSION_LOG.md).

---

## Etapa 3 — Ablação Fatorial, Paridade contra o R e Pré-Registro Científico
**Status:** `CONCLUÍDA` (20–22/12/2026, incluindo curva `1→32 cores` + `PSS` em AWS `c7a.8xlarge`) · **Repositórios:** `bankai-auto-arima-benchmark` e `bankai-auto-arima-knowledge`

### 1. Atividade a ser cumprida
Executar os dois experimentos fundacionais que **definem a narrativa científica do artigo antes da campanha em escala ou da escrita**: (1) paridade de ordem fixa e auditoria tripla contra o R canônico, e (2) ablação fatorial decompondo o speedup em *runtime*, *paralelismo* e *algoritmo (CSS + `nmodels`)* — seguidos do reenquadramento honesto da tese e do pré-registro formal.

### 2. Quais itens precisam ser feitos para alcançar
- [x] **3.0 — Pré-requisitos descobertos na Etapa 2 (ver Registro Vivo, `19/12/2026`):**
  - ~~Fazer merge da branch `claude/ecstatic-hawking-t8hzmd` do `bankai-auto-arima-benchmark` na `main`.~~ **Feito em `19/12/2026`:** [`3ce968b`](https://github.com/breno-jesus-fernandes/bankai-auto-arima-benchmark/commit/3ce968b) ([PR #1](https://github.com/breno-jesus-fernandes/bankai-auto-arima-benchmark/pull/1)).
  - ~~Publicar no PyPI uma versão do `bankai-auto-arima` contendo o commit `9377034` (regra `n > 150 || m > 12`, *first-improvement* e API `ARIMA` de ordem fixa).~~ **Feito em `19/12/2026`:** [`bankai-auto-arima 0.2.0a7`](https://pypi.org/project/bankai-auto-arima/0.2.0a7/) publicada (bump em [`27d8dfa`](https://github.com/breno-jesus-fernandes/bankai-auto-arima/commit/27d8dfa), [PR #6](https://github.com/breno-jesus-fernandes/bankai-auto-arima/pull/6), tag `v0.2.0a7`).
  - ~~Atualizar o pin do benchmark de `==0.2.0a6` para `==0.2.0a7`.~~ **Feito em `20/12/2026`:** merge [`56800f1`](https://github.com/breno-jesus-fernandes/bankai-auto-arima-benchmark/commit/56800f1) ([benchmark PR #2](https://github.com/breno-jesus-fernandes/bankai-auto-arima-benchmark/pull/2)).
  - ~~Fixar na imagem Docker a mesma versão do oráculo da Etapa 1 (R 4.6.1 + `forecast 9.1.0`).~~ **Feito em `20/12/2026`:** merge [`56800f1`](https://github.com/breno-jesus-fernandes/bankai-auto-arima-benchmark/commit/56800f1) (CI [run `50561382058`](https://github.com/breno-jesus-fernandes/bankai-auto-arima-benchmark/actions/runs/50561382058)).
  - ~~Reexecutar o smoke em `M3 Monthly` em ambiente com acesso ao `zenodo.org`.~~ **Feito em `22/12/2026`:** [`becd959`](https://github.com/breno-jesus-fernandes/bankai-auto-arima-benchmark/commit/becd959) (`verification/smoke-m3-monthly-r461/summary.md`: 1.428 séries nos 3 motores com R 4.6.1 / `forecast 9.1.0`; `bankai_exact` `MASE 0,8669` vs `r_exact 0,8677`, Wilcoxon TOST `p = 1,18e-98`, `bankai_exact` no MCS com `p = 1,000` enquanto `sf_exact` é eliminado `p = 0,068`).
- [x] **3.1 — `[MELHORIA SOBRE A PROPOSTA ORIGINAL — Furos #02, #09 e #10]` Paridade de Ordem Fixa e Auditoria Tripla (`R` × `statsforecast` × `bankai`):**
  - Concluída nas 11 bases (`M1` Y/Q/M, `M3` Y/Q/M, `TourismSmall`, `TourismLarge`, `M4 Q/M`, `VN1`) totalizando **26.288 ajustes de ordem fixa** e auditoria tripla com **R 4.6.1 / `forecast 9.1.0`** (`verification/parity-etapa3-m1m3-r461/summary.md` e `verification/audit-etapa3-m1m3-r461/summary.md`, commit [`becd959`](https://github.com/breno-jesus-fernandes/bankai-auto-arima-benchmark/commit/becd959)).
  - Em `M1 + M3` (`10.908` ajustes): `bankai` vs R tem mediana de `|Δ log L| = 1,18e-05` (`ML`, 89,8% `<= 1e-3`, 96,2% `<= 0,1`) e `1,32e-05` (`CSS-ML`, 86,7% `<= 1e-3`), contra `statsforecast` vs R com mediana `0,1379` (`CSS-ML`) e `7,2470` (`ML`).
  - Confirmado diretamente no R 4.6.1 em `Y49` (`R: d=2 (0,2,0) AICc=190,9886` = `bankai: d=2 (0,2,0) AICc=190,9886` vs `sf: d=1`) e `Y168` (`R: d=2` = `bankai: d=2` vs `sf: d=1`).
- [x] **3.1b — Corrigir no `bankai-auto-arima` a divergência de `nsdiffs` para `n <= 2m`:** corrigido com TDD em [`6d15e20`](https://github.com/breno-jesus-fernandes/bankai-auto-arima/commit/6d15e20) (`src/stationarity.rs` `n <= 2 * m` + `tests/test_stationarity_v2.py`; 32 Rust + 34 Python, 99% cov). Reauditoria em `TourismSmall` subiu concordância `nsdiffs` com o R de `31,5%` para **`100,0%` (89/89)** e ordem completa de `29,2%` para **`86,5%`** (vs `71,9%` do `statsforecast`).
- [x] **3.1c — Investigar as duas anomalias do `statsforecast` medidas no `3.1`:** **causa-raiz única provada em `statsforecast/arima.py`**: `armafn` passa `mod["Pn"]` por referência ao kernel C++ `_arima.arima_like`, que sobrescreve `Pn` in-place; na avaliação seguinte, `upARIMA` restaura apenas `Pn[:r, :r]`, deixando o bloco difuso `Pn[r:, r:]` (`kappa = 1e6`) zerado (`~1e-23`), o que causa simultaneamente (i) BFGS `status = 2` em 92%–100% dos ajustes `d+D >= 1` e estagnação em `0` no `ML` puro, e (ii) inflação de `+0,50` por `d=1` e `+14..20` em `D=1, m=52` na `VN1` (`nu` salta de `n - d - sD` para `n`).
- [x] **3.2 — Experimento de Ablação Fatorial e Fronteira de Pareto (Seção 7):**
  - **ARM64 local (`M3 Quarterly` 756 séries, 42 trials + `M3 Monthly` 1.428 séries, [`becd959`](https://github.com/breno-jesus-fernandes/bankai-auto-arima-benchmark/commit/becd959)):** runtime 1c `9,85×` vs `sf` / `6,72×` vs R; CSS+top-3 `+2,21×` (`M3-Q`) e `+3,59×` (`M3-M`); fronteira de Pareto `nmodels ∈ {10..94}` dominada pelo `bankai`.
  - **AWS `c7a.8xlarge` (32 cores físicos AMD EPYC, SMT off, [`9dd8a84`](https://github.com/breno-jesus-fernandes/bankai-auto-arima-benchmark/commit/9dd8a84), `verification/ablation-etapa3-amd32/summary.md`):**
    - Curva `1 → 32` cores em igualdade algorítmica estrita (`exact`): `bankai_exact` `7,84s → 0,42s` vs `sf_exact` `123,43s → 4,95s` (**`15,75×`** em 1c, **`14,48×`** em 8c) vs `r_exact` `86,35s → 4,57s` (**`11,02×`** em 1c, **`11,67×`** em 8c), Wilcoxon TOST `p = 1,67e-78` vs R, todos no MCS (`p >= 0,705`).
    - **Memória física real (`PSS`) em 32 cores:** `bankai_exact = 92,0 MiB` (`87,8 → 92,0 MiB` de 1 a 32c) vs `sf_exact = 567,6 MiB` (`6,17×`; soma de RSS legada = `5.012 MiB`, comprovando **`8,83×` de sobrecontagem**) vs `r_exact = 5.150,3 MiB` (**`56,0×`**).
- [x] **3.3 — `[MELHORIA SOBRE A PROPOSTA ORIGINAL — Furos #01, #04, #05 e #13]` Reenquadramento Honesto da Tese e Pré-Registro Escalonado (`PREREGISTRATION.md`):**
  - Gravada nota [`decisions/01-posicionamento-pos-ablacao.md`](decisions/01-posicionamento-pos-ablacao.md) com os dois regimes separados e a nova narrativa da Seção 6.
  - Commitado [`PREREGISTRATION.md`](https://github.com/breno-jesus-fernandes/bankai-auto-arima-benchmark/blob/main/PREREGISTRATION.md) em [`becd959`](https://github.com/breno-jesus-fernandes/bankai-auto-arima-benchmark/commit/becd959) com margens `Δ_TOST` (`±0,02` estrito / `±0,05` prático em `MASE`, sem `sMAPE` em M5/VN1), protocolo escalonado (`5 reps < 5 min`, `3 reps` + timeout `4h` multi-hora) e exclusão de `< 1s` e recortes `1k`.
- [x] **3.4 — `[MELHORIA SOBRE A PROPOSTA ORIGINAL — Furo #17]` Registrar sessão prospectiva** em [`SESSION_LOG.md`](SESSION_LOG.md).

### 3. Quais itens do Esqueleto ela cumpre
- **Seção 1 (Posicionamento pós-ablação), Seção 3 (Tabela de divergências), Seção 6 (Paridade com ordens fixadas) e Seção 7 inteira (De onde vem o ganho — ablação).**
- **Tabela 2 (*"Estimador correto"* e *"Origem do ganho"*) & Ideias Adicionais (*"Margens pré-registradas"* e *"Fronteira de Pareto"*).**

### 4. Evidência de que foi cumprida com sucesso
- CSVs e tabelas da Ablação Fatorial e da Paridade de Ordem Fixa auditados com a fração exata do speedup por fator (`runtime`, `paralelismo`, `CSS`).
- Nota `decisions/01-posicionamento-pos-ablacao.md` gravada no `bankai-auto-arima-knowledge` e `PREREGISTRATION.md` commitado no `bankai-auto-arima-benchmark` **antes** da Etapa 6, mais registro em [`SESSION_LOG.md`](SESSION_LOG.md).

---

## Etapa 4 — Piloto e Execução do Estudo de Caso com Orçamento Igual
**Status:** `CONCLUÍDA` (22/12/2026, `TourismLarge` 555 nós + hierarquia completa `M5` 42.840 nós em AWS `c7a.8xlarge`) · **Repositório:** `bankai-auto-arima-benchmark`

### 1. Atividade a ser cumprida
**`[MELHORIA SOBRE A PROPOSTA ORIGINAL — Furo #16]`** Substituir a cláusula frágil do Esqueleto (*"escolher uma pergunta que mude de resposta; se não mudar, reduzir a 1 parágrafo"*, que deixaria o artigo vulnerável a rejeição por falta de utilidade prática no IJF) por um **piloto decisório curto entre dois desenhos concretos**, executando de forma completa aquele em que o ganho computacional comprovadamente melhora a decisão ou acurácia de previsão sob orçamento fixo.

### 2. Quais itens precisam ser feitos para alcançar
- [x] **4.1 — `[MELHORIA SOBRE A PROPOSTA ORIGINAL — Furo #16]` Piloto Decisório Rápido:** executado via `scripts/run_case_study_pilot_etapa4.py` comparando Candidato A (`M3 Monthly`, $N=200$, $K=10$ origens móveis vs $K=1$) contra Candidato B (`TourismLarge`, 555 nós, 8 níveis). **Vencedor decisivo: Candidato B** (no Candidato A, `AutoARIMA` já vence com 100% de hit-rate mesmo em $K=1$; no Candidato B, estimar todos os 555 nós com `bankai` leva **`15,13 s`** contra **`24,51 s`** do `statsforecast` em apenas 35 nós agregados, reduzindo o `MASE` global de **`1,0396`** para **`0,8974`** em `Bottom-Up` (`-13,7%`) e **`0,9410`** em `MinT WLS-struct`, com quedas de `-17%` a `-45%` nos níveis intermediários).
- [x] **4.2 — Execução Completa do Caso Vencedor (`TourismLarge` 555 nós + `M5` 42.840 nós na AWS `c7a.8xlarge`):**
  - `TourismLarge` (555 nós, 8 níveis, `verification/case-study-etapa4-local/`): `bankai` nos 555 nós (`15,13 s`) vs `sf` nos 35 agregados (`24,51 s`), reduzindo `MASE` global de `1,0396` → `0,8974` (`-13,7%`, Bottom-Up) e `-17%` a `-45%` nos níveis intermediários (`MinT WLS-struct`), com figura vetorial `figure_section8_case_study.pdf`.
  - **`M5` completa (42.840 nós em 12 níveis, AWS `c7a.8xlarge` 32 cores, [`9dd8a84`](https://github.com/breno-jesus-fernandes/bankai-auto-arima-benchmark/commit/9dd8a84), `verification/case-study-etapa4-m5-amd32/summary.md`):** `bankai` estimou **todos os 42.840 nós em `564,94 s` (9,4 min)**; nos níveis granulares de produto (`L10_Item` 3.049 nós e `L11_Item_State` 9.147 nós), `bankai` Bottom-Up supera `sf` Top-Down (`L10` MASE `1,3149` vs `1,3805`, WAPE `36,55%` vs `38,77%`), enquanto nos níveis agregados (`L1–L9`) o Bottom-Up puro acumula viés de zeros intermitentes (`bankai Base` nos agregados já acompanha o `sf`: `0,78–0,92`), demonstrando empiricamente o valor da estimação completa em 12 níveis para reconciliação ótima.
- [x] **4.3 — `[MELHORIA SOBRE A PROPOSTA ORIGINAL — Furo #17]` Registrar sessão prospectiva** em [`SESSION_LOG.md`](SESSION_LOG.md).

### 3. Quais itens do Esqueleto ela cumpre
- **Seção 8 (Estudo de caso: o que o speedup compra), Tabela 2 (*"Utilidade prática"*) e Ideia Adicional (*"Reconciliação hierárquica na M5"*).**
- **Críticas #3 (*"É engenharia. Qual é a contribuição científica?"*) e #13 (*"ARIMA é método antigo. Por que importa?"*).**

### 4. Evidência de que foi cumprida com sucesso
- Decisão documentada em [`decisions/02-estudo-de-caso-secao8.md`](decisions/02-estudo-de-caso-secao8.md) no `bankai-auto-arima-knowledge`.
- CSVs brutos e figura vetorial `figure_section8_case_study.pdf` commitados em `bankai-auto-arima-benchmark/verification/case-study-etapa4-local/`, demonstrando redução de `-13,7%` em `MASE` global sob orçamento computacional menor (`15,13 s` vs `24,51 s`), mais registro em [`SESSION_LOG.md`](SESSION_LOG.md).

---

## Etapa 5 — Congelamento da Release Estável, Governança MIT e Suíte Diferencial
**Status:** `CONCLUÍDA` (22/12/2026 · Tag `v1.0.0`, commit [`7c4993e`](https://github.com/breno-jesus-fernandes/bankai-auto-arima/commit/7c4993e)) · **Repositório:** `bankai-auto-arima`

### 1. Atividade a ser cumprida
**`[MELHORIA SOBRE A PROPOSTA ORIGINAL — Furo #14]`** *No Plano Estratégico inicial, esta etapa vinha na Fase 1 (antes do R e da Ablação), criando alto risco de retrabalho.* Agora posicionada no momento correto — após toda a matemática e paridade contra o R estarem validadas nas Etapas 1–3 — promove o `bankai-auto-arima` para **versão estável única (`v1.0.0`)**, formaliza a proveniência *clean-room* MIT, publica a suíte diferencial reutilizável e consolida os dados auditáveis da Seção 9.

### 2. Quais itens precisam ser feitos para alcançar
- [x] **5.1 — Proveniência Limpa e Documentação de Escopo:**
  - Criado `PROVENANCE.md` declarando a implementação *clean-room* em Rust puro (Hyndman & Khandakar 2008, Gardner et al. 1980 AS 154, Jones 1980, Cleveland et al. 1990, Monahan 1984, Nocedal & Wright 2006) e zero derivação de código GPL.
  - Documentados explicitamente em `README.md`, `PROVENANCE.md` e `docs/api.md` os recursos compatíveis e os **explicitamente não suportados** na `v1.0.0` (exógenos `X`/`X_df` no motor Rust e wrapper conformal `prediction_intervals`).
- [x] **5.2 — Maturidade Open-Source e Docs Hospedadas:**
  - Adicionados `CONTRIBUTING.md`, `CHANGELOG.md`, `CITATION.cff`, `mkdocs.yml`, `docs/{index,api,differential-suite,section9_audit}.md` e workflow `.github/workflows/docs.yml` (GitHub Pages).
- [x] **5.3 — `[MELHORIA SOBRE A PROPOSTA ORIGINAL — Furo #17]` Suíte Diferencial Pública & Dados 100% Auditáveis da Seção 9 (Passado Git + Log Prospectivo):**
  - Criado `scripts/extract_section9_audit.py` gerando `docs/section9_audit.csv` e `docs/section9_audit.md` diretamente do histórico Git (`v0.1.0a1 → v1.0.0`: 30 commits, `6.321` LOC Rust, `618` LOC Python, `914` LOC testes, 32 testes Rust + 34 Python com 99% de cobertura) + taxonomia objetiva de bugs capturados pelo oráculo + `SESSION_LOG.md` prospectivo.
  - Documentada a suíte diferencial reutilizável em `docs/differential-suite.md`.
- [x] **5.4 — Publicar Release Estável Única (`v1.0.0`):**
  - Promovido classificador PyPI para `Development Status :: 5 - Production/Stable` em `pyproject.toml`, `Cargo.toml` e `__init__.py`; commit [`7c4993e`](https://github.com/breno-jesus-fernandes/bankai-auto-arima/commit/7c4993e) e tag [`v1.0.0`](https://github.com/breno-jesus-fernandes/bankai-auto-arima/releases/tag/v1.0.0) enviados ao GitHub (disparando CI multiplataforma, SBOM, atestações e Trusted Publishing para o PyPI).

### 3. Quais itens do Esqueleto ela cumpre
- **Seção 3 (API compatível e não-suportados), Seção 4 (Versão única do pacote), Seção 9 (Processo de desenvolvimento com LLM + Oráculo Diferencial) e Ideia Adicional (*"Suíte diferencial como artefato"*).**
- **Tabela 2 (*"Processo com LLM auditável"*), Críticas #9, #10 e #11 dos revisores e requisitos formais da trilha JMLR MLOSS.**

### 4. Evidência de que foi cumprida com sucesso
- Commit [`7c4993e`](https://github.com/breno-jesus-fernandes/bankai-auto-arima/commit/7c4993e) e tag `v1.0.0` na `main` do `bankai-auto-arima` com `cargo test` (32 passed), `pytest --cov` (34 passed, **99% cov**), `cargo deny` limpo e `benchmarks/ci_gate.py` aprovado (`4.21x`).
- `PROVENANCE.md`, `CONTRIBUTING.md`, `CITATION.cff`, `CHANGELOG.md`, `mkdocs.yml`, `docs/` e `.github/workflows/docs.yml` na `main`.
- `docs/section9_audit.csv` e `docs/section9_audit.md` gerados por `scripts/extract_section9_audit.py` combinando histórico Git objetivo + [`SESSION_LOG.md`](SESSION_LOG.md).

---

## Etapa 6 — Campanha Definitiva em Escala, 2ª Arquitetura ARM, Replicação 1-Comando e DOI
**Status:** `CONCLUÍDA` (22/12/2026 · Tag `v1.0.0-paper` no benchmark, 534 trials 100% travados em `bankai-auto-arima==1.0.0`) · **Repositório:** `bankai-auto-arima-benchmark`

### 1. Atividade a ser cumprida
Executar a **campanha científica definitiva** exclusivamente na tag estável congelada na Etapa 5, aplicando o protocolo pré-registrado da Etapa 3 (memória física `PSS`, repetições escalonadas, `MASE`+`MCB`+`MSIS`+`MCS`, inclusão de `R` e `statsforecast` exato/aproximado), segunda arquitetura ARM64, casos de borda, exportação 100% automatizada de `.tex`/`.pdf` e arquivamento com DOI no Zenodo.

### 2. Quais itens precisam ser feitos para alcançar
- [x] **6.1 — `[MELHORIA SOBRE A PROPOSTA ORIGINAL — Furos #03, #04, #05, #06, #11, #12 e #13]` Campanha Principal Blindada em `c7a.8xlarge` (32 cores AMD EPYC, SMT off):**
  - Rodadas todas as **12 bases completas** (`M1` Y/Q/M, `M3` Y/Q/M, `Tourism` S/L com 5 repetições × 6 perfis = 240 trials; `M4 Quarterly` 24k, `M4 Monthly` 48k, `M5 Full` 30.490 e `VN1 Full` 15.053 = **122.012 séries reais completas**) coletando **`PSS` (`smaps_rollup`) / `cgroup`**, `MASE`, métricas nativas, cobertura/`MSIS` (80% e 95%) nos motores `bankai`, `statsforecast` e `R forecast 9.1.0`.
- [x] **6.2 — Escala de Núcleos, Casos de Borda, 2ª Arquitetura ARM64 e Custo Financeiro:**
  - Curva `[1, 2, 4, 8, 16, 32]` cores em `v1.0.0` (72 trials em `c7a.8xlarge`, 3 reps).
  - Generalização em **ARM64** em dois hosts: **Apple Silicon M1** (8 cores, 96 trials) e **AWS Graviton3 `c7g.8xlarge`** (32 cores, 107 trials, imagem ECR nativa `linux/arm64`).
  - Bateria dedicada de **36 casos de borda** em 6 regimes ($n \in [1, 10]$, constantes, degraus, zeros intermitentes até 98%, outliers $\pm 10^9$ e `NaN`s): **36/36 (100,0% OK)** nos 3 motores (`verification/campaign-v100/edge_cases/`).
  - Conversão automática de núcleos-hora em **USD por 1.000 séries** sob demanda AWS em `paper_artifacts/tables/tab_main_speed_memory.tex`.
- [x] **6.3 — Automação "Zero Número Manual", Réplica Limpa e DOI Zenodo:**
  - Criado `make replicate-paper` (`bankai-arima-paper-export`) exportando `paper_artifacts/tables/*.tex`, `figures/*.pdf` e `manifest_replicate_paper.json` com SHA-256 e trava de versão (`all_locked: true`, `n_trials: 534`, `versions_found: ["1.0.0"]`).
  - Release `v1.0.0-paper` publicada no GitHub (`bankai-auto-arima-benchmark`) pronta para minting automático do DOI via webhook Zenodo.
- [x] **6.4 — `[MELHORIA SOBRE A PROPOSTA ORIGINAL — Furo #17]` Registrar sessão prospectiva** (incluindo coluna `Modelo / Ferramenta`) em [`SESSION_LOG.md`](SESSION_LOG.md).

### 3. Quais itens do Esqueleto ela cumpre
- **Seção 4 (Comando único de replicação), Seção 5 inteira (Tempo, memória e escala), Seção 6 inteira (Equivalência, MCB/MCS e intervalos) e Material Suplementar.**
- **Tabela 2 (*"Mais rápido em escala"*, *"Menos memória"*, *"Escala com núcleos"*, *"Robustez"*, *"Replicável"*), Ideias Adicionais (*"Custo em dinheiro"*, *"Segunda arquitetura"*) e Críticas #5, #6, #7 e #12.**

### 4. Evidência de que foi cumprida com sucesso
- 100% dos JSONs da campanha exibindo a mesma versão estável única do `bankai-auto-arima` e timestamps posteriores ao `PREREGISTRATION.md`.
- Todos os arquivos `tables/*.tex` e `figures/*.pdf` gerados via script sem edição manual, DOI do Zenodo emitido e sessão registrada em [`SESSION_LOG.md`](SESSION_LOG.md).

---

## Etapa 7 — Adaptação e Redação do Manuscrito e Seminário no Repositório LaTeX
**Status:** `PRÓXIMA` · **Repositório:** `Working_paper_ML_optimization`

### 1. Atividade a ser cumprida
Adaptar o template modular LaTeX `brunolbcavalcante/Working_paper_ML_optimization` para ~20 páginas e redigir o manuscrito (`paper.tex`) e os slides Beamer 16:9 (`seminar.tex`) na ordem inversa estrita do Esqueleto, incorporando todas as melhorias narrativas e metodológicas consolidadas nas Etapas 0–6.

### 2. Quais itens precisam ser feitos para alcançar
- [ ] **7.1 — Infraestrutura LaTeX e Bibliografia Conferida:**
  - Configurar `shared/metadata.tex`, macros SARIMA/Kalman/métricas em `shared/math.tex` e organizar `paper/sections/` + Apêndices A, B e C.
  - Popular `shared/references.bib` com as 24+ referências do Esqueleto + Gneiting & Raftery (2007, `MSIS`), conferindo volume, número, páginas e DOI de todas as não marcadas com `(v)`.
- [ ] **7.2 — Ordem Estrita de Escrita (Incorporando as Melhorias sobre a Proposta Original):**
  1. Integrar `tables/*.tex` e `figures/*.pdf` gerados por script + **Figura vetorial do fluxo de busca** + **Tabela de divergências algorítmicas (`R` vs `statsforecast` vs `bankai`)**;
  2. Redigir **Seção 7 (Ablação)**, **Seção 6 (`[MELHORIA — Furos #02, #03, #04, #05, #06]`: paridade de ordem fixa, `TOST` robusto em `MASE`, `MCB`, `MCS` cross-sectional, `MSIS` 80/95% e auditoria dos 3 bugs da baseline Python)**, **Seção 5 (`[MELHORIA — Furos #11 e #13]`: tempo sem inflação `< 1s`, memória física `PSS` com M4 Monthly na capa e escala 2–32 cores + ARM)** e **Seção 8 (`[MELHORIA — Furo #16]`: estudo de caso vencedor do piloto)**;
  3. Redigir **Seção 3 (Desenho do Software)**, **Seção 4 (Protocolo Experimental)** e **Seção 9 (`[MELHORIA — Furo #17]`: Engenharia Guiada por Oráculo Diferencial — Níveis 1 e 2 com histórico Git objetivo, tabela de taxonomia de bugs por camada de detecção `(A) Unit Differential` / `(B) Scale Accuracy` / `(C) Triple Audit vs R`, dados prospectivos reais com `Modelo / Ferramenta` de `SESSION_LOG.md`, limites explícitos de não-determinismo + amostra $N=1$, e Declaração de IA)**;
  4. Redigir **Seções 10–11 (Limitações francas e Conclusão em 3 frases atadas às tabelas)**;
  5. Redigir **Seção 1 (Introdução)** e **Seção 2 (Contexto e Trabalhos Relacionados com tabela comparativa `forecast`, `statsforecast`, `pmdarima`, `sktime`, `fable`)**;
  6. **`[MELHORIA SOBRE A PROPOSTA ORIGINAL — Furo #01]`** Redigir **Título (pelo problema)** e **Resumo em 4 frases (~150 palavras)** separando com transparência o speedup em igualdade algorítmica estrita (+ `20×+` menos RAM física) do ganho combinado CSS + refit MLE top-3.
- [ ] **7.3 — Sincronizar Apresentação Beamer (`seminar.tex`), Testar Anonimização e Fechar Log:**
  - Popular `presentation/sections/01..07.tex` e `backup/backup.tex` reutilizando os mesmos fragmentos `tables/*.tex` e `figures/*.pdf`.
  - Compilar `paper.tex` com `\anonymousfalse` e `\anonymoustrue` verificando zero placeholders, zero warnings bibliográficos e zero vazamento de identidade no modo duplo-cego, registrando a sessão final em [`SESSION_LOG.md`](SESSION_LOG.md).

### 3. Quais itens do Esqueleto ela cumpre
- **Seção 1 inteira do Esqueleto (Título/Resumo, Seções 1 a 11, Apêndices/Suplemento e Ordem de Escrita) e Seção 5 do Esqueleto (Leituras conferidas).**

### 4. Evidência de que foi cumprida com sucesso
- `paper.pdf` (~20 páginas) e `seminar.pdf` (16:9) compilados sem erros nem placeholders, com 100% dos números do texto vindos de `tables/*.tex`.
- Checklist das 13 críticas da pág. 3 do Esqueleto + **todos os 17 itens da Matriz de Melhorias abaixo** conferidos com indicação da página/tabela correspondente no PDF final.

---

## Etapa 8 — Estratégia Double-Blind, Submissão ao IJF e Artigos Derivados
**Status:** `PENDENTE` · **Repositórios:** `Working_paper_ML_optimization` e `bankai-auto-arima-knowledge`

### 1. Atividade a ser cumprida
**`[MELHORIA SOBRE A PROPOSTA ORIGINAL — Furo #15]`** *Na proposta original, contava-se com prorrogação da chamada especial do IJF (encerrada em 31/10/2026) e sugeria-se postar arXiv + abrir issues públicas antes de submeter anônimo ao IJF, criando atrito direto com a revisão duplo-cega.* Esta etapa conduz a submissão à **trilha regular do IJF** protegendo rigorosamente o anonimato duplo-cego e coordenando o timing correto do preprint, do contato com mantenedores upstream e dos derivados (*Foresight*, *JSS* e *MLOSS*).

### 2. Quais itens precisam ser feitos para alcançar
- [ ] **8.1 — `[MELHORIA SOBRE A PROPOSTA ORIGINAL — Furo #15]` Verificação Formal Double-Blind × Preprint no *Guide for Authors* do IJF:**
  - Confirmar nas instruções vigentes da Elsevier/IJF na semana da submissão a política exata sobre preprints no arXiv em revisão duplo-cega e montar repositório/pacote suplementar **100% anonimizado** (sem menção a `bankai-*` ou links pessoais no PDF e nos scripts submetidos) para a equipe de reprodutibilidade (Boylan et al., 2015).
- [ ] **8.2 — Submissão Principal à Trilha Regular do IJF (e Preprint / Contato Upstream no Timing Compatível):**
  - Formatar no modelo Elsevier do IJF (abertura pela pergunta substantiva de previsão; Seções 6, 7 e 8 no centro; Seção 3 em 2 páginas) e protocolar a submissão.
  - Respeitando estritamente a janela permitida confirmada em `8.1`, publicar o Working Paper no arXiv e enviar comunicação construtiva/PR aos mantenedores do `statsforecast` (reportando os 3 bugs identificados e propondo backend opcional upstream).
- [ ] **8.3 — Artigo Executivo (*Foresight* — IIF) e Contingência Imediata (*JSS* / *JMLR MLOSS*):**
  - Após o preprint público, redigir texto aplicado de 1.500–4.500 palavras **sem equações** focado em custo financeiro e operacional em escala para a *Foresight (IIF)*.
  - Manter prontos os cortes de adaptação rápida para **JSS** (artigo estatístico longo, gratuito/aberto) ou **JMLR MLOSS** (4 páginas) caso o editor do IJF redirecione por escopo de software *(substituindo SoftwareX como alternativa primária)*.

### 3. Quais itens do Esqueleto ela cumpre
- **Seção 4 do Esqueleto (Periódicos e como adaptar o paper a cada um) e Ideias Adicionais (*"Revisão amigável"* e *"Adoção a montante"*).**

### 4. Evidência de que foi cumprida com sucesso
- Submissão protocolada na trilha regular do IJF com pacote suplementar anônimo verificado.
- Preprint público no arXiv (no timing compatível com `8.1`) e rascunho da *Foresight* iniciado.

---

## Matriz de Verificação das 17 Melhorias sobre a Proposta Original

Para consulta rápida, todos os **17 furos** catalogados em `docs/Catalogo de Furos e Substituicoes Bankai AutoARIMA.pdf` estão incorporados nos seguintes pontos deste `PLAN.md`:

| ID | O Que Havia na Proposta Original | Melhoria Adotada Neste `PLAN.md` | Localização Exata |
| :---: | :--- | :--- | :--- |
| **#01** | Número de capa "~10×" atribuído só ao motor nativo | Separar no Resumo/texto o speedup em igualdade algorítmica estrita (+20×+ menos RAM física) do ganho combinado CSS + refit MLE top-3 | `Etapa 3 (3.3)` e `Etapa 7 (7.2.6)` |
| **#02** | Postura defensiva ("perde em 10/13 bases e +5% no M3-Yearly") | Virada para auditoria tripla (`R` × `statsforecast` × `bankai`) expondo 3 bugs de tradução e default `False` da baseline Python | `Etapa 0`, `Etapa 3 (3.1)` e `Etapa 7 (7.2.2)` |
| **#03** | DM/HLN + MCS sem eixo de painel definido e sem MCB | Adicionar `MCB` (Koning 2005) sobre ranks, formalizar `MCS` cross-sectional sem blocos em `unique_id` e retirar DM em $h$ curto | `Etapa 2 (2.4)` e `Etapa 6 (6.1)` |
| **#04** | `sMAPE` usado em equivalência (TOST) de M5 e VN1 (zeros) | Travar `MASE` universal + métrica nativa da competição, proibindo TOST sobre `sMAPE` em bases intermitentes | `Etapa 2 (2.4)` e `Etapa 3 (3.3)` |
| **#05** | TOST apenas na média bruta (vulnerável a 1 outlier $I(2)$ curto) | Pré-registrar TOST não-paramétrico de Hodges–Lehmann / Wilcoxon (mediana pareada) + análise de cauda | `Etapa 2 (2.4)` e `Etapa 3 (3.3)` |
| **#06** | Intervalos avaliados só por cobertura e largura separadas | Adicionar `MSIS` (Winkler Score escalado — *strictly proper scoring rule*) a 80% e 95% | `Etapa 2 (2.4)` e `Etapa 6 (6.1)` |
| **#07** | Código Rust com `m >= 12 && n >= 60` em `approximation=None` | Alinhar `src/fast_arima.rs:880` à regra canônica do R (`n > 150 \|\| m > 12`) | `Etapa 1 (TDD 1.1)` |
| **#08** | `AutoARIMA.fit(n_jobs=-1)` diferente de `StatsForecast.fit` | Selecionar sempre o primeiro vizinho canônico que melhora (*first-improvement*), garantindo igualdade bit-a-bit entre APIs | `Etapa 1 (TDD 1.2)` |
| **#09** | Sem API pública de ordem fixa, sem getters e sem `ML` puro | Expor ordem fixa com `method ∈ {"CSS-ML", "ML", "CSS"}` (incluindo `x0 = 0` para `ML`) + coeficientes + `n_models_evaluated` | `Etapa 1 (TDD 1.3)` |
| **#10** | Equivalência de `drift` vs `xreg=1:n` do R assumida sem teste | Auditar estado inicial $P_0$ de Gardner (1980) em `(1,1,1)+drift` e `(0,1,1)(0,1,1)[12]+drift` contra o R | `Etapa 1 (TDD 1.4)` e `Etapa 3 (3.1)` |
| **#11** | Memória medida somando `RSS` de 32 workers (conta 33× libs) | Medir memória física real no Linux via `PSS` (`/proc/[pid]/smaps_rollup`) + `cgroup memory.peak` | `Etapa 2 (2.3)` e `Etapa 6 (6.1)` |
| **#12** | "Incluir o R" sem regra de paralelismo nem fronteira de I/O | Worker R com `stepwise = TRUE` paralelizado entre séries (`mclapply`, `OMP_NUM_THREADS=1`) e I/O cronometrado à parte | `Etapa 2 (2.1)` e `Etapa 3 (3.2)` |
| **#13** | 5 repetições cegas em tudo (~60–80h AWS nas bases grandes) | Protocolo escalonado pré-registrado: 5 reps em `< 5 min` e 3 reps (timeout 4h) em multi-hora; sem `1k` no total e sem `< 1s` nas faixas | `Etapa 3 (3.3)` e `Etapa 6 (6.1)` |
| **#14** | Fase 1 do Plano antigo congelava `v1.0` + MkDocs antes do R | Ordem invertida corrigida: Etapas 1–4 validam código, R, ablação e estudo de caso; só a Etapa 5 congela release estável e docs | `Visão Rápida` e `Etapa 5` |
| **#15** | Esperança na chamada fechada (31/10/2026) + atrito double-blind | Foco na trilha regular do IJF + checagem formal double-blind Elsevier antes de publicar preprint/issues + suplemento anônimo | `Etapa 8 (8.1–8.3)` |
| **#16** | "Reduzir Seção 8 a 1 parágrafo se não mudar" + 11 extras | Piloto decisório na Etapa 4 (*Origem Móvel + MCS* vs *Hierarquia M5 42.840 nós*) + corte explícito de IPCA/SGS, JOSS, SoftwareX, CI histórico e Paper 2 | `Governança (Regra 5)` e `Etapa 4 (4.1)` |
| **#17** | Estimar "horas humanas" passadas de memória e sem log ativo | Histórico `a1→a6` 100% objetivo via Git/oráculo + [`SESSION_LOG.md`](SESSION_LOG.md) prospectivo ativo desde já nas Etapas 1 a 7 | `Governança (Regra 4)`, `Etapas 1–7` e `Etapa 5 (5.3)` |

---

## Registro Vivo de Mudanças de Premissas

| Data | Origem da Mudança | Premissa Antiga | Nova Diretriz Adotada no Plano |
| :--- | :--- | :--- | :--- |
| `18/12/2026` | Benchmark justo nas 8 bases leves (`a5b7961`) | O `bankai` teria `sMAPE`/`MASE` sistematicamente pior em 10/13 bases e erro próprio no `M3-Yearly`. | Em igualdade de `approximation`, o `bankai` vence em `MASE` em 6/8 bases leves; divergências em `M3-Yearly`/`TourismSmall` decorrem de 3 bugs de tradução no `statsforecast/arima.py` + default `approximation=False` no wrapper Python. |
| `20/12/2026` | Paridade de ordem fixa e auditoria tripla do item `3.1` (`bankai-auto-arima-benchmark@3e29105..0196ece`) | (a) Os 3 bugs de tradução do `statsforecast/arima.py` (Etapa 0) explicariam as divergências em `TourismSmall`, incluindo o "bug" `nsdiffs` com `len <= 2*m`; (b) a vantagem do `bankai` em `MASE` nessa base viria de corrigir a baseline; (c) o estimador do `statsforecast` seria numericamente equivalente ao do R com a ordem fixada. | (a) **Premissa corrigida:** a guarda `len(x) <= 2*m` do `statsforecast` **reproduz o R** (o `stl()` rejeita `n <= 2 * period` e o `nsdiffs` devolve 0; `D = 0` em 89/89 séries no R e no `statsforecast`). Quem diverge do R em `TourismSmall` é o `bankai` (`D = 1` em 61/89). O item da Etapa 0 passa de 3 para **2 bugs de tradução ainda não confirmados no R** (`ndiffs` e `maInvert`, que dependem do M3). (b) O `MASE` menor do `bankai` em `TourismSmall` vem dessa divergência, não de correção da baseline: criado o item **3.1b** e proibido citar `TourismSmall` como vitória de acurácia enquanto ele estiver aberto. (c) Com a ordem fixada, `bankai` e R concordam (mediana de $\lvert\Delta \log L\rvert$ de 1,7e-05; 81% a 83% dentro de 1e-3), mas o `statsforecast` não (mediana de 0,36 em `CSS-ML` e 9,45 em `ML`; otimizador com status não nulo na maioria dos ajustes): criado o item **3.1c**. A narrativa da Seção 6 muda de "3 bugs na baseline" para "estimador do `bankai` equivalente ao R; estimador do `statsforecast` com falhas de convergência medidas". |
| `19/12/2026` | Execução da Etapa 2 (`bankai-auto-arima-benchmark@5c73ac6..6a746b7`) | (a) O benchmark já estaria na versão do `bankai` com as correções da Etapa 1; (b) a imagem teria o mesmo R do oráculo; (c) os 3 motores seriam igualmente reprodutíveis entre máquinas; (d) todas as etapas avançariam com AWS disponível. | (a) O pin do benchmark segue em `0.2.0a6` (sem `9377034`): criado o item **3.0** exigindo release + bump antes da paridade de ordem fixa. (b) Imagem Debian traz R 4.2.2 + `forecast 8.20` contra `forecast 9.1.0` do oráculo: fixar versão no item **3.0**. (c) `statsforecast` **não** é bit-reprodutível entre CPUs (`MASE` `1,2178` local vs `1,2204` no runner do CI em `TourismSmall`), enquanto `bankai` e R deram valores idênticos até a 4ª casa decimal: reportar na Seção 4 e sempre comparar acurácia na mesma máquina. (d) Itens que exigem conta AWS viram `[TODO — requer conta AWS]` (Regra 7) e não bloqueiam os demais. |
| `19/12/2026` | Auditoria Red-Team & Catálogo de 17 Substituições (`ed284b5`) | Lançar `v1.0.0` e MkDocs na Fase 1 *antes* de rodar o R e a Ablação; usar soma de `RSS`, TOST em `sMAPE` nas 13 bases, 5 repetições em runs de 3h e reconstruir horas passadas de memória. | Incorporadas e etiquetadas as **17 melhorias sobre a proposta original** (`[MELHORIA — Furo #01..#17]`), incluindo reordenação das etapas, `PSS`/cgroup, `MASE`+`MCB`+`MSIS`, piloto da Seção 8 e criação imediata de `SESSION_LOG.md` prospectivo. |
