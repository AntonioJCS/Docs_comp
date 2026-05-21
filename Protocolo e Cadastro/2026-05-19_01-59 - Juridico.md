# 🏛️ Visão Arquitetural Geral da Esteira Jurídica

O primeiro diagrama representa a visão macro da arquitetura operacional da sua esteira jurídica, separando claramente:

* fluxo operacional;
* caracterização da entrada;
* pipeline técnico;
* preparação operacional;
* integração sistêmica.

```mermaid
flowchart LR

    %% =====================================================
    %% ENTRADA DOCUMENTAL
    %% =====================================================

    ED[Entrada Documental]

    %% =====================================================
    %% CAMADA 1 — AQUISIÇÃO
    %% =====================================================

    subgraph C1["1. Camada de Origem e Aquisição"]

        O1[Origem da Demanda]
        O2[Canal de Transmissão]
        O3[Canal de Recepção]

    end

    %% =====================================================
    %% CAMADA 2 — CARACTERIZAÇÃO
    %% =====================================================

    subgraph C2["2. Camada de Caracterização da Entrada"]

        C21[Natureza da Informação]
        C22[Estruturação Inicial]
        C23[Estratégia Operacional]
        C24[Dependência Humana]
        C25[Confiabilidade]
        C26[Risco Operacional]
        C27[Criticidade]
        C28[Necessidade de Processamento]

    end

    %% =====================================================
    %% CAMADA 3 — PROCESSAMENTO
    %% =====================================================

    subgraph C3["3. Pipeline de Processamento"]

        P1[Digitalização]
        P2[OCR]
        P3[NLP]
        P4[Classificação]
        P5[Distribuição]
        P6[Redistribuição]
        P7[Validação Especializada]

    end

    %% =====================================================
    %% CAMADA 4 — RESULTADO
    %% =====================================================

    subgraph C4["4. Resultado Operacional"]

        R1[Estruturação Final]
        R2[Qualidade Operacional]
        R3[Automação Obtida]
        R4[Confiabilidade Final]

    end

    %% =====================================================
    %% CAMADA 5 — TRATAMENTO
    %% =====================================================

    subgraph C5["5. Tratamento Operacional"]

        T1[Pré-cadastro]
        T2[Cadastro]
        T3[Sistema Tratador]

    end

    %% =====================================================
    %% FLUXO
    %% =====================================================

    ED --> O1
    O1 --> O2
    O2 --> O3

    O3 --> C21
    O3 --> C22
    O3 --> C23

    C21 --> C28
    C22 --> C28
    C23 --> C28

    C28 --> P1
    C28 --> P2
    C28 --> P3

    P1 --> P2
    P2 --> P3
    P3 --> P4

    P4 --> P5
    P5 --> P6
    P6 --> P7

    P7 --> R1
    R1 --> R2
    R2 --> R3
    R3 --> R4

    R4 --> T1
    T1 --> T2
    T2 --> T3
```

---

# 🧩 Camada 1 — Origem e Aquisição

Esse diagrama detalha exclusivamente:

* quem gera a demanda;
* como ela é transmitida;
* como ela chega operacionalmente.

Aqui você separa claramente:

```plaintext
Origem ≠ Transmissão ≠ Recepção
```

---

```mermaid
flowchart LR

    %% =====================================================
    %% ORIGEM
    %% =====================================================

    subgraph ORI["Origem da Demanda"]

        OR1[Tribunais]
        OR2[Oficiais de Justiça]
        OR3[Órgãos Reguladores]
        OR4[Polícia]
        OR5[Advogados]
        OR6[Clientes]
        OR7[Fornecedores]

    end

    %% =====================================================
    %% TRANSMISSÃO
    %% =====================================================

    subgraph TRA["Canal de Transmissão"]

        TR1[Oficial de Justiça]
        TR2[Correios]
        TR3[E-mail]
        TR4[API]
        TR5[Convênio]
        TR6[RPA / Crawler]

    end

    %% =====================================================
    %% RECEPÇÃO
    %% =====================================================

    subgraph REC["Canal de Recepção"]

        RE1[Agência]
        RE2[Polo]
        RE3[E-mail Corporativo]
        RE4[Integração Sistêmica]
        RE5[Monitoramento Interno]

    end

    %% =====================================================
    %% RELAÇÕES
    %% =====================================================

    OR1 --> TR1
    OR1 --> TR5
    OR1 --> TR6

    OR2 --> TR1

    OR3 --> TR4

    OR4 --> TR2

    OR5 --> TR3
    OR5 --> TR2

    OR6 --> TR2

    OR7 --> TR3
    OR7 --> TR4

    %% =====================================================
    %% RECEPÇÃO
    %% =====================================================

    TR1 --> RE1
    TR1 --> RE2

    TR2 --> RE1
    TR2 --> RE2

    TR3 --> RE3

    TR4 --> RE4

    TR5 --> RE5

    TR6 --> RE5
```

---

# 🧠 Camada 2 — Caracterização Analítica da Entrada

Esse é provavelmente o diagrama mais importante do ponto de vista analítico.

Ele transforma a entrada documental em:

> um objeto classificável.

---

```mermaid
flowchart TB

    ED[Entrada Documental]

    %% =====================================================
    %% CARACTERIZAÇÃO
    %% =====================================================

    subgraph CAR["Caracterização Analítica"]

        C1[Natureza]
        C2[Estruturação Inicial]
        C3[Estratégia Operacional]
        C4[Dependência Humana]
        C5[Confiabilidade]
        C6[Risco Operacional]
        C7[Criticidade]
        C8[Automação]
        C9[Latência Esperada]

    end

    %% =====================================================
    %% NATUREZA
    %% =====================================================

    subgraph NAT["Natureza"]

        N1[Físico]
        N2[Eletrônico]

    end

    %% =====================================================
    %% ESTRUTURAÇÃO
    %% =====================================================

    subgraph EST["Estruturação Inicial"]

        E1[Não Estruturado]
        E2[Semi Estruturado]
        E3[Estruturado]

    end

    %% =====================================================
    %% ESTRATÉGIA
    %% =====================================================

    subgraph OPE["Estratégia Operacional"]

        OP1[Busca Passiva]
        OP2[Busca Ativa]
        OP3[Integração Sistêmica]

    end

    %% =====================================================
    %% RELAÇÕES
    %% =====================================================

    ED --> C1
    ED --> C2
    ED --> C3
    ED --> C4
    ED --> C5
    ED --> C6
    ED --> C7
    ED --> C8
    ED --> C9

    C1 --> NAT
    C2 --> EST
    C3 --> OPE
```

---

# ⚙️ Pipeline Técnico de Processamento

Aqui está o pipeline operacional real.

Esse diagrama representa:

* transformação;
* enriquecimento;
* classificação;
* roteamento;
* redistribuição.

---

```mermaid
flowchart LR

    %% =====================================================
    %% ENTRADA
    %% =====================================================

    E0[Entrada Documental]

    %% =====================================================
    %% PROCESSAMENTO
    %% =====================================================

    E0 --> P1[Digitalização]

    P1 --> P2[OCR]

    P2 --> P3[NLP]

    P3 --> P4[Classificação Generalista]

    P4 --> D1[Fila de Distribuição Inicial]

    D1 --> D2[Distribuição Especializada]

    D2 --> V1[Validação Especializada]

    %% =====================================================
    %% DECISÃO
    %% =====================================================

    V1 -->|Correto| P5[Fila de Pré-cadastro]

    V1 -->|Incorreto| D2

    %% =====================================================
    %% PRÉ-CADASTRO
    %% =====================================================

    P5 --> P6[Captura de Dados Obrigatórios]

    P6 --> P7[Identificação do Sistema Destino]

    %% =====================================================
    %% CADASTRO
    %% =====================================================

    P7 --> C1[Cadastro Direto]

    P7 --> C2[Payload Estruturado]

    C2 --> C3[Integração via FTP / E-mail / API]

    C3 --> C4[Automação de Cadastro]

    %% =====================================================
    %% SISTEMA FINAL
    %% =====================================================

    C1 --> S1[Sistema Tratador]

    C4 --> S1
```

---

# 📊 Modelo Analítico de Risco Operacional

Esse último diagrama conecta diretamente:

* canal;
* estruturação;
* risco;
* dependência humana;
* confiabilidade.

Ele é extremamente útil para:

* KPIs;
* dashboards;
* heatmaps;
* score operacional;
* priorização de automação.

---

```mermaid
flowchart TB

    %% =====================================================
    %% CANAIS
    %% =====================================================

    subgraph CAN["Canal de Recepção"]

        C1[Agência]
        C2[Polo]
        C3[E-mail]
        C4[API]

    end

    %% =====================================================
    %% ESTRUTURAÇÃO
    %% =====================================================

    subgraph EST["Estruturação"]

        E1[Não Estruturado]
        E2[Semi Estruturado]
        E3[Estruturado]

    end

    %% =====================================================
    %% RISCO
    %% =====================================================

    subgraph RIS["Risco Operacional"]

        R1[Alto]
        R2[Médio]
        R3[Baixo]

    end

    %% =====================================================
    %% CONFIABILIDADE
    %% =====================================================

    subgraph CON["Confiabilidade"]

        F1[Baixa]
        F2[Média]
        F3[Alta]

    end

    %% =====================================================
    %% DEPENDÊNCIA HUMANA
    %% =====================================================

    subgraph HUM["Dependência Humana"]

        H1[Alta]
        H2[Média]
        H3[Baixa]

    end

    %% =====================================================
    %% RELAÇÕES
    %% =====================================================

    C1 --> E1
    C2 --> E1
    C3 --> E2
    C4 --> E3

    E1 --> R1
    E2 --> R2
    E3 --> R3

    E1 --> F1
    E2 --> F2
    E3 --> F3

    E1 --> H1
    E2 --> H2
    E3 --> H3
```
