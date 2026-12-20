# Far Far West — Build Planner

Planejador de builds para o jogo **Far Far West**: escolha 3 Spells e o site monta Hero, armas, Jokers, upgrades e estratégia, com ícones do jogo.

Site estático: um único `index.html`, sem build e sem dependências.

## Publicar no GitHub Pages (para ver as imagens)
1. Crie um repositório novo no GitHub (ex.: `far-far-west-build-planner`).
2. Envie os arquivos desta pasta (`index.html`, `README.md`, `.nojekyll`) para a branch `main`.
3. Em **Settings → Pages**, em *Build and deployment*, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`, e salve.
4. Em 1 a 2 minutos o site abre em `https://SEU-USUARIO.github.io/far-far-west-build-planner/`.

Para testar localmente, basta abrir o `index.html` no navegador.

## Atualizar os dados
Tudo fica no bloco `<script>` do `index.html`:
- `SP`: Spells (id, nome, escola, nível, cooldown, efeito, flags de combo).
- `PRI` / `SEC`: armas primárias e secundárias.
- `JK`: Jokers (grupo, nome, raridade, custo em slots, efeito, requisito de arma).
- `UP`: upgrades (nome, nível máximo, bônus por nível); `CAP`: slots de Joker.
- `SPH`, `WPH`, `IMG`, `UPI`: endereços das imagens.
- `combos()`: regras de sinergia; `pickWeapons()`: heurística de escolha.

## Limites conhecidos
- Spells (30) e armas (14) vêm do Bloxodes; Jokers, Hero, Mount, Granada e limites de upgrade vêm de uma build de exemplo do Wikily. Faltam os outros 141 Jokers, Heroes e Mounts, e Prestige e custos em ouro estão pendentes.
- As recomendações são heurísticas, não garantem a melhor build.

## Imagens e licenças
Os ícones são carregados direto do Wikily e do Bloxodes (hotlink) e pertencem aos donos do jogo e dos sites. Verifique os termos antes de divulgar o projeto; se preferir, baixe as imagens para uma pasta `assets/` e troque os endereços no `index.html`.
