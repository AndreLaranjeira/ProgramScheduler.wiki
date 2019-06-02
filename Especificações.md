## Códigos de retorno

## Estruturas de dados
### Tabela de processos

## Mecanismos IPC
O projeto utiliza dois mecanismos IPC (_Inter-Process Communication_) Unix: são eles a fila de mensagens e sinais.

### Fila de mensagens
O projeto utiliza duas filas com tamanho default de 16.384 bytes com as seguinte utilizações:
* Fila 1, ou fila top-level, utilizada para comunicação entre os 3 processos com os quais o usuário interage: execute, scheduler e shutdown.
* Fila 2, ou fila nodes, utilizada para comunicação entre os nós gerentes de execução. A comunicação nessa fila respeita a topologia especificada para o escalonador.

#### Tipos de mensagens:

### Sinais
#### Node
#### Scheduler