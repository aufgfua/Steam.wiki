# Caso de uso Realizar Pagamentos Pendentes

Atores Primários: Usuário

Atores Secundários: Não possui

Resumo: Este Caso de Uso é responsável pelo gerenciamento dos pedidos solicitados, ou seja, aqui o usuário pode verificar o andamento da sua compra, solicitar boleto para realizar pagamento ou requisitar transferência direta pelo cartão de crédito.

Tipo: Concreto

## Fluxo Principal

* P1. O usuário solicita ao sistema todos os dados relacionados a pagamentos pendentes. 
* P2. O sistema apresenta os pedidos ainda não pagos. ([RGN001](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Regras-de-Negocio#rgn001))
* P3. O usuário seleciona um pedido. ([FA01](#a1-o-usuário-solicita-verificar-o-andamento-de-uma-compra-já-realizada))
* P4. O sistema exibe informações da compra e apresenta opções de pagamento. ([RGN002](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Regras-de-Negocio#rgn002), [RGN003](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Regras-de-Negocio#rgn003))
* P5. O usuário seleciona o método de pagamento poro Cartão de Crédito opção de pagamento pelo Cartão de Crédito. ([FA02](#a2-o-usuário-solicita-pagamento-por-boleto-bancário))
* P6. O sistema exibe formulário com informações de pagamento por cartão. ([RGN004](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Regras-de-Negocio#rgn004), [MSG002](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Mensagens-do-Sistema#msg002))
* P7. O usuário preenche o formulário com informações pessoais e de sua conta.
* P8. O sistema valida os dados do formulário. ([RGN012](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Regras-de-Negocio#rgn012), [FE03](#e03-dados-informados-incorretamente))
* P9. O sistema contata o sistema da operadora do cartão de crédito, passando os dados do cartão de crédito e o valor da transação, finalizando o pagamento. ([RGN006](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Regras-de-Negocio#rgn006), [FE01](#e01-dados-do-cartão-são-inválidos), [FE02](#e02-dinheiro-disponível-na-conta-do-usuário-não-é-suficiente),[MSG003](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Mensagens-do-Sistema#msg003))
* P10. O Caso de Uso se encerra.

## Fluxos Alternativos

### A1. O Usuário solicita verificar o andamento de uma compra já realizada

* A1.1 Em P3, o usuário seleciona um pedido com pagamento já realizado.
* A1.2 O sistema exibe detalhes da compra. ([RGN007](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Regras-de-Negocio#rgn007),[MSG004](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Mensagens-do-Sistema#msg004))
* A1.3 O Caso de Uso se encerra.

### A2. O Usuário solicita pagamento por Boleto Bancário

* A2.1. Em P5, o usuário seleciona a forma de pagamento "Boleto Bancário".
* A2.2. O sistema exibe formulário para pagamento. ([RGN008](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Regras-de-Negocio#rgn008))
* A2.3. O Usuário fornece os dados pessoais
* A2.4. O Sistema valida dados fornecidos e apresenta PDF do Boleto solicitado ([RNG009](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Regras-de-Negocio#rgn009))
* A2.5. O caso de uso se encerra.

## Fluxos de Exceção

### E01. Dados do cartão são inválidos

* E01.1 Em P9, dados da conta enviados pelo Usuário não são válidos
* E01.2 O Sistema exibe mensagem <[MSG017](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Mensagens-do-Sistema#msg017)> informando que o a senha inserida não está relacionada ao número do cartão.
* E01.3 Retorna ao passo P7.

### E02. Dinheiro disponível na conta do Usuário não é suficiente

* E02.1 Em P9, o Sistema da operadora do cartão do usuário informa insuficiência de dinheiro do Usuário
* E02.2 O Sistema informa ao usuário mensagem de erro <[MSG018](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Mensagens-do-Sistema#msg018)>
* E02.3 O Caso de Uso se encerra.

### E03. Dados informados incorretamente

* E03.1 Em P8 o usuário comete erros no preenchimento do formulário de compra
* E03.2 O Sistema exibe mensagem de erro <[MSG019](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Mensagens-do-Sistema#msg019)>
* E03.3 Volta ao passo P7.


