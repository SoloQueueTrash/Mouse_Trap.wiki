![Componentes](images/sketch.jpg)

# Ratoeira física

A estrutura da ratoeira foi construída com uma base de madeira e uma rede de metal à sua volta. Essa configuração
permite a entrada de luz para garantir iluminação adequada para as fotos capturadas. A caixa possui uma porta em um dos
lados, na qual foi anexado um motor servo e um sensor de movimento PIR (Passive Infrared), ambos conectados a um Arduino
Uno.

O Arduino Uno desempenha o papel do micro controlador do sistema. Ele coordena a abertura e o fecho da porta com base
nos sinais recebidos do sensor e nos comandos do sistema.

No lado oposto da estrutura, encontra-se o RaspberryPi, que está ligado à câmara. O Arduino está conectado ao
RaspberryPi através de um cabo usb, permitindo a comunicação entre estes componentes e o fornecimento de energia ao
Arduino. É importante salientar que o RaspberryPi precisa ser conectado a uma fonte de alimentação externa para que
possa operar adequadamente.

Essa disposição física dos componentes, com o Arduino a controlar a porta e a processar os dados do sensor, e o
RaspberryPi com a câmara, permite a integração eficiente entre os dispositivos, possibilitando o funcionamento correto
da ratoeira automática.

![Caixa da ratoeira](images/caixa.jpg)

![Painel frontal da ratoeira](images/frontal.jpg)

# Arduino

O código desenvolvido para o Arduino desempenha um papel fundamental no sistema, atuando como o principal micro
controlador. Esse código permite a abertura e o fecho da porta, bem como a deteção de movimento pelo sensor.

O código é baseado em uma máquina de estados alterando o estado da porta de acordo com os requisitos do sistema. Esta
abordagem permite que o Arduino seja responsável por garantir o correto funcionamento da porta e a deteção de movimento.

![Máquina de estados representada no Arduino](images/diagrama_arduino.png)

Entrando pela componente mais prática desta máquina de estados, os estados são representados por variáveis globais. Isto
é, inicialmente começa-se com a \textit{flag} relativa ao movimento a 0, e enquanto esta tiver valor igual 0, tanto o
Arduino pode receber comandos a executar como detetar movimento e caso o detete, vai enviar essa informação ao
controlador (RaspberryPi). Caso não receba qualquer mensagem deste controlador, vai acabar por fechar a porta da
ratoeira automaticamente passado 5 segundos e enviar consecutivamente uma notificação a dizer que foi feito um fecho
automático da porta, tal como se tinha definido nos requisitos.

Já com a porta fechada (sendo ou não proveniente da deteção de movimento), o Arduino entra num estado onde fica
eternamente à espera de comandos vindos do lado do servidor. Quando recebe a ordem de abertura da porta, então volta ao
seu estado inicial de alerta relativamente a movimento.

![Controlo da porta através do servo](images/antes.png)
![Controlo da porta através do servo](images/depois.png)

![Sensor de movimento PIR (Após a deteção de movimento é enviada uma notificação para a porta série)](images/sens1.png)
![Sensor de movimento PIR (Após a deteção de movimento é enviada uma notificação para a porta série)](images/sens2.png)

# RaspberryPi

O RaspberryPi desempenha o papel de intermediário, executando código Python, que atua como o servidor principal do
sistema. Este servidor precisa estabelecer comunicação tanto com o Arduino como com o cliente na aplicação móvel. É
também responsável por receber pedidos para tirar e armazenar fotografias por meio de um módulo de câmara RaspberryPi,
conectado à placa.

O servidor permite solicitar o estado atual da porta conectada ao Arduino e alterá-lo, podendo alternar entre aberto e
fechado. Para lidar com a comunicação entre o servidor e o Arduino, são utilizadas portas série, já que ambos os
componentes estão fisicamente conectados por um cabo (USB Tipo-A Macho / USB Tipo-B Macho).

A comunicação com o cliente móvel é realizada através de pedidos e respostas HTTP, utilizando uma API baseada em REST (
\textit{Representational State Transfer}). Como a aplicação Android precisa controlar a ratoeira, quando um cliente
pressiona um botão na interface gráfica, ele envia um pedido GET especificado pelo caminho \textit{ip:port/path} para o
servidor. O servidor processa esse pedido e retorna a resposta no formato \textit{JSON}, que pode conter uma confirmação
de ação ou uma mensagem de erro.

Dado que o cliente pode executar várias pedidos, abaixo está uma tabela que relaciona essas ações com os respetivos
\textit{endpoints}, que representam o caminho para aceder um recurso.

| Comando     | Ação                        | _Endpoint_              |
|-------------|-----------------------------|-------------------------|
| cmd\_open   | Abrir porta                 | /arduino/cmd\_open      |
| cmd\_close  | Fechar porta                | /arduino/cmd\_close     |
| cmd\_photo  | Capturar fotografia         | /photo/cmd\_photo       |
| cmd\_photo  | Última fotografia capturada | /photo/cmd\_recentPhoto |
| cmd\_status | Estado da porta             | /status                 |

Embora a maioria dos pedidos sejam feitos pela aplicação Android, numa fase inicial, quando o movimento é detetado pelo
sensor, o servidor precisa receber essa notificação e encaminhá-la para o cliente juntamente com uma imagem.

Para implementar essa funcionalidade, foi necessário criar uma _thread_ que estivesse constantemente à escuta de uma
mensagem (cmd\_detected) enviada pelo Arduino. O objetivo dessa _thread_ é notificar o servidor sobre a deteção de
movimento e, por sua vez, notificar o cliente na aplicação Android.

O servidor possui uma funcionalidade adicional, que é a capacidade de armazenar imagens na sua memória interna. Essas
imagens são guardadas no diretório chamado _images_. Além disso, o servidor possui um diretório chamado _logs_, onde são
registados todos os acessos ao servidor e os comandos recebidos do Arduino.

# Aplicação Móvel

A aplicação móvel funciona como ponto de entrada para o utilizador, permitindo-lhe gerir as suas ratoeiras.
No ecrã inicial, o utilizador pode consultar o estado atual das suas ratoeiras, bem como controlá-las diretamente a
partir da lista.

![Ecrã inicial da aplicação](images/phone0.png)

É também possível adicionar novas ratoeiras, fornecendo para isso o endereço de rede.

![Ecrã de adicionar ratoeira](images/phone1.png)

Por fim, o utilizador pode consultar o estado detalhado de uma ratoeira, bem como a fotografia mais recente. Nesse ecrã,
pode também controlar a ratoeira e solicitar uma nova fotografia.

![Ecrã de controlar ratoeira](images/phone2.png)

Aquando da integração com o servidor (RaspberryPi), serão implementadas notificações _push_ para alertar o utilizador de
eventos relevantes na ratoeira.

No que toca à tecnologia utilizada, optou-se pela plataforma de desenvolvimento Flutter (da Google).
Esta escolha deveu-se, sobretudo, à facilidade de programação e compatibilidade com múltiplas plataformas (Android, iOS,
Windows, OSX, Linux e Web).
