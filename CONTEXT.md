# Conferir imagens de uma publicação

Biblioteca de arquivos. O contrato reúne as duas etapas na raiz para manter os caminhos em uso.

## Inputs

- Reference · [Finalidade do acervo](README.md)
- Reference · [Padrão visual](DESIGN.md)
- Working · Parta do caminho exato da imagem aprovada, da revisão de origem e do endereço usado pela publicação.

## Process

1. Confira o arquivo no Git com `git ls-tree REVISAO_DE_ORIGEM -- CAMINHO`, substituindo os dois argumentos pela revisão aprovada e pelo caminho relativo à raiz. Preserve nome, pasta, extensão e maiúsculas. Pare se o caminho não for único ou se a imagem não for pública.
2. Compare a imagem da revisão com a usada pelo post. Para uma edição, verifique também a apresentação a 390 e 1440 px. Não substitua o arquivo referenciado.

## Outputs

Registre a revisão, o caminho, o identificador do arquivo e a conferência do endereço no registro da entrega. Mantenha as imagens separadas das instruções.

## Check

O editor confere que o endereço abre a imagem correta. Pare se o arquivo faltar, se o conteúdo divergir ou se o destino estiver indisponível.

## Retomada

Este acervo é público. Não inclua informações internas, dados pessoais ou material sem autorização. Preserve os endereços existentes. Registre a revisão, a última etapa comprovada, a evidência e a próxima ação com responsável. Retome na primeira pendência.
