# 🧠 CHESS Pipeline — Text-to-SQL com Gemini 2.5 Flash-Lite

Projeto desenvolvido na atividade da Rocket GenAI. Implementa o pipeline **CHESS** (Contextual Hierarchical Expert SQL System) para responder perguntas em linguagem natural sobre um banco de dados SQLite de e-commerce, gerando SQL automaticamente com agentes baseados em LLM.

---

## 📐 Arquitetura do Pipeline

```
Pergunta (linguagem natural)
        │
        ▼
┌─────────────────────┐
│  Information        │  Busca semântica (VectorStore + sentence-transformers)
│  Retriever (IR)     │  → Recupera valores relevantes do banco
└─────────┬───────────┘
          │
          ▼
┌─────────────────────┐
│  Schema Selector +  │  1 chamada LLM (Gemini 2.5 Flash-Lite)
│  Candidate          │  → Seleciona schema e gera SQL em uma única etapa
│  Generator (SS+CG)  │
└─────────┬───────────┘
          │
          ▼
┌─────────────────────┐
│  Unit Tester (UT)   │  Acionado apenas se o SQL falhou na execução
│                     │  → Valida e corrige via LLM (chamada condicional)
└─────────┬───────────┘
          │
          ▼
     Resultado (SQL + DataFrame)
```

---

## ⚙️ Pré-requisitos

### 1. Ambiente

O notebook foi projetado para rodar no **Google Colab**. Não é necessário instalar Python nem gerenciar ambientes — o próprio Colab cuida disso.

### 2. Chave de API do Google AI Studio (Gemini)

O projeto usa o modelo `gemini-2.5-flash-lite` via API. Você precisa de uma chave de API do Google AI Studio:

1. Acesse [https://aistudio.google.com/app/apikey](https://aistudio.google.com/app/apikey)
2. Crie ou copie sua chave de API
3. No Google Colab, vá em **🔑 Secrets** (ícone de chave no painel esquerdo)
4. Adicione um novo secret com:
   - **Nome:** `GEMINI_API_KEY`
   - **Valor:** sua chave de API

> ⚠️ **Importante:** Sem essa chave configurada nos Secrets do Colab, o notebook falhará na célula de configuração do ambiente.

## 🗄️ Banco de Dados

Antes de executar o notebook, é necessário fazer o **upload manual** do arquivo `banco.db` para o ambiente do Colab:

1. No painel esquerdo do Colab, clique no ícone de **📁 Arquivos**
2. Clique em **Fazer upload para o armazenamento de sessão**
3. Selecione o arquivo `banco.db`
4. Aguarde o upload concluir — o arquivo deve estar disponível em `/contents/banco.db`

> ⚠️ **Atenção:** O armazenamento de sessão do Colab é temporário. Se a sessão for reiniciada, o arquivo precisará ser upado novamente.

O banco contém dados de um e-commerce simulado com as seguintes tabelas:

- `fat_itens_pedidos` — tabela fato com itens de pedidos (vendas)
- `dim_produtos` — dimensão de produtos (nome, categoria)
- `dim_consumidores` — dimensão de consumidores (estado)
- `dim_vendedores` — dimensão de vendedores
- (e demais tabelas de pedidos/avaliações)

---

## 🚀 Como Rodar


### Passo a Passo

1. **Abra o notebook no Google Colab**
   - Faça upload do arquivo `atividade_rocket_GenAI.ipynb` no Colab, ou abra diretamente pelo Google Drive

2. **Configure o Secret da API** (ver seção acima)

3. **Execute as células em ordem** — use `Runtime > Run all` ou execute célula por célula:

| Célula | O que faz |
|--------|-----------|
| **1. Instalação** | Instala as dependências: `pydantic-ai`, `google-genai`, `sentence-transformers`, `numpy` |
| **2. Banco de dados** | Conecta ao `banco.db` — o arquivo deve ser upado antes (ver seção abaixo) |
| **3. Modelos de dados** | Define os tipos Pydantic compartilhados entre os agentes |
| **4. Ferramentas SQLite** | Funções utilitárias para schema e execução de queries |
| **5. Vector Store** | Constrói o índice semântico com os valores do banco |
| **6. Modelo Gemini** | Configura o cliente do modelo `gemini-2.5-flash-lite` |
| **GuardRails** | Define validação de SQL (apenas SELECT permitido) |
| **7. Agente IR** | Define o Information Retriever (busca vetorial) |
| **8. Agentes SS+CG** | Define o agente unificado de geração de SQL |
| **9. Unit Tester** | Define o agente de validação condicional |
| **10. Pipeline** | Monta o pipeline CHESS completo |
| **11. Exemplos** | Executa 10 perguntas de exemplo e exibe os resultados |

---

## 📦 Dependências

Instaladas automaticamente pela célula 1:

| Pacote | Uso |
|--------|-----|
| `pydantic-ai` | Framework de agentes com saídas estruturadas |
| `google-genai` | Cliente da API Gemini |
| `sentence-transformers` | Embeddings para busca semântica (`all-MiniLM-L6-v2`) |
| `numpy` | Operações vetoriais no VectorStore |
| `pandas` | Exibição dos resultados como DataFrame |
| `sqlite3` | Banco de dados embutido (já incluso no Python) |

---


## 💬 Exemplos de Perguntas Suportadas

```python
await chess_pipeline("Top 10 produtos mais vendidos")
await chess_pipeline("Qual a receita total por categoria de produto?")
await chess_pipeline("Quantidade de pedidos por status")
await chess_pipeline("Percentual de pedidos entregues no prazo por estado dos consumidores")
await chess_pipeline("Top 10 vendedores com maior média de avaliação")
await chess_pipeline("Estados com maior taxa de atraso de pedidos")
await chess_pipeline("Categorias de produto com maior taxa de avaliação negativa")
```

---

## 🔒 Segurança

O pipeline possui um módulo de **GuardRails** que rejeita automaticamente qualquer SQL que não seja `SELECT`, bloqueando comandos como `INSERT`, `UPDATE`, `DELETE`, `DROP`, etc.

---

## 📝 Observações

- O modelo trata **"Pedidos"** e **"Vendas"** como sinônimos no contexto do prompt
- O agente SS+CG foi otimizado para fazer **apenas 1 chamada LLM por pergunta** no caminho feliz
- O Unit Tester só é acionado (e faz uma chamada LLM) se o SQL gerado falhar na execução
- O VectorStore é construído uma única vez por sessão e reutilizado em todas as perguntas