```mermaid

flowchart LR

    %% =====================================================
    %% ORIGEM DA INFORMAÇÃO
    %% =====================================================

    subgraph ORI["Origem da Informação"]

        O1[Órgão Legal<br/>Oficial de Justiça]
        O2[Órgão Legal<br/>Tribunais]
        O3[Órgão Legal<br/>Domicílio Judicial Eletrônico]
        O4[Correios]
        O5[Advogado]
        O6[Cliente]
        O7[Fornecedor]

    end

    %% =====================================================
    %% ENTRADA DOCUMENTAL
    %% =====================================================

    subgraph ENT["Entrada Documental"]

        P1[Polo]
        P2[Agência]

        E1[E-mail]
        E2[API]
        E3[Convênio]
        E4[Crawler / Raspa Tela]
        E5[RPA]
        E6[Monitoramento Manual]

    end

    %% =====================================================
    %% RELAÇÃO ORIGEM -> CANAL
    %% =====================================================

    O1 --> P1
    O1 --> E1

    O2 --> E4
    O2 --> E5
    O2 --> E6
    O2 --> E3

    O3 --> E2

    O4 --> P2

    O5 --> P2
    O5 --> E1

    O6 --> P1

    O7 --> E1
    O7 --> E2

    %% =====================================================
    %% ESTRUTURAÇÃO INICIAL
    %% =====================================================

    subgraph EI["Estruturação Inicial"]

        EI1[Não Estruturado]
        EI2[Semi Estruturado]
        EI3[Estruturado]

    end

    P1 --> EI1
    P2 --> EI1

    E1 --> EI1

    E4 --> EI2
    E5 --> EI2
    E6 --> EI2

    E2 --> EI3
    E3 --> EI3

    %% =====================================================
    %% ESTRATÉGIA OPERACIONAL
    %% =====================================================

    subgraph EST["Estratégia Operacional"]

        EST1[Recebimento Passivo]
        EST2[Busca Ativa]
        EST3[Integração Sistêmica]

    end

    EI1 --> EST1
    EI2 --> EST2
    EI3 --> EST3

    %% =====================================================
    %% PROCESSAMENTO
    %% =====================================================

    subgraph PROC["Processamento"]

        PR1[Digitalização]
        PR2[OCR]
        PR3[NLP]
        PR4[Parsing]
        PR5[RPA]
        PR6[Integração Estruturada]

    end

    EST1 --> PR1
    PR1 --> PR2
    PR2 --> PR3

    EST2 --> PR4
    EST2 --> PR5

    EST3 --> PR6

    %% =====================================================
    %% ESTRUTURAÇÃO FINAL
    %% =====================================================

    subgraph EF["Estruturação de Saída"]

        EF1[Não Estruturado]
        EF2[Semi Estruturado]
        EF3[Estruturado]

    end

    PR1 --> EF1

    PR2 --> EF2
    PR3 --> EF3

    PR4 --> EF2
    PR5 --> EF2

    PR6 --> EF3

    %% =====================================================
    %% PROTOCOLO
    %% =====================================================

    EF1 --> PROT[Protocolo]
    EF2 --> PROT
    EF3 --> PROT

    PROT --> F1[Nova Pasta]
    PROT --> F2[Andamento em Pasta Existente]

    %% =====================================================
    %% LEGENDA
    %% =====================================================

    subgraph LEG["Legenda"]

        L1[Físico / Não eletrônico]
        L2[Eletrônico]

    end

    %% =====================================================
    %% CORES
    %% =====================================================

    classDef fisico fill:#ffe5e5,stroke:#cc0000,color:#000;
    classDef eletronico fill:#e5f1ff,stroke:#0066cc,color:#000;

    class P1,P2 fisico;
    class E1,E2,E3,E4,E5,E6 eletronico;

    class L1 fisico;
    class L2 eletronico;	
	```