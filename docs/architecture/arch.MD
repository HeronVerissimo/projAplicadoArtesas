# Arquitetura do Projeto: Vitrine Digital de Artesanato

## 1. Descrição da Arquitetura
O projeto consiste em uma **vitrine digital para artesãos**, permitindo que eles exponham seus produtos e disponibilizem informações de contato para vendas.  
A arquitetura foi planejada para ser **modular, escalável e de fácil manutenção**, separando claramente as responsabilidades do frontend, backend e banco de dados.  

O sistema segue uma arquitetura **cliente-servidor**, onde o frontend (cliente) consome dados e serviços fornecidos pelo backend (servidor).

---

## 2. Componentes do Sistema

### 2.1 Frontend
- **Responsabilidade:** Exibir produtos e informações dos artesãos, coletar dados de contato dos usuários.
- **Tecnologias:** React, Tailwind CSS.
- **Funcionalidades principais:**
  - Página inicial com lista de produtos.
  - Página de detalhes de cada produto e artesão.
  - Formulário de contato para o artesão.
  - Busca e filtros de produtos.
  - Login e cadastro de artesãos (opcional).

### 2.2 Backend
- **Responsabilidade:** Gerenciar dados de produtos e artesãos, autenticação, e fornecer APIs para o frontend.
- **Tecnologias:** Node.js ou Supabase (BaaS com PostgreSQL integrado).
- **Funcionalidades principais:**
  - CRUD de produtos e artesãos.
  - Autenticação de usuários/artesãos.
  - Processamento de formulários de contato.
  - Retorno de dados para o frontend via API.

### 2.3 Banco de Dados
- **Responsabilidade:** Armazenar informações de produtos, artesãos e contatos.
- **Tecnologias:** PostgreSQL (via Supabase) ou outro banco relacional.
- **Estrutura sugerida:**
  - **Artesãos:** id, nome, contato, email, redes sociais.
  - **Produtos:** id, nome, descrição, preço, imagem, id_artesao.

### 2.4 Infraestrutura
- **Hospedagem Frontend:** Vercel ou Netlify.
- **Hospedagem Backend:** Supabase ou servidor Node.js em cloud.
- **Versionamento:** GitHub.

---

## 3. Padrões Arquiteturais Utilizados
- **Cliente-Servidor:** Separação clara entre interface de usuário e processamento de dados.
- **Camadas (Layered Architecture):** Frontend, backend e banco de dados organizados em camadas independentes.
- **Modularidade:** Cada componente (frontend, backend, banco de dados) pode ser atualizado ou substituído sem impactar os outros.
- **REST API (se backend Node.js):** Comunicação padronizada entre frontend e backend.

---

## 4. Decisões Técnicas e Justificativas
1. **React no Frontend:** Permite criação de interface dinâmica, responsiva e fácil de manter.
2. **Tailwind CSS:** Estilização rápida e consistente com classes utilitárias.
3. **Supabase como Backend/BaaS:** Fornece banco de dados PostgreSQL, autenticação e APIs prontas, acelerando o desenvolvimento.
4. **PostgreSQL:** Banco relacional confiável, fácil de integrar com Supabase, garantindo organização de produtos e artesãos.
5. **Vercel/Netlify para hospedagem do frontend:** Deploy rápido, gratuito e com suporte a aplicações React.
6. **Arquitetura modular e em camadas:** Facilita manutenção, testes e futuras expansões, como pagamento online ou dashboard do artesão.

