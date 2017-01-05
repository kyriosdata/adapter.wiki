## HealthDB Record
Um registro do HealthDB é o instrumento empregado para armazenar uma instância de uma classe do Modelo de Referência (MR) do openEHR. Cada instância de um objeto do MR é armazenado por um registro correspondente do HealthDB. Um registro é definido por uma sequência de campos. Cada campo possui um [tipo](https://github.com/kyriosdata/adapter/wiki/Tipos-de-campo) bem definido. 

A classe _FieldManager_ define os tipos e encapsula operações sobre um vetor de bytes para depositar, a partir de determinada posição, os bytes correspondentes a cada um dos [tipos](https://github.com/kyriosdata/adapter/wiki/Tipos-de-campo) e, no sentido inverso, a partir de determinada posição, recuperar o valor depositado para o tipo em questão. 

A sequência de campos que define um registro também define o formato do registro. O formato de um registro é a simples concatenação dos tipos dos campos do registro. Por exemplo, um registro definido por um INT e um VECTOR (vetor de bytes), então a sequência de tipos correspondente é ``<3, 9>``. Observe que a ordem é relevante, ou seja, o formato ``<3, 9>`` é diferente do formato ``<9, 3>``. Em tempo, o 3 é o valor para o tipo INT e 9 para um vetor de bytes, conforme os [tipos](https://github.com/kyriosdata/adapter/wiki/Tipos-de-campo) de campos.

O formato de um registro é da responsabilidade da classe _RecordManager_. De fato, essa classe define os formatos de registros correspondentes às classes do Modelo de Referência do openEHR. Ou seja, todos os tipos de registros possíveis, além de incluir operações para a criação e recuperação das informações de um registro. 

