# ig-repository · instruções para agentes

Para conferir uma imagem e preservar o endereço usado no post, abra [o contrato de trabalho](CONTEXT.md).

Regras gerais da Skynet: AGENTS.md da raiz do repositório skynet-nucleo.

## Antes de abrir PR (padrão Skynet)
Siga o [procedimento do núcleo](https://github.com/victorsantana1995/skynet-nucleo/blob/main/runtime/codex/REVISAO-INDEPENDENTE.md). Um assunto por PR (acima de ~400 linhas, dividir). Corpo do PR em português: começa com `Origem: ordem do Victor | iniciativa | conserto | rotina`, depois Resumo, Evidência, Não quebra, Impacto da mescla.

## Execução
Confirme fatos na fonte. Retome o plano após cada correção, conclua o escopo autorizado e informe prova, pendência e responsável. Após timeout, confira o destino. Com efeito incerto ou confirmado, não repita.

## Revisão e mescla
- Siga [PR e mescla do núcleo](https://github.com/victorsantana1995/skynet-nucleo/blob/main/AGENTS.md#pr-e-mescla), inclusive R3, L22 e exceções expressas. Publicar, pagar ou alterar anúncios exige autorização específica. Sem acesso à regra, não mescle. Sem prova do escopo, suspenda o efeito.

## Code Review Rules
- Aponte só P0 e P1: o que quebra o uso normal, perde ou expõe dado, abre falha de segurança, gasta dinheiro ou envia algo errado. Não aponte P2 ou menor (caso raro, estilo, redação, sugestão).
- Em PR só de Markdown, procure apenas contradição com regra vigente e link quebrado.
- Não repita achado já respondido no PR.

## Design (Victor, 11/12/2026)
Todo trabalho visual (página, tela, peça, e-mail HTML, relatório, deck) lê o `DESIGN.md` da raiz antes de começar. É o padrão de design da Pareto Plus em todos os repositórios, IAs e no time. Fonte única: `skynet-nucleo/conhecimento/modelos/DESIGN-pareto-plus.md`. Material de cliente usa o `DESIGN.md` do cliente. Confira a peça a 390 e 1440 px antes de entregar.
