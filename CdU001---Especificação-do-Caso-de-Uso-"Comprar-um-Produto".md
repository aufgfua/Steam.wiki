# Caso de uso Comprar Produto

Atores Primários: Usuário

Atores Secundários: Não possui

Resumo: Este Caso de Uso apoia o usuário na seleção de um produto disponibilizado pela Steam até a confirmação da compra pelo Usuário.

Tipo: Abstrato

## Fluxo Principal de Eventos

* P1. O usuário solicita ver os produtos disponíveis na loja Steam.
* P2. O Sistema exibe os produtos disponíveis para compra([IV001](https://github.com/aufgfua/Steam/wiki/Prot%C3%B3tipos-de-Tela#iv001), [RGN016](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Regras-de-Negocio#rgn016))
* P3. O usuário seleciona o produto desejado. ([FA001](#a1-o-usuário-declina-o-processo-de-compra))
* P4. O sistema apresenta as informações relacionadas ao produto selecionado. ([RGN010](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Regras-de-Negocio#rgn010), [MSG011](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Mensagens-do-Sistema#msg011), [IV003](https://github.com/aufgfua/Steam/wiki/Prot%C3%B3tipos-de-Tela#iv003))
* P5. O usuário solicita a compra do produto selecionado.
* P6. O sistema requisita uma confirmação do usuário. ([RNG011](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Regras-de-Negocio#rgn011),[MSG012](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Mensagens-do-Sistema#msg012))
* P7. O usuário fornece seus dados para confirmação. 
* P8. O sistema apresenta os métodos de pagamento <[REALIZAR PAGAMENTO PENDENTE](https://github.com/aufgfua/Steam/wiki/CdU002---Especifica%C3%A7%C3%A3o-do-Caso-de-Uso-%22Realizar-Pagamento-Pendente%22)>. ([MSG013](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Mensagens-do-Sistema#msg013), [FE001](#e1-o-usuário-tem-bloqueio-de-acesso-temporário-na-conta), [IV006](https://github.com/aufgfua/Steam/wiki/Prot%C3%B3tipos-de-Tela#iv006))
* P9. O usuário preenche o formulário. 
* P10. O sistema valida os dados do formulário. ([RGN012](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Regras-de-Negocio#rgn012), [RGN011](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Regras-de-Negocio#rgn011), [FE002](#e2-erro-ao-preencher-dados-de-pagamento), [IV002](https://github.com/aufgfua/Steam/wiki/Prot%C3%B3tipos-de-Tela#iv002))
* P11. O usuário confirma a compra. ([FA002](#a2-o-usuário-seleciona-retornar-a-loja-após-confirmar-a-compra))
* P12. O sistema atualiza a lista de pedidos realizados do usuário, informando o status da última compra feita. ([RGN013](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Regras-de-Negocio#rgn013), [FA001](#a1-o-usuário-declina-o-processo-de-compra),  [IV005](https://github.com/aufgfua/Steam/wiki/Prot%C3%B3tipos-de-Tela#iv005))
* P13. O Caso de Uso encerra.

## Fluxos Alternativos de Eventos

### A1. O usuário declina o processo de compra

* A1.1. Em P9, o usuário recusa a confirmação de compra.
* A1.2. O sistema requisita uma confirmação do usuário. ([RGN011](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Regras-de-Negocio#rgn011), [MSG012](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Mensagens-do-Sistema#msg012), [IV007](https://github.com/aufgfua/Steam/wiki/Prot%C3%B3tipos-de-Tela#iv007))
* A1.3. O usuário fornece seus dados para confirmação.
* A1.4. O sistema processa o cancelamento. ([RGN014](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Regras-de-Negocio#rgn014), [MSG014](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Mensagens-do-Sistema#msg014), [MSG015](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Mensagens-do-Sistema#msg015))
* A1.5. O Caso de Uso se encerra.

### A2. O usuário seleciona retornar a loja após confirmar a compra

* A2.1. Após P8, o usuário seleciona retornar à loja.
* A2.2. O sistema requisita uma confirmação do usuário. ([RGN011](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Regras-de-Negocio#rgn011), [RGN015](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Regras-de-Negocio#rgn015), [MSG016](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Mensagens-do-Sistema#msg016), [IV007](https://github.com/aufgfua/Steam/wiki/Prot%C3%B3tipos-de-Tela#iv007))
* A2.3. O usuário fornece seus dados para confirmação.
* A2.4. Retorna a P1.

## Fluxos de Exceções

### E1. O Usuário tem bloqueio de acesso temporário na conta

* E1.1. Em P5 ou P7, o usuário preenche a confirmação do usuário erroneamente por cinco vezes consecutivas.
* E1.2. O sistema bloqueia temporariamente o acesso do usuário. ([RGN011](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Regras-de-Negocio#rgn011))
* E1.3. O Caso de Uso se encerra.

### E2. Erro ao preencher dados de pagamento

* E2.1. Após P7, o sistema identifica que um dos campos foi preenchido invalidamente pelo usuário. ([RGN012](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Regras-de-Negocio#rgn012))
* E2.2. O sistema envia uma notificação para a tela do usuário e requisita uma confirmação do usuário. ([RGN011](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Regras-de-Negocio#rgn011), [MSG017](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Mensagens-do-Sistema#msg017), [IV007](https://github.com/aufgfua/Steam/wiki/Prot%C3%B3tipos-de-Tela#iv007))
* E2.3. O usuário fornece seus dados para confirmação.
* E2.4. O sistema valida as informações fornecidas pelo usuário. 
* E2.5. Retorna a P7.