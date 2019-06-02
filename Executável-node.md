## Visão geral

O executável node tem duas funções essenciais: gerenciar a comunicação com outros nós da topologia e gerenciar a criação/execução do processo para o programa solicitado.

## Fluxo de execução

### 1. Inicialização
* Checagem dos quantidade e do valor dos argumentos (apenas inteiros).

* Alocação do espaço para os ID dos vizinhos.

* Atribuição do signal SIGTERM para a função que encerra a execução do nó.

* Qualquer erro nas etapas acima culmina com a finalização do programa. [Especificações](https://github.com/AndreLaranjeira/ProgramScheduler/wiki/Especificações), seção Códigos de retorno.

### 2. Loop principal
* Verifica a fila de mensagens por mensagens com o 'recipient' igual ao seu ID, com uma chamada blocante. Para mais detalhes sobre as mensagens, acesse a página [Especificações](https://github.com/AndreLaranjeira/ProgramScheduler/wiki/Especificações) na seção Filas de mensagens.

* Trata a mensagem de acordo com o seu tipo, sendo que para o nó apenas dois tipos são relevantes: o tipo 'program' e o tipo 'metrics'.

#### Para uma mensagem do tipo 'program': 
1. Realiza o broadcast da ordem de execução para os nós vizinhos, com exceção do vizinho que lhe enviou a mensagem.
2. Atualiza o ID do último job executado.
3. Captura o horário de inicio do programa
4. Realiza as diretivas Unix `fork()` e `execvp()` para criar o processo do programa solicitado.
5. Aguarda o processo filho encerrar com a diretiva `wait(&state)`.
6. Captura o horário de término do programa
7. Esvazia as mensagens da fila, ignorando qualquer mensagem do tipo 'program' e encaminhando as do tipo 'metrics'.
8. Envia uma mensagem com as métricas para o menor vizinho.

#### Para uma mensagem do tipo 'metrics':
1. Troca o campo 'recipient' da mensagem recebida para seu menor ID de vizinho.
2. Reenvia a mensagem na fila.

### 3. Encerramento

* A execução do nó se encerra com a função 'handle_terminate' que está atribuida ao sinal SIGTERM. A única tarefa que ela precisa fazer antes de encerrar é liberar o espaço usado para guardar os ID's dos nós vizinhos.

* O sinal SIGTERM é a única maneira de encerrar a execução do nó.

## Escolhas de implementação

1. O nó foi pensado para que o mesmo programa pudesse ser usado nas 3 topologias sem nenhuma alteração, ou para que não existisse 3 ramos de execução dentro do programa. Para tanto, a única informação conhecida pelo nó é o seu ID e os ID's dos seus vizinhos, os vizinhos são os nós com os quais um dado nó pode se comunicar diretamente.

2. Com o objetivo de facilitar o tratamento das colisões das mensagens durante a propagação pela topologia, o ID do job foi convencionado para ser monotônico crescente, pois dessa forma qualquer mensagem com o ID de job menor ou igual ao último que foi executado pode ser descartada sem problemas.

3. Com o objetivo de facilitar o tratamento das colisões das mensagens durante a propagação pela topologia, o retorno das metricas de execução é sempre feito repassando a mensagem para o nó vizinho de menor ID, dessa forma as metricas conseguem retornar ao escalonador sem que haja colisões. Como nessa fase da execução os tempos referentes ao programa já foram capturados, o grupo abriu mão da velocidade de propagação, pois fixamos o caminho em apenas uma rota válida, em prol do melhor tratamento das colisões de mensagens na fila.

4. Para que os itens 1 e 3 sejam satisfeitos, a seguinte convenção foi estabelecida: o ID do escalonador na fila de mensagens deve, obrigatoriamente, ser menor do que qualquer nó da topologia e o único nó que receberá esse ID como vizinho será o nó 0, que é o único autorizado a comunicar com o escalonador.
