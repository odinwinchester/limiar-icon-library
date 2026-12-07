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
| Discord | `com.discord` |

## Ícones importados

Há 50 SVGs originais importados: 21 do Lawnicons e 29 do Arcticons. O lote Arcticons inclui Amazon Shopping, Telegram, Banco do Brasil, Discord, Facebook, Messenger, Chrome, Gmail, Google Maps, Instagram, Inter, Itaú, LinkedIn, Mercado Pago, Netflix, Nubank, PayPal, Pinterest, Reddit, Spotify, Shopee, Snapchat, TikTok, X, Uber, Waze, WhatsApp, Wish e YouTube. Os 29 arquivos foram copiados sem modificações da revisão registrada em `metadata/sources.json`.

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

A seleção prioriza coleções com ícones de aplicativos e marcas, não bibliotecas genéricas de interface.

| Coleção | Resultado da avaliação | Assets importados |
|---|---|---:|
| Lawnicons | Selecionada; 21 SVGs importados e mapeados | 21 |
| Fluent UI System Icons | Excluída por escopo: ícones genéricos de interface/sistema; licença MIT e revisão registradas | 0 |
| Phosphor Icons | Excluída por escopo: catálogo geral de ícones de interface; licença MIT e revisão registradas | 0 |
| Iconoir | Excluída por escopo: biblioteca geral de ícones de interface; licença MIT e revisão registradas | 0 |
| Myna UI Icons | Excluída por escopo: biblioteca geral de ícones de interface; licença MIT e revisão registradas | 0 |
| Arcticons | Selecionada; 29 SVGs de aplicativos importados, com licença CC BY-SA 4.0 e package names conferidos | 29 |
| Simple Icons | Avaliada; sem importação porque os logos selecionados não tinham licença individual explícita | 0 |
| WindowsIcons — Templarian | Avaliada; excluída por restrição NoDerivatives e condição de redistribuição do pacote; nenhum asset importado | 0 |

As revisões imutáveis e os detalhes de licença estão em `metadata/sources.json`. A licença MIT de Phosphor, Iconoir e Myna foi conferida nos respectivos repositórios oficiais. A pesquisa dessas coleções foi encerrada sem importar assets, pois não atendem ao foco atual.

**Atenção às licenças:** o repositório Simple Icons é CC0-1.0, mas seu próprio aviso legal esclarece que ícones individuais podem ter licenças diferentes. Portanto, não presumimos que todos os logos sejam CC0. Em Arcticons, a licença do código do aplicativo Android não deve ser confundida com a licença dos desenhos; importamos apenas os SVGs de arte sob CC BY-SA 4.0, preservando a atribuição e a referência da revisão.

Nenhuma coleção é importada em massa. Para Simple Icons, a seleção permanece suspensa até que haja licença individual explícita ou autorização clara para cada logo.


**WindowsIcons — Templarian:** a coleção é visualmente relevante por usar a linguagem do Windows Phone, mas a licença indicada pelo próprio projeto é CC BY-ND 3.0 e o arquivo `WindowsPhone/license.txt` pede contato antes de redistribuir o pacote completo. A licença também ressalva logos protegidos de terceiros. Por isso, a coleção foi catalogada como referência visual, mas nenhum arquivo foi copiado, recolorido, convertido ou distribuído. Uma futura importação depende de autorização expressa ou de uma concessão específica compatível.
