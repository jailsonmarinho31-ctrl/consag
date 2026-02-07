# 🙏 Sistema de Agendamento de Consagração

**Assembleia de Deus — Jardim Tarumã**

Festividade Círculo de Oração e Aniversário do Templo  
23 a 26 de Abril de 2026

## 🚀 Deploy na Vercel

### Opção 1: Deploy via Interface Web (Mais Fácil)

1. Acesse [vercel.com](https://vercel.com) e faça login
2. Clique em **"Add New..."** → **"Project"**
3. Selecione **"Import Third-Party Git Repository"** ou arraste a pasta
4. Ou use: **"Deploy"** → faça upload do ZIP
5. A Vercel detecta automaticamente o Vite
6. Clique em **"Deploy"** e aguarde!

### Opção 2: Deploy via Vercel CLI

```bash
# Instalar Vercel CLI
npm install -g vercel

# Dentro da pasta do projeto
cd vercel-deploy

# Deploy (vai pedir login na primeira vez)
vercel

# Para produção
vercel --prod
```

### Opção 3: Deploy via GitHub

1. Crie um repositório no GitHub
2. Faça push desta pasta
3. Na Vercel, importe o repositório
4. Deploy automático!

## ⚙️ Configurações

### Firebase (Já Configurado ✅)
O banco de dados Firebase já está configurado e funcionando.

### Senha Admin
Senha: `taruma612`

### EmailJS (Opcional)
Para ativar lembretes por email, edite `src/App.jsx`:
```javascript
const EMAILJS_CONFIG = {
  serviceId: 'SEU_SERVICE_ID',
  templateId: 'SEU_TEMPLATE_ID', 
  publicKey: 'SUA_PUBLIC_KEY'
};
```

## 📱 Funcionalidades

- ✅ Calendário visual (09/02 a 26/04/2026)
- ✅ Reservas com nome + email opcional
- ✅ Sincronização em tempo real
- ✅ Painel administrativo
- ✅ Central de lembretes por email
- ✅ Design responsivo
- ✅ Domingos destacados

## 🔗 Links Úteis

- [Vercel Dashboard](https://vercel.com/dashboard)
- [Firebase Console](https://console.firebase.google.com)
- [EmailJS Dashboard](https://www.emailjs.com)
