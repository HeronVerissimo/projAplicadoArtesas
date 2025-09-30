# 📑 Requisitos do Sistema

## Requisitos Funcionais (RF)
1. RF01 – Cadastro/login de usuários (artesãos, clientes, administradores).  
2. RF02 – Cadastro e gerenciamento de produtos.  
3. RF03 – Busca e filtros de produtos.  
4. RF04 – Carrinho de compras e pedidos.  
5. RF05 – Avaliações de produtos.  
6. RF06 – Painel do artesão (produtos e vendas).  
7. RF07 – Painel do administrador (usuários e relatórios).  
8. RF08 – Upload de imagens.  
9. RF09 – Notificações de pedidos e atualizações.  

## Requisitos Não-Funcionais (RNF)
1. RNF01 – Multiplataforma (Web e Mobile).  
2. RNF02 – HTTPS em todas as comunicações.  
3. RNF03 – Banco de dados PostgreSQL.  
4. RNF04 – Resposta média da API < 2 segundos.  
5. RNF05 – Interface responsiva e acessível (WCAG 2.1).  
6. RNF06 – Código versionado em GitHub.  
7. RNF07 – Suporte inicial a 500 usuários simultâneos.  

## Regras de Negócio
- Apenas artesãos autenticados podem cadastrar produtos.  
- Pedidos só podem ser atualizados por artesãos ou administradores.  
- Produtos devem conter nome, descrição, preço e imagem.  

## Perfis de Usuário
- **Cliente:** navega, compra e avalia produtos.  
- **Artesão:** cadastra e gerencia produtos.  
- **Administrador:** gerencia usuários e relatórios.  

## Histórias de Usuário
- Como **cliente**, quero buscar produtos para encontrar artesanato específico.  
- Como **artesão**, quero cadastrar meus produtos para vender online.  
- Como **admin**, quero gerar relatórios para acompanhar vendas e desempenho.  