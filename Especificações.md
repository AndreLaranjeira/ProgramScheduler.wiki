## Códigos de retorno
**00. SUCCESS**:                Função executada com sucesso  
**01. COUNT_ARGS**:             Quantidade de argumentos inválida  
**02. INVALID_ARG**:            Argumento inválido  
**03. ALLOC_ERROR**:            Erro ao alocar memória  
**04. IPC_MSG_QUEUE_CREAT**:    Erro ao criar fila de mensagem  
**05. IPC_MSG_QUEUE_SEND**:     Erro ao tentar enviar uma mensagem  
**06. IPC_MSG_QUEUE_RECEIVE**:  Erro ao tentar receber uma mensagem  
**07. IPC_MSG_QUEUE_RMID**:     Erro ao tentar destruir uma fila de mensagens  
**08. SCHEDULER_DOWN**:         Processo Scheduler não está em execução  
**09. FORK_ERROR**:             Erro ao tentar uma chamada de sistema 'fork'  
**10. EXEC_FAILED**:            Erro ao tentar uma chamada de sistema 'exec'  
**12. ABORT_RECEIVED**:         Processo finalizado devido a um sinal de abortar  
**13. NO_JOB_ON_TABLE_ERROR**:  Tabela de jobs vazia  
**14. UNKNOWN_SCHEDULER_PID**:  PID do processo scheduler desconhecido  
**15. UNKNOWN_JOB_NUMBER**:     Numero do job desconhecido  
**16. UNKNOWN_ERROR**:          Erro desconhecido  

## Estruturas de dados
### Tabela de processos
#### Tabela do Scheduler (scheduler_table):
 * table_item *first:  
        Primeiro Job da lista de execução
 * table_item *last:  
        Ultimo Job da lista de execução
 * table_item *next:  
        Próximo job a ser executado
 * int count:  
        Quantidade de jobs da tabela
 * int last_job:  
        Número do ultimo job atribuido

#### Item da tabela (table_item):
 * int32_t job:  
        Número do job
 * int32_t node_job:  
        Representa a ordem de execução, ex: node_job = 10, siginifica que foi o 11º job a ser executado.
 * int32_t metrics_idx:   
        Número de metricas recebidas
 * msg_data_metrics metrics[N_MAX_NODES]:   
        Métricas de cada nó
 * boolean done:   
        Controle se o job ja foi ou não executado
 * struct item *next:   
        Proximo Job na lista
 * time_t arrival_time, start_time, actual_start_time:   
        Horários que o job, chegou, foi projetado para iniciar, iniciou de fato, respectivamente
 * int argc:   
        Quantidades de argumentos no job
 * char argv[MAX_ARG_NUM][MAX_ARG_LEN]:   
        Argumentos do job

#### Métricas dos nós (msg_data_metrics):
 *  int32_t job:   
        Número do job ao qual esta metrica representa
 *  int return_code:   
        Código de retorno da execução do job
 *  time_measure start_time:   
        Horário que iniciou a execução do job no nó. (time_measure é um álias para a struct tm da biblioteca time.h)
 *  time_measure end_time:   
        Horário que finalizou a execução do job no nó

## Mecanismos IPC
O projeto utiliza dois mecanismos IPC (_Inter-Process Communication_) Unix: são eles a fila de mensagens e sinais.

### Fila de mensagens
O projeto utiliza duas filas com tamanho default de 16.384 bytes com as seguinte utilizações:
* Fila 1, ou fila top-level, utilizada para comunicação entre os 3 processos com os quais o usuário interage: execute, scheduler e shutdown.
* Fila 2, ou fila nodes, utilizada para comunicação entre os nós gerentes de execução. A comunicação nessa fila respeita a topologia especificada para o escalonador.

#### Tipos de mensagens:
As mensagens enviadas pela fila de mesagem são structs como demandam a estrutura do posix, onde a mensagem e uma struct possuindo dois campos, tipo da mensagem (msg_kind, que define os tipos possíveis) e o corpo da mensagem que é uma 'union' podendo assumir o formato específico de cada tipo. Abaixo segue a estrutura de cada tipo de corpo de mensagem possível.

##### Mensagem para Execução (KIND_PROGRAM):
Estrutura de mensagem enviada pelo _Execute_ para o _Scheduler_ e do _Scheduler_ para os _Nodes_ através da topologia, informando do job que deverá ser executado. Possui os seguintes campos.
 * int32_t job:   
      Número do job do programa que deve ser executado
 * unsigned long delay:   
      Delay mínimo para inicio da execução
 * int argc:   
      Quantidade de argumentos recebidos
 * char argv[MAX_ARG_NUM][MAX_ARG_LEN]: 
      Argumentos do programa

##### Mensagem de Métricas (KIND_METRICS):
Estrutura de mensagem enviada pelos _Nodes_ através da topologia até o _Scheduler_, informando das métricas de tempo obtidas. Possui os seguintes campos.
 *  int32_t job:   
      Número do job executado pelo nó
 *  int return_code:   
      Retorno do programa executado
 *  time_measure start_time:   
      Horário que iniciou-se a execução
 *  time_measure end_time:   
      Horário de termino da execução

##### Mensagem de PID (KIND_PID):
Estrutura de mensagem enviada geralmente pelo _Scheduler_ para o _Shutdown_, informando o PID do próprio Scheduler. Possui os seguintes campos.
 * long sender_id:   
      ID de quem esta enviando a mensagem
 * pid_t pid:   
      E seu respectivo PID

##### Mensagem de Requisição de job (KIND_JOB):
Estrutura de mensagem enviada pelo _Scheduler_ para o _Execute_ e pelo _Execute_ para o próprio _Execute_, informando número do próximo job. Possui os seguintes campos.
  * int32_t job_num:  
      Número do próximo job.

##### Mensagem de Métricas (KIND_ERROR):
Esta estrutura não possui um corpo de mensagem, somente o tipo, entretanto seu recebimento indica que ocorreu algum erro (Não muito utilizado de fato).

### Sinais
Neste projeto utilizamos comunicação via sinais (enviando e tratando sinais) através de 3 tipos de processos diferentes, que serão detalhados abaixo.

#### Node
Envia _SIGNAL INTERRUPT_ ao _Scheduler_ caso algum erro não contornável ocorra, como por exemplo, erro ao alocar mémoria.

Trata _SIGNAL TERMINATE_ finalizando variaveis alocadas.


#### Scheduler
Envia _SIGNAL TERMINATE_ para todos os nós da topologia criados ao receber um _SIGNAL ABORT_ ou _SIGNAL TERMINATE_.

Trata _SIGNAL ABORT_ apenas durante a criação dos nós. Caso este sinal seja recebido, isto indica que a topologia de nós não pode ser criada com sucesso, possivelmente por um processo filho não conseguir realizar uma chamada exec para o executável do nó. O tratamento desse sinal é a destruição de toda a topologia usando (por meio do envio de _SIGNAL TERMINATE_ para todos os nós) e o encerramento das filas de mensagens. Diferente do tratamento dado ao _SIGNAL INTERRUPT_, não há impressão de métricas coletadas pois a topologia dos nós não foi inicializada com sucesso.

Trata _SIGNAL INTERRUPT_ durante todo o tempo, para eventual necessidade de algum processo encerrar o _Scheduler_ por algum eventual erro, comando do usuário (shutdown), ou via bash (Ctrl + C). O tratamento desse sinal é a impressão das métricas coletadas pelo _Scheduler_ ao longo de seu funcionamento, a destruição de toda a topologia (por meio do envio de _SIGNAL TERMINATE_ para todos os nós) e o encerramento das filas de mensagens.


#### Shutdown
Envia _SIGNAL INTERRUPT_ para o _Scheduler_ com objetivo encerrar o funcionamento do _Scheduler_.