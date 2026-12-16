# LAB 02: Aplicação, tabelas e menu

## O que era esperado

Montar a base da AuMiau Pet Shop:

- a aplicação escopada, com descrição, logo e duas roles, `aumiau_admin` (Administrador) e `aumiau_user` (Usuário);
- a tabela **Categoria**, em branco e não extensível, com numeração automática e as 5 categorias da loja;
- a tabela **Produto**, criada a partir da planilha `AuMiau-Produtos-Importacao.xlsx`, com a categoria como referência;
- as tabelas **Ouvidoria** e **Pedido**, estendidas da Task, cada uma com os seus campos;
- um **Application Menu** com um bloco por tabela, separado por *Separator*, e em cada bloco um módulo "Novo" e um "Tudo".

---

## Como foi feito

1. **Aplicação** criada no App Engine Studio: AuMiau Pet Shop, descrição "Catálogo, pedidos e ouvidoria da loja", logo da loja e as roles Administrador e Usuário.
2. **Categoria** em *Create a blank table*: numeração a partir de 100 com 5 dígitos, Administrador com acesso total e Usuário com Create, Read e Write (sem Delete). Campos Categoria (texto de 40, valor de exibição da tabela) e Ativo. Cadastro de Ração, Higiene, Brinquedos, Acessórios e Farmácia Pet.
3. **Produto** em *Import a spreadsheet*, com *Import spreadsheet data* marcado para os produtos entrarem junto. Antes de criar a tabela, os ajustes nos campos lidos da planilha: Nome e Descrição com 150 caracteres e Categoria trocada de texto para referência à tabela Categoria da AuMiau. Prefixo PRD, a partir de 1000, 4 dígitos, acesso total para as duas roles. Como a coluna da planilha trazia o nome da categoria, cada produto já entrou ligado à categoria certa.
4. **Ouvidoria** em *Create from an extensible table*, a partir da Task: número, estado, atribuição e prioridade vêm prontos. A partir de 1000 com 5 dígitos, Administrador com acesso total e Usuário só com leitura. Campos Tipo de problema (texto de 255, obrigatório) e Follow-up (verdadeiro ou falso).
5. **Pedido** também a partir da Task: a partir de 1000 com 5 dígitos, acesso total para as duas roles. Campos Produto (referência à tabela Produto), Data de entrega, Nome do cliente e Desconto.
6. **Listas** de Categoria, Ouvidoria e Pedido ajustadas em *List Layout* para mostrar os campos da loja.
7. **Application Menu** "AuMiau Pet Shop" com 12 módulos: um *Separator* por bloco (Categorias, Produtos, Pedidos, Ouvidoria) e, em cada bloco, "Novo" (*New Record*) e "Tudo" (*List of Records*), na ordem de 50 a 800.

### Diferenças em relação ao enunciado

- **Prefixos.** O enunciado usa CAT, PED e OUV. Nesta instância esses prefixos já pertencem a outro projeto, e o ServiceNow não aceita prefixo repetido. Ficaram AUCAT, AUPED e AUOUV, com o mesmo número inicial e a mesma quantidade de dígitos. PRD estava livre e ficou igual.
- **Nome do campo de follow-up.** A Task já tem um campo chamado `follow_up` (uma data), e a Ouvidoria herda esse campo. Por isso o nome `follow_up` é recusado na tabela filha; no print do enunciado a plataforma gerou `follow_u0`. Aqui o campo se chama `followup`, com o rótulo "Follow-up".
- **Tabela da importação.** A importação da planilha cria uma tabela de importação (Aumiau P 0 ...) com um módulo de lista. Ela faz parte da aplicação, como no print do enunciado.
- O escopo (`x_49127_aumiau_p_0`) é gerado pela instância e por isso difere do enunciado.

---

## Testes

| Verificação | Resultado |
|---|---|
| Numeração | Categorias de AUCAT00101 a AUCAT00105 e produtos de PRD1001 a PRD1030; Ouvidoria e Pedido abrem o formulário novo com AUOUV e AUPED |
| Produtos importados | 30, nenhum sem categoria |
| ACLs por tabela | Categoria: 4 do Administrador e 3 do Usuário; Ouvidoria: 4 e 1 (leitura); Produto e Pedido: 4 e 4 |
| Menu no navegador | 4 blocos com "Novo" e "Tudo" em cada um |

---

## Prática

### 1. Aplicação com logo, tabelas e roles

![Aplicação no App Engine Studio](prints/lab02-aplicacao.jpg)

### 2. Categoria

![Permissões da Categoria](prints/lab02-categoria-permissoes.jpg)

![Lista de categorias](prints/lab02-categoria-lista.jpg)

### 3. Produto a partir da planilha

![Planilha escolhida, com importação dos dados](prints/lab02-produto-planilha.jpg)

![Campos lidos da planilha, já ajustados](prints/lab02-produto-campos.jpg)

![Propriedades da tabela Produto](prints/lab02-produto-tabela.jpg)

![Permissões do Produto](prints/lab02-produto-permissoes.jpg)

### 4. Ouvidoria

![Propriedades da Ouvidoria](prints/lab02-ouvidoria-tabela.jpg)

![Permissões da Ouvidoria](prints/lab02-ouvidoria-permissoes.jpg)

![Formulário da Ouvidoria](prints/lab02-ouvidoria-formulario.jpg)

### 5. Pedido

![Propriedades do Pedido](prints/lab02-pedido-tabela.jpg)

![Permissões do Pedido](prints/lab02-pedido-permissoes.jpg)

![Formulário do Pedido](prints/lab02-pedido-formulario.jpg)

### 6. Application Menu

![Application Menu](prints/lab02-menu.jpg)

![Menu no navegador, com a lista de produtos](prints/lab02-menu-final.jpg)
