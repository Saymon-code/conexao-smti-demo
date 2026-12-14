Homologação do Conexão SMTI
Esta prévia usa dados fictícios e simula os formulários. A página pode ser aberta
diretamente pelo index.html ou publicada como site estático para testar o endereço.
O portal atual continua disponível na implantação do Apps Script.
Publicar no repositório de homologação
Copie a pasta docs para um repositório destinado a esta prévia.
No repositório, em Settings → Pages, escolha Deploy from a branch, a branch
autorizada e a pasta /docs. Teste primeiro no endereço github.io informado.
Para usar o subdomínio da Prefeitura na barra, configure o mesmo nome em
Settings → Pages → Custom domain e no DNS institucional. O registro CNAME do
subdomínio aponta para o host github.io da organização, sem caminho de repositório.
Depois que o certificado estiver disponível, ative Enforce HTTPS.
Abra o endereço institucional e teste Início, Aniversariantes, Agenda e a correção
simulada. Confirme que a barra continua no domínio institucional ao navegar.
Use somente a pasta docs para publicar a prévia. Para ligar a página à operação real,
a equipe deve integrar uma API para as leituras e os formulários e validar as
permissões de acesso aos dados antes de publicar.
Documentação oficial: https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site
