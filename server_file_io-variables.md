|Date|Version|Update|Author|
|:--:|:----:|:-------:|:---:|
|03/08/2018|0.1|Add variables list|Sara Silva|
|03/08/2018|0.2|Add methods list|Sara Silva|

**Observação:** Na lista de variáveis, os métodos da coluna escopo estão com os nomes originais

| Escopo | Tipo | Nome | Nome Significativo | Comentario  |
|:------:|:----:|:----:|:------------------:|:-----------:|
| global | Arquivo | lfs  | - |Não há entendimento sobre o uso da palavra|
| function check_is_dir() | Variavel | cd | current_dir | Variável que recebe o diretório atual |
| function check_is_dir() | Variavel | is | is_dir |-|
| function make_dir() | Variavel | sep | - | Não há entendimento sobre o uso dessa variável|
| function make_dir() | Variavel | pStr | - |Não há entendimento sobre o uso dessa variável |
| function write_players_file() | Variavel | f | file | - |
| function read_players_file() | Variavel | f | file | - |
| function write_deleted_players_file() | Variavel | f | file | - |
| function read_deleted_players_file() | Variavel | f | file | - |
| function write_leaderboard_file() | Variavel | f | file | - |
| function read_leaderboard_file() | Variavel | f | file | - |
| function write_replay_file() | Variavel | f | file | - |
| function read_csprng_seed_file() | Variavel | f | file | - |
| function read_csprng_seed_file() | Variavel | new_file | - | - |
| function read_csprng_seed_file() | Variavel | tempvar | temporary | - |

## Métodos

| Nome | Nome Significativo | Comentario  |
|:----:|:------------------:|:-----------:|
| isFile | check_is_file | Verifica se o paramêtro recebido é um arquivo |
| isFileOrDir | check_is_file_dir | Verifica se o paramêtro recebido é um arquivo ou diretório |
| isDir | check_is_dir | Verifica se o paramêtro recebido é um diretório |
| mkDir | make_dir |Cria diretório|
| write_players_file | - | Escreve arquivo de jogadores |
| read_players_file | - | Ler arquivo de jogadores |
| write_deleted_players_file | - | Escreve arquivo de jogadores deletados |
| read_deleted_players_file | - |Ler arquivo de jogadores deletados |
| write_leaderboard_file | - | Escreve arquivo dos melhores jogadores |
| read_leaderboard_file | - | Ler arquivo dos melhores jogadores |
| write_replay_file | - | Escreve arquivo de replay |
| read_csprng_seed_file | - | Ler arquivo da semente pra criptografia |