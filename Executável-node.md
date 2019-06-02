## Visão geral

O executável node tem duas funções essenciais: gerenciar a comunicação com outros nós da topologia e gerenciar a criação/execução do processo para o programa solicitado. 

## Escolhas de implementação

O nó foi pensado para que o mesmo programa pudesse ser usado nas 3 topologias sem nenhuma alteração, ou para que não existisse 3 ramos de execução dentro do programa. Para tanto, a única informação conhecida pelo nó é o seu ID e os ID's dos seus vizinhos, os vizinhos são os nós com os quais um dado nó pode se comunicar diretamente.

## Fluxo de execução

1. Inicialização
* Checagem dos quantidade e do valor dos argumentos (apenas inteiros).
* Alocação do espaço para os ID dos vizinhos.
* Atribuição do signal SIGTERM para a função que encerra a execução do nó.
* Qualquer erro nas etapas acima culmina com a finalização do programa. [Especificações](https://github.com/AndreLaranjeira/ProgramScheduler/wiki/Especificações), seção Códigos de retorno.

2. Loop principal
* Verifica a fila de mensagens por mensagens com o 'recipient' igual ao seu ID, com uma chamada blocante. Para mais detalhes sobre as mensagens, acesse a página [Especificações](https://github.com/AndreLaranjeira/ProgramScheduler/wiki/Especificações) na seção Filas de mensagens.
* Trata a mensagem de acordo com o seu tipo, sendo que para o nó apenas dois tipos são relevantes: o tipo 'program' e o tipo 'metrics'.
***

* Para uma mensagem do tipo 'program':
okijhug
* Para uma mensagem do tipo 'metrics':
lpokijhu

3. Encerramento

* A execução do nó se encerra com a função 'handle_terminate' que está atribuida ao sinal SIGTERM. A única tarefa que ela precisa fazer antes de encerrar é liberar o espaço usado para guardar os ID's dos nós vizinhos.
* O sinal SIGTERM é a única maneira de encerrar a execução do nó.