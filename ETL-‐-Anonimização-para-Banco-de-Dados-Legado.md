Este projeto implementa um pipeline de ETL (Extração, Transformação e Carga), projetado para modernizar, anonimizar dados pessoais em um banco de dados legado. O objetivo principal é remover e mascarar Informações de Identificação Pessoal (PII) para adequação a leis de privacidade de dados (LGPD), permitindo que os dados sejam utilizados em ambientes de desenvolvimento, teste ou análise sem expor informações de usuários reais.

## Estratégia de Anonimização

A principal deste ETL é aplicar a técnica de anonimização mais adequada para cada tipo de dado, visando eficiência e conformidade.

### 1\. Exclusão de Colunas de Identificação Direta

Colunas que contêm exclusivamente um único tipo de PII, como `cpf`, `email`, `phone` e `full_name`, são **excluídas** da tabela.

**Motivo da Abordagem:**

A simples anonimização destes campos (por exemplo, substituir um CPF por `"[DADO PESSOAL ANONIMIZADO]"`) tornaria a coluna inteira inútil para qualquer análise futura, pois todos os valores seriam idênticos e sem valor informativo.

Portanto, a **exclusão definitiva** é a abordagem mais limpa e eficiente. Esta ação é considerada uma mudança de esquema (Schema Change) e é devidamente registrada no log de auditoria.

Essa lógica é configurada no arquivo `settings.py`, na lista `columns_to_delete` de cada tabela.

### 2\. Anonimização em Campos de Texto Livre

Muitas vezes, dados pessoais não estão em colunas estruturadas, mas sim "escondidos" dentro de campos de texto livre, como `description` de um ticket ou `message` de uma interação. Para esses casos, o ETL realiza uma varredura para encontrar e mascarar PII, utilizando duas técnicas combinadas:

#### A. Expressões Regulares (Regex)

  - **O quê:** Utiliza padrões de texto para encontrar dados estruturados como CPFs, e-mails e números de telefone.
  - **Por quê:** É um método extremamente rápido e preciso para dados que seguem um formato previsível.
  - **Onde:** Implementado em `anonymizer.py`, nos padrões `_CPF_REGEX`, `_EMAIL_REGEX`, etc.

#### B. Reconhecimento de Entidade Nomeada (NER)

  - **O quê:** Utiliza um modelo de Processamento de Linguagem Natural (NLP) da biblioteca SpaCy (`pt_core_news_lg`) para identificar nomes de pessoas (`PER`) no texto.
  - **Por quê:** Regex não consegue identificar nomes próprios de forma confiável. Um modelo de NLP entende o contexto da frase, permitindo uma detecção muito mais acurada.
  - **Onde:** Implementado no método `anonymize_with_ner` em `anonymizer.py`.

Essa abordagem dupla garante uma cobertura de duas vias, tratando tanto dados estruturados quanto não estruturados dentro dos mesmos campos de texto. A configuração das colunas a serem processadas é feita nas listas `ner_columns` e `regex_columns` no arquivo `settings.py`.

-----

## Arquitetura do Projeto

O projeto é modularizado para facilitar a manutenção e o entendimento.

  - `src/config`: Módulo de configuração.

      - `settings.py`: **Arquivo principal de configuração.** Define as conexões com os bancos de dados, tabelas e colunas a serem processadas, e o tamanho dos lotes (batch size).
      - `setup_log.py`: Configura o logger da aplicação (saída para console e arquivo).
      - `setup_mongo.py`: Garante que a coleção de auditoria no MongoDB e seus índices (incluindo o TTL de 5 anos) existam antes da execução do pipeline.

  - `src/etl`: Contém a lógica principal do ETL.

      - `pipeline.py`: Orquestra todo o processo. Controla o fluxo de exclusão de colunas, extração, transformação e carga dos dados.
      - `anonymizer.py`: Classe especializada que contém a lógica de anonimização usando Regex e o modelo de NLP (SpaCy).
      - `connectors.py`: Gerencia as conexões com PostgreSQL e MongoDB usando gerenciadores de contexto (`with`), garantindo que as conexões sejam sempre fechadas corretamente.
      - `logger.py`: Classe `AuditLogger` responsável por criar os documentos de log no MongoDB.

  - `src/main.py`: Ponto de entrada (entrypoint) da aplicação. Inicia a configuração e dispara a execução do pipeline.

-----

## Fluxo de Execução do Pipeline

O processo é executado sequencialmente pela classe `AnonymizationPipeline`:

1.  **Inicialização:** O script `main.py` é executado. Ele primeiro chama `setup_audit_logs` para preparar a infraestrutura no MongoDB.
2.  **Loop de Tabelas:** O pipeline itera sobre cada dicionário de configuração de tabela definido em `settings.TABLES_TO_ANONYMIZE`.
3.  **Fase 1: Exclusão de Colunas (Schema Change)**
      - O método `_handle_column_deletion` verifica se há colunas na lista `columns_to_delete`.
      - Se houver, executa um comando `ALTER TABLE ... DROP COLUMN IF EXISTS ...` no PostgreSQL.
      - Um log de auditoria do tipo `SCHEMA_CHANGE_COLUMNS_DELETED` é gravado no MongoDB.
4.  **Fase 2: Extração e Transformação (E-T)**
      - O método `_extract_and_transform` seleciona os registros da tabela em lotes (`batches`) para não sobrecarregar a memória.
      - Para cada registro, ele aplica os métodos de anonimização (`anonymize_with_ner` e `anonymize_with_regex`) nas colunas especificadas em `ner_columns` e `regex_columns`.
      - Se alguma informação for mascarada em um registro, ele é adicionado a uma lista de "registros para atualizar".
5.  **Fase 3: Carga (Load)**
      - O método `_load_updates` itera sobre a lista de registros que precisam de atualização.
      - Para cada registro, ele executa um comando `UPDATE` no PostgreSQL para salvar o texto anonimizado.
      - **Para cada `UPDATE`**, um log de auditoria individual do tipo `LEGACY_RECORD_ANONIMIZED` é gravado no MongoDB, registrando qual registro específico foi alterado.
6.  **Finalização e Sumário:**
      - Ao final do processo (ou em caso de falha), o método `_log_final_summary` é chamado.
      - Ele grava um log de sumário no MongoDB com o status final (`SUCCESS` ou `FAILURE`), tempo de execução, total de registros escaneados e total de registros efetivamente anonimizados.

-----

## Como Executar

1.  **Configurar Variáveis de Ambiente:**
    Crie um arquivo `.env` na raiz do projeto (`web-server-2025-2/`) com base nas variáveis usadas em `settings.py`:

2.  **Executar o Pipeline:**
    Certifique-se de ter o Docker e Docker Compose instalado e execute:

    ```bash
    docker compose up -d --build
    ```