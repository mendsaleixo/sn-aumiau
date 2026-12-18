# AuMiau Pet Shop

Desafio do bootcamp Virada ServiceNow 2, da 4MATT (agosto de 2026). Reconstruí a aplicação em dezembro de 2026 com o PDI ligado a este repositório pelo Source Control: cada commit é uma etapa dos labs.

![Portal /aumiau](docs/prints/lab06_05.png)

## O desafio

Uma rede de pet shops com 8 lojas e e-commerce controlava mais de 3.000 produtos em planilhas e recebia pedidos pelo WhatsApp. O desafio foi levar essa operação para uma aplicação escopada no ServiceNow, do cadastro ao painel de gestão, e depois cumprir seis desafios extras.

## Como funciona

1. O cliente pede o produto pelo portal `/aumiau`, e o endereço é preenchido pela consulta de CEP.
2. O gerente de quem abriu o pedido aprova. Se rejeitar, o pedido é encerrado e quem abriu recebe um e-mail.
3. Aprovado, o pedido entra em atendimento. Se a prioridade for crítica, o time de vendas recebe um e-mail.
4. O time atende pelo workspace, e a gestão acompanha pedidos, produtos e ouvidoria no dashboard.

## O que a aplicação tem

- Aplicação escopada (`x_49127_aumiau_p_0`) com papéis `aumiau_admin` e `aumiau_user`
- Tabelas de categoria e produto, com os 30 produtos importados de uma planilha Excel
- Pedido e Ouvidoria estendendo a Task, com ACLs por papel
- Item de catálogo "Solicitar nova categoria de produto" e Record Producer "Solicitar produto", que grava direto no Pedido
- Fluxo no Flow Designer: o gerente de quem abriu o pedido aprova; se rejeitar, o pedido é encerrado e quem abriu recebe um e-mail. Pedidos críticos avisam o time de vendas por e-mail
- Consulta de CEP no formulário: Client Script, GlideAjax, Script Include e REST Message (ViaCEP)
- Service Portal `/aumiau` com a marca da loja, menu e home próprios, página de produtos e lista de Pedidos
- Dashboard no Platform Analytics e um Workspace de atendimento com a tabela Pedido

## Habilidades

Aplicação escopada · Source Control · Importação de planilha · Extensão da Task · ACLs · Service Catalog e Record Producer · Flow Designer com aprovação · Client Script, GlideAjax, Script Include e REST Message · Service Portal e Branding Editor · Platform Analytics · Workspace

## Etapas

| Lab | O que foi feito |
|---|---|
| [LAB 01](docs/LAB01.md) | Plugin de tradução pt-BR e preferências do usuário |
| [LAB 02](docs/LAB02.md) | Aplicação escopada, papéis, modelo de dados, importação de produtos e menu |
| [LAB 03](docs/LAB03.md) | Catálogo, Record Producer e fluxo para pedidos críticos |
| [LAB 04](docs/LAB04.md) | Service Portal: marca, menu e home |
| [LAB 05](docs/LAB05.md) | Dados de exemplo e dashboard de gestão |
| [LAB 06](docs/LAB06.md) | Os seis extras: confirmação, página de produtos, CEP, workspace, home do portal e aprovação |

Clique no nome do lab para ver o passo a passo com os prints.

## Versão para teste

A aplicação completa está neste repositório e pode ser importada num PDI pelo Source Control (App Engine Studio › Import app), com a URL do repositório e a branch `main`. Categorias, produtos, pedidos e manifestações de exemplo são dados e não vêm junto: numa instância nova, as tabelas começam vazias.

## Decisões

- Dois caminhos no catálogo: o pedido de produto vai direto para a tabela de Pedidos pelo Record Producer, sem carrinho, e a criação de categoria passa por aprovação como item de catálogo (REQ/RITM).
- Pedido e Ouvidoria estendem a Task para herdar numeração, estados, atribuição e SLAs, em vez de recriar esses campos.
- A consulta de CEP usa a ViaCEP no lugar da API dos Correios, que exige contrato.
- A AuMiau tem portal, menu e home próprios; o portal padrão `/sp` não foi alterado.
