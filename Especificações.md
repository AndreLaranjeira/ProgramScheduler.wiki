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

## Mecanismos IPC
O projeto utiliza dois mecanismos IPC (_Inter-Process Communication_) Unix: são eles a fila de mensagens e sinais.

### Fila de mensagens
O projeto utiliza duas filas com tamanho default de 16.384 bytes com as seguinte utilizações:
* Fila 1, ou fila top-level, utilizada para comunicação entre os 3 processos com os quais o usuário interage: execute, scheduler e shutdown.
* Fila 2, ou fila nodes, utilizada para comunicação entre os nós gerentes de execução. A comunicação nessa fila respeita a topologia especificada para o escalonador.

#### Tipos de mensagens:
##### Mensagem de Erro:
##### Mensagem para Execução:
##### Mensagem de Métricas:
##### Mensagem de PID:
##### Mensagem de Requisição de job:

### Sinais
#### Node
#### Scheduler