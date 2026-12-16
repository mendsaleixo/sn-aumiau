# LAB 03: Catálogo e automação

## O que era esperado

Dar à loja dois caminhos de pedido no Service Catalog e automatizar o atendimento:

- um **Item de Catálogo**, "Solicitar nova categoria de produto", para um pedido que passa por processo (gera REQ e RITM, com espaço para aprovação);
- um **Record Producer**, "Solicitar produto", que grava o pedido direto na tabela Pedido, sem carrinho e sem REQ/RITM;
- os dois publicados no Service Catalog, numa categoria nova, **Loja AuMiau**;
- um **Flow** que, a cada pedido novo, coloca o pedido em atendimento e, se a prioridade for crítica, avisa `pedido@aumiau.com.br` por e-mail, testado com um pedido crítico e outro não crítico antes de ser ativado.

---

## Como foi feito

1. **Categoria Loja AuMiau** no Service Catalog.
2. **Item de Catálogo "Solicitar nova categoria de produto"**, com três perguntas:
   - Nome da nova categoria (texto de uma linha, obrigatória);
   - O que a categoria agrupa (texto longo, opcional);
   - Por que ela é necessária? (texto longo, obrigatória).

   Acesso e atendimento ficaram no padrão, como pede o enunciado.
3. **Record Producer "Solicitar produto"**, com a tabela Pedido como destino. Cada pergunta tem *Map to field* para o campo do Pedido (sem isso o valor aparece no formulário, mas não grava no registro):
   - Produto (referência à tabela Produto, obrigatória) → Produto;
   - Data da entrega (data, obrigatória) → Data de entrega;
   - Digite seu nome (texto, obrigatória) → Nome do cliente;
   - Prioridade (lista com as opções do campo Priority do Pedido) → Priority;
   - Comentários adicionais (texto longo) → Additional comments.
4. **Flow "Atendimento do pedido"**, rodando como System:
   - gatilho: Pedido criado;
   - ação 1: Update Record no próprio pedido, com State = Work in Progress (o "Em atendimento" da Task);
   - ação 2: If "Prioridade é crítica" (Priority is 1 - Critical);
   - ação 3, dentro do If: Send Email para `pedido@aumiau.com.br`, com o número do pedido no assunto e número, produto e cliente no corpo.

### Diferenças em relação ao enunciado

- **Onde os itens foram criados.** O enunciado sugere o Catalog Builder. Ele grava os itens fora da aplicação escopada, e aí eles não entrariam no repositório. Por isso o item e o Record Producer foram criados pelo caminho clássico (Maintain Items), que o enunciado também aceita e que mantém tudo dentro da AuMiau Pet Shop.
- **Prioridade padrão no formulário.** Sem valor padrão, a lista abria em "1 - Critical", a primeira opção, e qualquer pedido distraído dispararia o alerta. A pergunta abre em "4 - Low", o mesmo padrão da tabela.
- **Nome do produto no e-mail.** Produto é uma referência, então o corpo do e-mail usa Produto › Nome, para mostrar o nome e não o identificador interno.
- **Ajuste do LAB02.** No teste do Record Producer, a busca de produto não achava nada: a tabela Produto tinha ficado sem campo de exibição. O enunciado do LAB02 pede o Nome como exibição; o ajuste entrou neste commit.

---

## Testes

| Teste | Resultado esperado | Resultado |
|---|---|---|
| Item de catálogo pelo portal | Gera REQ com RITM | REQ0010001 com RITM0010001, em Request Approval |
| Record Producer pelo portal | Pedido direto na tabela, sem REQ/RITM, com os campos preenchidos | AUPED01002 com produto, data, cliente, prioridade Moderate e comentário |
| Flow em Test, pedido crítico | Em atendimento e e-mail | Todas as ações Completed, If verdadeiro, e-mail "Pedido crítico: AUPED01003" com número, produto e cliente |
| Flow em Test, pedido não crítico | Em atendimento, sem e-mail | Update Completed, If falso, Send Email Not Run |
| Ponta a ponta, com o flow ativo | Pedido crítico pelo portal dispara o flow sozinho | AUPED01005 em Work in Progress e e-mail para pedido@aumiau.com.br |

O e-mail fica pronto para envio na instância; a PDI não manda e-mails para fora.

---

## Prática

### 1. Loja AuMiau no portal

![Categoria Loja AuMiau com os dois itens](prints/lab03-loja-aumiau.jpg)

### 2. Item de Catálogo

![Pedido de nova categoria preenchido](prints/lab03-item-formulario.jpg)

![REQ gerada, em aprovação](prints/lab03-item-req.jpg)

### 3. Record Producer

![Formulário Solicitar produto](prints/lab03-rp-formulario.jpg)

![Pedido criado direto na tabela](prints/lab03-rp-pedido.jpg)

### 4. Flow

![Propriedades do flow](prints/lab03-flow-propriedades.jpg)

![Gatilho: Pedido criado](prints/lab03-flow-gatilho.jpg)

![Update Record: Work in Progress](prints/lab03-flow-update.jpg)

![If: prioridade crítica](prints/lab03-flow-if.jpg)

![Send Email com os dados do pedido](prints/lab03-flow-email.jpg)

![Flow completo](prints/lab03-flow.jpg)

### 5. Testes

![Pedido crítico: e-mail enviado](prints/lab03-teste-critico.jpg)

![Pedido não crítico: e-mail não roda](prints/lab03-teste-nao-critico.jpg)
