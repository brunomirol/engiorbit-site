# Site da Engiorbit (www.engiorbit.com)

Site estático: só HTML, CSS, imagens e fontes. Não tem JavaScript, banco de dados, cookies nem etapa de build. Tudo o que vai para o ar está na pasta `site/`.

## Estrutura

```
site/
  index.html                      Início: serviços, São Lucas, apps, como trabalhamos, contato
  apps/pelada/                    Pelada+  (página e privacidade/)
  apps/resenha/                   Resenha: Jogos de Festa  (página e privacidade/)
  apps/silencio/                  Silêncio, Vizinho!  (página e privacidade/)
  privacidade/                    Política do site + links para as políticas dos apps
  politica-de-privacidade.html    Política do app Engiorbit-API para LinkedIn (mesmo endereço do site antigo)
  404.html                        Página de erro
  robots.txt, sitemap.xml         Para buscadores
  _headers                        Cabeçalhos de segurança (Cloudflare)
  favicon.ico, assets/            Logo, ícones, imagem de compartilhamento, CSS e fontes Inter
wrangler.jsonc                    Configuração para publicar na Cloudflare
```

Para mudar um texto, edite o `.html` correspondente. Cabeçalho e rodapé se repetem em cada página: ao mudar o menu, mude em todas.

## Antes de publicar

- [ ] Confirmar que a caixa **contato@engiorbit.com** existe e recebe e-mails (Hostinger > E-mails).
- [ ] Revisar os textos da seção **São Lucas** e do serviço **IA aplicada** em `index.html`.
- [ ] Conferir as **políticas de privacidade dos apps** com o comportamento real de cada um: permissões pedidas, ausência de anúncios e de analytics, e se algum dado sai do aparelho. Se o build usar `expo-updates` ou qualquer serviço externo, isso precisa constar na política.
- [ ] Opcional: acrescentar razão social e CNPJ nas políticas (seção "Quem somos").

## Testar no computador

```
cd site
python3 -m http.server 8080
```
Abra http://localhost:8080.

## Publicar: opção A, Cloudflare (recomendada)

Dá controle total: redirecionamentos, página 404, cabeçalhos de segurança (`_headers`) e cache.

1. Crie uma conta na Cloudflare e adicione o domínio `engiorbit.com` (plano gratuito). A Cloudflare importa os registros de DNS atuais.
2. **Confira se os registros de e-mail vieram:** MX `mx1.hostinger.com` (prioridade 5) e `mx2.hostinger.com` (10), o TXT do SPF (`v=spf1 include:_spf.mail.hostinger.com ~all`), o TXT `_dmarc` e os registros de DKIM da Hostinger. Sem eles o e-mail para de funcionar.
3. Na Hostinger, troque os nameservers do domínio para os dois que a Cloudflare indicar. A propagação pode levar algumas horas.
4. Publique o site com o Wrangler (precisa de Node.js):
   ```
   npx wrangler login
   npx wrangler deploy
   ```
   Ou conecte este repositório no painel (Workers & Pages > Create > importar do GitHub) para publicar a cada push.
5. No Worker `engiorbit-site`, em Settings > Domains & Routes, adicione os domínios personalizados `www.engiorbit.com` e `engiorbit.com`.
6. Crie uma regra de redirecionamento (Rules > Redirect Rules) de `engiorbit.com/*` para `https://www.engiorbit.com/${1}`, com código 301.
7. Remova o registro antigo do `www` que aponta para `custom-domains.chatgpt.site`, se ainda existir.

## Publicar: opção B, GitHub Pages (em uso)

Repositório: `brunomirol/engiorbit-site`. Mantém o DNS na Hostinger, mas não lê o arquivo `_headers` (sem cabeçalhos de segurança personalizados).

- Cada push no ramo `main` publica a pasta `site/` pelo fluxo `.github/workflows/pages.yml`.
- Settings > Pages: fonte "GitHub Actions", domínio personalizado `www.engiorbit.com`, "Enforce HTTPS" marcado.
- DNS na Hostinger:
  - 4 registros A para `@`: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153` (substituem o A `2.57.91.91` da página de domínio estacionado).
  - CNAME `www` apontando para `brunomirol.github.io`.
  - TXT de verificação do domínio pedido pelo GitHub (Settings > Pages do perfil), que impede outra conta de usar o domínio.
  - Registros de e-mail (MX, SPF, DMARC, DKIM) continuam como estavam.
  O GitHub redireciona `engiorbit.com` para `www.engiorbit.com` automaticamente.

Em qualquer opção, desligue a publicação antiga na hospedagem do ChatGPT só depois que o site novo estiver no ar.

## Depois de publicar

- Testar: `https://engiorbit.com` deve redirecionar para `https://www.engiorbit.com`, e um endereço inexistente deve mostrar a página 404.
- Cadastrar o site no Google Search Console e enviar o `sitemap.xml`.
- Usar `https://www.engiorbit.com/apps/<app>/privacidade/` como URL de política de privacidade na Google Play e na App Store, e `https://www.engiorbit.com/apps/<app>/` como URL de suporte/marketing.
- Ao mudar o site, atualizar o `lastmod` no `sitemap.xml`.

## Licenças

Fontes Inter (Rasmus Andersson), licença SIL Open Font License 1.1, em subconjunto latino.
