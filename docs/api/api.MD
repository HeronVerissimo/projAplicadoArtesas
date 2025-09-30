# 🌐 Especificação da API

## Autenticação
- `POST /api/auth/register` – Criar usuário  
- `POST /api/auth/login` – Autenticar e receber token JWT  

## Usuários
- `GET /api/usuarios/:id` – Obter perfil  
- `PUT /api/usuarios/:id` – Atualizar perfil  

## Produtos
- `POST /api/produtos` – Criar produto  
- `GET /api/produtos` – Listar produtos  
- `GET /api/produtos/:id` – Detalhes do produto  
- `PUT /api/produtos/:id` – Atualizar produto  
- `DELETE /api/produtos/:id` – Remover produto  

## Pedidos
- `POST /api/pedidos` – Criar pedido  
- `GET /api/pedidos/:id` – Consultar pedido  
- `PUT /api/pedidos/:id/status` – Atualizar status  

## Avaliações
- `POST /api/produtos/:id/avaliacoes` – Criar avaliação  
- `GET /api/produtos/:id/avaliacoes` – Listar avaliações  

## Admin
- `GET /api/admin/relatorios` – Gerar relatórios de vendas