|  **Escopo** | **Tipo** | **Nome** | **Comentário** | **Sugestão de mudança** |
|  ------ | ------ | ------ | ------ | ------ |
|  Global | Variável | sort | aponta pra função table.sort | remover a variável |
|  Global | Variável | pairs | aponta pra função pairs | remover a variável |
|  Global | Variável | select | aponta pra função select | remover a variável |
|  Global | Variável | unpack | aponta pra função unpack | remover a variável |
|  Global | Variável | error | aponta pra função error | remover a variável |
|  Global | Variável | type | aponta pra função type | remover a variável |
|  Global | Variável | setmetatable | aponta pra função error | remover a variável |
|  Global | Variável | getmetatable | aponta pra função getmetatable | remover a variável |
|  Global | Variável | random | aponta pra função math.random | remover a variável |
|  Global | Função | bound | retorna b se for maior que a ou menor que b | renomear para “bound_to_value” |
|  Global | Função | wrap | ???? |  |
|  Global | Função | map | aplica uma função para cada elemento da tabela criando outra tabela |  |
|  Local | Variável | ret | Tabela com a array transformada | renomear para new_table |
|  Global | Função | map_dict | Faz map em um dicionário criando outro dicionário | renomear para dict_map |
|  Local | Variável | ret | Tabela com a array transformada | renomear para new_table |
|  Global | Função | map_inplace | Faz map em uma table substituindo os elementos | renomear para map_replacing |
|  Global | Função | map_dict_inplace | Faz map em um dicionário substituindo os valores | renomear para dict_map_replacing |
|  Global | Função | reduce | reduz uma tabela a uma valor usando uma função |  |
|  Local | Variável | idx | indice para navegar na tabela | renomear para index |
|  Local | Variável | value | valor a ser retornado pela função |  |
|  Global | Função | car | retorna o primeiro elemento de uma tabela | renomear para return_first_element |
|  Global | Função | cdr | retorna todos os elementos a partir do segundo elemento de uma tabela | renomear para return_after_first_elem |
|  Global | Função | procat | faz o inverso de table.concat | renomear para inverse_concat |
|  Local | Variável | ret | String transformada | renomear para new_string |
|  Global | Função | spairs |  |  |
|   | Função | uniformly | Retorna um elemento aleatorio de uma tabela | renomear para return_random_elem |
|  Global | Função | content_equal | vê se duas tabelas ou dicionários são iguais | renomear para is_equal |
|  Global | Função | deep_content_equal |  |  |
|  Global | Função | shallowcpy | duplica uma tabela | renomear para duplicate_table |
|  Global | Variável | deepcpy_mapping | ???? |  |
|  Global | Variável | real_deepcpy | ???? | remover a variável |
|  Global | Função | deepcpy | ???? |  |
|  Global | Função | round | arredonda um número |  |