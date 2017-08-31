# Requisitos Não Funcionais

## Usabilidade

_Defina aqui os requisitos de qualidade como a facilidade de uso, facilidade de aprendizagem, padrões de usabilidade e localização._

* A plataforma está disponível em Português, Inglês e Espanhol;
* Todas as páginas disponibilizadas pelo site seguem o layout [Creative](https://blackrockdigital.github.io/startbootstrap-creative/) do Bootstrap e apresentam [a logo do sistema](https://steamstore-a.akamaihd.net/public/shared/images/responsive/share_steam_logo.png) no canto superior esquerdo com tamanho 100px por 100px;
* Enquanto dentro de uma text box, as setas do teclado devem possibilitar a navegação entre dados previamente inseridos para facilitar o preenchimento da mesma.

## Confiabilidade

_Defina aqui como o produto ou sistema se comportará em situações de estresse ou adversas. Defina os níveis de aceitação e como eles serão medidos e avaliados. Tópicos sugeridos são disponibilidade, frequência de falhas e recuperação._

* Em caso de queda do servidor principal, qualquer interação com o sistema deve ser direcionada a um servidor secundário gerenciado pela [Locaweb](https://www.locaweb.com.br/servidores/servidores-gerenciados/?gclid=CjwKCAjwxJnNBRAMEiwA8X_-QTp-umrDqIznmBqxDz1dXkS9I--HlLWrXPLNYXwpjpyIM35hvKNlRhoCdv0QAvD_BwE);
* Caso alguma queda no sistema aconteça, ainda com internet e luz disponíveis, o servidor principal deve conseguir se reiniciar em até 2 minutos.


## Performance

_Defina aqui questões de performance como o tempo de resposta, vazão de informação, capacidade e tempos para iniciação e finalização do sistema._

* Em um [computador](http://www.extra.com.br/Informatica/Notebook/notebook-positivo-stilo-one-xc3550-com-intel-quad-core-2gb-32gb-ssd-leitor-de-cartoes-hdmi-bluetooth-webcam-led-14-e-windows-10-9233539.html?utm_medium=cpc&utm_source=gp_pla&IdSku=9233539&idLojista=15&s_kwcid=AL!427!3!105526400427!!!g!315502492967!&utm_campaign=INFO_Notebooks_Shopping&ef_id=Wad64QAAAFvfq3wI:20170831035008:s) com velocidade de processamento de 1.4GHz e 2GB de RAM disponíveis, o sistema deve conseguir abrir em até 40 segundos.
* 

## Suportabilidade

Defina aqui a suportabilidade e manutenibilidade do sistema como a adaptação e evolução, compatibilidade, configurações e escalabilidade. Inclua também os requisitos referentes a instalação, nível de suporte e manutenção. 