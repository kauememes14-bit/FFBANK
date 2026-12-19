# FF BANK — Controle Financeiro Free Fire

Seu desempenho. Seu dinheiro. Seu controle.

Este pacote é um aplicativo web instalável (PWA). Depois de hospedado, ele instala no Android e no iPhone com ícone próprio, abre em tela cheia e funciona offline.

## O que tem na pasta

- `index.html`: o aplicativo inteiro
- `manifest.webmanifest`: nome, cores e ícones do app
- `sw.js`: guarda o app no aparelho para abrir sem internet
- `icons/`, `fonts/`, `vendor/`: ícones, fontes e biblioteca de gráficos (tudo local, sem depender de sites externos)

## 1. Colocar no ar (grátis, 5 minutos)

O app precisa estar em um endereço `https://` para poder ser instalado. Escolha uma opção:

**Netlify (mais simples)**
1. Abra https://app.netlify.com/drop
2. Arraste a pasta `ff-bank-app` para a página.
3. Copie o endereço que ele gerar. Esse é o link do seu app.

**Cloudflare Pages ou GitHub Pages**
Envie o conteúdo da pasta para um repositório e ative o Pages. O `index.html` precisa ficar na raiz do site.

**Testar no computador antes**
Dentro da pasta, rode `python3 -m http.server 8000` e abra http://localhost:8000

## 2. Instalar no Android

1. Abra o link no Chrome.
2. Toque no menu (três pontinhos) e em **Instalar app** (ou **Adicionar à tela inicial**).
   Dentro do app, a aba **Dados** também mostra o botão **Instalar FF BANK**.
3. O ícone FF BANK aparece na tela inicial.

## 3. Instalar no iPhone

1. Abra o link no **Safari** (não funciona por outros navegadores).
2. Toque em **Compartilhar** (quadrado com seta).
3. Escolha **Adicionar à Tela de Início** e confirme.

## Seus dados

- Os registros ficam salvos no próprio aparelho, no armazenamento do app. Não há conta nem nuvem, e ninguém mais vê seus números.
- Cada aparelho tem seus dados separados. Para levar de um celular para outro, use **Dados > Baixar backup (JSON)** e depois **Restaurar backup**.
- Desinstalar o app ou limpar os dados do site apaga os registros. Faça backup de vez em quando.
- Para usar na planilha, use **Dados > Exportar CSV (Excel)**.

## Atualizar o app depois

Troque os arquivos no site e mude o número em `sw.js` (`const VERSION = 'ffbank-v1'` para `'ffbank-v2'`). Quem já instalou recebe a versão nova na próxima abertura.

## Publicar nas lojas (opcional)

- **Google Play:** gere o pacote Android com o PWABuilder (https://www.pwabuilder.com) usando o endereço do seu site. É preciso conta de desenvolvedor Google (taxa única).
- **App Store:** exige conta Apple Developer (taxa anual), um Mac com Xcode e um aplicativo que vá além de uma página web empacotada, senão costuma ser recusado.
- As duas lojas têm regras próprias para apps ligados a apostas e jogos de azar. Leia as políticas antes de enviar, porque o app pode ser analisado nessa categoria.
