# Pedro Henrique Gouveia de Souza

**Mercado Financeiro, Crédito, Risco & Dados · Engenheiro de Produção (UFPE) · Modelagem Quantitativa, Portfólio, Python, SQL & Excel/VBA · ANBIMA CPA (Jan/2027)**

Recife, Pernambuco, Brasil (presencial/híbrido em Recife e RMR ou remoto no Brasil)
[LinkedIn](https://www.linkedin.com/in/pedro-gouveia-7b81471b8) · [E-mail](mailto:pedrogouveia001@gmail.com) · [Organização criterial-br](https://github.com/criterial-br)

---

### O que eu faço

Engenheiro de Produção pela UFPE com 4+ anos de atuação em modelagem quantitativa, seleção de portfólio, dados e sistemas de apoio à decisão em produção — direcionando minha carreira para o mercado financeiro e bancário (**Crédito, Risco, Dados/FP&A e Negócios/Relacionamento**).

No meu TCC na UFPE, apliquei modelagem quantitativa diretamente ao setor bancário, estruturando uma análise multicritério de investimentos com **20 bancos avaliados sob 11 critérios financeiros**. Estou em reta final para a certificação **ANBIMA CPA** (exame previsto para janeiro de 2027).

Hoje atuo (contrato PJ sob NDA estrito) na arquitetura de dados, backend, controles de acesso e automação de uma **plataforma SaaS B2B multi-tenant** em Python (FastAPI), PostgreSQL 16 e AWS, além de desenvolver sistemas multiagente, bots e servidores MCP próprios.

**Ferramentas & Stack**

| | |
| :--- | :--- |
| **Finanças, Risco & Decisão** | Análise de Crédito · Gestão de Riscos · Seleção de Portfólio · FP&A · Análise Fundamentalista (B3) · Decisão Multicritério (MCDM) |
| **Modelagem & Otimização** | Simulação de Monte Carlo · Programação Linear (`lp_solve`) · Algoritmos Genéticos Multiobjetivo (`NSGA-II`) · Análise de Sensibilidade |
| **Dados & Analytics** | Excel / VBA · SQL (PostgreSQL 16, MySQL, SQLite FTS5) · Python (`Pandas`, `NumPy`, `SciPy`) · R |
| **Backend, IA & Agentes** | Python (`FastAPI`, `Flask`, `SQLAlchemy 2`, `Pydantic`) · Node.js · Orquestração Multiagente (Claude Code, bots Telegram) · Servidores MCP · LLMs/RAG · Row Level Security (RLS) · LGPD · `Pytest` · AWS (`ECS Fargate`, `RDS`, `S3`, `CloudFront`) · GitHub (`PRs`, `CODEOWNERS`, `CI/CD`) |

---

### Projetos em destaque

**[sad-promethee-b3](https://github.com/criterial-br/sad-promethee-b3)** — Python · Finanças Quantitativas · PROMETHEE II · ROC
Análise fundamentalista e ranqueamento multicritério de ações da B3 utilizando PROMETHEE II com pesos ROC (Rank Order Centroid).

**[sad-smarter-b3](https://github.com/criterial-br/sad-smarter-b3)** — Python · Seleção de Portfólio · SMARTER
Seleção de carteiras de ações da B3 utilizando o método multicritério SMARTER.

**[sad-mcdm-lib](https://github.com/criterial-br/sad-mcdm-lib)** — Python · Ecossistema [criterial-br](https://github.com/criterial-br) (14+ repositórios)
Biblioteca unificada de apoio à decisão multicritério (AHP, BWM, BWT, ELECTRE, MACBETH, PROMETHEE, SMARTS/SMARTER, TOPSIS, VIKOR) com Simulação de Monte Carlo e geração de relatórios em PDF, com bindings em [R](https://github.com/criterial-br/sad-mcdm-r), [JavaScript](https://github.com/criterial-br/sad-mcdm-js), [C++](https://github.com/criterial-br/sad-mcdm-cpp), [Julia](https://github.com/criterial-br/sad-mcdm-julia) e [Java](https://github.com/criterial-br/sad-mcdm-java).

**[claude-agent-coordinator](https://github.com/pedrogouveia001/claude-agent-coordinator)** — Node.js · Claude Code · Bots Telegram · MCP · 32 testes
Coordenador Claude Code headless atrás de vários bots do Telegram: responde direto, delega para subagentes especializados ou distribui e sintetiza. Inclui servidor MCP de permissão que decide, chamada a chamada, o que um agente de navegador pode fazer (allowlist de hosts e ações, frases proibidas) e quadro compartilhado entre agentes protegido contra injeção de prompt.

**[Cerebrum-IA](https://github.com/pedrogouveia001/Cerebrum-IA)** — Python · FastAPI · SQLite FTS5 · RAG · Pytest
Sistema de estudo com repetição espaçada (FSRS), RAG local sobre PDFs com busca BM25 e citação de página, e tutor com LLM que devolve ações estruturadas aplicadas no banco.

**[rag-literature-portal](https://github.com/pedrogouveia001/rag-literature-portal)** — JavaScript · OpenAlex API · D3.js · GitHub Actions · [site no ar](https://pedrogouveia001.github.io/rag-literature-portal/)
Portal bibliométrico automatizado da literatura de Retrieval-Augmented Generation, com pipeline semanal via GitHub Actions, desduplicação por DOI/título e publicação no GitHub Pages.

---

### Experiência

**Engenheiro de Software Backend & Automação de Processos (PJ)** — Produto SaaS B2B Multi-Tenant (contrato sob NDA) · jul/2026 – atual
- **Migração de legado e arquitetura de dados:** condução da substituição de sistema legado em SQL Server por arquitetura em Python (FastAPI) e PostgreSQL 16 com **35 tabelas e 20 políticas de Row Level Security**, garantindo segregação entre clientes e conformidade com a LGPD.
- **Auditoria e governança de acesso:** execução de auditoria de controles de permissão com **16 achados**, corrigindo **5 pontos críticos** de validação e migrando o modelo de autorização para matriz de capacidades auditável.
- **Qualidade, processos e automação:** estruturação de **227 testes automatizados** contra banco real, migração do fluxo de entregas para processo versionado no GitHub (PRs, CODEOWNERS e CI/CD) e pipelines operacionais com LLMs, agentes/MCP e RAG na AWS.

**Analista e Desenvolvedor de Sistemas de Apoio à Decisão** — CDSID/UFPE · fev/2022 – jul/2026
- **Seleção de portfólio (INPI):** coautor e desenvolvedor do **FITradeoff-CB-HE**, motor de seleção de portfólio por razão custo-benefício sob restrições orçamentárias (**Registro INPI 512025006292-3**).
- **Priorização estratégica (INPI):** autor principal do **SADPF**, sistema de apoio à decisão aplicado a operações da Polícia Federal (**Registro INPI BR512025000931-3**).
- **Modelagem de risco e otimização:** desenvolvimento de modelos de análise de sensibilidade sob incerteza com Simulação de Monte Carlo, Programação Linear (`lp_solve`) e Algoritmos Genéticos Multiobjetivo (`NSGA-II`).
- **Entrega corporativa e dados:** reescrita web da plataforma FITradeoff em Python (Flask) e MySQL com importação CSV/XLSX, exportação de relatórios em PDF/CSV, internacionalização PT/EN e migração do banco legado.

---

### Formação & Certificações

- **Pós-graduação em Engenharia de Software** — Descomplica (Em andamento)
- **Bacharelado em Engenharia de Produção** — Universidade Federal de Pernambuco (UFPE · 2021 – 2025)
  *TCC aplicado ao mercado financeiro: Análise multicritério de investimentos no setor bancário — avaliação de 20 bancos sob 11 critérios financeiros.*
- **Certificação em preparação:** ANBIMA CPA (exame previsto para janeiro de 2027)
- **Cursos & Certificações:** CS50AI, CS50P, CS50x e CS50SQL (Harvard) · Artificial Intelligence Essentials V2 · Introduction to Cloud Computing · Linux Commands and Shell Scripting (IBM)

**Idiomas:** Português (nativo) · Inglês (leitura e escrita avançadas, conversação intermediária)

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
