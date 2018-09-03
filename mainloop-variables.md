|  **Escopo** | **Tipo** | **Nome** | **Nome Significativo** | **Comentário** |
|  :------: | :------: | :------: | :------: | :------: |
|  Global | Variavel | wait | coroutine_wait | suspende a execução de uma coroutine |
|  Global | Variavel | resume | coroutine_resume | continua a execução de uma coroutine |
|  Global | Função | main_select_mode |  | aponta pra função do modo select |
|  Global | Função | main_endless |  | aponta pra função do modo endless |
|  Global | Função | make_main_puzzle |  | aponta pra função que cria o puzzle |
|  Global | Função | main_net_vs_setup |  | aponta pra função de multiplayer com 2 players |
|  Global | Função | main_replay_endless |  | aponta pra função de replay do modo endless |
|  Global | Função | main_replay_puzzle |  | aponta pra função de replay do modo puzzle |
|  Global | Função | main_net_vs |  | aponta pra função de replay do modo multiplayer com 2 players |
|  Global | Função | main_config_input |  | aponta pra função que define as teclas |
|  Global | Função | main_dumb_transition |  | aponta pra função que faz a transição |
|  Global | Função | main_select_puzz |  | aponta pra função que mostra o menu do modo puzzle |
|  Global | Função | main_select_speed_99 | select_speed_and_level_menu | aponta pra função que mostra o menu do modo puzzle |
|  Global | Função | menu_up |  | aponta pra função que define a tecla pra cima |
|  Global | Função | menu_down |  | aponta pra função que define a tecla pra baixo |
|  Global | Função | menu_left |  | aponta pra função que define a tecla pra esquerda |
|  Global | Função | menu_right |  | aponta pra função que define a tecla pra direita |
|  Global | Função | menu_enter |  | aponta pra função que define a tecla enter |
|  Global | Função | menu_escape |  | aponta pra função que define a tecla esc |
|  Global | Função | main_replay_vs |  | aponta pra função de replay do modo de dois players |
|  Global | Função | main_local_vs_setup |  | aponta pra função do modo de dois jogadores  |
|  Global | Função | main_local_vs |  | aponta pra função que define o estado do jogo  |
|  Global | Função | menu_key_func |  | aponta pra função que define uma tecla |
|  Global | Função | multi_func |  | aponta pra função que muda o comportamento de menu_foo |
|  Global | Função | normal_key |  | aponta pra função que permite uma tecla ter mais de um comportamento |
|  Global | Função | main_set_name |  | aponta pra função que dá um nome ao jogador  |
|  Global | Função | main_character_select |  | aponta pra função que seleciona um personagem |
|  Global | Função | main_net_vs_lobby |  | aponta pra função do menu multiplayer |
|  Global | Função | main_local_vs_yourself_setup |  | aponta pra função do modo de um jogador contra vc mesmo |
|  Global | Função | main_local_vs_yourself |  | aponta pra função que carrega a tela do jogo |
|  Global | Função | variable_step | run_function_as_60hz | executa uma função passada a 60hz |
|  Global | Função | fmainloop | load_game_resources | função responsável por carregar o jogo |
|  Global | Função | main_options |  | aponta pra função que mostra o menu de opçoes do jogo  |
|  Global | Função | exit_options_menu |  | aponta pra função que salva alterações feitas nas opções |
|  Global | Constante | VERSION | versionString | string que mostra a versão do jogo |
|  Global | Constante<br/> | PLAYING | playingState | estado da sala do jogo  |
|  Global | Variavel | currently_spectating |  | indica se o jogo esta sendo assistido |
|  Global | Constante | CHARACTERSELECT |  | estado da sala do jogo  |
|  Global | Variavel | connection_up_time | connectionUptime | salva o tempo conectado |
|  Global | Variavel | my_user_id | playerUsername | identificação do usuário |
|  Global | Variavel | leaderboard_report |  |  |
|  Global | Variavel | replay_of_match_so_far |  |  |
|  Global | Variavel | spectator_list |  | lista de espectadores do jogo |
|  Global | Variavel | spectators_string |  |  |
|  Global | Variavel | debug_mode_text |  | table que define o estado de debug |
|  Global | Variavel | multi |  | variavel de auxilio pra funcao multi_func() |
|  Global | Variavel | menu_reserved_keys |  | table de teclas que podem fazer outras funções, mas no menu funcionam do mesmo jeito |
|  Global | Variavel | replay |  | table que armazena dados de um replay |
|  Global | Variavel | config |  | table que armazena as configurações do jogo |
|  Global | Variavel | leftover_time |  |  |
|  Global | Variavel | consuming_timesteps |  |  |
|  Global | Variavel | this_frame_keys |  | table que armazena as teclas pressionadas num frame |
|  Global | Variavel | menu_up | menu_key_up | descreve a tecla de seta pra cima |
|  Global | Variavel | menu_down | menu_key_down | descreve a tecla de seta pra baixo |
|  Global | Variavel | menu_left | menu_key_left | descreve a tecla de seta pra esquerda |
|  Global | Variavel | menu_right | menu_key_right | descreve a tecla de seta pra direita |
|  Global | Variavel | menu_enter | menu_key_enter | descreve a tecla enter |
|  Global | Variavel | menu_escape | menu_key_escape | descreve a tecla esc |
|  Global | Variavel | logged_in | isLoggedIn | indica se o jogador está logado |
|  Global | Variavel | connection_up_time |  | tempo de conexão |
|  Global | Variavel | connected_server_ip | connectedServerIp | ip do servidor sendo usado |
|  Global | Variavel | current_server_supports_ranking | serverSupportsRanking | indica se o servidor usado suporta um sistema de ranking |
|  Global | Variavel | match_type |  | tipo de partida (ranked, casual) |
|  Global | Variavel | match_type_message |  | mensagem pro tipo de partida |
|  Global | Variavel | P1 |  | Objeto do player 1 |
|  Global | Variavel | character_select_mode |  | string que indica o modo de jogo  |
|  Global | Variavel | global_initialize_room_msg |  |  |
|  Global | Variavel | room_number_last_spectated |  |  |
|  Global | Variavel | global_my_state |  |  |
|  Global | Variavel | global_op_state |  |  |
|  Global | Variavel | my_player_number |  |  |
|  Global | Variavel | op_player_number |  |  |
|  Global | Variavel | my_win_count |  |  |
|  Global | Variavel | op_win_count |  |  |
|  Global | Variavel | global_current_room_ratings |  |  |
|  Global | Variavel | my_expected_win_ratio |  |  |
|  Global | Variavel | op_expected_win_ratio |  |  |
|  Global | Variavel | render_x |  |  |
|  Global | Variavel | render_y |  |  |
|  Global | Variavel | button_width |  |  |
|  Global | Variavel | button_height |  |  |
|  Global | Variavel | cur_img |  |  |
|  Global | Variavel | cur_img_left |  |  |
|  Global | Variavel | cur_img_right |  |  |
|  Global | Variavel | menu_clock |  |  |
|  Global | Variavel | leaderboard_first_idx_to_show |  |  |
|  Global | Variavel | leaderboard_last_idx_to_show |  |  |
|  Global | Variavel | str |  |  |
|  Global | Variavel | leaderboard_string |  |  |
|  Funtion menu_key_func | Variavel | query |  |  |
|  Funtion main_select_mode | Variavel | items |  |  |
|  Funtion main_select_mode | Variavel | k |  |  |
|  Funtion main_select_speed_99 | Variavel | difficulties |  |  |
|  Funtion main_select_speed_99 | Variavel | items | menu_options |  |
|  Funtion main_select_speed_99 | Variavel | speed |  |  |
|  Funtion main_select_speed_99 | Variavel | difficulty |  |  |
|  Funtion main_select_speed_99 | Variavel | active_idx |  |  |
|  Funtion main_select_speed_99 | Variavel | k |  |  |
|  Funtion main_endless | Variavel | replay |  |  |
|  Funtion main_character_select | Variavel | map |  |  |
|  Funtion main_character_select | Variavel | opponent_connected |  |  |
|  Funtion main_character_select | Variavel | retries |  |  |
|  Funtion main_character_select | Variavel | retry_limit |  |  |
|  Funtion main_character_select | Variavel | this_frame_messages |  |  |
|  Funtion main_character_select | Variavel | cursor |  |  |
|  Funtion main_character_select | Variavel | X | coordenate_x |  |
|  Funtion main_character_select | Variavel | Y | coordenate_y |  |
|  Funtion main_character_select | Variavel | map |  |  |
|  Funtion main_character_select | Variavel | k |  |  |
|  Funtion main_character_select | Variavel | up |  |  |
|  Funtion main_character_select | Variavel | down |  |  |
|  Funtion main_character_select | Variavel | left |  |  |
|  Funtion main_character_select | Variavel | right |  |  |
|  Funtion main_character_select | Variavel | my_state |  |  |
|  Funtion main_character_select | Variavel | prev_state |  |  |
|  Funtion main_character_select | Variavel | selected |  |  |
|  Funtion main_character_select | Variavel | active_str |  |  |
|  Funtion main_character_select | Variavel | selectable |  |  |
|  Local fuction  move_cursor | Variavel | dx |  |  |
|  Local fuction  move_cursor | Variavel | dy |  |  |
|  Local fuction  move_cursor | Variavel | can_x |  |  |
|  Local fuction  move_cursor | Variavel | op_state |  |  |
|  Local fuction  move_cursor | Variavel | can_y |  |  |
|  Local fuction  do_leave | Variavel | name_to_xy |  |  |
|  Local fuction  draw_button | Variavel | menu_width |  |  |
|  Local fuction  draw_button | Variavel | menu_height |  |  |
|  Local fuction  draw_button | Variavel | spacing |  |  |
|  Local fuction  draw_button | Variavel | x_padding |  |  |
|  Local fuction  draw_button | Variavel | y_padding |  |  |
|  Local fuction  draw_button | Variavel | orig_w |  |  |
|  Local fuction  draw_button | Variavel | orig_h |  |  |
|  Local fuction  draw_button | Variavel | y_add |  |  |
|  Local fuction  draw_button | Variavel | x_add |  |  |
|  Local fuction  draw_button | Variavel | pstr |  |  |
|  Local fuction  draw_button | Variavel | my_time_selection |  |  |
|  Local fuction  draw_button | Variavel | op_type_selection |  |  |
|  Local fuction  draw_button | Variavel | cur_blink_frequency |  |  |
|  Local fuction  draw_button | Variavel | cur_pos_change_frequency |  |  |
|  Local fuction  draw_button | Variavel | player_num |  |  |
|  Local fuction  draw_button | Variavel | draw_cur_this_frame |  |  |
|  Local fuction  draw_button | Variavel | cursor_frame |  |  |
|  Local fuction  draw_button | Variavel | cur_img_w |  |  |
|  Local fuction  draw_button | Variavel | cur_img_h |  |  |
|  Local fuction  draw_button | Variavel | cursor_scale |  |  |
|  Local fuction  draw_button | Variavel | fake_P1 |  |  |
|  Local fuction  draw_button | Variavel | fake_P2 |  |  |
|  Local fuction  draw_button | Variavel | to_print |  |  |
|  Local fuction  draw_button | Variavel | to_print2 |  |  |
|  Local fuction  draw_button | Variavel | arrow |  |  |
|  Local fuction  draw_button | Variavel | game_start_timeout |  |  |
|  Local fuction  draw_button | Variavel | my_rating_difference |  |  |
|  Local fuction  draw_button | Variavel | op_rating_difference |  |  |
|  Local fuction  draw_button | Variavel | state |  |  |
|  Funtion main_net_vs_lobby | Variavel | active_name |  |  |
|  Funtion main_net_vs_lobby | Variavel | active_idx |  |  |
|  Funtion main_net_vs_lobby | Variavel | active_back |  |  |
|  Funtion main_net_vs_lobby | Variavel | items | menu_options |  |
|  Funtion main_net_vs_lobby | Variavel | unpaired_players |  |  |
|  Funtion main_net_vs_lobby | Variavel | willng_players |  |  |
|  Funtion main_net_vs_lobby | Variavel | spectatable_rooms |  |  |
|  Funtion main_net_vs_lobby | Variavel | k |  |  |
|  Funtion main_net_vs_lobby | Variavel | notice |  |  |
|  Funtion main_net_vs_lobby | Variavel | leaderboard_string |  |  |
|  Funtion main_net_vs_lobby | Variavel | my_rank |  |  |
|  Funtion main_net_vs_lobby | Variavel | login_status_message |  |  |
|  Funtion main_net_vs_lobby | Variavel | login_status_message_duration |  |  |
|  Funtion main_net_vs_lobby | Variavel | login_denied |  |  |
|  Funtion main_net_vs_lobby | Variavel | prev_act_idx |  |  |
|  Funtion main_net_vs_lobby | Variavel | showing_leaderboard |  |  |
|  Funtion main_net_vs_lobby | Variavel | lobby_menu_x |  |  |
|  Funtion main_net_vs_lobby | Variavel | to_print |  |  |
|  Funtion main_net_vs_lobby | Variavel | arrow |  |  |
|  Funtion spectator_list_string | Variavel | str |  |  |
|  Funtion build_viewable_leaderboard_string | Variavel | str |  |  |
|  Funtion build_viewable_leaderboard_string | Variavel | first_viewble_idx |  |  |
|  Funtion build_viewable_leaderboard_string | Variavel | last_viewble_idx |  |  |
|  Funtion build_viewable_leaderboard_string | Variavel |  |  |  |
|  Funtion build_viewable_leaderboard_string | Variavel | Função main_net_vs_setup |  |  |
|  Funtion build_viewable_leaderboard_string | Variavel | P1 |  |  |
|  Funtion build_viewable_leaderboard_string | Variavel | P1_level |  |  |
|  Funtion build_viewable_leaderboard_string | Variavel | P2 |  |  |
|  Funtion build_viewable_leaderboard_string | Variavel | P2_level |  |  |
|  Funtion build_viewable_leaderboard_string | Variavel | got_opponnent |  |  |
|  Funtion build_viewable_leaderboard_string | Variavel | timerout_counter |  |  |
|  Funtion build_viewable_leaderboard_string | Variavel | connected_server_ip |  |  |
|  Funtion build_viewable_leaderboard_string | Variavel | my_level |  |  |
|  Funtion build_viewable_leaderboard_string | Variavel | to_print |  |  |
|  Funtion build_viewable_leaderboard_string | Variavel | fake_P2 |  |  |
|  Funtion build_viewable_leaderboard_string | Variavel | k |  |  |
|  Funtion main_net_vs | Variavel | k |  |  |
|  Funtion main_net_vs | Variavel | end_text |  |  |
|  Funtion main_net_vs | Variavel | op_name_y |  |  |
|  Funtion main_net_vs | Variavel | outcome_claim |  |  |
|  Funtion main_net_vs | Variavel | now |  |  |
|  Funtion main_net_vs | Variavel | sep |  |  |
|  Funtion main_net_vs | Variavel | path |  |  |
|  Funtion main_net_vs | Variavel | rep_a_name |  |  |
|  Funtion main_net_vs | Variavel | rep_b_name |  |  |
|  Funtion main_net_vs | Variavel | K |  |  |
|  Funtion main_net_vs | Variavel | chosen |  |  |
|  Funtion main_net_vs | Variavel | maybe |  |  |
|  Funtion main_net_vs | Variavel | P1_level |  |  |
|  Funtion main_net_vs | Variavel | P2_level |  |  |
|  Funtion main_net_vs | Variavel | i |  |  |
|  Funtion main_net_vs | Variavel | K |  |  |
|  Função main_local_vs | Variavel | my_name |  |  |
|  Função main_local_vs | Variavel | op_name |  |  |
|  Função main_local_vs | Variavel | op_state |  |  |
|  Função main_local_vs | Variavel | caracter_select_mode |  |  |
|  Funtion main_local_vs_yourself | Variavel | end_text |  |  |
|  Funtion main_local_vs_yourself | Variavel |  |  |  |
|  Funtion main_local_vs_yourself | Variavel | main_replay_vs |  |  |
|  Funtion main_local_vs_yourself | Variavel | replay |  |  |
|  Funtion main_local_vs_yourself | Variavel | end_text |  |  |
|  Funtion main_local_vs_yourself | Variavel | run |  |  |
|  Funtion main_local_vs_yourself | Variavel | op_name_y |  |  |
|  Funtion main_local_vs_yourself | Variavel | str |  |  |
|  Funtion main_local_vs_yourself | Variavel | k |  |  |
|  Funtion main_local_vs_yourself | Variavel | v |  |  |
|  Funtion main_replay_endless | Variavel | replay |  |  |
|  Funtion main_replay_endless | Variavel | run |  |  |
|  Funtion main_replay_puzzle | Variavel | replay |  |  |
|  Funtion main_replay_puzzle | Variavel | run |  |  |
|  Funtion make_main_puzzle | Variavel | awesome_idx |  |  |
|  Funtion make_main_puzzle | Variavel | ret |  |  |
|  Funtion make_main_puzzle | Variavel | replay |  |  |
|  Funtion make_main_puzzle | Variavel | items | menu_options |  |
|  Funtion make_main_puzzle | Variavel | Funtion main_select_puzz() |  |  |
|  Funtion make_main_puzzle | Variavel | active_idx |  |  |
|  Funtion make_main_puzzle | Variavel | k |  |  |
|  Funtion make_main_puzzle | Variavel | to_print |  |  |
|  Funtion make_main_puzzle | Variavel | to_arrow |  |  |
|  Funtion make_main_puzzle | Variavel | i |  |  |
|  Funtion main_config_input | Variavel | pretty_names |  |  |
|  Funtion main_config_input | Variavel | items | menu_options |  |
|  Funtion main_config_input | Variavel | active_idx |  |  |
|  Funtion main_config_input | Variavel | k |  |  |
|  Funtion main_config_input | Variavel | active_player |  |  |
|  Funtion main_config_input | Variavel | Local fuction  print_stuff |  |  |
|  Funtion main_config_input | Variavel | to_print |  |  |
|  Funtion main_config_input | Variavel | to_print2 |  |  |
|  Funtion main_config_input | Variavel | arrow |  |  |
|  Local fuction  set_key | Variavel | brk |  |  |
|  Funtion main_options | Variavel | items | menu_options |  |
|  Funtion main_options | Variavel | active_idx |  |  |
|  Funtion main_options | Variavel | k |  |  |
|  Funtion main_options | Variavel | selected |  |  |
|  Funtion main_options | Variavel | deselected_this_frame |  |  |
|  Funtion main_options | Variavel | adjust_active_value |  |  |
|  Local fuction  get_items | Variavel | save_replays_publicy_choices |  |  |
|  Local fuction  get_items | Variavel | assets_dir_before_options_menu |  |  |
|  Local fuction  get_items | Variavel | sounds_dir_before_options_menu |  |  |
|  Local fuction  get_items | Variavel | raw_assets_dir_list |  |  |
|  Local fuction  get_items | Variavel | sound_sets |  |  |
|  Local fuction  print_stuff | Variavel | to_print |  |  |
|  Local fuction  print_stuff | Variavel | to_print2 |  |  |
|  Local fuction  print_stuff | Variavel | arrow |  |  |
|  Funtion main_options | Variavel | do_menu_function |  |  |
|  Funtion main_options | Variavel | ative_choice_number |  |  |
|  Funtion main_options | Variavel | custom_graphics_readme |  |  |
|  Funtion main_options | Variavel | custom_sounds_readme |  |  |
|  Funtion main_set_name | Variavel | name |  |  |
|  Funtion main_set_name | Variavel | to_print |  |  |
|  Funtion main_dumb_transition | Variavel | t |  |  |
|  Funtion main_dumb_transition | Variavel | k |  |  |