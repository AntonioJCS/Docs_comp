# Protocolo e Classificação de Canais de Entrada nas Esteiras Jurídicas

## Visão Geral da Protocolização

Em uma esteira jurídica, a etapa de protocolização representa o principal ponto de entrada operacional das informações e documentos relacionados aos processos jurídicos. Toda entrada documental relevante para a operação tende a passar, direta ou indiretamente, por essa etapa, independentemente da origem, formato ou finalidade do documento.

A protocolização possui como principal objetivo formalizar o recebimento documental dentro do ecossistema jurídico, garantindo rastreabilidade, auditoria, persistência histórica, distribuição operacional e integração entre sistemas. Cada documento ou conjunto documental recebido gera um identificador único de protocolo, permitindo acompanhar o ciclo de vida da informação ao longo da esteira.

Os protocolos podem representar tanto eventos que originam novos processos jurídicos quanto movimentações relacionadas a processos já existentes. Isso significa que nem toda entrada protocolada resulta na criação de uma nova pasta/processo. Em muitos casos, o protocolo apenas representa um novo andamento, uma anexação documental, uma prova, uma decisão judicial, uma atualização processual ou qualquer outro evento operacional relacionado a uma pasta previamente existente.

---

# Natureza das Entradas Documentais

As entradas documentais da operação jurídica podem possuir múltiplas origens, formatos e níveis de padronização. De forma macro, as entradas normalmente podem ser classificadas em eletrônicas e não eletrônicas.

| Natureza       | Descrição                       |
| -------------- | ------------------------------- |
| Eletrônica     | Documento originalmente digital |
| Não eletrônica | Documento originalmente físico  |

Essa classificação representa a origem física da informação, não necessariamente seu grau de estruturação. Um documento digital pode continuar semanticamente não estruturado, como ocorre em PDFs escaneados, imagens ou e-mails livres.

---

# Exemplos de Entradas Eletrônicas

As entradas eletrônicas normalmente possuem maior potencial de automação e integração sistêmica.

| Categoria              | Exemplos                                     |
| ---------------------- | -------------------------------------------- |
| APIs judiciais         | CNJ, tribunais estaduais, tribunais federais |
| Integrações sistêmicas | Sistemas internos, fornecedores jurídicos    |
| Captura automatizada   | Crawlers, scraping, busca ativa              |
| Comunicação digital    | E-mails, anexos eletrônicos                  |
| Uploads                | Portais jurídicos, upload operacional        |
| Mensageria             | Kafka, SQS, RabbitMQ, webhooks               |

As entradas eletrônicas podem possuir diferentes graus de padronização, variando entre totalmente estruturadas e totalmente não estruturadas.

---

# Exemplos de Entradas Não Eletrônicas

As entradas não eletrônicas normalmente possuem maior dependência operacional e documental.

| Categoria              | Exemplos                     |
| ---------------------- | ---------------------------- |
| Correspondência física | AR, notificações, intimações |
| Documentos físicos     | Petições, laudos, pareceres  |
| Atendimento presencial | Entrega em agência ou polo   |
| Digitalizações         | Scanner, fotos, PDFs imagem  |

Esse tipo de entrada frequentemente exige digitalização, OCR, classificação documental e validação humana.

---

# Papel do Grau de Estruturação

O grau de estruturação representa a principal dimensão de classificação das entradas documentais, pois indica o nível de prontidão computacional do dado no momento da aquisição.

Essa classificação possui impacto direto sobre:

* esforço operacional;
* custo de processamento;
* dependência humana;
* capacidade de automação;
* tempo até disponibilidade analítica;
* risco operacional;
* qualidade da informação;
* confiabilidade da extração;
* complexidade tecnológica do tratamento.

O nível de estruturação funciona como um indicador indireto da maturidade computacional da entrada documental.

---

# Classificação por Estruturação

| Tipo             | Definição                                                        |
| ---------------- | ---------------------------------------------------------------- |
| Estruturado      | Dados consumíveis diretamente por sistemas                       |
| Semi estruturado | Dados parcialmente organizados, exigindo parsing ou normalização |
| Não estruturado  | Dados que exigem OCR, NLP, STT ou interpretação humana           |

---

# Dados Estruturados

Dados estruturados possuem schema previsível, organização padronizada e baixa ambiguidade semântica.

## Características

| Característica             | Comportamento |
| -------------------------- | ------------- |
| Schema conhecido           | Sim           |
| Estrutura previsível       | Sim           |
| Consumo sistêmico imediato | Sim           |
| Dependência humana         | Baixa         |
| Potencial analítico        | Alto          |
| Risco operacional          | Baixo         |

## Exemplos

| Exemplo             | Observação                |
| ------------------- | ------------------------- |
| API CNJ             | Alto grau de padronização |
| APIs de tribunais   | Dados estruturados        |
| CSV padronizado     | Estrutura tabular         |
| XML/JSON contratual | Schema conhecido          |

---

# Dados Semi Estruturados

Dados semi estruturados possuem algum grau de organização, porém não seguem um padrão completamente rígido.

## Características

| Característica           | Comportamento |
| ------------------------ | ------------- |
| Estrutura parcial        | Sim           |
| Variabilidade contextual | Média         |
| Parsing necessário       | Sim           |
| Dependência humana       | Parcial       |
| Potencial analítico      | Médio/alto    |

## Exemplos

| Exemplo            | Observação                        |
| ------------------ | --------------------------------- |
| E-mails            | Corpo textual variável            |
| HTML de tribunais  | Estrutura parcialmente previsível |
| JSONs heterogêneos | Variação por fornecedor           |
| Crawlers           | Dependência de layout             |

---

# Dados Não Estruturados

Dados não estruturados não possuem organização diretamente interpretável pelos sistemas.

## Características

| Característica     | Comportamento             |
| ------------------ | ------------------------- |
| Schema conhecido   | Não                       |
| OCR/NLP/STT        | Frequentemente necessário |
| Ambiguidade        | Alta                      |
| Dependência humana | Alta                      |
| Risco operacional  | Elevado                   |

## Exemplos

| Exemplo             | Observação                   |
| ------------------- | ---------------------------- |
| PDF imagem          | Sem camada textual           |
| Documento escaneado | Dependente de OCR            |
| Fotos               | Necessidade de interpretação |
| Áudios              | Necessidade de STT           |

---

# Evolução da Estruturação do Dado

Em muitos casos, a informação evolui de não estruturada para estruturada ao longo da esteira.

```plaintext id="u4m9k2"
Documento físico
    ↓
Digitalização
    ↓
OCR
    ↓
Extração textual
    ↓
Normalização
    ↓
Estruturação analítica
```

Ou seja:

```plaintext id="s7p3d5"
Não estruturado
    ↓
Semi estruturado
    ↓
Estruturado
```

---

# Estruturação Como Indicador de Qualidade e Confiabilidade

O grau de estruturação também representa um indicador indireto de qualidade e confiabilidade da informação.

| Estruturação     | Confiabilidade Esperada | Motivo                          |
| ---------------- | ----------------------- | ------------------------------- |
| Estruturado      | Alta                    | Dados padronizados e validados  |
| Semi estruturado | Média                   | Parsing e interpretação parcial |
| Não estruturado  | Baixa/média             | Dependência de OCR/NLP/STT      |

Exemplo clássico:

| Cenário                 | Risco                            |
| ----------------------- | -------------------------------- |
| API CNJ                 | Baixo risco de inconsistência    |
| OCR em documento físico | Possibilidade de erro de leitura |

---

# Clusterizações

## Cenários Comuns

A matriz a seguir descreve alguns cenários comuns de entradas de documentos na esteira jurídica da instituição

| Cenário                                                                                                                                                                                                                                    | Fluxo                                                                                             | Origem da Informação              | Canal de Entrada                 | Responsável pela Captura    | Natureza       | Estruturação     | Forma de Captura        |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------- | --------------------------------- | -------------------------------- | --------------------------- | -------------- | ---------------- | ----------------------- |
| Oficial de justiça realiza entrega presencial de uma notificação judicial física em um polo operacional. O documento é recebido por um funcionário da empresa, digitalizado, processado por OCR e posteriormente protocolizado no sistema. | Oficial de justiça ► Entrega física no polo ► Funcionário recebe ► Scanner ► OCR ► Protocolização | Oficial de Justiça / Correio / AR | Atendimento Presencial (Polo)    | Equipe Interna              | Não eletrônico | Não estruturado  | Scanner + OCR           |
| Fornecedor terceirizado executa buscas automatizadas em sites de tribunais e diários oficiais utilizando RPA, crawler e scraping. Os dados encontrados são enviados para ingestão e protocolização.                                        | Tribunal / Diário Oficial ► Crawler do fornecedor ► Integração ► Protocolização                   | Tribunal / Diário Oficial         | Integração Sistêmica             | Fornecedor                  | Eletrônico     | Semi estruturado | Crawler + RPA           |
| Equipe interna da empresa executa automações de busca ativa utilizando crawler e scraping para localizar novas movimentações processuais em tribunais e diários oficiais.                                                                  | Tribunal / Diário Oficial ► Crawler interno ► Integração ► Protocolização                         | Tribunal / Diário Oficial         | Integração Sistêmica             | Equipe Interna              | Eletrônico     | Semi estruturado | Crawler + RPA           |
| Sistema interno consome diretamente os dados disponibilizados pela API do Domicílio Judicial Eletrônico do CNJ, permitindo ingestão automática das movimentações processuais.                                                              | CNJ ► API Domicílio Judicial Eletrônico ► Integração ► Protocolização                             | CNJ                               | API                              | Integração Interna          | Eletrônico     | Estruturado      | API                     |
| Equipe interna monitora caixas de e-mail corporativas utilizadas para recebimento de notificações judiciais, reclamações ou comunicações legais.                                                                                           | Órgão legal / advogado ► E-mail ► Monitoramento interno ► Protocolização                          | Oficial de Justiça / Correio / AR | E-mail                           | Equipe Interna              | Eletrônico     | Semi estruturado | Monitoramento de E-mail |
| Escritório jurídico parceiro envia arquivos estruturados contendo movimentações processuais para ingestão automatizada no sistema corporativo.                                                                                             | Escritório parceiro ► Envio de planilha CSV ► Importação sistêmica ► Protocolização               | Escritório Jurídico               | Integração Sistêmica             | Fornecedor                  | Eletrônico     | Estruturado      | Importação de Arquivo   |
| Correspondência física contendo AR judicial é recebida via Correios, digitalizada e processada internamente antes da protocolização.                                                                                                       | Correios ► Recebimento de AR físico ► Scanner ► OCR ► Protocolização                              | Oficial de Justiça / Correio / AR | Correspondência Física           | Equipe Interna              | Não eletrônico | Não estruturado  | Scanner + OCR           |
| Advogado realiza entrega presencial de documentos físicos em unidade operacional da empresa para posterior digitalização e tratamento documental.                                                                                          | Advogado ► Entrega presencial de documentos ► Digitalização ► Protocolização                      | Advogado                          | Atendimento Presencial           | Equipe Interna              | Não eletrônico | Não estruturado  | Scanner + OCR           |
| Publicações em diários oficiais são monitoradas automaticamente por mecanismos de captura que aplicam NLP para extração das informações relevantes.                                                                                        | Tribunal ► Publicação em Diário Oficial ► Captura automatizada ► NLP ► Protocolização             | Tribunal / Diário Oficial         | Captura Automatizada             | Fornecedor / Equipe Interna | Eletrônico     | Semi estruturado | Crawler + NLP           |
| Sistema corporativo interno gera automaticamente eventos processuais que são enviados para a esteira através de barramento de eventos ou mensageria.                                                                                       | Sistema interno ► Geração automática de evento ► Barramento ► Protocolização                      | Sistema Interno                   | Barramento / Mensageria          | Integração Interna          | Eletrônico     | Estruturado      | Integração Sistêmica    |
| Cliente envia áudio contendo informações processuais para canal operacional da empresa, exigindo processamento STT antes da utilização sistêmica.                                                                                          | Cliente ► Áudio enviado por canal operacional ► STT ► Protocolização                              | Cliente                           | Canal de Comunicação             | Equipe Interna              | Eletrônico     | Não estruturado  | STT                     |
| Polo operacional realiza upload manual de PDF escaneado contendo documentação processual recebida fisicamente.                                                                                                                             | Polo operacional ► Upload manual de PDF escaneado ► OCR ► Protocolização                          | Oficial de Justiça / Correio / AR | Atendimento Presencial (Polo)    | Equipe Interna              | Eletrônico     | Não estruturado  | Scanner + OCR           |
| Fornecedor disponibiliza integração direta via API proprietária contendo dados processuais estruturados para ingestão automática.                                                                                                          | Fornecedor ► API proprietária ► Integração sistêmica ► Protocolização                             | Fornecedor                        | API                              | Fornecedor                  | Eletrônico     | Estruturado      | API                     |
| Agência física da empresa recebe contrato físico de cliente, realiza digitalização e encaminha para processamento documental e protocolização.                                                                                             | Agência ► Digitalização de contrato físico ► OCR ► Protocolização                                 | Agência                           | Atendimento Presencial (Agência) | Operação Interna / Agência  | Não eletrônico | Não estruturado  | Scanner + OCR           |


## Clusterizações Possiveis

**Grupos de Entradas**
- **Integração de Alta Fidelidade (Machine-to-Machine)**
- **Operação de Ponta (Polo & Agência)**
- **Captura Ativa e Monitoramento (Automated Discovery)**
- **Colaboração de Terceiros (Partner Inbound)**


**Arquétipo:**
- **Arquétipo "Direto" (Low Touch):** Entradas via API CNJ ou Barramentos internos. O dado nasce e morre estruturado.
- **Arquétipo "Captura Ativa" (Medium Touch):** Crawlers, RPA e Monitoramento de E-mail. Exige um _parser_ ou normalização, mas não intervenção humana pesada.
- **Arquétipo "Conversão" (High Touch):** Documentos físicos, ARs, fotos e áudios. Exige uma camada de hardware (scanner) ou IA cognitiva (OCR/STT) antes de entrar na esteira.


## **Matriz de Confiabilidade vs. Estruturação (Score de Confiança)**

| **Score**  | **Cenários Incluídos**                         | **Nível de Confiança** | **Ação Recomendada** |
| ---------- | ---------------------------------------------- | ---------------------- | -------------------- |
| **Gold**   | API CNJ, Barramento Interno, APIs Fornecedores | Alta                   | Ingestão Direta      |
| **Silver** | Crawlers, RPA, Importação de Planilhas         | Média                  | Validação por Schema |
| **Bronze** | Scanner + OCR, STT, Upload Manual              | Baixa                  | Revisão Humana / QA  |

---
# Dimensões Complementares

Embora o grau de estruturação seja a principal classificação, outras dimensões continuam relevantes para analytics, governança e operação.


| Dimensão                    | Objetivo                           |
| --------------------------- | ---------------------------------- |
| Natureza da Entrada         | Separar eletrônico vs físico       |
| Canal de Entrada            | Identificar como entrou            |
| Origem da Informação        | Identificar quem originou          |
| Forma de Captura            | Identificar como foi adquirido     |
| Nível de Automação          | Medir dependência humana           |
| Responsável pela Captura    | Ownership operacional              |
| Confiabilidade da Origem    | Medir risco esperado               |
| Necessita OCR / NLP / STT   | Identificar dependência documental |
| Necessita Tratamento Humano | Medir esforço operacional          |

---

# Canal de Entrada

Representa o meio operacional pelo qual a informação entrou na esteira.

| Canal                  | Descrição              |
| ---------------------- | ---------------------- |
| API                    | Integração sistêmica   |
| EMAIL                  | Comunicação eletrônica |
| PORTAL                 | Upload operacional     |
| CRAWLER                | Captura automatizada   |
| RPA                    | Automação robótica     |
| CORREIOS               | Correspondência física |
| SCANNER                | Digitalização          |
| BARRAMENTO             | Mensageria/eventos     |
| ATENDIMENTO_PRESENCIAL | Entrega física         |

---

# Origem da Informação

Representa quem originou a informação recebida.

| Origem              | Exemplos            |
| ------------------- | ------------------- |
| ORGAO_JUDICIAL      | CNJ, tribunais      |
| FORNECEDOR          | Empresas terceiras  |
| INTERNO             | Áreas internas      |
| ESCRITORIO_JURIDICO | Parceiros jurídicos |
| ADVOGADO            | Advogado individual |
| CLIENTE             | Cliente final       |
| AGENCIA             | Agência física      |
| POLO                | Polo operacional    |
| CORREIOS            | Serviço postal      |

---

# Forma de Captura

Representa como o dado foi adquirido tecnicamente.

| Forma      | Descrição               |
| ---------- | ----------------------- |
| API        | Integração programática |
| OCR        | Extração textual        |
| NLP        | Processamento textual   |
| STT        | Speech-to-text          |
| RPA        | Automação               |
| CRAWLER    | Raspagem                |
| MANUAL     | Inserção humana         |
| UPLOAD     | Upload operacional      |
| IMPORTACAO | Importação de arquivos  |

---

# Nível de Automação

Representa o grau de intervenção humana necessária.

| Nível           | Descrição                     |
| --------------- | ----------------------------- |
| MANUAL          | Dependência humana integral   |
| SEMI_AUTOMATICO | Fluxo híbrido                 |
| AUTOMATICO      | Fluxo totalmente automatizado |

---

# Modelo Conceitual Consolidado

A classificação ideal das entradas documentais não deve ser monolítica, mas multidimensional.

```plaintext id="z8x5v1"
Entrada Documental
    ↓
Grau de Estruturação
    ↓
Natureza da Entrada
    ↓
Canal de Entrada
    ↓
Origem da Informação
    ↓
Forma de Captura
    ↓
Nível de Automação
```


---

# Aplicações Analíticas

A modelagem permite posteriormente análises como:

| Análise                  | Objetivo                        |
| ------------------------ | ------------------------------- |
| SLA por canal            | Medir eficiência operacional    |
| Custo por estruturação   | Medir esforço                   |
| Taxa de OCR              | Medir dependência documental    |
| Taxa de falha            | Medir qualidade                 |
| Retrabalho por origem    | Medir risco operacional         |
| Dependência humana       | Medir maturidade                |
| Eficiência de automações | Medir automação                 |
| Qualidade por fornecedor | Gestão de terceiros             |
| Backlog por canal        | Gestão operacional              |
| Latência até analytics   | Medir tempo de disponibilização |

---

# Conclusão Conceitual

O principal insight do modelo é que a classificação das entradas documentais não representa apenas uma categorização operacional de documentos, mas sim uma classificação da maturidade computacional da informação no momento da aquisição.

Isso transforma a protocolização não apenas em uma etapa operacional jurídica, mas também em uma camada crítica de governança, qualidade, observabilidade e engenharia de dados dentro da esteira jurídica corporativa.
