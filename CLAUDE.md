# Portfólio da Joyce Lucena — contexto do projeto

## O que é
Site de portfólio de Direção de Arte / Design (Joyce Lucena). Estética ousada/experimental
(referências Puulsa/Kuumba). Idioma: **português (Brasil)**.

## Arquivos
- **Versão branca.dc.html** — versão CLARA (padrão do site). Fundo #e9e9e9-ish claro, texto #202020.
- **Versão preta.dc.html** — versão ESCURA. Fundo #202020, texto #e9e9e9.
- Accent (as duas versões): magenta **#f528a3**.
- **Modelos.dc.html** — propostas iniciais, NÃO usado.
- **uploads/** — imagens e vídeos reais dos projetos.

> As duas versões devem ser mantidas EM PARALELO: quase toda edição precisa ser
> aplicada nos dois arquivos (só mudam as cores de fundo/texto). O toggle Claro/Escuro
> no canto superior direito da navbar é um link entre os dois arquivos.

## Tipografia
- Títulos/corpo: **Bricolage Grotesque** (Google Fonts). Sem itálico forçado (a fonte não tem itálico real).
- Etiquetas/labels: **Ubuntu Mono**, caixa alta, letter-spacing.

## Estrutura / seções
- Intro de abertura (asterisco girando + barra de progresso 0→100%, depois revela o site).
- Headline com animação em cascata.
- Marquee de serviços.
- Grid "Trabalhos recentes" com 10 blocos de projeto. Capas aplicadas via JS
  (atributo `data-cover` + `observeReveals()`), NÃO via `<img src="{{hole}}">`
  (isso causava erro de fetch do placeholder durante o streaming).
- Reveal no scroll (`.reveal` + IntersectionObserver).
- Rodapé simplificado: só "Direção de Arte", sem redes sociais.
- Toggle Claro/Escuro na navbar (substituiu o antigo botão "DISPONÍVEL ✦").

## Projetos (10 no total)
Projetos reais já integrados com case study completo (imagens em uploads/):
- **Gastronight** — 16 imagens.
- **Bloquinho** — case com caixa (mockup + planificação), OOH (panfleto/outdoor),
  palco/evento, lambe-lambe, e um vídeo de stories (`uploads/Bloquinho Stories.mp4`,
  autoplay/loop/muted).
- **Pôr do Samba**.
Demais projetos podem ter placeholders texturizados aguardando material.

## Convenções de layout do case study
- Imagens em grids `display:grid` com `gap:2px`, ocupando largura total.
- Proporções assimétricas (ex: `grid-template-columns:1.75fr 1fr`) para ritmo visual.
- Labels de seção em Ubuntu Mono uppercase, cor magenta #f528a3.
