# Licenças e atribuições

Este documento resume as fontes usadas ou avaliadas. A licença efetiva deve ser conferida no contexto de cada arquivo e de eventuais avisos específicos; não presumimos que todos os arquivos de uma coleção tenham necessariamente a mesma situação.

## Fontes e situação

| Fonte | Licença declarada | Escopo considerado | Situação |
|---|---|---|---|
| Lawnicons | Apache-2.0 | Ícones específicos de aplicativos | **Importados:** vinte SVGs originais em `apps/`; texto da licença em `licenses/Apache-2.0/LAWNICONS.txt` |
| Fluent UI System Icons | MIT | Ícones de sistema/interface | Pendente de seleção |
| Phosphor | MIT | Ícones de interface | Pendente de seleção |
| Iconoir | MIT | Ícones de interface | Pendente de seleção |
| Myna UI Icons | MIT (a confirmar no repositório e nos arquivos selecionados) | Ícones de interface | Pendente de validação |
| Arcticons | CC BY-SA 4.0 para os desenhos; GPL-3.0 para o código do aplicativo | Somente os desenhos estão em consideração | Pendente de seleção e atribuição |

## Lawnicons — 20 ícones importados

Foram importados sem alteração os SVGs de TikTok, WhatsApp, Instagram, Facebook, YouTube, Telegram, Banco do Brasil, Bradesco, C6 Bank, CAIXA Tem, gov.br, iFood, Inter, Itaú, Mercado Pago, Nubank, PagBank, PicPay, Shopee e 99. Cada pasta contém o SVG e seu `metadata.json`, com atribuição a **Lawnicons contributors**, URL do repositório, caminho do arquivo de origem, revisão upstream, licença Apache-2.0, package name e SHA-256.

A revisão upstream registrada é:

`0fc2ec66bb734cc352f3ef2f7fd36b20c1ee9cb7`

O texto integral da Apache License 2.0 está em `licenses/Apache-2.0/LAWNICONS.txt`. A redistribuição deve continuar acompanhada da licença e dos avisos aplicáveis. Se um arquivo NOTICE aplicável for identificado na fonte, seus avisos também deverão ser preservados.

## Regras de conformidade

- **MIT:** preservar o aviso de copyright e o texto da licença junto às cópias ou partes substanciais.
- **Apache-2.0:** fornecer cópia da licença, preservar avisos aplicáveis, marcar arquivos modificados e reproduzir avisos de NOTICE quando existirem.
- **CC BY-SA 4.0:** atribuir criadores, manter avisos fornecidos, indicar modificações e fornecer link/texto da licença. Material adaptado distribuído deve respeitar ShareAlike.
- **GPL-3.0:** não estamos importando o código do aplicativo Arcticons nesta etapa; a licença GPL do código não deve ser confundida com a licença CC BY-SA dos desenhos.

## Marcas e logotipos

Uma licença de copyright de uma coleção não concede automaticamente direitos de marca. Ícones que representem marcas, produtos ou serviços serão avaliados individualmente. A biblioteca não deve afirmar que um ícone é oficial ou endossado pelo titular da marca.

## Registro por arquivo

Cada entrada publicada deve apontar para:
- fonte e URL de origem;
- revisão imutável da fonte;
- autor/crédito quando disponível;
- licença efetiva do arquivo;
- indicação de modificações;
- caminho do arquivo e hash SHA-256.

Consulte também `metadata/sources.json`, `metadata/package-mapping.json` e os metadados em cada pasta de aplicativo.
