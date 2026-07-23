
## Demandantes Legais

| Agrupamento       | Demandante Legal                      | Categoria Operacional | Variações / Subtipos                | Demandas Mais Comuns em Bancos                                           |
| ----------------- | ------------------------------------- | --------------------- | ----------------------------------- | ------------------------------------------------------------------------ |
| Judiciário        | Tribunais de Justiça (TJ)             | Cível                 | TJSP, TJRJ, TJMG etc.               | Revisão contratual, fraude, negativação indevida, cobrança, danos morais |
| Judiciário        | Juizados Especiais Cíveis (JEC)       | Cível                 | Pequenas causas                     | Relação de consumo, cobranças, serviços bancários                        |
| Judiciário        | Varas Cíveis                          | Cível                 | Vara comum, empresarial, consumidor | Contratos, empréstimos, cartões, fraudes                                 |
| Judiciário        | Justiça Federal                       | Cível                 | TRF, Varas Federais                 | FGTS, FIES, BACEN, temas regulatórios                                    |
| Judiciário        | Varas do Trabalho                     | Trabalhista           | 1ª instância trabalhista            | Horas extras, assédio, verbas rescisórias                                |
| Judiciário        | Tribunais Regionais do Trabalho (TRT) | Trabalhista           | TRT-2, TRT-15 etc.                  | Recursos trabalhistas                                                    |
| Judiciário        | Tribunal Superior do Trabalho (TST)   | Trabalhista           | Instância superior                  | Recursos e uniformização jurisprudencial                                 |
| Órgãos Oficiais   | Oficiais de Justiça                   | Ofício                | Mandados presenciais                | Citação, intimação, penhora, busca de bens                               |
| Órgãos Oficiais   | Cartórios Judiciais                   | Ofício                | Secretarias e distribuições         | Solicitação documental, movimentações processuais                        |
| Órgãos Oficiais   | SISBAJUD                              | Ofício                | Bloqueio judicial                   | Bloqueio e desbloqueio de contas                                         |
| Órgãos Oficiais   | RENAJUD                               | Ofício                | Restrição veicular                  | Penhora e restrição de veículos                                          |
| Órgãos Oficiais   | INFOJUD                               | Ofício                | Dados fiscais                       | Requisição de informações fiscais                                        |
| Órgãos Oficiais   | SERASAJUD                             | Ofício                | Restrições cadastrais               | Inclusão/remoção de restrições                                           |
| Reguladores       | Banco Central (BACEN)                 | Canais Críticos       | Ouvidoria BACEN                     | Reclamações financeiras e regulatórias                                   |
| Reguladores       | CVM                                   | Canais Críticos       | Mercado financeiro                  | Fiscalização de investimentos                                            |
| Reguladores       | SUSEP                                 | Canais Críticos       | Seguros e previdência               | Produtos securitários                                                    |
| Consumidor        | PROCON                                | Canais Críticos       | Estadual e municipal                | Reclamações consumeristas                                                |
| Consumidor        | Consumidor.gov.br                     | Canais Críticos       | Plataforma federal                  | Reclamações digitais                                                     |
| Consumidor        | Reclame Aqui                          | Canais Críticos       | Plataforma privada                  | Insatisfação de clientes                                                 |
| Fiscalização      | Ministério Público (MP)               | Cível                 | Estadual e Federal                  | Ações coletivas, investigação                                            |
| Fiscalização      | Defensoria Pública                    | Cível                 | Estadual e Federal                  | Defesa de hipossuficientes                                               |
| Fiscalização      | Ministério do Trabalho                | Trabalhista           | Fiscalização trabalhista            | Irregularidades trabalhistas                                             |
| Segurança Pública | Delegacias Civis                      | Ofício                | Crimes financeiros                  | Fraudes, estelionato                                                     |
| Segurança Pública | Polícia Federal                       | Ofício                | Crimes federais                     | Lavagem de dinheiro, fraudes complexas                                   |
| Atendimento       | Ouvidoria                             | Canais Críticos       | Interna                             | Escalonamento de reclamações                                             |
| Atendimento       | SAC                                   | Canais Críticos       | Atendimento primário                | Demandas operacionais e relacionamento                                   |
| Atendimento       | Atendimento Executivo                 | Canais Críticos       | Alta criticidade                    | Clientes VIP, crises reputacionais                                       |
| Particular        | Pessoa Física                         | Cível                 | Clientes e terceiros                | Processos consumeristas                                                  |
| Particular        | Ex-funcionários                       | Trabalhista           | Colaboradores desligados            | Reclamações trabalhistas                                                 |
| Particular        | Empresas                              | Cível                 | Parceiros e fornecedores            | Contratos, cobranças, disputas comerciais                                |

| Macrogrupo                    | Exemplos                                  | Natureza                            |
| ----------------------------- | ----------------------------------------- | ----------------------------------- |
| Judiciário                    | TJ, TRT, JEC                              | Processos judiciais                 |
| Órgãos Oficiais               | Oficiais de Justiça, Cartórios, SISBAJUD  | Ordens e comunicações oficiais      |
| Reguladores e Fiscalizadores  | BACEN, CVM, SUSEP, Ministério do Trabalho | Regulação e fiscalização            |
| Defesa do Consumidor          | PROCON, Consumidor.gov.br                 | Reclamações consumeristas           |
| Atendimento e Canais Críticos | Ouvidoria, SAC, Reclame Aqui              | Mitigação reputacional e preventiva |
| Segurança Pública             | Delegacias, Polícia Federal               | Investigações                       |
| Particulares                  | Clientes, empresas, ex-funcionários       | Litígios diretos                    |


**Etapas e Definições do processo:**
O workflow do processo está na ordem dos fatos / eventos: sendo 1 entrada documental e 11 cadastro no sistema de tratamento do caso / demanda.
1. **Origem da Entrada Documental / Solicitação:** É o solicitante / demandante de algo. (Ex: Petição inicial, Oficio, Andamento Jurídico e etc.) 
	1. **Origem Legal:** Tribunais, Oficiais de Justiça Policias e etc.
	2. **Outras Origens:** Clientes, advogados e etc.
2. **Canal de Transmissão:** Canal que é utilizada para transmitir a entrada documental até o recebedor
3. **Canal de recepção / Canal de Entrada:** Canal por onde recebemos novas entradas documentais (Ex: Agencia, polo, e-mail e etc.)
	1. **Geração de Etiqueta:** Toda entrada documental recebe uma etiqueta que armazenam algumas informações do Canal de Entrada
	2. **Geração de protocolo:** Toda entrada documental recebe um protocolo para que seja sua PK rastreava para integrações e auditorias
4. **Estrutural Inicial**: Como é a estrutura inicial dos dados no momento de chega. Vai indicar o quão pronto os dados vão estar no momento de recebimento dos mesmos.
5. **Estratégia Operacional:** Busca ativa, passiva ou integração sistêmica
6. **Processamento:** Etapa com técnicas e etapas de processamento com o objetivo de tentar estruturar e classificar dados
7. **Estrutura de Saída:** 
8. **Distribuição Inicial:** OCR + NLP generalista que faz a classificação inicial e envia para filas de distribuição especializadas
9. **Distribuição Especializada**: Filas especificas em uma especialidade onde são aplicados OCR + NLP especializados na respectiva fila, que tem o objetivo de validar o item na fila e enviar para a respectiva fila especializada em pré-cadastro, ou redirecionar para outra fila de distribuição especializada até que chegue na devida fila de distribuição especializada e pré-cadastro especializado
10. **Pré-cadastro**: Fila / Etapa destinada a capturar os dados obrigatórios para que possam seguir para a etapa de cadastro
11. **Cadastro**: Etapas onde os dados obrigatórios são cadastrados no sistema onde serão de fato tratados (Ex: One, Salesforce, NM, FQ, Vitra e etc)
	1. **Cadastro Direto:** Após a etapa de pré-cadastro, logo após sua finalização, o caso já é cadastrado no sistema onde será tratado
	2. **Cadastro JSON:** Etapa intermediaria que é necessária em cenários onde quem tratou o pré-cadastro não tem acesso ou não pode ter acesso ao sistema onde o caso será tratado. Nessa situação, os dados são disponibilizados de forma padronizada de alguma forma (Ex: Diretório FTP, E-mail, API e etc) e então uma automação cadastra esses casos nos devidos sistemas de tratamento.

**Definições Relevantes:**
- **RPA (Automação Robótica de Processos):** Utiliza robôs de software (bots) para simular ações humanas.
- **Convênio:** É um acesso (Usuário e Senha) que é fornecido para que seja possível acessar sistemas com o objetivo de capturar informações. Essas informações podem ser capturadas via RPA ou download manual
- **OCR (Reconhecimento Óptico de Caracteres):** É a tecnologia que "lê" imagens, PDFs escaneados ou documentos físicos e os converte em texto digital editável e pesquisável.
- **NLP (Processamento de Linguagem Natural):** Inteligência Artificial (IA) para interpretar e extraiam significado da linguagem humana (escrita). Atua como o "cérebro" para entender contextos e realizar classificações
- **Crawler:** É um programa projetado para navegar sistematicamente pela internet. Ele funciona seguindo links de uma página para outra para rastrear e mapear sites inteiros ou grandes conjuntos de dados.
- **Web Scraping:** É a técnica de extrair dados específicos de páginas web
- **Schema Fixo:** Estrutura rígida e predefinida (Ex: Parquet, CSV, JSON), onde todos os registros seguem obrigatoriamente as mesmas colunas e tipos.
- **Schema Flexível:** Estrutura maleável e auto descritiva (Ex: JSON, XML), onde cada registro pode ter campos e formatos diferentes, facilitando expansão e adaptação.


```mermaid

flowchart LR

    %% =====================================================
    %% ORIGEM DA INFORMAÇÃO
    %% =====================================================

    subgraph ORIL["Origem Legal da Entrada Documental / Solicitação Legal"]
	    ORL1[null]
	end

    subgraph OO["Outras Origens de Entrada Documental"]
	    OO1[null]
	end

    %% =====================================================
    %% CANAL DE TRANSMISSÃO
    %% =====================================================

    subgraph TRA["Canal de Transmissão"]

        O1[Oficial de Justiça]
        O2[Tribunais]
        O3[CNJ - Domicílio Judicial Eletrônico]
        O4[Correios]
        O5[Advogado]
        O6[Cliente]
        O7[Fornecedor]

    end

    %% =====================================================
    %% ENTRADA DOCUMENTAL
    %% =====================================================

    subgraph ENT["Canal de Recepção / Canal de Entrada"]

        P1[Polo]
        P2[Agência]

        E1[E-mail]
        E2[API]
        E3[Convênio]
        E4[RPA / Crawler / Web Scraping]
        E6[Monitoramento Manual]

    end

    %% =====================================================
    %% OUTRAS ORIGENS -> CANAL TRANSMISSÃO
    %% =====================================================
	OO1 --> O5
	OO1 --> O6
    
    %% =====================================================
    %% ORIGEM LEGAL -> CANAL TRANSMISSÃO
    %% =====================================================
	ORL1 --> TRA
    

    %% =====================================================
    %% CANAL TRANSMISSÃO -> CANAL RECEPÇÃO
    %% =====================================================

    O1 --> P1
    O1 --> E1

    O2 --> E4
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
        PR2[OCR / Parsing / NLP]
        PR6[Integração Estruturada]
        PR7[Schema Fixo]
        PR8[Schema Flexivel]

    end

    EST1 --> PR1
    EST2 --> PR7
    EST2 --> PR8
    EST2 --> PR2
    PR1 --> PR2
    PR2 --> PR7
    PR2 --> PR8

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
	PR8 --> EF2

	PR7 --> EF3
    PR6 --> EF3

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
