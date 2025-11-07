# 🗄️ Configuração do Ambiente MySQL

Este guia ajuda você a preparar o MySQL para rodar a API de Cosméticos localmente (Windows) e em ambientes de CI/CD.

## 📦 Pré‑requisitos

- Node.js 18+ (projeto usa 22.x no CI)
- MySQL 8.0 (Workbench opcional)
- Git e Docker (opcional, alternativa simples)

## 🔐 Variáveis de ambiente (.env)

Crie/valide seu arquivo `.env` na raiz do projeto:

```ini
# App
BASE_URL=http://localhost:3333
PORT=3333

# Banco
DB_HOST=127.0.0.1
DB_PORT=3306
DB_USER=root
DB_PASSWORD=root
DB_NAME=cosmeticos_db

# Auth
JWT_SECRET="troque_este_segredo_em_producao"
JWT_EXPIRES_IN=1d

# Checkout (exemplo)
SELLER_WHATSAPP=5521999998888
```

> Use 127.0.0.1 em vez de localhost para evitar resoluções IPv6 que podem causar ECONNREFUSED em alguns ambientes.

---

## 🛠️ Opção A: MySQL Local (Windows)

1) Instale o MySQL 8.0 (Community Server) e Workbench (opcional)
- https://dev.mysql.com/downloads/mysql/

2) Verifique o serviço MySQL

```powershell
# PowerShell: lista serviços que contenham 'MySQL'
Get-Service | Where-Object {$_.Name -like '*MySQL*'}
# Inicie se necessário
Start-Service -Name 'MySQL80'
```

3) Teste a conexão

```powershell
mysql -h 127.0.0.1 -u root -proot -e "SELECT VERSION();"
```

4) Crie o banco (se ainda não existir)

```powershell
mysql -h 127.0.0.1 -u root -proot -e "CREATE DATABASE IF NOT EXISTS cosmeticos_db;"
```

---

## 🐳 Opção B: MySQL via Docker (recomendado para isolamento)

```powershell
# Puxa e sobe MySQL 8.0 com senha root e banco criado
docker run --name mysql-cosmeticos -e MYSQL_ROOT_PASSWORD=root -e MYSQL_DATABASE=cosmeticos_db -p 3306:3306 -d mysql:8.0

# Aguarde ~10-20s até ficar pronto
```

Logs:
```powershell
docker logs -f mysql-cosmeticos
```

Derrubar/Subir:
```powershell
docker stop mysql-cosmeticos; docker start mysql-cosmeticos
```

Remover tudo:
```powershell
docker rm -f mysql-cosmeticos
```

---

## 📜 Preparar o banco com script (schemas + seeds)

O projeto inclui um script que cria tabelas e popula dados básicos (produtos e usuários):

```powershell
# Na raiz do projeto
node scripts/setup-db.js
```

O script cria:
- Tabelas: users, products, carts, cart_items
- Seeds:
  - Admin: `admin@email.com` / senha `123456`
  - User:  `user@email.com`  / senha `123456`
  - Catálogo inicial de produtos (masculino, feminino, unissex)

> Se você alterou senhas, atualize os hashes no script ou rode um UPDATE com hash gerado via bcrypt.

---

## 🔎 Verificação rápida

```powershell
# Listar bancos
mysql -h 127.0.0.1 -u root -proot -e "SHOW DATABASES;"

# Ver tabelas e contagens
mysql -h 127.0.0.1 -u root -proot -e "USE cosmeticos_db; SHOW TABLES; SELECT COUNT(*) AS users FROM users; SELECT COUNT(*) AS products FROM products;"

# Ver usuários seed
mysql -h 127.0.0.1 -u root -proot -e "USE cosmeticos_db; SELECT id, email, LEFT(password_hash, 20) AS hash_preview FROM users;"
```

---

## 🔐 Atualizar senha do admin (opcional)

1) Gere um hash para "123456" (exemplo):
```powershell
node -e "const bcrypt=require('bcrypt'); bcrypt.hash('123456',10).then(h=>console.log(h))"
```

2) Atualize no MySQL:
```powershell
mysql -h 127.0.0.1 -u root -proot -e "USE cosmeticos_db; UPDATE users SET password_hash='COLE_O_HASH_AQUI' WHERE email='admin@email.com';"
```

---

## 🔁 Reset do banco

Opção 1: derrubar e recriar somente dados
```powershell
mysql -h 127.0.0.1 -u root -proot -e "DROP DATABASE IF EXISTS cosmeticos_db; CREATE DATABASE cosmeticos_db;"
node scripts/setup-db.js
```

Opção 2: truncar tabelas (mantém schema)
```sql
USE cosmeticos_db;
SET FOREIGN_KEY_CHECKS=0;
TRUNCATE TABLE cart_items;
TRUNCATE TABLE carts;
TRUNCATE TABLE products;
TRUNCATE TABLE users;
SET FOREIGN_KEY_CHECKS=1;
```

---

## 🧪 Integração com a API e testes

- A API usa `src/config/db.js` para ler as variáveis do `.env` e conectar no MySQL.
- Os testes (Mocha/Chai/Supertest) e pipelines usam as mesmas variáveis.
- Para performance (K6), rode a API (`npm run dev`) e depois `k6 run k6/login.test.js`.

Se a API não conectar:
- Confirme `DB_HOST=127.0.0.1` e `DB_PORT=3306`
- Verifique usuário/senha e se o serviço MySQL está rodando
- Veja logs da API e do MySQL (Docker ou serviço do Windows)

---

## 🪤 Troubleshooting

- `ER_ACCESS_DENIED_ERROR` → credenciais incorretas; teste no CLI com o mesmo usuário/senha
- `ECONNREFUSED` → MySQL não iniciou ou porta ocupada; use 127.0.0.1; aguarde container subir
- `Unknown database 'cosmeticos_db'` → rode `node scripts/setup-db.js` ou crie o DB manualmente
- `mysql: comando não reconhecido` → adicione MySQL ao PATH ou use Workbench
- Hash não bate ao logar → gere novo hash via bcrypt e faça UPDATE em `users`

---

## 🛡️ Notas de segurança

- Não commit secrets reais; use GitHub Secrets no CI/CD
- Privilégios mínimos em produção (evitar `root`)
- Rotacione senhas periodicamente
- Restrinja acessos (firewall, redes privadas)

---

## ⚙️ CI/CD (referência)

O workflow em `.github/workflows/ci.yml` sobe MySQL no runner, exporta variáveis e executa:
- Setup do banco (schema + seeds)
- Startup da API e health check
- Testes automatizados

Se você alterar nomes/credenciais, mantenha o CI em sincronia.

---

## 📚 Recursos

- MySQL Docs: https://dev.mysql.com/doc/
- K6 Docs: https://k6.io/docs/
- Bcrypt: https://github.com/kelektiv/node.bcrypt.js/

---

> Última atualização: Nov/2025 · Mantenedor: QA
