# JF Studio — site

Site da **JF Studio**: sites e plataformas para pequenos negócios de qualquer nicho.
No ar em **[johnatanflores.com.br/jf-studio](https://johnatanflores.com.br/jf-studio/)** · Instagram [@jfstudio.br](https://www.instagram.com/jfstudio.br/)

Site estático (HTML + CSS, sem build), com tema claro e escuro, publicado pelo GitHub Pages.

## O que tem aqui

```
index.html            página inicial: serviços, nichos, projetos, tecnologias,
                      como funciona, quem faz, perguntas e contato
saude.html            advocacia.html     restaurantes.html   beleza.html
imobiliarias.html     servicos.html      educacao.html       eventos.html
                      → uma página por nicho, cada uma com a sua demonstração
demos/                7 sites de demonstração (marcas e dados fictícios, fora do Google)
assets/               logos, fotos, vídeos dos projetos, tema escuro e imagem de compartilhamento
sitemap.xml           mapa do site enviado ao Google Search Console
```

## Detalhes técnicos

- **Sem servidor:** o formulário de contato monta a mensagem com nome, nicho e pedido e abre a conversa no WhatsApp. Nenhum dado fica guardado no site.
- **SEO:** título e descrição por página, endereço canônico, prévia de compartilhamento (Open Graph) e dados da empresa (schema.org) na página inicial.
- **Demos:** marcadas com `noindex` e com um aviso de "site de demonstração" no topo.
- **Acessibilidade:** contraste conferido nos dois temas, foco visível no teclado e vídeos que respeitam a preferência por menos movimento.
- **WhatsApp:** 55 11 98373-9047. Para trocar, procure `5511983739047` nos arquivos.

## Publicar uma alteração

```powershell
cd C:\dev\jf-studio
git add .
git commit -m "Descreva a alteração"
git push
```

O GitHub Pages atualiza o site sozinho em 1 ou 2 minutos.
