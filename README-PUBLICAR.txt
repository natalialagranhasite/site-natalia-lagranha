SITE NATÁLIA LAGRANHA — VERSÃO CORRIGIDA

ESTRUTURA
- index.html: página pública
- assets/: fotos usadas no site
- content/site.json: textos e dados editáveis
- admin/index.html: painel Decap CMS (acessar pelo endereço publicado + /admin/)
- admin/config.yml: configuração do CMS

CORREÇÃO DE CAMINHOS
As imagens e o arquivo JSON agora usam caminhos relativos. Isso evita que os arquivos apontem para a raiz do computador quando index.html é aberto localmente. Para publicação, mantenha a estrutura de pastas exatamente como está.

PUBLICAR GRÁTIS
1. Extraia este ZIP.
2. Crie um repositório no GitHub e envie TODO o conteúdo desta pasta para a raiz (não envie a pasta externa contendo os arquivos). index.html, assets, content e admin devem aparecer lado a lado na raiz do repositório.
3. No Cloudflare Pages, conecte o repositório GitHub. Framework: None; Build command: vazio ou `exit 0`; Build output directory: `.`.
4. Depois do deploy, abra o endereço pages.dev e confira as fotos.

ATIVAR O ADMINISTRADOR
1. Crie uma organização/conta no Decap Turbo e conecte o GitHub.
2. Crie um site no Decap Turbo associado ao repositório correto.
3. Na aba Overview do site no Turbo, adicione como Admin interface URL exatamente: https://SEU-SITE.pages.dev/admin/ (substitua pelo domínio real). A URL precisa corresponder à origem que será usada no navegador.
4. Copie o UUID Site ID mostrado na aba Overview.
5. No GitHub, abra admin/config.yml e substitua COLE_AQUI_O_SITE_ID_DO_DECAP_TURBO pelo UUID. Atualize site_url e display_url com seu domínio real. Faça commit.
6. Aguarde o novo deploy e acesse https://SEU-SITE.pages.dev/admin/ (não abra admin/index.html diretamente no computador).
7. Clique em Login with Turbo e entre com a conta que tem acesso a esse site.

IMPORTANTE SOBRE O ADMIN
- O arquivo admin/index.html é a interface do CMS, não um editor autônomo. Ele depende de hospedagem web, da configuração admin/config.yml, de um Site ID válido e da URL autorizada no Decap Turbo.
- Abrir o arquivo localmente com duplo clique (file://) não autentica nem salva alterações. O acesso correto é pelo endereço publicado /admin/.
- O site público lê content/site.json. As alterações salvas pelo CMS atualizam esse arquivo no GitHub e disparam uma nova publicação no Cloudflare.
- Não compartilhe o Site ID junto com credenciais, nem conceda acesso ao repositório a pessoas não autorizadas.

DOCUMENTAÇÃO OFICIAL
https://decapcms.org/docs/turbo-connecting-a-site/
https://decapcms.org/docs/turbo-troubleshooting-faq/
