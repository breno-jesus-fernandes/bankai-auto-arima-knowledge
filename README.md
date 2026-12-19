# Bankai AutoARIMA — Base de Conhecimento Privada

Repositório privado de organização científica, decisões metodológicas, auditorias críticas (*red-team*) e coordenação entre as três frentes do projeto:

1. **Biblioteca:** [`breno-jesus-fernandes/bankai-auto-arima`](https://github.com/breno-jesus-fernandes/bankai-auto-arima)
2. **Benchmark:** [`breno-jesus-fernandes/bankai-auto-arima-benchmark`](https://github.com/breno-jesus-fernandes/bankai-auto-arima-benchmark)
3. **Working Paper & Seminário:** [`brunolbcavalcante/Working_paper_ML_optimization`](https://github.com/brunolbcavalcante/Working_paper_ML_optimization)

---

## Bússola de Execução (Plano Mestre Vivo)

- **[`PLAN.md`](PLAN.md)** — Plano mestre vivo estruturado etapa por etapa nas 4 dimensões obrigatórias, com todas as **17 melhorias sobre a proposta original** explicitamente etiquetadas (`[MELHORIA SOBRE A PROPOSTA ORIGINAL — Furo #01..#17]`):
  1. *Atividade a ser cumprida*
  2. *Quais itens precisam ser feitos para alcançar*
  3. *Quais itens do Esqueleto ela cumpre*
  4. *Evidência de que foi cumprida com sucesso*
- **[`SESSION_LOG.md`](SESSION_LOG.md)** — Log prospectivo ativo de sessões, testes diferenciais e bugs capturados em tempo real (insumo auditável da Seção 9).
- **Etapa Concluída:** `Etapa 0` (Benchmark justo nas 8 bases leves completas + Auditoria Red-Team).
- **Próxima Tarefa Ativa:** **`Etapa 1` — Correções Algorítmicas, Determinismo e API de Ordem Fixa no Rust (`bankai-auto-arima`)**.

---

## Documentos de Base (`docs/`)

- [`docs/Esqueleto paper bankai-auto-arima.pdf`](docs/Esqueleto%20paper%20bankai-auto-arima.pdf) — Esqueleto original do artigo (20 páginas), afirmações, críticas de revisores, periódicos e leituras.
- [`docs/Plano Estrategico Bankai AutoARIMA.pdf`](docs/Plano%20Estrategico%20Bankai%20AutoARIMA.pdf) — Primeiro plano operacional integrando biblioteca, benchmark e repositório LaTeX.
- [`docs/Analise Critica Esqueleto e Plano Bankai AutoARIMA.pdf`](docs/Analise%20Critica%20Esqueleto%20e%20Plano%20Bankai%20AutoARIMA.pdf) — Auditoria crítica (*Red-Team / Referee #2*) que originou a reorganização registrada em [`PLAN.md`](PLAN.md).
- [`docs/Catalogo de Furos e Substituicoes Bankai AutoARIMA.pdf`](docs/Catalogo%20de%20Furos%20e%20Substituicoes%20Bankai%20AutoARIMA.pdf) — Mapa *De → Furo → Proposta de Substituição* detalhando os 17 furos e os itens retirados do escopo do Paper 1.
