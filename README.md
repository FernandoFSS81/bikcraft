# Bikcraft

Página estática de uma loja fictícia de bicicletas elétricas, feita como exercício
de HTML e CSS. A página apresenta a bicicleta **Nimbus Stark** e as vantagens
Bikcraft: motor elétrico, velocidade de 40 km/h e rastreador anti-furto.

Projeto de estudo baseado no exercício Bikcraft do curso de HTML e CSS da Origamid.

## Como visualizar

- **Direto no navegador:** baixe o projeto e abra o arquivo `index.html` com dois cliques.
- **Servidor local:** dentro da pasta do projeto, rode `python3 -m http.server` e
  acesse `http://localhost:8000`.
- **GitHub Pages:** em *Settings → Pages*, selecione a branch `main` e a pasta
  raiz (`/root`).

## Estrutura de arquivos

```text
bikcraft/
├── index.html   # Estrutura da página (header, nav, main, sections, footer)
├── style.css    # Estilos, layout em grid e responsividade
├── img/
│   ├── bikcraft.svg    # Logotipo
│   ├── bicicleta.jpg   # Foto da Nimbus Stark
│   ├── eletrica.svg    # Ícone do motor elétrico
│   ├── velocidade.svg  # Ícone do velocímetro
│   └── rastreador.svg  # Ícone do rastreador
└── README.md
```

## Tecnologias

- HTML5 e CSS3 puros — sem JavaScript, frameworks, dependências ou build tools.

## O que foi melhorado

- **HTML semântico:** a página usava só `<div>`; agora usa `<header>`, `<nav>`,
  `<main>`, `<section>`, `<ul>`/`<li>` e `<footer>`, com hierarquia correta de
  títulos (`h1` → `h2` → `h3`).
- **Links do menu corrigidos:** os links tinham `href=""` (vazio) e não levavam
  a lugar nenhum. Agora apontam para as seções da própria página
  (`#sobre`, `#vantagens`, `#contato`) e o botão “Ver Mais” rola até as vantagens.
  O link “Lojas” foi removido porque a página não tem nenhuma seção de lojas —
  um link sem destino confunde quem navega.
- **Textos corrigidos:** “equipe.Ela” → “equipe. Ela”, “imaginaveis” →
  “inimagináveis”, “Bikcraft.Alguns” → “Bikcraft. Alguns Direitos Reservados.”,
  “Bicicletas Feitas a Mão” → “Bicicletas Feitas à Mão” e “40 Km” → “40 km/h”.
- **CSS quebrado corrigido:** o subtítulo tinha `color: rgba 0,0,0,0.2;`
  (faltava o parêntese), então o navegador ignorava a cor. Agora é
  `color: rgba(0, 0, 0, 0.45);` — cinza um pouco mais escuro para melhorar o contraste.
- **Responsivo de verdade:** antes o layout de duas colunas quebrava no celular.
  Agora, até 900 px, tudo vira uma coluna só (introdução, foto, subtítulo e
  vantagens), e até 600 px o menu empilha em vertical. O detalhe vermelho, que
  ultrapassava a borda da tela, é escondido no celular.
- **Acessibilidade:** `lang="pt-BR"`, `alt` descritivo em todas as imagens
  (os ícones estavam com `alt=""`), foco visível nos links e no botão, botão com
  vermelho mais escuro para o texto branco ter contraste suficiente, rolagem
  suave e respeito a `prefers-reduced-motion`.
- **Organização do CSS:** seletores duplicados e valores contraditórios
  (`margin: 0` e depois `margin-top: 60px` no `body`) foram limpos, e o arquivo
  foi dividido em seções comentadas (cabeçalho, conteúdo, rodapé, responsivo).
