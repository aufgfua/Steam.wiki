# Comprar um produto

    Resumo: neste caso de uso, o usuário tem a possibilidade de compras e pagamentos de produtos através da loja, pela qual ele pode visualizar, selecionar e remover os produtos desejados.
    Tipo: Abstract.
    Atores: Primário: RegisteredUser.

# Fluxo Principal de Eventos

    P1. O usuário seleciona o produto a ser comprado.
    P2. O sistema adiciona o produto selecionado no carrinho. (RGN001, MSG001, AF001)
    P3. O usuário confirma o produto presente no carrinho.
    P4. O sistema apresenta um formulário de preenchimento do endereço do usuário. (RGN002)
    P5. O usuário preenche o formulário e confirma o endereço.
    P6. O sistema apresenta as formas de pagamento disponíveis. (RNG003)
    P7. O usuário seleciona a forma de pagamento desejada.
    P8. O sistema solicita os dados de pagamento. (RNG004)
    P9. O usuário preenche os dados de pagamento.
    P10. O sistema pede a confirmação dos dados de pagamento.
    P11. O usuário confirma os dados de pagamento.
    P12. O sistema valida a compra e envia um e-mail de confirmação da compra.
    P13. O caso de uso se encerra.

## Fluxos Alternativos

### A1. Usuário Cancela a Compra

    A1.1. Após P2, o usuário recusa a compra do produto.
    A1.2. O sistema pede uma confirmação do cancelamento do pedido.
    A1.3. O usuário confirma o cancelamento.
    A1.4. O caso de uso se encerra.

### A2. O usuário adiciona outro produto ao carrinho pré confirmação de compra

    A2.1. Em qualquer momento durante P4-P10, o usuário seleciona adicionar outro produto ao carrinho.
    A2.2. O sistema informa que os dados já preenchidos terão que ser reinseridos. (RNG005, MSG002)
    A2.3. O usuário confirma a condição informada pelo sistema.
    A2.4. Retorna a P1.

## Fluxos de Exceção

### E1. Erro ao preencher dados de pagamento

    E1.1. Após P9, o sistema identifica que um dos campos foi preenchido de forma inválida pelo usuário. (RNG006)
    E1.2. O sistema envia uma notificação para a tela do usuário. (MSG003)
    E1.3. O usuário confirma a notificação para reenvio de dados.
    E1.4. Retorna a P9.

### E2. Erro no preenchimento do formulário de endereço

    E2.1. Durante P4, o usuário informa seu CEP.
    E2.2. O sistema identifica que o CEP informado é internacional, ou seja, fora do Brasil.
    E2.3. O sistema envia uma notificação para o usuário informando o ocorrido.
    E2.4. O Caso de Uso encerra.
