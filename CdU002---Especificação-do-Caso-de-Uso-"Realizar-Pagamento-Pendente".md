# Caso de uso Realizar Pagamentos Pendentes

Atores Primários: Usuário

Atores Secundários: Não possui

Resumo: Este Caso de Uso é responsável pelo gerenciamento dos pedidos solicitados, ou seja, por meio deste o usuário pode verificar o andamento da sua compra, solicitar boleto para realizar pagamento ou requisitar transferência direta pelo cartão de crédito.

Tipo: Concreto

## Fluxo Principal de Eventos

* P1. O usuário solicita ao sistema todos os dados relacionados a pagamentos pendentes. 
* P2. O sistema apresenta os pedidos ainda não pagos. ([RGN001](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Regras-de-Negocio#rgn001), [IV013](https://github.com/aufgfua/Steam/wiki/Prot%C3%B3tipos-de-Tela#iv013), [RGN028](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Regras-de-Negocio#rgn028))
* P3. O usuário seleciona um pedido. ([FA01](#a1-o-usuário-solicita-verificar-o-andamento-de-uma-compra-já-realizada))
* P4. O sistema exibe informações da compra e apresenta opções de pagamento. ([RGN002](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Regras-de-Negocio#rgn002), [RGN003](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Regras-de-Negocio#rgn003), [RGN018](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Regras-de-Negocio#rgn018), [IV004](https://github.com/aufgfua/Steam/wiki/Prot%C3%B3tipos-de-Tela#iv004))
* P5. O usuário seleciona o método de pagamento por Cartão de Crédito. ([FA02](#a2-o-usuário-solicita-pagamento-por-boleto-bancário), [IV002](https://github.com/aufgfua/Steam/wiki/Prot%C3%B3tipos-de-Tela#iv002), [RGN026](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Regras-de-Negocio#rgn026))
* P6. O sistema exibe um formulário para ser preenchido pelo usuário. ([RGN004](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Regras-de-Negocio#rgn004), [MSG002](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Mensagens-do-Sistema#msg002))
* P7. O usuário preenche o formulário com as informações pessoais e do cartão.
* P8. O sistema valida os dados do formulário. ([RGN012](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Regras-de-Negocio#rgn012))
* P9. O sistema contata o sistema da operadora do cartão de crédito, passando os dados do cartão de crédito e o valor da transação, finalizando o pagamento. ([RGN006](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Regras-de-Negocio#rgn006), [FE01](#e1-dado-preenchido-invalidamente-senha-do-cart%C3%A3o), [FE02](#e2-dinheiro-dispon%C3%ADvel-na-conta-wallet-do-usu%C3%A1rio-n%C3%A3o-%C3%A9-suficiente), [MSG003](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Mensagens-do-Sistema#msg003))
* P10. O Caso de Uso se encerra.

## Fluxos Alternativos de Eventos

### A1. O Usuário solicita verificar o andamento de uma compra já realizada

* A1.1. Em P3, o usuário seleciona um pedido com pagamento já realizado.
* A1.2. O sistema exibe detalhes da compra. ([RGN007](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Regras-de-Negocio#rgn007), [MSG004](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Mensagens-do-Sistema#msg004), [IV008](https://github.com/aufgfua/Steam/wiki/Prot%C3%B3tipos-de-Tela#iv008), [RGN020](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Regras-de-Negocio#rgn020))
* A1.3. O Caso de Uso se encerra.

### A2. O Usuário solicita pagamento por Boleto Bancário

* A2.1. Em P5, o usuário seleciona o método de pagamento por "Boleto Bancário".
* A2.2. O sistema exibe o formulário para ser preenchido. ([RGN008](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Regras-de-Negocio#rgn008))
* A2.3. O usuário fornece os dados pessoais.
* A2.4. O sistema valida dados fornecidos e apresenta PDF do Boleto solicitado. ([RGN009](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Regras-de-Negocio#rgn009))
* A2.5. O Caso de Uso se encerra.

## Fluxos de Exceção

### E1. Dado preenchido invalidamente (senha do cartão)

* E1.1. Em P9, o sistema identifica um dos dados enviados como inválido.
* E1.2. O sistema exibe uma mensagem, notificando o usuário sobre o campo preenchido invalidamente. ([MSG017](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Mensagens-do-Sistema#msg017), [IV011](https://github.com/aufgfua/Steam/wiki/Prot%C3%B3tipos-de-Tela#iv011), [RGN022](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Regras-de-Negocio#rgn022), [IV09](https://github.com/aufgfua/Steam/wiki/Prot%C3%B3tipos-de-Tela#iv011), [RGN021](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Regras-de-Negocio#rgn021))
* E1.3. Retorna a P7.

### E2. Dinheiro disponível na conta (wallet) do Usuário não é suficiente

* E2.1. Em P9, a operadora do cartão do usuário informa insuficiência de dinheiro na conta.
* E2.2. O sistema informa ao usuário mensagem de erro. ([MSG018](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Mensagens-do-Sistema#msg018),
[IV012](https://github.com/aufgfua/Steam/wiki/Prot%C3%B3tipos-de-Tela#iv012), [RGN025](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Regras-de-Negocio#rgn025))
* E2.3. O Caso de Uso se encerra.


