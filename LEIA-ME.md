# Bestia – como colocar o app no ar

O app é uma página que se instala na tela inicial do celular. Os dados das mesas, das fichas e do chat ficam no Firebase, do Google. Ninguém precisa ter conta no Claude.

São 4 etapas. Você faz uma vez só.

## 1. Criar o projeto no Firebase

1. Entre em https://console.firebase.google.com com sua conta Google.
2. Clique em **Criar um projeto**, dê o nome `bestia` e siga até o fim. O Google Analytics pode ficar desligado.
3. Na tela do projeto, clique no ícone **</>** (Web) pra adicionar um app da Web. Dê o apelido `bestia`. Não marque o Firebase Hosting ainda.
4. O Firebase mostra um bloco de código com `apiKey`, `authDomain`, `projectId` etc. Copie esses valores para o arquivo `firebase-config.js`, no lugar de cada `COLE_AQUI`.

## 2. Ligar o login e o banco de dados

1. No menu da esquerda, abra **Authentication** > **Começar** > aba **Método de login** > **Anônimo** > ative e salve. Assim cada celular entra sozinho, sem senha.
2. Abra **Firestore Database** > **Criar banco de dados**. Escolha o local `southamerica-east1 (São Paulo)` e o **modo de produção**.
3. Na aba **Regras** do Firestore, apague o que estiver lá, cole o conteúdo do arquivo `firestore.rules` e clique em **Publicar**.

## 3. Colocar o app na internet

O jeito mais simples é o Firebase Hosting, que usa o mesmo projeto.

1. Instale o Node.js no computador (https://nodejs.org).
2. Abra o terminal na pasta do app e rode:

```
npm install -g firebase-tools
firebase login
firebase deploy --project ID_DO_SEU_PROJETO
```

O `ID_DO_SEU_PROJETO` é o mesmo `projectId` do `firebase-config.js`.

3. No fim aparece o endereço do app, algo como `https://ID_DO_SEU_PROJETO.web.app`. É esse link que você manda pros amigos.

Quando eu mandar uma versão nova, é só trocar os arquivos (mantendo o seu `firebase-config.js`) e rodar `firebase deploy` de novo.

## 4. Instalar no celular

- **Android (Chrome):** abra o link, toque nos três pontinhos e em **Instalar app** ou **Adicionar à tela inicial**.
- **iPhone (Safari):** abra o link no Safari, toque em **Compartilhar** e em **Adicionar à Tela de Início**.

O app aparece com o ícone das cartas e abre em tela cheia.

## Como jogar com os amigos

1. Abra o app, digite seu nome e toque em **Criar sala nova**.
2. Toque em **Convidar** e mande o link pelo WhatsApp. Quem abrir o link já entra com o código da sala preenchido.
3. Com pelo menos 3 jogadores, toque em **Dar as cartas**.

O modo treino contra o computador funciona até sem internet.

## Bom saber

- O login é por aparelho. Se alguém trocar de celular ou limpar os dados do navegador, entra como jogador novo, e as fichas daquela mesa ficam com o jogador antigo.
- Qualquer pessoa com o link e o código consegue entrar na mesa. Mande o convite só pros amigos.
- O plano gratuito do Firebase costuma bastar pra um grupo de amigos. Se um dia o Firebase pedir para mudar de plano, confira os limites antes no console.
