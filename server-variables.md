## Lista de variáveis

| Escopo | Tipo | Nome | Nome Significativo | Comentário |
|:------:|:----:|:----:|:------------------:|:----------:|
| Global Dependencies | Variavel | socket | socket |  |
| Global Dependencies | Variavel | lfs | lua_file_system | a way to access the underlying directory structure and file attributes |
| Global Dependencies | Variavel | byte |  |  |
| Global Dependencies | Variavel | char |  |  |
| Global Dependencies | Variavel | pairs |  |  |
| Global Dependencies | Variavel | ipairs |  |  |
| function Connection.setup_game() | Variavel | random | random_number |  |
| Global Dependencies | Variavel | lobby_changed |  |  |
| Global Dependencies | Variavel | time |  |  |
| Global Dependencies | Variavel | floor |  |  |
| Global Dependencies | Constante | TIMEOUT |  |  |
| Global Dependencies | Constante | CHARACTERSELECT |  |  |
| Global Dependencies | Constante | PLAYING |  |  |
| Global Dependencies | Constante | DEFAULT_RATING |  |  |
| Global Dependencies | Constante | NAME_LENGTH_LIMIT |  |  |
| Global Dependencies | Variavel | sep | directory_separator |  |
| Global Dependencies | Constante | VERSION |  | server version |
| function Connection.data_received() | Variavel | type_to_length |  |  |
| Global Dependencies | Constante | INDEX |  |  |
| Global Dependencies | Variavel | connections |  |  |
| Global Dependencies | Constante | ROOM_NUMBER |  |  |
| Global Dependencies | Variavel | rooms |  |  |
| Global Dependencies | Variavel | name_to_idx | name_to_index |  |
| Global Dependencies | Variavel | socket_to_idx | socket_to_index |  |
| Global Dependencies | Variavel | proposals |  |  |
| Global Dependencies | Variavel | playerbases |  |  |
| function lobby_state() | Variavel | names | lobby_names |  |
| function lobby_state() | Variavel | spectableRooms | spectable_rooms |  |
| function propose_game() | Variavel | s_c | sender_c | sender and receiver starts a connection |
| function propose_game() | Variavel | r_c | receiver_c | sender and receiver starts a connection |
| function create_room() | Variavel | lobby_changed | receiver_c |  |
| function create_room() | Variavel | new_room | receiver_c |  |
| function create_room() | Variavel | a_msg | player_message |  |
| function create_room() | Variavel | b_msg | opponent_message |  |
| function start_match() | Variavel | msg | message | has all information about the match, the players and the type of match |
| function start_match() | Variavel | room_is_ranked |  | checks the type of match |
| function start_match() | Variavel | reasons |  |  |
| Room Class | Variavel | a_rating | player_rating | count the score from previously match |
| Room Class | Variavel | b_rating | opponent_rating | count the score from previously match |
| function Room.add_spectator() | Variavel | msg | message |  |
| function Room.add_spectator_names() | Variavel | list | spectator_list |  |
| function generate_new_user_id() | Variavel | new_user_id |  |  |
| function Leaderboard.get_report() | Variavel | report |  |  |
| function Leaderboard.get_report() | Variavel | leaderboard_player_count |  |  |
| function Leaderboard.get_report() | Variavel | player_is_leaderboard_requester |  |  |
| function Connection.menu_state() | Variavel | state |  |  |
| function Connection.send() | Variavel | stuff |  |  |
| function Connection.send() | Variavel | foo |  |  |
| function Connection.login() | Variavel | IP_logging_in |  |  |
| function Connection.login() | Variavel | their_new_user_id |  |  |
| function Connection.login() | Variavel | port |  |  |
| function deny_login() | Variavel | new_violation_count |  |  |
| function deny_login() | Variavel | IP |  |  |
| function deny_login() | Variavel | port |  |  |
| function unban() | Variavel | IP |  |  |
| function unban() | Variavel | port |  |  |
| function Romm.resolve_game_outcome() | Variavel | outcome |  |  |
| function Romm.resolve_game_outcome() | Variavel | now | time_now |  |
| function Romm.resolve_game_outcome() | Variavel | path |  |  |
| function Romm.resolve_game_outcome() | Variavel | rep_a_name | replay_player_name |  |
| function Romm.resolve_game_outcome() | Variavel | rep_b_name | replay_opponent_name |  |
| function Romm.resolve_game_outcome() | Variavel | filename |  |  |
| function Romm.resolve_game_outcome() | Variavel | someone_scored |  |  |
| function Room.rating_adjustment_approved() | Variavel | players |  |  |
| function Room.rating_adjustment_approved() | Variavel | reasons |  |  |
| function Room.rating_adjustment_approved() | Variavel | prev_player_level | previously_player_level |  |
| function adjust_ratings() | Variavel | players |  | used to check that it's ok to adjust rating |
| function adjust_ratings() | Variavel | continue |  | used to check that it's ok to adjust rating  |
| function adjust_ratings() | Variavel | Ro | current_opponent_rating |  |
| function adjust_ratings() | Variavel | Rc | current_player_rating |  |
| function adjust_ratings() | Variavel | Oe | expexted_outcome |  |
| function adjust_ratings() | Variavel | Oa | actual_outcome |  |
| function adjust_ratings() | Variavel | msg |  |  |
| function adjust_ratings() | Constante | k | EXPECTED_OUTCOME_CONSTANT_VALUE | Used on new rating formula after the match |
| Global Dependencies | Variavel | ok_ncolors | EXPECTED_OUTCOME_CONSTANT_VALUE |  |
| function Connection.P() | Variavel | ncolors |  |  |
| function Connection.P() | Variavel | ret |  |  |
| function Connection.P() | Variavel | response |  |  |
| function Connection.P() | Variavel | names |  |  |
| function Connection.data_received() | Variavel | msg_type | message_type |  |
| function Connection.data_received() | Variavel | jmsg | JSON_message |  |
| function Connection.data_received() | Variavel | idx |  |  |
| function Connection.data_received() | Variavel | total_len |  |  |
| function Connection.read() | Variavel | junk |  |  |
| function Connection.read() | Variavel | err |  |  |
| function Connection.read() | Variavel | data |  |  |
| Global Dependencies | Variavel | server_socket |  | initialize the 49569 port to be ready to listen connections |
| Global Dependencies | Variavel | playerbases |  |  |
| Global Dependencies | Variavel | leaderboard |  |  |
| Global Dependencies | Variavel | ban_list |  | list all players banned from server |
| Global Dependencies | Variavel | prev_now |  | checks time between connections |
| Global Dependencies | Variavel | new_conn | new_connection |  |
| Global Dependencies | Variavel | recvt | receive_time |  |
| Global Dependencies | Variavel | ready |  |  |
| Global Dependencies | Variavel | now |  |  |


## Métodos

| Métodos |
|:-------:|
| lobby_state |
| propose_game |
| clear_proposals |
| crete_room |
| start_match |
| Room.character_select |
| Room.state |
| Room.is_spectatable |
| Room.add_spectator |
| Room.add_spectator_names |
| Room.close |
| room_number_to_room |
| Playerbase.updade |
| Playerbase.delete_player |
| generate_new_user_id |
| Leaderboard.update |
| Leaderboard.get_report |
| Connection.menu_state |
| Connection.send |
| Connection.login |
| deny_login |
| unban |
| is_banned |
| Connection.opponent_disconnected |
| Connection.setup_game |
| Connection.close |
| Connection.H |
| Connection.I |
| Room.send_to_spectators |
| Room.send |
| Room.resolve_game_outcome |
| Room.rating_adjustment_approved |
| adjust_ratings |
| Connection.F |
| Connection.P |
| Connection.Q |
| Connection.J |
| Connection.data_received |
| Connection.read |
| broadcast_lobby |
