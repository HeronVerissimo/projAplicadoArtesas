# Modelo de Dados - Vitrine Digital de Artesanato

## 1. Modelo de Dados
O modelo de dados foi estruturado para suportar a vitrine de produtos de artesãos, com informações de usuários, produtos e contatos. O sistema utiliza um banco de dados relacional (PostgreSQL) para garantir integridade e facilidade de consultas.

### Entidades Principais:
- **Artesão**
- **Produto**
- **Contato**

---

## 2. Descrição das Entidades e Relacionamentos

### 2.1 Artesão
- **Descrição:** Representa o artesão que cadastra produtos na vitrine.
- **Atributos principais:**
  - `id` (PK) - Identificador único do artesão.
  - `nome` - Nome do artesão.
  - `email` - Email para contato.
  - `telefone` - Telefone de contato.
  - `redes_sociais` - Links das redes sociais do artesão.
- **Relacionamentos:**
  - Um artesão pode ter **vários produtos** (1:N).

### 2.2 Produto
- **Descrição:** Representa um produto cadastrado pelo artesão.
- **Atributos principais:**
  - `id` (PK) - Identificador único do produto.
  - `nome` - Nome do produto.
  - `descricao` - Descrição detalhada do produto.
  - `preco` - Valor do produto.
  - `imagem_url` - Link para imagem do produto.
  - `id_artesao` (FK) - Referência ao artesão que cadastrou o produto.
- **Relacionamentos:**
  - Cada produto pertence a **um único artesão** (N:1).

### 2.3 Contato
- **Descrição:** Representa mensagens enviadas por usuários interessados nos produtos.
- **Atributos principais:**
  - `id` (PK) - Identificador único do contato.
  - `nome_usuario` - Nome do usuário interessado.
  - `email_usuario` - Email do usuário.
  - `mensagem` - Conteúdo da mensagem.
  - `id_produto` (FK) - Referência ao produto que originou o contato.
- **Relacionamentos:**
  - Cada contato está relacionado a **um único produto** (N:1).

---

## 3. Diagrama ER

erDiagram
    ARTESAO ||--{ PRODUTO : possui
    PRODUTO ||--{ CONTATO : recebe
    ARTESAO {
        int id PK
        string nome
        string email
        string telefone
        string redes_sociais
    }
    PRODUTO {
        int id PK
        string nome
        string descricao
        decimal preco
        string imagem_url
        int id_artesao FK
    }
    CONTATO {
        int id PK
        string nome_usuario
        string email_usuario
        string mensagem
        int id_produto FK
    }

