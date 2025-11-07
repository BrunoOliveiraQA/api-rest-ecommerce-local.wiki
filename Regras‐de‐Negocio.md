# 📋 Regras de Negócio

## 📋 Índice
- [Visão Geral](#visão-geral)
- [Domínio do Negócio](#domínio-do-negócio)
- [Regras por Módulo](#regras-por-módulo)
- [Matriz de Autorização](#matriz-de-autorização)
- [Validações de Dados](#validações-de-dados)
- [Fluxos de Processo](#fluxos-de-processo)

## Visão Geral

### 🎯 Propósito do Documento

Este documento centraliza **todas as regras de negócio** da API de Cosméticos, servindo como referência para desenvolvimento, testes e validação de funcionalidades.

### 🏪 Contexto do Negócio

**E-commerce de Cosméticos com Checkout via WhatsApp**

A loja virtual permite que clientes naveguem pelo catálogo, montem seu carrinho e finalizem a compra através de uma conversa direta no WhatsApp com o vendedor.

### 📊 Características do Negócio

| Aspecto | Descrição |
|---------|-----------|
| **Modelo** | B2C (Business-to-Consumer) |
| **Produtos** | Cosméticos para todas as idades |
| **Público** | Pessoas interessadas em beleza |
| **Diferencial** | Checkout simplificado via WhatsApp |
| **Operação** | Vendedor pessoa física |

## Domínio do Negócio

### 🗺️ Mapa de Contexto

```mermaid
graph TB
    Cliente[👤 Cliente] --> Catalogo[📦 Catálogo]
    Cliente --> Carrinho[🛒 Carrinho]
    Cliente --> Checkout[💳 Checkout]
    
    Admin[👨‍💼 Administrador] --> GestaoProtudos[⚙️ Gestão Produtos]
    
    Checkout --> WhatsApp[📱 WhatsApp]
    WhatsApp --> Vendedor[👨‍💼 Vendedor]
    
    GestaoProtudos --> Catalogo
```

### 🏗️ Entidades Principais

#### Usuário
- **Identificação**: ID único, email, nome
- **Tipos**: Cliente, Administrador
- **Autenticação**: JWT, senha criptografada
- **Autorização**: Baseada no tipo de usuário

#### Produto
- **Informações**: Nome, descrição, preço, categoria
- **Status**: Ativo/Inativo
- **Categorias**: Masculino, Feminino, Unissex
- **Gestão**: Apenas administradores

#### Carrinho
- **Vinculação**: Um por usuário autenticado
- **Itens**: Produto + Quantidade
- **Cálculos**: Subtotal por item, total geral
- **Lifecycle**: Persistente até checkout

#### Pedido
- **Origem**: Checkout do carrinho
- **Dados**: Cliente + Itens + Total
- **Entrega**: Via WhatsApp
- **Efeito**: Esvazia carrinho

## Regras por Módulo

### 🔐 Módulo: Autenticação e Usuários

#### RN-AUTH-001: Registro de Usuário
```
QUANDO: Usuário se registra
ENTÃO: 
  ✅ Email deve ser único no sistema
  ✅ Senha deve ter mínimo 6 caracteres
  ✅ Tipo padrão é "cliente"
  ✅ Senha é criptografada com bcrypt
  ✅ Retorna status 201 Created
```

#### RN-AUTH-002: Login de Usuário
```
QUANDO: Usuário faz login
ENTÃO:
  ✅ Email e senha devem estar corretos
  ✅ Gera token JWT válido por 24h
  ✅ Retorna dados do usuário (sem senha)
  ✅ Token contém ID e tipo do usuário
```

#### RN-AUTH-003: Validação de Token
```
QUANDO: Token é validado
ENTÃO:
  ✅ Token deve estar no formato "Bearer <token>"
  ✅ Token não pode estar expirado
  ✅ Assinatura deve ser válida
  ✅ Usuário deve existir no banco
```

#### RN-AUTH-004: Controle de Acesso
```
QUANDO: Usuário acessa rota protegida
ENTÃO:
  ✅ Rotas /auth/* são públicas
  ✅ Rotas /products (GET) são públicas
  ✅ Rotas /cart/* exigem autenticação
  ✅ Rotas /admin/* exigem tipo "admin"
  ✅ Rotas /order/* exigem autenticação
```

### 📦 Módulo: Produtos

#### RN-PROD-001: Cadastro de Produto
```
QUANDO: Administrador cadastra produto
ENTÃO:
  ✅ Nome é obrigatório (string, 3-100 chars)
  ✅ Preço é obrigatório (number > 0)
  ✅ Categoria deve ser: masculino|feminino|unissex
  ✅ Descrição é opcional (string, max 500 chars)
  ✅ Imagem_url é opcional (URL válida)
  ✅ Status padrão é ativo=true
  ✅ Apenas admin pode cadastrar
```

#### RN-PROD-002: Listagem Pública
```
QUANDO: Cliente lista produtos
ENTÃO:
  ✅ Apenas produtos ativo=true aparecem
  ✅ Pode filtrar por categoria
  ✅ Retorna: id, nome, preco, categoria, imagem_url
  ✅ Não exige autenticação
  ✅ Ordenação por ID crescente
```

#### RN-PROD-003: Busca por ID
```
QUANDO: Cliente busca produto específico
ENTÃO:
  ✅ Produto deve existir
  ✅ Produto deve estar ativo=true
  ✅ Retorna dados completos incluindo descrição
  ✅ Status 404 se não encontrado ou inativo
```

#### RN-PROD-004: Atualização de Produto
```
QUANDO: Administrador atualiza produto
ENTÃO:
  ✅ Produto deve existir
  ✅ Valida mesmas regras do cadastro
  ✅ Pode alterar status ativo/inativo
  ✅ Apenas admin pode atualizar
  ✅ Retorna produto atualizado
```

#### RN-PROD-005: Exclusão de Produto
```
QUANDO: Administrador exclui produto
ENTÃO:
  ✅ Produto deve existir
  ✅ Remove permanentemente do banco
  ✅ Não valida se produto está em carrinhos
  ✅ Apenas admin pode excluir
  ✅ Status 404 se já excluído
```

### 🛒 Módulo: Carrinho

#### RN-CART-001: Adicionar Item
```
QUANDO: Cliente adiciona item ao carrinho
ENTÃO:
  ✅ Usuário deve estar autenticado
  ✅ Produto deve existir e estar ativo
  ✅ Quantidade deve ser inteiro positivo (min 1)
  ✅ Se item já existe, soma quantidades
  ✅ Calcula subtotal = preço × quantidade
  ✅ Atualiza total geral do carrinho
```

#### RN-CART-002: Visualizar Carrinho
```
QUANDO: Cliente consulta carrinho
ENTÃO:
  ✅ Usuário deve estar autenticado
  ✅ Retorna todos os itens do usuário
  ✅ Cada item inclui: produto, quantidade, subtotal
  ✅ Inclui total geral calculado
  ✅ Se vazio, retorna array vazio e total=0
```

#### RN-CART-003: Remover Item
```
QUANDO: Cliente remove item do carrinho
ENTÃO:
  ✅ Usuário deve estar autenticado
  ✅ Item deve existir no carrinho do usuário
  ✅ Remove completamente (não diminui quantidade)
  ✅ Recalcula total geral
  ✅ Status 404 se item não encontrado
```

#### RN-CART-004: Cálculos Automáticos
```
QUANDO: Carrinho é modificado
ENTÃO:
  ✅ Subtotal = preço_unitário × quantidade
  ✅ Total = soma de todos os subtotais
  ✅ Valores mantêm 2 casas decimais
  ✅ Cálculos são server-side (não confia no client)
```

### 💳 Módulo: Checkout e Pedidos

#### RN-ORDER-001: Validações de Checkout
```
QUANDO: Cliente inicia checkout
ENTÃO:
  ✅ Usuário deve estar autenticado
  ✅ Carrinho não pode estar vazio
  ✅ Nome do cliente é obrigatório (string, min 2 chars)
  ✅ Telefone é obrigatório (string, min 10 chars)
  ✅ Todos os produtos do carrinho devem estar ativos
```

#### RN-ORDER-002: Geração da Mensagem
```
QUANDO: Checkout é processado
ENTÃO:
  ✅ Mensagem inclui nome e telefone do cliente
  ✅ Lista todos os itens: quantidade × nome - subtotal
  ✅ Inclui valor total formatado (R$ XX,XX)
  ✅ Texto deve ser URL-encoded para WhatsApp
  ✅ Formato amigável para leitura humana
```

#### RN-ORDER-003: Link WhatsApp
```
QUANDO: Mensagem é gerada
ENTÃO:
  ✅ URL segue padrão: wa.me/{numero}?text={mensagem}
  ✅ Número vem de variável de ambiente SELLER_WHATSAPP
  ✅ Mensagem deve estar URL-encoded
  ✅ Link deve abrir direto no WhatsApp
```

#### RN-ORDER-004: Finalização
```
QUANDO: Checkout é bem-sucedido
ENTÃO:
  ✅ Carrinho do usuário é completamente esvaziado
  ✅ Retorna link WhatsApp formatado
  ✅ Status 200 com mensagem de sucesso
  ✅ Processo é atômico (tudo ou nada)
```

## Matriz de Autorização

### 🔐 Controle de Acesso por Endpoint

| Endpoint | Público | Cliente | Admin | Observações |
|----------|---------|---------|-------|-------------|
| `POST /auth/register` | ✅ | ✅ | ✅ | Qualquer um pode se registrar |
| `POST /auth/login` | ✅ | ✅ | ✅ | Qualquer um pode fazer login |
| `GET /products` | ✅ | ✅ | ✅ | Catálogo público |
| `GET /products/:id` | ✅ | ✅ | ✅ | Produto específico público |
| `GET /cart` | ❌ | ✅ | ✅ | Apenas usuários autenticados |
| `POST /cart` | ❌ | ✅ | ✅ | Apenas usuários autenticados |
| `DELETE /cart/:id` | ❌ | ✅ | ✅ | Apenas usuários autenticados |
| `POST /order/checkout` | ❌ | ✅ | ✅ | Apenas usuários autenticados |
| `POST /admin/products` | ❌ | ❌ | ✅ | Apenas administradores |
| `PUT /admin/products/:id` | ❌ | ❌ | ✅ | Apenas administradores |
| `DELETE /admin/products/:id` | ❌ | ❌ | ✅ | Apenas administradores |

### 🛡️ Camadas de Segurança

#### Nível 1: Endpoints Públicos
- Não exigem autenticação
- Acesso livre a qualquer cliente
- Limitados a operações de leitura

#### Nível 2: Usuários Autenticados
- Exigem token JWT válido
- Operações no próprio carrinho/pedidos
- Não podem acessar dados de outros usuários

#### Nível 3: Administradores
- Exigem token JWT válido + tipo="admin"
- Acesso completo à gestão de produtos
- Responsabilidade pela integridade do catálogo

## Validações de Dados

### 📝 Validações de Entrada

#### Produto
```javascript
const produtoSchema = {
  nome: {
    type: 'string',
    required: true,
    minLength: 3,
    maxLength: 100,
    trim: true
  },
  descricao: {
    type: 'string',
    required: false,
    maxLength: 500,
    trim: true
  },
  preco: {
    type: 'number',
    required: true,
    min: 0.01,
    decimal: 2
  },
  categoria: {
    type: 'string',
    required: true,
    enum: ['masculino', 'feminino', 'unissex']
  },
  imagem_url: {
    type: 'string',
    required: false,
    format: 'url'
  }
}
```

#### Usuário
```javascript
const usuarioSchema = {
  nome: {
    type: 'string',
    required: true,
    minLength: 2,
    maxLength: 100,
    trim: true
  },
  email: {
    type: 'string',
    required: true,
    format: 'email',
    unique: true,
    lowercase: true
  },
  senha: {
    type: 'string',
    required: true,
    minLength: 6
  },
  telefone: {
    type: 'string',
    required: true,
    minLength: 10,
    maxLength: 15,
    pattern: /^[0-9]+$/
  },
  tipo: {
    type: 'string',
    enum: ['cliente', 'admin'],
    default: 'cliente'
  }
}
```

#### Item do Carrinho
```javascript
const itemCarrinhoSchema = {
  productId: {
    type: 'integer',
    required: true,
    min: 1
  },
  quantity: {
    type: 'integer',
    required: true,
    min: 1,
    max: 999
  }
}
```

#### Dados de Checkout
```javascript
const checkoutSchema = {
  nome: {
    type: 'string',
    required: true,
    minLength: 2,
    maxLength: 100,
    trim: true
  },
  telefone: {
    type: 'string',
    required: true,
    minLength: 10,
    maxLength: 15,
    pattern: /^[0-9]+$/
  }
}
```

### ⚠️ Mensagens de Erro Padronizadas

| Validação | Mensagem |
|-----------|----------|
| Campo obrigatório ausente | "Campo {campo} é obrigatório" |
| Tipo de dado incorreto | "Campo {campo} deve ser {tipo}" |
| Valor fora do range | "Campo {campo} deve estar entre {min} e {max}" |
| Formato inválido | "Campo {campo} tem formato inválido" |
| Valor único violado | "Já existe registro com este {campo}" |
| Enum inválido | "Campo {campo} deve ser um dos valores: {opcoes}" |

## Fluxos de Processo

### 🔄 Fluxo: Compra Completa

```mermaid
sequenceDiagram
    participant C as Cliente
    participant A as API
    participant DB as Database
    participant W as WhatsApp
    
    Note over C,W: Jornada Completa do Cliente
    
    C->>A: 1. POST /auth/register
    A->>DB: Criar usuário
    A-->>C: Usuário criado
    
    C->>A: 2. POST /auth/login
    A->>DB: Validar credenciais
    A-->>C: Token JWT
    
    C->>A: 3. GET /products
    A->>DB: Buscar produtos ativos
    A-->>C: Lista de produtos
    
    C->>A: 4. POST /cart (produto 1)
    A->>DB: Adicionar ao carrinho
    A-->>C: Item adicionado
    
    C->>A: 5. POST /cart (produto 2)
    A->>DB: Adicionar ao carrinho
    A-->>C: Item adicionado
    
    C->>A: 6. GET /cart
    A->>DB: Buscar itens do carrinho
    A-->>C: Carrinho com total
    
    C->>A: 7. POST /order/checkout
    A->>DB: Validar carrinho
    A->>DB: Esvaziar carrinho
    A-->>C: Link WhatsApp
    
    C->>W: 8. Abrir link WhatsApp
    Note over W: Cliente conversa com vendedor
```

### 🛡️ Fluxo: Gestão Administrativa

```mermaid
sequenceDiagram
    participant A as Admin
    participant API as API
    participant DB as Database
    participant C as Cliente
    
    Note over A,C: Gestão do Catálogo
    
    A->>API: 1. POST /auth/login (admin)
    API->>DB: Validar admin
    API-->>A: Token admin
    
    A->>API: 2. POST /admin/products
    API->>API: Validar token admin
    API->>DB: Criar produto
    API-->>A: Produto criado
    
    Note over API,C: Produto disponível para clientes
    
    C->>API: 3. GET /products
    API->>DB: Buscar produtos ativos
    API-->>C: Inclui novo produto
    
    A->>API: 4. PUT /admin/products/:id
    API->>DB: Atualizar produto
    API-->>A: Produto atualizado
    
    A->>API: 5. DELETE /admin/products/:id
    API->>DB: Excluir produto
    API-->>A: Produto excluído
```

### 🔄 Fluxo: Tratamento de Erros

```mermaid
graph TD
    Start[Requisição Recebida] --> Auth{Requer Autenticação?}
    
    Auth -->|Sim| ValidToken{Token Válido?}
    Auth -->|Não| Process[Processar Requisição]
    
    ValidToken -->|Não| Return401[401 Unauthorized]
    ValidToken -->|Sim| CheckRole{Requer Admin?}
    
    CheckRole -->|Sim| IsAdmin{Usuário é Admin?}
    CheckRole -->|Não| Process
    
    IsAdmin -->|Não| Return403[403 Forbidden]
    IsAdmin -->|Sim| Process
    
    Process --> Validate{Dados Válidos?}
    Validate -->|Não| Return400[400 Bad Request]
    Validate -->|Sim| Execute[Executar Operação]
    
    Execute --> Success{Sucesso?}
    Success -->|Sim| Return200[200 OK]
    Success -->|Não| CheckError{Tipo do Erro}
    
    CheckError -->|Not Found| Return404[404 Not Found]
    CheckError -->|Conflict| Return409[409 Conflict]
    CheckError -->|Other| Return500[500 Internal Error]
```

## Exceções e Casos Especiais

### 🚨 Situações Não Cobertas

#### Produtos em Carrinho Desativados
```
PROBLEMA: Admin desativa produto que está em carrinhos
COMPORTAMENTO ATUAL: Produto permanece no carrinho
REGRA FUTURA: Remover automaticamente dos carrinhos
STATUS: ⚠️ Não implementado
```

#### Alteração de Preço Durante Compra
```
PROBLEMA: Preço muda entre adicionar e checkout
COMPORTAMENTO ATUAL: Usa preço atual do banco
REGRA FUTURA: Congelar preço no momento da adição
STATUS: ⚠️ Não implementado
```

#### Limite de Itens no Carrinho
```
PROBLEMA: Usuário pode adicionar quantidades ilimitadas
COMPORTAMENTO ATUAL: Sem limite
REGRA FUTURA: Máximo 99 unidades por produto
STATUS: ⚠️ Não implementado
```

#### Expiração de Carrinho
```
PROBLEMA: Carrinho fica indefinidamente ativo
COMPORTAMENTO ATUAL: Persiste para sempre
REGRA FUTURA: Limpar carrinhos antigos (30 dias)
STATUS: ⚠️ Não implementado
```

### 📋 Melhorias Planejadas

1. **Validação de Estoque** - Verificar disponibilidade
2. **Histórico de Pedidos** - Salvar pedidos finalizados
3. **Cupons de Desconto** - Sistema promocional
4. **Categorias Hierárquicas** - Subcategorias
5. **Avaliações de Produtos** - Sistema de reviews

---

## 🔗 Páginas Relacionadas

- **[Casos de Teste](Casos-de-Teste)** - Validação das regras através de testes
- **[User Stories](Casos-de-Teste#user-stories-completas)** - Perspectiva do usuário
- **[Estratégias de Teste](Estrategias-de-Teste)** - Como testar as regras
- **[API Endpoints](../../api-docs)** - Implementação técnica

---

<div align="center">

**📋 Objetivo**: Definir claramente as regras que governam o sistema

**🎯 Foco**: Garantir que todos entendam o comportamento esperado

</div>