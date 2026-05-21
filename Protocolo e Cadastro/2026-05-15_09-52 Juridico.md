
##
```mermaid
flowchart TB

%% =====================================================
%% ESTILO
%% =====================================================

classDef processual fill:#dfefff,stroke:#5b8bdc,color:#111;
classDef organizacional fill:#e8f5e9,stroke:#43a047,color:#111;
classDef operacional fill:#fff3e0,stroke:#fb8c00,color:#111;
classDef evento fill:#f3e5f5,stroke:#8e24aa,color:#111;
classDef decisao fill:#ffebee,stroke:#e53935,color:#111;

%% =====================================================
%% JURIDICO PROCESSUAL
%% =====================================================

subgraph JP["Juridico Processual"]

direction TB

JP1["1º Fase Pre Processual"]
JP2["2º Fase Postulatoria"]
JP3["3º Fase Instrucao e Defesa"]
JP4["4º Fase Decisoria"]
JP5["5º Fase Recursal"]
JP6["6º Cumprimento de Sentenca"]

JP1 --> JP2
JP2 --> JP3
JP3 --> JP4
JP4 --> JP5
JP5 --> JP6

end

class JP1,JP2,JP3,JP4,JP5,JP6 processual

%% =====================================================
%% EVENTOS JURIDICOS
%% =====================================================

subgraph EJ["Eventos Juridicos"]

direction TB

E1["Reclamacao ou Notificacao"]
E2["Peticao Inicial e Citacao"]
E3["Contestacao e Provas"]
E4["Sentenca Judicial"]
E5["Recurso"]
E6["Execucao da Sentenca"]

end

class E1,E2,E3,E4,E5,E6 evento

%% =====================================================
%% JURIDICO ORGANIZACIONAL
%% =====================================================

subgraph JO["Juridico Organizacional"]

direction TB

JO1["Canais Criticos"]
JO2["Protocolo e Cadastro"]
JO3["Subsídios"]
JO4["Representacao Juridica"]
JO5["Esteira Recursal"]
JO6["Encerramento"]

JO1 --> JO2
JO2 --> JO3
JO3 --> JO4
JO4 --> JO5
JO5 --> JO6

end

class JO1,JO2,JO3,JO4,JO5,JO6 organizacional

%% =====================================================
%% OPERACAO
%% =====================================================

subgraph OP["Capacidades Operacionais"]

direction TB

OP1["Monitoramento"]
OP2["Captura Documental"]
OP3["OCR Classificacao Cadastro"]
OP4["Producao Probatoria"]
OP5["Advogados e Escritorios"]
OP6["Gestao Recursal"]
OP7["Pagamento e Obrigacoes"]

end

class OP1,OP2,OP3,OP4,OP5,OP6,OP7 operacional

%% =====================================================
%% RELACOES
%% =====================================================

JP1 --> E1
JP2 --> E2
JP3 --> E3
JP4 --> E4
JP5 --> E5
JP6 --> E6

E1 --> JO1
E2 --> JO2
E3 --> JO3
E4 --> JO4
E5 --> JO5
E6 --> JO6

JO1 --> OP1

JO2 --> OP2
JO2 --> OP3

JO3 --> OP4

JO4 --> OP5

JO5 --> OP6

JO6 --> OP7

%% =====================================================
%% LOOP RECURSAL
%% =====================================================

JO5 -. Revisita Estrategia .-> JO3

%% =====================================================
%% OBSERVACOES
%% =====================================================

N1["Processo judicial nasce no Judiciario"]
N2["Caso operacional nasce na instituicao"]

class N1,N2 decisao

JP2 -.-> N1
JO2 -.-> N2
```

