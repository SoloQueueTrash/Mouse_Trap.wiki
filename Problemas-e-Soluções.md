Durante o desenvolvimento deste projeto, fomos confrontados com uma série de desafios e problemas que exigiram
abordagens alternativas. Esses problemas surgiram em várias etapas, desde a implementação e integração dos componentes.
Nesta secção, abordaremos os principais obstáculos encontrados, as suas causas e as estratégias adotadas para
superá-los.

# Leitura Constante de Dados

Este problema surgiu quando surgiu a necessidade de criar uma função dentro de um servidor HTTP capaz de monitorizar a
comunicação entre o Arduino e o RaspberryPi.
Num servidor HTTP normal, as funções são executadas apenas quando uma pedido é recebido.
No entanto, encontrou-se uma solução, ao criar uma _thread_ em segundo plano responsável por executar uma função
que constantemente lê o canal de comunicação.
Quando o Arduino deteta um determinado estado, ele envia uma mensagem (_cmd\_detected_) para o RaspberryPi, que,
por sua vez, cria e envia uma notificação para o dispositivo Android.

# Sensor PIR

Um dos problemas com que se deparou foi com o funcionamento do sensor de movimento PIR, em que inicialmente não se
estava a ser dado tempo suficiente para ele se configurar e ajustar ao ambiente onde se encontrava, pelo que foi
necessário dar um _setup_ de 20 segundos, ou seja, durante os primeiros 20 segundos a ratoeira está num estado de
inatividade onde não estabelece conexão com o RaspberryPi. Ainda assim o sensor é mais sensível do que o pretendido, de
tal forma que algumas deteções são incorretas. Ainda assim, o sensor serve o seu propósito de detetar movimento.

# Dificuldades gerais

Além dos problemas mencionados anteriormente, também se encontrou problemas com algumas dependências de bibliotecas e
execuções não esperadas durante o desenvolvimento. No entanto, esses problemas foram identificados e resolvidos
rapidamente em comparação com os desafios mais significativos referidos previamente. Embora tenham sido obstáculos
encontrados, eles não tiveram um impacto tão relevante no progresso do projeto.

