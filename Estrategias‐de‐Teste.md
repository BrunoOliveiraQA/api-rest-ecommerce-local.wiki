# 🧪 Estratégias de Teste

## 📋 Índice
- [Abordagem Geral](#abordagem-geral)
- [Tipos de Teste](#tipos-de-teste)
- [Estratégia por Camada](#estratégia-por-camada)
- [Ferramentas Utilizadas](#ferramentas-utilizadas)
- [Cenários de Teste](#cenários-de-teste)

## Abordagem Geral

### 🎯 Filosofia de Teste

Este projeto adota uma abordagem **Test-First** com foco em:

1. **Cobertura Completa**: Todos os endpoints e cenários críticos
2. **Automação Total**: 100% dos testes funcionais automatizados
3. **Feedback Rápido**: Execução rápida para CI/CD
4. **Documentação Viva**: Testes como documentação da API

### 📊 Pirâmide de Testes

```
     /\
    /  \  E2E (Manual/Futuros)
   /____\
  /      \  Integration Tests
 /________\
/          \  Unit Tests (Futuros)
\__________/
```

**Foco Atual**: Integration Tests (API Testing)

## Tipos de Teste

### ✅ Implementados

#### 1. **Testes de API (Integration)**
- **Escopo**: Todos os endpoints REST
- **Foco**: Request/Response, Status Codes, Validações
- **Cobertura**: 95%+ dos cenários

#### 2. **Testes de Autenticação**
- **Escopo**: JWT, Login, Registro
- **Cenários**: Tokens válidos/inválidos, expiração
- **Segurança**: Acesso não autorizado

#### 3. **Testes de Autorização**
- **Escopo**: Controle de acesso (admin vs user)
- **Cenários**: Permissions, role-based access
- **Cobertura**: Todas as rotas protegidas

#### 4. **Testes de Validação**
- **Escopo**: Entrada de dados, business rules
- **Cenários**: Campos obrigatórios, tipos, formatos
- **Edge Cases**: Valores limite, dados inválidos

### 🔄 Planejados

#### 1. **Testes de Performance (K6)**
- Load Testing
- Stress Testing
- Volume Testing
- Endurance Testing

#### 2. **Testes de Segurança**
- SQL Injection
- XSS Prevention
- Authentication Bypass
- Rate Limiting

## Estratégia por Camada

### 🔐 Camada de Autenticação

```javascript
// Estratégia de Teste
describe('Autenticação', () => {
  // ✅ Cenários de Sucesso
  - Login válido retorna JWT
  - Registro com dados corretos
  
  // ❌ Cenários de Erro
  - Credenciais inválidas
  - Campos obrigatórios ausentes
  - Email já cadastrado
  
  // 🔒 Cenários de Segurança
  - Token expirado
  - Token malformado
  - Acesso sem token
})
```

### 📦 Camada de Produtos

```javascript
// Estratégia de Teste
describe('Produtos', () => {
  // 👥 Acesso Público
  - Listar produtos (todos/categoria)
  - Buscar produto por ID
  - Validar estrutura de dados
  
  // 🔐 Acesso Admin
  - CRUD completo
  - Validações de dados
  - Controle de acesso
})
```

### 🛒 Camada de Carrinho

```javascript
// Estratégia de Teste
describe('Carrinho', () => {
  // ✅ Funcionalidades
  - Adicionar/remover itens
  - Calcular total
  - Persistência por usuário
  
  // 🔍 Validações
  - Produto inexistente
  - Quantidade inválida
  - Carrinho vazio
})
```

## Ferramentas Utilizadas

### 🛠️ Stack de Testes

| Ferramenta | Uso | Justificativa |
|------------|-----|---------------|
| **Mocha** | Test Runner | Framework maduro e flexível |
| **Chai** | Assertions | Sintaxe expressiva (BDD) |
| **Supertest** | HTTP Testing | Integração perfeita com Express |
| **Mochawesome** | Reports | Relatórios HTML profissionais |

### 📁 Estrutura de Arquivos

```
test/
├── admin/           # Testes de funcionalidades admin
├── autenticacao/    # Testes de login/registro
├── carrinho/        # Testes de carrinho
├── pedido/          # Testes de checkout
├── produtos/        # Testes de catálogo
├── fixtures/        # Dados de teste
└── helpers/         # Utilitários reutilizáveis
```

## Cenários de Teste

### 🎭 Classificação de Cenários

#### **Happy Path (Caminho Feliz)**
```gherkin
Cenário: Usuário faz login com credenciais válidas
  Dado que tenho credenciais válidas
  Quando faço login
  Então recebo um token JWT válido
  E o status é 200
```

#### **Sad Path (Caminho Triste)**
```gherkin
Cenário: Login com senha incorreta
  Dado que tenho email válido
  Mas senha incorreta
  Quando tento fazer login
  Então recebo erro de credenciais inválidas
  E o status é 401
```

#### **Edge Cases (Casos Extremos)**
```gherkin
Cenário: Token expirado
  Dado que tenho um token expirado
  Quando acesso rota protegida
  Então recebo erro de token expirado
  E o status é 401
```

### 📊 Matriz de Cobertura

| Endpoint | Happy Path | Error Cases | Edge Cases | Auth | Admin |
|----------|------------|-------------|------------|------|-------|
| `POST /auth/login` | ✅ | ✅ | ✅ | ✅ | ❌ |
| `POST /auth/register` | ✅ | ✅ | ✅ | ❌ | ❌ |
| `GET /products` | ✅ | ✅ | ✅ | ❌ | ❌ |
| `GET /products/:id` | ✅ | ✅ | ✅ | ❌ | ❌ |
| `POST /admin/products` | ✅ | ✅ | ✅ | ✅ | ✅ |
| `PUT /admin/products/:id` | ✅ | ✅ | ✅ | ✅ | ✅ |
| `DELETE /admin/products/:id` | ✅ | ✅ | ✅ | ✅ | ✅ |
| `POST /cart/add` | ✅ | ✅ | ✅ | ✅ | ❌ |
| `GET /cart` | ✅ | ✅ | ✅ | ✅ | ❌ |
| `DELETE /cart/remove/:id` | ✅ | ✅ | ✅ | ✅ | ❌ |
| `POST /order/checkout` | ✅ | ✅ | ✅ | ✅ | ❌ |

## Data-Driven Testing

### 🗂️ Fixtures (Dados de Teste)

```javascript
// loginBase.js
module.exports = {
  email: "joao.silva@email.com",
  senha: "123456"
}

// registerBase.json
{
  "nome": "João Silva",
  "email": "joao.silva@email.com", 
  "senha": "123456",
  "whatsapp": "11999999999"
}

// produtoBase.json
{
  "productId": 1,
  "quantidade": 2
}
```

### 🔄 Test Data Management

1. **Isolamento**: Cada teste cria seus próprios dados
2. **Cleanup**: BeforeEach reseta estado quando necessário
3. **Realismo**: Dados simulam cenários reais
4. **Variação**: Diferentes datasets para diferentes cenários

## Patterns e Boas Práticas

### 🏗️ Page Object Pattern (Adaptado)

```javascript
// helpers/produtoHelper.js
const ProdutoHelper = {
  async listarProdutos() {
    return await request(BASE_URL).get('/products')
  },
  
  async buscarPorId(id) {
    return await request(BASE_URL).get(`/products/${id}`)
  }
}
```

### 🔧 Builder Pattern

```javascript
// Para construir dados de teste complexos
class ProdutoBuilder {
  constructor() {
    this.produto = { ...produtoBase }
  }
  
  comNome(nome) {
    this.produto.nome = nome
    return this
  }
  
  comPreco(preco) {
    this.produto.preco = preco
    return this
  }
  
  build() {
    return this.produto
  }
}
```

## Métricas e KPIs

### 📊 Métricas de Qualidade

- **Cobertura de Código**: 95%+
- **Cenários Cobertos**: 47 casos de teste
- **Automação**: 100% dos testes funcionais
- **Bugs Encontrados**: 12 identificados
- **Tempo de Execução**: ~8.5 segundos

### 🎯 Objetivos de Qualidade

- **Zero Regressão**: Todos os testes devem passar
- **Feedback Rápido**: < 10 segundos execução
- **Alta Cobertura**: > 90% cenários críticos
- **Baixa Manutenção**: Testes estáveis e confiáveis

---

## 🔗 Páginas Relacionadas

- **[Casos de Teste](Casos-de-Teste)** - Documentação detalhada dos cenários
- **[Bugs Encontrados](Bugs-Encontrados)** - Lista de bugs identificados
- **[Helpers e Utilitários](Helpers-e-Utilitarios)** - Documentação dos helpers
- **[Testes Não-Funcionais](Testes-Nao-Funcionais)** - Performance e segurança

---

<div align="center">

**🎯 Objetivo**: Garantir qualidade através de testes abrangentes e automatizados

**📝 Próximos Passos**: Implementar testes de performance com K6

</div>