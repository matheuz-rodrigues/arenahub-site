# Site arenahub.app.br

Páginas mínimas exigidas pelo cadastro de developer (TikTok/Meta/Google): landing simples,
Termos de Uso, Política de Privacidade, e o arquivo de verificação de domínio do TikTok.

## Deploy mais rápido (Vercel, grátis)

1. Instale a CLI: `npm i -g vercel`
2. Dentro desta pasta (`site/`), rode:
   ```bash
   vercel --prod
   ```
   Siga o login (cria conta grátis se não tiver) e aceite os defaults — ele detecta como site estático.
3. Depois do deploy, vá em **vercel.com > seu projeto > Settings > Domains** e adicione `arenahub.app.br`.
4. A Vercel vai te dar um registro DNS pra configurar no Registro.br (geralmente um `A` apontando pro IP deles, ou `CNAME` para `cname.vercel-dns.com`). Adicione isso na aba **DNS** do Registro.br, igual fizemos com o TXT.

## Alternativa: Netlify ou GitHub Pages

Mesmo princípio — sobe os arquivos estáticos desta pasta e aponta o domínio custom nas configurações do provedor.

## Depois do deploy, confirme:

- `https://arenahub.app.br/` → landing
- `https://arenahub.app.br/terms.html` → Termos de Uso
- `https://arenahub.app.br/privacy.html` → Política de Privacidade
- `https://arenahub.app.br/tiktokNAZ16sWg9BJga7Kf0AGQmTLVfTATdF0s.txt` → deve mostrar exatamente:
  ```
  tiktok-developers-site-verification=NAZ16sWg9BJga7Kf0AGQmTLVfTATdF0s
  ```
  Depois disso, volta no painel do TikTok e clica em "Verify".

> As páginas de Termos/Privacidade aqui são um texto genérico o suficiente pra passar no
> cadastro de developer. Se o ArenaHub for virar produto comercial de verdade (terceiros usando,
> cobrando por assinatura), vale ter um advogado revisando o texto antes de operar em produção.
