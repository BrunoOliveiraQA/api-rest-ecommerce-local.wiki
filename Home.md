# 📋 Casos de Teste

## 📋 Índice
- [Visão Geral](#visão-geral)
- [Regras de Negócio Detalhadas](#regras-de-negócio-detalhadas)
- [User Stories Completas](#user-stories-completas)
- [Casos de Teste Funcionais](#casos-de-teste-funcionais)
- [Cenários de Erro](#cenários-de-erro)
- [Critérios de Aceitação](#critérios-de-aceitação)

## Visão Geral

### 🎯 Objetivo dos Casos de Teste

Este documento detalha **todos os casos de teste** implementados na API de Cosméticos, organizados por funcionalidade e alinhados com as regras de negócio e user stories.

### 📊 Estatísticas Atuais

| Métrica | Valor |
|---------|-------|
| **Total de Casos** | 47 testes |
| **Cobertura** | 95%+ |
| **Automação** | 100% funcionais |
| **Status** | ✅ Todos passando |

### 🗂️ Organização

```
test/
├── autenticacao/     # Login, registro, tokens
├── produtos/         # Catálogo público
├── admin/           # Gestão de produtos
├── carrinho/        # Carrinho de compras
├── pedido/          # Checkout WhatsApp
└── helpers/         # Funções reutilizáveis
```

## Regras de Negócio Detalhadas

### 🛍️ Gestão de Produtos

#### RN001 - Cadastro de Produtos
```gherkin
Rule: Apenas administradores podem cadastrar produtos

Examples:
  | Usuário | Resultado |
  | admin   | ✅ Sucesso |
  | cliente | ❌ 403 Forbidden |
  | anônimo | ❌ 401 Unauthorized |
```

#### RN002 - Validação de Preços
```gherkin
Rule: Preço deve ser um número positivo maior que zero

Examples:
  | Preço | Resultado |
  | 10.50 | ✅ Válido |
  | 0     | ❌ Inválido |
  | -5    | ❌ Inválido |
  | "abc" | ❌ Inválido |
```

#### RN003 - Categorias Permitidas
```gherkin
Rule: Categoria deve ser uma das opções válidas

Examples:
  | Categoria  | Resultado |
  | masculino  | ✅ Válido |
  | feminino   | ✅ Válido |
  | unissex    | ✅ Válido |
  | infantil   | ❌ Inválido |
  | undefined  | ❌ Inválido |
```

#### RN004 - Produtos Ativos na Listagem
```gherkin
Rule: Apenas produtos com status ativo=true aparecem na API pública

Given existem produtos:
  | ID | Nome | Ativo |
  | 1  | Base | true  |
  | 2  | Batom| false |
When cliente acessa GET /products
Then deve ver apenas produto ID 1
```

### 🛒 Carrinho de Compras

#### RN005 - Autenticação Obrigatória
```gherkin
Rule: Todas as operações do carrinho exigem autenticação

Examples:
  | Endpoint | Sem Token | Com Token |
  | POST /cart | ❌ 401 | ✅ 200 |
  | GET /cart  | ❌ 401 | ✅ 200 |
  | DELETE /cart/:id | ❌ 401 | ✅ 200 |
```

#### RN006 - Quantidade Mínima
```gherkin
Rule: Quantidade deve ser um número inteiro positivo

Examples:
  | Quantidade | Resultado |
  | 1          | ✅ Válido |
  | 5          | ✅ Válido |
  | 0          | ❌ Inválido |
  | -1         | ❌ Inválido |
  | 1.5        | ❌ Inválido |
```

#### RN007 - Produtos Ativos no Carrinho
```gherkin
Rule: Não é possível adicionar produtos inativos ao carrinho

Given produto ID 1 está ativo=false
When usuário tenta adicionar produto ID 1 ao carrinho
Then deve receber erro 400 "Produto não disponível"
```

#### RN008 - Cálculo do Total
```gherkin
Rule: Total do carrinho é calculado automaticamente

Given carrinho com itens:
  | Produto | Preço | Quantidade | Subtotal |
  | Base    | 45.90 | 2          | 91.80    |
  | Batom   | 25.50 | 1          | 25.50    |
Then total deve ser 117.30
```

### 💳 Checkout e Pedidos

#### RN009 - Carrinho Não Vazio
```gherkin
Rule: Checkout só funciona com carrinho contendo itens

Given carrinho está vazio
When usuário tenta fazer checkout
Then deve receber erro 400 "Carrinho vazio"
```

#### RN010 - Dados de Entrega Obrigatórios
```gherkin
Rule: Checkout exige nome e telefone do cliente

Examples:
  | Nome | Telefone | Resultado |
  | João | 11999999999 | ✅ Válido |
  | ""   | 11999999999 | ❌ Nome obrigatório |
  | João | ""          | ❌ Telefone obrigatório |
```

#### RN011 - Limpeza do Carrinho
```gherkin
Rule: Carrinho é esvaziado após checkout bem-sucedido

Given usuário tem 3 itens no carrinho
When faz checkout com dados válidos
Then carrinho deve ficar vazio
And deve receber link WhatsApp
```

#### RN012 - Formato da Mensagem WhatsApp
```gherkin
Rule: Mensagem deve conter todos os dados do pedido

Given checkout com:
  | Nome: João Silva
  | Telefone: 11999999999
  | Itens: 2 produtos, total R$ 71.40
Then mensagem deve conter:
  - Nome do cliente
  - Telefone do cliente
  - Lista de produtos com quantidades
  - Valor total do pedido
```

### 🔐 Autenticação e Autorização

#### RN013 - Email Único
```gherkin
Rule: Não podem existir dois usuários com mesmo email

Given usuário existe com email "teste@test.com"
When tenta registrar novo usuário com mesmo email
Then deve receber erro 409 "Email já cadastrado"
```

#### RN014 - Senha Mínima
```gherkin
Rule: Senha deve ter pelo menos 6 caracteres

Examples:
  | Senha    | Resultado |
  | 123456   | ✅ Válido |
  | 12345    | ❌ Muito curta |
  | ""       | ❌ Obrigatória |
```

#### RN015 - Expiração do Token
```gherkin
Rule: Token JWT expira em 24 horas

Given token foi gerado há mais de 24 horas
When usuário tenta acessar rota protegida
Then deve receber erro 401 "Token expirado"
```

#### RN016 - Tipos de Usuário
```gherkin
Rule: Sistema diferencia clientes e administradores

Examples:
  | Endpoint | Cliente | Admin |
  | GET /products | ✅ | ✅ |
  | POST /cart | ✅ | ✅ |
  | POST /admin/products | ❌ | ✅ |
```

## User Stories Completas

### 👤 Persona: Cliente (Maria)

**Maria, 28 anos, trabalha como marketing digital e ama cosméticos. Busca qualidade e praticidade nas compras.**

#### US001 - Navegar no Catálogo
```gherkin
Feature: Visualização do catálogo de produtos
  Como Maria (cliente em potencial)
  Eu quero navegar pelo catálogo de cosméticos
  Para que eu possa conhecer os produtos disponíveis

  Background:
    Given existem produtos cadastrados:
      | Nome | Categoria | Preço | Ativo |
      | Base Líquida | feminino | 45.90 | true |
      | Corretivo | feminino | 32.50 | true |
      | Perfume Masculino | masculino | 89.90 | true |
      | Batom Antigo | feminino | 25.50 | false |

  Scenario: Listar todos os produtos ativos
    When Maria acessa GET /products
    Then ela deve ver 3 produtos
    And não deve ver "Batom Antigo" (inativo)
    
  Scenario: Filtrar por categoria feminina
    When Maria acessa GET /products?categoria=feminino
    Then ela deve ver apenas produtos femininos
    And deve ver "Base Líquida" e "Corretivo"
    
  Scenario: Buscar produto específico
    When Maria acessa GET /products/1
    Then ela deve ver detalhes completos do produto
    And deve incluir nome, descrição, preço e categoria
```

#### US002 - Gerenciar Carrinho
```gherkin
Feature: Carrinho de compras personalizado
  Como Maria (cliente autenticada)
  Eu quero adicionar produtos ao meu carrinho
  Para que eu possa comprar múltiplos itens de uma vez

  Background:
    Given Maria está logada
    And existe produto "Base Líquida" com ID 1 e preço R$ 45.90

  Scenario: Adicionar primeiro item ao carrinho
    When Maria adiciona 2 unidades do produto ID 1
    Then seu carrinho deve conter:
      | Produto | Quantidade | Subtotal |
      | Base Líquida | 2 | R$ 91.80 |
    And total do carrinho deve ser R$ 91.80
    
  Scenario: Adicionar mais itens
    Given Maria já tem "Base Líquida" (qty 2) no carrinho
    When ela adiciona 1 unidade de "Corretivo" (R$ 32.50)
    Then carrinho deve ter 2 tipos de produtos
    And total deve ser R$ 124.30
    
  Scenario: Remover item do carrinho
    Given Maria tem itens no carrinho
    When ela remove "Base Líquida"
    Then produto deve sair do carrinho
    And total deve ser recalculado
    
  Scenario: Visualizar carrinho vazio
    Given Maria não tem itens no carrinho
    When ela acessa GET /cart
    Then deve ver mensagem "Carrinho vazio"
    And total deve ser R$ 0.00
```

#### US003 - Finalizar Compra via WhatsApp
```gherkin
Feature: Checkout com integração WhatsApp
  Como Maria (cliente com itens no carrinho)
  Eu quero finalizar minha compra via WhatsApp
  Para que eu possa conversar diretamente com o vendedor

  Background:
    Given Maria tem itens no carrinho:
      | Produto | Quantidade | Subtotal |
      | Base Líquida | 2 | R$ 91.80 |
      | Corretivo | 1 | R$ 32.50 |
    And total do carrinho é R$ 124.30

  Scenario: Checkout bem-sucedido
    When Maria faz checkout com dados:
      | nome: Maria Silva
      | telefone: 11987654321
    Then ela deve receber um link wa.me
    And link deve conter mensagem formatada com:
      - Nome: Maria Silva
      - Telefone: 11987654321
      - 2x Base Líquida - R$ 91.80
      - 1x Corretivo - R$ 32.50
      - Total: R$ 124.30
    And seu carrinho deve ficar vazio
    
  Scenario: Tentar checkout com carrinho vazio
    Given Maria não tem itens no carrinho
    When ela tenta fazer checkout
    Then deve receber erro 400
    And mensagem "Carrinho está vazio"
    
  Scenario: Checkout sem dados obrigatórios
    When Maria tenta checkout sem informar nome
    Then deve receber erro 400
    And mensagem "Nome é obrigatório"
```

### 👨‍💼 Persona: Administrador (João)

**João, 35 anos, proprietário da loja. Precisa gerenciar o catálogo de produtos de forma eficiente.**

#### US004 - Gerenciar Catálogo
```gherkin
Feature: Gestão completa do catálogo
  Como João (administrador)
  Eu quero gerenciar produtos do catálogo
  Para que eu possa manter a loja sempre atualizada

  Background:
    Given João está logado como administrador
    And tem token de admin válido

  Scenario: Cadastrar novo produto
    When João cadastra produto com dados:
      | nome: Hidratante Facial
      | descricao: Hidratante para pele seca
      | preco: 67.90
      | categoria: unissex
      | imagem_url: https://exemplo.com/hidratante.jpg
    Then produto deve ser criado
    And deve aparecer na listagem pública
    And deve ter status ativo=true por padrão
    
  Scenario: Atualizar produto existente
    Given existe produto "Base Líquida" com ID 1
    When João atualiza preço para R$ 49.90
    Then produto deve ter novo preço
    And deve continuar aparecendo na listagem
    
  Scenario: Desativar produto
    Given existe produto ativo com ID 1
    When João marca produto como inativo
    Then produto não deve aparecer na API pública
    But deve continuar existindo no banco
    
  Scenario: Excluir produto permanentemente
    Given existe produto com ID 1
    When João exclui produto
    Then produto deve ser removido do banco
    And deve retornar 404 ao buscar por ID
```

#### US005 - Controle de Acesso
```gherkin
Feature: Segurança e controle de acesso
  Como sistema
  Eu quero controlar acesso às funcionalidades administrativas
  Para que apenas administradores possam gerenciar produtos

  Scenario: Cliente tenta acessar área admin
    Given Maria está logada como cliente
    When ela tenta acessar POST /admin/products
    Then deve receber erro 403 Forbidden
    And mensagem "Acesso negado"
    
  Scenario: Usuário não autenticado tenta área admin
    Given usuário não está logado
    When tenta acessar qualquer rota /admin/*
    Then deve receber erro 401 Unauthorized
    
  Scenario: Admin acessa área restrita
    Given João está logado como admin
    When acessa POST /admin/products
    Then deve conseguir cadastrar produto
```

## Casos de Teste Funcionais

### 🔐 Módulo: Autenticação

#### TC001 - Login com Credenciais Válidas
```javascript
Dado: Usuário existe no banco com email "teste@test.com" e senha "123456"
Quando: POST /auth/login com { email, password }
Então: 
  - Status 200
  - Retorna { message, user, token }
  - Token JWT válido
  - user.id preenchido
```

#### TC002 - Login com Email Inválido
```javascript
Dado: Email "inexistente@test.com" não existe no banco
Quando: POST /auth/login com { email, password }
Então:
  - Status 401
  - Mensagem "Credenciais inválidas"
  - Sem token retornado
```

#### TC003 - Registro de Novo Usuário
```javascript
Dado: Email "novo@test.com" não existe
Quando: POST /auth/register com { nome, email, senha, telefone }
Então:
  - Status 201
  - Usuário criado no banco
  - Senha criptografada com bcrypt
  - Tipo padrão "cliente"
```

#### TC004 - Registro com Email Duplicado
```javascript
Dado: Email "teste@test.com" já existe
Quando: POST /auth/register com mesmo email
Então:
  - Status 409
  - Mensagem "Email já cadastrado"
  - Usuário não criado
```

### 📦 Módulo: Produtos Públicos

#### TC005 - Listar Todos os Produtos Ativos
```javascript
Dado: Existem produtos ativos e inativos no banco
Quando: GET /products
Então:
  - Status 200
  - Array com apenas produtos ativo=true
  - Cada produto tem { id, nome, preco, categoria, imagem_url }
```

#### TC006 - Filtrar Produtos por Categoria
```javascript
Dado: Existem produtos de diferentes categorias
Quando: GET /products?categoria=feminino
Então:
  - Status 200
  - Apenas produtos categoria="feminino"
  - Todos devem estar ativos
```

#### TC007 - Buscar Produto por ID Existente
```javascript
Dado: Produto ID 1 existe e está ativo
Quando: GET /products/1
Então:
  - Status 200
  - Dados completos do produto
  - Inclui { id, nome, descricao, preco, categoria, imagem_url }
```

#### TC008 - Buscar Produto por ID Inexistente
```javascript
Dado: Produto ID 999 não existe
Quando: GET /products/999
Então:
  - Status 404
  - Mensagem "Produto não encontrado"
```

### 🛒 Módulo: Carrinho

#### TC009 - Adicionar Item ao Carrinho Vazio
```javascript
Dado: Usuário autenticado com carrinho vazio
E produto ID 1 existe e está ativo
Quando: POST /cart com { productId: 1, quantity: 2 }
Então:
  - Status 200
  - Item adicionado ao carrinho
  - Quantidade = 2
  - Subtotal calculado corretamente
```

#### TC010 - Adicionar Item que Já Existe no Carrinho
```javascript
Dado: Carrinho já tem produto ID 1 com quantidade 2
Quando: POST /cart com { productId: 1, quantity: 3 }
Então:
  - Status 200
  - Quantidade atualizada para 5 (2+3)
  - Subtotal recalculado
```

#### TC011 - Tentar Adicionar Produto Inativo
```javascript
Dado: Produto ID 2 existe mas está inativo
Quando: POST /cart com { productId: 2, quantity: 1 }
Então:
  - Status 400
  - Mensagem "Produto não disponível"
  - Item não adicionado
```

#### TC012 - Visualizar Carrinho com Itens
```javascript
Dado: Carrinho tem múltiplos itens
Quando: GET /cart
Então:
  - Status 200
  - Lista todos os itens
  - Cada item tem { product, quantity, subtotal }
  - Total geral calculado
```

#### TC013 - Remover Item do Carrinho
```javascript
Dado: Carrinho tem produto ID 1
Quando: DELETE /cart/1
Então:
  - Status 200
  - Item removido do carrinho
  - Total recalculado
```

### 💳 Módulo: Checkout

#### TC014 - Checkout com Dados Válidos
```javascript
Dado: Carrinho tem itens e usuário está autenticado
Quando: POST /order/checkout com { nome, telefone }
Então:
  - Status 200
  - Retorna link wa.me formatado
  - Carrinho fica vazio
  - Mensagem contém todos os dados
```

#### TC015 - Checkout com Carrinho Vazio
```javascript
Dado: Carrinho está vazio
Quando: POST /order/checkout
Então:
  - Status 400
  - Mensagem "Carrinho está vazio"
  - Nenhuma ação realizada
```

### 👨‍💼 Módulo: Administração

#### TC016 - Admin Cadastra Produto
```javascript
Dado: Usuário admin autenticado
Quando: POST /admin/products com dados válidos
Então:
  - Status 201
  - Produto criado no banco
  - Aparece na listagem pública
```

#### TC017 - Cliente Tenta Cadastrar Produto
```javascript
Dado: Usuário tipo "cliente" autenticado
Quando: POST /admin/products
Então:
  - Status 403
  - Mensagem "Acesso negado"
  - Produto não criado
```

## Cenários de Erro

### 🚨 Tratamento de Erros HTTP

| Código | Cenário | Exemplo |
|--------|---------|---------|
| **400** | Dados inválidos | Preço negativo, categoria inválida |
| **401** | Não autenticado | Token ausente ou inválido |
| **403** | Não autorizado | Cliente tentando área admin |
| **404** | Recurso não encontrado | Produto inexistente |
| **409** | Conflito | Email já cadastrado |
| **500** | Erro interno | Falha no banco de dados |

### 🧪 Testes de Erro Implementados

```javascript
describe('Tratamento de Erros', () => {
  it('Deve retornar 400 para preço inválido', async () => {
    const response = await request(app)
      .post('/admin/products')
      .set('Authorization', `Bearer ${adminToken}`)
      .send({ nome: 'Teste', preco: -10 })
    
    expect(response.status).to.equal(400)
    expect(response.body.message).to.include('Preço deve ser positivo')
  })
  
  it('Deve retornar 401 para token inválido', async () => {
    const response = await request(app)
      .get('/cart')
      .set('Authorization', 'Bearer token_invalido')
    
    expect(response.status).to.equal(401)
  })
})
```

## Critérios de Aceitação

### ✅ Definição de Pronto (DoD)

Para que uma funcionalidade seja considerada **pronta**, deve atender:

#### Desenvolvimento
- [ ] Código implementado seguindo padrões do projeto
- [ ] Validações de entrada implementadas
- [ ] Tratamento de erros adequado
- [ ] Status codes HTTP corretos

#### Qualidade
- [ ] Todos os testes automatizados passando
- [ ] Cobertura de código ≥ 90%
- [ ] Code review aprovado
- [ ] Sem bugs críticos

#### Documentação
- [ ] Swagger atualizado
- [ ] README atualizado se necessário
- [ ] Casos de teste documentados

#### Teste
- [ ] Happy path testado
- [ ] Cenários de erro cobertos
- [ ] Testes de integração passando
- [ ] Validação manual no Postman

### 🎯 Critérios Específicos por Funcionalidade

#### Produtos
- [ ] CRUD completo (Create, Read, Update, Delete)
- [ ] Filtros funcionando (categoria)
- [ ] Validação de produtos ativos
- [ ] Controle de acesso admin

#### Carrinho
- [ ] Operações CRUD com autenticação
- [ ] Cálculo automático de totais
- [ ] Validação de produtos válidos
- [ ] Persistência no banco

#### Checkout
- [ ] Validação de carrinho não vazio
- [ ] Dados obrigatórios validados
- [ ] Link WhatsApp formatado corretamente
- [ ] Limpeza do carrinho após sucesso

#### Autenticação
- [ ] JWT gerado e validado
- [ ] Senhas criptografadas
- [ ] Controle de tipos de usuário
- [ ] Tratamento de tokens expirados

---

## 🔗 Páginas Relacionadas

- **[Estratégias de Teste](Estrategias-de-Teste)** - Metodologias e abordagens
- **[Bugs Encontrados](Bugs-Encontrados)** - Problemas identificados
- **[Melhorias Propostas](Melhorias-Propostas)** - Evoluções planejadas
- **[Análise Root Cause](Analise-Root-Cause)** - Investigação de problemas

---

<div align="center">

**🎯 Objetivo**: Garantir qualidade através de testes abrangentes e bem documentados

**📋 Método**: User Stories → Regras de Negócio → Casos de Teste → Automação

</div>