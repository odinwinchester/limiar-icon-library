# Limiar Icon Library

Catálogo independente de ícones para o launcher **Limiar**.

Este repositório é separado do aplicativo e do repositório de releases. O launcher consultará o catálogo do estilo **Personalizado**. Ícones escolhidos poderão ser armazenados em cache no dispositivo e usados offline.

## Organização

- `catalog.json`: índice consumido pelo launcher.
- `metadata/sources.json`: registro de origem, licença e estado de importação de cada coleção.
- `metadata/package-mapping.json`: associação entre Package Names Android e IDs de aplicativos da biblioteca.
- `licenses/`: textos e referências legais separados por licença e fornecedor.
- `sources/`: cópias de origem, organizadas por coleção, quando forem necessárias para auditoria.
- `apps/`: ícones selecionados e normalizados, organizados por aplicativo.

## Regra de identificação

O launcher não deve depender apenas do nome visível do aplicativo. A identificação principal será o Android Package Name (por exemplo, `com.zhiliaoapp.musically` para o TikTok internacional). O catálogo poderá associar vários package names ao mesmo app e vários ícones ao mesmo package name.

## Regra de importação

Nenhuma coleção será importada em massa sem:
1. confirmar a licença dos arquivos e eventuais exceções por arquivo;
2. preservar os avisos de copyright e atribuição;
3. registrar a origem e a licença no catálogo;
4. verificar formato, dimensões e conteúdo;
5. calcular SHA-256 de cada arquivo publicado.

Os arquivos originais, quando armazenados, ficam em `sources/<colecao>/`. Os ícones aprovados para o Limiar ficam em `apps/<app-id>/`. Isso evita misturar a coleção original com os arquivos selecionados/convertidos.

## Estado atual

A estrutura e o registro de fontes estão sendo preparados. Ainda não há ícones de terceiros importados para distribuição. A palavra `pending` no registro significa que a coleção aguarda seleção e validação dos arquivos.

## Integridade

Cada ícone publicado deverá ter SHA-256 calculado sobre os bytes exatos do arquivo distribuído. O launcher confere o hash após o download, antes de aplicar ou guardar o arquivo no cache.

## Marcas

Licenças de ícones não concedem automaticamente direitos sobre marcas, nomes comerciais ou logotipos. Marcas e ícones oficiais serão avaliados individualmente e não serão apresentados como oficiais ou endossados pelos respectivos titulares.
