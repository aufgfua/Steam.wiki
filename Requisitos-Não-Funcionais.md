# Requisitos Não Funcionais

## Usabilidade

_Defina aqui os requisitos de qualidade como a facilidade de uso, facilidade de aprendizagem, padrões de usabilidade e localização._

* A plataforma está disponível em Português, Inglês e Espanhol;
* Todas as páginas disponibilizadas pelo site devem seguir o layout [Creative](https://blackrockdigital.github.io/startbootstrap-creative/) do Bootstrap e apresentar [a logo do sistema](https://steamstore-a.akamaihd.net/public/shared/images/responsive/share_steam_logo.png) no canto superior esquerdo da tela com tamanho 180px por 180px;
* Enquanto dentro de uma text box, as setas do teclado devem possibilitar a navegação entre dados previamente inseridos para facilitar o preenchimento da mesma.

## Confiabilidade

_Defina aqui como o produto ou sistema se comportará em situações de estresse ou adversas. Defina os níveis de aceitação e como eles serão medidos e avaliados. Tópicos sugeridos são disponibilidade, frequência de falhas e recuperação._

* Em caso de queda do servidor principal, qualquer interação com o sistema deve ser direcionada a um servidor secundário gerenciado pela [Locaweb](https://www.locaweb.com.br/servidores/servidores-gerenciados/?gclid=CjwKCAjwxJnNBRAMEiwA8X_-QTp-umrDqIznmBqxDz1dXkS9I--HlLWrXPLNYXwpjpyIM35hvKNlRhoCdv0QAvD_BwE);
* Caso alguma queda no sistema aconteça, ainda com internet e luz disponíveis, o servidor principal deve conseguir reiniciar em até 2 minutos.


## Performance

_Defina aqui questões de performance como o tempo de resposta, vazão de informação, capacidade e tempos para iniciação e finalização do sistema._

* Em um [computador](http://www.extra.com.br/Informatica/Notebook/notebook-positivo-stilo-one-xc3550-com-intel-quad-core-2gb-32gb-ssd-leitor-de-cartoes-hdmi-bluetooth-webcam-led-14-e-windows-10-9233539.html?utm_medium=cpc&utm_source=gp_pla&IdSku=9233539&idLojista=15&s_kwcid=AL!427!3!105526400427!!!g!315502492967!&utm_campaign=INFO_Notebooks_Shopping&ef_id=Wad64QAAAFvfq3wI:20170831035008:s) com velocidade de processamento de 1.4GHz e 2GB de RAM disponíveis, o sistema (desktop) deve conseguir abrir em até 40 segundos.
* A página inicial do sistema (web) deve conseguir ser carregada em até 15 segundos com uma velocidade de internet de 800KB/s.

## Suportabilidade

_Defina aqui a suportabilidade e manutenibilidade do sistema como a adaptação e evolução, compatibilidade, configurações e escalabilidade. Inclua também os requisitos referentes a instalação, nível de suporte e manutenção._

* Códigos em Java devem obedecer às [convenções de codificações definidas pela Oracle](http://www.oracle.com/technetwork/java/codeconvtoc-136057.html);
* Para maior desacoplamento de funcionalidades, o sistema deve ser baseado em [arquitetura de microserviços](http://howtocookmicroservices.com/platform-conventions/), mantendo separados e independentes os serviços de pagamento, painel de usuário e gerenciamento de ofertas de venda. (Caso um caia, os outros devem seguir funcionando).