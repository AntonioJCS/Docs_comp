## 🎯 O Problema: A Ineficiência da SoR

O modelo de **CDC append-only** no S3 gera um cenário de "caos físico": alta fragmentação, milhares de arquivos pequenos (*small files*) e dados dispersos. O resultado é uma latência elevada no Athena, onde o custo de **localizar** o dado supera o custo de **processá-lo**.

## 🛠️ A Solução: Arquitetura SoT com Apache Iceberg

A introdução da SoT separa a ingestão (SoR) do consumo analítico (SoT), utilizando o Iceberg para transformar arquivos brutos em tabelas transacionais e organizadas.

### 🧱 Alavancas de Performance e Organização

| Componente | Problema Resolvido | Ação na SoT |
| --- | --- | --- |
| **Particionamento** | *Full scans* e leitura irrelevante. | **Lógico/Diário:** Reduz o volume de bytes escaneados via *hidden partitioning*. |
| **Bucketing** | Dispersão de chaves de alta cardinalidade. | **Por Caso:** Agrupa registros correlacionados em *buckets* fixos, acelerando *joins* e filtros. |
| **Z-Ordering** | Baixa seletividade dentro do arquivo. | **Ordenação Física:** Aproxima dados relacionados, maximizando o *data skipping* interno. |
| **Compactação** | *Overhead* de leitura de *small files*. | **rewrite_data_files:** Consolida pequenos arquivos em blocos de ~128MB+. |
| **Metadados** | Planejamento de query lento. | **rewrite_manifests:** Reorganiza manifestos para acelerar o início da consulta. |
| **Retenção** | Crescimento indevido do storage. | **expire_snapshots:** Remove versões antigas e arquivos órfãos. |

---

## 🔁 Estratégia Operacional e Fluxo de Dados

A SoT opera sob uma lógica incremental, garantindo que o dado analítico esteja sempre otimizado sem interromper o fluxo de entrada.

1. **Processamento:** Micro-batches leem a SoR usando a coluna `lastmodifieddate` como *watermark*.
2. **Atualização:** A fatia do dia corrente na SoT é reescrita e compactada continuamente.
3. **Estabilização:** Ao final do dia, a partição é consolidada e deixa de ser reprocessada.

---

## 🧾 Arquitetura Final de Consumo

Para atender diferentes necessidades, a SoT é dividida em duas visões:

* **SoT 1 (Eventos):** Histórico completo, particionado por dia e organizado por *bucketing*. Ideal para auditoria e tendências temporais.
* **SoT 2 (Estado Atual):** Contém apenas o último registro de cada caso. Otimizada para *lookups* rápidos e consultas operacionais de estado.

> **Distinção Crítica:** Enquanto o **tempo** (dia) se consolida e torna-se estático, o **caso** (entidade) é dinâmico e evolui continuamente. Por isso, a tabela de eventos foca no tempo e a de estado foca na chave.

A transição para a SoT elimina o uso indevido da camada raw para análise, reduzindo drasticamente o tempo de resposta através da reorganização física e materialização inteligente dos dados.