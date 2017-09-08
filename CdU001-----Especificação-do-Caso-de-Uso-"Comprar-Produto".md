# Caso de uso Comprar Produto

Atores Primários: Usuário

Atores Secundários: Não possui

Resumo: Este Caso de Uso apoia o usuário na seleção de um produto disponibilizado pela Steam até a confirmação da compra.

Tipo: Concreto

## Fluxo Principal de Eventos

* P1. O usuário solicita ver os produtos disponíveis na loja Steam.
* P2. O sistema exibe os produtos disponíveis para compra. ([IV001](https://github.com/aufgfua/Steam/wiki/Prot%C3%B3tipos-de-Tela#iv001), [RGN016](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Regras-de-Negocio#rgn016))
* P3. O usuário seleciona o produto desejado.
* P4. O sistema apresenta as informações relacionadas ao produto selecionado. ([RGN010](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Regras-de-Negocio#rgn010), [RGN017](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Regras-de-Negocio#rgn017), [IV003](https://github.com/aufgfua/Steam/wiki/Prot%C3%B3tipos-de-Tela#iv003))
* P5. O usuário solicita a compra do produto selecionado.
* P6. O sistema requisita uma confirmação do usuário. ([RGN011](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Regras-de-Negocio#rgn011), [RGN014](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Regras-de-Negocio#rgn014), [RGN023](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Regras-de-Negocio#rgn023), [IV005](https://github.com/aufgfua/Steam/wiki/Prot%C3%B3tipos-de-Tela#iv005), [IV007](https://github.com/aufgfua/Steam/wiki/Prot%C3%B3tipos-de-Tela#iv007))
* P7. O usuário fornece seus dados para confirmação. ([FA001](https://github.com/aufgfua/Steam/wiki/CdU001-----Especifica%C3%A7%C3%A3o-do-Caso-de-Uso-%22Comprar-Produto%22#a1-o-usu%C3%A1rio-cancela-a-solicita%C3%A7%C3%A3o-para-compra-de-produto))
* P8. O sistema valida os dados informados pelo usuário. ([FE001](https://github.com/aufgfua/Steam/wiki/CdU001-----Especifica%C3%A7%C3%A3o-do-Caso-de-Uso-%22Comprar-Produto%22#e1-o-usu%C3%A1rio-n%C3%A3o-pode-visualizar-o-produto), [FE002](https://github.com/aufgfua/Steam/wiki/CdU001-----Especifica%C3%A7%C3%A3o-do-Caso-de-Uso-%22Comprar-Produto%22#e2-o-usu%C3%A1rio-tem-bloqueio-de-acesso-tempor%C3%A1rio-na-conta))
* P9. O usuário solicita realização do pagamento <[REALIZAR PAGAMENTO PENDENTE](https://github.com/aufgfua/Steam/wiki/CdU002---Especifica%C3%A7%C3%A3o-do-Caso-de-Uso-%22Realizar-Pagamento-Pendente%22#caso-de-uso-realizar-pagamentos-pendentes)>. ([FA002](#a2-o-usuário-retorna-a-loja-após-pagamento-do-pedido), [MSG012](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Mensagens-do-Sistema#msg012))
* P10. O sistema atualiza a lista de pedidos realizados do usuário, informando o status da última compra feita. ([RGN013](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Regras-de-Negocio#rgn013), [IV008](https://github.com/aufgfua/Steam/wiki/Prot%C3%B3tipos-de-Tela#iv008))
* P11. O Caso de Uso se encerra.

## Fluxos Alternativos

### A1. O usuário cancela a solicitação para compra de produto

* A1.1. Em qualquer momento entre P5 e P8, o usuário cancela a solicitação de compra.
* A1.2. O sistema requisita uma nova confirmação do usuário. ([RGN011](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Regras-de-Negocio#rgn011), [MSG011](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Mensagens-do-Sistema#msg011), [IV007](https://github.com/aufgfua/Steam/wiki/Prot%C3%B3tipos-de-Tela#iv007))
* A1.3. O usuário confirma o cancelamento.
* A1.5. O Caso de Uso se encerra.

### A2. O usuário retorna a loja após pagamento do pedido

* A2.1. Após P8, o usuário seleciona retornar à loja.
* A2.2. O sistema requisita uma confirmação do usuário. ([RGN011](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Regras-de-Negocio#rgn011), [RGN015](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Regras-de-Negocio#rgn015), [MSG015](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Mensagens-do-Sistema#msg015), [IV007](https://github.com/aufgfua/Steam/wiki/Prot%C3%B3tipos-de-Tela#iv007))
* A2.3. O usuário confirma o retorno.
* A2.4. Retorna a P1.

## Fluxos de Exceções

### E1. O usuário não pode visualizar o produto
* E1.1. Em P8, o sistema identifica o usuário como de menor. ([RGN014](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Regras-de-Negocio#rgn014))
* E1.2. O sistema envia uma mensagem de erro. ([RGN019](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Regras-de-Negocio#rgn019), [IV010](https://github.com/aufgfua/Steam/wiki/Prot%C3%B3tipos-de-Tela#iv010), [MSG001](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Mensagens-do-Sistema#msg001))
* E1.3. Retorna a P1.

### E2. O usuário tem bloqueio de acesso temporário na conta

* E2.1. Em P8, o usuário insere erroneamente sua senha 5 vezes consecutivas.
* E2.2. O sistema bloqueia temporariamente o acesso do usuário. ([RGN011](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Regras-de-Negocio#rgn011), [RGN021](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Regras-de-Negocio#rgn021), [IV009](https://github.com/aufgfua/Steam/wiki/Prot%C3%B3tipos-de-Tela#iv009))
* E2.3. O Caso de Uso se encerra.