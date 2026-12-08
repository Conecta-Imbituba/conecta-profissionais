CONECTA PROFISSIONAIS — PWA

Arquivos:
- index.html
- manifest.json
- sw.js
- icon-192.png
- icon-512.png

O aplicativo é uma casca instalável hospedada no GitHub Pages. Ele abre o sistema existente do Google Apps Script:
https://script.google.com/macros/s/AKfycbxMud62UkYQY9tGlqLnUuuYbrFaMAIOPF-7Zj2Cx6oa23_kiqn0rSnJ4MqZl6ax32U/exec

Importante:
- Não cria uma nova planilha, banco de dados ou cadastro.
- O login e os dados continuam no sistema Apps Script existente.
- O conteúdo do sistema exige conexão com a internet.
- Antes de publicar, é necessário ajustar o roteamento do Apps Script para abrir diretamente a área profissional, se desejado. No estado atual, o endereço abre a página principal do CONECTA e o profissional pode tocar em “ÁREA DO PROFISSIONAL”.


ATUALIZAÇÃO — ACESSO DIRETO À ÁREA DO PROFISSIONAL
1. No projeto Apps Script, substitua o conteúdo do arquivo HTML "index" pelo arquivo index-conecta-atualizado.txt.
2. No arquivo de script (.gs), atualize a função doGet(e) usando o conteúdo de gs-conecta-atualizado.txt (ou substitua o arquivo inteiro se ele corresponder à versão atual do projeto).
3. Salve e faça uma nova implantação do Web App (Gerenciar implantações > Editar > Nova versão > Implantar). Mantenha as permissões de acesso já utilizadas pelo CONECTA.
4. Publique o conteúdo deste pacote atualizado no mesmo repositório GitHub Pages, substituindo os arquivos antigos.
5. Abra/instale novamente o CONECTA Profissionais. O aplicativo agora chama o Web App com ?area=profissional e exibe diretamente a tela de login/gestão profissional, sem a busca pública e sem o botão de voltar à página inicial.

IMPORTANTE: a área profissional continua protegida pelo WhatsApp + código de acesso e pela sessão já existente. O modo direto não libera dados nem remove a autenticação. A aplicação precisa de internet.
