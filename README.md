# JapaX · japax01.com.br

Site oficial da **JapaX**, a marca de software de Gabriel Lima: produtos, jogos, serviços de automação e as páginas legais (privacidade, termos, contato) usadas como referência em cadastros como o OAuth do Google.

![Portfólio](portfolio/og.jpg)

🌐 **[japax01.com.br](https://japax01.com.br)** · 📁 **[Portfólio](https://japax01.com.br/portfolio)**

## O que tem aqui

| Caminho | O que é |
|---|---|
| `/` | Página inicial da JapaX: produtos (Motor DUAM, Guilda), serviços, sobre e contato |
| `/contato/` | Contato (suporte, projetos, privacidade) |
| `/privacidade/` | Política de Privacidade geral (LGPD + Google API Services) |
| `/termos/` | Termos de Uso |
| `/assets/` | Logos e ícones da JapaX (claro e escuro) e o CSS compartilhado |
| `/portfolio` | Portfólio de automação e sistemas: projetos em destaque, produtos, front-end e stack |
| `/streammarker` | Página de venda do **StreamMarker Pro** (PT/EN), produto desktop para streamers |
| `/game` | **Fundição 7**, jogo 3D de fábrica (Three.js, PWA). Código em [Fundicao7](https://github.com/Japinha01/Fundicao7) |
| `/sina` | **Sina**, roguelite de cartas (Canvas, PWA, 7 idiomas, conta com Firebase, compras e anúncios). Código em [Sina](https://github.com/Japinha01/Sina) |
| `/api` | Funções serverless da Vercel para as compras do Sina pelo **Mercado Pago** (Checkout Pro) |
| `/guilda` | Redireciona para [guilda.japax01.com.br](https://guilda.japax01.com.br) |

## Tecnologias

HTML, CSS e JavaScript puros, feitos à mão e sem framework · Vercel (hospedagem, redirecionamentos e funções serverless) · Mercado Pago · Firebase Auth · PWA (service worker e manifest)

## Rodar localmente

É um site estático: basta servir a pasta.

```bash
npx serve .        # ou: python -m http.server
```

As funções em `api/` rodam com `vercel dev` e precisam das variáveis `MP_ACCESS_TOKEN` e `SINA_URL` (ver [LEIA-ME.md](LEIA-ME.md), que explica a configuração de compras e anúncios do Sina).
