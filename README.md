Aprender Meu Jeito
Plataforma digital de apoio à cartilha educativa Aprender Meu Jeito, criada para compartilhar conteúdos sobre atenção, aprendizagem, empatia, inclusão e convivência na escola.

O projeto apresenta a cartilha, oferece uma versão de leitura em texto e permite solicitar o PDF gratuito por meio de um formulário de cadastro.
Endereço oficial
Domínio adquirido para o projeto:
- https://cartilhaaprenderdomeujeito.com.br
O domínio ainda está em fase de implantação e só deverá ser divulgado como endereço público depois da configuração da hospedagem, do DNS, do HTTPS e dos testes finais.
Estrutura do repositório
Este repositório contém os arquivos do site público:
- index.html — página inicial do projeto.
- leitura.html — versão textual e acessível do conteúdo da cartilha.
- estilo.css — estilos visuais compartilhados pelo site.
- baixar/index.html — página do formulário para solicitar o PDF.
- baixar/form.css — estilos específicos do formulário.
- baixar/cadastro.js — validações e comportamento do formulário no navegador.
- Arquivos .svg, .png e .webp — marca, ícones e imagens utilizadas nas páginas.
- Arquivos .woff — fontes locais utilizadas pelo site.
- cartilha-compartilhar.png — imagem de compartilhamento do projeto.
Tecnologias
O site público utiliza tecnologias web estáticas:
- HTML5
- CSS3
- JavaScript no navegador
- Imagens e fontes locais
Não é necessário executar npm install ou um processo de build para publicar os arquivos atuais. A página inicial (index.html) deve ficar na raiz do diretório público do site.
Publicação na Hostinger
Para publicar o site em uma hospedagem compartilhada da Hostinger:
1. Faça o backup do conteúdo atual do diretório do site, caso exista.
2. Envie os arquivos e pastas deste repositório para o diretório público do domínio, normalmente public_html.
3. Confirme que index.html está diretamente em public_html, e não dentro de uma pasta adicional.
4. Verifique se as pastas baixar e os arquivos de imagem, CSS, fontes e SVG foram enviados integralmente.
5. Teste a página inicial, a leitura em texto, o formulário e os links de navegação.
6. Configure o domínio e o certificado SSL na Hostinger e só então valide o acesso por HTTPS.
A publicação deve ser feita primeiro em ambiente de teste ou antes da troca definitiva do DNS. Não apague o site antigo até confirmar que a nova versão está funcionando.
Formulário e integração de cadastros
A página baixar/index.html contém o formulário de solicitação do PDF. Na versão atual do repositório, o formulário envia os dados para um serviço externo configurado no atributo action do formulário.

Antes de colocar a versão da Hostinger em produção, é necessário revisar essa integração. O endpoint atual não deve ser considerado automaticamente migrado junto com os arquivos HTML. A equipe responsável deverá:
- identificar e validar o serviço que recebe os cadastros;
- definir o novo endpoint ou manter a integração existente de forma intencional;
- testar o envio, a validação e a resposta do formulário;
- confirmar como o PDF é entregue ao participante;
- preservar os registros históricos e as autorizações existentes;
- não inserir senhas, tokens ou outras credenciais no repositório.
Não substitua o endpoint de produção até que o novo fluxo esteja testado de ponta a ponta.
Painel administrativo
O painel administrativo é um componente separado do site público e não está incluído neste repositório.

Endereço atualmente documentado para o painel:

https://aprender-do-meu-jeito.paulinolopes1474.chatgpt.site/painel

Endereço planejado para a nova instalação:

https://painel.cartilhaaprenderdomeujeito.com.br

Para migrá-lo, será necessário localizar ou recuperar seu código-fonte, identificar o serviço e o banco de dados atuais, exportar os registros existentes e implantar o novo ambiente. Os números históricos apresentados em relatórios não substituem a exportação dos registros individuais.
Cuidados antes da migração definitiva
- Faça backup dos arquivos e dos dados atuais.
- Preserve os registros DNS necessários a e-mail e verificações de domínio.
- Não altere os nameservers ou registros DNS sem conferir a zona atual.
- Não desative o site, o formulário ou o painel antigos antes dos testes.
- Proteja dados pessoais e respostas de pesquisa conforme a LGPD.
- Restrinja o painel administrativo a usuários autorizados.
- Confirme o funcionamento de HTTPS, formulário, downloads e links em dispositivos móveis e computadores.
Responsabilidade pelo projeto
Projeto: Aprender Meu Jeito
Responsável: Paulino Lopes
Local: Fortaleza — CE, Brasil
Ano: 2026
