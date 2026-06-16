# n8n Workflows

Repositório com fluxos de automação criados no [n8n](https://n8n.io/), cobrindo integrações com IA, CRM, banco de dados e envio de e-mails.

---

## Índice

- [1. Teste Hubspot JM](#1-teste-hubspot-jm)
- [2. PPR-Fuzzy Clustering](#2-ppr-fuzzy-clustering)
- [3. Consulta Banco de Dados MySQL](#3-consulta-banco-de-dados-mysql)
- [4. Email Novidades PPR](#4-email-novidades-ppr)

---

## 1. Teste Hubspot JM

**Arquivo:** `hubspot.json`

Fluxo composto por dois sub-fluxos independentes para busca e gestão de tickets no HubSpot CRM.

### Sub-fluxo A — Linguagem Natural → Tickets

Permite consultar tickets do HubSpot a partir de uma mensagem em linguagem natural enviada via chat. A IA extrai as entidades relevantes (responsável, período), normaliza os nomes, busca os IDs dos responsáveis e retorna os tickets em um arquivo JSON enviado por e-mail.

```
Chat → Extração de entidades (IA) → Normaliza nomes (IA) → Busca IDs na DataTable
     → Busca tickets no HubSpot (paginado) → Converte para JSON → Envia por Outlook
```

**Exemplos de uso:**
- `"Quero os tickets do João da última semana"`
- `"Chamados da Maria e do Pedro entre 01/05 e 31/05"`
- `"Tickets dos últimos 7 dias"` — a IA calcula as datas automaticamente

---

### Sub-fluxo B — Exportação e Carga de Tickets na DataTable

Busca todos os tickets do HubSpot desde outubro de 2024, enriquece com o nome do responsável, gera um arquivo XLSX e persiste os dados em uma DataTable do n8n via upsert. Pode ser acionado manualmente ou por mensagem no WhatsApp.

```
Manual / WhatsApp → Define datas → Busca tickets HubSpot (paginado)
→ Merge com DataTable de responsáveis → Sumariza por responsável
→ Converte para XLSX + Upsert na DataTable
```

**Exemplos de uso:**
- Execução manual para gerar relatório mensal de tickets
- Enviar mensagem via WhatsApp para disparar a exportação automaticamente

---

### Tecnologias

| Categoria | Tecnologia |
|-----------|-----------|
| Plataforma | n8n |
| IA / LLM | OpenAI GPT-4.1-mini |
| CRM | HubSpot CRM |
| E-mail | Microsoft Outlook |
| Mensageria | WhatsApp Business |
| Armazenamento | n8n DataTable |

### APIs e Serviços

| Serviço | Uso | Autenticação |
|---------|-----|-------------|
| **HubSpot CRM API v3** — `POST /crm/v3/objects/tickets/search` | Busca tickets com filtros de data e responsável; suporta paginação automática | OAuth2 |
| **OpenAI API** — `gpt-4.1-mini` | Extração de entidades (responsável, datas) e normalização de nomes com acentuação | API Key |
| **Microsoft Outlook API** | Envio de e-mails com anexo JSON | OAuth2 |
| **WhatsApp Business API** | Trigger para disparar o fluxo de exportação | OAuth2 |
| **n8n DataTable** | Leitura de IDs de responsáveis e upsert de tickets processados | Interno |

---

## 2. PPR-Fuzzy Clustering

**Arquivo:** `ppr_tool_calling.json`

Sub-workflow que executa a ferramenta de **Fuzzy Clustering** na Plataforma de Prototipagem Rápida (PPR) da Gradus Analytics. É chamado por outros workflows e não tem gatilho manual.

Recebe um arquivo (ex.: planilha), faz upload para o S3, aciona o processamento na API interna da PPR e aguarda o resultado com polling, aplicando timeout de 20 minutos.

```
Workflow pai → Recebe (threshold, file, column_name)
→ Gera UUID (exec_id) → Upload do arquivo para S3
→ Registra início da execução → Chama API Fuzzy Clustering
→ [Loop] Aguarda 10s → Verifica status da execução
       ├─ Processando → volta ao loop
       ├─ Sucesso → baixa e retorna o arquivo resultado
       ├─ Erro → para com mensagem de erro
       └─ Timeout (>20 min) → para com mensagem de timeout
```

**Parâmetros de entrada:**

| Parâmetro | Tipo | Descrição |
|-----------|------|-----------|
| `threshold` | number | Limiar de similaridade para o agrupamento fuzzy |
| `file` | binary | Arquivo de dados a ser processado |
| `column_name` | string | Nome da coluna a ser utilizada no clustering |

**Exemplos de uso:**
- Chamado por um workflow de formulário onde o usuário faz upload de uma planilha com nomes de clientes e define o threshold de similaridade (ex.: `0.85`)
- Integrado em pipelines de deduplicação de cadastros

### Tecnologias

| Categoria | Tecnologia |
|-----------|-----------|
| Plataforma | n8n |
| Armazenamento de arquivos | AWS S3 |
| API de processamento | PPR / Gradus Analytics (interna) |

### APIs e Serviços

| Serviço | Uso | Autenticação |
|---------|-----|-------------|
| **AWS S3** — bucket `bucket-ppr` | Upload do arquivo de entrada no caminho `tools/fuzzy_clustering/{exec_id}/inputs/` | Credenciais AWS |
| **PPR API** — `POST /ferramentas/api/exec/` | Inicia a execução da ferramenta fuzzy_clustering com os parâmetros e o caminho do arquivo | Token estático |
| **PPR API** — `GET /ferramentas/api/exec/{execution_id}` | Polling do status da execução e obtenção da URL do arquivo de saída | Token estático |

---

## 3. Consulta Banco de Dados MySQL

**Arquivo:** `mysql.json`

Fluxo didático com dois sub-fluxos para criar e consultar um banco de dados MySQL por meio de linguagem natural.

### Sub-fluxo A — Consulta via Linguagem Natural (NLP)

Um agente de IA converte perguntas em linguagem natural para queries SQL e as executa diretamente no banco de dados, retornando os resultados no chat.

```
Chat → AI Agent (gpt-4.1-mini + memória de contexto)
→ Gera SQL → Executa no MySQL → Responde no chat
```

O agente tem pleno conhecimento do schema da tabela `dados_jm.fornecedores` e da data/hora atual, permitindo consultas relativas como "contratos iniciados neste ano".

**Exemplos de perguntas:**
- `"Quais fornecedores são de São Paulo?"`
- `"Liste os fornecedores que iniciaram contrato em 2022"`
- `"Quantos fornecedores temos cadastrados?"`
- `"Qual o fornecedor mais antigo?"`

---

### Sub-fluxo B — Setup do Banco de Dados

Cria o banco de dados, a tabela de fornecedores e popula os dados a partir de um arquivo XLSX enviado via formulário.

```
Trigger manual → Define nome do banco/tabela → Cria banco → Cria tabela
Formulário (XLSX) → Extrai dados → Insere no MySQL → Consulta de validação
```

**Exemplos de uso:**
- Executar o trigger manual uma única vez para provisionar o ambiente
- Acessar o formulário, fazer upload do arquivo `fornecedores.xlsx` e aguardar a carga

### Tecnologias

| Categoria | Tecnologia |
|-----------|-----------|
| Plataforma | n8n |
| IA / LLM | OpenAI GPT-4.1-mini |
| Banco de Dados | MySQL |
| Entrada de dados | n8n Form (upload de XLSX) |

### APIs e Serviços

| Serviço | Uso | Autenticação |
|---------|-----|-------------|
| **OpenAI API** — `gpt-4.1-mini` | AI Agent que traduz linguagem natural para SQL com memória de janela (10 mensagens) | API Key |
| **MySQL** — `dados_jm.fornecedores` | `CREATE DATABASE`, `CREATE TABLE`, `INSERT`, `SELECT` executados via queries parametrizadas | Credenciais DB |

### Schema da tabela gerenciada

```sql
CREATE TABLE dados_jm.fornecedores (
    id_fornecedor       INT PRIMARY KEY,
    nome_fornecedor     VARCHAR(255),
    codigo_fornecedor   VARCHAR(50),
    cidade_fornecedor   VARCHAR(100),
    data_inicio_contrato DATE
);
```

---

## 4. Email Novidades PPR

**Arquivo:** `newsletter.json`

Fluxo de envio de newsletter personalizada com as novidades da **Plataforma de Prototipagem Rápida (PPR)**. Recebe as novidades via webhook, busca a lista de destinatários no Excel (SharePoint) e envia e-mails HTML individualizados pelo Outlook.

Suporta dois modos de envio:
- **`test`** — envia apenas para a equipe de Analytics (lista reduzida)
- **`prod`** — envia para toda a empresa (lista completa de funcionários)

```
Webhook POST (novidades)
→ Split por novidade → Verifica modo (teste / prod)
     ├─ teste → Busca lista Analytics (Excel/SharePoint)
     │          → Gera HTML personalizado → Envia via Outlook
     └─ prod  → Busca lista Funcionários (Excel/SharePoint)
                → Gera HTML personalizado → Envia via Outlook
```

### Payload esperado no Webhook

```json
{
  "tipo_envio": "test",
  "rows": [
    {
      "tipo": "Novidade",
      "nome_ferramenta": "Nome da Ferramenta",
      "link_ppr": "https://link-da-ferramenta",
      "sub_titulo": "Subtítulo destacado da novidade",
      "texto": "Descrição completa da novidade.<br>Pode conter múltiplos parágrafos."
    }
  ]
}
```

**Exemplos de uso:**
- Ao lançar uma nova ferramenta na PPR, disparar o webhook com `tipo_envio: "test"` para validar o e-mail com a equipe interna
- Após validação, disparar novamente com `tipo_envio: "prod"` para comunicar toda a empresa

O e-mail gerado é personalizado com o primeiro nome do destinatário e renderizado com HTML responsivo com suporte a múltiplas novidades no mesmo disparo.

### Tecnologias

| Categoria | Tecnologia |
|-----------|-----------|
| Plataforma | n8n |
| Planilha / Listas | Microsoft Excel (OneDrive / SharePoint) |
| E-mail | Microsoft Outlook |
| Geração de HTML | JavaScript (Code Node) |

### APIs e Serviços

| Serviço | Uso | Autenticação |
|---------|-----|-------------|
| **Microsoft Excel API** | Leitura da tabela `analytics` (lista de teste) e tabela `funcionarios` (lista completa) de um arquivo no SharePoint | OAuth2 |
| **Microsoft Outlook API** | Envio de e-mails HTML individualizados para cada destinatário | OAuth2 |
| **Webhook n8n** | Gatilho HTTP POST para receber o payload com novidades e modo de envio | URL pública |

---

## Requisitos Gerais

- Instância n8n (self-hosted ou cloud)
- Credenciais configuradas para cada integração utilizada:
  - OpenAI API Key
  - HubSpot OAuth2
  - Microsoft Outlook OAuth2
  - Microsoft Excel OAuth2
  - WhatsApp Business API
  - AWS (Access Key + Secret)
  - MySQL (host, usuário, senha)
