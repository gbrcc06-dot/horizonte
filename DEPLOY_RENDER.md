# Guia de Deploy no Render.com

## Preparação

### 1. Prepare seu repositório GitHub

Certifique-se de que seu código está em um repositório GitHub público ou privado:

```bash
git init
git add .
git commit -m "Initial commit - HORIZONTE app"
git remote add origin https://github.com/seu-usuario/seu-repo.git
git branch -M main
git push -u origin main
```

### 2. Crie uma conta no Render.com

1. Vá para [render.com](https://render.com)
2. Clique em "Sign up"
3. Conecte sua conta GitHub

## Deploy Automático

### Passo 1: Criar novo Blueprint
1. No painel do Render, clique em **"New +"** → **"Blueprint"**
2. Conecte seu repositório GitHub
3. Selecione o branch `main`
4. O Render vai detectar automaticamente o arquivo `render.yaml`

### Passo 2: Revisar Configuração
- **Service Name**: `horizonte-sorvete-acai` (pode mudar)
- **Environment**: Node
- **Build Command**: `npm install && npm run build && npm run db:push`
- **Start Command**: `npm start`
- **Plano**: Free (ou pago se quiser mais)

### Passo 3: Deploy
1. Clique em **"Deploy"**
2. Aguarde a compilação (2-5 minutos)
3. O Render vai criar automaticamente:
   - Banco de dados PostgreSQL
   - Servidor Node.js
   - URL pública (ex: `seu-app.onrender.com`)

## Após o Deploy

### Verificar Status
- Vá para o dashboard do Render
- Clique no serviço
- Verifique os logs em "Logs"

### Configurar Domínio Customizado
1. No dashboard, vá para "Settings"
2. Clique em "Custom Domain"
3. Adicione seu domínio
4. Configure os DNS records conforme instruído

### Atualizar WhatsApp ou Configurações
1. Vá ao admin panel da sua app (`seu-app.onrender.com/admin`)
2. Faça login com sua conta do Replit Auth
3. Edite as configurações normalmente

## Importante ⚠️

- **Plano Free**: A app pode "dormir" após 15 minutos de inatividade (acordará lentamente ao receber requisição)
- **Banco de dados**: Será criado automaticamente (máximo 1GB no plano free)
- **Variáveis de Ambiente**: O `DATABASE_URL` é criado automaticamente
- **Replit Auth**: Continua funcionando normalmente na produção

## Troubleshooting

### Build falha com erro de banco de dados
- Isso é normal no primeiro deploy
- O Render tenta rodar `db:push` automaticamente
- Se falhar, pode precisar:
  1. Ir para o painel do Render
  2. Clicar em "Environment"
  3. Adicionar manualmente `DATABASE_URL` se necessário

### App não inicia
- Verifique os logs em "Logs" no painel Render
- Certifique-se de que o `build` está gerando `dist/index.js` corretamente

### Banco de dados não conecta
- Aguarde alguns minutos (PostgreSQL pode levar um tempo para subir)
- Tente fazer redeploy: "Deployments" → "Deploy"

## Script Rápido de Push

Para atualizar seu app com mudanças novas:

```bash
git add .
git commit -m "Update: suas mudanças"
git push origin main
```

O Render vai redeploy automaticamente! 🚀

---

**Pronto!** Sua app estará ao vivo em poucos minutos! 💜
