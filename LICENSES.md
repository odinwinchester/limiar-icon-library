# Licenças e atribuições

Este documento descreve as licenças das coleções efetivamente importadas e das coleções avaliadas. A licença aplicável a cada arquivo também está registrada no catálogo e no metadado individual. Não presumimos que uma licença de código-fonte se aplique automaticamente aos desenhos ou marcas.

## Estado das coleções

| Fonte | Licença dos assets considerados | Escopo | Situação | Assets |
|---|---|---|---|---:|
| Lawnicons | Apache-2.0 | Ícones específicos de aplicativos | Importados sem modificação; licença e origem registradas | 21 |
| Arcticons | CC BY-SA 4.0 para os desenhos | Ícones específicos de aplicativos | Importados sem modificação; atribuição, revisão e origem registradas | 29 |
| Fluent UI System Icons | MIT | Ícones genéricos de interface/sistema | Excluída por escopo; nenhum asset importado | 0 |
| Phosphor Icons | MIT | Ícones genéricos de interface | Excluída por escopo; nenhum asset importado | 0 |
| Iconoir | MIT | Ícones genéricos de interface | Excluída por escopo; nenhum asset importado | 0 |
| Myna UI Icons | MIT | Ícones genéricos de interface | Excluída por escopo; nenhum asset importado | 0 |
| Simple Icons | CC0-1.0 no repositório; licenças individuais podem variar | Logos de marcas | Avaliada; sem importação enquanto a licença individual de cada logo selecionado não estiver confirmada | 0 |
| WindowsIcons — Templarian | CC BY-ND 3.0 (conforme `WindowsPhone/license.txt`) | Glifos Windows Phone e alguns logos de software | Excluída: sem obras derivadas e com restrição expressa à redistribuição do pacote completo sem contato com o autor | 0 |

Total atual: **50 SVGs**, sendo **21 Lawnicons** e **29 Arcticons**, distribuídos por **37 aplicativos**.

## Lawnicons — 21 ícones importados

Foram importados sem alteração os SVGs de 99, TikTok, WhatsApp, Instagram, Facebook, YouTube, Telegram, Banco do Brasil, Bradesco, C6 Bank, CAIXA Tem, gov.br, iFood, Inter, Itaú, Mercado Pago, Nubank, PagBank, PicPay, Shopee e Discord.

A revisão upstream registrada é:

`0fc2ec66bb734cc352f3ef2f7fd36b20c1ee9cb7`

A licença Apache-2.0 integral está em `licenses/Apache-2.0/LAWNICONS.txt`. Os metadados individuais registram a atribuição a Lawnicons contributors, o repositório, o caminho original, a revisão, o package name, a licença e o SHA-256. Os avisos de copyright, condições da licença e eventuais avisos NOTICE aplicáveis devem acompanhar a redistribuição.

## Arcticons — 29 ícones importados

Foram importados sem alteração os desenhos de Amazon Shopping, Telegram, Banco do Brasil, Discord, Facebook, Messenger, Chrome, Gmail, Google Maps, Instagram, Inter, Itaú, LinkedIn, Mercado Pago, Netflix, Nubank, PayPal, Pinterest, Reddit, Spotify, Shopee, Snapchat, TikTok, X, Uber, Waze, WhatsApp, Wish e YouTube.

A revisão upstream registrada é:

`59b2dd8bb5a4c1338466fb11bffc25b41f4d9992`

A licença dos desenhos é **Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)**. O texto/referência legal está em `licenses/CC-BY-SA-4.0/ARCTICONS-ICONS-LICENSE-URL.txt`; o código-fonte do aplicativo Arcticons está sob GPL-3.0, mas **não foi importado** nesta biblioteca.

Os metadados atribuem os desenhos a Arcticons contributors e apontam para o arquivo original e revisão imutável. Quando o autor individual não está identificado nos metadados upstream, a atribuição permanece no nível dos contribuidores do projeto, sem inventar autoria individual. Redistribuições devem preservar a atribuição, o link da licença e os avisos fornecidos; adaptações distribuídas devem observar a cláusula ShareAlike.

## Coleções excluídas por escopo

Fluent UI System Icons, Phosphor, Iconoir e Myna UI foram avaliadas como bibliotecas de ícones gerais de interface/sistema, não como fontes prioritárias de logos de aplicativos. As licenças MIT e revisões consultadas estão registradas em `metadata/sources.json` e os textos de licença arquivados em `licenses/MIT/`. Nenhum asset dessas coleções foi copiado para `apps/`.

Simple Icons foi avaliada como fonte de logos. Embora o repositório declare CC0-1.0, seu aviso legal ressalva que ícones individuais podem ter licenças próprias. Por isso, nenhum logo foi importado sem confirmação explícita da licença individual ou autorização adequada.

## Regras de conformidade

- **Apache-2.0:** incluir cópia da licença, preservar avisos aplicáveis, reproduzir avisos NOTICE pertinentes e indicar alterações quando houver.
- **CC BY-SA 4.0:** atribuir a fonte/criador quando identificado, preservar avisos, fornecer link para a licença e indicar modificações; adaptações distribuídas devem respeitar ShareAlike.
- **MIT:** preservar aviso de copyright e texto da licença junto a cópias ou partes substanciais.
- A licença de copyright de uma coleção **não concede automaticamente direitos de marca**. A biblioteca não afirma que os ícones são oficiais nem que existe endosso dos titulares das marcas.

## Registro por arquivo

Cada entrada publicada deve apontar para a fonte e arquivo de origem, revisão imutável, atribuição, licença efetiva, indicação de modificações, caminho publicado, package name e hash SHA-256. Consulte `catalog.json`, `metadata/sources.json`, `metadata/package-mapping.json` e os arquivos de metadados em cada pasta de aplicativo.


## WindowsIcons — Templarian (avaliada, não importada)

O projeto WindowsIcons é uma referência visual relevante para a estética Windows Phone e disponibiliza SVGs. Entretanto, seu próprio `WindowsPhone/license.txt` aponta para CC BY-ND 3.0, proíbe obras derivadas e orienta que o pacote completo não seja redistribuído sem contato prévio com o autor. O mesmo arquivo ressalva que logos de terceiros (incluindo Skype, Facebook e Twitter) não estão cobertos pela licença geral. Assim, esta biblioteca registra a fonte apenas para rastreabilidade e referência visual: **nenhum asset foi copiado, alterado, convertido ou incluído**. Qualquer uso futuro de arquivos exige autorização ou licença específica compatível.
