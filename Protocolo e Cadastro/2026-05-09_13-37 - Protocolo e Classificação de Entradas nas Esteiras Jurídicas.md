# Protocolo e Classificação de Entradas nas Esteiras Jurídicas


---
# 1. Introdução

A etapa de protocolo representa a principal porta de entrada operacional das informações documentais da esteira jurídica. Seu papel vai além do simples registro documental, funcionando como camada de rastreabilidade, integração sistêmica, auditoria e governança da informação jurídica corporativa.

Toda entrada documental relevante para a operação tende a passar, direta ou indiretamente, por essa etapa, independentemente da origem, formato ou finalidade do documento. Cada documento ou conjunto documental recebido gera um identificador único de protocolo, permitindo acompanhar o ciclo de vida da informação ao longo da esteira.

A etapa de protocolo também possui forte relevância analítica e tecnológica, pois representa o primeiro ponto de contato entre a informação jurídica e os sistemas corporativos responsáveis por processamento operacional, automação, analytics e governança de dados.

---

# 2. Papel do Protocolo na Esteira Jurídica

O protocolo formaliza o recebimento documental dentro do ecossistema jurídico, permitindo rastreabilidade histórica, distribuição operacional, integração entre sistemas e persistência das informações processuais.

Nem toda entrada protocolada resulta na criação de uma nova pasta/processo. Em muitos casos, o protocolo representa apenas uma movimentação relacionada a uma pasta já existente, como anexação documental, decisão judicial, atualização processual ou inclusão de provas.

```plaintext
Entrada documental
    ↓
Protocolo
    ↓
Nova pasta OU atualização/andamento em pasta existente
```

```
processos/
├── CNJ 1/ # Número do processos no Judiciário
│	├── pasta1/  # Número da pasta no sistema interno da empresa
│	│   ├── protocolo 1
│	│   ├── protocolo 2
│	│   ├── protocolo 3 (Criou uma pasta)
│	│   ├── protocolo 4 (Andamento)
│	│   ├── protocolo 5
│	│   └── protocolo 6 (Andamento)
│	│
│	├── pasta2/
│	│   └── ...
│	└── ...
│
├── CNJ 2/...
│	└── ...
└── ...
```


---

# 3. Natureza das Entradas Documentais

As entradas documentais podem possuir múltiplas origens, formatos e níveis de padronização. De forma macro, as entradas normalmente podem ser classificadas em eletrônicas e não eletrônicas.

Importante destacar que informação eletrônica não significa necessariamente informação estruturada. Um documento digital pode continuar semanticamente não estruturado, como ocorre em PDFs escaneados, imagens ou e-mails livres.

| Natureza       | Características            | Exemplos                                        | Desafios                       |
| -------------- | -------------------------- | ----------------------------------------------- | ------------------------------ |
| Eletrônica     | Informação "nasce" digital | APIs, e-mails, uploads, mensageria, integrações | Variabilidade estrutural       |
| Não eletrônica | Informação "nasce" física  | AR, petições físicas, atendimento presencial    | OCR, digitalização e validação |

**OBS:** "Nasce" retrata a **Origem Operacional** de como a informação é capturada no primeiro contato com a instituição.

---

# 4. Estruturação da Informação

O grau de estruturação **representa a principal dimensão de classificação** das entradas documentais, pois indica o **quão prontos e organizados os dados estão no momento em que são recebidos**.

Essa classificação impacta diretamente:
- **Esforço operacional:** Tempo gasto na triagem e organização de arquivos.
- **Dependência humana:** Necessidade de digitalização ou extração manual de dados.
- **Custo de processamento:** Necessidade de ferramentas de OCR, NLP ou STT.
- **Risco operacional:** Falhas na leitura automática devido à baixa qualidade do documento.
- **Capacidade de automação:** Facilidade de integrar o dado ao banco de dados sem intervenção.
- **Potencial analítico:** O quanto a informação pode ser cruzada com outros dados de imediato.
- **Confiabilidade da informação:** Certeza de que o dado extraído corresponde ao dado original.
- **Tempo até disponibilidade analítica:** processar documentos físicos leva tempos e é custoso.

| Estruturação     | Características                       | Dependência Humana | Complexidade Tecnológica | Potencial Analítico | Exemplos                   |
| ---------------- | ------------------------------------- | ------------------ | ------------------------ | ------------------- | -------------------------- |
| Estruturado      | Schema previsível e padronizado       | Baixa              | Baixa                    | Alto                | APIs CNJ, XML, JSON, CSV   |
| Semi estruturado | Estrutura parcial e contextual        | Média              | Média                    | Médio/alto          | E-mails, HTML, crawlers    |
| Não estruturado  | Informação sem organização consumível | Alta               | Alta                     | Baixo/médio         | PDFs imagem, fotos, áudios |

- **Dados Estruturados:**
  Possuem **schema previsível**, baixa ambiguidade semântica e permitem o **consumo sistêmico imediato**. Por apresentarem estrutura e comportamento conhecidos, a dependência humana e o risco operacional são **baixos**, garantindo um potencial analítico **alto** e instantâneo.

- **Dados Semi-estruturados:**
  Embora possuam algum grau de organização, apresentam **variabilidade contextual média** e exigem camadas de **parsing**, interpretação ou normalização. A estrutura é parcial, o que torna a dependência humana **parcial** e o potencial analítico dependente da eficácia do tratamento dos dados.

- **Dados Não Estruturados:**
  Carecem de schema conhecido e apresentam **alta ambiguidade**, exigindo interpretação cognitiva, **OCR, NLP ou STT** para se tornarem computacionalmente consumíveis. Devido à necessidade frequente de intervenção humana e processamento complexo, possuem **elevado risco operacional** e dependência funcional.

---

# 5. Evolução da Estruturação da Informação

A estruturação da informação pode evoluir ao longo da esteira operacional.

```plaintext
Documento físico
    ↓
Digitalização
    ↓
OCR / NLP / STT
    ↓
Extração textual
    ↓
Normalização
    ↓
Estruturação analítica
```

Ou seja:

```plaintext
Não estruturado
    ↓
Semi estruturado
    ↓
Estruturado
```

| Estado | Descrição |
|---|---|
| Não estruturado | Informação bruta |
| Semi estruturado | Informação parcialmente interpretada |
| Estruturado | Informação pronta para consumo sistêmico |

---

# 6. Dimensões de Classificação

```plaintext
Canal de Entrada
├── Humano
│   ├── Atendimento Presencial
│   └── E-mail (Não padronizado)
│
└── Sistêmico
    ├── API
    ├── Convênios
    └── Crawlers
```

```plaintext
Estratégia Operacional
├── Recebimento Passivo
├── Busca Ativa
└── Integração Sistêmica
```


| **Dimensão**               | **Pergunta Respondida**                       | **Exemplos Extraídos da Matriz (Seção 7)**                                                                                                                                                                                                |
| -------------------------- | --------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Natureza**               | Qual o estado original da informação?         | **Eletrônico:** E-mail, Diário Oficial, APIs, Crawlers.<br><br>**Não eletrônico:** Notificação física, AR, documentos entregues por clientes ou advogados.                                                                                |
| **Origem e Responsável**   | De onde vem e quem opera a captura?           | **Origem:** Órgãos Legais (Tribunais, CNJ, Oficial), Clientes, Advogados, Correios.<br><br>**Responsável:** Equipe Interna (Itaú Unibanco) ou Fornecedores (JusBrasil, Tecno2, MOL).                                                      |
| **Meio e Canal**           | Por qual interface a informação entra?        | **Canais:** Polo, Agência, E-mail, Integração Sistêmica (API).<br><br>**Meio Operacional:** Captura Manual, Captura Automatizada ou Integração Direta.                                                                                    |
| **Estratégia Operacional** | Como o dado é obtido?                         | **Recebimento Passivo:** Aguarda o envio (Oficial, E-mail, Agência).<br><br>**Busca Ativa:** O sistema/equipe vai ao dado (Crawler, RPA, Monitoramento manual).<br><br>**Integração Sistêmica:** Conexão direta via API (CNJ, Convênios). |
| **Mecanismo Técnico**      | Qual tecnologia processa a entrada?           | **Manual:** Download/Importação manual.<br><br>**Híbrido/Visão:** Scanner, OCR, RPA (Raspa Rela).<br><br>**Dados:** NLP, API, JSON/CSV/XML.                                                                                               |
| **Estruturação**           | Qual a qualidade do dado (Inicial vs. Final)? | **Não estruturado:** PDF escaneado ou físico (exige conversão).<br><br>**Semi estruturado:** Dados de tribunais, Diário Oficial, Crawlers.<br><br>**Estruturado:** Arquivos prontos para consumo via API ou NLP avançado.                 |
| **Automação**              | Qual o nível de intervenção humana?           | **Semi automático:** Envolve etapas manuais de digitalização, download ou validação.<br><br>**Automático:** Fluxo fim-a-fim via API, RPA ou Crawler com protocolo direto.                                                                 |

---

# 7. Matriz Consolidada de Cenários Operacionais

A matriz a seguir representa cenários comuns de entrada documental nas esteiras jurídicas.

| Cenário                                                                                                       | Fluxo Operacional                                  | Natureza       | Origem da Informação                                | Meio Operacional     | Local de Recebimento | Estratégia Operacional | Mecanismo Técnico | Tipo do Responsável | Responsável Específico | Estruturação Inicial | Estruturação Final | Automação       |
| ------------------------------------------------------------------------------------------------------------- | -------------------------------------------------- | -------------- | --------------------------------------------------- | -------------------- | -------------------- | ---------------------- | ----------------- | ------------------- | ---------------------- | -------------------- | ------------------ | --------------- |
| Oficial de justiça entrega notificação física em polo operacional                                             | Captura Manual ► Digitalização ► OCR ► Protocolo   | Não eletrônico | Órgãos Legais (Oficial de Justiça)                  | Captura Manual       | Polo                 | Recebimento Passivo    | OCR / NLP         | Equipe Interna      | Itaú Unibanco          | Não estruturado      | Semi estruturado   | Semi automático |
| Cliente envia documentação física presencialmente                                                             | Captura Manual ► Digitalização ► OCR ► Protocolo   | Não eletrônico | Cliente                                             | Captura Manual       | Polo                 | Recebimento Passivo    | OCR / NLP         | Equipe Interna      | Itaú Unibanco          | Não estruturado      | Semi estruturado   | Semi automático |
| Documento físico entregue por advogado em agência                                                             | Captura Manual ► Digitalização ► OCR ► Protocolo   | Não eletrônico | Advogado                                            | Captura Manual       | Agência              | Recebimento Passivo    | OCR / NLP         | Equipe Interna      | Itaú Unibanco          | Não estruturado      | Semi estruturado   | Semi automático |
| AR judicial recebido pelos Correios                                                                           | Captura Manual ► Digitalização ► OCR ► Protocolo   | Não eletrônico | Correios                                            | Captura Manual       | Agência              | Recebimento Passivo    | OCR / NLP         | Equipe Interna      | Itaú Unibanco          | Não estruturado      | Semi estruturado   | Semi automático |
| E-mail corporativo recebe documento judicial não estruturado (ex: Petição Inicial em PDF escaneado)           | Captura Manual ► OCR ► Protocolo                   | Eletrônico     | Órgãos Legais (Oficial de Justiça)                  | Captura Manual       | E-mail               | Recebimento Passivo    | OCR / NLP         | Equipe Interna      | Itaú Unibanco          | Não estruturado      | Semi estruturado   | Semi automático |
| E-mail corporativo recebe arquivo semi estruturado enviado pelo advogado (ex: JSON/CSV/XML)                   | Captura Automatizada ► Protocolo                   | Eletrônico     | Advogado                                            | Captura Manual       | E-mail               | Recebimento Passivo    | NLP               | Fornecedor          | JusBrasil              | Estruturado          | Estruturado        | Semi automático |
| Fornecedor realiza a busca de citações em tribunais e envia lote de dados via e-mail especifico para ingestão | Captura Automatizada ► Protocolo                   | Eletrônico     | Órgãos Legais (Tribunais)                           | Captura Automatizada | E-mail               | Busca Ativa            | NLP               | Fornecedor          | Tecno2                 | Semi estruturado     | Semi estruturado   | Automático      |
| Equipe interna monitora manualmente tribunais                                                                 | Captura Manual ► Download ► Importação ► Protocolo | Eletrônico     | Órgãos Legais (Tribunais)                           | Captura Manual       | —                    | Busca Ativa            | Download Manual   | Equipe Interna      | Itaú Unibanco          | Semi estruturado     | Estruturado        | Semi automático |
| Equipe interna utiliza crawler / NLP / RPA para monitorar tribunais                                           | Captura Automatizada ► Protocolo                   | Eletrônico     | Órgãos Legais (Tribunais)                           | Captura Automatizada | Integração Sistêmica | Busca Ativa            | Crawler / NLP     | Equipe Interna      | Itaú Unibanco          | Semi estruturado     | Semi estruturado   | Automático      |
| Publicações em Diário Oficial monitoradas automaticamente                                                     | Captura Automatizada ► Protocolo                   | Eletrônico     | Órgãos Legais (Diário Oficial)                      | Captura Automatizada | Integração Sistêmica | Busca Ativa            | Crawler / NLP     | Fornecedor          | Tecno2                 | Semi estruturado     | Semi estruturado   | Automático      |
| Captura híbrida via RPA simulando usuário humano (Raspa Rela)                                                 | Captura Automatizada ► Protocolo                   | Eletrônico     | Órgãos Legais (Tribunais)                           | Captura Automatizada | Integração Sistêmica | Busca Ativa            | RPA               | Equipe Interna      | Itaú Unibanco          | Semi estruturado     | Semi estruturado   | Automático      |
| API do Domicílio Judicial Eletrônico do CNJ                                                                   | Captura Automatizada ► Protocolo                   | Eletrônico     | Órgãos Legais (CNJ - Domicílio Judicial Eletrônico) | Integração Sistêmica | Integração Sistêmica | Integração Sistêmica   | API               | Equipe Interna      | Itaú Unibanco          | Estruturado          | Estruturado        | Automático      |
| Convênio/API direta com tribunal                                                                              | Captura Automatizada ► Protocolo                   | Eletrônico     | Órgãos Legais (Tribunais)                           | Integração Sistêmica | Integração Sistêmica | Integração Sistêmica   | API               | Equipe Interna      | Itaú Unibanco          | Estruturado          | Estruturado        | Automático      |
| Fornecedor disponibiliza API proprietária (ex: MOL)                                                           | Captura Automatizada ► Protocolo                   | Eletrônico     | Fornecedor                                          | Integração Sistêmica | Integração Sistêmica | Integração Sistêmica   | API               | Fornecedor          | JusBrasil              | Estruturado          | Estruturado        | Automático      |


---

# 8. Arquétipos Operacionais

| Arquétipo     | Características                          | Exemplos                           | Interação Humana |
| ------------- | ---------------------------------------- | ---------------------------------- | ---------------- |
| Direto        | Fluxos machine-to-machine                | APIs                               | Baixa            |
| Captura Ativa | Parsing, monitoramento e automação       | Raspa telas;  e-mails              | Média            |
| Conversão     | Necessidade de Digitalização/OCR/STT/NLP | Scanner, documentos físicos, áudio | Alta             |

---

# 9. Confiabilidade

O grau de estruturação e a origem da informação permitem estabelecer níveis de confiança operacional e analítica.

| Exemplos                                      | Risco | Confiabilidade | Tratamento Recomendado |
| --------------------------------------------- | ----- | -------------- | ---------------------- |
| APIs, integrações estruturadas entre sistemas | Baixo | Alta           | Ingestão direta        |
| Raspa telas, CSV, e-mails                     | Médio | Média          | Validação por schema   |
| OCR, STT, uploads manuais                     | Alto  | Baixa          | Revisão humana e QA    |

---

# 10. Aplicações Analíticas

Abaixo seguem alguns insight que a modelagem permite análisar

| Aplicação                             | Objetivo                          | Possíveis Insights                                               | Possíveis Ações                  |
| ------------------------------------- | --------------------------------- | ---------------------------------------------------------------- | -------------------------------- |
| Distribuição por local de recebimento | Entender concentração operacional | Grande volume físico em polos/agências aumenta risco operacional | Reforçar controles e SLAs locais |
| SLA por canal                         | Medir tempo até protocolo         | Entradas físicas possuem maior latência                          | Automatizar digitalização        |
| Dependência humana                    | Medir fragilidade operacional     | Fluxos manuais concentram maior retrabalho                       | Expandir automações              |
| Taxa de OCR                           | Medir dependência documental      | Alto OCR indica baixa maturidade digital                         | Incentivar ingestão estruturada  |
| Backlog por estruturação              | Medir gargalos                    | Não estruturados acumulam filas                                  | Priorizar OCR/NLP                |
| Qualidade por fornecedor              | Medir confiabilidade externa      | Fornecedor gera muitos erros                                     | Revisar contrato/processo        |
| Retrabalho por origem                 | Medir inconsistências             | Tribunal X exige muito retrabalho                                | Criar tratamento especializado   |


Podemos fazer uma Analise de concentração de risco operacional olhando a distribuição / concentração de volumes por canal:

| Canal          | Volume | Risco Operacional | Dependência Humana | Confiabilidade |
| -------------- | ------ | ----------------- | ------------------ | -------------- |
| API            | 70%    | Baixo             | Baixa              | Alta           |
| E-mail         | 20%    | Médio             | Média              | Média          |
| Polo / Agência | 10%    | Alto              | Alta               | Baixa          |

