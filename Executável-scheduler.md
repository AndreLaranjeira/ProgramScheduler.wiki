## Visão Geral
Neste executável se centraliza a maior parte das funções, uma vez que ele cria todas as estruturas de comunicação e se comunica com todos os demais, logo a execução deste programa é obrigatória para o correto funcionamento dos demais.

Este programa é responsável por, criar as filas, criar a topologia, definir o valor inicial de job entre outros, além do fluxo principal, onde é realizado o escalonamento, pedidos de execução e arquivamento de metricas, para posterior computação dos dados e exibição. Abaixo segue em mais detalhes cada uma destas etapas do fluxo do _Scheduler_.

## Fluxo de Verificações e Tratamentos:
1. Verifica se o número de agumentos enviados pelo usuário esta correto. Caso não seja válido retorna e exibe o erro e finaliza.
2. Verifica se a topologia escolhida existe e define qual será a função de inicialização de topologia (esta abordagem utiliza de uma struct interna ao _Scheduler_ que relaciona o nome da topologia e seus função de inicialização). Caso não seja válido retorna e exibe o erro e finaliza.

## Fluxo de Inicialização das Filas:
1. Tenta criar/adiquirir a fila para o top_level (comunicação entre todos os programas com exceção dos nós).
2. Tenta cria/adiquirir a fila para os nós.
3. Verifica se as duas filas foram criadas, se não, destroi qualquer fila criada, retorna e exibe erro ao usuário e finaliza.

## Fluxo de Mensagens Iniciais:
1. Monta e envia ao _Shutdown_ a mensagem informando o PID do _Scheduler_ para eventual encerramento. Caso não seja possível enviar a mensagem retorna e exibe o erro e finaliza.
2. Monta e envia ao _Execute_ a mensagem informando o número do primeiro job pedido. Caso não seja possível enviar a mensagem retorna e exibe o erro e finaliza.

## Fluxo de Inicialização da Topologia:
1. Uma vez definida qual função para iniciar a topologia deverá ser chamada, é chamado a função.
2. Esta função por sua vez irá definir a quantidade de nós e crias estáticamente em uma matriz de vetores de char constante, sendo suas linhas os nós, e suas colunas os parâmentros a serem enviados: (Nome do programa, Id do nó, Id dos vizinhos..., Parâmetro que indica termino dos parâmetos).
3. Com a definição da topologia estáticamente definida é chamado a função que realiza o 'fork' dos nós.
4. Esta função irá percorrer toda a matriz linha a linha, passando para a chamada de sistema 'execvp' o endereço do programa (que é uma macro) e os argumentos que é são as colunas desta linha.
5. Se durante este processo nenhum nó enviou _SIGNAL ABORT_ ao _Scheduler_, a topologia estará criada, caso este sinal tenha sido recebido a flag de pânico indicará e será chamado a função para finalização de todos os nós criados e das filas, finalizando por fim o proprio _Scheduler_ e informando ao usuário o erro ocorrido.

## Fluxo Principal:
### Escalonamento de Jobs:
### Adição de Jobs a Lista de Escalonamento:
### Arquivamento de Métricas:

## Computação e Exibição de Métricas:
1. Percorre em loop todos os jobs da tabela, realizando para cada um, as operações abaixo.
2. Exibe o número do job, execução ou não do job, e delay.
3. Calcula e salva entre todas as metricas retornadas dos nós:
     * O melhor tempo de execução (horário de termino - horário de início)
     * O menor horário de execução
     * O maior horário de execução
     * E se alguem retornou erro (retorno diferente de 0).
4. Calcula e apresenta, caso o job tenha executado com sucesso (retorno igual a 0):
     * O tempo de turnaround (menor horário de termino de execução - Tempo de entrada na tabela)
     * O tempo do scheduler (menor horário de termino de execução - horário da ordem de execução)
     * O horário do menor tempo de início
     * O horário de maior tempo de termino
     * O menor tempo de execução no nó (horário de termino de execução no nó - horário de início de execução no nó)
     * O retorno da execução, neste caso igual a 0
5. Apresenta os demais jobs que não tenham executado, ou não tenham executado com sucesso (retorno diferente de 0), entretanto sem as métricas somente com o valor do erro retornado pelo programa em execução.
6. Apresenta o comando daquele job, bem como seus parâmetros

## Finalização:
1. Envia _SIGNAL TERMINATE_ para todos os nós criados, podendo assim os nós finalizarem quaisquer pendências, e aguarda a finalização de cada nó.
2. Finaliza as duas filas de mensagens, e caso ocorra algum erro na chamada ao sistema para finalização, é retornado erro e exibido a mensagem ao usuário.
3. Por fim, é notificado ao usuário o sucesso ao finalizar o _Scheduler_.