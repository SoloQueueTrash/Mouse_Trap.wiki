## Descrição do sistema

A ratoeira foi projetada para permitir a captura de fotografias do que está em seu interior e ser controlada por meio de
uma aplicação móvel. Quando ocorre a deteção de algo no interior da ratoeira, esta deve enviar uma notificação,
juntamente com uma fotografia, para o dispositivo móvel do utilizador. Após receber essa notificação, o utilizador pode
decidir se deseja deixar a porta aberta ou fechá-la. Caso o utilizador não responda dentro de 5 segundos, a porta será
fechada automaticamente.

Independentemente da deteção de algo no interior da ratoeira, a aplicação móvel deve permitir solicitar uma nova
fotografia e controlar a abertura/fecho da porta. Além disso, a aplicação deve ser capaz de controlar mais de uma
ratoeira, permitindo ao utilizador gerir várias ratoeiras simultaneamente.

Através da aplicação móvel, o utilizador tem o controlo total sobre as ratoeiras, podendo visualizar o estado atual da
porta (aberta/fechada), solicitar novas fotografias, abrir e fechar a porta conforme desejado.

### Requisitos Não Funcionais

- Aviso para o dono deve demorar menos de 3s;
- Abrir/fechar a porta deve demorar menos de 3s;
- Deteção de algo dentro da caixa deve demorar menos de 2s;
- A aplicação deve poder controlar várias ratoeiras;
- A ratoeira deve ser fácil de mover e de montar/desmontar;
- Um utilizador deve apenas conseguir controlar as suas ratoeiras.

## Requisitos Funcionais

| Input                                              | Output                                                                         |
|----------------------------------------------------|--------------------------------------------------------------------------------|
| Detetar movimento dentro da caixa                  | Alertar utilizador (Tirar foto e enviar para aplicação); Iniciar contador (5s) |
| Na aplicação, clicar botão de Abrir/fechar a porta | Abrir/Fechar a porta; Atualizar status da porta na aplicação                   |
| Na aplicação, clicar botão de tirar foto           | Tirar foto e enviar para aplicação                                             |
| Contador chegar ao fim                             | Fechar a porta; Atualizar status da porta na aplicação                         |

## Formulário de requisitos

|                  |                                                                                                                                                     |
|------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------|
| Nome             | Mouse Trap                                                                                                                                          |
| Propósito        | Ratoeira com fecho da porta automática ou manual (controlado via telemóvel), que permite tirar fotos                                                |
| Input            | botão de abrir/fechar, botão de fotografia                                                                                                          |
| Outputs          | Comportamento da porta; Na aplicação: Estado da porta e visualização da fotografia                                                                  |
| Funções          | Abrir/fechar porta; Notificar aplicação; Tirar fotografia                                                                                           |
| Desempenho       | Aviso para o dono deve demorar menos de 3s; Abrir/fechar a porta deve demorar menos de 3s Deteção de algo dentro da caixa deve demorar menos de 2s; |
| Custo            | Por volta de 150€ por ratoeira                                                                                                                      |
| Energia          | Ligado a uma tomada                                                                                                                                 |
| Peso e dimensões | 26.5 x 20.5 x 14.5cm; 1 Kg                                                                                                                          |
