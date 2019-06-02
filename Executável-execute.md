## Visão Geral
Tendo por objetivo enviar ao _Scheduler_ o programa o usuário pediu execução postergada, o _Execute_ realiza diversas verificações de seguraça, tratando as entradas do usuário, atribui um número único e crescente do job e envia a mensagem de execução para o _Scheduler_.

## Fluxo de Execução
1. Verifica a quantidade de argumentos passada pelo usuário em sua chamada, se não válido retorna e exibe o erro e finaliza.
2. Verifica se o executável solicitado para execução existe e se há permissões para sua execução, se não válido retorna e exibe o erro e finaliza.
3. Verifica se o valor de delay é válido, se não válido retorna e exibe o erro e finaliza.
4. Tenta adiquirir a fila de mensagens top-level, se não conseguir retorna e exibe o erro e finaliza.
5. Verifica se já há uma mensagem com o número que o job deve possuir na fila de mensagens (esta mensagem pode ter sido deixada pelo _Scheduler_ ao iniciar ou por outro _Execute_ ao finalizar), a espera pela mensagem é blocante, logo a execução de vários _Executes_ simultâneamente não causa problemas. Caso a mensagem recebida tenha tipo incorreto, retorna e exibe o erro e finaliza.
6. Recria uma mensagem com a mesma estrutura do passo acima, enviando para o próximo _Execute_ o número do job que deverá ser utilizado.
7. Após tratamento dos passos acima, e criado a mensagem para execução deste job, sendo esta mensagem imediatamente envia ao _Scheduler_. Caso a mensagem não possa ser enviada retorna e exibe o erro e finaliza.
8. Por fim, é notificado o usuário o sucesso do pedido de execução, exibindo o número do job, argumentos e delay.