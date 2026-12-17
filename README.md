# JF Studio — site

Site estático (HTML + CSS, sem build): página inicial e 6 páginas de nicho.

```
index.html          página inicial (sem tabela de preços: cada proposta é feita sob medida)
saude.html          advocacia.html   restaurantes.html
beleza.html         imobiliarias.html  servicos.html
educacao.html       eventos.html
assets/             logos (SVG) e favicon
```

## Antes de publicar

1. **Imagens de exemplo:** nas páginas de nicho, os blocos com `data-imagem` são espaços para capturas de tela. Troque cada um por `<img src="assets/arquivo.webp" alt="..." style="width:100%;border-radius:14px">`, ou apague a seção "Exemplo" enquanto não tiver um projeto daquele nicho.
2. **WhatsApp:** já configurado com 55 11 98373-9047. Para trocar, procure `5511983739047` nos arquivos.

## Publicar

**GitHub Pages:** crie um repositório (ex.: `jf-studio`), envie os arquivos para a branch `main` e ative em *Settings › Pages › Deploy from a branch › main / root*.

```powershell
cd C:\dev\jf-studio
git init
git add .
git commit -m "Site JF Studio"
git branch -M main
git remote add origin https://github.com/johnatan-flores/jf-studio.git
git push -u origin main
```

**Vercel:** *Add New › Project*, importe o repositório e clique em *Deploy* (não precisa configurar nada).

**Domínio próprio:** depois de comprar (Registro.br para `.com.br`), aponte o DNS para o GitHub Pages ou a Vercel seguindo as instruções de domínio de cada um.

## O formulário

Não há servidor: ao enviar, o formulário monta uma mensagem com nome, nicho e pedido e abre a conversa no WhatsApp. Nenhum dado fica guardado no site.
