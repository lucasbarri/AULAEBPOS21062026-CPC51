# 📘 RAG Consultivo — CPC 51 (Apresentação e Divulgação nas Demonstrações Contábeis)

> Projeto acadêmico que demonstra, passo a passo, a construção de um sistema RAG
> (Retrieval-Augmented Generation) técnico sobre um Pronunciamento Técnico do CPC,
> usando Google Gemini, Supabase/pgvector e Streamlit.

---

## 📌 Sobre o Projeto

Este projeto demonstra que um RAG técnico de qualidade não começa no modelo de
linguagem — começa na qualidade da base: extração, decomposição, validação e
estruturação do documento normativo.

O sistema permite consultar o **CPC 51** em linguagem natural e receber respostas
fundamentadas **exclusivamente nos itens oficiais do pronunciamento**, com citação
explícita de documento, seção e item.

---

## 🏗️ Arquitetura — 3 Artefatos

```
┌────────────────────┐    ┌──────────────────────┐    ┌───────────────────────┐
│    ARTEFATO 01      │    │     ARTEFATO 02       │    │      ARTEFATO 03       │
│  Parser (Colab)     │───▶│  Supabase + pgvector   │───▶│   App Streamlit RAG    │
│                      │    │       (Colab)          │    │                        │
│  Texto/Markdown      │    │  SQL → tabelas         │    │  Pergunta do usuário   │
│  manual do CPC 51    │    │  Embeddings Gemini     │    │  → IA interpretadora   │
│  → itens estruturados│    │  Carga no banco        │    │  → busca vetorial      │
│  → .jsonl            │    │  Testes de integridade │    │  → IA especialista     │
│                      │    │                        │    │  → resposta fundamentada│
└────────────────────┘    └──────────────────────┘    └───────────────────────┘
```

Cada artefato é independente e pode ser executado isoladamente, mas a saída de um
alimenta o próximo:

1. **Artefato 01** (Colab) → gera `cpc51_itens_parser_v1.jsonl`
2. **Artefato 02** (Colab) → lê o `.jsonl`, cria o banco no Supabase e grava os
   itens vetorizados
3. **Artefato 03** (Streamlit) → consulta o banco já carregado

---

## 🧱 Tech Stack

| Camada | Tecnologia |
|---|---|
| Parser do texto manual | Python (`re`, `pandas`) — Google Colab |
| Banco de Dados Vetorial | Supabase (PostgreSQL + extensão `pgvector`) |
| Embeddings | `gemini-embedding-2` — 3072 dimensões |
| Geração de Texto | `gemini-2.5-flash` |
| Interface | Streamlit |
| Hospedagem | Streamlit Community Cloud |

---

## 📁 Estrutura dos Arquivos

```
📦 rag-cpc51/
├── Colab_01_CPC51_Parser_Markdown_Manual_FINAL.ipynb   # Artefato 01
├── Colab_02_CPC51_Supabase_pgvector_Carga_FINAL.ipynb  # Artefato 02
│
└── repo/                            # Conteúdo para subir ao GitHub (Artefato 03)
    ├── app.py
    ├── requirements.txt
    ├── README.md                    # este arquivo
    ├── .gitignore
    └── .streamlit/
        └── secrets.toml.example
```

> Os dois notebooks (Artefatos 01 e 02) são executados no Google Colab e **não
> precisam** estar no repositório do Streamlit. Apenas o conteúdo da pasta `repo/`
> vai para o GitHub.

---

## 🚀 Como Usar — Passo a Passo Completo

### Pré-requisitos

- [ ] Conta Google com acesso ao [Google Colab](https://colab.research.google.com)
- [ ] Conta no [Supabase](https://supabase.com) (gratuita)
- [ ] Chave de API do Gemini — [aistudio.google.com/app/apikey](https://aistudio.google.com/app/apikey)
- [ ] Conta no GitHub (para o deploy do app)
- [ ] Arquivo de texto/Markdown com a extração manual do CPC 51 (ou outro CPC, no
  mesmo padrão estrutural)

---

### Artefato 01 — Parser do texto manual

Abra `Colab_01_CPC51_Parser_Markdown_Manual_FINAL.ipynb` no Google Colab e execute
as células em ordem. Você vai:

1. Enviar o arquivo `.txt`/`.md` com a extração manual do CPC 51
2. O parser identifica automaticamente:
   - itens do corpo principal (`1.`, `12A.`, `132.`)
   - itens de apêndice (`B1.`, `C8.`)
   - termos definidos do Apêndice A (`TERMO: Nome do termo`)
3. Um diagnóstico automático verifica itens ausentes, duplicados e tamanhos
   anômalos
4. Um teste mínimo de integridade confirma que os itens 1, 132, B1 e C1 existem
5. Ao final, baixe o arquivo `cpc51_parser_v1_resultados.zip` — você vai precisar
   do `cpc51_itens_parser_v1.jsonl` no Artefato 02

**Critérios de aprovação desta etapa** (revise antes de avançar):
- o item 1 e o item 132 vieram inteiros;
- os itens B e C foram separados corretamente;
- os termos do Apêndice A viraram registros próprios;
- o diagnóstico não mostra itens principais ausentes entre 1 e 132.

---

### Artefato 02 — Banco de dados, embeddings e carga

Abra `Colab_02_CPC51_Supabase_pgvector_Carga_FINAL.ipynb` no Google Colab.

#### 🛑 Se você ainda não tem conta no Supabase ou chave do Gemini

O próprio notebook tem duas **paradas didáticas** logo no início que guiam:
- a criação da conta e do projeto no Supabase, e a coleta da `URL` e da
  `service_role key`;
- a obtenção da chave de API do Gemini no Google AI Studio.

Se você já tem ambos, pode pular direto para a criação do banco.

#### Criando a estrutura do banco

1. O notebook exibe um bloco SQL completo e comentado em português
2. Copie o bloco e execute no **SQL Editor** do Supabase
   (`Supabase → SQL Editor → New Query → Run`)
3. O script cria, de forma idempotente (`if not exists` / `if exists`):
   - extensões `vector` e `pgcrypto`
   - tabela `cpc_documentos` (controle dos pronunciamentos carregados)
   - tabela `cpc_itens` (itens + embeddings, com índice HNSW via `halfvec`)
   - função `match_cpc_items` (busca por similaridade de cosseno)
   - tabela `rag_auditoria` (trilha de pergunta → itens → prompt → resposta)
   - triggers de atualização automática de timestamp

#### Carregando os dados

4. Confirme no notebook que executou o SQL (`SQL_EXECUTADO = True`)
5. Informe suas credenciais quando solicitado (campos ocultos via `getpass`) —
   o notebook valida o formato antes de tentar conectar
6. O notebook testa, nesta ordem, com mensagens explicativas em caso de falha:
   - conexão com a tabela `cpc_documentos`
   - o modelo de embedding (deve retornar exatamente 3072 dimensões)
7. Envie o `.jsonl` (ou o `.zip`) gerado no Artefato 01
8. O notebook valida a estrutura do `.jsonl` antes de gastar qualquer chamada de
   API (colunas obrigatórias, campos vazios, duplicados)
9. Os embeddings são gerados em lotes e gravados via `upsert` — pode executar
   novamente sem duplicar dados
10. Ao final, uma busca semântica de teste e um registro de auditoria confirmam
    que tudo está funcionando

**Checklist de homologação** (no próprio notebook, seção final): 10 itens que
confirmam que o banco está pronto para o app Streamlit.

---

### Artefato 03 — App Streamlit

#### Rodando localmente

```bash
cd repo
pip install -r requirements.txt
streamlit run app.py
```

Sem nenhuma configuração adicional, o app abre com a barra lateral pedindo as
3 credenciais (`SUPABASE_URL`, `SUPABASE_KEY`, `GOOGLE_API_KEY`). Preencha e use
o botão **"🔌 Testar conexão"** para confirmar que tudo está certo antes de
perguntar qualquer coisa.

#### Configuração opcional via secrets.toml (recomendado para uso recorrente)

1. Copie `.streamlit/secrets.toml.example` para `.streamlit/secrets.toml`
2. Preencha com suas chaves reais
3. O app vai pré-carregar os campos da barra lateral automaticamente

> O arquivo `secrets.toml` está no `.gitignore` — nunca será enviado ao GitHub.

#### Deploy no Streamlit Community Cloud

1. Suba a pasta `repo/` (conteúdo, não a pasta em si) para um repositório GitHub
2. Acesse [share.streamlit.io](https://share.streamlit.io) e clique em **"New app"**
3. Conecte ao repositório
4. Em **"Advanced settings" → "Secrets"**, cole o conteúdo de
   `secrets.toml.example` já preenchido com suas chaves reais
5. Clique em **"Deploy!"**

---

## 💬 Como Funciona a Consulta (Artefato 03)

O app implementa um RAG em 4 camadas:

1. **IA interpretadora** — uma chamada ao Gemini reescreve a pergunta do usuário
   em linguagem técnica contábil, antes da busca (melhora a qualidade do
   retrieval)
2. **Busca vetorial** — a pergunta interpretada é convertida em embedding
   (3072 dimensões) e comparada com os itens do CPC 51 via `match_cpc_items`
   (distância do cosseno)
3. **IA especialista** — uma segunda chamada ao Gemini responde com base
   **exclusivamente** nos itens recuperados, citando documento/seção/item em
   cada fundamento
4. **Auditoria** — pergunta, itens recuperados, prompt final e resposta são
   gravados em `rag_auditoria` (útil para revisão em aula)

Na barra lateral, é possível ajustar:
- quantidade de itens recuperados (Top-K)
- similaridade mínima (threshold)
- exibir ou não o prompt final enviado à IA

---

## 🛟 Solução de Problemas (Fallbacks já previstos)

| Sintoma | Causa provável | Onde resolver |
|---|---|---|
| Notebook 02 falha ao testar conexão com `cpc_documentos` | SQL ainda não foi executado, ou em outro projeto | Volte à seção 3 do notebook e execute o SQL no projeto correto |
| Notebook 02 falha no teste de embedding | `GOOGLE_API_KEY` incorreta ou sem acesso ao modelo | Gere uma nova chave em aistudio.google.com/app/apikey |
| App mostra erro mencionando `does not exist` ou `relation` | Tabelas/função não existem neste banco | Confirme se o Artefato 02 foi executado por completo |
| App mostra erro de autenticação/401/403 | Credencial incorreta | Revise `SUPABASE_URL`, `SUPABASE_KEY` e `GOOGLE_API_KEY` na barra lateral |
| App "trava" ao abrir, sem secrets.toml configurado | Comportamento já tratado — credenciais ficam em branco na barra lateral para digitação manual | Nenhuma ação necessária |

---

## ⚠️ Observação de Segurança

Para uso didático/local, a `service_role key` do Supabase facilita a demonstração
porque tem acesso total ao banco. **Não exponha essa chave em um app público sem
proteção adicional.** Em um cenário de produção real, recomenda-se:
- usar uma chave restrita (não a Service Role) no frontend;
- habilitar Row Level Security (RLS) nas tabelas;
- mover operações administrativas para um backend protegido.

Este protótipo é uma demonstração técnica de RAG fundamentado e **não substitui**
parecer contábil profissional.

---

## 🎓 Contexto Acadêmico

Projeto desenvolvido para fins didáticos, demonstrando a técnica de RAG
(Retrieval-Augmented Generation) aplicada a um Pronunciamento Técnico do CPC,
com ênfase na qualidade da extração e estruturação da base como fator decisivo
para a qualidade das respostas geradas pela IA.
