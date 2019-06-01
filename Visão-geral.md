## Fluxograma:

![so_fluxo_grama](https://user-images.githubusercontent.com/24704584/58732734-c434c000-83c8-11e9-832e-f905317a1ba9.png)

## Fluxo:
1. Inicia o _Scheduler_ `./scheduler <topology> [&]`.

2. Inicia 2 filas de mensagens para comunicação entre: _Execute_|_Scheduler_|_Shutdown_ e _Scheduler_|_Nodes_.<\br>Para mais detalhes, acesse a página [Especificações](https://github.com/AndreLaranjeira/ProgramScheduler/wiki/Especifica%C3%A7%C3%B5es) na seção Filas de mensagens.

3. Inicia a topologia selecionada, dando fork de todos os nós, enviando via parâmetro o _ID_ do nó e o _ID_ dos vizinhos.

4. Em caso de erro ao criar o nó, o nó que deu erro envia um _SIGNAL ABORT_ para o _Scheduler_ que acionará uma flag de pânico.

5. Caso a flag de pânico esteja acionada, o _Scheduler_ envia um _SIGNAL TERMINATE_ para todos os nós criados, aguardando seu encerramento, por fim, destrói as filas de mensagens e finaliza.

6. Inicializa uma tabela de escalonamento e arquivamento dos dados (Horário de início, nº do job, delay, argumentos do job, entre outros). Para mais informações sobre os dados na tabela, acesse a página Especificações na seção Estruturas de dados).

7. Envia o _PID_ do _Scheduler_ para o _Shutdown_ pela fila de mensagens top-level (veja Especificações, seção Fila de Mensagens), com o objetivo de tomar um _SIGNAL_ para finalização mais imediata possível.  
**[Favor não finalizar o _Shutdown_ forçadamente.]**

8. Ao executar o _Execute_ `./execute <delay(s)> <./program_name> [parms ...]`, ele envia uma mensagem ao _Scheduler_ com o delay, nome do programa e argumentos a serem executados, e finaliza.

9. Armazena na tabela o job a ser executado e revê o escalonamento, salvando também dados de horários (horário de pedido de execução, horário mínimo para inicio de execução).

10. Envia para o _Node 0_ o job escalonado que deve ser executado, e salva o horário que foi dado a ordem de execução.

11. _Node 0_ envia a mensagem de execução para seus vizinhos, e seus vizinhos enviam para os respectivos vizinhos, com exceção do vizinho que informou sobre a execução, propagando para frente a mensagem de execução para todos os _Nodes_.

12. Após espalhar a mensagem de execução para os vizinhos, o _Node_ salva o horário de início da execução, cria outro processo para execução do programa ordenado e aguarda o retorno da execução do programa. Este padrão se repete para todos os nós.

13. Após finalização do programa ordenado, o _Node_ salva o horário de termino e o retorno do programa. Por fim envia para o menor nó vizinho todos esses dados encapsulados em uma mensagem. Levando a informação para 'trás' até o _Node 0_.

14. _Node 0_ envia para o _Scheduler_ a mensagem com os dados de execução do _Node 0_ ou dos outros _Nodes_. Enviando assim todos os dados de execução de todos os nós, um a um.

15. Salva na tabela, no job que esta executando as métricas de execução um a um. Ao receber as métricas de todos os nós escalona outro job (Passo 10).

16. Ao executar o _Shutdown_ `./shutdown`, ele irá ler na fila de mensagem o _PID_ do _Scheduler_ e enviar um _SIGNAL INTERRUPT_ para o encerramento mais imediato possível.

17. Se algum job ainda estiver em execução, aguarda o encerramento. Se não/após isso, calcula os tempos de execução (turnaround, horário da primeira execução do job, horário do ultimo termino de execução, entre outros) para todos os jobs que executaram corretamente (retorno igual a 0), exibindo no terminal toda a tabela de execução por ordem de execução (exibindo também os jobs não executados e que não executaram corretamento (retorno diferente de 0) sem as métricas), por fim finaliza as filas e mata os _Nodes_ criados aguardando o encerramento de cada um e finaliza.