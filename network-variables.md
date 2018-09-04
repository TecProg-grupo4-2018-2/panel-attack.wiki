|Date|Version|Update|Author|
|:--:|:----:|:-------:|:---:|
|02/08/2018|0.1|Add variables list|Sara Silva|
|03/08/2018|0.2|Add methods list|Sara Silva|

| Escopo | Tipo | Nome | Nome Significativo | Comentario  |
|:------:|:----:|:----:|:------------------:|:-----------:|
| global | Variavel | TCP_sock | - | Variável para se referir ao protoloco Sock de conexões TCP|
| global | Variavel | leftovers | - | Variável que recebe sobras, mas não fica claro quais são essas sobras |
| function flush_socket() | Variavel | err | success | A variável foi usada ironicamente na função entendivel, gerando um erro caso não ocorresse 'err'|
| function flush_socket() | Variavel | data | - | Variável que recebe os dados da conexão TCP|
| function get_message() | Variavel | typ | kind | Variável que recebe tipos representados por letras, não fica claro o critério de classificação nem a que se refere |
| function get_message() | Variavel | gap | - | Variável que recebe uma substring da variável leftovers |
| function get_message() | Variavel | len | length | - |
| function get_message() | Variavel | byte | - | Variável que recebe os códigos internos dos caracteres de uma string |
| function get_message() | Tabela | type_to_length | - | Não há entendimento sobre o uso dessa tabela |
| function get_message() | Variável | ret | devolution | Variável que recebe o retorno da função |
| global | Variavel | lag_q | lag_queue | - |
| function json_send(obj) | Variável | json | devolution | Recebe o objeto recebido como uma string codificada por JSON |
| function json_send(obj) | Variável | len | json_length | Recebe o tamanho do Json |
| function json_send(obj) | Variável | floor | - | Recebe um 'piso', um limite mínimo |
| function json_send(obj) | Variável | char | - | - |
| global | Variavel | got_H | - | - |
| global | Tabela | process_message | - | - |
| function do_messages() | Variável | typ | kind | - |
| function make_local_panels() | Variável | ret | - | Não há entendimento sobre o uso dessa variável |
| function make_local_panels() | Variável | replay | - | - |
| function make_local_gpanels() | Variável | ret | - | Não há entendimento sobre o uso dessa variável |
| function make_local_gpanels() | Variável | replay | - | - |
| function Stack.send_controls() | Variável | k | - | Não há entendimento sobre o uso dessa variável |
| function Stack.send_controls() | Variável | to_send | - | Variável aparentemente usada para manipular os frames |

## Métodos

| Nome | Nome Significativo | Comentario  |
|:----:|:------------------:|:-----------:|
| flush_socket | - | Aparentemente, carrega a conexão |
| close_socket | - | Encerrra a conexão |
| get_message | - | - |
| net_send | send_net | Faz envios pela rede |
| json_send | send_json | Envia um json através do método send_net |
| undo_stonermode | - | - |
| network_init | init_network | Inicia a conexão |
| connection_is_ready | check_connection | Verifica se a conexão está pronta |
| do_messages | - | - |
| request_game | - | - |
| request_spectate | - | -|
| ask_for_panels | ask_panels | "Chama" os painéis |
| ask_for_gpanels | ask_gpanels | - |
| make_local_panels | - | - |
| make_local_gpanels | - | - |
| Stack.send_controls | - | - |
