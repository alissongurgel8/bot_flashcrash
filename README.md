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

### 3.3. Refinamentos Metodológicos Validados na Execução Empírica

1. **Volatilidade Pré-Evento de 24h no Pareamento de Controles:**
   - A análise empírica de `10/10/2025` revelou que, na 1 hora imediatamente anterior ao colapso principal (`19:16–20:16 UTC`), a volatilidade já estava de 2x a 5x acima das sextas-feiras normais devido ao anúncio macroeconômico prévio. O `ControlWindowSampler` foi ajustado para usar a volatilidade realizada das **24 horas anteriores (`1440` min)**, permitindo o pareamento exato de 4 controles no mesmo dia da semana e horário.
2. **Separação entre *CEX Hot Wallets* e *Trading Bots* no PU Learning:**
   - Embora o dataset de Niedermayer rotule carteiras quentes de corretoras (`cex`) como `is_bot = 1`, o cruzamento real com o Mempool de `10/10/2025` provou que *hot wallets* enviam saques para milhares de clientes (`unique_to_ratio` $\in [0{,}14, 0{,}89]$), enquanto bots de MEV/trading interagem com 1–2 contratos (`unique_to_ratio` $\approx 0{,}004$). O modelo foi refinado para definir `y_pu_trading = 1` exclusivamente para bots de execução e incluir `unique_to_ratio` (obtendo média `0,982` para MEV/Protocolo vs. `0,026` para CEX).
3. **Falência Empírica do CSAD em Crashes Cripto:**
   - A regressão CSAD real sobre 3 meses (`BTC`, `ETH`, `SOL`, 131.035 janelas de 5m) resultou em $\gamma_2 = +3{,}456$ ($t = 153{,}62$, $p = 0{,}0$), confirmando que altcoins dispersam *mais* do que o BTC em quedas extremas e justificando a adoção da **Sincronia de Fluxo** como métrica principal.

---

## 4. Dicionário dos Dados (Data Descriptor Schemas)

Os dados finais do datapaper são persistidos no formato de alta performance **Apache Parquet**, otimizados para consultas analíticas via **DuckDB** ou **Polars**.

### 4.1. Catálogo de Eventos (`data/curated/event_catalog.parquet`)
- `event_id`: Identificador estável (`HL_CRASH_20251010_BTC`, `CTRL_01_BTC`, etc.).
- `asset`: Par negociado (`BTC-USD`, `ETH-USD`, etc.).
- `venue`: `Hyperliquid` ou `Ethereum`.
- `event_type`: `flash_crash`, `mini_crash`, ou `control_window`.
- `t_start`, `t_trough`, `t_recovery`: Timestamps UTC em nanossegundos.
- `drawdown_pct`: Queda máxima percentual pico-a-vale.
- `recovery_pct`: Percentual de recuperação observado na janela $W$.
- `total_volume_usd`: Volume total movimentado na janela.
- `liquidation_volume_usd`: Volume de ordens de liquidação forçada executadas pelo motor de margem.

### 4.2. Fills com Identidade Anonimizada (`data/curated/fills_anonymized.parquet`)
- `timestamp`: Timestamp do bloco / correspondência do livro (ns).
- `event_id`: Vinculação com o catálogo de eventos.
- `account_hash`: Hash unidirecional `HMAC-SHA256(address, salt)`.
- `side`: `buy` (+1) ou `sell` (-1).
- `price`: Preço de execução em USD.
- `size`: Quantidade executada.
- `is_liquidation`: Booleano indicando se o preenchimento adveio de liquidação de margem.
- `p_bot`: Probabilidade calibrada de a conta pertencer a um algoritmo / agente de IA.

### 4.3. Séries de Sincronia de Fluxo (`data/curated/flow_synchrony.parquet`)
- `window_timestamp`: Início da janela analítica $\Delta t$ (ex.: 1s, 5s, 1m).
- `net_order_imbalance`: Desbalanço líquido do fluxo de ordens ($\frac{\sum V_{buy} - \sum V_{sell}}{\sum V_{buy} + \sum V_{sell}}$).
- `synchrony_index`: Grau de sincronia excessiva entre contas ativas em relação ao nulo condicional.
- `active_accounts_count`: Número de contas distintas negociando na janela.
- `bot_volume_share`: Fração do volume originada por contas classificadas como bots (corrigida por prevalência).
- `csad_metric`: Dispersão cross-sectional observada no instante.

---

## 5. Pipeline de Execução e Reprodução

### 5.1. Modo Principal: Notebooks Autônomos (Recomendado)

Os três notebooks em `notebooks/` são **100% autônomos** (não dependem de importações de `src/`). Mesmo em um clone limpo, executá-los em sequência cria as pastas de dados, baixa automaticamente os arquivos públicos necessários e reproduz todos os resultados, tabelas e gráficos:

1. `notebooks/01_ingestao_e_catalogo_eventos.ipynb` — Baixa velas de 1m (`BTC`, `ETH`, `SOL` Set–Nov 2025) e *fills* das Top 200 carteiras da Hyperliquid; detecta `10/10/2025`, pareia 4 controles (24h) e gera `event_catalog.parquet`/`.csv`.
2. `notebooks/02_fingerprinting_e_classificacao_pu.ipynb` — Baixa Niedermayer (2024) e Mempool Dumpster (`10/10/2025`), extrai features (incluindo FFT e `unique_to_ratio`), treina PU Bagging com Elkan-Noto, separa *hot wallets* de *trading bots* e estima prevalência EM com *bootstrap* IC 95%.
3. `notebooks/03_metricas_de_herding_e_sincronia.ipynb` — Calcula e plota Sincronia de Fluxo/LSV, Teste de Permutação Temporal, regressão CSAD real (3 meses) e *Transfer Entropy*.

---

## 6. Anonimização, Ética e Divulgação Responsável

1. **Privacidade e Proteção de Dados:** Nenhum endereço público de carteira em texto plano é disponibilizado nos datasets finais. Todos os endereços passam por função de hash criptográfico unidirecional com salt aleatório (`HMAC-SHA256`).
2. **Divulgação Responsável de Vulnerabilidades:** As vulnerabilidades e limiares de liquidez identificados são discutidos a nível macro e agregador de protocolo, sem fornecimento de receitas operacionais para manipulação adversarial de preços em livros reais.
3. **Licença:** Os conjuntos de dados curados são distribuídos sob licença **Creative Commons Attribution 4.0 International (CC-BY 4.0)** e o código sob a licença **MIT**.

---

## 7. Cronograma e Status Atual das Fases

- [x] **Fase 0:** Definição do escopo, formalização de métricas e escolha dos venues.
- [x] **Fase 1:** Catálogo de Eventos concluído (`HL_CRASH_20251010_BTC_001` + 4 controles pareados com volatilidade de 24h; 393.120 velas reais de BTC, ETH e SOL).
- [x] **Fase 2:** Curadoria do Ground Truth (Niedermayer 270 carteiras), ingestão de 1,1M txs do Mempool Ethereum (`10/10/2025`), coleta de 336.812 fills da Hyperliquid (Top 180) e validação do PU Learning separando *hot wallets* de *trading bots*.
- [ ] **Fase 3:** Estimativas de prevalência na Hyperliquid em `10/10/2025` vs. controles pareados *(infraestrutura e algoritmos prontos; pendente apenas o download dos blocos completos `node_fills_by_block` via S3 `--request-payer requester` para o universo completo de contas da Hyperliquid no dia do crash)*.
- [ ] **Fase 4:** Consolidação final dos datasets curados em Parquet e construção do simulador ABM calibrado.
- [ ] **Fase 5:** Varreduras fatoriais ($\text{fração} \times \rho$), comparação de salvaguardas e redação do manuscrito do Datapaper.
