# Front-end Humano

**Sites que parecem feitos por um estúdio de design, não por uma IA.**

Uma skill para o [Claude Code](https://claude.com/claude-code) que muda o jeito como o Claude cria interfaces. Em vez do visual de sempre (gradiente roxo, grade de três cards com ícone, emoji de foguete, "Desbloqueie o poder de…"), ele passa a tomar **decisões de design específicas para cada negócio**, como um designer humano faria.

---

## Por que sites de IA têm "cara de IA"

Porque repetem as escolhas mais seguras: são a média de tudo o que existe. Você já viu esta página mil vezes:

- hero centralizado com gradiente roxo e azul;
- três cards com um ícone em cima, um título e um parágrafo;
- emojis no lugar de ícones 🚀 ✨ 💡;
- fonte Inter em tudo;
- textos que serviriam para qualquer empresa.

Esta skill ensina o Claude a reconhecer esses padrões e fugir deles de propósito.

## O que muda

| Antes (padrão de IA) | Com a skill |
|---|---|
| Começa codando direto | Primeiro define uma **direção visual** inspirada em algo do mundo real ligado ao negócio |
| Inter ou Roboto em tudo | **Par tipográfico com personalidade** (Fraunces, Instrument Serif, Bricolage Grotesque, Syne…) e escala com contraste forte |
| Branco puro, preto puro, gradiente roxo | **Paleta própria** com neutros de temperatura e um acento usado com parcimônia |
| Hero → 3 cards → depoimentos → CTA | **Composição editorial**, com assimetria, ritmo e um elemento memorável que só aquele site tem |
| Ícone em cada card, emojis | Ícones só onde ajudam a entender. No lugar dos decorativos: tipografia, números, SVGs próprios, fotos reais |
| Página estática, ou tudo piscando | **Animações com propósito**: revelação ao rolar, microinterações, um ou dois momentos especiais, respeito a `prefers-reduced-motion` |
| "Eleve seu negócio a outro nível" | **Textos específicos**, como o dono do negócio falaria |

## Checklist anti "cara de IA"

Antes de entregar, o Claude confere a página contra uma lista com cerca de 30 sinais típicos de interface gerada por IA, nas categorias visual, estrutura, ícones, texto, animação e acabamento. O que for encontrado é corrigido antes de você ver.

Veja a lista completa em [`references/checklist-anti-ia.md`](skills/frontend-humano/references/checklist-anti-ia.md). Ela também serve para revisar sites que você já tem.

## Qualidade técnica incluída

- HTML semântico e um `h1` por página;
- responsivo de verdade, com o mobile pensado como composição própria;
- acessibilidade com contraste AA, foco visível e navegação por teclado;
- desempenho: animações só em `transform` e `opacity`, fontes otimizadas, imagens com lazy loading;
- todos os estados da interface: hover, foco, ativo, desabilitado, carregando, vazio e erro.

## Instalação

No Claude Code (rode `claude` no terminal):

```
/plugin marketplace add Leo300609/frontend-humano
/plugin install frontend-humano@frontend-humano
```

<details>
<summary>Instalação manual (sem plugin)</summary>

```bash
git clone https://github.com/Leo300609/frontend-humano.git
cp -r frontend-humano/skills/frontend-humano ~/.claude/skills/
```

No Windows (PowerShell):

```powershell
git clone https://github.com/Leo300609/frontend-humano.git
Copy-Item -Recurse frontend-humano\skills\frontend-humano $HOME\.claude\skills\
```
</details>

## Como usar

A skill é acionada sozinha quando você pede algo visual:

```
cria uma landing page para minha cafeteria artesanal
```
```
refaz o visual desse site, tá com cara de IA
```
```
faz um portfólio pra uma fotógrafa de casamentos
```

Na entrega, o Claude explica em duas ou três linhas a direção visual que escolheu e por quê, para você poder ajustar ("mais sóbrio", "menos animação", "usa as cores da minha marca").

Se você já tem identidade visual (logo, cores, fontes), ela manda, e a direção é construída em volta dela.

## Estrutura do repositório

```
frontend-humano/
├── .claude-plugin/
│   ├── plugin.json
│   └── marketplace.json
├── skills/
│   └── frontend-humano/
│       ├── SKILL.md                       # a skill em si
│       └── references/
│           └── checklist-anti-ia.md       # revisão final
├── LICENSE
└── README.md
```

## Personalizando

Tudo é texto em português. Quer adicionar suas fontes favoritas, proibir mais algum clichê ou fixar uma biblioteca de animação? Edite [`SKILL.md`](skills/frontend-humano/SKILL.md) ou o checklist, faça um fork e instale a partir do seu repositório.

## Combina com

**[gerador-de-prompts](https://github.com/Leo300609/gerador-de-prompts)**: transforma uma ideia curta em um prompt completo, com documentação antes do código, segurança, infraestrutura de rede e testes em cada etapa. As diretrizes de design dele seguem os mesmos princípios desta skill.

## Licença

[MIT](LICENSE). Use, modifique e compartilhe à vontade.
