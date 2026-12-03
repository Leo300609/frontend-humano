---
name: frontend-humano
description: Cria sites, landing pages, interfaces e componentes front-end com visual de estúdio de design humano, sem cara de "feito por IA": tipografia com caráter, paleta própria, layouts editoriais, animações com propósito e zero clichês de IA (gradiente roxo, emojis como ícone, grade de 3 cards com ícone, textos genéricos). Use SEMPRE que o usuário pedir para criar, refazer ou melhorar o visual de um site, página, landing page, dashboard, portfólio, tela ou componente de interface, ou disser que algo "está com cara de IA", "está genérico" ou "quero um design mais humano/bonito/moderno", mesmo que não mencione design explicitamente.
---

# Front-end Humano

O objetivo é que quem abrir o site pense "que estúdio fez isso?" e nunca "isso foi gerado por IA". Sites de IA se denunciam porque repetem as mesmas escolhas seguras: são a média de tudo. Design humano é feito de **decisões específicas** para **aquele** negócio. Cada escolha abaixo existe para fugir da média.

## Onde cada regra se aplica

- **Sites e landing pages:** todas as regras abaixo.
- **Dashboards, telas de sistema e componentes:** valem tipografia, cor, ícones, texto, acessibilidade e estados. Não force primeira tela em altura total, visual protagonista, divisões em curva nem escala de landing page; priorize leitura e densidade de informação. Tabelas são bem-vindas para dados.
- **Direção visual manda nas formas:** se a referência escolhida pedir retas e grade rígida (sinalização suíça, jornal, catálogo técnico), siga a referência. As regras de curvas são o padrão quando ela não pede o contrário.

## Antes de codar: defina uma direção

Antes de qualquer código, defina para você mesmo uma direção visual (não precisa parar para pedir aprovação: siga direto e explique a direção na entrega):

- **Referência de mundo real:** de onde vem a estética? Revista impressa, sinalização suíça, embalagem artesanal, interface de equipamento analógico, cartaz de cinema dos anos 70, catálogo de arquitetura... Puxe da área do próprio negócio. Uma padaria pode lembrar papel kraft e carimbo; um escritório de advocacia, papel timbrado e tipografia serifada clássica.
- **Uma ideia memorável:** um elemento que só esse site tem (um cursor customizado, uma grade de fotos que se recompõe, números gigantes, uma linha que costura as seções, uma textura).
- **Tom:** sóbrio, brincalhão, luxuoso, técnico, acolhedor... e mantenha-o em tudo, inclusive nos textos.

Se o usuário já tem marca (cores, logo, fonte), ela manda. A direção se constrói em volta dela.

## Tipografia: onde mais se ganha

- Escolha um par com personalidade: uma fonte de títulos marcante + uma de texto bem legível. Boas fontes gratuitas para fugir do óbvio: Fraunces, Instrument Serif, DM Serif Display, Playfair Display, Bricolage Grotesque, Space Grotesk, Syne, Clash Display/General Sans/Satoshi (Fontshare), Manrope, Outfit, IBM Plex, JetBrains Mono para detalhes.
- Evite Inter, Roboto, Arial ou fonte do sistema como única fonte do site: é a assinatura do padrão de IA.
- Use escala tipográfica com contraste forte: títulos realmente grandes (`clamp()` para fluidez), texto confortável (16–18px no celular, 18–20px no desktop; linha de 1.5–1.7, 60–75 caracteres por linha).
- Detalhes que parecem humanos: `letter-spacing` ajustado em títulos grandes (levemente negativo), versalete ou caixa-alta com espaçamento em rótulos pequenos, números tabulares em dados, `text-wrap: balance` em títulos.

## Cor

- Monte uma paleta própria: 1 cor dominante, 1 de acento usada com parcimônia, e neutros **com temperatura** (off-white creme, preto esverdeado, cinza quente) em vez de `#ffffff` e `#000000` puros.
- Evite o gradiente roxo→azul/rosa, neon sobre fundo escuro genérico e glassmorphism por padrão. Se usar gradiente, que seja sutil, com cores da paleta, ou como textura (grain/noise).
- Defina tudo em variáveis CSS (`--cor-fundo`, `--cor-tinta`, `--cor-acento`...) e confira contraste AA.

## Presença: nada de design fraco ou miúdo

Um site humano e moderno tem **presença**. Ele ocupa a tela com segurança, não fica tímido no meio de um mar de vazio.

- **Primeira dobra (hero) é uma composição completa:** ocupa pelo menos a altura da tela (`min-height: 100svh` ou perto disso) e tem **dois protagonistas que se equilibram**: o título e um visual forte (ilustração SVG grande, composição de fotos, objeto gráfico da marca, mockup) ocupando de 40% a 60% da largura no desktop. O visual é grande e está ancorado na composição, não é um enfeite pequeno num canto. No celular, o visual também aparece na primeira tela (entre o título e o texto, ou atrás do título), não empurrado para baixo.
- **Escala generosa:** no desktop, texto de corpo de 18–20px, subtítulos de 22–28px, botões grandes (altura de 52–60px, padding horizontal generoso), cards e imagens grandes. Containers largos (1200–1400px) e seções que usam a largura toda quando faz sentido (faixas coloridas, imagens de ponta a ponta).
- **Cada seção tem um visual protagonista**, não só texto em lista. Uma seção de "números" vira números gigantes sobre formas coloridas, não uma tabela com linhas finas.
- **Profundidade e camadas:** elementos que se sobrepõem (uma foto sobre uma forma colorida, um selo sobre a borda de uma imagem), sombras suaves e longas, texturas (grain), fundos que mudam de cor entre seções com transição curva.

## Formas: nada quadrado e duro

Layout feito só de retângulos retos, tabelas e linhas finas parece planilha. Prefira formas com curvas e movimento:

- Cantos arredondados generosos e **variados** (24–48px em painéis grandes, botões em pílula, imagens com máscaras curvas ou em arco usando `border-radius` assimétrico ou `clip-path`).
- Divisões entre seções com curvas, ondas ou arcos em SVG, em vez de uma linha reta.
- Formas orgânicas e círculos da identidade como fundo de elementos, elementos levemente rotacionados, selos circulares, textos em curva (`textPath` em SVG).
- Cartões, listas e cardápios sempre com cantos arredondados e destaque visual, nunca linhas de tabela nem cartões de canto reto.
- Linhas retas e grades rígidas só como contraponto pontual, nunca como a estrutura principal do site.

## Composição: nada jogado, nenhum buraco

- **Sem zonas mortas:** em cada tela (especialmente a primeira), olhe a composição inteira. Se um lado tem um título enorme e o outro está vazio, a composição está quebrada. Equilibre com o visual protagonista.
- **Tudo ancorado:** cada elemento se alinha a outro (mesma linha de base, mesma coluna, mesma borda) ou está deliberadamente sobreposto. Nenhum elemento pequeno solto num canto.
- Use CSS Grid para compor de verdade: áreas nomeadas, colunas assimétricas (ex.: 7/5), elementos que atravessam colunas.
- Fuja da sequência "hero centralizado → 3 cards com ícone → depoimentos → CTA". Varie a estrutura de cada seção.
- Ritmo: alterne seções cheias e respiradas, cores de fundo, e alinhamentos. Espaço em branco é intencional, entre blocos, não um buraco dentro de um bloco.
- Detalhes de acabamento: numeração de seções, legendas, rótulos, selos.
- Hierarquia clara: em cada seção, o olho sabe para onde ir primeiro.

## Ícones e imagens

- **Nunca use emojis como ícones** em interface.
- Não coloque um ícone em cima de cada card ou de cada item de lista por reflexo: é o clichê mais reconhecível de IA. Use ícones só onde ajudam a entender (navegação, ações). Quando usar, uma família só, traço consistente, tamanho discreto. Prefira Phosphor, Tabler ou ícones desenhados em SVG para o projeto, em vez do conjunto padrão de sempre.
- Em vez de ícones decorativos: números grandes, tipografia, pequenas ilustrações SVG próprias, fotos reais (ou placeholders bem indicados para o usuário trocar), formas geométricas da identidade, texturas.
- Imagens com tratamento consistente (mesmo recorte, filtro ou moldura), `alt` descritivo, `loading="lazy"`, formatos modernos.

## Animação e interação

Animação boa é a que você sente mas não nota. Ela guia o olho e dá retorno.

- **Entrada das seções:** revelação suave ao rolar (opacidade + deslocamento curto de 12–24px, 400–700ms, `cubic-bezier(.2,.7,.2,1)` ou similar), com escalonamento entre itens.
- **Microinterações:** botões com resposta de hover e de clique (leve escala/deslocamento, sublinhado que cresce), campos de formulário com foco bonito e validação animada, links com transição.
- **Momentos especiais (1 ou 2 por site, não em tudo):** título com letras entrando em sequência, imagem com parallax sutil, contador numérico, marquee, cursor customizado, transição entre páginas.
- Ferramentas: CSS (`transition`, `@keyframes`, `animation-timeline: view()` quando suportado), IntersectionObserver, ou Motion/GSAP quando o projeto pedir algo mais elaborado.
- Anime só `transform` e `opacity` para manter 60fps.
- **O conteúdo nunca depende da animação para existir.** Ele é visível por padrão; o JavaScript adiciona a classe que esconde e revela só depois de carregar (ex.: `document.documentElement.classList.add('js')` e o estado escondido em `.js .revelar`). Assim, se o script falhar ou o observador não disparar, a seção não fica em branco.
- Sempre respeite `@media (prefers-reduced-motion: reduce)` desligando ou reduzindo os movimentos.

## Texto (copy)

Texto genérico denuncia IA tanto quanto o visual.
- Nada de "Desbloqueie o poder de...", "Eleve seu negócio a outro nível", "Soluções inovadoras", "Bem-vindo ao futuro de...".
- Escreva como o dono do negócio falaria: específico, concreto, com números e detalhes ("Corte + barba em 40 min, sem precisar marcar no WhatsApp").
- Títulos curtos e com opinião. Se faltar informação real, use um texto plausível e específico e avise o usuário para revisar.

## Qualidade técnica (não negociável)

- HTML semântico (`header`, `nav`, `main`, `section`, `footer`), um `h1` por página.
- Responsivo de verdade: pense o mobile como composição própria, não só empilhando colunas.
- Acessibilidade: contraste AA, foco visível e estilizado, navegação por teclado, `aria-label` onde precisa.
- Desempenho: fontes com `font-display: swap` e preconnect, imagens otimizadas, nada de bibliotecas pesadas sem necessidade.
- Estados completos para o que existir na interface: hover, foco e ativo sempre; desabilitado, carregando, vazio e erro onde houver formulários, listas ou dados.

## Revisão final: o teste do "cheiro de IA"

Antes de entregar, leia `references/checklist-anti-ia.md` e passe a página por ele. Se encontrar algum item, corrija antes de mostrar ao usuário.

**Olhe a página de verdade.** Se você tem um navegador disponível (prévia, browser, Playwright), abra a página em **1440px** e em **390px** de largura, tire captura de cada seção rolando até o fim e confira: a primeira tela está cheia e equilibrada? Tem alguma zona vazia, elemento solto ou seção em branco? O visual tem presença ou parece miúdo? Corrija e olhe de novo. Muitos problemas de composição só aparecem assim. Se o navegador perder o tamanho emulado ao navegar, defina o tamanho de novo depois de cada navegação; para as capturas, desligue temporariamente `scroll-behavior: smooth` para a rolagem parar no lugar certo.

## Entrega

- Em 3–5 linhas: a direção visual escolhida, a referência de mundo real e o elemento memorável, e por quê, para o usuário poder ajustar.
- Se faltaram dados reais (endereço, preços, horários, nomes, fotos), use valores plausíveis e específicos no site e **liste-os** na entrega para o usuário revisar e trocar.
