## Fluxograma:

![so_fluxo_grama](https://user-images.githubusercontent.com/24704584/58732734-c434c000-83c8-11e9-832e-f905317a1ba9.png)

## Fluxo:
1. O usuário inicia o _Scheduler_: `./scheduler <topology> [&]`. Para mais detalhes de compilação e execução, veja a página [Uso](https://github.com/AndreLaranjeira/ProgramScheduler/wiki/Uso).

2. Inicia 2 filas de mensagens para comunicação entre: [_Execute_ | _Scheduler_ | _Shutdown_] e [_Scheduler_ | _Nodes_].
Para mais detalhes, acesse a página [Especificações](https://github.com/AndreLaranjeira/ProgramScheduler/wiki/Especifica%C3%A7%C3%B5es) na seção Filas de mensagens.

3. Inicia a topologia selecionada, dando fork de todos os nós, enviando via parâmetro o _ID_ do nó e o _ID_ dos vizinhos.

4. Em caso de erro ao criar o nó, o nó que deu erro envia um _SIGNAL ABORT_ para o _Scheduler_ que acionará uma flag de pânico. Para mais detalhes dos sinais utilizados, confira a página [Especificações](https://github.com/AndreLaranjeira/ProgramScheduler/wiki/Especifica%C3%A7%C3%B5es) na seção sinais.

5. Caso a flag de pânico esteja acionada, o _Scheduler_ envia um _SIGNAL TERMINATE_ para todos os nós criados, aguardando seu encerramento, por fim, destrói as filas de mensagens e finaliza.

6. Inicializa uma tabela de escalonamento e arquivamento dos dados (Horário de início, nº do job, delay, argumentos do job, entre outros). Para mais informações sobre os dados na tabela, acesse a página Especificações na seção Estruturas de dados).

7. Envia o _PID_ do _Scheduler_ para o _Shutdown_ pela fila de mensagens top-level (veja [Especificações](https://github.com/AndreLaranjeira/ProgramScheduler/wiki/Especifica%C3%A7%C3%B5es), seção Fila de Mensagens) para que o processo _shutdown_ consiga enviar um SIGINT para o escalonador, esse signal iniciará o processo de shutdown no escalonador.

8. Ao executar o _Execute_: `./execute <delay> <./program_name> [params ...]`, ele envia uma mensagem ao _Scheduler_ com o delay, nome do programa e argumentos a serem executados, e finaliza.

9. Armazena na tabela o job a ser executado e recalcula o escalonamento, salvando também os dados de horários (horário de pedido de execução, horário mínimo para inicio de execução).

10. Envia para o _Node 0_ o job escolhido para execução e salva o horário que foi dado a ordem de execução.

11. _Node 0_ envia a mensagem de execução para seus vizinhos, e seus vizinhos enviam para os respectivos vizinhos, com exceção do vizinho que enviou a ordem de execução, propagando a mensagem de execução para todos os _Nodes_.

12. Após espalhar a mensagem de execução para os vizinhos, o _Node_ salva o horário de início da execução, cria outro processo para execução do programa ordenado e aguarda o retorno da execução do programa. Este padrão se repete em todos os nós.

13. Após finalização do programa ordenado, o _Node_ salva o horário de termino e o retorno do programa, retira todas as mensagens destinadas a ele da fila de mensagens e, por fim, envia para o menor nó vizinho todos esses dados encapsulados em uma mensagem, levando a informação de execução do programa até o topo da topologia (_Node 0_).

14. _Node 0_ envia para o _Scheduler_ a mensagem com os dados de execução do _Node 0_ ou dos outros _Nodes_. Enviando assim todos os dados de execução de todos os nós, um a um.

15. Salva na tabela, no campo do job que está executando as métricas de execução, um a um. Ao receber as métricas de todos os nós escalona o próximo job (retorne ao passo 10).

16. Ao executar o _Shutdown_ `./shutdown`, ele irá ler na fila de mensagem o _PID_ do _Scheduler_ e enviar um _SIGNAL INTERRUPT_ para o encerramento mais imediato possível.

17. O shutdown inicia com os nós ociosos, portanto, caso exista algum job em execução, aguarda-se o retorno desse job. Após isso, calcula-se os tempos de execução (turnaround, horário da primeira execução do job, horário do ultimo termino de execução, entre outros) para todos os jobs que executaram corretamente (retorno igual a 0), exibindo no terminal toda a tabela de execução por ordem de execução.
Na tabela aparecem também, sem as métricas dos tempos de execução, os jobs que não foram executados e os jobs que encerraram com erro (retorno diferente de 0). Finalmente, as filas são destruídas, os _Nodes_ criados são mortos via SIGINT, o escalonador aguarda o encerramento dos processos filhos (_nodes_) e encerra.