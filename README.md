# Risco Sistêmico, Monocultura Algorítmica e Sincronia de Fluxo em Criptoativos: Um Datapaper de Alta Frequência

[![Status: Em Desenvolvimento](https://img.shields.io/badge/status-research--pipeline-blue.svg)](#)
[![Venues: Hyperliquid & Ethereum](https://img.shields.io/badge/venues-Hyperliquid%20%7C%20Ethereum-orange.svg)](#)
[![Event: Flash Crash 10/10/2025](https://img.shields.io/badge/event-10%2F10%2F2025-critical.svg)](#)
[![License: CC-BY-4.0 / MIT](https://img.shields.io/badge/license-CC--BY--4.0%20%7C%20MIT-green.svg)](#)

---

## 1. Visão Geral e Motivação

Com a proliferação de modelos de linguagem de grande porte (LLMs) e automação algorítmica na execução financeira, o risco sistêmico deixa de ser apenas uma função do **volume** negociado por algoritmos e passa a ser dominado pela **correlação entre suas decisões** (*algorithmic monoculture* / *common-mode failure*). 

Quando centenas ou milhares de agentes autônomos compartilham:
- As mesmas famílias de modelos e pesos (ex.: Llama, GPT, DeepSeek);
- Os mesmos prompts de gestão de risco ou execução;
- As mesmas fontes de dados e fluxos de notícias;

Um choque de informação exógeno ou uma falha de oráculo pode desencadear uma retirada simultânea de liquidez ou um disparo sincronizado de ordens a mercado.

Este projeto desenvolve um **Datapaper (Data Descriptor)** que extrai, cura, rotula e disponibiliza para a comunidade científica um conjunto de dados aberto de microestrutura de alta frequência centrado em episódios de estresse de mercado, destacando o evento histórico de **10 de outubro de 2025** no ecossistema de perpétuos da **Hyperliquid** e sua interação com o **Ethereum (Mempool Dumpster)**.

---

## 2. Escopo do Datapaper

Em contraste com um artigo puramente teórico de simulação, o objetivo central deste **Data Paper** é fornecer à comunidade científica:

1. **Catálogo Curado de Eventos Extremos & Janelas Pareadas de Controle:**
   - Detecção algorítmica de flash crashes e mini-crashes em BTC, ETH e altcoins majors via limiares baseados em quantis móveis de retorno e recuperação.
   - Janelas de controle pareadas (mesmo dia da semana, hora e volatilidade realizada ex-ante).

2. **Conjunto de Dados de Execução com Identidade de Conta (Hyperliquid L1 Archive):**
   - Série granular de *fills*, cancelamentos aparentes e eventos de liquidação forçada com identificadores de contas (endereços públicos anonimizados por HMAC-SHA256).

3. **Matriz de Fingerprinting Comportamental & Rótulos Probabilísticos:**
   - Extração de mais de 15 features temporais, de dimensionamento e de rede.
   - Rótulos fundamentados em *ground truth* multivariado (Niedermayer et al., 2024, Flashbots MEV, Market Makers institucionais e agentes próprios implantados em testnet).
   - Treinamento via **Positive-Unlabeled (PU) Learning** com correção de prevalência por **Quantification Learning** e estimador de Rogan-Gladen adaptado a regimes de estresse.

4. **Séries Temporais de Sincronia de Fluxo (Herding Algorítmico):**
   - Métricas de sincronia de fluxo em alta frequência ($\Delta t$ de segundos a minutos) contrastadas contra um nulo condicional ao volume do mercado.
   - Séries comparativas de CSAD (dispersão cross-sectional) e Transfer Entropy empírica.

5. **Suíte Baseline e Dados Sintéticos de Simulação (ABM Benchmark):**
   - Simulador open-source de livro de ordens contínuo (CLOB) com motor de margem, calibrado nos parâmetros empíricos observados, permitindo a reprodução de mapas de risco ($\text{fração} \times \text{correlação } \rho$).

---

## 3. Decisões Metodológicas e Justificativas Técnicas

### 3.1. Métricas de Herding: Por que Sincronia de Fluxo?

| Métrica | O que mede | Exige Identidade de Conta? | Ponto Fraco / Armadilha | Decisão no Projeto |
| :--- | :--- | :---: | :--- | :--- |
| **Sincronia de Fluxo** *(Proposta)* | Excesso de ordens no mesmo sentido em $\Delta t$ curto contra nulo de independência | **Sim** | Exige definir o modelo nulo condicional ao regime de mercado | **Métrica Principal**. Captura diretamente o desequilíbrio síncrono no livro. |
| **LSV (Lakonishok et al., 1992)** | Proporção de compradores vs vendedores ponderada com fator de ajuste ($AF_t$) | **Sim** | Desenhado para relatórios trimestrais (13F); perde granularidade em milissegundos | **Benchmark Secundário** (discretizado em bins de minutos). |
| **CSAD (Chang et al., 2000)** | Dispersão cross-sectional absoluta dos retornos em movimentos extremos | **Não** | Mede dispersão *entre ativos*, não *entre agentes no mesmo ativo*; confunde beta alto com imitação | **Métrica de Nível Macro** (aplicada à cesta de ativos do venue). |
| **Transfer Entropy** | Fluxo direcional de informação não-linear entre clusters de contas | **Sim** | $O(N^2)$ computacional; sensível a ruído de timestamp e discretização de estados | **Métrica Exploratória** para os maiores clusters de volume. |

> **Fundamentação Conceitual:** Na literatura de finanças comportamentais humanas, busca-se separar "imitação intencional" de "reação racional à informação comum". Para agentes autônomos e IA, **a reação comum à mesma informação (falha de modo comum) é o próprio canal de risco sistêmico**. A distinção mecanicista se torna irrelevante se o efeito macroeconômico for o esgotamento simultâneo da liquidez do livro.

### 3.2. Venues de Dados e Viabilidade de Custo Zero

1. **Venue Principal — Hyperliquid L1:**
   - **Por que:** É a principal DEX perpétua com arquitetura CLOB (Central Limit Order Book). Ao contrário das CEXs (Binance, Coinbase), as transações de L1 expõem os endereços das contas para cada *fill* e para liquidações forçadas do cofre (*vault*).
   - **Acesso:** Dados públicos via buckets S3 do Hyperliquid Archive e chamadas JSON-RPC de nó público. Sem custo de assinaturas privadas (ex.: Kaiko/Tardis).
2. **Venue de Validação — Ethereum L1 (Mempool Dumpster by Flashbots):**
   - **Por que:** Fornece histórico aberto de transações não confirmadas (mempool), timestamps precisos de chegada e rótulos públicos de searchers/bots de MEV.
   - **Distinção Crítica:** O Ethereum L1 opera sob AMM (Uniswap/Curve) e leilões de prioridade de gás (MEV-Boost), enquanto o Hyperliquid é CLOB. O Ethereum é utilizado primariamente para validação do *classificador comportamental* e propagação cross-venue de arbitragem, e não para comparação direta de livro de ofertas.
3. **Evento de Estresse — Flash Crash de 10/10/2025:**
   - Maior cascata de liquidação da história cripto recente (~US$ 19 a 30 bilhões em posições liquidadas em 24h, com queda ultra acelerada em 40 minutos disparada por anúncio macroeconômico de tarifas).
   - Permite estudar a interação entre desalavancagem algorítmica, recuo de formadores de mercado e cascata de liquidação forçada.
4. **Conjunto Rotulado (Ground Truth):**
   - `Positivos (Bots/MEV/MMs):` Dataset de Niedermayer et al. (2024, ACM Web Conf / TU Wien), searchers rotulados pela Flashbots/ZeroMEV, market makers declarados e *agentes autônomos (regras e LLMs) executados pela própria equipe em testnet*.
   - `Negativos (Humanos Prováveis):` Contas com ciclo circadiano verificado, latências com cauda pesada e uso exclusivo de interfaces Web3 sem multicall.
   - `Classificação:` PU Learning (Positive-Unlabeled) com gradient boosting.
5. **Modelagem Baseada em Agentes (ABM):**
   - **Agentes de Regras Primeiro:** Varreduras de transição de fase exigem milhares de iterações de Monte Carlo. O modelo usa agentes baseados em regras com latências e correlações estocásticas parametrizadas ($\rho$). Agentes LLM reais são avaliados como benchmark de calibração pontual.

---

## 4. Arquitetura do Repositório

```plaintext
bot_flashcrash/
├── data/
│   ├── raw/                  # Scripts e ponteiros para buckets S3 (Hyperliquid) e Mempool Dumpster
│   ├── processed/            # Fills normalizados, snapshots de liquidez e ordens anonimizadas
│   ├── ground_truth/         # Endereços rotulados (Niedermayer, MEV, testnet agents)
│   ├── curated/              # Datasets finais do Datapaper em formato Apache Parquet / DuckDB
│   └── catalogs/             # Tabela de eventos (10/10/2025, mini flash crashes e controles)
├── src/
│   ├── ingestion/            # Download e parse de blocos L1 e dumps de mempool
│   ├── detection/            # Algoritmos de quantis móveis para detecção de flash crashes
│   ├── features/             # Extração do vetor de fingerprint comportamental por conta
│   ├── classification/       # PU Learning, Rogan-Gladen e Quantification Learning
│   ├── metrics/              # Cálculo de Sincronia de Fluxo, CSAD, LSV e Transfer Entropy
│   └── abm/                  # Simulador de mercado contínuo (Order Book + Margem + Choques)
├── notebooks/
│   ├── 01_ingestao_e_catalogo_eventos.ipynb
│   ├── 02_fingerprinting_e_classificacao_pu.ipynb
│   └── 03_metricas_de_herding_e_sincronia.ipynb
├── paper/
│   ├── figures/              # Figuras geradas pelo pipeline
│   ├── tables/               # Estatísticas descritivas prontas para submissão
│   └── manuscript/           # Estrutura do Data Descriptor em LaTeX / Markdown
├── tests/                    # Testes unitários do pipeline e consistência de dados
├── pyproject.toml            # Dependências gerenciadas (Polars, DuckDB, LightGBM, etc.)
└── README.md
```

---

## 5. Dicionário dos Dados (Data Descriptor Schemas)

Os dados finais do datapaper são persistidos no formato de alta performance **Apache Parquet**, otimizados para consultas analíticas via **DuckDB** ou **Polars**.

### 5.1. Catálogo de Eventos (`data/curated/event_catalog.parquet`)
- `event_id`: Identificador estável (`HL_CRASH_20251010_BTC`, `CTRL_01_BTC`, etc.).
- `asset`: Par negociado (`BTC-USD`, `ETH-USD`, etc.).
- `venue`: `Hyperliquid` ou `Ethereum`.
- `event_type`: `flash_crash`, `mini_crash`, ou `control_window`.
- `t_start`, `t_trough`, `t_recovery`: Timestamps UTC em nanossegundos.
- `drawdown_pct`: Queda máxima percentual pico-a-vale.
- `recovery_pct`: Percentual de recuperação observado na janela $W$.
- `total_volume_usd`: Volume total movimentado na janela.
- `liquidation_volume_usd`: Volume de ordens de liquidação forçada executadas pelo motor de margem.

### 5.2. Fills com Identidade Anonimizada (`data/curated/fills_anonymized.parquet`)
- `timestamp`: Timestamp do bloco / correspondência do livro (ns).
- `event_id`: Vinculação com o catálogo de eventos.
- `account_hash`: Hash unidirecional `HMAC-SHA256(address, salt)`.
- `side`: `buy` (+1) ou `sell` (-1).
- `price`: Preço de execução em USD.
- `size`: Quantidade executada.
- `is_liquidation`: Booleano indicando se o preenchimento adveio de liquidação de margem.
- `p_bot`: Probabilidade calibrada de a conta pertencer a um algoritmo / agente de IA.

### 5.3. Séries de Sincronia de Fluxo (`data/curated/flow_synchrony.parquet`)
- `window_timestamp`: Início da janela analítica $\Delta t$ (ex.: 1s, 5s, 1m).
- `net_order_imbalance`: Desbalanço líquido do fluxo de ordens ($\frac{\sum V_{buy} - \sum V_{sell}}{\sum V_{buy} + \sum V_{sell}}$).
- `synchrony_index`: Grau de sincronia excessiva entre contas ativas em relação ao nulo condicional.
- `active_accounts_count`: Número de contas distintas negociando na janela.
- `bot_volume_share`: Fração do volume originada por contas classificadas como bots (corrigida por prevalência).
- `csad_metric`: Dispersão cross-sectional observada no instante.

---

## 6. Pipeline de Execução e Reprodução

### 6.1. Configuração do Ambiente

```bash
# Clonar o repositório
git clone https://github.com/alisson/bot_flashcrash.git
cd bot_flashcrash

# Configurar ambiente virtual com uv ou poetry
uv venv
source .venv/bin/activate
uv pip install -e .
```

### 6.2. Execução Passo a Passo

```bash
# 1. Download e indexação de blocos e mempool das janelas de evento
python -m src.ingestion.download_hyperliquid --event-date 2025-10-10 --window-hours 48
python -m src.ingestion.download_mempool --start-ts 1760083200 --end-ts 1760256000

# 2. Construção do catálogo de eventos e pareamento de janelas de controle
python -m src.detection.build_catalog --quantile 0.999

# 3. Extração de características e treino do classificador (PU Learning)
python -m src.features.extract_account_features
python -m src.classification.train_pu_model --method rogan_gladen_corrected

# 4. Cálculo das séries temporais de sincronia de fluxo
python -m src.metrics.compute_flow_synchrony --delta-t 1s,5s,60s

# 5. Execução do ABM de referência para teste de salvaguardas
python -m src.abm.run_factorial_grid --seeds 100 --sweep-rho
```

---

## 7. Anonimização, Ética e Divulgação Responsável

1. **Privacidade e Proteção de Dados:** Nenhum endereço público de carteira em texto plano é disponibilizado nos datasets finais. Todos os endereços passam por função de hash criptográfico unidirecional com salt aleatório (`HMAC-SHA256`).
2. **Divulgação Responsável de Vulnerabilidades:** As vulnerabilidades e limiares de liquidez identificados são discutidos a nível macro e agregador de protocolo, sem fornecimento de receitas operacionais para manipulação adversarial de preços em livros reais.
3. **Licença:** Os conjuntos de dados curados são distribuídos sob licença **Creative Commons Attribution 4.0 International (CC-BY 4.0)** e o código sob a licença **MIT**.

---

## 8. Cronograma de Entregáveis

- [x] **Fase 0:** Definição do escopo, formalização de métricas e escolha dos venues.
- [ ] **Fase 1:** Conclusão do Catálogo de Eventos (10/10/2025 + mini-crashes de segundos + controles pareados).
- [ ] **Fase 2:** Curadoria do Ground Truth e validação da matriz de confusão do classificador PU.
- [ ] **Fase 3:** Estimativas de prevalência de bots corrigidas por quantificação em dias normais vs crashes.
- [ ] **Fase 4:** Consolidação dos datasets curados em Parquet e testes de integridade.
- [ ] **Fase 5:** Benchmark de calibração do simulador ABM e redação do manuscrito do Datapaper.
