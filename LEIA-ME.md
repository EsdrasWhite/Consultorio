# Consultório — como publicar e instalar no iPhone

## 1. Publicar grátis no GitHub Pages (uma vez só, ~10 min, pelo computador)
1. Crie uma conta em https://github.com (gratuita).
2. Clique em **+ → New repository**. Nome: `consultorio`. Deixe **Public** e clique em **Create repository**.
3. Na página do repositório, clique em **uploading an existing file**.
4. Arraste para a janela **todo o conteúdo desta pasta** (index.html, manifest.webmanifest, sw.js e a pasta icons). Clique em **Commit changes**.
5. Vá em **Settings → Pages**. Em *Branch*, escolha **main** e **/(root)** e clique em **Save**.
6. Em 1–2 minutos o endereço aparece no topo da página, algo como:
   `https://SEU-USUARIO.github.io/consultorio/`

O repositório público contém só o código do app. Os dados dos pacientes nunca vão para o GitHub: ficam no aparelho e, se você ligar, no seu Google Drive.

## 2. Instalar no iPhone
1. Abra o endereço acima **no Safari**.
2. Toque em **Compartilhar** (quadrado com seta) → **Adicionar à Tela de Início** → **Adicionar**.
3. Abra pelo ícone "Consultório". Ele abre em tela cheia e funciona sem internet.

Importante: no iPhone, o app instalado guarda os dados separados do Safari. Use sempre o ícone da Tela de Início.

## 3. Ligar ao Google Drive (mesmos dados no celular e no computador)
Os dados passam a ficar num arquivo `Consultorio - dados.json`, na pasta `Consultório (app)` do seu Drive.
O app só consegue ver os arquivos que ele mesmo criou no Drive.

Para isso o Google exige um "ID do cliente", criado uma vez só, pelo computador:
1. Entre em https://console.cloud.google.com com a conta Google do consultório.
2. No topo, clique no seletor de projetos → **Novo projeto**. Nome: `Consultorio` → **Criar**.
3. Menu ☰ → **APIs e serviços → Biblioteca**. Procure **Google Drive API** → **Ativar**.
4. Menu ☰ → **APIs e serviços → Tela de consentimento OAuth** (ou **Google Auth Platform**) → **Começar**.
   Nome do app: `Consultório`. E-mail de suporte: o seu. Público: **Externo**. Contato: o seu e-mail. Conclua.
5. Em **Público-alvo**, em *Usuários de teste*, adicione o seu próprio e-mail.
6. Em **Clientes** → **Criar cliente** → tipo **Aplicativo da Web**. Nome: `Consultório`.
   - *Origens JavaScript autorizadas*: `https://esdraswhite.github.io`
   - *URIs de redirecionamento autorizados*: `https://esdraswhite.github.io/consultorio/`
   - **Criar**.
7. Copie o **ID do cliente** (termina em `.apps.googleusercontent.com`) e coloque no `index.html`, na linha `const GCID='';`
   (ou mande para o Claude colocar).

Depois: no app, **Ajustes → Google Drive → Conectar**. Na primeira vez o Google avisa que o app "não foi verificado":
é normal para apps de uso próprio; toque em **Continuar**. Em cada aparelho, entre com a mesma conta.
A conexão dura cerca de 1 hora e é renovada sozinha quando você abre o app.

## 4. Levar dados que você já tem
No app antigo: **Ajustes (círculo com suas iniciais) → Baixar backup**.
No app instalado: **Ajustes → Restaurar a partir de um arquivo**.

## 5. Backup
Sem o Google Drive ligado, os dados ficam só no aparelho: faça **Baixar backup** toda semana.
Com o Drive ligado, os dados já ficam na nuvem; um backup em arquivo de vez em quando é segurança extra.

## 6. Atualizar o app no futuro
Substitua o `index.html` no GitHub (Add file → Upload files) e, no `sw.js`, aumente a versão
(`consultorio-v1` → `consultorio-v2`). No iPhone, feche e abra o app duas vezes. Os dados são mantidos.
