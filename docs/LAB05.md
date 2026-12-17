# LAB 05: Administração e governança

## O que era esperado

Fechar o projeto com a visão de gestão:

- dados de exemplo nas tabelas Pedido e Ouvidoria (pelo menos 10 em cada), com alguns pedidos sem responsável;
- o dashboard **AuMiau — Gestão** no Platform Analytics, com 5 visualizações:
  - Single Score "Todos os pedidos";
  - Single Score "Pedidos completos" (State is Closed Complete);
  - Horizontal Bar "Produtos por categoria" (Produto, agrupado por Categoria);
  - Single Score "Pedidos sem atribuição" (Assigned to is empty);
  - List "Ouvidoria — últimas manifestações" (Number, Priority, State, Assigned to, Short description, Task type).

---

## Como foi feito

1. **Dados de exemplo.**
   - Pedido: além dos pedidos que já existiam dos testes do LAB03, mais 7, com responsáveis variados e alguns sem responsável. Dois ficaram como Closed Complete.
   - Ouvidoria: mais 10 manifestações, com prioridade, estado, responsável e acompanhamento variados.
   - Resultado: 11 pedidos, 2 completos e 5 sem responsável.
2. **Dashboard** criado em Platform Analytics › Analytics Overview › Libraries › Dashboards › Create dashboard, com o nome AuMiau — Gestão e a descrição "Pedidos, catálogo e ouvidoria da AuMiau Pet Shop." Foi criado com a aplicação AuMiau selecionada, então o painel e as visualizações ficam dentro da aplicação.
3. **Visualizações**, cada uma em Add new element › Data visualization:

   | Visualização | Tipo | Fonte e condição |
   |---|---|---|
   | Todos os pedidos | Single Score | Pedido, sem condição |
   | Pedidos completos | Single Score | Pedido, State is Closed Complete |
   | Produtos por categoria | Horizontal Bar | Produto, agrupado por Categoria, com o nome da categoria no eixo |
   | Pedidos sem atribuição | Single Score | Pedido, Assigned to is empty |
   | Ouvidoria — últimas manifestações | List | Ouvidoria, com as 6 colunas pedidas |

4. **Organização do painel**: os três números e o gráfico de barras numa linha no topo, e a lista da ouvidoria embaixo, ocupando a largura toda.

### Diferenças em relação ao enunciado

- **Quantidade de pedidos.** Os pedidos criados nos testes do LAB03 (pelo catálogo e pelo flow) continuaram na tabela. Por isso o total ficou em 11 e não em 10, com 5 sem responsável.
- **Como os dados entraram.** Os registros de exemplo foram inseridos em lote pela Table API (REST), e não um a um no formulário. São dados, não configuração, então não fazem parte do repositório; numa instância nova os números do painel dependem dos registros que existirem lá.

---

## Testes

| Verificação | Resultado |
|---|---|
| Todos os pedidos | 11, igual à lista de Pedido |
| Pedidos completos | 2 (os dois Closed Complete) |
| Pedidos sem atribuição | 5, igual ao filtro Assigned to is empty na lista |
| Produtos por categoria | 5 categorias com o nome, 6 produtos em cada |
| Lista da ouvidoria | As manifestações, com as 6 colunas |
| Painel após recarregar | Todas as visualizações carregam com os mesmos valores |

---

## Prática

### 1. Dados de exemplo

![Pedidos de exemplo](prints/lab05-pedidos.jpg)

![Manifestações da ouvidoria](prints/lab05-ouvidoria.jpg)

### 2. Dashboard

![Criação do dashboard](prints/lab05-novo-dashboard.jpg)

![Dashboard vazio](prints/lab05-dashboard-vazio.jpg)

### 3. Visualizações

![Fonte de dados: tabela Pedido](prints/lab05-fonte-pedido.jpg)

![Condição dos pedidos completos](prints/lab05-condicao-completos.jpg)

![Condição dos pedidos sem atribuição](prints/lab05-condicao-sem-atribuicao.jpg)

### 4. Painel final

![Dashboard AuMiau — Gestão](prints/lab05-dashboard-final.jpg)
