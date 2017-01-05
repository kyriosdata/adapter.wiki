## HealthDB Record
Um registro do HealthDB é o instrumento empregado para armazenar uma instância de uma classe do Modelo de Referência (MR) do openEHR. Cada instância de um objeto do MR é armazenado por um registro correspondente do HealthDB. Um registro é definido por uma sequência de campos. Cada campo possui um [tipo](https://github.com/kyriosdata/adapter/wiki/Tipos-de-campo) bem definido. 

A classe _FieldManager_ define os tipos e encapsula operações sobre um vetor de bytes para depositar, a partir de determinada posição, os bytes correspondentes a cada um dos [tipos](https://github.com/kyriosdata/adapter/wiki/Tipos-de-campo) e, no sentido inverso, a partir de determinada posição, recuperar o valor depositado para o tipo em questão. 

A sequência de campos que define um registro também define o formato do registro. O formato de um registro é a simples concatenação dos tipos dos campos do registro. Por exemplo, um registro definido por um INT e um VECTOR (vetor de bytes), então a sequência de tipos correspondente é ``<``. Observe que a ordem é relevante, ou seja, o formato 39 é diferente do formato 
Observe que não se trata do número 39, mas da sequência do tipo INT (3) seguido do tipo 
VECTOR (9). Mais um exemplo: o registro formado por três sequências de caracteres (STRING) 
seguidas por um DOUBLE tem como formato 8886.

