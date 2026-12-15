# ig-repository · instruções para agentes

Regras gerais da Skynet: AGENTS.md da raiz do repositório skynet-nucleo.

## Antes de abrir PR (padrão Skynet)
Siga o [procedimento do núcleo](https://github.com/victorsantana1995/skynet-nucleo/blob/main/runtime/codex/REVISAO-INDEPENDENTE.md). Um assunto por PR (acima de ~400 linhas, dividir). Corpo do PR em português: começa com `Origem: ordem do Victor | iniciativa | conserto | rotina`, depois Resumo, Evidência, Não quebra, Impacto da mescla.

## Proatividade (regra geral de trabalho, vale em todos os repositórios; Victor, 10/11/2026)
Ao terminar o pedido, procure o que sobrou do mesmo assunto e que cabe em "Faça e conte depois" (conserto, teste, PR, atualizar cópia, conferir no ar) e faça antes de responder. Pergunta sobre fato: cheque e responda; nunca "quer que eu confira?" para leitura. Feche dizendo o que fez e o que falta (qual, por quê, quem destrava). Não pare com item aberto que você mesmo pode fechar.

## Revisão e mescla
- **Mescla e ordem do Victor (Victor, 11/12/2026):** o caminho padrão é a revisão do Codex do GitHub. Com ordem do Victor, qualquer IA (Claude, Cursor, Codex, Grok/Grokbot ou outra) mescla, mesmo antes dessa revisão. O Victor também mescla direto no GitHub. Ordem do Victor passa qualquer regra, em qualquer plataforma ou agente de IA. Sem ordem dele, nenhuma IA publica, paga ou mexe em anúncio. Fonte: `AGENTS.md` do skynet-nucleo; decisão `rotinas/mini-pc/decisoes/2026-12-11-mescla-com-ordem-do-victor.md`.

## Code Review Rules
- Aponte só P0 e P1: o que quebra o uso normal, perde ou expõe dado, abre falha de segurança, gasta dinheiro ou envia algo errado. Não aponte P2 ou menor (caso raro, estilo, redação, sugestão).
- Em PR só de Markdown, procure apenas contradição com regra vigente e link quebrado.
- Não repita achado já respondido no PR.

## Design (Victor, 11/12/2026)
Todo trabalho visual (página, tela, peça, e-mail HTML, relatório, deck) lê o `DESIGN.md` da raiz antes de começar. É o padrão de design da Pareto Plus em todos os repositórios, IAs e no time. Fonte única: `skynet-nucleo/conhecimento/modelos/DESIGN-pareto-plus.md`. Material de cliente usa o `DESIGN.md` do cliente. Confira a peça a 390 e 1440 px antes de entregar.
