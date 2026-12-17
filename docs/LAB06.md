# LAB 06: Desafio extra

## O que era esperado

Seis melhorias opcionais, além do escopo do projeto final:

1. uma mensagem de confirmação ao enviar o "Solicitar produto";
2. uma página de produtos no portal, com link no menu;
3. busca de endereço pelo CEP no "Solicitar produto";
4. um workspace de atendimento com a tabela Pedido;
5. ajustes na home do portal: altura do banner e a lista de Pedidos no lugar de "My Open Incidents";
6. uma aprovação como primeira etapa do flow do pedido, com o gestor de quem abriu; se rejeitado, o pedido é encerrado e a pessoa é avisada.

---

## Como foi feito

1. **Mensagem de confirmação.** No campo Script do Record Producer "Solicitar produto":

   ```javascript
   gs.addInfoMessage('Seu pedido foi enviado com sucesso para o time de Vendas!');
   ```

   O script roda antes de o pedido ser gravado, e a mensagem aparece no topo da página do pedido criado.

2. **Página de produtos.** Página "Lista de Produtos" (`aumiau_produtos`) com o widget *Data Table from Instance Definition* sobre a tabela Produto: colunas Nome, Categoria, Marca, Unidade, Preço e Estoque, ordenadas pelo nome, 10 por página. No menu do topo (AuMiau Header Menu), o item "Produtos" aponta para a página, com a condição `GlideSPScriptable.canSeePage("aumiau_produtos")`. O rótulo da coluna `preco` passou de "Preco" para "Preço".

3. **Endereço pelo CEP.** Cinco variáveis novas no "Solicitar produto": CEP, Endereço, Bairro, Cidade e Estado. A busca tem três partes:
   - REST Message **ViaCEP**, com o método GET "Consultar CEP" e o endpoint `https://viacep.com.br/ws/${cep}/json/`;
   - Script Include **AuMiauCEP**, chamável pelo cliente (estende `AbstractAjaxProcessor`). O método `buscarCep` limpa o CEP, chama o REST Message com `sn_ws.RESTMessageV2`, lê o JSON e devolve endereço, bairro, cidade e UF;
   - Catalog Client Script **Preencher endereço pelo CEP**, `onChange` na variável CEP. Limpa o endereço anterior, chama a Script Include com `GlideAjax` e preenche os campos. Se o CEP não tiver 8 números ou não existir, mostra a mensagem embaixo do campo.

   Na primeira chamada à API `sn_ws`, a plataforma criou sozinha os registros de *cross-scope privilege* que liberam o uso dela dentro do escopo da aplicação. Eles também estão no repositório.

4. **Workspace.** Em App Engine Studio › Experience › Add › Workspace: nome "AuMiau Atendimento", URL `aumiau-atendimento`, perfis aumiau_admin e aumiau_user, e Pedido como tabela principal. O workspace abre em `/x/49127/aumiau-atendimento`, com as listas de Pedido (Open, Unassigned, Closed, All) e o registro no formato do workspace.

5. **Home do portal.**
   - Banner: a imagem `novo_banner.png` como fundo do primeiro container, que passou a ocupar a largura toda. A altura acompanha a proporção da imagem (`min-height: 42vw`), então ela não é mais cortada.
   - Atalhos: "Request Something" virou "Faça um pedido" (ícone de caixa) e "Knowledge Base" virou "Conhecimentos". "Get Help" foi desativado.
   - Lista: a instância "My Open Incidents" (widget Simple List) passou a mostrar a tabela Pedido, com o título "Pedidos", o produto como texto principal e número e estado embaixo.
   - Cores: título do buscador em marrom, atalhos laranja e fundo turquesa, pelo CSS da página.

6. **Aprovação no flow "Atendimento do pedido".** Primeira etapa: *Ask For Approval* no pedido, com duas regras:
   - Approve quando *Anyone approves*: Pedido › Opened by › Manager;
   - Reject quando *Anyone rejects*: o mesmo aprovador.

   Logo depois, o *If* "Pedido rejeitado" (Approval State = Rejected) faz três coisas: muda o estado para Closed Incomplete com um comentário, manda o e-mail "Seu pedido na AuMiau não foi aprovado" para quem abriu (Opened by › Email) e encerra o flow (*End Flow*). Se aprovado, o flow segue como antes: Work in Progress e, se a prioridade for crítica, o e-mail ao time de vendas.

### Diferenças em relação ao enunciado

- **Endereço da página de produtos.** O enunciado fala em `/produtos`, mas o ID de página `produtos` já existe na instância, criado por outra aplicação, e o ID de página é único na instância toda. Por isso a página ficou como `aumiau_produtos`, aberta em `/aumiau?id=aumiau_produtos`.
- **ViaCEP no lugar dos Correios.** O web service gratuito de consulta de CEP dos Correios foi desativado, e a API atual deles exige contrato. O ViaCEP devolve os mesmos dados (logradouro, bairro, cidade e UF) sem autenticação, e a montagem é a mesma: REST Message, Script Include e Client Script.
- **Endereço só nas variáveis.** Os campos de endereço ficam como variáveis do pedido e não foram mapeados para colunas da tabela Pedido, que não tem campos de endereço.
- **Regra de rejeição.** Só com a regra de aprovação, a rejeição do gestor não terminava a ação com o estado "Rejected", e o pedido seguia como aprovado. Com a segunda regra (*Anyone rejects*), o caminho de rejeição funciona.
- **Fotos dos produtos.** A tabela Produto não tem campo de imagem, então a lista de produtos e a lista de pedidos da home são só texto.
- **Ajustes de estilo** feitos no CSS da página da home, e não no tema, para não mudar outros portais.

---

## Testes

| Verificação | Resultado |
|---|---|
| Enviar o "Solicitar produto" pelo portal | Pedido criado e a mensagem "Seu pedido foi enviado com sucesso para o time de Vendas!" no topo |
| Menu "Produtos" | Abre a lista com os 30 produtos, 10 por página |
| CEP 01001-000 | Preenche Praça da Sé, Sé, São Paulo, SP |
| CEP 99999-999 | Mostra "CEP não encontrado." e limpa o endereço |
| Workspace | Abre em `/x/49127/aumiau-atendimento`, com as listas e o registro do Pedido |
| Home | Banner inteiro, atalhos "Faça um pedido" e "Conhecimentos", lista "Pedidos" |
| Pedido aberto por David Loo, aprovado pelo gestor (Bud Richman) | Segue para Work in Progress |
| Pedido aberto por David Loo, rejeitado pelo gestor | Closed Incomplete, comentário no pedido e e-mail para david.loo@example.com |

---

## Prática

### 1. Mensagem de confirmação

![Script do Record Producer](prints/lab06-rp-script.jpg)

![Mensagem depois de enviar o pedido](prints/lab06-confirmacao.jpg)

### 2. Página de produtos

![Item do menu](prints/lab06-menu-produtos.jpg)

![Lista de Produtos no portal](prints/lab06-produtos.jpg)

### 3. Endereço pelo CEP

![REST Message ViaCEP](prints/lab06-cep-rest-message.jpg)

![Catalog Client Script](prints/lab06-cep-client-script.jpg)

![CEP encontrado](prints/lab06-cep-ok.jpg)

![CEP inexistente](prints/lab06-cep-invalido.jpg)

### 4. Workspace

![Tabela principal do workspace](prints/lab06-workspace-tabela.jpg)

![Lista de pedidos no workspace](prints/lab06-workspace-lista.jpg)

![Pedido aberto no workspace](prints/lab06-workspace-registro.jpg)

### 5. Home do portal

![Banner e buscador](prints/lab06-home-banner.jpg)

![Atalhos e lista de Pedidos](prints/lab06-home-pedidos.jpg)

### 6. Aprovação no flow

![Regras de aprovação e rejeição](prints/lab06-aprovacao-config.jpg)

![Flow com a aprovação](prints/lab06-flow-aprovacao.jpg)

![Aprovação para o gestor](prints/lab06-aprovacao-registro.jpg)

![Pedido rejeitado e encerrado](prints/lab06-pedido-rejeitado.jpg)
