# Regras de Negócio


## RGN001.
 Os pedidos ainda não pagos são apresentados junto ao estado de pagamento, data de criação do pedido, data do vencimento do pedido e nome do produto solicitado.

## RGN002.
 O sistema informa o preço total e a previsão da entrega do pedido.

## RGN003.
 O sistema fornece dois métodos de pagamento: cartão de crédito ou boleto bancário.

## RGN004.
 Este formulário deve possuir o CPF, agência bancária, número do cartão de crédito, a senha e o código do cartão junto com a sua sigla.  

## RGN005.
 O sistema apresenta uma lista com os jogos já adicionados pelo usuário ao inventário. A lista encontra-se na esquerda da tela. Abaixo, ancorado na Bottom Navigation do site, há as opções de "Adicionar Jogo" e "Remover Jogo", sob a opção de "Adicionar Jogo", o usuário pode escolher adicionar um jogo steam ou não steam. Há também a opção de "Instalar o Jogo" quando o usuário seleciona um jogo em seu inventário.

## RGN006.
 O sistema fornece os dados do cartão de crédito e o valor da transação para finalizar o pagamento. Os dados do cartão são: número, senha, código de segurança e sigla. O pagamento deve ser efetuado por moeda brasileira (BRL ~ R$)

## RGN007.
 O sistema exibe o nome do produto junto com seu preço, a data em que o jogo estará disponível, a empresa desenvolvedora e publicadora.

## RGN008.
 No método de pagamento por boleto bancário, o sistema concede uma data limite para o usuário pagar seu produto. O formulário deve solicitar o Nome Completo, CPF e CEP do usuário.

## RGN009.
 Se o sistema validar os dados do formulário, exibirá a <MSG009> e o usuário pode prosseguir para o próximo passo, que permite imprimir o boleto com as informações do valor, data de vencimento, numero da agência e o código. Caso os não forem validados, aparecer-se-á a <[MSG007](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Mensagens-do-Sistema#msg007)> informando um erro no pagamento e ele será convocado a inserir novamente seus dados.

## RGN010.
 O sistema apresenta as informações do produto e armazena o número de vezes que o usuário selecionou o produto, ao selecionar duas vezes ou mais, o produto é mostrado na página inicial do sistema fixamente durante 1 semana. Juntamente as informações, a <[MSG010](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Mensagens-do-Sistema#msg010)> é exibida ao Usuário caso o estoque disponível do produto seja 100 ou menos. Caso o estoque disponível do produto seja vasto (101 ou mais), nenhuma mensagem do sistema é exibida.

## RGN011.
 O sistema solicita uma confirmação de senha do usuário toda vez que uma compra é solicitada ou cancelada. O usuário pode errar 5 vezes consecutivas sua senha, o que causará bloqueio de acesso temporário. O bloqueio de acesso pode ser desfeito após confirmação de identidade do usuário realizado por e-mail. Na tela, são exibidas duas caixas de formulário, uma pedindo a senha do Usuário e a outra a confirmação da senha.

## RGN012.
 O sistema submete os dados preenchidos manualmente pelo usuário à uma avaliação para validação dos dados. No campo de "CEP", o usuário deve inserir um CEP nacional válido (11 caracteres). No campo de "Bandeira do Cartão", o usuário deve possuir um cartão na bandeira Visa, MasterCard ou AmericanExpress. O campo de Email deve possuir dois campos, um para inserir primeiramente e outro para verificação do e-mail, o mesmo se aplica ao campo de senha. O cartão de crédito deve possuir na data de validade um ano que seja superior ou igual ao atual. O campo de nome inserido deve ser idêntico ao presente no cartão de crédito.

## RGN013.
 Após a confirmação do pagamento, o sistema envia uma notificação ao setor de venda (que organiza as chaves) para colocar o usuário na lista de recebimento da chave (ou do produto). 

## RGN014.
 Caso o produto selecionado pelo usuário seja destinado ao público adulto, o usuário deve inserir juntamente a senha, sua data de nascimento, autorizando desta forma o acesso ao conteúdo.
 
## RGN015.
 O sistema informa por meio da <[MSG015](https://github.com/aufgfua/Steam/wiki/Especifica%C3%A7%C3%A3o-das-Mensagens-do-Sistema#msg015)> que as informações preenchidas pelo usuário serão temporariamente guardadas para otimizar o processo de compra quando o novo produto for adicionado ao carrinho de compras. As informações dos formulários são descartadas quando o usuário desconecta-se do sistema.

## RGN016.
 O Sistema apresenta uma tela com as imagens dos últimos jogos lançados ainda não comprados, organizados por data de lançamento decrescente. Abaixo de cada imagem de login, estão disponíveis botões de nome "Compra" onde, ao serem acionados, iniciam o caso de uso de [Comprar Produto](https://github.com/aufgfua/Steam/wiki/CdU001-----Especifica%C3%A7%C3%A3o-do-Caso-de-Uso-%22Comprar-Produto%22#caso-de-uso-comprar-produto), objetivando a compra do produto escolhido.

 Na parte superior da tela, ainda a mesma onde o Sistema expõe últimos jogos lançados, estão disponíveis diversos botões de Dropdown.

 No Dropdown de nome "Sua Loja", estão disponíveis as opções de "Página Inicial da Loja", "Visualizados Recentemente" e "Recentemente Atualizados".

 No de nome "Jogos", estão disponíveis as opções de "Aventura", "Ação", "Casual", "Corridas" e "Esportes".
No de nome "Software", estão disponíveis as opções de "Animação e Modelação", "Desenvolvimento de Jogos", "Produção de Vídeo" e "Produção de Áudio".

 No de nome "Hardware", estão disponíveis as opções de "HTC Vive", "Playstation Movie" e "XBox Microsoft Kinect"
No de nome "Vídeos", estão disponíveis as opções de filtros de "Tipo" e "Gênero". Em "Tipo", estão disponíveis sub-opções de "Filmes", "Episódicos", "Documentários", "Tutorial" e "Gameplay". Em "Gênero", estão disponíveis sub-opções de "Ação", "Aventura", "Anime", "Comédia" e "Desenho".

 Notícias é um botão fixo que, ao ser clicado, abre uma aba descrevendo as ultimas atualizações da Steam e dos jogos disponibilizados pela mesma.

 Cada opção dos botões de dropdown é um link de direcionamento para a página específica do mesmo.

## RGN017.
 O sistema apresenta uma página informando brevemente uma sinopse do jogo. Em cima e à direita da TextLabel que fica a sinopse, há imagens mostrando screenshots de dentro do jogo, oferecendo ao usuário uma melhor ideia do que se passa durante gameplay. Abaixo da descrição está o botão de comprar e, abaixo deste, o preço do produto. O título do produto encontra-se abaixo da Label maior que mostra as imagens, no mesmo nível do botão comprar.

## RGN018.
 O sistema abre uma página que divide-se em basicamente duas Labels. Na Label da esquerda há os detalhes do pagamento (preço total do pedido, escolha do número de parcelas possíveis), nome completo do usuário, a forma de pagamento (boleto bancário ou cartão de crédito) e o endereço (CEP) para recebimento da chave do produto. Na Label da direita, há uma lista contendo o nome dos produtos que foram selecionados para compra pelo usuário. Logo abaixo desta lista de pedidos, no canto inferior direito da tela, há um botão de retornar à loja, apresentado na cor cinza.

## RGN019.
 O sistema apresenta uma mensagem de erro quando o usuário seleciona um produto para ser comprado mas não possui a idade necessária. A mensagem desaparece em 5 segundos, seguido de um envio automático do usuário a tela inicial.

## RGN020.
 O Sistema exibe uma tela com 4 caixas de texto preenchidas à esquerda, a imagem de capa do jogo à direita e um botão para prosseguir na parte inferior central da tela.

 Nas caixas de texto são apresentados, respectivamente, o Nome do Jogo, Preço Total, Previsão de Entrega e Estado do Pagamento.

 Na caixa de texto do Preço Total, o valor deve ser mostrado em R$, a previsão de entrega deve ser em formato "DD/MM/YYYY" e o estado do pagamento poder ser ou "Em Aberto" ou "Finalizado"

## RGN021.
 O Sistema bloqueia o acesso à conta do Usuário, encaminhando e-mail de desbloqueio ao Usuário.

 Na tela, é exibida uma mensagem que informa o Usuário do bloqueio e o avisa da necessidade da confirmação de sua identidade através do e-mail.

 A mensagem é dada em uma caixa de texto centralizada na tela. Abaixo do texto está localizado um botão para prosseguir com os passos do Caso de Uso em questão.

## RGN022.
 Na tela, é exibida uma mensagem que informa o Usuário que ele errou sua senha enquanto a preenchia. 

 A mensagem é dada em forma de texto centralizado na tela. 

 Abaixo da mesma está localizado um botão para prosseguir entre os passos do Caso de Uso em questão.

## RGN023.
 O sistema pede a confirmação ao usuário junto com uma pergunta, alertando se o usuário aceita os termos e privacidade do produto a ser comprado. Caso o usuário não confirmar, O usuário não poderá prosseguir com a compra.

## RGN024.
 Ao solicitar a adição ou remoção de um produto ao inventário, uma confirmação básica é solicitada pelo sistema. A confirmação é uma pergunta de "Sim" ou "Não" para confirmação se o consumidor solicitou o produto correto.

## RGN025.
 Se o usuário não possuir dinheiro suficiente para a compra do produto desejado, o sistema informará que o usuário não possui dinheiro suficiente.

## RGN026. 
 Esta tela se exemplifica em o usuário fazer sua escolha de pagamento, onde as opções são: pagar por boleto bancário ou por cartão de crédito. Caso o usuário queira pagar por boleto, ele necessita informar seu nome completo, CPF e data de nascimento. Se o usuário escolher pagar por cartão de crédito, ele deve informar o número de cartão, a agência junto com seu dígito, o código de segurança e o número de parcelas.  

## RGN027.
 A tela inicial da lista de produtos catalogados está setado para a exibição de "Jogos". Mas há também a opção para alternar de "Jogos" para "Vídeos" e, em "Hardware" para "Software". As caixas de dimensões 100x100 são populadas de acordo com as caixas de pesquisa do usuário, em caso de Jogos as caixas são preenchidas com jogos, em vídeos as caixas são preenchidos com os vídeos melhor avaliados pela comunidade. Já em Software e em Hardware são apresentados os programas / material eletrônico, placas, monitor, equipamentos periféricos etc. afiliadas com a plataforma Steam.

## RGN028. 
 Ao finalizar a compra, o sistema exibe uma tela informando a lista de todos os produtos comprados

## RGN029.
 A escolha do produto é armazenada na Steam Database, contendo o gênero e o tipo do produto selecionado pelo consumidor para apresentar eventuais produtos similares ao mesmo. 

## RGN030.
 O formulário de avaliação contem o nome do jogo, o nome do jogador e a nota da avaliação. A avaliação é feita através de uma nota que vai de zero estrelas ao máximo de cinco estrelas. Zero estrelas é igual a “MUITO RUIM” e, por sua vez, cinco estrelas correspondem a “MUITO BOM".

## RGN031.
 Depois de o usuário avaliar o jogo, o sistema solicitará ao usuário para confirmar o envio da nota que foi digitada no formulário. 
