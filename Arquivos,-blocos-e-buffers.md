Dados são armazenados fisicamente por meio do sistema de arquivos oferecido pelo sistema operacional em questão. Arquivos são empregados para o registro dos dados. A manipulação de informações ocorre, em geral, em memória primária (RAM), principalmente pela velocidade de processamento. Ou seja, os dados contidos em um arquivo precisam ser transferidos para a RAM e, no sentido inverso, as alterações registradas no arquivo. O _Block Manager_ é responsável pelo translado de dados entre memória primária (RAM) e memória secundária (disco). 

Em geral, a capacidade instalada de memória primária é inferior àquela da memória secundária. Ou seja, geralmente não é possível depositar em memória primária todo o conteúdo de um arquivo. Além disso, essa transferência seria equivocada se a informação desejada fosse referente a uma parte dos dados, em vez de todo o conteúdo. Essas considerações conduz ao conceito de bloco, ou seja, unidade de divisão da memória secundária transferida de arquivo para RAM, e vice-versa, pelo _Block Manager_. 

> Fatos
> * Um arquivo é "dividido" em N blocos. Cada bloco de K bytes. 
> * RAM é organizada em B _buffers_. Cada _buffer_ de pelo menos K bytes.
> * Em geral, a quantidade de buffers (B) é bem inferior à quantidade de blocos (K). 
> * O acesso a um _buffer_ é bem mais eficiente que o acesso a um bloco.

Antes que o _Block Manager_ possa transferir um bloco é necessário que a memória RAM correspondente esteja disponível. A gerência de memória RAM cabe ao _Buffer Manager_, ou seja, gerenciar a disponibilidade de espaços em RAM (_buffers_) empregados para o depósito temporário de blocos de dados transferidos pelo _Block Manager_. 

O _Block Manager_ realiza a transferência de um bloco de dados para um _buffer_ sob demanda. Cabe a quem requisita essa operação assegurar a disponibilidade do _buffer_ oferecido para a transferência. Ou seja, o _Block Manager_ não interage com o _Buffer Manager_. Convém observar que o _Buffer Manager_ realiza suas operações sem interação com o _Block Manager_. 