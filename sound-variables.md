| ESCOPO                                | TIPO      | NOME                                  | NOME SIGNIFICATIVO                    | COMENTÁRIO          |
|:-------------------------------------:|:---------:|---------------------------------------|---------------------------------------|:-------------------:|
| Global Dependencies                   | Constante | supported_sound_formats               | SUPPORTED_SOUND_FORMAT                |                     |
| function set_volume()                 | Variavel  | v                                     | volume                                |                     |
| function find_sound()                 | Variavel  | found_source                          |                                       |                     |
| function find_sound()                 | Variavel  | k                                     | search_SFX                            |                     |
| function find_sound()                 | Variavel  | dir                                   | directory                             |                     |
| function find_generic_SFX()           | Constante | dirs_to_check                         | DIRECTORIES_TO_CHECK                  |                     |
| function find_character_SFX()         | Constante | dirs_to_check                         | DIRECTORIES_TO_CHECK                  |                     |
| function find_character_SFX()         | Variavel  | cur_dir_contains_chain                |                                       | variable never used |
| function find_character_SFX()         | Variavel  | current_dir                           | current_directory                     |                     |
| function find_character_SFX()         | Variavel  | cur_dir_chain                         | current_directory_has_chain_sound     |                     |
| function find_character_SFX()         | Variavel  | cur_dir_combo                         | current_directory_has_combo_sound     |                     |
| function find_character_SFX()         | Variavel  | other_requested_SFX                   |                                       |                     |
| function find_music()                 | Variavel  | found_source                          |                                       |                     |
| function find_music()                 | Variavel  | character_music_overrides_stage_music | character_theme_overrides_stage_theme |                     |
| function check_supported_extensions() | Variavel  | k                                     |                                       |                     |
| function check_supported_extensions() | Variavel  | extension                             |                                       |                     |
| function assert_requirements_met()    | Constante | SFX_requirements                      | SFX_REQUIREMENTS                      |                     |
| function assert_requirements_met()    | Variavel  | v                                     | SFX_sounds                            |                     |
| function assert_requirements_met()    | Constante | NUM_REQUIRED_GARBAGE_THUDS            | NUMBER_REQUIRED_GARBAGE_THUDS         |                     |
| function assert_requirements_met()    | Variavel  | i                                     | character                             |                     |
| function assert_requirements_met()    | Variavel  | name                                  |                                       |                     |
| function assert_requirements_met()    | Variavel  | k                                     | characterSFX                          |                     |
| function assert_requirements_met()    | Variavel  | k                                     | characterTheme                        |                     |
| function stop_character_sounds()      | Variavel  | danger_music_intro_started            |                                       | set to local        |
| function stop_character_sounds()      | Variavel  | danger_music_intro_finished           |                                       | set to local        |
| function stop_character_sounds()      | Variavel  | danger_music_intro_playing            |                                       | set to local        |
| function stop_character_sounds()      | Variavel  | normal_music_intro_exists             |                                       | set to local        |
| function stop_character_sounds()      | Variavel  | normal_music_intro_started            |                                       | set to local        |
| function stop_character_sounds()      | Variavel  | normal_music_intro_finished           |                                       | set to local        |
| function sound_init()                 | Variavel  | default_sounds_dir                    |                                       |                     |
| function sound_init()                 | Variavel  | sounds_dir                            |                                       |                     |
| function sound_init()                 | Variavel  | SFX_Fanfare_Play                      |                                       |                     |
| function sound_init()                 | Variavel  | SFX_GameOver_Play                     |                                       |                     |
| function sound_init()                 | Variavel  | SFX_GarbageThud_Play                  |                                       |                     |
| function sound_init()                 | Variavel  | sounds                                |                                       |                     |
| function sound_init()                 | Variavel  | SFX                                   |                                       |                     |
| function sound_init()                 | Variavel  | required_characters_SFX               |                                       |                     |
| function sound_init()                 | Variavel  | allowed_character_music               |                                       |                     |
| function sound_init()                 | Variavel  | i                                     | character                             |                     |
| function sound_init()                 | Variavel  | name                                  |                                       |                     |
| function sound_init()                 | Variavel  | k                                     | characterMusic                        | line 227            |

| Métodos                    |
|:--------------------------:|
| set_volume                 |
| find_sound                 |
| find_generic_SFX           |
| find_character_SFX         |
| find_music                 |
| check_supported_extensions |
| assert_requirements_met    |
| stop_character_sounds      |
| sound_init                 |