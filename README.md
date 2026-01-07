# Telegram Bot - Funil Full Track

Bot do Telegram que captura dados de usuários vindos do Facebook Ads/Instagram e gera links de afiliado com parâmetros de rastreamento.

**Tudo roda no Railway com PostgreSQL!** 🚀

## 🚀 Funcionalidades

- ✅ Captura dados do usuário (fbclid, useragent, ip, fbb)
- ✅ Armazena dados em PostgreSQL (compartilhado entre serviços)
- ✅ Gera links de afiliado com parâmetros sub1-sub5
- ✅ Comandos: `/start`, `/link`, `/dados`
- ✅ Servidor web integrado que redireciona direto para o bot

## 📋 Pré-requisitos

- Conta no [Railway](https://railway.app)
- Token do Bot do Telegram (obtenha em [@BotFather](https://t.me/BotFather))
- Conta no GitHub

## 🚢 Deploy no Railway

### 1. Criar Bot no Telegram

1. Acesse [@BotFather](https://t.me/BotFather)
2. Envie `/newbot`
3. Escolha nome e username
4. Copie o **token** e **username**

### 2. Subir Código no GitHub

```bash
git init
git add .
git commit -m "Initial commit"
git remote add origin <seu-repositorio>
git push -u origin main
```

### 3. Deploy no Railway

1. Acesse [railway.app](https://railway.app)
2. **New Project** → **Deploy from GitHub repo**
3. Selecione seu repositório
4. Railway criará 2 serviços automaticamente (web e worker)

### 4. Adicionar PostgreSQL

1. No Railway, clique em **"+"** → **"Database"** → **"Add PostgreSQL"**
2. Aguarde o banco ser criado
3. Clique no serviço PostgreSQL → **Variables**
4. Copie o valor de **`DATABASE_URL`**

### 5. Configurar Variáveis

#### Serviço WEB:
- `BOT_USERNAME` = `notorioussilvamines1bot` (ou seu username)
- `DATABASE_URL` = (URL copiada do PostgreSQL)

#### Serviço WORKER:
- `BOT_TOKEN` = (token do bot)
- `DATABASE_URL` = (mesma URL do PostgreSQL)

### 6. Obter URL do Servidor

1. Clique no serviço **web**
2. **Settings** → **Generate Domain**
3. Copie a URL gerada

### 7. Configurar Facebook Ads

No Facebook Ads Manager, use:
```
https://SUA_URL.up.railway.app/?fbclid={fbclid}&fbb={fbb}
```

## 📖 Instruções Detalhadas

Para instruções completas sobre PostgreSQL, veja: **`CONFIGURAR_POSTGRESQL.md`**

## 🧪 Testar

1. Acesse: `https://SUA_URL.up.railway.app/?fbclid=test123&fbb=test456`
2. Você será redirecionado para o Telegram
3. Envie `/start` no bot
4. Use `/dados` para ver os dados capturados
5. Use `/link` para ver o link de afiliado

## 📱 Comandos do Bot

- `/start` - Inicia o bot e gera o link de afiliado
- `/link` - Gera um novo link de afiliado
- `/dados` - Mostra todos os dados salvos

## 🔗 Estrutura do Link de Afiliado

```
https://1wtjjp.com/?p=hgjy&sub1={fbclid}&sub2={useragent}&sub3={ip}&sub4={fbb}&sub5={user_id}
```

## 📝 Variáveis de Ambiente

### Serviço WEB:
- `BOT_USERNAME` (obrigatório) - Username do bot
- `DATABASE_URL` (obrigatório) - URL do PostgreSQL

### Serviço WORKER:
- `BOT_TOKEN` (obrigatório) - Token do bot
- `DATABASE_URL` (obrigatório) - URL do PostgreSQL

## 🔒 Segurança

- Nunca compartilhe seu `BOT_TOKEN` ou `DATABASE_URL`
- Use variáveis de ambiente no Railway
- O `.gitignore` já está configurado

## 🐛 Troubleshooting

### Bot não responde
- Verifique se o serviço **worker** está rodando
- Verifique se `BOT_TOKEN` está correto
- Veja os logs no Railway

### Redirecionamento não funciona
- Verifique se o serviço **web** está rodando
- Verifique se `BOT_USERNAME` está correto
- Teste a URL diretamente no navegador

### Erro de banco de dados
- Verifique se o PostgreSQL está rodando
- Verifique se `DATABASE_URL` está configurado nos dois serviços
- Veja os logs para mais detalhes

## 📄 Licença

Este projeto é de código aberto e está disponível para uso pessoal e comercial.
