# Regras de Negócio


## RGN001.
 Os pedidos ainda não pagos são apresentados junto ao estado de pagamento, data de criação do pedido, data do vencimento do pedido e nome do produto solicitado.

## RGN002.
 O sistema informa o preço total e a previsão da entrega do pedido.

## RGN003.
 O sistema fornece dois métodos de pagamento: cartão de crédito ou boleto bancário.

## RGN004.
 Este formulário deve possuir o CPF, agência bancária, número do cartão de crédito, a senha e o código do cartão junto com a sua sigla.  

## RGN006.
 O sistema fornece os dados do cartão de crédito e o valor da transação para finalizar o pagamento, os dados do cartão de crédito são: número do cartão, senha e o código do cartão junto com a sua sigla. Já a transação deve ser paga através da moeda nacional brasileira, caso contrário, o Sistema notifica o usuário com a <MSG006> alertando o erro.

## RGN007.
 O sistema exibe o nome do produto junto com seu preço, a data em que o jogo estará disponível, a empresa desenvolvedora e publicadora.

## RGN008.
 No método de pagamento por boleto bancário, o sistema concede uma data limite para o usuário pagar seu produto. O formulário deve solicitar o Nome Completo, CPF e CEP do usuário.

## RGN009.
 Se o sistema validar os dados do formulário, exibirá a <MSG009> e o usuário pode prosseguir para o próximo passo, que permite imprimir o boleto com as informações do valor, data de vencimento, numero da agência e o código. Caso os não forem validados, aparecer-se-á a <MSG007> informando um erro no pagamento e ele será convocado a inserir novamente seus dados.