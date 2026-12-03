# Limiar Icon Library

Catálogo independente de ícones para o launcher **Limiar**.

Este repositório é separado do aplicativo e do repositório de releases. O launcher consulta o catálogo quando o usuário escolhe o estilo **Personalizado**. Somente os ícones selecionados são baixados; depois podem ficar em cache no dispositivo e funcionar offline.

## Organização

- `catalog.json`: índice consumido pelo launcher.
- `metadata/sources.json`: origem, revisão, licença e estado de cada coleção.
- `metadata/package-mapping.json`: associação exata entre Android Package Names e IDs dos aplicativos.
- `licenses/`: textos legais e referências de licença.
- `sources/`: arquivos originais de coleções, quando armazenados para auditoria.
- `apps/`: ícones selecionados e seus metadados por aplicativo.

## Identificação dos aplicativos

A identificação principal usa o Android Package Name, não apenas o nome exibido. O catálogo pode associar vários pacotes ao mesmo aplicativo quando houver variantes oficiais confirmadas.

Mapeamentos do primeiro lote Lawnicons, verificados no `appfilter.xml` da fonte:

| Aplicativo | Android package |
|---|---|
| TikTok | `com.zhiliaoapp.musically` |
| WhatsApp | `com.whatsapp` |
| Instagram | `com.instagram.android` |
| Facebook | `com.facebook.katana` |
| YouTube | `com.google.android.youtube` |
| Telegram | `org.telegram.messenger` |
| Banco do Brasil (BB) | `br.com.bb.android` |
| Bradesco | `com.bradesco` |
| C6 Bank | `com.c6bank.app` |
| CAIXA Tem | `br.gov.caixa.tem` |
| gov.br | `br.gov.meugovbr` |
| iFood | `br.com.brainweb.ifood` |
| Inter | `br.com.intermedium` |
| Itaú | `com.itau` |
| Mercado Pago | `com.mercadopago.wallet` |
| Nubank | `com.nu.production` |
| PagBank | `br.com.uol.ps.myaccount` |
| PicPay | `com.picpay` |
| Shopee | `com.shopee.br` |
| 99 | `com.taxis99` |

## Ícones importados

Há vinte e um SVGs originais do Lawnicons em `apps/`: TikTok, WhatsApp, Instagram, Facebook, YouTube, Telegram, Discord e 14 aplicativos brasileiros (Banco do Brasil, Bradesco, C6 Bank, CAIXA Tem, gov.br, iFood, Inter, Itaú, Mercado Pago, Nubank, PagBank, PicPay, Shopee e 99). Os arquivos foram conferidos com os SVGs correspondentes na revisão registrada em `metadata/sources.json`.

Os metadados de cada ícone registram a fonte, arquivo de origem, revisão imutável, licença, atribuição, package name e SHA-256 dos bytes distribuídos. O catálogo usa esses hashes para permitir a verificação do arquivo após o download.

## Regras de importação

Nenhuma coleção será importada em massa sem:

1. confirmar a licença dos arquivos e eventuais exceções por arquivo;
2. preservar avisos de copyright, atribuição e eventuais arquivos NOTICE;
3. registrar origem, revisão e licença no catálogo e nos metadados;
4. verificar formato, dimensões e conteúdo;
5. calcular SHA-256 sobre os bytes exatos publicados.

Arquivos originais, quando armazenados, ficam em `sources/<colecao>/`. Ícones aprovados ficam em `apps/<app-id>/`. Isso evita misturar a coleção original com os arquivos selecionados ou convertidos.

## Marcas

Licenças de copyright de coleções não concedem automaticamente direitos sobre marcas, nomes comerciais ou logotipos. Os ícones são redistribuídos como trabalhos da fonte identificada; a biblioteca não afirma que são oficiais nem que há endosso dos titulares das marcas.

## Estado das demais coleções

Fluent UI System Icons: licença MIT conferida e revisão fixada em `a3de63245b4fa49c30e20d9838593a105affe774`. A coleção contém ícones gerais de interface/sistema, não logos de marcas de aplicativos. A seleção está em andamento; nenhum asset Fluent UI foi importado ainda. Candidatos para avaliação: apps/pastas, grade, início, configurações, busca, fixar/desafixar, editar, excluir, wallpaper/imagem, navegação e ações.

Phosphor, Iconoir, Myna UI Icons e Arcticons permanecem pendentes de seleção e validação individual. A licença do código de um aplicativo não deve ser confundida com a licença de seus desenhos ou assets.
