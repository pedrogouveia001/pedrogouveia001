# Pedro Henrique Gouveia de Souza

**AI Engineer & Backend Python — LLMs · Agentes · MCP · RAG · FastAPI · PostgreSQL · AWS**

Recife, Pernambuco, Brasil (remoto ou Recife)
[LinkedIn](https://www.linkedin.com/in/pedro-gouveia-7b81471b8) · [E-mail](mailto:pedrogouveia001@gmail.com)

---

### O que eu faço

Coloco backend Python e aplicações com LLM em produção: APIs em FastAPI, PostgreSQL bem modelado, agentes com ferramentas e testes que rodam contra banco real. Hoje trabalho num SaaS B2B multi-tenant (sob NDA) com FastAPI, PostgreSQL 16 e AWS, usando orquestração multiagente com Claude Code, servidores MCP próprios e revisão independente de código.

**Stack de trabalho**

| | |
| :--- | :--- |
| **IA & agentes** | Orquestração multiagente (Claude Code, subagentes) · Model Context Protocol (servidores MCP) · RAG · integração de APIs de LLM · gestão de contexto |
| **Backend** | Python 3.12 · FastAPI · Flask · SQLAlchemy 2 (async) · Pydantic v2 · Alembic · REST/OpenAPI · SSE · JWT + argon2 |
| **Banco** | PostgreSQL 16 (Row Level Security, pgvector, JSONB, LISTEN/NOTIFY) · MySQL · SQLite (FTS5) · modelagem de dados |
| **Teste & qualidade** | Pytest · pytest-asyncio · teste de integração contra banco real · Ruff |
| **Nuvem & entrega** | AWS (ECS Fargate, RDS, S3, CloudFront) · Docker · GitHub Actions · Git/GitHub (PR, CODEOWNERS) |
| **Também** | Node.js · React · TypeScript · NumPy · SciPy · Pandas · Delphi / Object Pascal |

---

### Projetos em destaque

**[claude-agent-coordinator](https://github.com/pedrogouveia001/claude-agent-coordinator)** — Node.js · Claude Code · MCP · 32 testes
Um coordenador Claude Code headless atrás de vários bots do Telegram: responde direto, delega para subagentes especializados ou distribui e sintetiza. Inclui um servidor MCP de permissão que decide, chamada a chamada, o que um agente de navegador pode fazer (allowlist de hosts e ações, frases proibidas), e um quadro compartilhado entre agentes protegido contra injeção de prompt.

**[Cerebrum-IA](https://github.com/pedrogouveia001/Cerebrum-IA)** — Python · FastAPI · SQLite FTS5 · LLM · Pytest
App de estudo que uso todo dia. Servidor FastAPI com repetição espaçada (FSRS), RAG local sem banco vetorial (PDFs → chunks → SQLite FTS5 com BM25, citando PDF e página) e um tutor com LLM que recebe os trechos recuperados e devolve ações estruturadas que o app aplica no banco.

**[rag-literature-portal](https://github.com/pedrogouveia001/rag-literature-portal)** — Node.js · OpenAlex API · D3.js · GitHub Actions · [site no ar](https://pedrogouveia001.github.io/rag-literature-portal/)
Portal bibliométrico da literatura de Retrieval-Augmented Generation. Um job semanal no GitHub Actions busca os dados na API do OpenAlex, desduplica por DOI e título, roda os testes e publica no GitHub Pages.

**[sad-mcdm-lib](https://github.com/criterial-br/sad-mcdm-lib)** — Python
Biblioteca unificada de decisão multicritério (AHP, BWM, ELECTRE, MACBETH, PROMETHEE, TOPSIS, VIKOR e outros) com simulação de Monte Carlo e relatório em PDF, com bindings em [R](https://github.com/criterial-br/sad-mcdm-r), [JavaScript](https://github.com/criterial-br/sad-mcdm-js), [C++](https://github.com/criterial-br/sad-mcdm-cpp), [Julia](https://github.com/criterial-br/sad-mcdm-julia) e [Java](https://github.com/criterial-br/sad-mcdm-java).

---

### Experiência

**Desenvolvedor Backend & AI Engineer (PJ)** — SaaS B2B sob NDA · jul/2026 – atual
- APIs REST em Python 3.12/FastAPI com SQLAlchemy 2 assíncrono e isolamento multi-tenant por Row Level Security no PostgreSQL; conformidade com a LGPD.
- Servidores MCP próprios e fluxos multiagente com Claude Code (subagentes especializados e etapa de revisão independente).
- Testes unitários e de integração com Pytest contra PostgreSQL real, Docker e deploy na AWS (ECS Fargate, RDS, CloudFront).

**Desenvolvedor de Software (P&D)** — CDSID/UFPE · fev/2022 – jul/2026
- Sistemas de apoio à decisão em Python/Flask e Delphi/IntraWeb com PostgreSQL e MySQL, usados em sessões reais de decisão.
- Motores numéricos e de otimização: simulação de Monte Carlo, NSGA-II e programação linear com lp_solve.
- **2 registros de software no INPI:** SADPF (BR512025000931-3, autor principal) e FITradeoff-CB-HE (512025006292-3, coautor).
- Produção derivada: capítulo na Springer Nature (LNBIP, 2025) · INFORMS Annual Meeting 2024 · 27th International Conference on MCDM 2024 · SBPO.

---

### Formação

- **Especialização em Engenharia de Software** — em andamento
- **Engenharia de Produção** — Universidade Federal de Pernambuco (2021 – 2025)
- **Técnico em Mecânica** — IFPE (2017 – 2022)

**Certificações:** CS50AI, CS50P, CS50x e CS50SQL (Harvard) · Artificial Intelligence Essentials V2 · Introduction to Cloud Computing · Linux Commands and Shell Scripting (IBM)

**Idiomas:** português (nativo) · inglês (leitura e escrita avançadas, conversação intermediária)

---

### Estatísticas do GitHub

<p align="center">
  <img src="./profile-summary-card-output/tokyonight/0-profile-details.svg" alt="Contribuições no GitHub" />
</p>
<p align="center">
  <img height="180em" src="./profile-summary-card-output/tokyonight/3-stats.svg" alt="Estatísticas do GitHub" />
  <img height="180em" src="./profile-summary-card-output/tokyonight/4-productive-time.svg" alt="Horário de commits" />
</p>
<p align="center">
  <img height="180em" src="./profile-summary-card-output/tokyonight/1-repos-per-language.svg" alt="Linguagens mais usadas por repositório" />
  <img height="180em" src="./profile-summary-card-output/tokyonight/2-most-commit-language.svg" alt="Linguagens mais usadas por commit" />
</p>
