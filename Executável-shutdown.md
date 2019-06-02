## Visão Geral
O programa shutdown é o mais simples de todos eles, a sua tarefa é enviar o sinal de parada para o escalonador.

## Fluxo de execução
1. Tenta adquirir a fila de mensagens top-level (para detalhes da fila de mensagens, acesse a página [Especificações](https://github.com/AndreLaranjeira/ProgramScheduler/wiki/Especificações)). Caso a fila não exista, retorno de `msgget()` menor que 0, o programa não pode continuar.
* O fato da fila existir não é garantia que o escalonador está rodando, pois uma fila com a mesma key pode ter sido criada por outro processo. Neste caso, o comportamento do programa é desconhecido.

2. Recebe uma mensagem do escalonador que informa qual é o PID (_process ID_) do escalonador.
* A chamada para receber essa mensagem é não blocante, portanto, se a mensagem não tiver presente na fila no momento da checagem, o programa encerra sem realizar o passo 3.

3. Envia um signal SIGINT para o escalonador, utilizando o PID que acabara de receber pela fila de mensagens, para sinalizar o término do programa.