# Checklist anti "cara de IA"

Passe a página por esta lista antes de entregar. Cada "sim" é algo para corrigir, exceto quando a direção visual escolhida pede aquilo de propósito. Em dashboards, telas de sistema e componentes, pule os itens que só fazem sentido em landing page.

## Visual
- [ ] O fundo é branco puro ou preto puro sem nenhuma temperatura?
- [ ] Existe gradiente roxo/azul/rosa no hero ou em botões?
- [ ] Glassmorphism (cartões translúcidos com blur) sem motivo na direção visual?
- [ ] Blobs/bolhas desfocadas coloridas no fundo?
- [ ] A única fonte é Inter, Roboto, Arial ou a do sistema?
- [ ] Todos os cantos têm o mesmo `border-radius` grande e todas as sombras são iguais?
- [ ] Tudo está centralizado?

## Estrutura
- [ ] A página segue exatamente: hero centralizado → 3 cards com ícone → depoimentos → CTA → footer?
- [ ] Existe uma grade de cards em que cada card tem ícone no topo + título + parágrafo?
- [ ] Todas as seções têm a mesma largura, o mesmo espaçamento e a mesma estrutura?
- [ ] Não há nenhum elemento memorável que só este site tem?

## Presença e formas
- [ ] Na primeira tela, existe uma área grande vazia ao lado ou abaixo do título?
- [ ] O visual principal do hero é pequeno ou fica num canto em vez de dividir o protagonismo com o título?
- [ ] O texto de corpo está abaixo de 18px no desktop, ou os botões estão pequenos?
- [ ] O conteúdo ocupa uma faixa estreita no centro, com muito vazio nas laterais, numa tela de 1440px?
- [ ] A estrutura principal é feita de retângulos retos, tabelas ou linhas finas (cara de planilha)?
- [ ] As divisões entre seções são todas retas?
- [ ] Há alguma seção só de texto, sem um visual protagonista?
- [ ] Algum elemento está solto, sem se alinhar a nada?
- [ ] Alguma seção fica em branco se o JavaScript ou a animação não rodarem?

## Ícones e imagens
- [ ] Há emojis sendo usados como ícones (🚀 ✨ 💡 🔒 ⚡)?
- [ ] Cada item de lista ou card tem um ícone decorativo por reflexo?
- [ ] Ícones de famílias diferentes misturados?
- [ ] Ilustrações genéricas de "pessoas 3D/flat" sem relação com a marca?

## Texto
- [ ] Aparece "Desbloqueie", "Eleve", "Revolucione", "Potencialize", "Soluções inovadoras", "O futuro de", "Experiência perfeita", "Seamless"?
- [ ] Títulos que serviriam para qualquer empresa?
- [ ] Depoimentos genéricos de "João S., CEO"?
- [ ] Lorem ipsum?

## Animação
- [ ] Nenhuma animação (página estática e sem vida)?
- [ ] Ou o oposto: tudo pulando, girando ou brilhando ao mesmo tempo?
- [ ] Animações de `width`, `top`, `left` em vez de `transform`/`opacity`?
- [ ] Falta tratamento de `prefers-reduced-motion`?

## Acabamento
- [ ] Foco de teclado invisível ou o padrão do navegador sem estilo?
- [ ] Estados de hover/ativo/erro faltando?
- [ ] No mobile, a composição é só tudo empilhado sem cuidado?
- [ ] Contraste abaixo de AA em algum texto?
