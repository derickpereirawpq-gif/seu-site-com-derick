# Site deerick — Derick Pereira Bachieti

Site de uma página, feito só com HTML, CSS e JavaScript puros. Não precisa instalar nada nem fazer build.

## Arquivos

- `index.html`: o site inteiro (textos, estilos, fotos e scripts)
- `vercel.json`: configuração da Vercel (cabeçalhos de segurança e URLs limpas)
- `README.md`: este guia

## Testar no computador

Dê dois cliques no `index.html`. Ele abre no navegador. As fontes vêm do Google Fonts, então precisa de internet.

## Publicar na Vercel

**Jeito 1: pelo site (mais fácil)**

1. Crie uma conta grátis em vercel.com.
2. Coloque os 3 arquivos numa pasta e envie para um repositório no GitHub.
3. Na Vercel, clique em **Add New → Project** e escolha o repositório.
4. Em *Framework Preset*, deixe **Other**. Não preencha *Build Command* nem *Output Directory*.
5. Clique em **Deploy**. Em cerca de um minuto o site fica no ar com um link `.vercel.app`.

**Jeito 2: pelo terminal**

```bash
npm i -g vercel
cd pasta-do-site
vercel          # publica uma prévia
vercel --prod   # publica de verdade
```

## Domínio próprio

Na Vercel: **Project → Settings → Domains → Add**. Siga as instruções para apontar o domínio.

## Como editar

Abra o `index.html` em qualquer editor de texto e procure o texto que quer mudar. Salve e envie de novo (no GitHub, o site atualiza sozinho).

- **WhatsApp:** procure `5527995029835`. A mensagem pronta fica depois de `?text=`.
- **Instagram:** procure `dericksites1`.
- **Fotos do carrossel:** ficam no bloco `<ul class="track">`. Cada foto é um `<li class="slide">`.

## Ainda falta preencher

Procure por `[PREENCHER` no `index.html`:

1. Tipos de empresa que você já atendeu (seção "A proposta")
2. Prazo do passo 2 em "Como funciona"

## Segurança

O `vercel.json` já envia cabeçalhos de segurança (CSP, HSTS e outros). Se um dia você usar um script ou fonte de outro endereço, adicione esse endereço na linha `Content-Security-Policy`, senão o navegador vai bloquear. Nenhum cabeçalho garante segurança absoluta.
