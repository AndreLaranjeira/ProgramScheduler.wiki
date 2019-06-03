## Visão Geral
O programa shutdown é o mais simples de todos eles, pois a sua tarefa é enviar o sinal de parada para o escalonador.

## Fluxo de execução
1. Tenta adquirir a fila de mensagens top-level (para detalhes da fila de mensagens, acesse a página [Especificações](https://github.com/AndreLaranjeira/ProgramScheduler/wiki/Especificações)). Caso a fila não exista, isso indica que o _Scheduler_ não está em execução. O programa então retorna SCHEDULER_DOWN, exibe uma mensagem de erro e encerra sua execução.
* O fato da fila de mensagens existir não é garantia de que o _Scheduler_ está rodando, pois uma fila com a mesma key pode ter sido criada por outro processo. Neste caso, o comportamento do programa é desconhecido.

2. Adquire a mensagem enviada pelo _Scheduler_ que informa qual é o PID (_process ID_) do próprio _Scheduler_.
* A chamada para receber essa mensagem é não blocante, portanto, se a mensagem não estiver presente na fila no momento da checagem, o programa retorna UNKNOWN_SCHEDULER_PID, exibe uma mensagem de erro e encerra sua execução.

3. Envia um signal SIGINT para o _Scheduler_, utilizando o PID obtido pela fila de mensagens, para sinalizar o término da execução do _Scheduler_.