# Consultório — como publicar e instalar no iPhone

## 1. Publicar grátis no GitHub Pages (uma vez só, ~10 min, pelo computador)
1. Crie uma conta em https://github.com (gratuita).
2. Clique em **+ → New repository**. Nome: `consultorio`. Deixe **Public** e clique em **Create repository**.
3. Na página do repositório, clique em **uploading an existing file**.
4. Arraste para a janela **todo o conteúdo desta pasta** (index.html, manifest.webmanifest, sw.js e a pasta icons). Clique em **Commit changes**.
5. Vá em **Settings → Pages**. Em *Branch*, escolha **main** e **/(root)** e clique em **Save**.
6. Em 1–2 minutos o endereço aparece no topo da página, algo como:
   `https://SEU-USUARIO.github.io/consultorio/`

O repositório público contém só o código do app. Os dados dos pacientes nunca vão para o GitHub: ficam apenas no aparelho.

## 2. Instalar no iPhone
1. Abra o endereço acima **no Safari**.
2. Toque em **Compartilhar** (quadrado com seta) → **Adicionar à Tela de Início** → **Adicionar**.
3. Abra pelo ícone "Consultório". Ele abre em tela cheia e funciona sem internet.

Importante: no iPhone, o app instalado guarda os dados separados do Safari. Use sempre o ícone da Tela de Início.

## 3. Levar dados que você já tem
No app antigo: **Ajustes (círculo com suas iniciais) → Baixar backup**.
No app instalado: **Ajustes → Restaurar a partir de um arquivo**.

## 4. Backup
Os dados ficam só no aparelho. Faça **Baixar backup** toda semana e guarde o arquivo num lugar seguro (por exemplo, no app Arquivos/iCloud Drive).

## 5. Atualizar o app no futuro
Substitua o `index.html` no GitHub (Add file → Upload files) e, no `sw.js`, aumente a versão
(`consultorio-v1` → `consultorio-v2`). No iPhone, feche e abra o app duas vezes. Os dados são mantidos.
