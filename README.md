# leIA-rag

Aplicação web para **conversar com livros**. O usuário envia um PDF, o sistema extrai os pontos principais da obra, organiza tudo num RAG local e um modelo Qwen (~3B) responde perguntas **usando apenas o conteúdo do livro**.

> **Status:** esqueleto do backend pronto (upload, cache por hash, confirmação de metadados, conversas). Extração, embeddings, teste de saúde, chat e frontend ainda não foram implementados. Este documento descreve o desenho acordado.

---

## Princípios

1. **Extração sem LLM.** Um script Python determinístico, com regras por tipo de livro, extrai o conteúdo. O Qwen não roda na ingestão (custo de RAM/VRAM, lentidão e resultados instáveis num modelo de 3B). Ele só é usado no chat.
2. **Cache antes de processar.** Um livro já indexado nunca é processado de novo. A checagem usa o hash do PDF e a chave título + edição + ano.
3. **Sem inventar.** O chat responde só com o que foi recuperado do livro. Se não houver dado, diz que não tem.
4. **Todos os livros juntos, filtrados por tag.** Há uma única coleção no RAG. Cada registro leva o `book_id` do livro, e toda busca filtra por ele.
5. **Local e simples.** Usuário único, sem login, tudo roda na sua máquina.

---

## Stack

| Camada | Tecnologia |
|---|---|
| Backend | Python 3.13 + FastAPI |
| Frontend | React + Vite (TypeScript) |
| Leitura de PDF | PyMuPDF (PDF com texto selecionável) |
| Embeddings | `bge-m3` (multilíngue) via Ollama |
| Vector store | Chroma, persistente, coleção única |
| Dados relacionais | SQLite (livros, conversas, mensagens) |
| LLM do chat | Qwen2.5 3B Instruct (Q4) via Ollama, configurável |
| Testes | pytest |

Ambiente de referência: GTX 1650 (4 GB de VRAM) e ~24 GB de RAM. O Qwen 3B quantizado cabe na GPU.

---

## Fluxo geral

### 1. Ingestão (upload de um livro)

```mermaid
flowchart TD
    A[Usuário escolhe o TIPO do livro<br/>obrigatório] --> B[Upload do PDF]
    B --> C[Calcula SHA-256 do PDF]
    C --> D{Hash já existe<br/>no RAG?}
    D -- sim --> Z[CACHE HIT<br/>cria a conversa apontando<br/>para o book_id existente]
    D -- não --> E[Valida PDF:<br/>tem camada de texto?]
    E -- escaneado --> X[Erro: PDF sem texto<br/>OCR não suportado na v1]
    E -- ok --> F[Extrai metadados do livro:<br/>ficha catalográfica/copyright,<br/>depois metadados do PDF]
    F --> G[Usuário confirma ou<br/>preenche os metadados]
    G --> H{Chave título+edição+ano<br/>já existe?}
    H -- sim --> I[Avisa divergência de hash:<br/>outra edição ou reprocessar?]
    H -- não --> J
    I --> J[Extração por regras<br/>conforme o tipo do livro]
    J --> K[Gera registros:<br/>ponto_chave + trecho]
    K --> L[Embeddings com bge-m3]
    L --> M[Teste de saúde]
    M -- falhou --> Y[Status: erro<br/>nada é gravado no RAG]
    M -- passou --> N[Grava no Chroma + SQLite<br/>status: pronto]
    N --> Z2[Cria a conversa]
```

A ingestão roda como **job em background** (um livro por vez). O frontend acompanha o progresso por polling nas etapas: ler PDF → metadados → confirmação → extrair → embeddings → teste de saúde.

**Atomicidade:** os registros só são gravados no Chroma depois que o teste de saúde passa. Um livro nunca fica meio indexado. Em caso de erro, o status mostra o motivo e é possível tentar de novo.

### 2. Teste de saúde (sem LLM)

Depois de indexar, antes de liberar o livro para conversa:

1. Confere que há registros, e que nenhum saiu vazio ou sem `pdf_page`.
2. Para uma amostra, busca usando o próprio texto do registro e confere que ele volta no top-k, filtrando por `book_id`.
3. Confere que uma busca com outro `book_id` não devolve nada deste livro (isolamento).

### 3. Chat

```mermaid
flowchart TD
    A[Pergunta do usuário] --> B[Monta a consulta:<br/>pergunta atual + pergunta anterior]
    B --> C[Busca no Chroma<br/>filtro: book_id da conversa]
    C --> D{Algum registro acima<br/>do limite de similaridade?}
    D -- não --> E["Responde: 'não tenho dados sobre<br/>isso neste livro'<br/>(o Qwen NÃO é chamado)"]
    D -- sim --> F[Qwen recebe só o contexto recuperado<br/>+ últimas 4 mensagens<br/>temperatura 0]
    F --> G[Resposta em streaming<br/>com citação das páginas]
```

- Os `ponto_chave` têm prioridade na busca. Os `trecho` completam o contexto.
- A resposta cita as páginas (`pdf_page`) dos registros usados.
- O prompt do sistema obriga o modelo a usar apenas o contexto fornecido e a dizer que não sabe quando faltar informação. Um modelo de 3B não garante obediência total, então o limite de similaridade (sem chamar o modelo) e a citação obrigatória tornam qualquer desvio visível.
- O histórico é salvo por conversa. Não há chamada extra ao LLM para reescrever perguntas de acompanhamento.

---

## Tipos de livro

O usuário **precisa escolher o tipo antes de enviar o arquivo**. O tipo define as regras de extração.

| Tipo | Pontos extraídos |
|---|---|
| Acadêmico | tese/argumento, conceitos-chave, metodologia, conclusões, resumo/abstract |
| Paradidático / didático | conceitos explicados, exemplos, resumos de capítulo |
| Técnico / profissional | procedimentos, definições, exemplos de código, avisos |
| Literário | estrutura por capítulo + trechos (sem personagens/enredo na v1) |

As regras usam sinais do PDF: sumário e títulos (tamanho de fonte), padrões como "Definição:" e "é definido como", seções "Resumo"/"Conclusão", listas e termos em negrito.

Na v1 as regras são em **português (PT-BR)**. Livros em outro idioma entram sem erro, mas a extração de `ponto_chave` fica fraca (os `trecho` continuam funcionando).

---

## Cache e identidade do livro

Os metadados são **extraídos do próprio livro**: título, autor (se possível), ano e edição. A busca é pela ficha catalográfica/página de copyright e, se faltar, pelos metadados internos do PDF. O usuário confirma ou completa antes de seguir, porque o cache depende de um título correto.

Ordem de verificação:

1. **Hash SHA-256 do PDF** já existe → cache hit imediato, sem processar nada.
2. Senão, extrai os metadados e checa a **chave `título normalizado + edição + ano`** (minúsculas, sem acento).
3. Se a chave existe mas o hash difere, o app avisa e pergunta se é outra edição ou se deve reprocessar.

Todas as conversas do mesmo livro **compartilham os mesmos dados**. A "página" criada pelo usuário (a conversa) só guarda o `book_id`, que é a tag usada como filtro no RAG.

---

## Modelo de dados

### Registro no RAG (Chroma, coleção única)

| Campo | Descrição |
|---|---|
| `book_id` | tag de filtro, derivada de título + edição + ano normalizados |
| `title`, `author`, `year`, `edition` | metadados da obra (`author` é opcional) |
| `book_type` | acadêmico, paradidático, técnico ou literário |
| `kind` | `ponto_chave` (extraído por regras) ou `trecho` (texto do livro em pedaços) |
| `category` | só em `ponto_chave`: definição, conclusão, resumo, etc. |
| `section` | título do capítulo/seção |
| `pdf_page` | página do PDF de onde veio, usada na citação |
| `text` | texto relevante (o embedding é calculado sobre ele) |

Os `trecho` existem como rede de segurança: se as regras deixarem algo passar, o conteúdo continua acessível. Têm ~800 caracteres, com 100 de sobreposição, quebrando em limites de parágrafo/página sempre que possível.

### SQLite

- **livros:** `book_id`, hash do PDF, metadados, tipo, caminho do PDF, status (`processando` / `pronto` / `erro` + motivo).
- **conversas:** vinculadas a um `book_id`.
- **mensagens:** histórico por conversa.

---

## Biblioteca e exclusão

O PDF original fica em disco, para permitir reprocessar quando as regras de extração mudarem. Há uma lista dos livros já indexados. Excluir um livro remove o registro do SQLite, os registros do Chroma (por `book_id`) e o arquivo, com confirmação. As conversas desse livro são apagadas junto.

---

## Estrutura planejada do repositório

```
leIA-rag/
├── backend/
│   ├── app/            # FastAPI: rotas, ingestão (jobs), chat
│   ├── extraction/     # regras de extração por tipo de livro
│   └── tests/          # pytest
├── frontend/           # React + Vite
├── data/               # SQLite, Chroma e PDFs (fora do versionamento)
└── README.md
```

---

## Pré-requisitos (previstos)

- Python 3.13 e Node 24
- [Ollama](https://ollama.com) com os modelos:
  - `qwen2.5:3b-instruct`
  - `bge-m3`

### Backend

```bash
cd backend
python -m venv .venv
.venv/Scripts/python -m pip install -e ".[dev]"     # Windows; no Linux/macOS: .venv/bin/python

.venv/Scripts/python -m uvicorn app.main:create_app --factory --reload   # API em http://localhost:8000/docs
.venv/Scripts/python -m pytest                                           # testes
```

Os dados ficam em `data/` na raiz do repositório. Defina `LEIA_DATA_DIR` para usar outro diretório.

---

## Fora do escopo da v1

- OCR de PDFs escaneados (os escaneados são rejeitados com mensagem clara)
- EPUB, DOCX e outros formatos
- Multiusuário, autenticação e deploy em nuvem
- Extração de personagens/enredo em livros literários
- Livros em outros idiomas além de PT-BR
- Testes de interface

---

## Pontos a calibrar na implementação

- **Limite de similaridade** do chat: valor inicial a ser ajustado com livros reais.
- **Regras de extração por tipo:** serão calibradas contra 1 ou 2 PDFs reais fornecidos pelo usuário.
