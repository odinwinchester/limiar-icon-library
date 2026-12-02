# Limiar Icon Library

Catálogo independente de ícones para o launcher **Limiar**.

Este repositório é separado do aplicativo e do repositório de releases. A biblioteca será consultada pelo estilo **Personalizado** do Limiar; os ícones escolhidos poderão ser armazenados em cache no dispositivo para uso offline.

## Estrutura

- `catalog.json`: índice pesquisável dos ícones e das coleções.
- `apps/`: ícones específicos de aplicativos, organizados por identificador.
- `collections/`: ícones provenientes de coleções externas, separados por origem.
- `LICENSES.md`: licenças, atribuições e regras de redistribuição.

## Estado inicial

A estrutura está sendo preparada. Nenhum pacote externo foi copiado para este repositório ainda. Cada coleção e cada conjunto de arquivos deverá passar por verificação de licença, atribuição, formato e integridade antes de ser publicado.

## Integridade

Cada entrada de ícone no catálogo deverá informar um hash **SHA-256** do arquivo. O Limiar poderá conferir esse hash depois do download, antes de aplicar ou armazenar o ícone.

## Formato do catálogo

O arquivo `catalog.json` começa com um catálogo vazio e define a versão do formato. Entradas futuras deverão conter, no mínimo:

- identificador estável e nome do aplicativo;
- package name Android, quando aplicável;
- variante/estilo do ícone;
- caminho relativo do arquivo;
- origem e licença;
- SHA-256 do conteúdo.

Consulte [LICENSES.md](LICENSES.md) antes de adicionar arquivos.
