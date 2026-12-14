# Portfólio de Ariane Rocha

Site estático em português, com catálogo de projetos, trajetória, competências, cursos e certificações.

## Executar

Com Node.js 24:

```sh
npm ci --ignore-scripts
npm run dev
```

A prévia usa a porta 3000. Após editar o conteúdo, gere novamente com `npm run build`. Para servir um build existente, use `npm run preview`. `HOST` e `PORT` configuram o servidor. A prévia envia `X-Robots-Tag: noindex, nofollow`.

## Validar

```sh
npm run format:check
npm run lint
npm run typecheck
npm test
npm run build
npm run check:links
npx --no-install playwright install chromium
npm run test:e2e
npm run audit:dependencies
npm run audit:secrets
```

Use `CHROMIUM_BIN` para um Chromium local. `npm run check:links -- --external` também consulta os destinos HTTPS. A auditoria de segredos usa Gitleaks 8.30.1 no PATH. Para medir o Lighthouse, execute `HOST=127.0.0.1 PORT=3030 node scripts/serve.ts --audit` e, em outro terminal, `npm run audit:performance`. Os relatórios são gerados em `.cache/lighthouse/`.

## Publicar e reverter

O endereço de produção é [arianerochaborges.github.io](https://arianerochaborges.github.io/). O repositório de usuário tem o mesmo nome do domínio e usa **GitHub Actions** em **Settings → Pages → Source**. Com aprovação da proprietária, integre a branch e execute manualmente **Publicar no GitHub Pages** na `main`. O workflow verifica a home, o catálogo, uma rota de projeto, o sitemap e o robots.txt no domínio publicado. Os workflows de push e PR executam verificações e entregam o artefato `portfolio-build`.

Para reverter a uma versão anterior desta arquitetura, reverta o commit por PR e execute a publicação manual após a integração. Para voltar à versão estática anterior à migração, restaure o commit-base por PR e recoloque **Deploy from a branch** na raiz da `main` depois que o HTML legado estiver novamente nela. Para adotar um domínio, atualize `src/content/site.ts`, configure o domínio e HTTPS no Pages e valide os metadados e redirecionamentos.

[Arquitetura](ARCHITECTURE.md) · [Conteúdo](CONTENT_GUIDE.md) · [Segurança](SECURITY.md) · [Estado da implementação](docs/IMPLEMENTATION_STATUS.md)
