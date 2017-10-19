# Caso de Uso Gerenciar Inventário de Jogos

Atores Primários: Usuário

Atores Secundários: Não possui

Resumo: Este caso de uso acompanha os passos realizados pelo sistema mediante à solicitação do usuário de alterar sua lista de jogos preferidos. A alteração na lista ocorre pela adição ou remoção de jogos catalogados pelo sistema Steam.

Tipo: Concreto

## Fluxo Principal de Eventos

* P1. O usuário solicita gerenciar seu inventário de jogos.
* P2. O sistema exibe o inventário. ([RGN005](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Regras-de-Negocio#rgn005), [IV014](https://github.com/aufgfua/Steam/wiki/Prot%C3%B3tipos-de-Tela#iv014))
* P3. O usuário solicita adicionar um jogo ao inventário.
* P4. O sistema fornece uma lista dos jogos catalogados. ([RGN027](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Regras-de-Negocio#rgn027), [IV019](https://github.com/aufgfua/Steam/wiki/Prot%C3%B3tipos-de-Tela#iv019))
* P5. O usuário seleciona um jogo.
* P6. O sistema requisita uma confirmação do usuário. ([RGN024](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Regras-de-Negocio#rgn024), [MSG005](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Mensagens-do-Sistema#msg005), [IV020](https://github.com/aufgfua/Steam/wiki/Prot%C3%B3tipos-de-Tela#iv020))
* P7. O usuário confirma a solicitação.
* P8. O sistema adiciona o produto à lista de inventário. ([RGN029](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Regras-de-Negocio#rgn029), [MSG020](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Mensagens-do-Sistema#msg020), [IV015](https://github.com/aufgfua/Steam/wiki/Prot%C3%B3tipos-de-Tela#iv015))
* P9. O Caso de uso se encerra.

## Fluxos Alternativos de Eventos

### A1. O usuário deseja acessar o site de um jogo 

* A1.1. Em P2, o usuário solicita acessar o site oficial do jogo.
* A1.2. O sistema notifica o usuário que está saindo do domínio do site, requisitando uma confirmação do usuário. ([RGN024](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Regras-de-Negocio#rgn024), [MSG006](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Mensagens-do-Sistema#msg006), [IV016](https://github.com/aufgfua/Steam/wiki/Prot%C3%B3tipos-de-Tela#iv016))
* A1.3. O usuário confirma a ação.
* A1.4. O sistema redireciona usuário para o site oficial.
* A1.5. O Caso de Uso se encerra.

### A2. O usuário deseja remover um jogo do inventário

* A2.1. Após P1, o usuário solicita remover um jogo do inventário.
* A2.2. O sistema informa uma notificação, requisitando uma confirmação do usuário.
([RGN024](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Regras-de-Negocio#rgn024), [MSG005](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Mensagens-do-Sistema#msg005), [IV020](https://github.com/aufgfua/Steam/wiki/Prot%C3%B3tipos-de-Tela#iv020))
* A2.3. O usuário confirma a ação.
* A2.4. O sistema retira o jogo do inventário. ([MSG019](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Mensagens-do-Sistema#msg019), [IV017](https://github.com/aufgfua/Steam/wiki/Prot%C3%B3tipos-de-Tela#iv017))
* A2.5. O Caso de Uso se encerra.

### A3. Usuário deseja avaliar um Jogo

* A3.1. Após P8, o usuário solicita dar uma nota ao jogo.
* A3.2. O sistema envia um formulário para o usuário avaliar o jogo desejado.([RGN030](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Regras-de-Negocio#rgn030))
* A3.3. O usuário preenche todos os dados.
* A3.4. O Sistema pede uma confirmação da nota dada.([RGN031](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Regras-de-Negocio#rgn031), [MSG023](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Mensagens-do-Sistema#msg023))
* A3.5. O usuário confirma.
* A3.6. O caso de uso se encerra. 

## Fluxos de Exceção

### E1. Adicionar um jogo que já pertence ao inventário

* E1.1. Após P2, o usuário solicita adicionar um jogo que já se encontra no inventário.
* E1.2. O sistema informa que o jogo já está no inventário. ([MSG021](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Mensagens-do-Sistema#msg021), [IV006](https://github.com/aufgfua/Steam/wiki/Prot%C3%B3tipos-de-Tela#iv006))
* E1.3. O Caso de Uso se encerra.

### E2. Remover um jogo que não está mais no inventário

* E2.1. Após P2, o usuário solicita remover um jogo que não se encontra mais no inventário.
* E2.2. O sistema informa que o jogo não se encontra mais no inventário. ([MSG022](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Mensagens-do-Sistema#msg022))
* E2.3. O Caso de Uso se encerra.