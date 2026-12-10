# honey tithe

app fofinho de planejamento financeiro pessoal: saldo do mês, quanto dá pra gastar por dia, gastos e receitas, contas a vencer, metas e limites por categoria.

feito com html, css e js puros (um arquivo só, sem build, sem dependências). os dados ficam salvos no próprio navegador (`localStorage`), então nada sai do seu aparelho e cada aparelho tem os seus dados.

## como ver no computador

é só abrir o `index.html` no navegador.

## como colocar no ar com o GitHub Pages

1. crie um repositório novo no GitHub (ex: `honey-tithe`).
2. envie todos os arquivos desta pasta (`index.html`, `manifest.webmanifest`, `sw.js`, `README.md` e as 5 imagens de ícone: `favicon.png`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png` e `icon-maskable-512.png`) para a raiz do repositório.
3. vá em **Settings → Pages**.
4. em **Build and deployment**, escolha **Deploy from a branch**, branch **main** e pasta **/ (root)**, e salve.
5. em alguns minutos o app fica em `https://SEU-USUARIO.github.io/honey-tithe/`.

## instalar no celular como app

abra o link no Chrome (Android) e use **menu → Adicionar à tela inicial**. no iPhone, abra no Safari e use **Compartilhar → Adicionar à Tela de Início**.

## estrutura

```
index.html
manifest.webmanifest
sw.js
favicon.png
apple-touch-icon.png
icon-192.png
icon-512.png
icon-maskable-512.png
```

## sobre o ícone

o ícone usa uma ilustração de terceiros. se o repositório for público, confira os direitos de uso ou troque os arquivos de ícone por uma imagem sua (mesmos nomes e tamanhos).

## se o Chrome disser "this app cannot be installed"

1. confira se estes endereços abrem (trocando pelo seu link): `.../manifest.webmanifest`, `.../sw.js` e `.../icon-192.png`. se algum der 404, o arquivo não foi enviado ou está na pasta errada: todos eles precisam estar soltos na raiz, ao lado do `index.html`.
2. o app precisa abrir por `https` (o GitHub Pages já faz isso).
3. depois de corrigir, espere 1 a 2 minutos, abra o link, atualize a página e, se precisar, limpe os dados do site em Configurações do Chrome.
