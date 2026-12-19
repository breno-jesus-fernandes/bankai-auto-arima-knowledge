# Bankai AutoARIMA — Base de Conhecimento Privada

Repositório privado de organização científica, decisões metodológicas, auditorias críticas (*red-team*) e coordenação entre as três frentes do projeto:

1. **Biblioteca:** [`breno-jesus-fernandes/bankai-auto-arima`](https://github.com/breno-jesus-fernandes/bankai-auto-arima)
2. **Benchmark:** [`breno-jesus-fernandes/bankai-auto-arima-benchmark`](https://github.com/breno-jesus-fernandes/bankai-auto-arima-benchmark)
3. **Working Paper & Seminário:** [`brunolbcavalcante/Working_paper_ML_optimization`](https://github.com/brunolbcavalcante/Working_paper_ML_optimization)

## Documentos de Base (`docs/`)

- [`docs/Esqueleto paper bankai-auto-arima.pdf`](docs/Esqueleto%20paper%20bankai-auto-arima.pdf) — Esqueleto original do artigo (20 páginas), afirmações, críticas de revisores, periódicos e leituras.
- [`docs/Plano Estrategico Bankai AutoARIMA.pdf`](docs/Plano%20Estrategico%20Bankai%20AutoARIMA.pdf) — Plano operacional inicial integrando biblioteca, benchmark e repositório LaTeX.
- [`docs/Analise Critica Esqueleto e Plano Bankai AutoARIMA.pdf`](docs/Analise%20Critica%20Esqueleto%20e%20Plano%20Bankai%20AutoARIMA.pdf) — Auditoria crítica (*Red-Team / Referee #2*) confrontando ambos os documentos com o código Rust e com os resultados do benchmark justo em 4.469 séries.

## Decisões Abertas para Próxima Evolução

1. **Default algorítmico (`approximation=None`) e busca intra-série:** alinhamento com a regra canônica do R (`n > 150 || m > 12`) e invariância *first-improvement* entre `AutoARIMA.fit` e `StatsForecast.fit`.
2. **Política Double-Blind × Preprint:** ordem entre submissão duplo-cega ao *International Journal of Forecasting (IJF)* e publicação no *arXiv*.
3. **Estudo de Caso (Seção 8):** piloto entre *Origem Móvel + Estabilidade de Seleção* vs *Hierarquia Completa M5 (42.840 séries)*.
4. **Protocolo Estatístico Pré-Registrado (Seção 6):** `MASE` (TOST paramétrico e Hodges–Lehmann) + `MCB` (ranks Koning et al., 2005) + `MSIS` (intervalos 80% e 95%).
5. **Medição Física de Memória e Orçamento de Repetições:** adoção de `PSS` (`smaps_rollup` / `cgroup memory.peak`) no Linux e protocolo escalonado (5 repetições em runs `< 5 min`, 3 repetições em runs multi-hora).
