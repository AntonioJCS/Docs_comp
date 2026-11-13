# Contexto: Modelagem de Eventos sobre Tabela Legada de Solicitações

> **Propósito deste documento.** Servir de contexto completo para uma LLM que irá:
> 1. trabalhar sobre os **dados produtivos/sistêmicos já existentes** (um CSV de exemplo será fornecido à parte);
> 2. gerar os códigos SQL da MVP (classificação, inferência, métricas, qualidade);
> 3. posteriormente, propor as tabelas oficiais (Iceberg): catálogo de regras, classificação, fatos e indicadores.
>
> **Não faz parte do escopo** criar banco de dados ou gerar dados fictícios. Os exemplos fictícios deste documento servem apenas para explicar estrutura.
>
> **Convenção de status das afirmações:**
> - **[CONFIRMADO]**: decisão validada pelo dono do problema. Não alterar sem instrução explícita.
> - **[PROPOSTA]**: desenho sugerido, adotado como padrão da MVP, mas sujeito a validação.
> - **[PENDENTE]**: questão em aberto; a LLM deve parametrizar ou sinalizar, nunca decidir silenciosamente.
>
> **Ambiente-alvo:** AWS Athena (engine v3, dialeto Trino SQL), tabelas em formato Apache Iceberg sobre S3, catálogo Glue. Processamentos mais pesados podem ir para Glue (Spark), mas a MVP deve ser 100% SQL Athena/Trino.
>
> **Diagramas:** sempre em Mermaid.

---

## 1. Visão geral do problema

Existe um sistema legado, pouco documentado, que registra **solicitações** de uma esteira jurídica numa única tabela de eventos. Cada linha é uma solicitação com sua abertura e (eventualmente) sua baixa. O negócio precisa de indicadores de **entradas, saídas e estoque** em vários níveis (caso, segmento, atividade), mas:

- a tabela **mistura solicitações (demandas) com atividades (execução)**;
- não há status explícitos de reabertura, devolução, aceite etc.;
- não há dicionário que diga o papel de cada tipo de solicitação/baixa (início, intermediária, fim, ramificadora);
- solicitações podem ser **autocontidas** ou **encadeadas** (árvores de desdobramento), e ambas se misturam no mesmo caso;
- a definição de "entrada" e "saída" **depende do segmento e do consumidor** do dado;
- eventos futuros (negação, cancelamento) podem **invalidar eventos passados** (entradas que eram falsos positivos).

**Estratégia geral [CONFIRMADO]:** construir uma **camada de regras de negócio** que interpreta o log legado e o aproxima, tanto quanto os dados permitirem, de uma **arquitetura modular orientada a eventos**, com eventos de negócio padronizados, papéis, status e marcações explícitas.

---

## 2. Domínio de negócio

### 2.1 Esteira jurídica, segmentos e demais dimensões

**Segmentos [CONFIRMADO]**
- Existem **N segmentos**, cada um com **identificador único** (ex.: `5`, `37`, `24`, `23`, …) e **nome próprio** (ex.: "segmento de solicitações", "segmento de assuntos corporativos", "segmento de grandes causas", …). A correspondência id ↔ nome vem dos dados produtivos; não deve ser inventada.
- Um segmento é a área de atuação responsável por aquele pedaço do processo, com um conjunto próprio de atividades.
- Uma demanda pode ser **tratada de ponta a ponta dentro de um único segmento** ou **tramitar entre segmentos**, a depender do tipo de solicitação e do tipo de baixa de cada caso.
- Não existe uma ordem fixa de segmentos na esteira: a rota de cada caso é determinada pelos dados.

**Outras dimensões categóricas [CONFIRMADO]**

| Dimensão | Observação |
|---|---|
| Carteira | Campo categórico do sistema |
| Assunto | Campo categórico do sistema |
| Carteira ajustada | Campo **calculado** por regras de negócio externas a este escopo. **Já vem pronto**; não recalcular nem reinterpretar. |

As regras de entrada/saída podem variar por segmento (e, eventualmente, por carteira/assunto/carteira ajustada) e pelo consumidor do dado.

### 2.2 Níveis de análise

| Nível | Pergunta | Unidade |
|---|---|---|
| Gerencial | Quantos casos entraram, saíram, estão em estoque? | Caso: **uma entrada e uma saída** |
| Operacional | Quanto entrou/saiu/está em estoque em cada segmento? | Ciclo do caso dentro do segmento |
| Atividade | Qual o esforço operacional (TMA) por atividade? | Atividade executada |

- [CONFIRMADO] A visão por segmento deve **fechar com a visão gerencial** (coerência entre níveis).

### 2.3 Vocabulário de estrutura de processo (já adotado no projeto)

`Processo → Fase → Etapa → Atividade → (Tarefa, se necessário)`
- **Fase:** bloco grande com marco de entrega.
- **Etapa:** subdivisão de uma fase com início e fim claros.
- **Atividade:** ação executável por um papel, com owner.

---

## 3. A tabela legada

### 3.1 Schema principal

As regras/regex são aplicadas sobre as **descrições** (`ds_tipo_solicitacao`, `ds_tipo_baixa`), nunca sobre IDs de tipo. Nomes e tipos das colunas categóricas devem ser confirmados contra o CSV de exemplo.

```json
{
  "table": "solicitacoes",
  "description": "Registro de solicitações e seus relacionamentos de origem e encerramento.",
  "columns": {
    "id_caso":               {"type": "BIGINT",       "nullable": false, "description": "Identificador do caso ao qual a solicitação pertence (FK)."},
    "id_solicitacao":        {"type": "BIGINT",       "nullable": false, "primary_key": true, "description": "Identificador único da solicitação, gerado a partir de timestamp."},
    "dt_solicitacao":        {"type": "TIMESTAMP(3)", "nullable": false, "description": "Data e hora de criação da solicitação (ms)."},
    "ds_tipo_solicitacao":   {"type": "VARCHAR",      "nullable": false, "description": "Descrição legada do tipo de solicitação. Alvo das regras de classificação."},
    "id_solicitacao_origem": {"type": "BIGINT",       "nullable": true,  "foreign_key": "solicitacoes.id_solicitacao", "description": "Solicitação que originou a atual. NULL = solicitação espontânea (raiz)."},
    "id_baixa":              {"type": "BIGINT",       "nullable": true,  "description": "Identificador da baixa/encerramento da solicitação."},
    "ds_tipo_baixa":         {"type": "VARCHAR",      "nullable": true,  "description": "Descrição legada do tipo de baixa. Alvo das regras de classificação. NULL = sem baixa."},
    "dt_baixa":              {"type": "TIMESTAMP(3)", "nullable": true,  "description": "Data e hora de encerramento (ms). NULL = solicitação aberta."},
    "id_segmento":           {"type": "INTEGER",      "nullable": true,  "description": "Identificador do segmento responsável (ex.: 5, 37, 24, 23)."},
    "nm_segmento":           {"type": "VARCHAR",      "nullable": true,  "description": "Nome do segmento (ex.: 'segmento de grandes causas')."},
    "ds_carteira":           {"type": "VARCHAR",      "nullable": true,  "description": "Carteira."},
    "ds_assunto":            {"type": "VARCHAR",      "nullable": true,  "description": "Assunto."},
    "ds_carteira_ajustada":  {"type": "VARCHAR",      "nullable": true,  "description": "Carteira ajustada: campo calculado externamente, já vem pronto."}
  }
}
```

### 3.2 Características da tabela legada

- **Granularidade:** uma linha = uma solicitação, com abertura e baixa na mesma linha.
- `id_solicitacao` é gerado a partir de timestamp, logo é monotônico no tempo (útil como desempate de ordenação).
- `id_solicitacao_origem` forma um **autorrelacionamento**: as solicitações de um caso formam uma **floresta** (várias árvores), cada árvore com uma raiz espontânea (`id_solicitacao_origem IS NULL`).
- **Não existe** FK direta ligando uma finalização à entrada a que ela pertence.
- **Não existe** registro explícito de aceite, reabertura ou devolução.
- As descrições (`ds_tipo_solicitacao`, `ds_tipo_baixa`) são texto legado, possivelmente com variações de caixa, acento, abreviação e ruído.

---

## 4. Tipos de solicitação quanto à entrada/saída

### 4.1 Autocontida
A solicitação abre e sua baixa encerra de fato a demanda. Início e fim estão na mesma linha. Simples para TMA, prazo, SLA.

### 4.2 Encadeada
A solicitação desdobra N sub-solicitações (via `id_solicitacao_origem`). O **fim de negócio** da solicitação raiz pode estar numa linha bem posterior (ex.: começa na linha 1, termina na linha 10). A baixa da linha 1 pode significar apenas "encaminhado adiante".

### 4.3 Complexidades
1. **Mistura:** o mesmo caso contém trechos autocontidos e encadeados.
2. **Fronteiras:** identificar início e fim dentro de uma árvore com N desdobramentos.
3. **Papel desconhecido:** cada combinação `ds_tipo_solicitacao × ds_tipo_baixa` pode ser de **início**, **intermediária (tramitação)**, **fim** ou **ramificadora** (abre novas sub-solicitações), e precisa ser inferido/classificado.
4. **Mais de um evento de interesse por cadeia:** a mesma árvore pode conter várias entradas e saídas da mesma categoria.

### 4.4 Exemplo de floresta (**fictício**, apenas para ilustrar a estrutura)

Não são dados reais. As baixas foram incluídas apenas para mostrar como elas explicam as ramificações (uma baixa "Desdobrada" abre filhas; uma baixa "Concluído" encerra o ramo).

```mermaid
flowchart TD
  subgraph CASO_001["CASO 001 (fictício)"]
    A["A · 01/11/2026<br/>baixa: Desdobrada"]
    B["B · 02/11/2026<br/>baixa: Desdobrada"]
    C["C · 02/11/2026<br/>baixa: Concluído"]
    D["D · 03/11/2026<br/>baixa: Concluído"]
    E["E · 04/11/2026<br/>baixa: Encaminhado"]
    F["F · 05/11/2026<br/>baixa: Concluído"]
    G["G · 03/11/2026 (espontânea)<br/>baixa: Desdobrada"]
    H["H · 04/11/2026<br/>baixa: Concluído"]
    I["I · 05/11/2026<br/>baixa: Encaminhado"]
    J["J · 06/11/2026<br/>baixa: Resposta enviada"]
    K["K · 07/11/2026 (autocontida)<br/>baixa: Concluído"]

    A --> B
    A --> C
    B --> D
    B --> E
    E --> F
    G --> H
    G --> I
    I --> J

    C --> FC((FIM))
    D --> FD((FIM))
    F --> FF((FIM))
    H --> FH((FIM))
    J --> FJ((FIM))
    K --> FK((FIM))
  end
```

Leitura: o caso tem três raízes (A, G, K). A e G são encadeadas; K é autocontida.

---

## 5. Decisões confirmadas

| # | Decisão | Status |
|---|---|---|
| D1 | A baixa deve ser interpretada como **conclusão de negócio**, não como registro técnico. Existe uma camada de interpretação entre log e indicador. | [CONFIRMADO] |
| D2 | O segmento **pode mudar** ao longo da cadeia (ou a demanda pode ficar de ponta a ponta num só segmento). Cada passagem entre segmentos = **saída do segmento de origem + entrada no segmento de destino**. No gerencial, só a primeira entrada e a saída final do caso. | [CONFIRMADO] |
| D3 | **TMA ≠ Lead time.** TMA = esforço/execução individual de atividades. Lead time = ciclo completo (fila, espera, transições entre segmentos). Ambos importam; não são prioridade da MVP. | [CONFIRMADO] |
| D4 | **Estoque = acumulado de entradas − acumulado de saídas.** | [CONFIRMADO] |
| D5 | **Cancelamentos e negações não contam como entrada**: são falsos positivos. | [CONFIRMADO] |
| D6 | **Recalcular sempre:** eventos futuros corrigem o passado; históricos de entradas/saídas/estoque podem mudar ligeiramente; consumidores aceitam isso. Bitemporal descartado (custo alto, volume esperado de negações/reaberturas baixo). | [CONFIRMADO] |
| D7 | **Marcar, nunca excluir:** reaberturas e falsos positivos permanecem na base com flags. | [CONFIRMADO] |
| D8 | **Reabertura deve ser inferida** (não há status explícito), com um **índice de reaberturas**. Inferência via alinhamento temporal e transição "baixa finalizadora → nova solicitação de tratamento de mesma categoria", em cenários encadeados e autocontidos. | [CONFIRMADO] |
| D9 | Em cadeias, alinhar entradas e saídas por **marcação + ranking + pareamento** (assume sistema com solicitações em cascata). | [CONFIRMADO] |
| D10 | Regex de classificação em **CTEs exclusivas** (alta coesão, baixo acoplamento). | [CONFIRMADO] |
| D11 | **Direção desejada:** aproximar o legado de um modelo modular orientado a eventos. A viabilidade da camada completa depende do que os dados de solicitação + baixa permitirem inferir (ver §6). | [CONFIRMADO como direção] |
| D12 | Categorização de **motivos** (de cancelamento, devolução, reabertura…) fica **fora do escopo** por ora; deve ser uma dimensão separada do status. | [CONFIRMADO] |
| D13 | Usar **dados produtivos/sistêmicos**; não criar banco nem dados fictícios. | [CONFIRMADO] |
| D14 | Regras regex identificadas por **UUID**, com campos de controle (data de inserção etc.) para revisão e histórico. | [CONFIRMADO] |

---

## 6. Modelo orientado a eventos (camada-alvo): **[PROPOSTA]**

> **Esta seção inteira é proposta.** Não há garantia de que os conjuntos solicitação + baixa contenham informação suficiente para implementar todos os eventos e status abaixo. A LLM deve:
> - tratar este modelo como **referência-alvo**, não como requisito;
> - após o profiling dos dados (§11), indicar **quais eventos/status são inferíveis**, quais são parcialmente inferíveis e quais não são;
> - implementar apenas o subconjunto suportado, deixando explícitas as lacunas.

### 6.1 Papéis (inspirados no modelo de comunicação)

| Papel | Definição |
|---|---|
| **Fonte** | Origem externa do fato (órgão, cliente). Fora do sistema. |
| **Captor** | Quem transforma o fato externo no primeiro evento do sistema. A distância fato→captura é tempo morto pré-sistema. |
| **Emissor** | Segmento que gera e envia uma demanda. |
| **Canal / Transmissor** | O sistema/middleware: registra, roteia, carimba datas. |
| **Receptor** | Segmento que recebe e decide atender. |
| **Dono do caso** | Responsável pelo ciclo completo do caso. |
| **Ruído** | Falsos positivos: mensagens que não deveriam existir (negadas, canceladas, duplicadas). |
| **Feedback** | Aceite ou recusa: fecha o ciclo da mensagem. |

### 6.2 Ciclo de vida de uma passagem (handoff)

O **aceite** é a fronteira de transferência de responsabilidade. Cancelamento pode ocorrer a partir de qualquer estado não final, mas somente pelo emissor/dono.

```mermaid
stateDiagram-v2
  state "Em execução" as EmExecucao
  [*] --> Emitida
  Emitida --> Recebida
  Recebida --> Aceita
  Recebida --> Negada
  Aceita --> EmExecucao
  EmExecucao --> Suspensa
  Suspensa --> EmExecucao
  EmExecucao --> Concluida
  EmExecucao --> Devolvida
  Concluida --> Reaberta
  Reaberta --> EmExecucao
  Emitida --> Cancelada
  Recebida --> Cancelada
  Aceita --> Cancelada
  EmExecucao --> Cancelada
  Suspensa --> Cancelada
  Negada --> [*]
  Devolvida --> [*]
  Cancelada --> [*]
  Concluida --> [*]
```

### 6.3 Status genéricos: definição sem sobreposição

Status são definidos por **quem age × quando × efeito**. O **motivo** ("fora de escopo", "faltou documento") é dimensão separada e **não** determina o status.

| Status | Quem age | Quando | Efeito |
|---|---|---|---|
| **Negada** | Receptor | Antes do aceite | "Não vou atender"; responsabilidade não transfere; demanda fica com o emissor |
| **Devolvida** | Receptor | Após aceite, antes de concluir | Insumo com defeito: volta para etapa anterior |
| **Cancelada** | Emissor ou dono do caso | Qualquer momento antes do fim | Demanda deixa de existir; propaga para todas as filhas |
| **Reaberta** | Quem concluiu, ou dono | Após conclusão | Muda a própria entrega (edição, deleção, adição de info/documentos) |

Regras de desambiguação:
- R-DES-1: **Receptor nunca cancela.** "Fora de escopo" dito pelo receptor = Negada.
- R-DES-2: **Devolução pressupõe aceite.** Problema percebido antes do aceite = Negada.
- R-DES-3: Reabertura pode impactar solicitações **posteriores** que consumiram a entrega reaberta; marcar dependentes como `potencialmente_afetada`.

Definições originais do dono do problema (para referência):
- *Devolvida:* devolver a demanda para alguma etapa anterior por algum motivo.
- *Reaberta:* reabrir alguma etapa por algum motivo (edição, deleção, adição de informações/documentos).
- *Cancelada:* solicitação cancelada por qualquer motivo.
- *Negada:* a etapa seguinte recebe a demanda e não vai atendê-la por qualquer motivo.

### 6.4 Eventos que costumam faltar no legado

| Evento | Por quê |
|---|---|
| **Redirecionada** | Receptor encaminha ao segmento correto em vez de negar; reduz ruído de "fora de escopo". |
| **Suspensa** | Aguardando algo externo; sem isso a espera infla o TMA (deveria entrar só no lead time). |
| **Duplicada** | Mesma demanda emitida duas vezes; falso positivo distinto de cancelamento. |

**Conjunto-alvo de eventos de negócio:** `EMITIDA, RECEBIDA, ACEITA, NEGADA, INICIADA, SUSPENSA, CONCLUIDA, DEVOLVIDA, REABERTA, CANCELADA, REDIRECIONADA, DUPLICADA`.

### 6.5 Efeito de cada status nas métricas (alinhado a D5/D7)

| Status | Fluxo (entrada/saída/estoque) | Esforço (TMA) |
|---|---|---|
| Negada | Entrada no receptor marcada `fl_falso_positivo = true`; não conta | Atividades executadas, se houver, contam |
| Cancelada | Entradas da demanda (e filhas) marcadas falso positivo; não contam | Atividades já executadas **contam** (esforço real) |
| Duplicada | Entrada duplicada marcada falso positivo | Idem |
| Devolvida | **Saída real** do receptor (tipo devolução) + **nova entrada** no segmento de destino com `fl_retrabalho = true` | Conta |
| Reaberta | Gerencial: **nenhuma entrada nova**. Segmento: reentrada com `fl_reabertura = true` e `nr_ciclo` incrementado | Conta |

---

## 7. Métricas

### 7.1 Definições [PROPOSTA, sobre D2/D4/D5]

- **Entrada de segmento:** início de um ciclo válido do caso naquele segmento (par alinhado, ver §9), excluídos falsos positivos.
- **Saída de segmento:** fim de negócio desse ciclo (baixa finalizadora alinhada, ou devolução/tramitação para outro segmento).
- **Entrada gerencial:** primeira entrada válida do caso (independe de segmento).
- **Saída gerencial:** conclusão final do caso: evento finalizador gerencial e nenhuma demanda válida aberta.
- **Estoque(d)** = Σ entradas com data ≤ d − Σ saídas com data ≤ d, por nível (caso/segmento) e, quando necessário, por carteira/assunto/carteira ajustada.
- **Índice de reabertura** (duas visões):
  - por ciclo: `qt_ciclos_reabertos / qt_ciclos_concluidos` (por segmento/categoria/período);
  - por caso: `qt_casos_com_ao_menos_uma_reabertura / qt_casos_concluidos`.

### 7.2 Teste de consistência obrigatório
- **Estoque acumulado(d) deve igualar a contagem de abertos em d**, para cada nível. Divergência indica regra furada ou evento perdido.

### 7.3 Recálculo e estabilidade (D6) [PROPOSTA]
- Recalcular **de forma idempotente** a partir do log completo (`CREATE OR REPLACE` / `INSERT OVERWRITE` / `MERGE` completo). Se o volume pesar, janela móvel parametrizável (ex.: 90 dias), condicionada a um limite máximo conhecido entre entrada e negação.
- **Medir drift** com time travel do Iceberg: comparar agregados de um mesmo período entre snapshots (ex.: "outubro variou 0,8% após negações"). Drift crescente indica volume de negações maior que o esperado.
- Sinalizar no painel que os **últimos N dias estão sujeitos a revisão** (N derivado do intervalo típico entrada→negação).
- Opcional: **janela de maturação**, com entradas mais novas que N dias marcadas `fl_provisoria = true`.

---

## 8. Classificação via regex: arquitetura

> **Situação atual [CONFIRMADO]:** **não existe** ainda documentação externa que liste, classifique e organize as regras, nem identificadores para elas. O catálogo de regras (tabela + documentação) é **algo a ser construído** como parte deste trabalho.

### 8.1 Opções avaliadas

| Opção | Descrição | Avaliação |
|---|---|---|
| A. CASE WHEN inline | Regex acoplado direto no SELECT de negócio | Alto acoplamento, regex duplicado. Só prototipação. |
| B. CTE larga (uma coluna por regex) + CROSS JOIN de uma linha | `fl_evento_x_entrada`, `fl_evento_x_saida`… | Barata e coesa; mas cada nova regra altera schema e consumidores. Expansão ruim. |
| C. `map(...)` com CASE WHEN (MVP atual do dono) | `map(ARRAY[chaves], ARRAY[CASE WHEN regex …])` | Saída flexível; regras ainda presas no código. |
| D. Tabela de regras em formato longo (VALUES / tabela) | `(regex, categoria, movimento, …)` com JOIN por `regexp_like` | Regra nova = nova linha; carrega metadados. Multiplica linhas, **custo resolvido aplicando ao domínio** (abaixo). |

### 8.2 Decisão recomendada [PROPOSTA]: **classificar o domínio, não os eventos**

Os valores distintos de `ds_tipo_solicitacao` e `ds_tipo_baixa` são poucos (dezenas/centenas); a tabela de eventos tem milhões de linhas. Logo, o regex roda **uma vez sobre o domínio distinto** e o resultado volta aos eventos por equi-join.

```mermaid
flowchart LR
  R[(regras_classificacao)] --> M{{"regexp_like<br/>sobre domínio distinto"}}
  DOM["domínio distinto normalizado<br/>ds_tipo_solicitacao / ds_tipo_baixa"] --> M
  DP[(de_para_curado)] --> P{{"precedência<br/>de-para > regex"}}
  M --> P
  P --> C[(classificacao_dominio)]
  S[(solicitacoes)] --> J{{equi-join}}
  C --> J
  J --> E[(solicitacao_enriquecida)]
```

### 8.3 Camada 1: catálogo de regras (a construir)

Cada regra tem **UUID** como identidade, para facilitar identificação, revisão e histórico. Colunas propostas:

| Coluna | Tipo | Descrição |
|---|---|---|
| `id_regra` | VARCHAR (UUID) | **Identidade estável** da regra; não muda entre revisões |
| `id_versao_regra` | VARCHAR (UUID) | Identidade de cada **versão** da regra (uma nova a cada revisão) |
| `nr_versao` | INTEGER | Ordinal da versão (1, 2, 3…) |
| `cd_regra` | VARCHAR | Opcional: código legível para humanos (ex.: `CLS-ENT-0001`) |
| `ds_alvo` | VARCHAR | Coluna a que se aplica: `TIPO_SOLICITACAO` ou `TIPO_BAIXA` |
| `regex` | VARCHAR | Padrão aplicado sobre o texto **já normalizado** |
| `cd_categoria` | VARCHAR | Atividade/etapa/evento de interesse |
| `cd_movimento` | VARCHAR | `ENTRADA`, `SAIDA`, `INTERMEDIARIA`, `RAMIFICADORA`, `INVALIDACAO`, `CANCELAMENTO`, `NEGACAO`, `DEVOLUCAO`, `DUPLICIDADE` |
| `id_segmento` | INTEGER | Segmento a que a regra se aplica (NULL = todos) |
| `ds_escopo_adicional` | VARCHAR | Opcional: restrição por carteira/assunto/carteira ajustada |
| `nr_prioridade` | INTEGER | Desempate quando mais de uma regra casa na mesma categoria (menor vence) |
| `fl_ativo` | BOOLEAN | Liga/desliga a regra sem apagá-la |
| `fl_versao_vigente` | BOOLEAN | Marca a versão atual da regra |
| `dt_insercao` | TIMESTAMP(3) | Quando a versão foi inserida na tabela |
| `dt_atualizacao` | TIMESTAMP(3) | Última alteração de metadados (ex.: desativação) |
| `dt_inicio_vigencia`, `dt_fim_vigencia` | TIMESTAMP(3) | Vigência de negócio da versão |
| `ds_responsavel` | VARCHAR | Quem criou/revisou a versão |
| `ds_motivo_alteracao` | VARCHAR | Por que a versão foi criada/alterada |
| `ds_observacao` | VARCHAR | Racional da regra / exemplos de textos que deve casar |

Diretrizes:
- Tabela **append-only**: revisar uma regra = inserir nova versão (novo `id_versao_regra`, mesmo `id_regra`, `nr_versao + 1`) e desligar `fl_versao_vigente` da anterior. Histórico completo fica na própria tabela, além do time travel do Iceberg.
- **UUIDs são gerados uma única vez e gravados como literais.** Nunca chamar `uuid()` dentro de query recorrente (geraria IDs diferentes a cada execução).
- MVP: `VALUES` numa CTE com UUIDs literais. Oficial: tabela Iceberg.
- Em paralelo, construir a **documentação do catálogo** (por regra: propósito, exemplos positivos/negativos, categoria, movimento, histórico de versões), referenciando `id_regra`.

### 8.4 Camada 2: normalização e classificação do domínio

- Normalizar **uma única vez** na CTE de domínio: `lower`, remoção de acentos (via `translate`), `trim`, colapso de espaços. Com isso, regex dispensam `(?i)` e ficam mais simples. (No rascunho do dono aparece `(!?)`, interpretado como `(?i)`.)
- Esboço (UUIDs ilustrativos):

```sql
WITH regras AS (
  SELECT * FROM (VALUES
    ('3f6c2a1e-0b7d-4c3e-9a51-2d8f4e6b7c10', 'TIPO_SOLICITACAO', '\bcadastr', 'CADASTRO', 'ENTRADA', CAST(NULL AS INTEGER), 10),
    ('9a1d4e72-5c3b-4f08-b6e2-7f0a1c9d3e44', 'TIPO_BAIXA',       '\bconclu',  'CADASTRO', 'SAIDA',   CAST(NULL AS INTEGER), 10)
    -- ...
  ) AS t(id_regra, ds_alvo, regex, cd_categoria, cd_movimento, id_segmento, nr_prioridade)
),
dominio AS (
  SELECT DISTINCT
         'TIPO_SOLICITACAO' AS ds_alvo,
         ds_tipo_solicitacao AS ds_original,
         <normalizacao>(ds_tipo_solicitacao) AS ds_normalizada
  FROM solicitacoes
  UNION
  SELECT DISTINCT
         'TIPO_BAIXA',
         ds_tipo_baixa,
         <normalizacao>(ds_tipo_baixa)
  FROM solicitacoes
  WHERE ds_tipo_baixa IS NOT NULL
),
matches AS (
  SELECT d.ds_alvo, d.ds_original, d.ds_normalizada,
         r.id_regra, r.cd_categoria, r.cd_movimento, r.id_segmento,
         row_number() OVER (PARTITION BY d.ds_alvo, d.ds_normalizada, r.cd_categoria
                            ORDER BY r.nr_prioridade, r.id_regra) AS rk
  FROM dominio d
  JOIN regras r
    ON r.ds_alvo = d.ds_alvo
   AND regexp_like(d.ds_normalizada, r.regex)
)
SELECT * FROM matches WHERE rk = 1;
```

- Uma descrição **pode** casar em categorias diferentes (ex.: é saída de uma etapa e entrada de outra); isso é permitido. Conflito só existe **dentro da mesma categoria**, resolvido por `nr_prioridade`.
- Se a regra depender de segmento (`id_segmento` não nulo), o domínio deve incluir `id_segmento` na chave distinta.

### 8.5 Camada 3: consumo
- `LEFT JOIN classificacao_dominio c ON c.ds_alvo = 'TIPO_SOLICITACAO' AND c.ds_original = s.ds_tipo_solicitacao` (e equivalente para `ds_tipo_baixa`). Equi-join contra tabela pequena (broadcast).
- Para manter o formato da MVP atual: `map_agg(cd_categoria || '_' || cd_movimento, id_regra)` agrupado por descrição gera o mesmo `map`, agora orientado a dados.

### 8.6 Camada de curadoria [PROPOSTA]
- **De-para curado** (`ds_original → categoria/movimento`, revisado por humano) sobrepõe o regex como exceção/fonte de verdade. Regex = triagem/descoberta; de-para = verdade curada. Precedência: de-para > regex. Mesmos campos de controle do catálogo (UUID, `dt_insercao`, responsável, motivo).

### 8.7 Governança da classificação (queries de QA)
- **Cobertura:** descrições sem nenhuma regra (detecta tipos novos no legado).
- **Ambiguidade:** descrições com mais de uma regra na mesma categoria e mesma prioridade.
- **Auditoria:** cada linha classificada carrega `id_regra` e `id_versao_regra`; time travel do Iceberg complementa.

---

## 9. Inferências sobre a árvore

### 9.1 Raiz de cada solicitação [PROPOSTA]
Antes de qualquer ranking, calcular `id_raiz` (e `nr_profundidade`, `ds_caminho`) percorrendo `id_solicitacao_origem`:
- Preferência: `WITH RECURSIVE` (suportado no Trino; **verificar suporte e limite de profundidade no Athena v3** do ambiente).
- Alternativa: self-joins iterativos com profundidade máxima fixa parametrizada, ou cálculo em Glue/Spark.
- Tratar anomalias: origem inexistente (órfã), origem em outro caso, ciclos.

### 9.2 Alinhamento entradas × saídas por ranking (D9)
Problema: não há FK ligando a finalização à entrada correspondente, e uma cadeia pode ter vários eventos de interesse.

Algoritmo [PROPOSTA]:
1. Marcar cada solicitação/baixa como `ENTRADA` ou `SAIDA` de uma categoria (via classificação §8).
2. **Particionar por `(id_caso, id_raiz, cd_categoria)`**, nunca pelo caso inteiro (senão o FIM de H, na árvore G do exemplo, pode parear com uma entrada da árvore A).
3. Ranquear entradas por `dt_solicitacao` e saídas por `dt_baixa` (desempate por `id_solicitacao`).
4. Parear entrada de rank *n* com saída de rank *n* (**FIFO**). Validar `dt_saida >= dt_entrada`; pares inválidos geram flag de QA.
5. Entradas sem par = ciclos abertos (compõem estoque). Saídas sem par = anomalia (QA).
- [PENDENTE] Avaliar se algum tipo de cadeia exige pareamento **LIFO** (aninhamento) em vez de FIFO. Parametrizar a estratégia.

### 9.3 Inferência de reabertura (D8) [PROPOSTA]
Dentro de `(id_caso, cd_categoria)` (e, conforme o cenário, `id_raiz` e `id_segmento`):
- existe um ciclo **concluído** (saída alinhada, baixa finalizadora válida, não falso positivo) com `dt_baixa = t0`;
- e surge **nova solicitação de tratamento da mesma categoria** com `dt_solicitacao > t0`;
- então a nova solicitação é **reabertura**: `fl_reabertura = true`, `nr_ciclo = nr_ciclo_anterior + 1`.
- Não é reabertura se o ciclo anterior terminou em negação/cancelamento/duplicidade (aí é nova tentativa, e o anterior já é falso positivo).
- Vale para cenários autocontidos (duas linhas independentes da mesma categoria) e encadeados (nova filha após um FIM na mesma raiz).
- [PENDENTE] Tolerância temporal mínima entre conclusão e nova solicitação para caracterizar reabertura (parâmetro `pr_min_intervalo_reabertura`, default 0).
- Dependentes da entrega reaberta (solicitações posteriores de categorias a jusante) recebem `fl_potencialmente_afetada = true`.

### 9.4 Inferência de devolução e negação [PROPOSTA]
- **Devolução:** baixa classificada como `DEVOLUCAO`, ou nova solicitação no **segmento de onde a demanda veio** (anterior na cadeia daquela raiz), após atividade no segmento receptor. Como não há ordem fixa de segmentos, "anterior" é sempre relativo à rota observada do caso.
- **Negação:** baixa classificada como `NEGACAO` sem evidência de execução no receptor.
- [PENDENTE] **Registro de aceite:** não confirmado se existe algo como data de início de tratamento. Sem ele, a fronteira negação × devolução (R-DES-2) também é inferida apenas pelo tipo de baixa. Tratar como parâmetro/hipótese explícita.

### 9.5 Propagação de cancelamento
- Cancelamento de uma solicitação: todas as descendentes (via `id_raiz`/caminho) recebem `fl_falso_positivo = true` com `ds_motivo_flag = 'CANCELAMENTO_ANCESTRAL'`.

---

## 10. Qualidade de dados (checagens baratas)

| ID | Checagem |
|---|---|
| QA01 | `dt_baixa < dt_solicitacao` (datas contraditórias) |
| QA02 | Filha com `dt_solicitacao` anterior à da mãe |
| QA03 | `id_solicitacao_origem` inexistente (órfã) ou de outro caso |
| QA04 | Ciclo no autorrelacionamento |
| QA05 | Baixa incompleta: `id_baixa`/`ds_tipo_baixa` preenchidos sem `dt_baixa`, ou o inverso |
| QA06 | Cascata: etapa posterior com datas enquanto a anterior está vazia |
| QA07 | Descrições sem classificação (cobertura) |
| QA08 | Ambiguidade de regras na mesma categoria |
| QA09 | Saída sem entrada pareada / par com saída anterior à entrada |
| QA10 | Estoque acumulado ≠ abertos (por nível e data) |
| QA11 | Drift entre snapshots acima de limiar parametrizado |
| QA12 | Segmento com `id_segmento` sem `nm_segmento` (ou um id com mais de um nome) |

---

## 11. Dados de entrada (produtivos)

- Fonte: **dados produtivos/sistêmicos já existentes** (D13). Um **CSV de exemplo** será fornecido como caso de estudo.
- Antes de escrever regras, a LLM deve fazer **profiling** do CSV:
  - confirmar nomes/tipos das colunas contra o schema §3.1 e apontar divergências;
  - cardinalidade e lista de valores distintos de `ds_tipo_solicitacao` e `ds_tipo_baixa` (base do catálogo de regras);
  - combinações frequentes `ds_tipo_solicitacao × ds_tipo_baixa`;
  - distribuição por segmento, carteira, assunto, carteira ajustada;
  - proporção de autocontidas × encadeadas; profundidade e largura das árvores;
  - rotas entre segmentos mais comuns;
  - resultado das checagens de QA (§10);
  - **viabilidade do modelo de eventos (§6)**: quais eventos/status são inferíveis com os dados disponíveis.

### 11.1 Cenários a localizar nos dados reais (checklist de validação)

| Cenário | Descrição |
|---|---|
| S01 | Caso totalmente autocontido |
| S02 | Caso tratado de ponta a ponta num único segmento |
| S03 | Caso que tramita entre vários segmentos |
| S04 | Caso encadeado simples (cadeia linear) |
| S05 | Floresta com várias raízes no mesmo caso |
| S06 | Mistura autocontido + encadeado no mesmo caso |
| S07 | Negação pelo receptor |
| S08 | Negação/cancelamento **tardio** (testa recálculo do passado) |
| S09 | Cancelamento com filhas (testa propagação) |
| S10 | Devolução |
| S11 | Reabertura autocontida |
| S12 | Reabertura encadeada |
| S13 | Duplicidade |
| S14 | Mais de um evento da mesma categoria na mesma raiz (exercita ranking) |
| S15 | Casos abertos (estoque) |
| S16 | Anomalias de QA |

Para validar os SQLs, propor uma **amostra curada** de casos reais (alguns por cenário) com o resultado esperado revisado pelo dono do problema (`gabarito_amostra (id_caso, cd_cenario, ds_esperado)`). Cenários não encontrados nos dados devem ser reportados, não simulados.

---

## 12. Entregáveis SQL da MVP (ordem sugerida)

1. **Profiling** do CSV/dados produtivos (§11).
2. **Catálogo de regras** inicial (`VALUES` com UUIDs literais, §8.3) + esqueleto da documentação de regras.
3. **Normalização + classificação do domínio** (§8.4), para tipo de solicitação e tipo de baixa.
4. **Árvore:** `id_raiz`, profundidade, caminho (§9.1).
5. **Enriquecimento:** solicitações + classificação + flags (`fl_falso_positivo`, `fl_reabertura`, `fl_retrabalho`, `fl_potencialmente_afetada`, `nr_ciclo`, `ds_motivo_flag`).
6. **Alinhamento entrada × saída** por ranking (§9.2).
7. **Inferência de reabertura** + índice (§9.3, §7.1).
8. **Eventos de negócio** padronizados (§6.4), **apenas o subconjunto viável** segundo o profiling.
9. **Fluxo diário:** entradas, saídas, estoque por dia × nível × segmento (e dimensões categóricas quando pedido) (§7).
10. **QA** (§10), incluindo estoque acumulado = abertos e validação contra `gabarito_amostra`.

Cada SQL deve referenciar, em comentário, os `id_regra` que aplica.

---

## 13. Tabelas oficiais (pós-MVP) [PROPOSTA]

| Tabela (Iceberg) | Grão | Conteúdo / observação |
|---|---|---|
| `regras_classificacao` | 1 linha por versão de regra | §8.3; append-only, UUID por regra e por versão, campos de controle |
| `de_para_curado` | 1 linha por descrição curada (versionada) | Precede o regex |
| `classificacao_dominio` | descrição × categoria | Resultado materializado com `id_regra`/`id_versao_regra`; reconstruída quando regras ou domínio mudam |
| `solicitacao_enriquecida` | 1 linha por solicitação | Legado + raiz + classificação + flags |
| `evento_negocio` | 1 linha por evento de negócio | Eventos-alvo viáveis (§6.4) com segmento, nível, regra de origem, flags |
| `ciclo_segmento` | 1 linha por ciclo caso × segmento | Entrada/saída pareadas, `nr_ciclo`, status final |
| `fato_fluxo_diario` | dia × nível × segmento (× dimensões) | Entradas, saídas, estoque; particionada por mês |
| `indicador_reabertura` | período × segmento × categoria | Índices por ciclo e por caso |
| `qa_resultado` | execução × checagem | Resultados das checagens §10, inclusive drift |

Diretrizes:
- Recarga **idempotente e completa** (D6); particionamento por data de evento quando aplicável.
- Toda linha derivada carrega `id_regra`/`id_versao_regra` que a gerou (rastreabilidade).
- Nunca excluir eventos: invalidar via flags (D7).

---

## 14. Fora de escopo por ora
- Criação de banco e geração de dados fictícios (D13).
- Categorização de motivos (D12).
- TMA e lead time detalhados (D3): manter colunas e datas que permitam calculá-los depois.
- Tabela separada de atividades executadas (ideal reconhecido; a MVP opera sobre a tabela mista).
- Cálculo da carteira ajustada (já vem pronta).
- Dias úteis / horário de expediente.

## 15. Pendências consolidadas
- [PENDENTE] Existe registro de **aceite**/início de tratamento no legado?
- [PENDENTE] Viabilidade do **modelo de eventos (§6)** com os dados reais.
- [PENDENTE] Estratégia de pareamento **FIFO vs LIFO** por tipo de cadeia.
- [PENDENTE] Intervalo mínimo para caracterizar **reabertura**.
- [PENDENTE] Janela de **recálculo** e N dias de "sujeito a revisão"/maturação.
- [PENDENTE] Construção do **catálogo e da documentação de regras** (não existem hoje).
- [PENDENTE] Confirmação de nomes/tipos das colunas categóricas contra o CSV.
- [PENDENTE] Validação, pelo dono do problema, de todas as seções marcadas [PROPOSTA].

## 16. Convenções
- `snake_case`; prefixos: `id_` identificador, `dt_` data/hora, `ds_` descrição, `nm_` nome, `cd_` código, `fl_` flag booleana, `nr_` número/ordinal, `qt_` quantidade, `pr_` parâmetro.
- Timestamps em `TIMESTAMP(3)`; cálculos de duração em horas como base única.
- Identificadores de regras e versões: UUID (texto), gerados uma vez e gravados como literais.
- Dialeto: Trino SQL (Athena engine v3). Evitar funções não suportadas no Athena; quando inevitável, sinalizar alternativa.
- Lógica de regex isolada em CTEs/tabelas próprias; SQL de negócio nunca contém regex inline.
- Diagramas sempre em **Mermaid**.
