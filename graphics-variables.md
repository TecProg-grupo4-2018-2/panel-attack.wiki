| Escopo | Tipo | Nome | Nome Significativo | Comentario  |
|:------:|:----:|:----:|:------------------:|:-----------:|
| function toBinary() | Variavel | a | num_integer | - |
|global |variável |ceil |ceil| função para arrendodamento|
|global | variável | garbage_match_time |len_garbage| Tamanho do garbage lua |
|function load_img | varipavel | path_and_name | image_path | nome do arquivo de imagem |
|--- | variável | img | img | imagem |
|--- | variável | ret | draw_image | Objeto de imagem desenhável|
|function draw | variável | img | img | imagem desenhável |
|  --- | variável | x | x | posição  do eixo x da imagem |
|  --- | variável | y | y | posição  do eixo y da imagem |
| --- | variável | rot| rot | rotação da imagem|
| --- | variável | x_scale | x_scale | escala no eixo x da imagem|
| --- | variável | y_scale | y_scale | escala no eixo y da imagem|
|function menu_draw | variável | img | img | imagem desenhável |
|  --- | variável | x | x | posição  do eixo x da imagem |
|  --- | variável | y | y | posição  do eixo y da imagem |
| --- | variável | rot| rot | rotação da imagem|
| --- | variável | x_scale | x_scale | escala no eixo x da imagem|
| --- | variável | y_scale | y_scale | escala no eixo y da imagem|
|function menu_drawq | variável | img | img | imagem desenhável |
|--- | variável | quad | quad | --- |
|  --- | variável | x | x | posição  do eixo x da imagem |
|  --- | variável | y | y | posição  do eixo y da imagem |
| --- | variável | rot| rot | rotação da imagem|
| --- | variável | x_scale | x_scale | escala no eixo x da imagem|
| --- | variável | y_scale | y_scale | escala no eixo y da imagem|
|function grectangle| variável| mode| mode| modo de desenho do retângulos|
| --- | variável | x | x | posição do eixo x do retângulo|
| --- | variável | y | y | posição do eixo y do retângulo|
| --- | variável | w | w | largura do retângulo |
| --- | variável | h | h | altura do retângulo |
|function gprint |variável | str | str| string que será printada|
|--- | variável |x | x | posição do eixo x da string |
| --- | variável | y | y | posição do eixo y da strin |
| global | variável | _r | _r | estado atual de red no background|
| --- | variável | _g | _g | estado atual de green no background|
| --- | variável | _b | _b | estado atual de blue no background|
| --- | variável | _a | _a | estado atual de alpha no background|
| --- | variável | MAX_ALPHA | MAX_ALPHA | maior valor para alpha|
|--- | variável |r | r | nível de vermelho|
|--- | variável |g | g | nível de green|
|---| variável |b | b | nível de blue|
|--- | variável |a | a | nível de alpha|
| global | variável | floor| floor | função de arredondamento|
|function graphics_init |vetor |IMG_PANELS | IMG_PANELS | grid de imagens|
|---| vetor | IMG_panels | IMG_panels | array de vetores temporários|
| ---| vetor | g_parts | g_parts | --- |
| --- | vetor | IMG_garbage | IMG_garbage | --- |
| --- | variável | IMG_metal_flash | IMG_metal_flash | imagem|
| --- | variável | IMG_metal | IMG_metal | imagem|
| --- | variável | IMG_metal_l | IMG_metal_l | imagem|
| --- | variável | IMG_metal_r | IMG_metal_r | imagem|
| --- | vetor | IMG_cursor | IMG_cursor | imagem do cursor|
| --- | variável |IMG_frame | IMG_frame | imagem |
| --- | variável | IMG_wall | IMG_wall | imagem da parede |
| --- | variável | IMG_cards | IMG_cards | --- |
| --- | constante | MAX_SUPPORTED_PLAYERS | MAX_SUPPORTED_PLAYERS | número de players que podem jogar no jogo multigame|
| --- | VARIÁVEL | IMG_char_sel_cursor_halves | IMG_char_sel_cursor_halves |
| --- | variável | character_display_names | character_display_names | nome dos jogadores |
| --- | variável | character_display_names_to_original_names | character_display_names_to_original_names | --- |
|function Stack.update_cards | variável | card | card | nova carta |
|function Stack.draw_cards | variável | card | card | carta a ser desenhada |
|function Stack.render | variável | mx | mouse_x | posição x do mouse|
|--- | variável | my | mouse_y | posição y do mouse|
| --- | variável |shake_idx | shake_idx | --- |
| --- |variável | shake | shake | pelo visto é um rambiarra matemática|
| --- | variável | draw_frame | draw_frame | --- |
| --- | variável | height | height | tamanho da caixa desenhavel |
| --- | variável |top_y | top_y | maior altura possível|
| --- | variável | use_1 |  odd | verifica se o número é impar|
| --- | flash_time| variável |flash_time | flash_time | conta os frames atuais|
| global | variável | variável | mouse_panel | mouse_panel | posição atual no grid |
| --- | variável | time_left | time_left | tempo restante |
| --- | variável | mins | mins | minutos atuais |
| --- | variável | secs | secs| segundos autais |
| --- | variável | input_to_print | input_to_print | o que será printado|
|function scale_letter_box| variável |width | width| largura da caixa |
| --- |variável | height | height | altura da caixa|
| --- | variável | h_ratio| h_ratio | razão da altura pela largura |
| --- | variável | scaled_height | scaled_height | altura escalada pela razão |
| --- | variável | scaled_widht | scaled_width | largura escalada pela razão |
