# Site de Alcirene Lemos

Site de página única, em HTML e CSS, sem instalação nem etapa de build.

| Caminho | Conteúdo |
|---|---|
| `index.html` | Textos, contatos e estrutura da página |
| `assets/css/site.css` | Cores, fontes e layout (os tokens da marca ficam no início) |
| `assets/img/` | Fotos, logo e ícone da aba |

## Ver no computador

Abra o `index.html` no navegador.

## Alterar

- **Horário, sala, endereço e telefone:** aparecem mais de uma vez no `index.html`, inclusive no bloco `application/ld+json` do início, lido pelo Google. Use a busca do editor para trocar todas.
- **Estilos:** ao mudar o `site.css`, aumente o número em `site.css?v=2` no `index.html`. Assim os navegadores baixam a versão nova na hora.
- **Fotos:** substitua o arquivo em `assets/img/` mantendo o mesmo nome.
- **Fotos das salas:** são ilustrativas (Unsplash). Ao trocar por fotos reais, remova a legenda "Imagens ilustrativas".

## Publicar

- **GitHub Pages:** em *Settings > Pages*, escolha *Deploy from a branch*, `main` e `/ (root)`.
- **Hostinger ou outra hospedagem:** envie `index.html` e a pasta `assets` para dentro de `public_html`.
# alcipsicopedagogia
