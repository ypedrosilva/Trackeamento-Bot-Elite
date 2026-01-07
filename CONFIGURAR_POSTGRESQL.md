# 🗄️ Como Configurar PostgreSQL no Railway

## 📋 Passo a Passo Completo

### 1️⃣ Adicionar PostgreSQL no Railway

1. No seu projeto no Railway, clique no botão **"+"** (New)
2. Selecione **"Database"** → **"Add PostgreSQL"**
3. O Railway criará automaticamente um serviço PostgreSQL
4. Aguarde alguns segundos até o banco estar pronto

### 2️⃣ Obter a URL de Conexão (DATABASE_URL)

1. Clique no serviço **PostgreSQL** que você acabou de criar
2. Vá na aba **"Variables"**
3. Procure pela variável **`DATABASE_URL`**
4. **Copie o valor completo** (algo como: `postgresql://user:pass@host:port/dbname`)

### 3️⃣ Adicionar DATABASE_URL nos Serviços

Agora você precisa adicionar a variável `DATABASE_URL` em **AMBOS** os serviços:

#### No Serviço WEB:
1. Clique no serviço **web**
2. Vá em **"Variables"**
3. Clique em **"New Variable"**
4. Nome: `DATABASE_URL`
5. Valor: Cole a URL que você copiou do PostgreSQL
6. Salve

#### No Serviço WORKER:
1. Clique no serviço **worker** (bot)
2. Vá em **"Variables"**
3. Clique em **"New Variable"**
4. Nome: `DATABASE_URL`
5. Valor: Cole a **MESMA** URL do PostgreSQL
6. Salve

### 4️⃣ Verificar Variáveis Existentes

Certifique-se de que você tem estas variáveis configuradas:

#### Serviço WEB:
- ✅ `BOT_USERNAME` = `notorioussilvamines1bot`
- ✅ `DATABASE_URL` = (URL do PostgreSQL)

#### Serviço WORKER:
- ✅ `BOT_TOKEN` = `8122427446:AAHMu4zIMrXdQecFAzJcq3sTmwNZM7Wv9f4`
- ✅ `DATABASE_URL` = (URL do PostgreSQL)

### 5️⃣ Fazer Deploy

1. Faça commit e push das alterações:
   ```bash
   git add .
   git commit -m "Migração para PostgreSQL"
   git push
   ```

2. O Railway fará rebuild automático dos serviços

3. Verifique os logs:
   - Serviço WEB: deve mostrar "Banco de dados inicializado com sucesso"
   - Serviço WORKER: deve mostrar "Banco de dados inicializado"

## ✅ Checklist

- [ ] PostgreSQL criado no Railway
- [ ] `DATABASE_URL` copiada do serviço PostgreSQL
- [ ] `DATABASE_URL` adicionada no serviço WEB
- [ ] `DATABASE_URL` adicionada no serviço WORKER
- [ ] `BOT_USERNAME` configurado no serviço WEB
- [ ] `BOT_TOKEN` configurado no serviço WORKER
- [ ] Código commitado e pushed
- [ ] Logs verificados (sem erros de conexão)

## 🧪 Testar

1. Acesse: `https://SUA_URL.up.railway.app/?fbclid=test123&fbb=test456`
2. Você será redirecionado para o Telegram
3. Envie `/start` no bot
4. Use `/dados` para ver os dados capturados
5. Use `/link` para ver o link de afiliado

## 🐛 Problemas Comuns

### Erro: "DATABASE_URL não configurado"
- Verifique se adicionou a variável nos dois serviços
- Verifique se o valor está correto (copie exatamente do PostgreSQL)

### Erro: "connection refused" ou "could not connect"
- Verifique se o serviço PostgreSQL está rodando
- Verifique se a URL está correta
- Aguarde alguns segundos após criar o PostgreSQL

### Tabelas não criadas
- Verifique os logs do serviço WEB
- Deve aparecer "Banco de dados inicializado com sucesso"
- Se não aparecer, verifique a conexão

## 📊 Estrutura do Banco

O sistema cria automaticamente 2 tabelas:

1. **clicks** - Armazena dados dos cliques (temporário)
2. **users** - Armazena dados dos usuários (permanente)

Você pode visualizar os dados no Railway:
- Clique no serviço PostgreSQL
- Vá em **"Data"** ou **"Query"** para ver os dados

## 🎉 Pronto!

Agora os dois serviços compartilham o mesmo banco de dados PostgreSQL e tudo funciona perfeitamente!

