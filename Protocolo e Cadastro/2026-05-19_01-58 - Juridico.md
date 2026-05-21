# 🏛️ Objetivo do Modelo de Dados

O seu cenário possui características muito fortes de:

* ingestão documental;
* event sourcing;
* workflow operacional;
* roteamento;
* classificação documental;
* analytics operacional;
* governança jurídica.

Então o modelo ideal não é apenas um “modelo operacional”.

Ele precisa suportar simultaneamente:

| Necessidade | Objetivo              |
| ----------- | --------------------- |
| Operacional | Tratamento da esteira |
| Analytics   | KPIs, SLA, backlog    |
| Auditoria   | Rastreabilidade       |
| IA          | Classificação         |
| Integração  | Sistemas diversos     |
| Governança  | Taxonomias            |
| Histórico   | Evolução temporal     |

---

# 🧩 Estratégia Arquitetural Recomendada

Seu modelo deveria ser dividido em:

| Camada           | Objetivo                      |
| ---------------- | ----------------------------- |
| Core Operacional | Entrada documental e workflow |
| Dimensional      | Classificações e taxonomias   |
| Eventos          | Histórico operacional         |
| Integração       | Sistemas externos             |
| Analytics        | Métricas derivadas            |

---

# 🧠 Conceito Central do Modelo

O principal objeto do sistema é:

```plaintext id="7f8h2w"
Entrada Documental
```

Ela é:

* recebida;
* classificada;
* processada;
* distribuída;
* pré-cadastrada;
* cadastrada;
* integrada;
* tratada.

---

# 🏗️ Modelo Conceitual Principal

---

# 📥 Entidade Central — EntradaDocumental

Representa:

* petição;
* ofício;
* andamento;
* solicitação;
* documento;
* comunicação.

---

## EntradaDocumental

| Campo                     | Tipo     | Descrição             |
| ------------------------- | -------- | --------------------- |
| entrada_documental_id     | UUID     | PK                    |
| protocolo_id              | UUID     | Protocolo rastreável  |
| etiqueta_id               | UUID     | Taxonomia operacional |
| origem_id                 | FK       | Origem da demanda     |
| transmissao_id            | FK       | Canal de transmissão  |
| recepcao_id               | FK       | Canal de recepção     |
| estrategia_operacional_id | FK       | Busca ativa/passiva   |
| estrutura_inicial_id      | FK       | Estruturação inicial  |
| natureza_id               | FK       | Física ou eletrônica  |
| criticidade_id            | FK       | Criticidade           |
| status_atual_id           | FK       | Estado atual          |
| data_recebimento          | DATETIME | Recepção              |
| data_protocolo            | DATETIME | Protocolização        |
| hash_documental           | VARCHAR  | Integridade           |
| possui_anexo              | BOOLEAN  | Indicador             |
| observacao                | TEXT     | Observações           |

---

# 🏷️ EtiquetaOperacional

A etiqueta é:

* taxonomia;
* classificação;
* metadata operacional.

---

## EtiquetaOperacional

| Campo              | Tipo    |
| ------------------ | ------- |
| etiqueta_id        | UUID    |
| codigo_etiqueta    | VARCHAR |
| tipo_demanda       | VARCHAR |
| especialidade      | VARCHAR |
| instancia_judicial | VARCHAR |
| possui_diligencia  | BOOLEAN |
| comarca            | VARCHAR |
| uf                 | VARCHAR |
| canal_macro        | VARCHAR |
| prioridade         | VARCHAR |

---

# 🌐 OrigemDemanda

---

## OrigemDemanda

| Campo        | Tipo    |
| ------------ | ------- |
| origem_id    | UUID    |
| nome_origem  | VARCHAR |
| tipo_origem  | VARCHAR |
| grupo_origem | VARCHAR |

---

# 🚚 CanalTransmissao

---

## CanalTransmissao

| Campo            | Tipo    |
| ---------------- | ------- |
| transmissao_id   | UUID    |
| nome_transmissao | VARCHAR |
| tipo_transmissao | VARCHAR |

Exemplos:

* Oficial de Justiça;
* Correios;
* API;
* E-mail;
* Convênio.

---

# 📬 CanalRecepcao

---

## CanalRecepcao

| Campo         | Tipo    |
| ------------- | ------- |
| recepcao_id   | UUID    |
| nome_recepcao | VARCHAR |
| tipo_recepcao | VARCHAR |
| localidade    | VARCHAR |
| unidade       | VARCHAR |

Exemplos:

* Agência;
* Polo;
* API;
* E-mail corporativo.

---

# 🧱 Estruturação

---

## EstruturaInformacao

| Campo          | Tipo    |
| -------------- | ------- |
| estrutura_id   | UUID    |
| nome_estrutura | VARCHAR |

Valores:

* Não estruturado;
* Semi estruturado;
* Estruturado.

---

# 📄 NaturezaInformacao

---

## NaturezaInformacao

| Campo         | Tipo    |
| ------------- | ------- |
| natureza_id   | UUID    |
| nome_natureza | VARCHAR |

Valores:

* Física;
* Eletrônica.

---

# ⚙️ EstratégiaOperacional

---

## EstrategiaOperacional

| Campo                     | Tipo    |
| ------------------------- | ------- |
| estrategia_operacional_id | UUID    |
| nome_estrategia           | VARCHAR |

Valores:

* Busca ativa;
* Busca passiva;
* Integração sistêmica.

---

# ⚠️ Criticidade

---

## Criticidade

| Campo             | Tipo    |
| ----------------- | ------- |
| criticidade_id    | UUID    |
| nivel_criticidade | VARCHAR |
| score_criticidade | INTEGER |

---

# 🔄 Workflow Operacional

Aqui está o coração da esteira.

---

# 📋 Fila

---

## Fila

| Campo         | Tipo    |
| ------------- | ------- |
| fila_id       | UUID    |
| nome_fila     | VARCHAR |
| tipo_fila     | VARCHAR |
| especialidade | VARCHAR |
| possui_ia     | BOOLEAN |
| ordem_fluxo   | INTEGER |

Tipos:

* Distribuição inicial;
* Distribuição especializada;
* Pré-cadastro;
* Cadastro.

---

# 📌 MovimentacaoFila

Essa é uma das entidades mais importantes.

Ela permite:

* SLA;
* aging;
* lead time;
* throughput;
* backlog;
* redistribuição;
* auditoria.

---

## MovimentacaoFila

| Campo                 | Tipo     |
| --------------------- | -------- |
| movimentacao_id       | UUID     |
| entrada_documental_id | FK       |
| fila_id               | FK       |
| status_id             | FK       |
| data_entrada_fila     | DATETIME |
| data_saida_fila       | DATETIME |
| usuario_id            | FK       |
| automacao_id          | FK       |
| motivo_redistribuicao | TEXT     |
| tempo_permanencia_seg | BIGINT   |

---

# 🤖 ProcessamentoTecnico

Representa:

* OCR;
* NLP;
* classificação;
* parsing;
* digitalização.

---

## ProcessamentoTecnico

| Campo                 | Tipo     |
| --------------------- | -------- |
| processamento_id      | UUID     |
| entrada_documental_id | FK       |
| tipo_processamento    | VARCHAR  |
| modelo_utilizado      | VARCHAR  |
| score_confianca       | DECIMAL  |
| sucesso               | BOOLEAN  |
| data_processamento    | DATETIME |

---

# 🧠 ClassificacaoIA

Separar IA do processamento geral é importante.

---

## ClassificacaoIA

| Campo                  | Tipo    |
| ---------------------- | ------- |
| classificacao_ia_id    | UUID    |
| entrada_documental_id  | FK      |
| classificacao_prevista | VARCHAR |
| classificacao_final    | VARCHAR |
| score_modelo           | DECIMAL |
| validado_humano        | BOOLEAN |

---

# 📋 PréCadastro

---

## PreCadastro

| Campo                 | Tipo     |
| --------------------- | -------- |
| pre_cadastro_id       | UUID     |
| entrada_documental_id | FK       |
| tipo_caso             | VARCHAR  |
| numero_processo_cnj   | VARCHAR  |
| especialidade         | VARCHAR  |
| sistema_destino_id    | FK       |
| novo_processo         | BOOLEAN  |
| andamento_existente   | BOOLEAN  |
| data_finalizacao      | DATETIME |

---

# 🖥️ SistemaTratador

---

## SistemaTratador

| Campo              | Tipo    |
| ------------------ | ------- |
| sistema_destino_id | UUID    |
| nome_sistema       | VARCHAR |
| tipo_sistema       | VARCHAR |

Exemplos:

* ONE;
* Salesforce;
* NM;
* FQ;
* Vitra.

---

# 🔄 Integração

---

## IntegracaoCadastro

| Campo                 | Tipo     |
| --------------------- | -------- |
| integracao_id         | UUID     |
| entrada_documental_id | FK       |
| tipo_integracao       | VARCHAR  |
| payload_referencia    | VARCHAR  |
| status_integracao     | VARCHAR  |
| data_envio            | DATETIME |
| data_confirmacao      | DATETIME |

Tipos:

* Direta;
* FTP;
* API;
* E-mail estruturado.

---

# 📊 Modelo de Eventos

Aqui está o principal diferencial arquitetural.

Você precisa de uma camada orientada a eventos.

---

# 📜 EventoOperacional

---

## EventoOperacional

| Campo                 | Tipo     |
| --------------------- | -------- |
| evento_id             | UUID     |
| entrada_documental_id | FK       |
| tipo_evento           | VARCHAR  |
| data_evento           | DATETIME |
| origem_evento         | VARCHAR  |
| payload_evento        | JSON     |

Exemplos:

* protocolo_gerado;
* redistribuido;
* ocr_executado;
* classificacao_corrigida;
* cadastro_realizado.

---

# 🧠 Modelo Analítico Derivado

A partir desse modelo você consegue derivar:

| Métrica           | Fonte             |
| ----------------- | ----------------- |
| SLA               | MovimentacaoFila  |
| Lead Time         | EventoOperacional |
| Aging             | Status atual      |
| Retrabalho        | Redistribuição    |
| Taxa OCR          | Processamento     |
| Efetividade IA    | ClassificacaoIA   |
| Confiabilidade    | Estruturação      |
| Risco operacional | Canal + natureza  |

---

# 🏗️ Relacionamento Macro

---

```mermaid id="g0u0dc"
erDiagram

    EntradaDocumental ||--|| EtiquetaOperacional : possui
    EntradaDocumental ||--|| OrigemDemanda : origem
    EntradaDocumental ||--|| CanalTransmissao : transmissao
    EntradaDocumental ||--|| CanalRecepcao : recepcao
    EntradaDocumental ||--|| EstruturaInformacao : estrutura
    EntradaDocumental ||--|| NaturezaInformacao : natureza
    EntradaDocumental ||--|| EstrategiaOperacional : estrategia
    EntradaDocumental ||--|| Criticidade : criticidade

    EntradaDocumental ||--o{ MovimentacaoFila : movimenta
    EntradaDocumental ||--o{ ProcessamentoTecnico : processa
    EntradaDocumental ||--o{ EventoOperacional : gera
    EntradaDocumental ||--o{ ClassificacaoIA : classifica

    EntradaDocumental ||--|| PreCadastro : possui

    PreCadastro ||--|| SistemaTratador : direciona

    EntradaDocumental ||--o{ IntegracaoCadastro : integra

    MovimentacaoFila }o--|| Fila : utiliza
```
