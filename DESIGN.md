---
version: alpha
name: Pareto-Plus-v3
description: Sistema de design da Pareto Plus (marketing digital com IA, foco em mídia paga). Fundo escuro Musgo ou Branco, uma forma Gradient Depths por peça, títulos leves em Plus Jakarta Sans com uma palavra de destaque em Recoleta, logo oficial com o "+" laranja. Marca endossada pela Pareto, com identidade própria: nada do design da Pareto entra aqui.

colors:
  musgo: "#0F2A29"
  profundo: "#061111"
  mata: "#4C605E"
  salvia: "#C9D6CB"
  branco: "#FFFFFF"
  cobre: "#B84A28"
  laranja-logo: "#FD693B"
  on-dark: "#FFFFFF"
  on-dark-soft: "#C9D6CB"
  on-light: "#0F2A29"
  on-light-soft: "#4C605E"
  accent-on-dark: "#C9D6CB"
  accent-on-light: "#B84A28"
  hairline-dark: "rgba(255,255,255,.16)"
  hairline-light: "rgba(15,42,41,.14)"

typography:
  display:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 72px
    fontWeight: 300
    lineHeight: 1.1
    letterSpacing: -0.03em
  h1:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 56px
    fontWeight: 300
    lineHeight: 1.1
    letterSpacing: -0.03em
  h2:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 40px
    fontWeight: 400
    lineHeight: 1.15
    letterSpacing: -0.03em
  h3:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 28px
    fontWeight: 400
    lineHeight: 1.2
  subtitle:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 20px
    fontWeight: 300
    lineHeight: 1.4
  body:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.55
  label:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 1
    letterSpacing: 0.14em
    textTransform: uppercase
  highlight:
    fontFamily: "Recoleta Medium, Fraunces"
    fontWeight: 500
    fontStyle: normal
    letterSpacing: -0.01em

rounded:
  card: 16px
  pill: 999px

spacing:
  xs: 8px
  sm: 16px
  md: 24px
  lg: 48px
  slide-margin: 100px

components:
  button-primary-dark:
    backgroundColor: "{colors.branco}"
    textColor: "{colors.musgo}"
    rounded: "{rounded.pill}"
  button-primary-light:
    backgroundColor: "{colors.musgo}"
    textColor: "{colors.branco}"
    rounded: "{rounded.pill}"
  button-secondary:
    backgroundColor: transparent
    textColor: "currentColor"
    rounded: "{rounded.pill}"
  chip:
    textColor: "{colors.accent-on-dark}"
    rounded: "{rounded.pill}"
  card:
    rounded: "{rounded.card}"
---

# Pareto Plus v3 · DESIGN.md

> Cópia do padrão de design da Pareto Plus. Fonte única: `skynet-nucleo/conhecimento/modelos/DESIGN-pareto-plus.md` (Victor, 11/12/2026). Divergiu: vale a fonte única.

Formato do repositório [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) (MIT), preenchido com a identidade v3 da Pareto Plus (vigente desde 10/11/2026, regra 049). Fonte dos valores: kit "Pareto Plus - Kit dos escritórios" (`Pareto Plus - Tokens.css`, manual do licenciado, travas T1 a T16). Todo trabalho visual da Pareto Plus lê este arquivo antes de começar. Material de cliente usa o `DESIGN.md` do cliente (modelo `DESIGN-cliente.md`), nunca este.

Decisão do Victor, 11/12/2026: este arquivo é o padrão de design em todos os repositórios, IAs e no time. Teste A/B de 11/12 (post "ChatGPT cita o site"): a versão feita com este arquivo foi a preferida.

## Overview
Dois temas, sem meio-termo: **escuro** (Musgo, com Profundo no fim do degradê) e **branco**. Cada peça tem uma só forma Gradient Depths, grande, ocupando a base ou as bordas; o conteúdo fica na área limpa. A voz visual é editorial e calma: títulos leves, muito ar, um destaque por título, número grande como herói. O tom é de consultoria enterprise com tecnologia, não de anúncio.

O que a versão com DESIGN.md faz diferente da feita sem ele (teste de 11/12):
- Alterna escuro e branco peça a peça (ritmo), em vez de repetir o mesmo fundo.
- Número-herói em Recoleta, na cor de destaque do fundo (Sálvia no escuro, Cobre no branco), em tamanho de impacto.
- Logo oficial no canto superior esquerdo e um chip em pílula (rótulo da peça) no canto superior direito.
- Forma Gradient Depths na base, cobrindo a borda inteira, com o texto na área limpa acima.
- Card com borda fina (hairline), sem sombra; sem moldura pesada.

## Colors
Só as sete cores abaixo. Qualquer tom fora delas é erro.

| Cor | Hex | Papel |
|---|---|---|
| Musgo | `#0F2A29` | base escura principal; texto sobre branco |
| Profundo | `#061111` | fim do degradê tonal, sombra, superfície escura |
| Mata | `#4C605E` | verde médio; texto secundário no branco, superfície de apoio |
| Sálvia | `#C9D6CB` | destaque no escuro; texto secundário no escuro. Nunca sobre branco |
| Branco | `#FFFFFF` | base clara; texto no escuro. Nunca cinza-claro |
| Cobre | `#B84A28` | destaque no branco. Nunca sobre escuro |
| Laranja | `#FD693B` | só o "+" do logo. Nunca em texto, botão, fundo, forma ou ícone |

- Proporção no escuro: 60% Musgo/Profundo, 25% Branco, 12% Mata/Sálvia, 3% destaque. No claro: 60% Branco, 25% Musgo, 12% Mata/Sálvia, 3% Cobre.
- Único degradê permitido: tonal, Musgo para Profundo. Destaque sempre em cor sólida.
- Texto: Branco no escuro, Musgo no branco, nunca preto.
- Bordas: `rgba(255,255,255,.16)` no escuro, `rgba(15,42,41,.14)` no claro.
- Estado de app (erro `#b3261e`, sucesso `#1a7a44`, alerta `#8a6100`): o kit não cobre; só em interface de produto, nunca em peça de marca.

## Typography
- **Plus Jakarta Sans** (Google Fonts) em título e corpo. Título peso 300 a 400, espaçamento -0,03em. Rótulo em caixa alta, 12 px, peso 600, 0,14em.
- **Recoleta Medium**, sem itálico, só na palavra ou expressão de destaque (uma por título) ou no número-herói. Sem a Recoleta, **Fraunces** 500 (Optical Size 72). Nunca outra serifa. Recoleta em título inteiro é erro.
- Escala: Display 72/48, H1 56/40, H2 40/32, H3 28/24, Subtítulo 20/18, Corpo 16 a 18, Rótulo 12 (desktop/celular). Arte de feed (1080 px): título 64 a 96 px, corpo acima de 32 px. Slide (1920×1080): corpo mínimo 24 pt, nota 18 pt.
- Título sem ponto final, sem travessão, sem exclamação, sem emoji.

## Layout
- Slide 16:9 em 1920×1080, margem lateral de 100 px, logo no topo esquerdo, rodapé com fonte do dado.
- Feed 4:5 em 1080×1350; Story e Reels em 1080×1920 (zona segura y 300 a 1620); LinkedIn 1:1 em 1080×1080.
- Cinco fundos e nenhum outro: Musgo, Branco, Sálvia (apoio, texto Musgo), Profundo (degradê tonal) e uma forma Gradient Depths full-bleed.
- Espaço vazio com função: o ar organiza a leitura. Vazio sem função se corrige com composição ou comentário curto útil.
- Um slide, uma conclusão. Título é a conclusão, não o nome da métrica.

## Elevation & Depth
Profundidade vem do degradê tonal e da forma, não de sombra. Card: borda fina, raio 16 px, fundo igual ao da peça ou Musgo translúcido; sem sombra. Cards de métrica sobre foto: Musgo translúcido com borda fina Sálvia.

## Shapes
**Gradient Depths** é a assinatura: degraus, faixas e barras com gradiente luminoso e granulado. Arquivos `gd-faixas`, `gd-foco`, `gd-escada`, `gd-onda`, `gd-banner-degraus`, `gd-banner-degrade`. Uso: faixas para capa, foco para fecho ou logo, escada para resultado e crescimento (na base), onda para movimento, banners para topo ou base de LinkedIn e e-mail. Regras: uma forma por peça; nunca miniatura em card, nunca recolorida, nunca duas, nunca texto sobre a área de maior contraste. **Trilha de pontos que viram "+"**: uma por peça, na cor de destaque do fundo.

## Components
- Botão e chip em pílula (raio 999 px). Primário: Branco sobre Musgo no escuro, Musgo sobre Branco no claro. Secundário: contorno fino. Nunca laranja.
- Ícones outline, traço 1,5 px (Lucide): Branco ou Sálvia no escuro, Musgo no branco.
- Logo: arquivo oficial, `pareto-plus-logo-light` no escuro e `-dark` no branco; largura mínima 100 px; respiro igual à metade da altura do logo. Nunca só o ícone, nunca recolorido, esticado, com sombra, nem o logo da Pareto. Escritório licenciado usa o modelo oficial com o nome embaixo.
- Número-herói: valor em Recoleta na cor de destaque, rótulo em caixa alta acima, frase de leitura embaixo em peso 300, fonte do dado no rodapé (`Fonte: <origem>, <data>`).
- Foto: real, cor natural, luz natural, lado menor a partir de 1080 px, com autorização de imagem. Nunca ilustração de IA nem pessoa gerada.
- Tabela: cabeçalho Musgo com texto Branco, linhas com borda fina, sem zebra colorida.

## Do's and Don'ts
Faça:
- Abrir pelo modelo oficial e trocar só título, texto curto, foto, data e número com fonte.
- Um destaque por título, na cor certa do fundo; uma forma por peça; logo pela regra do fundo.
- Conferir a peça a 390 px e a 1440 px (site e HTML) ou no tamanho final (arte) antes de entregar.

Não faça:
- Azul-escuro da Pareto `#11161E`, Jost, serifa fina, linho ou bege, lima, neon, roxo, degradê colorido, preto puro, branco acinzentado `#F2F2F2`.
- Laranja fora do "+" do logo; Sálvia no branco; Cobre no escuro; destaque em degradê.
- Elementos granulados `el-*` e `frame-*` da Pareto; mascote, 3D ou foto da Pareto; QR em arte de tela.
- Prometer resultado, citar concorrente, número sem fonte (travas T2, T12, T13 do kit).

## Responsive Behavior
Site e HTML: largura de leitura até 1200 px, 4 colunas no desktop, 1 no celular; alvo de toque mínimo 44 px; título cai do tamanho desktop para o mobile da escala. Deck em HTML mantém palco fixo 1920×1080 escalado para a tela; material lido sozinho no celular vai em documento de rolagem, não em deck. Impressão e PDF: página 1920×1080, sem controles.

## Agent Prompt Guide
Cole no início de qualquer pedido visual:

```
Siga o DESIGN.md da Pareto Plus v3 (este arquivo). Só as sete cores. Plus Jakarta Sans 300 nos títulos, uma palavra de destaque em Recoleta (Fraunces se faltar) na cor Sálvia no escuro ou Cobre no branco. Logo oficial, nunca recriar. Uma forma Gradient Depths full-bleed por peça, texto na área limpa. Alterne fundo escuro e branco. Sem sombra, card com borda fina. Sem travessão, emoji, ponto final no título. Número só com fonte.
```

Ordem de montagem: fundo → destaque certo para o fundo → logo pela regra do fundo → uma forma → conteúdo real → revisão (`regua-visual-pareto-plus`).

## Arquivos oficiais e modelos
- Kit, tokens, logos, formas e fontes: pasta "Pareto Plus - Kit dos escritórios" do Drive (cópia local em `pareto-plus/marca/`, fora do git).
- Modelos HTML: `runtime/claude/global/skills/documento-pareto/modelos/` (slides e documento de rolagem).
- Ficha de cliente: `conhecimento/modelos/DESIGN-cliente.md`.

## Lacunas conhecidas
- Cores de estado do app não vêm do kit (decisão pendente do Victor).
- Recoleta é fonte licenciada: sem o arquivo do kit, use Fraunces.
- O kit traz modelos PPTX e PDF de consulta; o HTML deste repositório é a versão para IA e navegador.
