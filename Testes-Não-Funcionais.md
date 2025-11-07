# 🚀 Testes Não Funcionais

## 📋 Índice
- [Sobre Testes Não Funcionais](#-sobre)
- [Testes Implementados](#-testes-implementados)
- [Como Executar](#-como-executar)
- [Ideias de Novos Testes](#-ideias-de-novos-testes)
- [Ferramentas Recomendadas](#%EF%B8%8F-ferramentas-recomendadas)
- [Métricas Importantes](#-métricas-importantes)
- [Roadmap de Testes](#-roadmap-de-testes)
- [Contribuindo](#-contribuindo)
- [Recursos Adicionais](#-recursos-adicionais)

---

## 📖 Sobre

Testes não funcionais validam aspectos como **performance**, **segurança**, **carga** e **confiabilidade** da API, garantindo que o sistema atenda aos requisitos de qualidade além da funcionalidade básica.

---

## ✅ Testes Implementados

### 1. Teste de Performance - Login (K6)

**Arquivo:** `k6/login.test.js`

**Objetivo:** Validar a performance do endpoint de autenticação sob carga.

**Cenários Testados:**
- ✅ Login com credenciais válidas
- ✅ Resposta em tempo aceitável
- ✅ Status code 200
- ✅ Retorno do token JWT

**Métricas Coletadas:**
- Tempo de resposta (p95, p99)
- Taxa de requisições por segundo
- Taxa de erro
- Duração total do teste

---

## 🏃 Como Executar

### Pré-requisitos
```bash
# Instalar K6
# Windows (via Chocolatey)
choco install k6

# macOS (via Homebrew)
brew install k6

# Linux
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys C5AD17C747E3415A3642D57D77C6C491D6AC1D69
echo "deb https://dl.k6.io/deb stable main" | sudo tee /etc/apt/sources.list.d/k6.list
sudo apt-get update
sudo apt-get install k6
```

### Executar Testes

```bash
# Certifique-se de que a API está rodando
npm run dev

# Execute o teste de login
k6 run k6/login.test.js

# Executar com relatório HTML (se tiver extensão)
k6 run --out html=report.html k6/login.test.js
```

---

## 💡 Ideias de Novos Testes Não Funcionais

### 🔥 Testes de Carga e Performance

#### 1. **Teste de Stress - Cadastro de Produtos**
```javascript
// k6/stress-cadastro-produtos.test.js
```
**Objetivo:** Identificar o ponto de quebra do sistema ao cadastrar produtos em massa.
- Aumentar carga gradualmente (10 → 100 → 500 VUs)
- Medir degradação de performance
- Identificar limite de throughput

#### 2. **Teste de Spike - Busca de Produtos**
```javascript
// k6/spike-busca-produtos.test.js
```
**Objetivo:** Validar comportamento com pico repentino de tráfego.
- Simular Black Friday / promoções
- 1000 VUs simultâneos por 30s
- Verificar recuperação do sistema

#### 3. **Teste de Soak (Resistência)**
```javascript
// k6/soak-api-completa.test.js
```
**Objetivo:** Identificar memory leaks e degradação ao longo do tempo.
- Carga moderada (50 VUs) por 4-6 horas
- Monitorar uso de memória
- Verificar estabilidade prolongada

#### 4. **Teste de Carga - Carrinho de Compras**
```javascript
// k6/load-carrinho.test.js
```
**Objetivo:** Validar fluxo completo de compra sob carga.
- Adicionar itens ao carrinho
- Atualizar quantidades
- Finalizar checkout
- 100 VUs por 5 minutos

---

### 🔒 Testes de Segurança

#### 5. **Teste de Rate Limiting**
```javascript
// k6/security-rate-limit.test.js
```
**Objetivo:** Validar proteção contra ataques de força bruta.
- Múltiplas requisições de login
- Verificar bloqueio após X tentativas
- Validar headers de rate limit

#### 6. **Teste de SQL Injection**
```javascript
// k6/security-sql-injection.test.js
```
**Objetivo:** Validar sanitização de inputs.
- Tentar injeções SQL em parâmetros
- Verificar retorno 400 ou sanitização
- Testar campos de busca, login, cadastro

#### 7. **Teste de Autorização**
```javascript
// k6/security-authorization.test.js
```
**Objetivo:** Validar controle de acesso.
- Usuário comum tentando rota admin
- Token expirado/inválido
- Manipulação de IDs de outros usuários

---

### ⚡ Testes de Resiliência

#### 8. **Teste de Timeout**
```javascript
// k6/resilience-timeout.test.js
```
**Objetivo:** Validar comportamento com operações lentas.
- Simular queries pesadas
- Verificar timeout configurado
- Validar mensagens de erro

#### 9. **Teste de Recuperação de Falha**
```javascript
// k6/resilience-recovery.test.js
```
**Objetivo:** Validar recuperação após indisponibilidade.
- Derrubar banco de dados
- Validar mensagens de erro
- Verificar reconexão automática

---

### 📊 Testes de Escalabilidade

#### 10. **Teste de Concorrência - Checkout**
```javascript
// k6/concurrency-checkout.test.js
```
**Objetivo:** Validar race conditions em operações críticas.
- Múltiplos usuários comprando último item
- Validar controle de estoque
- Verificar integridade de dados

#### 11. **Teste de Volume - Dados Massivos**
```javascript
// k6/volume-bulk-operations.test.js
```
**Objetivo:** Validar performance com grandes volumes.
- Buscar com filtros em 10k+ produtos
- Paginação eficiente
- Tempo de resposta aceitável

---

## 🛠️ Ferramentas Recomendadas

### Performance Testing
- **K6** - Ferramenta atual (✅ implementada)
- **Artillery** - Alternativa com foco em CI/CD
- **JMeter** - Solução enterprise completa
- **Locust** - Python-based, altamente customizável

### Security Testing
- **OWASP ZAP** - Scanner de vulnerabilidades
- **Burp Suite** - Proxy para análise de segurança
- **SQLMap** - Detecção de SQL injection
- **Postman** - Collection de testes de segurança

### Monitoring
- **Grafana + Prometheus** - Métricas em tempo real
- **New Relic** - APM completo
- **DataDog** - Observabilidade full-stack

---

## 📈 Métricas Importantes

### Performance
- **Tempo de Resposta:** p50 < 200ms, p95 < 500ms, p99 < 1s
- **Throughput:** > 100 req/s
- **Taxa de Erro:** < 1%

### Availability
- **Uptime:** > 99.9%
- **MTTR:** < 5 minutos
- **MTBF:** > 720 horas

### Segurança
- **Zero** vulnerabilidades críticas
- **Rate Limit:** 100 req/min por IP
- **Token Expiration:** 1 dia (configurável)

---

## 🎯 Roadmap de Testes

### Fase 1 - Fundamentos (✅ Completo)
- [x] Teste de performance básico (Login)

### Fase 2 - Expansão (📋 Planejado)
- [ ] Teste de carga (Carrinho)
- [ ] Teste de stress (Produtos)
- [ ] Teste de spike (Busca)

### Fase 3 - Segurança (🔜 Futuro)
- [ ] Rate limiting
- [ ] SQL injection
- [ ] Autorização

### Fase 4 - Resiliência (🔮 Visão)
- [ ] Timeout
- [ ] Recuperação de falha
- [ ] Concorrência

---

## 🤝 Contribuindo

Quer adicionar novos testes? Siga estas diretrizes:

1. **Crie arquivo** em `k6/nome-teste.test.js`
2. **Documente cenário** e métricas esperadas
3. **Adicione ao README** na seção apropriada
4. **Teste localmente** antes de commitar
5. **Abra PR** com descrição detalhada

---

## 📚 Recursos Adicionais

- [Documentação K6](https://k6.io/docs/)
- [Melhores Práticas de Performance Testing](https://k6.io/docs/testing-guides/test-types/)
- [OWASP Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [12 Factor App](https://12factor.net/)

---

**Última atualização:** Novembro 2025  
**Mantido por:** Time de QA
