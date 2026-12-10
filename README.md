# WEB.KRIP · webkrip.com.br

Site institucional da WEB.KRIP, estúdio de criação de sites (landing pages, sites institucionais, catálogos e lojas).

## Ficha

| Campo | Valor |
|---|---|
| Domínio | webkrip.com.br (Registro.br, DNS no Cloudflare) |
| Hospedagem | Cloudflare Pages (projeto webkrip-site), publicando a branch `main` deste repositório |
| Contato | formulário do site monta a mensagem e abre o WhatsApp |
| Origem | artefato "Web.Krip, Estúdio de criação de sites" no Claude |

## Arquivos

- `index.html`: entrada da página
- `assets/`: código já compilado (JS e CSS), fontes e imagens do case Cold Stride. O JS da home foi editado direto no arquivo compilado e renomeado para `index-DxSyMJdV-p1.js`, para ninguém ficar com a versão antiga em cache
- `portfolio/`: página de portfólio (webkrip.com.br/portfolio). Os projetos ficam na lista `PROJETOS` dentro do `index.html`; prints em `portfolio/img/` (`nome-desktop.webp`, `nome-celular.webp`, `nome-fundo.webp`)
- `portfolio/el-tupe/`: cópia da demo Barbería El Tupé (projeto conceito), para ter link ao vivo; a original fica no repositório `webkrip/barberia-eltupe-madrid`
- `og-image.png`: imagem de compartilhamento (WhatsApp, Instagram etc.)
- `netlify.toml`: sobra da primeira hospedagem (Netlify), não é usado pelo Cloudflare

## Histórico de alterações

| Data | O que mudou |
|---|---|
| 08/12/2026 | Primeira versão publicada a partir do artefato; endereços apontados para webkrip.com.br |
| 08/12/2026 | Repositório tornado público para o Netlify gratuito publicar |
| 09/12/2026 | Hospedagem trocada da Netlify para o Cloudflare Pages (sem selo); DNS do domínio passou para o Cloudflare |
| 09/12/2026 | Página /portfolio com cards 3D (notebook + celular); botão "Conheça nosso portfólio" na home, no case Cold Stride, no menu e no rodapé |
| 09/12/2026 | Cabeçalho: some ao rolar para baixo e volta aos poucos só quando a pessoa sobe (antes voltava sozinho quando a rolagem parava) |
| 09/12/2026 | Celular: a barra do navegador aparecendo/sumindo não recalcula mais a página (acabou a trepidação ao rolar para cima) |
| 09/12/2026 | Celular: rolagem nativa (rolagem suave só no computador) e cards sem efeito de hover ao tocar |
| 09/12/2026 | Portfólio: entrou o case Cold Stride (projeto conceito, cold-stride.pages.dev); link do case na home trocado da Netlify para o Cloudflare Pages |
