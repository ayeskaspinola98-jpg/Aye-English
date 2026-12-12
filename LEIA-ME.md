# Aye! English — publicar no GitHub Pages

Esta pasta já é o site pronto (HTML, CSS, JS, fontes e imagens). Não precisa de build nem de Node.

## Passo a passo
1. No GitHub, clique em **New repository** (ex.: `aye-english`), deixe **Public** e crie.
2. Clique em **uploading an existing file** e envie **todo o conteúdo desta pasta** (o `index.html` deve ficar na raiz do repositório, junto com as pastas `css`, `js`, `fonts`, `assets` e o arquivo `.nojekyll`).
3. Vá em **Settings → Pages**. Em **Build and deployment**, escolha **Deploy from a branch**, branch **main** e pasta **/ (root)**. Salve.
4. Em 1 a 2 minutos o site abre em `https://SEU-USUARIO.github.io/NOME-DO-REPO/`.

## Domínio próprio (opcional)
Em **Settings → Pages → Custom domain**, informe o domínio (ex.: `www.ayeenglish.com.br`) e aponte um registro CNAME do seu provedor para `SEU-USUARIO.github.io`. Marque **Enforce HTTPS**.

## Como os contatos chegam
O GitHub Pages não tem servidor, então o formulário funciona assim: ao enviar, abre o **WhatsApp (81) 99114-1144** com a mensagem pronta preenchida.
Para também receber uma cópia por e-mail, crie um formulário gratuito no Formspree e cole a URL em `js/config.js` (campo `formEndpoint`).
Se quiser guardar os contatos em um painel próprio, use a versão com servidor (`aye-english.zip`) em Render, Railway ou VPS.

## Antes de divulgar
- Em `index.html`, troque `https://SEU-USUARIO.github.io/NOME-DO-REPO/` pelo endereço final do site (na tag `og:image`), para a prévia de compartilhamento aparecer no WhatsApp e Instagram.
- Crie uma página de Política de Privacidade (LGPD), pois o formulário coleta nome e telefone.
