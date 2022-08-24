#### DB_ID()
Retornar o ID do banco da conexão atual.
> `SELECT DB_ID()`

Ela também pode ser usada com parâmetro database_name, para pegar o ID de um banco de dados específico.
> `SELECT DB_ID('dadosabertos')`

***
#### DB_NAME()
Retornar o nome do banco da conexão atual.
> `SELECT DB_NAME()`

Ela também pode ser usada com parâmetro database_id, para pegar o nome de um banco de dados específico.
> `SELECT DB_NAME(2)`

***
#### OBJECT_ID()
Retornar o ID de um determinado objeto (tabela, tabela temporária, view, etc.).
> `SELECT OBJECT_ID('tempdb..#TEMP1')`

Ela também pode ser usada com parâmetro object_type, para especificar o tipo do objeto.
> `SELECT OBJECT_ID('tempdb..#TEMP1','U')`

***
