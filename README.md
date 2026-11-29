# TW Idiomas — site institucional

Projeto sob as regras de `AGENTS.md` e `docs/ARCHITECTURE.md`.

## Stack
HTML5 gerado por Eleventy 3/Nunjucks, Tailwind 4 compilado, CSS próprio, JavaScript ES Modules. Sem framework SPA.

## Início local
Requer Node.js 20+ e acesso ao registro npm:

```bash
npm install
npm run dev
```

Abrir `http://localhost:3000/`.

```bash
npm run build
npm run check
```

## Publicação na Hostinger

Após o merge aprovado na `main`, abra **Actions → Publicação na Hostinger → Run workflow** e rode com `publish` desmarcado para validar o build. Após a autorização de produção, rode o workflow novamente na `main` com `publish` marcado. Consulte os [pré-requisitos, as verificações e o procedimento de retorno](docs/DEPLOY-HOSTINGER.md).

## Indexação

- O domínio definitivo é `https://transworld.com.br/`. O build gera o sitemap e os metadados desse domínio. O ambiente de revisão mantém `noindex`.
- O workflow configura a indexação na cópia temporária usada para o build de produção. Mantenha `stage: "DRAFT"` no código versionado para os ambientes de revisão.
- O Blog está fora do sitemap enquanto estiver sem artigos. Ao publicar conteúdo aprovado, remova `seoIndex: false` do template do Blog.

## Estrutura
- `src/_includes/layouts`: HTML compartilhado (head/header/footer via layout).
- `src/_includes/components`: macros reutilizáveis.
- `src/_data`: navegação, dados institucionais e jornadas.
- `src/pages`: templates das páginas institucionais e da confirmação do formulário.
- `src/styles`: Tailwind + CSS de componentes.
- `src/scripts`: módulos nativos de interação.
- `docs`: arquitetura, decisões e pendências.

## Atenção
Novas URLs e redirecionamentos exigem aprovação da TW. Publique somente mídia, depoimentos e textos aprovados. Alterações no tratamento de dados do formulário exigem validação da TW.
