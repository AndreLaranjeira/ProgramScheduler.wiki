## Visão Geral
Neste executável se centraliza a maior parte das funções, uma vez que ele cria todas as estruturas de comunicação e se comunica com todos os demais, logo a execução deste programa é obrigatória para o correto funcionamento dos demais.

Este programa é responsável por, criar as filas, criar a topologia, definir o valor inicial de job entre outros, além do fluxo principal, onde é realizado o escalonamento, pedidos de execução e arquivamento de metricas, para posterior computação dos dados e exibição. Abaixo segue em mais detalhes cada uma destas etapas do fluxo do _Scheduler_.

## Fluxo de Verificações e Tratamentos:
## Fluxo de Inicialização das Filas:
## Fluxo de Mensagens Iniciais:
## Fluxo de Inicialização da Topologia:
## Fluxo Principal:
### Escalonamento de Jobs:
### Adição de Jobs a Lista de Escalonamento:
### Arquivamento de Métricas:

## Computação e Exibição de Métricas:
## Finalização:
1. Envia _SIGNAL TERMINATE_ para todos os nós criados, podendo assim os nós finalizarem quaisquer pendências, e aguarda a finalização de cada nó.
2. Finaliza as duas filas de mensagens, e caso ocorra algum erro na chamada ao sistema para finalização, é retornado erro e exibido a mensagem ao usuário.
3. Por fim, é notificado ao usuário o sucesso ao finalizar o _Scheduler_.