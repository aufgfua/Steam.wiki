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

### A1. O usuário deseja adicionar um jogo não catalogado

* A1.1. Após P8, o usuário solicita adicionar mais um jogo ao seu inventário.
* A1.2. O sistema exibe as opções para adição de jogo. ([RGN005](https://github.com/aufgfua/Steam/wiki/Especificação-das-Regras-de-Negocio#rgn005), [IV014](https://github.com/aufgfua/Steam/wiki/Protótipos-de-Tela#iv014), )
* A1.3. O usuário solicita adicionar um jogo não catalogado.
* A1.4. O sistema informa a opção escolhida do usuário. ([IV016](https://github.com/aufgfua/Steam/wiki/Protótipos-de-Tela#iv016))
* A1.5. O usuário adiciona o produto não catalogado ao seu inventário Steam.
* A1.6. O sistema informa que o produto fora adicionado com êxito. ([MSG020](https://github.com/aufgfua/Steam/wiki/Especificação-das-Mensagens-do-Sistema#msg020), [IV018](https://github.com/aufgfua/Steam/wiki/Protótipos-de-Tela#iv018))
* A1.7. O Caso de Uso se encerra.

### A2. O usuário deseja remover um jogo do inventário

* A2.1. Após P1, o usuário solicita remover um jogo do inventário.
* A2.2. O sistema informa uma notificação, requisitando uma confirmação do usuário.
([RGN024](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Regras-de-Negocio#rgn024), [MSG005](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Mensagens-do-Sistema#msg005), [IV020](https://github.com/aufgfua/Steam/wiki/Prot%C3%B3tipos-de-Tela#iv020))
* A2.3. O usuário confirma a ação.
* A2.4. O sistema retira o jogo do inventário. ([MSG019](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Mensagens-do-Sistema#msg019), [IV017](https://github.com/aufgfua/Steam/wiki/Prot%C3%B3tipos-de-Tela#iv017))
* A2.5. O Caso de Uso se encerra.

## Fluxos de Exceção

### E1. Adicionar um jogo que já pertence ao inventário

* E1.1. Após P2, o usuário solicita adicionar um jogo que já se encontra no inventário.
* E1.2. O sistema informa que o jogo já está no inventário. ([MSG021](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Mensagens-do-Sistema#msg021), [IV006](https://github.com/aufgfua/Steam/wiki/Prot%C3%B3tipos-de-Tela#iv006))
* E1.3. O Caso de Uso se encerra.

### E2. Remover um jogo que não está mais no inventário

* E2.1. Após P2, o usuário solicita remover um jogo que não se encontra mais no inventário.
* E2.2. O sistema informa que o jogo não se encontra mais no inventário. ([MSG022](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Mensagens-do-Sistema#msg022))
* E2.3. O Caso de Uso se encerra.