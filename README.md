# Checklist Anti-Violação — TikTok Shop

Checklist gratuito e de **código aberto** para afiliadas e afiliados da TikTok Shop conferirem um vídeo **antes de postar e vincular o produto**.

Ele nasceu de penalidades reais: vídeos reprovados por divergência entre a peça do vídeo e a foto do anúncio (amarração diferente, laço no lugar errado, costura inventada, botão a mais) e por "quadro estático" em vídeos lentos demais. Cada item do checklist corresponde a um erro que já custou pontos de violação a uma conta real.

## O que ele confere

1. **A peça é idêntica à foto do anúncio** — cor, comprimento, alças, decote, busto, amarração/laços, botões, cinto/fivela/zíper/bolsos, estampa, fenda e recortes.
2. **Frente e costas** — costas conferidas contra a foto das costas; sem foto das costas, o vídeo não vira; cabelo não esconde detalhes.
3. **Movimento e edição** — movimento contínuo, velocidade em 1.0x ou mais (nunca 0.6x/0.7x) e conferência do vídeo inteiro antes de aprovar.
4. **Regras por formato** — desfile com modelo, demonstração na cama (POV) e POV unboxing, cada um com suas regras próprias.
5. **Publicação e vínculo** — versão já penalizada não é revinculada, rótulo de IA ativado e pré-verificação da plataforma antes de vincular.

Itens marcados como **CRÍTICO** bloqueiam o veredito: enquanto faltar um crítico, o resultado é **NÃO POSTAR**.

## Comparador de imagens e análise com IA

A página também traz um **comparador visual**: você sobe a foto real do produto e a imagem gerada, vê as duas lado a lado e sobrepostas com um controle deslizante — diferença de alça, amarração, comprimento e detalhes aparece na hora. Tudo roda no seu navegador; nenhuma imagem é enviada para servidor.

Para uma **análise automática detalhe por detalhe**, a página inclui um prompt pronto: copie, cole no ChatGPT ou no seu agente de IA e anexe as duas fotos (primeiro a real, depois a gerada). O prompt manda a IA listar divergências críticas e leves, contar botões um a um e dar o veredito — sem presumir detalhe que não dá para ver. Uma página estática gratuita não enxerga imagens sozinha; quem faz a análise de visão é a IA que recebe as fotos.

## Como usar

Sem instalar nada e sem servidor: baixe o projeto e abra o arquivo `index.html` no navegador (funciona no celular e no computador, inclusive offline). Suas marcações ficam salvas no próprio navegador.

Também pode ser publicado de graça em qualquer hospedagem estática (GitHub Pages, Netlify, Vercel).

## Como rodar localmente (opcional)

```bash
# qualquer servidor estático serve, por exemplo:
python3 -m http.server 8000
# abra http://localhost:8000
```

## Estrutura

```
index.html      → a ferramenta completa (HTML + CSS + JS em um arquivo só)
docs/regras.md  → explicação de cada regra e do erro real por trás dela
CHANGELOG.md    → histórico de versões
CONTRIBUTING.md → como contribuir
LICENSE         → licença MIT
```

## Aviso

Ferramenta comunitária de apoio à conferência manual. Não é um produto oficial, não tem vínculo com TikTok, ByteDance ou OpenAI e **não garante** aprovação na pré-verificação da plataforma — as regras oficiais da TikTok Shop são sempre a referência final.

## Contribuindo

Achou um erro que já causou violação e não está no checklist? Abra uma issue ou um pull request — veja [CONTRIBUTING.md](CONTRIBUTING.md). Relatos de casos reais (sem dados pessoais) são a matéria-prima deste projeto.

## Licença

[MIT](LICENSE) — use, copie, adapte e compartilhe, inclusive comercialmente, mantendo o aviso de direitos autorais.
