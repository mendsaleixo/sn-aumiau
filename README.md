# AuMiau Pet Shop

Desafio do bootcamp Virada ServiceNow 2, da 4MATT (agosto de 2026).

![Portal /aumiau](docs/prints/lab06_05.png)

## O desafio

Uma rede de pet shops com 8 lojas e e-commerce controlava mais de 3.000 produtos em planilhas e recebia pedidos pelo WhatsApp. O desafio foi levar essa operação para uma aplicação escopada no ServiceNow, do cadastro ao painel de gestão, e depois cumprir seis desafios extras.

## Como funciona

1. O cliente pede o produto pelo portal `/aumiau`, e o pedido entra direto na tabela de Pedidos.
2. O gerente de quem abriu o pedido aprova. Se rejeitar, o pedido é encerrado e o cliente é avisado.
3. Aprovado, o pedido entra em atendimento. Se a prioridade for crítica, o suporte recebe um e-mail.
4. A equipe atende pelo workspace, e a gestão acompanha pedidos, produtos e ouvidoria no painel.

## O que a aplicação tem

- Aplicação escopada com papéis de administrador e usuário
- Tabela de categorias criada do zero e produtos importados de uma planilha Excel
- Pedidos e Ouvidoria estendendo a Task, herdando numeração, estados e SLAs
- Item de catálogo com aprovação e Record Producer gravando direto na tabela de pedidos
- Fluxo no Flow Designer que muda o status do pedido e avisa o suporte por e-mail nos casos críticos
- Service Portal `/aumiau` com a identidade visual da marca, página de produtos e consulta de CEP
- Painel de gestão no Platform Analytics e um Workspace de atendimento

## Habilidades

Aplicação escopada · Importação de planilha · Extensão da Task · ACLs · Service Catalog: item de catálogo e Record Producer · Flow Designer · Service Portal, Branding Editor e widgets · REST · Platform Analytics · Workspace

## Etapas

| Lab | O que foi feito |
|---|---|
| [LAB 01](docs/LAB01.md) | Plugin de tradução pt-BR e preferências do usuário |
| [LAB 02](docs/LAB02.md) | Aplicação escopada, papéis, modelo de dados, importação de produtos e menu |
| [LAB 03](docs/LAB03.md) | Catálogo, Record Producer e fluxo para pedidos críticos |
| [LAB 04](docs/LAB04.md) | Service Portal: menu, marca e widgets da home |
| [LAB 05](docs/LAB05.md) | Dados de exemplo e painel de gestão |
| [LAB 06](docs/LAB06.md) | Os seis extras: confirmação, página de produtos, CEP, workspace, home do portal e aprovação |

Clique no nome do lab para ver o passo a passo com os prints. Mais prints: [fluxo no Flow Designer](docs/prints/flow-designer.png) · [painel de gestão](docs/prints/dashboard.png)

## Decisões

- Dois caminhos no catálogo: o pedido de produto vai direto para a tabela de Pedidos pelo Record Producer, sem carrinho, e a criação de categoria passa por aprovação como item de catálogo (REQ/RITM).
- Pedido e Ouvidoria estendem a Task para herdar numeração, estados, atribuição e SLAs, em vez de recriar esses campos.
- O portal `/aumiau` tem menu enxuto, só com Base de Conhecimento e Requisições, e a marca aplicada pelo Branding Editor.
