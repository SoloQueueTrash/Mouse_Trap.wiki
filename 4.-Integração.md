Para iniciar a integração dos componentes, foi essencial conectar corretamente o sensor e o servo motor à placa Arduino.
Além disso, a câmara foi adequadamente conectada ao RaspberryPi. Essas conexões físicas foram o primeiro passo para
garantir que os componentes pudessem comunicar e interagir corretamente. Com isto, após alguns testes individuais para
cada componente, garantiu-se que o sensor detecta o movimento de forma precisa, o servo motor é capaz de controlar a
abertura e fecho da porta, conforme necessário, e a câmara captura corretamente imagens.

Essa etapa inicial de integração foi fundamental para garantir o funcionamento correto de cada componente para que fosse
possível avançar para a implementação da comunicação e interação entre o Arduino, o RaspberryPi e a aplicação Android.

Para a integração do Arduino com o RaspberryPi, estabeleceu-se uma comunicação feita por um cabo físico, por meio de uma
porta série(_/dev/ttyACM0_), permitindo que o Arduino enviasse mensagens sobre o estado da porta ou a deteção de
movimento. Essas mensagens são recebidas pelo RaspberryPi, que as processa através do código Python, funcionando como um
servidor.

A integração com a aplicação Android foi realizada por meio de um servidor HTTP. O servidor é responsável por receber e
responder a pedidos provenientes da aplicação Android, permitindo que o cliente móvel interaja com o sistema. Essa
abordagem baseada em pedidos HTTP proporciona uma comunicação eficiente e flexível entre o RaspberryPi e a aplicação
Android.

Esta integração dos diferentes componentes, tanto no que se trata da comunicação entre o Arduino e o RaspberryPi, como a
interação com a aplicação Android, permitiu que o sistema funcionasse de forma harmoniosa, possibilitando o controlo
remoto da porta e o recebimento de informações em tempo real por meio da aplicação móvel.

![Representação dos componentes](images/diagrama.png)