# AuMiau Pet Shop

Desafio do bootcamp Virada ServiceNow 2, da 4MATT (agosto de 2026).

![Portal /aumiau](docs/prints/lab06_05.png)

## O desafio

Uma rede de pet shops com 8 lojas e e-commerce controlava mais de 3.000 produtos em planilhas e recebia pedidos pelo WhatsApp. O desafio foi levar essa operação para uma aplicação escopada no ServiceNow, do cadastro ao painel de gestão.

## O que a aplicação tem

- Aplicação escopada (`x_aumiau`) com papéis de administrador e usuário
- Tabela de categorias criada do zero e produtos importados de uma planilha Excel
- Pedidos e Ouvidoria estendendo a Task, herdando numeração, estados e SLAs
- Item de catálogo com aprovação e Record Producer gravando direto na tabela de pedidos
- Fluxo no Flow Designer que muda o status do pedido e avisa o suporte por e-mail nos casos críticos
- Service Portal `/aumiau` com a identidade visual da marca
- Painel de gestão no Platform Analytics: pedidos, produtos por categoria e ouvidoria

## Etapas

| Lab | O que foi feito |
|---|---|
| [LAB 01](docs/LAB01.md) | Aplicação escopada, tradução pt-BR e papéis de acesso |
| [LAB 02](docs/LAB02.md) | Modelo de dados, importação de produtos e menu da aplicação |
| [LAB 03](docs/LAB03.md) | Catálogo e fluxo para pedidos críticos |
| [LAB 04](docs/LAB04.md) | Service Portal e ouvidoria |
| [LAB 05](docs/LAB05.md) | Dados de exemplo e painel de gestão |
| [LAB 06](docs/LAB06.md) | Desafios extras |

Prints: [fluxo no Flow Designer](docs/prints/flow-designer.png) · [painel de gestão](docs/prints/dashboard.png)
