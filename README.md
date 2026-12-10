# honey tithe

app fofinho de planejamento financeiro pessoal: saldo do mês, quanto dá pra gastar por dia, gastos e receitas, contas a vencer, metas e limites por categoria.

feito com html, css e js puros (um arquivo só, sem build, sem dependências). os dados ficam salvos no próprio navegador (`localStorage`), então nada sai do seu aparelho e cada aparelho tem os seus dados.

## como ver no computador

é só abrir o `index.html` no navegador.

## como colocar no ar com o GitHub Pages

1. crie um repositório novo no GitHub (ex: `honey-tithe`).
2. envie todos os arquivos desta pasta (`index.html`, `manifest.webmanifest`, `README.md` e a pasta `icons`) para a raiz do repositório.
3. vá em **Settings → Pages**.
4. em **Build and deployment**, escolha **Deploy from a branch**, branch **main** e pasta **/ (root)**, e salve.
5. em alguns minutos o app fica em `https://SEU-USUARIO.github.io/honey-tithe/`.

## instalar no celular como app

abra o link no Chrome (Android) e use **menu → Adicionar à tela inicial**. no iPhone, abra no Safari e use **Compartilhar → Adicionar à Tela de Início**.

## estrutura

```
index.html
manifest.webmanifest
icons/
```

## sobre o ícone

o ícone usa uma ilustração de terceiros. se o repositório for público, confira os direitos de uso ou troque os arquivos em `icons/` por uma imagem sua (mesmos nomes e tamanhos).
