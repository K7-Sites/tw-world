# Publicação na Hostinger pelo GitHub Actions

O site de produção está em [transworld.com.br](https://transworld.com.br/). O workflow [Publicação na Hostinger](https://github.com/K7-Sites/tw-world/actions/workflows/hostinger.yml) é acionado manualmente na branch `main`. O merge prepara a versão e a opção `publish` controla o envio ao servidor.

## Preparar o acesso

- No hPanel, habilite o SSH e cadastre a chave pública dedicada ao deploy. Confira no painel a impressão digital da chave do servidor antes de registrar o host na configuração do GitHub.
- Em **GitHub → Settings → Secrets and variables → Actions**, configure os segredos abaixo. Mantenha os valores no GitHub e a chave privada fora do repositório.

| Segredo | Conteúdo |
| --- | --- |
| `HOSTINGER_SSH_HOST` | Endereço do servidor informado no hPanel |
| `HOSTINGER_SSH_PORT` | Porta SSH informada no hPanel |
| `HOSTINGER_SSH_USER` | Usuário SSH informado no hPanel |
| `HOSTINGER_SSH_PRIVATE_KEY` | Chave privada correspondente à chave pública cadastrada |
| `HOSTINGER_SSH_KNOWN_HOSTS` | Entrada completa de `known_hosts` para o servidor e a porta, após verificar a impressão digital |

A etapa de publicação exige que `api/contact.php` já esteja instalado no servidor. A API e a configuração privada do formulário são administradas na Hostinger. DNS e e-mail são tratados no [roteiro da fase 2](MIGRACAO-K2HOST-HOSTINGER.md).

## Validar e publicar

1. Após a revisão e o merge autorizado, abra **Actions → Publicação na Hostinger → Run workflow**, selecione `main` e deixe **Publicar em transworld.com.br após validar o build** desmarcado.
2. Confira se a instalação das dependências, o lint, os testes e o build passaram. A etapa de SSH aparece como ignorada nesta execução. Anote o commit validado.
3. Com autorização explícita para produção, rode o workflow novamente na `main` com a opção de publicação marcada. Confirme que a `main` ainda corresponde ao commit validado e confira o commit da execução. Se a branch tiver avançado, valide a nova versão antes de publicar.
4. Confira o resultado da etapa **Publicar arquivos estáticos via SSH**. Abra o domínio por HTTPS e confira as páginas alteradas, os recursos estáticos, `robots.txt` e `sitemap.xml`. Valide o formulário e, quando autorizado o envio de teste, confirme a entrega na caixa comercial e o redirecionamento para `/obrigado/`.

O build usa Node.js 22, aplica `PUBLISHED` somente na cópia temporária do GitHub Actions e ativa `TW_ENABLE_INDEXING` e `TW_ENABLE_CONTACT`. A publicação verifica se o HTML de contato referencia `/api/contact.php` e se esse arquivo existe no servidor. Em seguida, sincroniza `_site/` com `domains/transworld.com.br/public_html` via SSH, excluindo a pasta `api/` da transferência.

## Diagnóstico e retorno

- Se a validação falhar, corrija o erro apontado nos logs e repita o teste com `publish` desmarcado. Se o erro estiver na publicação, confira a configuração SSH, a chave do servidor, o caminho de destino e a API já instalada. Quando houver falha durante a transferência, confira o estado do site antes de repetir o envio.
- O `rsync` guarda cópias dos arquivos que substitui em `domains/transworld.com.br/.tw-deploy-backups/<run-id>-<tentativa>/`. Essa pasta fica fora da raiz pública.
- Para retornar, identifique a última versão estável e o backup da execução afetada. Com autorização, restaure os arquivos afetados a partir do backup ou abra um PR de reversão e repita o fluxo de validação e publicação. Arquivos novos da versão problemática exigem tratamento explícito, porque a sincronização preserva arquivos que só existem no servidor. Confira o site e o formulário após o retorno.
