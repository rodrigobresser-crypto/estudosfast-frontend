# EstudoFast — Deploy Guide

## Deploy em 3 minutos no Vercel (grátis)

### Opção A — Via GitHub (recomendado)

1. Crie um repositório no GitHub e suba os 3 arquivos:
   - `index.html`
   - `manifest.json`
   - `sw.js`

2. Acesse https://vercel.com e faça login com GitHub

3. Clique em **"Add New Project"** → importe o repositório

4. Clique **Deploy** — nenhuma configuração necessária

5. Seu app estará em `https://estudofast.vercel.app` (ou similar)

---

### Opção B — Via Netlify Drop (sem conta, mais rápido)

1. Acesse https://app.netlify.com/drop

2. Arraste a **pasta** `estudofast` inteira para a área indicada

3. Pronto — URL gerada na hora (ex: `https://amazing-tesla-abc123.netlify.app`)

4. Para domínio personalizado, crie conta gratuita e configure

---

### Opção C — GitHub Pages

1. Suba os arquivos em um repositório público

2. Vá em **Settings → Pages → Source: main branch**

3. URL: `https://seuusuario.github.io/estudofast`

---

## Próximos passos após deploy

### Ícones do app (PWA)
Para aparecer na tela inicial do celular com ícone bonito:
- Crie um `icon-192.png` (192×192px) e `icon-512.png` (512×512px) com o logo
- Suba junto com os outros arquivos
- Ferramentas gratuitas: https://www.pwabuilder.com/imageGenerator

### Instalar no celular
1. Abra o link no Chrome (Android) ou Safari (iOS)
2. Toque em **"Adicionar à tela inicial"**
3. O app funciona offline após a primeira visita

### Para produção real (backend)
- **Autenticação**: Firebase Auth (grátis até 10k usuários/mês)
- **Banco de dados**: Firestore (sincroniza XP e progresso entre dispositivos)
- **Notificações push**: Firebase Cloud Messaging

---

## Estrutura de arquivos

```
estudofast/
├── index.html      ← App completo (HTML + CSS + JS)
├── manifest.json   ← Configuração PWA
├── sw.js           ← Service Worker (offline)
├── icon-192.png    ← Ícone (criar manualmente)
└── icon-512.png    ← Ícone grande (criar manualmente)
```

---

Desenvolvido com EstudoFast — BSP PROMPT © 2026
