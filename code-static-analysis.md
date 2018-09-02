## Code Static Analysis

* Tool used: [luacheck](https://github.com/mpeterv/luacheck)

Checking class.lua                                [0m[31m[1m2 warnings[0m

    class.lua:1:10: setting non-standard global variable [0m[1mclass[0m
    class.lua:4:24: unused argument [0m[1mclass_tbl[0m

Checking conf.lua                                 [0m[31m[1m3 warnings[0m

    conf.lua:3:10: mutating non-standard global variable [0m[1mlove[0m
    conf.lua:7:20: accessing undefined variable [0m[1mdefault_width[0m
    conf.lua:8:21: accessing undefined variable [0m[1mdefault_height[0m

Checking consts.lua                               [0m[31m[1m4 warnings[0m

    consts.lua:1:1: setting non-standard global variable [0m[1mdefault_width[0m
    consts.lua:2:1: setting non-standard global variable [0m[1mdefault_height[0m
    consts.lua:3:1: setting non-standard global variable [0m[1mmouse_pointer_timeout[0m
    consts.lua:4:1: setting non-standard global variable [0m[1mrating_spread_modifier[0m

Checking csprng.lua                               [0m[31m[1m65 warnings[0m

    csprng.lua:16:16: accessing undefined variable [0m[1mbit[0m
    csprng.lua:33:15: variable [0m[1mcc[0m is never accessed
    csprng.lua:48:10: setting non-standard global variable [0m[1minitialize_mt_generator[0m
    csprng.lua:52:38: accessing undefined variable [0m[1mbit[0m
    csprng.lua:52:56: accessing undefined variable [0m[1mbit[0m
    csprng.lua:63:19: accessing undefined variable [0m[1mbit[0m
    csprng.lua:64:17: accessing undefined variable [0m[1mbit[0m
    csprng.lua:65:17: accessing undefined variable [0m[1mbit[0m
    csprng.lua:65:43: accessing undefined variable [0m[1mbit[0m
    csprng.lua:67:21: accessing undefined variable [0m[1mbit[0m
    csprng.lua:72:10: setting non-standard global variable [0m[1mextract_mt[0m
    csprng.lua:80:9: accessing undefined variable [0m[1mbit[0m
    csprng.lua:80:21: accessing undefined variable [0m[1mbit[0m
    csprng.lua:81:9: accessing undefined variable [0m[1mbit[0m
    csprng.lua:81:21: accessing undefined variable [0m[1mbit[0m
    csprng.lua:81:30: accessing undefined variable [0m[1mbit[0m
    csprng.lua:82:9: accessing undefined variable [0m[1mbit[0m
    csprng.lua:82:21: accessing undefined variable [0m[1mbit[0m
    csprng.lua:82:30: accessing undefined variable [0m[1mbit[0m
    csprng.lua:83:9: accessing undefined variable [0m[1mbit[0m
    csprng.lua:83:21: accessing undefined variable [0m[1mbit[0m
    csprng.lua:88:10: setting non-standard global variable [0m[1mseed_from_mt[0m
    csprng.lua:93:121: line is too long (143 > 120)
    csprng.lua:94:9: accessing undefined variable [0m[1minitialize_mt_generator[0m
    csprng.lua:96:18: accessing undefined variable [0m[1mextract_mt[0m
    csprng.lua:99:22: accessing undefined variable [0m[1mextract_mt[0m
    csprng.lua:112:10: accessing undefined variable [0m[1mbit[0m
    csprng.lua:112:22: accessing undefined variable [0m[1mbit[0m
    csprng.lua:115:10: accessing undefined variable [0m[1mbit[0m
    csprng.lua:115:22: accessing undefined variable [0m[1mbit[0m
    csprng.lua:118:10: accessing undefined variable [0m[1mbit[0m
    csprng.lua:118:22: accessing undefined variable [0m[1mbit[0m
    csprng.lua:121:10: accessing undefined variable [0m[1mbit[0m
    csprng.lua:121:22: accessing undefined variable [0m[1mbit[0m
    csprng.lua:124:10: accessing undefined variable [0m[1mbit[0m
    csprng.lua:124:22: accessing undefined variable [0m[1mbit[0m
    csprng.lua:127:10: accessing undefined variable [0m[1mbit[0m
    csprng.lua:127:22: accessing undefined variable [0m[1mbit[0m
    csprng.lua:130:10: accessing undefined variable [0m[1mbit[0m
    csprng.lua:130:22: accessing undefined variable [0m[1mbit[0m
    csprng.lua:133:10: accessing undefined variable [0m[1mbit[0m
    csprng.lua:133:22: accessing undefined variable [0m[1mbit[0m
    csprng.lua:140:11: value assigned to variable [0m[1mx[0m is unused
    csprng.lua:140:14: value assigned to variable [0m[1my[0m is unused
    csprng.lua:144:18: accessing undefined variable [0m[1mbit[0m
    csprng.lua:144:31: accessing undefined variable [0m[1mbit[0m
    csprng.lua:146:18: accessing undefined variable [0m[1mbit[0m
    csprng.lua:146:31: accessing undefined variable [0m[1mbit[0m
    csprng.lua:148:18: accessing undefined variable [0m[1mbit[0m
    csprng.lua:148:31: accessing undefined variable [0m[1mbit[0m
    csprng.lua:150:18: accessing undefined variable [0m[1mbit[0m
    csprng.lua:150:31: accessing undefined variable [0m[1mbit[0m
    csprng.lua:153:19: accessing undefined variable [0m[1mbit[0m
    csprng.lua:155:20: accessing undefined variable [0m[1mbit[0m
    csprng.lua:161:121: line is too long (148 > 120)
    csprng.lua:165:9: unused loop variable [0m[1mi[0m
    csprng.lua:189:1: line contains only whitespace
    csprng.lua:212:5: setting non-standard global variable [0m[1mrandcnt[0m
    csprng.lua:215:10: setting non-standard global variable [0m[1mgenerate_isaac[0m
    csprng.lua:225:9: accessing undefined variable [0m[1mseed_from_mt[0m
    csprng.lua:240:9: accessing undefined variable [0m[1mgenerate_isaac[0m
    csprng.lua:245:10: setting non-standard global variable [0m[1mcs_random[0m
    csprng.lua:255:10: setting non-standard global variable [0m[1mlocals[0m
    csprng.lua:261:10: setting non-standard global variable [0m[1mglobals[0m
    csprng.lua:265:1: accessing undefined variable [0m[1mlocals[0m

Checking dkjson.lua                               [0m[31m[1m12 warnings[0m

    dkjson.lua:191:68: unused variable [0m[1mrawset[0m
    dkjson.lua:201:29: unused argument [0m[1ms[0m
    dkjson.lua:201:33: unused argument [0m[1mv[0m
    dkjson.lua:202:3: accessing undefined variable [0m[1msetfenv[0m
    dkjson.lua:204:7: unused variable [0m[1m_ENV[0m
    dkjson.lua:423:21: value assigned to variable [0m[1mmsg[0m is unused
    dkjson.lua:593:9: unused variable [0m[1mlen[0m
    dkjson.lua:596:23: empty if branch
    dkjson.lua:598:3: empty if branch
    dkjson.lua:682:18: unused variable [0m[1mV[0m
    dkjson.lua:718:34: unused argument [0m[1mmatch[0m
    dkjson.lua:718:41: unused argument [0m[1mpos[0m

Checking engine.lua                               [0m[31m[1m333 warnings[0m

    engine.lua:7:46: accessing undefined variable [0m[1mdeepcpy[0m
    engine.lua:9:30: accessing undefined variable [0m[1mgarbage_bounce_table[0m
    engine.lua:13:1: setting non-standard global variable [0m[1mStack[0m
    engine.lua:13:9: accessing undefined variable [0m[1mclass[0m
    engine.lua:14:19: accessing undefined variable [0m[1muniformly[0m
    engine.lua:14:29: accessing undefined variable [0m[1mcharacters[0m
    engine.lua:21:21: accessing undefined variable [0m[1mdifficulty_to_ncolors_endless[0m
    engine.lua:24:21: accessing undefined variable [0m[1mdifficulty_to_ncolors_1Ptime[0m
    engine.lua:31:15: accessing undefined variable [0m[1mlevel_to_starting_speed[0m
    engine.lua:34:22: accessing undefined variable [0m[1mlevel_to_hang_time[0m
    engine.lua:35:29: accessing undefined variable [0m[1mlevel_to_hover[0m
    engine.lua:36:29: accessing undefined variable [0m[1mlevel_to_flash[0m
    engine.lua:37:29: accessing undefined variable [0m[1mlevel_to_face[0m
    engine.lua:38:29: accessing undefined variable [0m[1mlevel_to_pop[0m
    engine.lua:39:29: accessing undefined variable [0m[1mlevel_to_combo_constant[0m
    engine.lua:40:29: accessing undefined variable [0m[1mlevel_to_combo_coefficient[0m
    engine.lua:41:29: accessing undefined variable [0m[1mlevel_to_chain_constant[0m
    engine.lua:42:29: accessing undefined variable [0m[1mlevel_to_chain_coefficient[0m
    engine.lua:44:21: accessing undefined variable [0m[1mlevel_to_ncolors_time[0m
    engine.lua:46:21: accessing undefined variable [0m[1mlevel_to_ncolors_vs[0m
    engine.lua:58:19: accessing undefined variable [0m[1mQueue[0m
    engine.lua:74:26: accessing undefined variable [0m[1mPanel[0m
    engine.lua:101:29: accessing undefined variable [0m[1mpanels_to_next_speed[0m
    engine.lua:124:48: accessing undefined variable [0m[1mFC_HOVER[0m
    engine.lua:125:48: accessing undefined variable [0m[1mFC_FLASH[0m
    engine.lua:126:47: accessing undefined variable [0m[1mFC_FACE[0m
    engine.lua:127:46: accessing undefined variable [0m[1mFC_POP[0m
    engine.lua:129:26: accessing undefined variable [0m[1mspeed_to_rise_time[0m
    engine.lua:157:16: accessing undefined variable [0m[1mQueue[0m
    engine.lua:160:121: line is too long (126 > 120)
    engine.lua:161:1: line contains only whitespace
    engine.lua:167:10: mutating non-standard global variable [0m[1mStack[0m
    engine.lua:192:9: unused variable [0m[1mheight[0m
    engine.lua:200:30: accessing undefined variable [0m[1mPanel[0m
    engine.lua:241:10: mutating non-standard global variable [0m[1mStack[0m
    engine.lua:242:3: accessing undefined variable [0m[1mStack[0m
    engine.lua:246:1: setting non-standard global variable [0m[1mPanel[0m
    engine.lua:246:9: accessing undefined variable [0m[1mclass[0m
    engine.lua:250:10: mutating non-standard global variable [0m[1mPanel[0m
    engine.lua:293:12: mutating non-standard global variable [0m[1mPanel[0m
    engine.lua:299:12: mutating non-standard global variable [0m[1mPanel[0m
    engine.lua:306:12: mutating non-standard global variable [0m[1mPanel[0m
    engine.lua:310:12: mutating non-standard global variable [0m[1mPanel[0m
    engine.lua:320:12: mutating non-standard global variable [0m[1mPanel[0m
    engine.lua:324:12: mutating non-standard global variable [0m[1mPanel[0m
    engine.lua:329:10: mutating non-standard global variable [0m[1mPanel[0m
    engine.lua:334:10: mutating non-standard global variable [0m[1mPanel[0m
    engine.lua:344:10: mutating non-standard global variable [0m[1mStack[0m
    engine.lua:359:30: line contains trailing whitespace
    engine.lua:360:3: accessing undefined variable [0m[1mstop_character_sounds[0m
    engine.lua:363:10: mutating non-standard global variable [0m[1mStack[0m
    engine.lua:376:10: mutating non-standard global variable [0m[1mStack[0m
    engine.lua:388:10: mutating non-standard global variable [0m[1mStack[0m
    engine.lua:404:10: mutating non-standard global variable [0m[1mStack[0m
    engine.lua:407:9: unused loop variable [0m[1mi[0m
    engine.lua:412:3: accessing undefined variable [0m[1mstop_character_sounds[0m
    engine.lua:415:10: mutating non-standard global variable [0m[1mStack[0m
    engine.lua:424:10: mutating non-standard global variable [0m[1mStack[0m
    engine.lua:434:10: mutating non-standard global variable [0m[1mStack[0m
    engine.lua:440:7: setting non-standard global variable [0m[1mstop_sounds[0m
    engine.lua:443:7: unused loop variable [0m[1mi[0m
    engine.lua:454:10: mutating non-standard global variable [0m[1mStack[0m
    engine.lua:462:10: mutating non-standard global variable [0m[1mStack[0m
    engine.lua:466:9: unused variable [0m[1mheight[0m
    engine.lua:467:9: value assigned to variable [0m[1mprow[0m is overwritten on line 479 before use
    engine.lua:468:9: value assigned to variable [0m[1mpanel[0m is unused
    engine.lua:487:9: unused variable [0m[1mprev_danger[0m
    engine.lua:554:7: accessing undefined variable [0m[1mpanels_to_next_speed[0m
    engine.lua:555:28: accessing undefined variable [0m[1mspeed_to_rise_time[0m
    engine.lua:611:9: unused variable [0m[1mfallen_garbage[0m
    engine.lua:621:18: empty if branch
    engine.lua:626:11: setting non-standard global variable [0m[1mSFX_Garbage_Pop_Play[0m
    engine.lua:641:19: shadowing definition of variable [0m[1mprow[0m on line 467
    engine.lua:669:17: setting non-standard global variable [0m[1mSFX_GarbageThud_Play[0m
    engine.lua:670:20: setting non-standard global variable [0m[1mSFX_GarbageThud_Play[0m
    engine.lua:687:18: empty if branch
    engine.lua:693:11: setting non-standard global variable [0m[1mSFX_Land_Play[0m
    engine.lua:694:1: line contains only whitespace
    engine.lua:708:11: setting non-standard global variable [0m[1mSFX_Land_Play[0m
    engine.lua:798:62: accessing undefined variable [0m[1mlevel_to_metal_panel_frequency[0m
    engine.lua:801:15: setting non-standard global variable [0m[1mSFX_Pop_Play[0m
    engine.lua:815:62: accessing undefined variable [0m[1mlevel_to_metal_panel_frequency[0m
    engine.lua:818:15: setting non-standard global variable [0m[1mSFX_Pop_Play[0m
    engine.lua:821:1: line contains only whitespace
    engine.lua:848:1: line contains only whitespace
    engine.lua:863:20: accessing undefined variable [0m[1mbound[0m
    engine.lua:865:20: accessing undefined variable [0m[1mbound[0m
    engine.lua:867:27: line contains trailing whitespace
    engine.lua:870:9: setting non-standard global variable [0m[1mSFX_Cur_Move_Play[0m
    engine.lua:870:28: line contains trailing whitespace
    engine.lua:873:20: accessing undefined variable [0m[1mbound[0m
    engine.lua:877:1: line contains only whitespace
    engine.lua:878:1: line contains only whitespace
    engine.lua:953:5: setting non-standard global variable [0m[1mSFX_Fanfare_Play[0m
    engine.lua:966:13: shadowing definition of variable [0m[1mpanel[0m on line 468
    engine.lua:1012:1: line contains only whitespace
    engine.lua:1015:9: variable [0m[1mprow[0m was previously defined on line 467
    engine.lua:1021:42: line contains trailing whitespace
    engine.lua:1027:37: unused variable [0m[1m_height[0m
    engine.lua:1027:46: unused variable [0m[1m_metal[0m
    engine.lua:1027:55: accessing undefined variable [0m[1munpack[0m
    engine.lua:1030:11: unused variable [0m[1mspawn_row[0m
    engine.lua:1032:36: line contains trailing whitespace
    engine.lua:1038:39: line contains trailing whitespace
    engine.lua:1041:23: accessing undefined variable [0m[1munpack[0m
    engine.lua:1043:1: line contains only whitespace
    engine.lua:1045:10: accessing undefined variable [0m[1mmusic_mute[0m
    engine.lua:1045:30: accessing undefined variable [0m[1mP1[0m
    engine.lua:1045:37: accessing undefined variable [0m[1mP1[0m
    engine.lua:1045:62: accessing undefined variable [0m[1mP2[0m
    engine.lua:1045:69: accessing undefined variable [0m[1mP2[0m
    engine.lua:1046:1: line contains only whitespace
    engine.lua:1047:121: line is too long (153 > 120)
    engine.lua:1048:10: accessing undefined variable [0m[1msounds[0m
    engine.lua:1048:34: accessing undefined variable [0m[1mwinningPlayer[0m
    engine.lua:1049:9: accessing undefined variable [0m[1msounds[0m
    engine.lua:1049:33: accessing undefined variable [0m[1mwinningPlayer[0m
    engine.lua:1051:7: accessing undefined variable [0m[1msounds[0m
    engine.lua:1051:31: accessing undefined variable [0m[1mwinningPlayer[0m
    engine.lua:1052:7: setting non-standard global variable [0m[1mnormal_music_intro_finished[0m
    engine.lua:1053:10: accessing undefined variable [0m[1msounds[0m
    engine.lua:1053:34: accessing undefined variable [0m[1mwinningPlayer[0m
    engine.lua:1053:88: accessing undefined variable [0m[1mdanger_music_intro_finished[0m
    engine.lua:1054:121: line is too long (132 > 120)
    engine.lua:1054:12: accessing undefined variable [0m[1mdanger_music_intro_started[0m
    engine.lua:1054:47: accessing undefined variable [0m[1msounds[0m
    engine.lua:1054:71: accessing undefined variable [0m[1mwinningPlayer[0m
    engine.lua:1055:11: setting non-standard global variable [0m[1mdanger_music_intro_finished[0m
    engine.lua:1057:11: accessing undefined variable [0m[1msounds[0m
    engine.lua:1057:35: accessing undefined variable [0m[1mwinningPlayer[0m
    engine.lua:1058:11: setting non-standard global variable [0m[1mdanger_music_intro_started[0m
    engine.lua:1061:10: accessing undefined variable [0m[1mdanger_music_intro_finished[0m
    engine.lua:1061:45: accessing undefined variable [0m[1msounds[0m
    engine.lua:1061:69: accessing undefined variable [0m[1mwinningPlayer[0m
    engine.lua:1063:9: setting non-standard global variable [0m[1mdanger_music_intro_started[0m
    engine.lua:1064:9: accessing undefined variable [0m[1msounds[0m
    engine.lua:1064:33: accessing undefined variable [0m[1mwinningPlayer[0m
    engine.lua:1065:9: accessing undefined variable [0m[1msounds[0m
    engine.lua:1065:33: accessing undefined variable [0m[1mwinningPlayer[0m
    engine.lua:1068:10: accessing undefined variable [0m[1msounds[0m
    engine.lua:1068:34: accessing undefined variable [0m[1mwinningPlayer[0m
    engine.lua:1069:9: accessing undefined variable [0m[1msounds[0m
    engine.lua:1069:33: accessing undefined variable [0m[1mwinningPlayer[0m
    engine.lua:1071:7: accessing undefined variable [0m[1msounds[0m
    engine.lua:1071:31: accessing undefined variable [0m[1mwinningPlayer[0m
    engine.lua:1072:7: setting non-standard global variable [0m[1mdanger_music_intro_started[0m
    engine.lua:1073:7: setting non-standard global variable [0m[1mdanger_music_intro_finished[0m
    engine.lua:1074:7: setting non-standard global variable [0m[1mdanger_music_intro_playing[0m
    engine.lua:1075:14: accessing undefined variable [0m[1mnormal_music_intro_started[0m
    engine.lua:1075:49: accessing undefined variable [0m[1mnormal_music_intro_finished[0m
    engine.lua:1076:12: accessing undefined variable [0m[1msounds[0m
    engine.lua:1076:36: accessing undefined variable [0m[1mwinningPlayer[0m
    engine.lua:1077:11: accessing undefined variable [0m[1msounds[0m
    engine.lua:1077:35: accessing undefined variable [0m[1mwinningPlayer[0m
    engine.lua:1078:11: setting non-standard global variable [0m[1mnormal_music_intro_exists[0m
    engine.lua:1079:11: setting non-standard global variable [0m[1mnormal_music_intro_started[0m
    engine.lua:1082:121: line is too long (240 > 120)
    engine.lua:1082:10: accessing undefined variable [0m[1mnormal_music_intro_finished[0m
    engine.lua:1082:45: accessing undefined variable [0m[1msounds[0m
    engine.lua:1082:69: accessing undefined variable [0m[1mwinningPlayer[0m
    engine.lua:1082:119: accessing undefined variable [0m[1mnormal_music_intro_started[0m
    engine.lua:1082:154: accessing undefined variable [0m[1msounds[0m
    engine.lua:1082:178: accessing undefined variable [0m[1mwinningPlayer[0m
    engine.lua:1083:9: setting non-standard global variable [0m[1mnormal_music_intro_started[0m
    engine.lua:1084:9: setting non-standard global variable [0m[1mnormal_music_intro_finished[0m
    engine.lua:1085:1: line contains only whitespace
    engine.lua:1086:9: accessing undefined variable [0m[1msounds[0m
    engine.lua:1086:33: accessing undefined variable [0m[1mwinningPlayer[0m
    engine.lua:1087:9: accessing undefined variable [0m[1msounds[0m
    engine.lua:1087:33: accessing undefined variable [0m[1mwinningPlayer[0m
    engine.lua:1091:10: accessing undefined variable [0m[1mSFX_mute[0m
    engine.lua:1091:28: accessing undefined variable [0m[1mP1[0m
    engine.lua:1091:35: accessing undefined variable [0m[1mP1[0m
    engine.lua:1091:60: accessing undefined variable [0m[1mP2[0m
    engine.lua:1091:67: accessing undefined variable [0m[1mP2[0m
    engine.lua:1092:8: accessing undefined variable [0m[1mSFX_Swap_Play[0m
    engine.lua:1093:9: accessing undefined variable [0m[1msounds[0m
    engine.lua:1094:9: accessing undefined variable [0m[1msounds[0m
    engine.lua:1095:9: setting non-standard global variable [0m[1mSFX_Swap_Play[0m
    engine.lua:1097:8: accessing undefined variable [0m[1mSFX_Cur_Move_Play[0m
    engine.lua:1098:39: accessing undefined variable [0m[1msounds[0m
    engine.lua:1099:13: accessing undefined variable [0m[1msounds[0m
    engine.lua:1100:13: accessing undefined variable [0m[1msounds[0m
    engine.lua:1102:9: setting non-standard global variable [0m[1mSFX_Cur_Move_Play[0m
    engine.lua:1104:8: accessing undefined variable [0m[1mSFX_Land_Play[0m
    engine.lua:1105:9: accessing undefined variable [0m[1msounds[0m
    engine.lua:1106:9: accessing undefined variable [0m[1msounds[0m
    engine.lua:1107:9: setting non-standard global variable [0m[1mSFX_Land_Play[0m
    engine.lua:1109:8: accessing undefined variable [0m[1mSFX_Buddy_Play[0m
    engine.lua:1109:27: accessing undefined variable [0m[1mSFX_Buddy_Play[0m
    engine.lua:1110:9: accessing undefined variable [0m[1msounds[0m
    engine.lua:1111:9: accessing undefined variable [0m[1msounds[0m
    engine.lua:1112:9: accessing undefined variable [0m[1msounds[0m
    engine.lua:1113:9: accessing undefined variable [0m[1msounds[0m
    engine.lua:1114:9: accessing undefined variable [0m[1msounds[0m
    engine.lua:1115:9: accessing undefined variable [0m[1msounds[0m
    engine.lua:1116:9: accessing undefined variable [0m[1msounds[0m
    engine.lua:1117:12: accessing undefined variable [0m[1msounds[0m
    engine.lua:1117:50: accessing undefined variable [0m[1mSFX_Buddy_Play[0m
    engine.lua:1118:11: accessing undefined variable [0m[1msounds[0m
    engine.lua:1118:49: accessing undefined variable [0m[1mSFX_Buddy_Play[0m
    engine.lua:1120:9: setting non-standard global variable [0m[1mSFX_Buddy_Play[0m
    engine.lua:1122:8: accessing undefined variable [0m[1mSFX_garbage_match_play[0m
    engine.lua:1123:10: accessing undefined variable [0m[1msounds[0m
    engine.lua:1124:9: accessing undefined variable [0m[1msounds[0m
    engine.lua:1125:9: accessing undefined variable [0m[1msounds[0m
    engine.lua:1127:7: setting non-standard global variable [0m[1mSFX_garbage_match_play[0m
    engine.lua:1129:8: accessing undefined variable [0m[1mSFX_Fanfare_Play[0m
    engine.lua:1129:30: empty if branch
    engine.lua:1131:12: accessing undefined variable [0m[1mSFX_Fanfare_Play[0m
    engine.lua:1132:9: accessing undefined variable [0m[1msounds[0m
    engine.lua:1133:9: accessing undefined variable [0m[1msounds[0m
    engine.lua:1134:12: accessing undefined variable [0m[1mSFX_Fanfare_Play[0m
    engine.lua:1135:9: accessing undefined variable [0m[1msounds[0m
    engine.lua:1136:9: accessing undefined variable [0m[1msounds[0m
    engine.lua:1137:12: accessing undefined variable [0m[1mSFX_Fanfare_Play[0m
    engine.lua:1138:9: accessing undefined variable [0m[1msounds[0m
    engine.lua:1139:9: accessing undefined variable [0m[1msounds[0m
    engine.lua:1141:5: setting non-standard global variable [0m[1mSFX_Fanfare_Play[0m
    engine.lua:1142:8: accessing undefined variable [0m[1mSFX_GarbageThud_Play[0m
    engine.lua:1142:38: accessing undefined variable [0m[1mSFX_GarbageThud_Play[0m
    engine.lua:1145:16: accessing undefined variable [0m[1msounds[0m
    engine.lua:1146:17: accessing undefined variable [0m[1msounds[0m
    engine.lua:1150:52: accessing undefined variable [0m[1mSFX_GarbageThud_Play[0m
    engine.lua:1151:13: accessing undefined variable [0m[1msounds[0m
    engine.lua:1152:14: accessing undefined variable [0m[1msounds[0m
    engine.lua:1152:38: accessing undefined variable [0m[1mSFX_GarbageThud_Play[0m
    engine.lua:1154:9: setting non-standard global variable [0m[1mSFX_GarbageThud_Play[0m
    engine.lua:1156:8: accessing undefined variable [0m[1mSFX_Pop_Play[0m
    engine.lua:1156:24: accessing undefined variable [0m[1mSFX_Garbage_Pop_Play[0m
    engine.lua:1158:15: value assigned to variable [0m[1mpopIndex[0m is unused
    engine.lua:1159:12: accessing undefined variable [0m[1mSFX_Garbage_Pop_Play[0m
    engine.lua:1160:24: accessing undefined variable [0m[1mSFX_Garbage_Pop_Play[0m
    engine.lua:1165:9: accessing undefined variable [0m[1msounds[0m
    engine.lua:1167:9: accessing undefined variable [0m[1msounds[0m
    engine.lua:1170:9: setting non-standard global variable [0m[1mSFX_Pop_Play[0m
    engine.lua:1171:9: setting non-standard global variable [0m[1mSFX_Garbage_Pop_Play[0m
    engine.lua:1173:8: accessing undefined variable [0m[1mstop_sounds[0m
    engine.lua:1174:7: accessing undefined variable [0m[1mlove[0m
    engine.lua:1175:7: setting non-standard global variable [0m[1mstop_sounds[0m
    engine.lua:1178:9: setting non-standard global variable [0m[1mSFX_GameOver_Play[0m
    engine.lua:1185:10: setting non-standard global variable [0m[1mwinningPlayer[0m
    engine.lua:1186:12: accessing undefined variable [0m[1mP2[0m
    engine.lua:1187:16: accessing undefined variable [0m[1mP1[0m
    engine.lua:1188:12: accessing undefined variable [0m[1mop_win_count[0m
    engine.lua:1188:27: accessing undefined variable [0m[1mmy_win_count[0m
    engine.lua:1189:16: accessing undefined variable [0m[1mP2[0m
    engine.lua:1190:17: accessing undefined variable [0m[1mP1[0m
    engine.lua:1194:10: mutating non-standard global variable [0m[1mStack[0m
    engine.lua:1216:3: setting non-standard global variable [0m[1mSFX_Swap_Play[0m
    engine.lua:1247:10: mutating non-standard global variable [0m[1mStack[0m
    engine.lua:1265:10: mutating non-standard global variable [0m[1mStack[0m
    engine.lua:1270:27: accessing undefined variable [0m[1mPanel[0m
    engine.lua:1275:14: accessing undefined variable [0m[1mwrap[0m
    engine.lua:1276:22: accessing undefined variable [0m[1mgarbage_to_shake_time[0m
    engine.lua:1298:10: mutating non-standard global variable [0m[1mStack[0m
    engine.lua:1300:7: unused loop variable [0m[1mi[0m
    engine.lua:1303:24: accessing undefined variable [0m[1mcombo_garbage[0m
    engine.lua:1304:7: unused loop variable [0m[1mi[0m
    engine.lua:1320:10: mutating non-standard global variable [0m[1mStack[0m
    engine.lua:1336:10: mutating non-standard global variable [0m[1mStack[0m
    engine.lua:1342:10: mutating non-standard global variable [0m[1mStack[0m
    engine.lua:1355:13: unused variable [0m[1mold_self[0m
    engine.lua:1365:13: unused loop variable [0m[1mv[0m
    engine.lua:1401:10: mutating non-standard global variable [0m[1mStack[0m
    engine.lua:1402:9: unused variable [0m[1mrow[0m
    engine.lua:1403:9: unused variable [0m[1mcol[0m
    engine.lua:1404:9: unused variable [0m[1mcount[0m
    engine.lua:1405:9: unused variable [0m[1mold_color[0m
    engine.lua:1409:9: value assigned to variable [0m[1mcombo_index[0m is overwritten on line 1519 before use
    engine.lua:1409:22: value assigned to variable [0m[1mgarbage_index[0m is overwritten on line 1518 before use
    engine.lua:1411:9: value assigned to variable [0m[1msomething[0m is unused
    engine.lua:1412:9: unused variable [0m[1mwhatever[0m
    engine.lua:1414:22: accessing undefined variable [0m[1mQueue[0m
    engine.lua:1418:7: shadowing definition of variable [0m[1mcol[0m on line 1403
    engine.lua:1419:9: shadowing definition of variable [0m[1mrow[0m on line 1402
    engine.lua:1424:7: shadowing definition of variable [0m[1mrow[0m on line 1402
    engine.lua:1425:9: shadowing definition of variable [0m[1mcol[0m on line 1403
    engine.lua:1478:30: accessing undefined variable [0m[1munpack[0m
    engine.lua:1486:9: setting non-standard global variable [0m[1mSFX_garbage_match_play[0m
    engine.lua:1520:7: shadowing definition of variable [0m[1mrow[0m on line 1402
    engine.lua:1522:9: shadowing definition of variable [0m[1mcol[0m on line 1403
    engine.lua:1538:15: accessing undefined variable [0m[1mask_for_gpanels[0m
    engine.lua:1596:10: accessing undefined variable [0m[1mscore_mode[0m
    engine.lua:1596:24: accessing undefined variable [0m[1mSCOREMODE_TA[0m
    engine.lua:1600:35: accessing undefined variable [0m[1mscore_combo_TA[0m
    engine.lua:1601:14: accessing undefined variable [0m[1mscore_mode[0m
    engine.lua:1601:28: accessing undefined variable [0m[1mSCOREMODE_PDP64[0m
    engine.lua:1603:37: accessing undefined variable [0m[1mscore_combo_PdP64[0m
    engine.lua:1622:8: accessing undefined variable [0m[1mscore_mode[0m
    engine.lua:1622:22: accessing undefined variable [0m[1mSCOREMODE_TA[0m
    engine.lua:1626:33: accessing undefined variable [0m[1mscore_chain_TA[0m
    engine.lua:1632:17: unused variable [0m[1mlength[0m
    engine.lua:1636:23: accessing undefined variable [0m[1mstop_time_danger[0m
    engine.lua:1643:23: accessing undefined variable [0m[1mstop_time_danger[0m
    engine.lua:1650:23: accessing undefined variable [0m[1mstop_time_chain[0m
    engine.lua:1656:23: accessing undefined variable [0m[1mstop_time_combo[0m
    engine.lua:1664:121: line is too long (135 > 120)
    engine.lua:1667:27: line contains trailing whitespace
    engine.lua:1668:11: setting non-standard global variable [0m[1mSFX_Buddy_Play[0m
    engine.lua:1670:11: setting non-standard global variable [0m[1mSFX_Buddy_Play[0m
    engine.lua:1672:11: setting non-standard global variable [0m[1mSFX_Buddy_Play[0m
    engine.lua:1674:11: setting non-standard global variable [0m[1mSFX_Buddy_Play[0m
    engine.lua:1677:9: setting non-standard global variable [0m[1mSFX_Buddy_Play[0m
    engine.lua:1679:7: setting non-standard global variable [0m[1mSFX_Land_Play[0m
    engine.lua:1689:7: setting non-standard global variable [0m[1mSFX_Buddy_Play[0m
    engine.lua:1691:7: setting non-standard global variable [0m[1mSFX_Buddy_Play[0m
    engine.lua:1697:10: mutating non-standard global variable [0m[1mStack[0m
    engine.lua:1742:10: mutating non-standard global variable [0m[1mStack[0m
    engine.lua:1745:18: accessing undefined variable [0m[1mbound[0m
    engine.lua:1769:19: accessing undefined variable [0m[1mPanel[0m
    engine.lua:1771:5: setting non-standard global variable [0m[1mthis_panel_color[0m
    engine.lua:1772:121: line is too long (178 > 120)
    engine.lua:1773:17: accessing undefined variable [0m[1mthis_panel_color[0m
    engine.lua:1773:35: empty if branch
    engine.lua:1775:12: accessing undefined variable [0m[1mthis_panel_color[0m
    engine.lua:1775:40: accessing undefined variable [0m[1mthis_panel_color[0m
    engine.lua:1777:9: setting non-standard global variable [0m[1mthis_panel_color[0m
    engine.lua:1779:9: setting non-standard global variable [0m[1mthis_panel_color[0m
    engine.lua:1779:28: accessing undefined variable [0m[1mpanel_color_to_number[0m
    engine.lua:1779:50: accessing undefined variable [0m[1mthis_panel_color[0m
    engine.lua:1781:12: accessing undefined variable [0m[1mthis_panel_color[0m
    engine.lua:1781:40: accessing undefined variable [0m[1mthis_panel_color[0m
    engine.lua:1783:9: setting non-standard global variable [0m[1mthis_panel_color[0m
    engine.lua:1785:9: setting non-standard global variable [0m[1mthis_panel_color[0m
    engine.lua:1785:28: accessing undefined variable [0m[1mpanel_color_to_number[0m
    engine.lua:1785:50: accessing undefined variable [0m[1mthis_panel_color[0m
    engine.lua:1788:19: accessing undefined variable [0m[1mthis_panel_color[0m
    engine.lua:1793:5: accessing undefined variable [0m[1mask_for_panels[0m
    engine.lua:1818:10: setting non-standard global variable [0m[1mupvalues[0m
    engine.lua:1834:10: setting non-standard global variable [0m[1mlocals[0m
    engine.lua:1849:1: accessing undefined variable [0m[1mupvalues[0m
    engine.lua:1853:1: accessing undefined variable [0m[1mlocals[0m

Checking facktabs.lua                             [0m[32m[1mOK[0m
Checking gen_panels.lua                           [0m[31m[1m20 warnings[0m

    gen_panels.lua:6:10: setting non-standard global variable [0m[1mmake_panels[0m
    gen_panels.lua:22:7: unused loop variable [0m[1mx[0m
    gen_panels.lua:43:5: setting non-standard global variable [0m[1mcurrent_row_from_ret[0m
    gen_panels.lua:45:17: accessing undefined variable [0m[1mcurrent_row_from_ret[0m
    gen_panels.lua:48:80: trailing whitespace in a comment
    gen_panels.lua:49:77: line contains trailing whitespace
    gen_panels.lua:52:97: line contains trailing whitespace
    gen_panels.lua:60:31: accessing undefined variable [0m[1mpanel_color_number_to_upper[0m
    gen_panels.lua:62:31: accessing undefined variable [0m[1mpanel_color_number_to_lower[0m
    gen_panels.lua:67:9: line contains trailing whitespace
    gen_panels.lua:68:17: accessing undefined variable [0m[1mcurrent_row_from_ret[0m
    gen_panels.lua:76:11: accessing undefined variable [0m[1mprocat[0m
    gen_panels.lua:80:7: setting non-standard global variable [0m[1midx[0m
    gen_panels.lua:81:17: accessing undefined variable [0m[1midx[0m
    gen_panels.lua:82:13: accessing undefined variable [0m[1midx[0m
    gen_panels.lua:82:28: accessing undefined variable [0m[1midx[0m
    gen_panels.lua:83:16: accessing undefined variable [0m[1midx[0m
    gen_panels.lua:83:30: accessing undefined variable [0m[1midx[0m
    gen_panels.lua:97:10: setting non-standard global variable [0m[1mmake_gpanels[0m
    gen_panels.lua:99:7: unused loop variable [0m[1mx[0m

Checking globals.lua                              [0m[31m[1m100 warnings[0m

    globals.lua:4:1: setting non-standard global variable [0m[1mK[0m
    globals.lua:7:1: setting non-standard global variable [0m[1mkey_names[0m
    globals.lua:9:1: setting non-standard global variable [0m[1mkeys[0m
    globals.lua:10:1: setting non-standard global variable [0m[1mthis_frame_keys[0m
    globals.lua:11:1: setting non-standard global variable [0m[1mthis_frame_unicodes[0m
    globals.lua:12:1: setting non-standard global variable [0m[1mthis_frame_messages[0m
    globals.lua:14:1: setting non-standard global variable [0m[1mbounce_table[0m
    globals.lua:19:1: setting non-standard global variable [0m[1mgarbage_bounce_table[0m
    globals.lua:25:1: setting non-standard global variable [0m[1mdanger_bounce_table[0m
    globals.lua:32:1: setting non-standard global variable [0m[1mSCOREMODE_TA[0m
    globals.lua:33:1: setting non-standard global variable [0m[1mSCOREMODE_PDP64[0m
    globals.lua:34:1: setting non-standard global variable [0m[1mscore_mode[0m
    globals.lua:34:14: accessing undefined variable [0m[1mSCOREMODE_TA[0m
    globals.lua:37:1: setting non-standard global variable [0m[1mscore_combo_PdP64[0m
    globals.lua:38:1: setting non-standard global variable [0m[1mscore_combo_TA[0m
    globals.lua:45:1: setting non-standard global variable [0m[1mscore_chain_TA[0m
    globals.lua:49:1: setting non-standard global variable [0m[1mGFX_SCALE[0m
    globals.lua:51:1: setting non-standard global variable [0m[1mcard_animation[0m
    globals.lua:58:1: setting non-standard global variable [0m[1mgfx_q[0m
    globals.lua:58:9: accessing undefined variable [0m[1mQueue[0m
    globals.lua:60:1: setting non-standard global variable [0m[1mFC_HOVER[0m
    globals.lua:63:1: setting non-standard global variable [0m[1mFC_FLASH[0m
    globals.lua:64:1: setting non-standard global variable [0m[1mFC_FACE[0m
    globals.lua:65:1: setting non-standard global variable [0m[1mFC_POP[0m
    globals.lua:66:1: setting non-standard global variable [0m[1mstop_time_combo[0m
    globals.lua:67:1: setting non-standard global variable [0m[1mstop_time_chain[0m
    globals.lua:68:1: setting non-standard global variable [0m[1mstop_time_danger[0m
    globals.lua:70:1: setting non-standard global variable [0m[1mdifficulty_to_ncolors_endless[0m
    globals.lua:71:1: setting non-standard global variable [0m[1mdifficulty_to_ncolors_1Ptime[0m
    globals.lua:74:1: setting non-standard global variable [0m[1mspeed_to_rise_time[0m
    globals.lua:74:22: accessing undefined variable [0m[1mmap[0m
    globals.lua:93:1: setting non-standard global variable [0m[1mpanels_to_next_speed[0m
    globals.lua:111:1: setting non-standard global variable [0m[1mlevel_to_starting_speed[0m
    globals.lua:113:1: setting non-standard global variable [0m[1mlevel_to_hang_time[0m
    globals.lua:114:1: setting non-standard global variable [0m[1mlevel_to_ncolors_vs[0m
    globals.lua:115:1: setting non-standard global variable [0m[1mlevel_to_ncolors_time[0m
    globals.lua:116:1: setting non-standard global variable [0m[1mlevel_to_hover[0m
    globals.lua:117:1: setting non-standard global variable [0m[1mlevel_to_pop[0m
    globals.lua:118:1: setting non-standard global variable [0m[1mlevel_to_flash[0m
    globals.lua:119:1: setting non-standard global variable [0m[1mlevel_to_face[0m
    globals.lua:120:1: setting non-standard global variable [0m[1mlevel_to_combo_constant[0m
    globals.lua:121:1: setting non-standard global variable [0m[1mlevel_to_combo_coefficient[0m
    globals.lua:122:1: setting non-standard global variable [0m[1mlevel_to_chain_constant[0m
    globals.lua:123:1: setting non-standard global variable [0m[1mlevel_to_chain_coefficient[0m
    globals.lua:138:1: setting non-standard global variable [0m[1mcombo_garbage[0m
    globals.lua:144:3: mutating non-standard global variable [0m[1mcombo_garbage[0m
    globals.lua:144:22: accessing undefined variable [0m[1mcombo_garbage[0m
    globals.lua:144:42: accessing undefined variable [0m[1mcombo_garbage[0m
    globals.lua:147:1: setting non-standard global variable [0m[1mcharacters[0m
    globals.lua:148:95: line contains trailing whitespace
    globals.lua:152:1: setting non-standard global variable [0m[1mstages[0m
    globals.lua:153:1: mutating non-standard global variable [0m[1mstages[0m
    globals.lua:154:1: mutating non-standard global variable [0m[1mstages[0m
    globals.lua:155:1: mutating non-standard global variable [0m[1mstages[0m
    globals.lua:156:1: mutating non-standard global variable [0m[1mstages[0m
    globals.lua:157:1: mutating non-standard global variable [0m[1mstages[0m
    globals.lua:158:1: mutating non-standard global variable [0m[1mstages[0m
    globals.lua:159:1: mutating non-standard global variable [0m[1mstages[0m
    globals.lua:160:1: mutating non-standard global variable [0m[1mstages[0m
    globals.lua:161:1: mutating non-standard global variable [0m[1mstages[0m
    globals.lua:162:1: mutating non-standard global variable [0m[1mstages[0m
    globals.lua:163:1: mutating non-standard global variable [0m[1mstages[0m
    globals.lua:164:1: mutating non-standard global variable [0m[1mstages[0m
    globals.lua:165:1: mutating non-standard global variable [0m[1mstages[0m
    globals.lua:166:1: mutating non-standard global variable [0m[1mstages[0m
    globals.lua:167:1: mutating non-standard global variable [0m[1mstages[0m
    globals.lua:168:1: mutating non-standard global variable [0m[1mstages[0m
    globals.lua:169:1: mutating non-standard global variable [0m[1mstages[0m
    globals.lua:170:1: mutating non-standard global variable [0m[1mstages[0m
    globals.lua:171:1: mutating non-standard global variable [0m[1mstages[0m
    globals.lua:172:1: mutating non-standard global variable [0m[1mstages[0m
    globals.lua:173:1: mutating non-standard global variable [0m[1mstages[0m
    globals.lua:174:1: mutating non-standard global variable [0m[1mstages[0m
    globals.lua:175:1: mutating non-standard global variable [0m[1mstages[0m
    globals.lua:176:1: mutating non-standard global variable [0m[1mstages[0m
    globals.lua:177:1: mutating non-standard global variable [0m[1mstages[0m
    globals.lua:178:1: mutating non-standard global variable [0m[1mstages[0m
    globals.lua:180:1: setting non-standard global variable [0m[1mshake_arr[0m
    globals.lua:186:7: unused loop variable [0m[1mj[0m
    globals.lua:187:5: mutating non-standard global variable [0m[1mshake_arr[0m
    globals.lua:193:23: accessing undefined variable [0m[1mshake_arr[0m
    globals.lua:197:24: accessing undefined variable [0m[1mshake_arr[0m
    globals.lua:199:10: accessing undefined variable [0m[1mshake_arr[0m
    globals.lua:200:3: mutating non-standard global variable [0m[1mshake_arr[0m
    globals.lua:200:18: accessing undefined variable [0m[1mshake_arr[0m
    globals.lua:201:9: accessing undefined variable [0m[1mshake_arr[0m
    globals.lua:205:1: setting non-standard global variable [0m[1mgarbage_to_shake_time[0m
    globals.lua:213:3: mutating non-standard global variable [0m[1mgarbage_to_shake_time[0m
    globals.lua:213:30: accessing undefined variable [0m[1mgarbage_to_shake_time[0m
    globals.lua:216:1: setting non-standard global variable [0m[1mcolors[0m
    globals.lua:225:1: line contains only whitespace
    globals.lua:226:1: setting non-standard global variable [0m[1mpanel_color_number_to_upper[0m
    globals.lua:227:1: setting non-standard global variable [0m[1mpanel_color_number_to_lower[0m
    globals.lua:228:1: setting non-standard global variable [0m[1mpanel_color_to_number[0m
    globals.lua:232:1: line contains only whitespace
    globals.lua:234:1: setting non-standard global variable [0m[1mlevel_to_metal_panel_frequency[0m
    globals.lua:235:1: line contains only whitespace
    globals.lua:237:1: setting non-standard global variable [0m[1mmy_win_count[0m
    globals.lua:238:1: setting non-standard global variable [0m[1mop_win_count[0m
    globals.lua:240:1: setting non-standard global variable [0m[1mdefault_assets_dir[0m

Checking graphics.lua                             [0m[31m[1m225 warnings[0m

    graphics.lua:44:7: unused variable [0m[1mgarbage_match_time[0m
    graphics.lua:44:29: accessing undefined variable [0m[1mgarbage_bounce_table[0m
    graphics.lua:46:10: setting non-standard global variable [0m[1mload_img[0m
    graphics.lua:48:23: line contains trailing whitespace
    graphics.lua:49:11: accessing undefined variable [0m[1mlove[0m
    graphics.lua:49:47: accessing undefined variable [0m[1mconfig[0m
    graphics.lua:49:68: accessing undefined variable [0m[1mdefault_assets_dir[0m
    graphics.lua:50:12: line contains trailing whitespace
    graphics.lua:51:8: accessing undefined variable [0m[1mconfig[0m
    graphics.lua:51:30: accessing undefined variable [0m[1mconfig[0m
    graphics.lua:51:51: accessing undefined variable [0m[1mdefault_assets_dir[0m
    graphics.lua:52:38: accessing undefined variable [0m[1mconfig[0m
    graphics.lua:55:11: accessing undefined variable [0m[1mlove[0m
    graphics.lua:55:46: accessing undefined variable [0m[1mdefault_assets_dir[0m
    graphics.lua:65:15: accessing undefined variable [0m[1mlove[0m
    graphics.lua:70:10: setting non-standard global variable [0m[1mdraw[0m
    graphics.lua:74:3: accessing undefined variable [0m[1mgfx_q[0m
    graphics.lua:74:15: accessing undefined variable [0m[1mlove[0m
    graphics.lua:74:43: accessing undefined variable [0m[1mGFX_SCALE[0m
    graphics.lua:74:56: accessing undefined variable [0m[1mGFX_SCALE[0m
    graphics.lua:75:18: accessing undefined variable [0m[1mGFX_SCALE[0m
    graphics.lua:75:37: accessing undefined variable [0m[1mGFX_SCALE[0m
    graphics.lua:78:10: setting non-standard global variable [0m[1mmenu_draw[0m
    graphics.lua:82:3: accessing undefined variable [0m[1mgfx_q[0m
    graphics.lua:82:15: accessing undefined variable [0m[1mlove[0m
    graphics.lua:86:10: setting non-standard global variable [0m[1mmenu_drawq[0m
    graphics.lua:90:3: accessing undefined variable [0m[1mgfx_q[0m
    graphics.lua:90:15: accessing undefined variable [0m[1mlove[0m
    graphics.lua:94:10: setting non-standard global variable [0m[1mgrectangle[0m
    graphics.lua:95:3: accessing undefined variable [0m[1mgfx_q[0m
    graphics.lua:95:15: accessing undefined variable [0m[1mlove[0m
    graphics.lua:98:10: setting non-standard global variable [0m[1mgprint[0m
    graphics.lua:99:3: accessing undefined variable [0m[1mgfx_q[0m
    graphics.lua:99:15: accessing undefined variable [0m[1mlove[0m
    graphics.lua:103:10: setting non-standard global variable [0m[1mset_color[0m
    graphics.lua:108:7: accessing undefined variable [0m[1mgfx_q[0m
    graphics.lua:108:19: accessing undefined variable [0m[1mlove[0m
    graphics.lua:112:10: setting non-standard global variable [0m[1mgraphics_init[0m
    graphics.lua:126:3: setting non-standard global variable [0m[1mIMG_panels[0m
    graphics.lua:128:5: mutating non-standard global variable [0m[1mIMG_panels[0m
    graphics.lua:130:7: mutating non-standard global variable [0m[1mIMG_panels[0m
    graphics.lua:130:24: accessing undefined variable [0m[1mload_img[0m
    graphics.lua:134:3: mutating non-standard global variable [0m[1mIMG_panels[0m
    graphics.lua:136:5: mutating non-standard global variable [0m[1mIMG_panels[0m
    graphics.lua:136:22: accessing undefined variable [0m[1mload_img[0m
    graphics.lua:143:3: setting non-standard global variable [0m[1mIMG_garbage[0m
    graphics.lua:144:23: accessing undefined variable [0m[1mcharacters[0m
    graphics.lua:146:5: mutating non-standard global variable [0m[1mIMG_garbage[0m
    graphics.lua:148:20: accessing undefined variable [0m[1mload_img[0m
    graphics.lua:152:3: setting non-standard global variable [0m[1mIMG_metal_flash[0m
    graphics.lua:152:21: accessing undefined variable [0m[1mload_img[0m
    graphics.lua:153:3: setting non-standard global variable [0m[1mIMG_metal[0m
    graphics.lua:153:15: accessing undefined variable [0m[1mload_img[0m
    graphics.lua:154:3: setting non-standard global variable [0m[1mIMG_metal_l[0m
    graphics.lua:154:17: accessing undefined variable [0m[1mload_img[0m
    graphics.lua:155:3: setting non-standard global variable [0m[1mIMG_metal_r[0m
    graphics.lua:155:17: accessing undefined variable [0m[1mload_img[0m
    graphics.lua:157:3: setting non-standard global variable [0m[1mIMG_cursor[0m
    graphics.lua:157:19: accessing undefined variable [0m[1mload_img[0m
    graphics.lua:158:11: accessing undefined variable [0m[1mload_img[0m
    graphics.lua:160:3: setting non-standard global variable [0m[1mIMG_frame[0m
    graphics.lua:160:15: accessing undefined variable [0m[1mload_img[0m
    graphics.lua:161:3: setting non-standard global variable [0m[1mIMG_wall[0m
    graphics.lua:161:14: accessing undefined variable [0m[1mload_img[0m
    graphics.lua:163:3: setting non-standard global variable [0m[1mIMG_cards[0m
    graphics.lua:164:3: mutating non-standard global variable [0m[1mIMG_cards[0m
    graphics.lua:165:3: mutating non-standard global variable [0m[1mIMG_cards[0m
    graphics.lua:167:5: mutating non-standard global variable [0m[1mIMG_cards[0m
    graphics.lua:167:27: accessing undefined variable [0m[1mload_img[0m
    graphics.lua:171:5: mutating non-standard global variable [0m[1mIMG_cards[0m
    graphics.lua:171:26: accessing undefined variable [0m[1mload_img[0m
    graphics.lua:175:5: mutating non-standard global variable [0m[1mIMG_cards[0m
    graphics.lua:175:26: accessing undefined variable [0m[1mload_img[0m
    graphics.lua:177:3: setting non-standard global variable [0m[1mIMG_character_icons[0m
    graphics.lua:178:7: unused loop variable [0m[1mk[0m
    graphics.lua:178:24: accessing undefined variable [0m[1mcharacters[0m
    graphics.lua:179:5: mutating non-standard global variable [0m[1mIMG_character_icons[0m
    graphics.lua:179:33: accessing undefined variable [0m[1mload_img[0m
    graphics.lua:182:3: setting non-standard global variable [0m[1mIMG_char_sel_cursors[0m
    graphics.lua:184:5: mutating non-standard global variable [0m[1mIMG_char_sel_cursors[0m
    graphics.lua:186:121: line is too long (123 > 120)
    graphics.lua:186:7: mutating non-standard global variable [0m[1mIMG_char_sel_cursors[0m
    graphics.lua:186:56: accessing undefined variable [0m[1mload_img[0m
    graphics.lua:189:3: setting non-standard global variable [0m[1mIMG_char_sel_cursor_halves[0m
    graphics.lua:191:5: mutating non-standard global variable [0m[1mIMG_char_sel_cursor_halves[0m
    graphics.lua:193:37: accessing undefined variable [0m[1mIMG_char_sel_cursors[0m
    graphics.lua:194:25: unused variable [0m[1mhalf_height[0m
    graphics.lua:195:121: line is too long (139 > 120)
    graphics.lua:195:7: mutating non-standard global variable [0m[1mIMG_char_sel_cursor_halves[0m
    graphics.lua:195:70: accessing undefined variable [0m[1mlove[0m
    graphics.lua:197:5: mutating non-standard global variable [0m[1mIMG_char_sel_cursor_halves[0m
    graphics.lua:199:37: accessing undefined variable [0m[1mIMG_char_sel_cursors[0m
    graphics.lua:200:25: unused variable [0m[1mhalf_height[0m
    graphics.lua:201:121: line is too long (146 > 120)
    graphics.lua:201:7: mutating non-standard global variable [0m[1mIMG_char_sel_cursor_halves[0m
    graphics.lua:201:68: accessing undefined variable [0m[1mlove[0m
    graphics.lua:204:3: setting non-standard global variable [0m[1mcharacter_display_names[0m
    graphics.lua:205:7: unused loop variable [0m[1mk[0m
    graphics.lua:205:34: accessing undefined variable [0m[1mcharacters[0m
    graphics.lua:206:5: setting non-standard global variable [0m[1mname_txt_file[0m
    graphics.lua:206:21: accessing undefined variable [0m[1mlove[0m
    graphics.lua:206:56: accessing undefined variable [0m[1mconfig[0m
    graphics.lua:208:5: setting non-standard global variable [0m[1mopen_success[0m
    graphics.lua:208:19: setting non-standard global variable [0m[1merr[0m
    graphics.lua:208:25: accessing undefined variable [0m[1mname_txt_file[0m
    graphics.lua:210:26: accessing undefined variable [0m[1mname_txt_file[0m
    graphics.lua:210:45: accessing undefined variable [0m[1mname_txt_file[0m
    graphics.lua:212:7: mutating non-standard global variable [0m[1mcharacter_display_names[0m
    graphics.lua:214:7: mutating non-standard global variable [0m[1mcharacter_display_names[0m
    graphics.lua:218:20: accessing undefined variable [0m[1mcharacter_display_names[0m
    graphics.lua:221:3: setting non-standard global variable [0m[1mcharacter_display_names_to_original_names[0m
    graphics.lua:222:20: accessing undefined variable [0m[1mcharacter_display_names[0m
    graphics.lua:223:5: mutating non-standard global variable [0m[1mcharacter_display_names_to_original_names[0m
    graphics.lua:243:10: mutating non-standard global variable [0m[1mStack[0m
    graphics.lua:246:8: accessing undefined variable [0m[1mcard_animation[0m
    graphics.lua:248:10: accessing undefined variable [0m[1mcard_animation[0m
    graphics.lua:257:10: mutating non-standard global variable [0m[1mStack[0m
    graphics.lua:260:8: accessing undefined variable [0m[1mcard_animation[0m
    graphics.lua:263:13: accessing undefined variable [0m[1mcard_animation[0m
    graphics.lua:264:7: accessing undefined variable [0m[1mdraw[0m
    graphics.lua:264:12: accessing undefined variable [0m[1mIMG_cards[0m
    graphics.lua:269:5: empty if branch
    graphics.lua:275:10: mutating non-standard global variable [0m[1mStack[0m
    graphics.lua:277:6: accessing undefined variable [0m[1mconfig[0m
    graphics.lua:278:13: accessing undefined variable [0m[1mlove[0m
    graphics.lua:279:15: accessing undefined variable [0m[1mGFX_SCALE[0m
    graphics.lua:280:15: accessing undefined variable [0m[1mGFX_SCALE[0m
    graphics.lua:282:6: accessing undefined variable [0m[1mP1[0m
    graphics.lua:283:5: accessing undefined variable [0m[1mdraw[0m
    graphics.lua:283:10: accessing undefined variable [0m[1mIMG_garbage[0m
    graphics.lua:285:5: accessing undefined variable [0m[1mdraw[0m
    graphics.lua:285:10: accessing undefined variable [0m[1mIMG_garbage[0m
    graphics.lua:287:22: accessing undefined variable [0m[1mshake_arr[0m
    graphics.lua:288:23: accessing undefined variable [0m[1mshake_arr[0m
    graphics.lua:297:31: accessing undefined variable [0m[1mIMG_metal_flash[0m
    graphics.lua:299:20: accessing undefined variable [0m[1mIMG_garbage[0m
    graphics.lua:304:15: accessing undefined variable [0m[1mdraw[0m
    graphics.lua:304:20: accessing undefined variable [0m[1mIMG_metal_l[0m
    graphics.lua:305:15: accessing undefined variable [0m[1mdraw[0m
    graphics.lua:305:20: accessing undefined variable [0m[1mIMG_metal_r[0m
    graphics.lua:307:17: accessing undefined variable [0m[1mdraw[0m
    graphics.lua:307:22: accessing undefined variable [0m[1mIMG_metal[0m
    graphics.lua:315:19: accessing undefined variable [0m[1mdraw[0m
    graphics.lua:321:17: accessing undefined variable [0m[1mdraw[0m
    graphics.lua:323:17: accessing undefined variable [0m[1mdraw[0m
    graphics.lua:325:15: accessing undefined variable [0m[1mdraw[0m
    graphics.lua:326:15: accessing undefined variable [0m[1mdraw[0m
    graphics.lua:327:15: accessing undefined variable [0m[1mdraw[0m
    graphics.lua:328:15: accessing undefined variable [0m[1mdraw[0m
    graphics.lua:329:15: accessing undefined variable [0m[1mdraw[0m
    graphics.lua:330:15: accessing undefined variable [0m[1mdraw[0m
    graphics.lua:331:15: accessing undefined variable [0m[1mdraw[0m
    graphics.lua:332:15: accessing undefined variable [0m[1mdraw[0m
    graphics.lua:340:19: accessing undefined variable [0m[1mdraw[0m
    graphics.lua:340:24: accessing undefined variable [0m[1mIMG_metal_l[0m
    graphics.lua:341:19: accessing undefined variable [0m[1mdraw[0m
    graphics.lua:341:24: accessing undefined variable [0m[1mIMG_metal_r[0m
    graphics.lua:343:19: accessing undefined variable [0m[1mdraw[0m
    graphics.lua:346:17: accessing undefined variable [0m[1mdraw[0m
    graphics.lua:346:22: accessing undefined variable [0m[1mIMG_panels[0m
    graphics.lua:347:21: accessing undefined variable [0m[1mgarbage_bounce_table[0m
    graphics.lua:351:17: accessing undefined variable [0m[1mdraw[0m
    graphics.lua:351:22: accessing undefined variable [0m[1mIMG_metal_l[0m
    graphics.lua:352:17: accessing undefined variable [0m[1mdraw[0m
    graphics.lua:352:22: accessing undefined variable [0m[1mIMG_metal_r[0m
    graphics.lua:354:17: accessing undefined variable [0m[1mdraw[0m
    graphics.lua:357:15: accessing undefined variable [0m[1mdraw[0m
    graphics.lua:361:14: accessing undefined variable [0m[1mconfig[0m
    graphics.lua:362:13: accessing undefined variable [0m[1mgprint[0m
    graphics.lua:364:15: accessing undefined variable [0m[1mgprint[0m
    graphics.lua:366:17: accessing undefined variable [0m[1mgprint[0m
    graphics.lua:369:13: accessing undefined variable [0m[1mgprint[0m
    graphics.lua:384:26: accessing undefined variable [0m[1mbounce_table[0m
    graphics.lua:394:26: accessing undefined variable [0m[1mdanger_bounce_table[0m
    graphics.lua:395:15: accessing undefined variable [0m[1mwrap[0m
    graphics.lua:395:60: accessing undefined variable [0m[1mdanger_bounce_table[0m
    graphics.lua:399:11: accessing undefined variable [0m[1mdraw[0m
    graphics.lua:399:16: accessing undefined variable [0m[1mIMG_panels[0m
    graphics.lua:400:14: accessing undefined variable [0m[1mconfig[0m
    graphics.lua:401:13: accessing undefined variable [0m[1mgprint[0m
    graphics.lua:403:15: accessing undefined variable [0m[1mgprint[0m
    graphics.lua:405:17: accessing undefined variable [0m[1mgprint[0m
    graphics.lua:408:13: accessing undefined variable [0m[1mgprint[0m
    graphics.lua:412:10: accessing undefined variable [0m[1mconfig[0m
    graphics.lua:414:9: setting non-standard global variable [0m[1mmouse_panel[0m
    graphics.lua:415:9: accessing undefined variable [0m[1mdraw[0m
    graphics.lua:415:14: accessing undefined variable [0m[1mIMG_panels[0m
    graphics.lua:419:3: accessing undefined variable [0m[1mdraw[0m
    graphics.lua:419:8: accessing undefined variable [0m[1mIMG_frame[0m
    graphics.lua:420:3: accessing undefined variable [0m[1mdraw[0m
    graphics.lua:420:8: accessing undefined variable [0m[1mIMG_wall[0m
    graphics.lua:422:5: accessing undefined variable [0m[1mgprint[0m
    graphics.lua:423:5: accessing undefined variable [0m[1mgprint[0m
    graphics.lua:425:5: accessing undefined variable [0m[1mgprint[0m
    graphics.lua:426:5: accessing undefined variable [0m[1mgprint[0m
    graphics.lua:427:5: accessing undefined variable [0m[1mgprint[0m
    graphics.lua:432:7: accessing undefined variable [0m[1mgprint[0m
    graphics.lua:434:7: accessing undefined variable [0m[1mgprint[0m
    graphics.lua:436:5: accessing undefined variable [0m[1mgprint[0m
    graphics.lua:437:5: accessing undefined variable [0m[1mgprint[0m
    graphics.lua:438:5: accessing undefined variable [0m[1mgprint[0m
    graphics.lua:439:5: accessing undefined variable [0m[1mgprint[0m
    graphics.lua:440:8: accessing undefined variable [0m[1mconfig[0m
    graphics.lua:440:47: accessing undefined variable [0m[1mgprint[0m
    graphics.lua:441:8: accessing undefined variable [0m[1mconfig[0m
    graphics.lua:441:53: accessing undefined variable [0m[1mgprint[0m
    graphics.lua:442:8: accessing undefined variable [0m[1mconfig[0m
    graphics.lua:443:7: accessing undefined variable [0m[1mgprint[0m
    graphics.lua:445:8: accessing undefined variable [0m[1mconfig[0m
    graphics.lua:446:7: accessing undefined variable [0m[1mgprint[0m
    graphics.lua:448:8: accessing undefined variable [0m[1mconfig[0m
    graphics.lua:451:56: accessing undefined variable [0m[1munpack[0m
    graphics.lua:451:63: accessing undefined variable [0m[1mbase64decode[0m
    graphics.lua:460:7: accessing undefined variable [0m[1mgprint[0m
    graphics.lua:462:8: accessing undefined variable [0m[1mmatch_type[0m
    graphics.lua:462:24: accessing undefined variable [0m[1mgprint[0m
    graphics.lua:462:31: accessing undefined variable [0m[1mmatch_type[0m
    graphics.lua:469:121: line is too long (130 > 120)
    graphics.lua:475:10: setting non-standard global variable [0m[1mscale_letterbox[0m
    graphics.lua:552:10: mutating non-standard global variable [0m[1mStack[0m
    graphics.lua:553:3: accessing undefined variable [0m[1mdraw[0m
    graphics.lua:553:8: accessing undefined variable [0m[1mIMG_cursor[0m
    graphics.lua:620:121: line is too long (127 > 120)
    graphics.lua:664:121: line is too long (124 > 120)
    graphics.lua:704:121: line is too long (130 > 120)

Checking input.lua                                [0m[31m[1m38 warnings[0m

    input.lua:2:7: unused loop variable [0m[1mv[0m
    input.lua:2:18: accessing undefined variable [0m[1mlove[0m
    input.lua:14:26: accessing undefined variable [0m[1mlove[0m
    input.lua:15:26: accessing undefined variable [0m[1mlove[0m
    input.lua:16:1: mutating non-standard global variable [0m[1mlove[0m
    input.lua:18:3: accessing undefined variable [0m[1mlove[0m
    input.lua:20:1: mutating non-standard global variable [0m[1mlove[0m
    input.lua:22:3: accessing undefined variable [0m[1mlove[0m
    input.lua:30:7: accessing undefined variable [0m[1mlove[0m
    input.lua:34:7: accessing undefined variable [0m[1mlove[0m
    input.lua:38:7: accessing undefined variable [0m[1mlove[0m
    input.lua:40:7: accessing undefined variable [0m[1mlove[0m
    input.lua:55:11: accessing undefined variable [0m[1mprocat[0m
    input.lua:59:7: accessing undefined variable [0m[1mlove[0m
    input.lua:62:7: accessing undefined variable [0m[1mlove[0m
    input.lua:68:10: mutating non-standard global variable [0m[1mlove[0m
    input.lua:74:10: accessing undefined variable [0m[1munpack[0m
    input.lua:77:10: setting non-standard global variable [0m[1mjoystick_ax[0m
    input.lua:78:21: accessing undefined variable [0m[1mlove[0m
    input.lua:85:19: accessing undefined variable [0m[1mlove[0m
    input.lua:92:10: mutating non-standard global variable [0m[1mlove[0m
    input.lua:93:38: accessing undefined variable [0m[1mlove[0m
    input.lua:94:5: accessing undefined variable [0m[1mlove[0m
    input.lua:94:35: accessing undefined variable [0m[1mlove[0m
    input.lua:98:5: mutating non-standard global variable [0m[1mkeys[0m
    input.lua:100:3: mutating non-standard global variable [0m[1mthis_frame_keys[0m
    input.lua:103:10: mutating non-standard global variable [0m[1mlove[0m
    input.lua:104:3: mutating non-standard global variable [0m[1mthis_frame_unicodes[0m
    input.lua:104:24: accessing undefined variable [0m[1mthis_frame_unicodes[0m
    input.lua:107:10: mutating non-standard global variable [0m[1mlove[0m
    input.lua:107:32: unused argument [0m[1municode[0m
    input.lua:108:3: mutating non-standard global variable [0m[1mkeys[0m
    input.lua:111:10: setting non-standard global variable [0m[1mkey_counts[0m
    input.lua:112:26: accessing undefined variable [0m[1mkeys[0m
    input.lua:113:5: mutating non-standard global variable [0m[1mkeys[0m
    input.lua:117:10: mutating non-standard global variable [0m[1mStack[0m
    input.lua:120:46: accessing undefined variable [0m[1munpack[0m
    input.lua:120:53: accessing undefined variable [0m[1mbase64decode[0m

Checking locals.lua                               [0m[31m[1m16 warnings[0m

    locals.lua:2:10: setting non-standard global variable [0m[1mlocals[0m
    locals.lua:17:10: setting non-standard global variable [0m[1mtest1[0m
    locals.lua:18:11: unused variable [0m[1mv[0m
    locals.lua:19:12: accessing undefined variable [0m[1mlocals[0m
    locals.lua:22:10: setting non-standard global variable [0m[1mtest2[0m
    locals.lua:23:11: unused variable [0m[1mv[0m
    locals.lua:24:13: accessing undefined variable [0m[1mlocals[0m
    locals.lua:27:10: setting non-standard global variable [0m[1mtest3[0m
    locals.lua:28:11: unused variable [0m[1mv[0m
    locals.lua:29:15: accessing undefined variable [0m[1mlocals[0m
    locals.lua:33:16: unused function [0m[1mprintTable[0m
    locals.lua:40:10: setting non-standard global variable [0m[1mreadAll[0m
    locals.lua:47:1: setting non-standard global variable [0m[1mlevel[0m
    locals.lua:47:9: accessing undefined variable [0m[1mreadAll[0m
    locals.lua:49:1: accessing undefined variable [0m[1mlocals[0m
    locals.lua:49:8: accessing undefined variable [0m[1mlevel[0m

Checking mainloop.lua                             [0m[31m[1m1219 warnings[0m

    mainloop.lua:1:13: unused variable [0m[1mresume[0m
    mainloop.lua:12:1: setting non-standard global variable [0m[1mVERSION[0m
    mainloop.lua:13:7: unused variable [0m[1mPLAYING[0m
    mainloop.lua:14:7: unused variable [0m[1mCHARACTERSELECT[0m
    mainloop.lua:16:1: setting non-standard global variable [0m[1mconnection_up_time[0m
    mainloop.lua:17:1: setting non-standard global variable [0m[1mlogged_in[0m
    mainloop.lua:18:1: setting non-standard global variable [0m[1mconnected_server_ip[0m
    mainloop.lua:19:1: setting non-standard global variable [0m[1mmy_user_id[0m
    mainloop.lua:20:1: setting non-standard global variable [0m[1mleaderboard_report[0m
    mainloop.lua:21:1: setting non-standard global variable [0m[1mreplay_of_match_so_far[0m
    mainloop.lua:22:1: setting non-standard global variable [0m[1mspectator_list[0m
    mainloop.lua:23:1: setting non-standard global variable [0m[1mspectators_string[0m
    mainloop.lua:24:1: setting non-standard global variable [0m[1mdebug_mode_text[0m
    mainloop.lua:24:47: line contains trailing whitespace
    mainloop.lua:26:10: setting non-standard global variable [0m[1mfmainloop[0m
    mainloop.lua:28:3: setting non-standard global variable [0m[1mreplay[0m
    mainloop.lua:29:121: line is too long (199 > 120)
    mainloop.lua:29:3: setting non-standard global variable [0m[1mconfig[0m
    mainloop.lua:29:181: accessing undefined variable [0m[1mdefault_assets_dir[0m
    mainloop.lua:30:3: accessing undefined variable [0m[1mgprint[0m
    mainloop.lua:32:3: accessing undefined variable [0m[1mread_conf_file[0m
    mainloop.lua:33:3: accessing undefined variable [0m[1mgprint[0m
    mainloop.lua:35:3: accessing undefined variable [0m[1mread_replay_file[0m
    mainloop.lua:36:3: accessing undefined variable [0m[1mgprint[0m
    mainloop.lua:38:3: accessing undefined variable [0m[1mgraphics_init[0m
    mainloop.lua:39:3: accessing undefined variable [0m[1mgprint[0m
    mainloop.lua:41:3: accessing undefined variable [0m[1msound_init[0m
    mainloop.lua:43:5: setting non-standard global variable [0m[1mleftover_time[0m
    mainloop.lua:44:5: setting non-standard global variable [0m[1mconsuming_timesteps[0m
    mainloop.lua:45:21: accessing undefined variable [0m[1munpack[0m
    mainloop.lua:52:10: setting non-standard global variable [0m[1mvariable_step[0m
    mainloop.lua:53:7: unused loop variable [0m[1mi[0m
    mainloop.lua:54:8: accessing undefined variable [0m[1mleftover_time[0m
    mainloop.lua:56:7: accessing undefined variable [0m[1mkey_counts[0m
    mainloop.lua:57:7: setting non-standard global variable [0m[1mthis_frame_keys[0m
    mainloop.lua:58:7: setting non-standard global variable [0m[1mleftover_time[0m
    mainloop.lua:58:23: accessing undefined variable [0m[1mleftover_time[0m
    mainloop.lua:73:12: accessing undefined variable [0m[1munpack[0m
    mainloop.lua:81:10: setting non-standard global variable [0m[1mrepeating_key[0m
    mainloop.lua:82:20: accessing undefined variable [0m[1mkeys[0m
    mainloop.lua:83:10: accessing undefined variable [0m[1mthis_frame_keys[0m
    mainloop.lua:87:33: accessing undefined variable [0m[1mthis_frame_keys[0m
    mainloop.lua:92:13: accessing undefined variable [0m[1mrepeating_key[0m
    mainloop.lua:127:5: accessing undefined variable [0m[1mlove[0m
    mainloop.lua:128:5: accessing undefined variable [0m[1mclose_socket[0m
    mainloop.lua:129:5: setting non-standard global variable [0m[1mlogged_in[0m
    mainloop.lua:130:5: setting non-standard global variable [0m[1mconnection_up_time[0m
    mainloop.lua:131:5: setting non-standard global variable [0m[1mconnected_server_ip[0m
    mainloop.lua:132:5: setting non-standard global variable [0m[1mcurrent_server_supports_ranking[0m
    mainloop.lua:133:5: setting non-standard global variable [0m[1mmatch_type[0m
    mainloop.lua:134:5: setting non-standard global variable [0m[1mmatch_type_message[0m
    mainloop.lua:135:35: accessing undefined variable [0m[1mmain_select_speed_99[0m
    mainloop.lua:137:28: accessing undefined variable [0m[1mmain_select_speed_99[0m
    mainloop.lua:137:51: accessing undefined variable [0m[1mmain_time_attack[0m
    mainloop.lua:141:121: line is too long (122 > 120)
    mainloop.lua:150:37: accessing undefined variable [0m[1mfullscreen[0m
    mainloop.lua:152:15: accessing undefined variable [0m[1mK[0m
    mainloop.lua:164:7: accessing undefined variable [0m[1mgprint[0m
    mainloop.lua:165:7: accessing undefined variable [0m[1mgprint[0m
    mainloop.lua:168:22: accessing undefined variable [0m[1mwrap[0m
    mainloop.lua:170:22: accessing undefined variable [0m[1mwrap[0m
    mainloop.lua:184:10: setting non-standard global variable [0m[1mmain_select_speed_99[0m
    mainloop.lua:191:13: accessing undefined variable [0m[1mK[0m
    mainloop.lua:193:21: value assigned to variable [0m[1mto_print2[0m is overwritten on line 202 before use
    mainloop.lua:204:5: accessing undefined variable [0m[1mgprint[0m
    mainloop.lua:205:5: accessing undefined variable [0m[1mgprint[0m
    mainloop.lua:206:5: accessing undefined variable [0m[1mgprint[0m
    mainloop.lua:209:20: accessing undefined variable [0m[1mwrap[0m
    mainloop.lua:211:20: accessing undefined variable [0m[1mwrap[0m
    mainloop.lua:213:37: accessing undefined variable [0m[1mbound[0m
    mainloop.lua:214:46: accessing undefined variable [0m[1mbound[0m
    mainloop.lua:216:37: accessing undefined variable [0m[1mbound[0m
    mainloop.lua:217:46: accessing undefined variable [0m[1mbound[0m
    mainloop.lua:224:22: accessing undefined variable [0m[1mwrap[0m
    mainloop.lua:237:3: setting non-standard global variable [0m[1mconsuming_timesteps[0m
    mainloop.lua:238:3: mutating non-standard global variable [0m[1mreplay[0m
    mainloop.lua:239:16: accessing undefined variable [0m[1mreplay[0m
    mainloop.lua:244:3: setting non-standard global variable [0m[1mP1[0m
    mainloop.lua:244:8: accessing undefined variable [0m[1mStack[0m
    mainloop.lua:245:18: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:246:23: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:247:3: accessing undefined variable [0m[1mmake_local_panels[0m
    mainloop.lua:247:21: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:248:3: accessing undefined variable [0m[1mmake_local_gpanels[0m
    mainloop.lua:248:22: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:250:5: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:252:8: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:254:7: accessing undefined variable [0m[1mwrite_replay_file[0m
    mainloop.lua:255:70: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:257:5: accessing undefined variable [0m[1mvariable_step[0m
    mainloop.lua:257:30: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:267:10: setting non-standard global variable [0m[1mmain_time_attack[0m
    mainloop.lua:268:3: setting non-standard global variable [0m[1mconsuming_timesteps[0m
    mainloop.lua:269:3: setting non-standard global variable [0m[1mP1[0m
    mainloop.lua:269:8: accessing undefined variable [0m[1mStack[0m
    mainloop.lua:270:3: accessing undefined variable [0m[1mmake_local_panels[0m
    mainloop.lua:270:21: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:272:5: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:274:8: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:274:24: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:276:70: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:278:5: accessing undefined variable [0m[1mvariable_step[0m
    mainloop.lua:279:15: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:279:34: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:280:9: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:284:10: setting non-standard global variable [0m[1mmain_net_vs_room[0m
    mainloop.lua:285:3: setting non-standard global variable [0m[1mcharacter_select_mode[0m
    mainloop.lua:290:3: accessing undefined variable [0m[1mlove[0m
    mainloop.lua:292:6: accessing undefined variable [0m[1mcharacter_select_mode[0m
    mainloop.lua:293:11: unused variable [0m[1mopponent_connected[0m
    mainloop.lua:295:15: accessing undefined variable [0m[1mglobal_initialize_room_msg[0m
    mainloop.lua:296:27: accessing undefined variable [0m[1mthis_frame_messages[0m
    mainloop.lua:298:11: setting non-standard global variable [0m[1mglobal_initialize_room_msg[0m
    mainloop.lua:301:7: accessing undefined variable [0m[1mgprint[0m
    mainloop.lua:303:7: accessing undefined variable [0m[1mdo_messages[0m
    mainloop.lua:306:8: accessing undefined variable [0m[1mroom_number_last_spectated[0m
    mainloop.lua:307:7: accessing undefined variable [0m[1mrequest_spectate[0m
    mainloop.lua:307:24: accessing undefined variable [0m[1mroom_number_last_spectated[0m
    mainloop.lua:309:17: accessing undefined variable [0m[1mglobal_initialize_room_msg[0m
    mainloop.lua:310:29: accessing undefined variable [0m[1mthis_frame_messages[0m
    mainloop.lua:312:13: setting non-standard global variable [0m[1mglobal_initialize_room_msg[0m
    mainloop.lua:315:9: accessing undefined variable [0m[1mgprint[0m
    mainloop.lua:317:9: accessing undefined variable [0m[1mdo_messages[0m
    mainloop.lua:321:12: accessing undefined variable [0m[1mglobal_initialize_room_msg[0m
    mainloop.lua:324:5: setting non-standard global variable [0m[1mmsg[0m
    mainloop.lua:324:11: accessing undefined variable [0m[1mglobal_initialize_room_msg[0m
    mainloop.lua:325:5: setting non-standard global variable [0m[1mglobal_initialize_room_msg[0m
    mainloop.lua:326:8: accessing undefined variable [0m[1mmsg[0m
    mainloop.lua:327:9: setting non-standard global variable [0m[1mglobal_current_room_ratings[0m
    mainloop.lua:327:39: accessing undefined variable [0m[1mmsg[0m
    mainloop.lua:329:5: setting non-standard global variable [0m[1mglobal_my_state[0m
    mainloop.lua:329:23: accessing undefined variable [0m[1mmsg[0m
    mainloop.lua:330:5: setting non-standard global variable [0m[1mglobal_op_state[0m
    mainloop.lua:330:23: accessing undefined variable [0m[1mmsg[0m
    mainloop.lua:331:8: accessing undefined variable [0m[1mmsg[0m
    mainloop.lua:332:7: setting non-standard global variable [0m[1mmy_player_number[0m
    mainloop.lua:332:26: accessing undefined variable [0m[1mmsg[0m
    mainloop.lua:334:7: setting non-standard global variable [0m[1mmy_player_number[0m
    mainloop.lua:335:12: accessing undefined variable [0m[1mmy_player_number[0m
    mainloop.lua:335:33: accessing undefined variable [0m[1mmy_player_number[0m
    mainloop.lua:336:55: accessing undefined variable [0m[1mmy_player_number[0m
    mainloop.lua:340:7: setting non-standard global variable [0m[1mmy_player_number[0m
    mainloop.lua:342:8: accessing undefined variable [0m[1mmsg[0m
    mainloop.lua:343:7: setting non-standard global variable [0m[1mop_player_number[0m
    mainloop.lua:343:26: accessing undefined variable [0m[1mmsg[0m
    mainloop.lua:343:50: accessing undefined variable [0m[1mop_player_number[0m
    mainloop.lua:345:7: setting non-standard global variable [0m[1mop_player_number[0m
    mainloop.lua:346:12: accessing undefined variable [0m[1mop_player_number[0m
    mainloop.lua:346:33: accessing undefined variable [0m[1mop_player_number[0m
    mainloop.lua:347:54: accessing undefined variable [0m[1mop_player_number[0m
    mainloop.lua:351:7: setting non-standard global variable [0m[1mop_player_number[0m
    mainloop.lua:353:8: accessing undefined variable [0m[1mmsg[0m
    mainloop.lua:354:7: accessing undefined variable [0m[1mupdate_win_counts[0m
    mainloop.lua:354:25: accessing undefined variable [0m[1mmsg[0m
    mainloop.lua:356:8: accessing undefined variable [0m[1mmsg[0m
    mainloop.lua:357:7: setting non-standard global variable [0m[1mreplay_of_match_so_far[0m
    mainloop.lua:357:32: accessing undefined variable [0m[1mmsg[0m
    mainloop.lua:359:8: accessing undefined variable [0m[1mmsg[0m
    mainloop.lua:360:7: setting non-standard global variable [0m[1mmatch_type[0m
    mainloop.lua:361:7: setting non-standard global variable [0m[1mmatch_type_message[0m
    mainloop.lua:362:9: line contains trailing whitespace
    mainloop.lua:363:7: setting non-standard global variable [0m[1mmatch_type[0m
    mainloop.lua:366:7: setting non-standard global variable [0m[1mP1[0m
    mainloop.lua:369:5: setting non-standard global variable [0m[1mP2[0m
    mainloop.lua:371:57: accessing undefined variable [0m[1mcurrent_server_supports_ranking[0m
    mainloop.lua:372:11: unused variable [0m[1mcursor[0m
    mainloop.lua:372:18: unused variable [0m[1mop_cursor[0m
    mainloop.lua:372:28: unused variable [0m[1mX[0m
    mainloop.lua:372:30: unused variable [0m[1mY[0m
    mainloop.lua:373:8: accessing undefined variable [0m[1mcurrent_server_supports_ranking[0m
    mainloop.lua:374:121: line is too long (129 > 120)
    mainloop.lua:385:8: line contains trailing whitespace
    mainloop.lua:387:6: accessing undefined variable [0m[1mcharacter_select_mode[0m
    mainloop.lua:394:20: accessing undefined variable [0m[1mglobal_op_state[0m
    mainloop.lua:395:3: setting non-standard global variable [0m[1mglobal_op_state[0m
    mainloop.lua:396:3: setting non-standard global variable [0m[1mcursor[0m
    mainloop.lua:396:10: setting non-standard global variable [0m[1mop_cursor[0m
    mainloop.lua:396:20: setting non-standard global variable [0m[1mX[0m
    mainloop.lua:396:22: setting non-standard global variable [0m[1mY[0m
    mainloop.lua:397:13: accessing undefined variable [0m[1mK[0m
    mainloop.lua:399:3: setting non-standard global variable [0m[1mmy_state[0m
    mainloop.lua:399:14: accessing undefined variable [0m[1mglobal_my_state[0m
    mainloop.lua:399:44: accessing undefined variable [0m[1mconfig[0m
    mainloop.lua:399:68: accessing undefined variable [0m[1mconfig[0m
    mainloop.lua:400:3: setting non-standard global variable [0m[1mglobal_my_state[0m
    mainloop.lua:401:3: setting non-standard global variable [0m[1mmy_win_count[0m
    mainloop.lua:401:18: accessing undefined variable [0m[1mmy_win_count[0m
    mainloop.lua:402:22: accessing undefined variable [0m[1mshallowcpy[0m
    mainloop.lua:402:33: accessing undefined variable [0m[1mmy_state[0m
    mainloop.lua:403:3: setting non-standard global variable [0m[1mop_win_count[0m
    mainloop.lua:403:18: accessing undefined variable [0m[1mop_win_count[0m
    mainloop.lua:404:6: accessing undefined variable [0m[1mcharacter_select_mode[0m
    mainloop.lua:405:5: setting non-standard global variable [0m[1mglobal_current_room_ratings[0m
    mainloop.lua:405:35: accessing undefined variable [0m[1mglobal_current_room_ratings[0m
    mainloop.lua:406:5: setting non-standard global variable [0m[1mmy_expected_win_ratio[0m
    mainloop.lua:406:34: accessing undefined variable [0m[1mround[0m
    mainloop.lua:407:13: accessing undefined variable [0m[1mglobal_current_room_ratings[0m
    mainloop.lua:407:41: accessing undefined variable [0m[1mop_player_number[0m
    mainloop.lua:408:16: accessing undefined variable [0m[1mglobal_current_room_ratings[0m
    mainloop.lua:408:44: accessing undefined variable [0m[1mmy_player_number[0m
    mainloop.lua:409:14: accessing undefined variable [0m[1mrating_spread_modifier[0m
    mainloop.lua:411:5: setting non-standard global variable [0m[1mop_expected_win_ratio[0m
    mainloop.lua:411:34: accessing undefined variable [0m[1mround[0m
    mainloop.lua:412:13: accessing undefined variable [0m[1mglobal_current_room_ratings[0m
    mainloop.lua:412:41: accessing undefined variable [0m[1mmy_player_number[0m
    mainloop.lua:413:16: accessing undefined variable [0m[1mglobal_current_room_ratings[0m
    mainloop.lua:413:44: accessing undefined variable [0m[1mop_player_number[0m
    mainloop.lua:414:14: accessing undefined variable [0m[1mrating_spread_modifier[0m
    mainloop.lua:417:6: accessing undefined variable [0m[1mcharacter_select_mode[0m
    mainloop.lua:418:5: setting non-standard global variable [0m[1mmatch_type[0m
    mainloop.lua:418:18: accessing undefined variable [0m[1mmatch_type[0m
    mainloop.lua:419:8: accessing undefined variable [0m[1mmatch_type[0m
    mainloop.lua:419:30: setting non-standard global variable [0m[1mmatch_type[0m
    mainloop.lua:421:3: setting non-standard global variable [0m[1mmatch_type_message[0m
    mainloop.lua:421:24: accessing undefined variable [0m[1mmatch_type_message[0m
    mainloop.lua:426:19: accessing undefined variable [0m[1munpack[0m
    mainloop.lua:427:25: accessing undefined variable [0m[1mwrap[0m
    mainloop.lua:427:33: accessing undefined variable [0m[1mcursor[0m
    mainloop.lua:427:47: accessing undefined variable [0m[1mX[0m
    mainloop.lua:427:51: accessing undefined variable [0m[1mwrap[0m
    mainloop.lua:427:59: accessing undefined variable [0m[1mcursor[0m
    mainloop.lua:427:73: accessing undefined variable [0m[1mY[0m
    mainloop.lua:428:20: accessing undefined variable [0m[1mcursor[0m
    mainloop.lua:428:42: accessing undefined variable [0m[1mcursor[0m
    mainloop.lua:429:57: accessing undefined variable [0m[1mcursor[0m
    mainloop.lua:429:68: accessing undefined variable [0m[1mcursor[0m
    mainloop.lua:432:21: accessing undefined variable [0m[1mwrap[0m
    mainloop.lua:432:39: accessing undefined variable [0m[1mX[0m
    mainloop.lua:432:43: accessing undefined variable [0m[1mwrap[0m
    mainloop.lua:432:61: accessing undefined variable [0m[1mY[0m
    mainloop.lua:434:5: mutating non-standard global variable [0m[1mcursor[0m
    mainloop.lua:434:15: mutating non-standard global variable [0m[1mcursor[0m
    mainloop.lua:437:5: setting non-standard global variable [0m[1mmy_win_count[0m
    mainloop.lua:438:5: setting non-standard global variable [0m[1mop_win_count[0m
    mainloop.lua:439:5: accessing undefined variable [0m[1mwrite_char_sel_settings_to_file[0m
    mainloop.lua:440:5: accessing undefined variable [0m[1mjson_send[0m
    mainloop.lua:443:38: accessing undefined variable [0m[1mcharacter_select_mode[0m
    mainloop.lua:445:11: accessing undefined variable [0m[1mX[0m
    mainloop.lua:446:13: accessing undefined variable [0m[1mY[0m
    mainloop.lua:453:24: accessing undefined variable [0m[1mY[0m
    mainloop.lua:454:25: accessing undefined variable [0m[1mX[0m
    mainloop.lua:458:5: accessing undefined variable [0m[1mset_color[0m
    mainloop.lua:458:15: accessing undefined variable [0m[1munpack[0m
    mainloop.lua:458:22: accessing undefined variable [0m[1mcolors[0m
    mainloop.lua:459:5: setting non-standard global variable [0m[1mrender_x[0m
    mainloop.lua:460:5: setting non-standard global variable [0m[1mrender_y[0m
    mainloop.lua:461:5: setting non-standard global variable [0m[1mbutton_width[0m
    mainloop.lua:462:5: setting non-standard global variable [0m[1mbutton_height[0m
    mainloop.lua:463:5: accessing undefined variable [0m[1mgrectangle[0m
    mainloop.lua:463:24: accessing undefined variable [0m[1mrender_x[0m
    mainloop.lua:463:34: accessing undefined variable [0m[1mrender_y[0m
    mainloop.lua:463:44: accessing undefined variable [0m[1mbutton_width[0m
    mainloop.lua:463:58: accessing undefined variable [0m[1mbutton_height[0m
    mainloop.lua:464:8: accessing undefined variable [0m[1mIMG_character_icons[0m
    mainloop.lua:464:28: accessing undefined variable [0m[1mcharacter_display_names_to_original_names[0m
    mainloop.lua:465:30: accessing undefined variable [0m[1mIMG_character_icons[0m
    mainloop.lua:465:50: accessing undefined variable [0m[1mcharacter_display_names_to_original_names[0m
    mainloop.lua:466:121: line is too long (151 > 120)
    mainloop.lua:466:7: accessing undefined variable [0m[1mmenu_draw[0m
    mainloop.lua:466:17: accessing undefined variable [0m[1mIMG_character_icons[0m
    mainloop.lua:466:37: accessing undefined variable [0m[1mcharacter_display_names_to_original_names[0m
    mainloop.lua:466:86: accessing undefined variable [0m[1mrender_x[0m
    mainloop.lua:466:96: accessing undefined variable [0m[1mrender_y[0m
    mainloop.lua:466:109: accessing undefined variable [0m[1mbutton_width[0m
    mainloop.lua:466:130: accessing undefined variable [0m[1mbutton_height[0m
    mainloop.lua:468:17: variable [0m[1mx_add[0m is never accessed
    mainloop.lua:472:30: accessing undefined variable [0m[1mmy_name[0m
    mainloop.lua:472:55: accessing undefined variable [0m[1mmy_state[0m
    mainloop.lua:474:30: accessing undefined variable [0m[1mmy_name[0m
    mainloop.lua:474:53: accessing undefined variable [0m[1mmy_state[0m
    mainloop.lua:476:10: accessing undefined variable [0m[1mcharacter_select_mode[0m
    mainloop.lua:477:30: accessing undefined variable [0m[1mop_name[0m
    mainloop.lua:483:10: accessing undefined variable [0m[1mmy_state[0m
    mainloop.lua:489:28: accessing undefined variable [0m[1mmy_name[0m
    mainloop.lua:489:68: accessing undefined variable [0m[1mop_name[0m
    mainloop.lua:492:8: accessing undefined variable [0m[1mmy_state[0m
    mainloop.lua:492:55: accessing undefined variable [0m[1mmy_name[0m
    mainloop.lua:493:21: accessing undefined variable [0m[1mop_name[0m
    mainloop.lua:493:80: accessing undefined variable [0m[1mop_name[0m
    mainloop.lua:497:11: value assigned to variable [0m[1mdraw_cur_this_frame[0m is unused
    mainloop.lua:499:9: accessing undefined variable [0m[1mcharacter_select_mode[0m
    mainloop.lua:499:49: accessing undefined variable [0m[1mcharacter_select_mode[0m
    mainloop.lua:500:121: line is too long (139 > 120)
    mainloop.lua:500:88: accessing undefined variable [0m[1mcharacter_display_names_to_original_names[0m
    mainloop.lua:503:24: accessing undefined variable [0m[1mmenu_clock[0m
    mainloop.lua:511:36: accessing undefined variable [0m[1mmenu_clock[0m
    mainloop.lua:512:9: setting non-standard global variable [0m[1mcur_img[0m
    mainloop.lua:512:19: accessing undefined variable [0m[1mIMG_char_sel_cursors[0m
    mainloop.lua:515:9: setting non-standard global variable [0m[1mcur_img[0m
    mainloop.lua:515:19: accessing undefined variable [0m[1mIMG_char_sel_cursors[0m
    mainloop.lua:516:9: setting non-standard global variable [0m[1mcur_img_left[0m
    mainloop.lua:516:24: accessing undefined variable [0m[1mIMG_char_sel_cursor_halves[0m
    mainloop.lua:517:9: setting non-standard global variable [0m[1mcur_img_right[0m
    mainloop.lua:517:25: accessing undefined variable [0m[1mIMG_char_sel_cursor_halves[0m
    mainloop.lua:518:38: accessing undefined variable [0m[1mcur_img[0m
    mainloop.lua:519:31: accessing undefined variable [0m[1mbutton_height[0m
    mainloop.lua:520:9: accessing undefined variable [0m[1mmenu_drawq[0m
    mainloop.lua:520:20: accessing undefined variable [0m[1mcur_img[0m
    mainloop.lua:520:29: accessing undefined variable [0m[1mcur_img_left[0m
    mainloop.lua:520:43: accessing undefined variable [0m[1mrender_x[0m
    mainloop.lua:520:61: accessing undefined variable [0m[1mrender_y[0m
    mainloop.lua:521:121: line is too long (147 > 120)
    mainloop.lua:521:9: accessing undefined variable [0m[1mmenu_drawq[0m
    mainloop.lua:521:20: accessing undefined variable [0m[1mcur_img[0m
    mainloop.lua:521:29: accessing undefined variable [0m[1mcur_img_right[0m
    mainloop.lua:521:44: accessing undefined variable [0m[1mrender_x[0m
    mainloop.lua:521:53: accessing undefined variable [0m[1mbutton_width[0m
    mainloop.lua:521:100: accessing undefined variable [0m[1mrender_y[0m
    mainloop.lua:524:121: line is too long (138 > 120)
    mainloop.lua:524:8: accessing undefined variable [0m[1mmy_state[0m
    mainloop.lua:524:21: accessing undefined variable [0m[1mmy_state[0m
    mainloop.lua:524:42: accessing undefined variable [0m[1mmy_state[0m
    mainloop.lua:524:68: accessing undefined variable [0m[1mmy_state[0m
    mainloop.lua:524:87: accessing undefined variable [0m[1mcharacter_display_names_to_original_names[0m
    mainloop.lua:526:10: accessing undefined variable [0m[1mmy_state[0m
    mainloop.lua:527:24: accessing undefined variable [0m[1mmenu_clock[0m
    mainloop.lua:535:36: accessing undefined variable [0m[1mmenu_clock[0m
    mainloop.lua:536:9: setting non-standard global variable [0m[1mcur_img[0m
    mainloop.lua:536:19: accessing undefined variable [0m[1mIMG_char_sel_cursors[0m
    mainloop.lua:539:9: setting non-standard global variable [0m[1mcur_img[0m
    mainloop.lua:539:19: accessing undefined variable [0m[1mIMG_char_sel_cursors[0m
    mainloop.lua:540:9: setting non-standard global variable [0m[1mcur_img_left[0m
    mainloop.lua:540:24: accessing undefined variable [0m[1mIMG_char_sel_cursor_halves[0m
    mainloop.lua:541:9: setting non-standard global variable [0m[1mcur_img_right[0m
    mainloop.lua:541:25: accessing undefined variable [0m[1mIMG_char_sel_cursor_halves[0m
    mainloop.lua:542:38: accessing undefined variable [0m[1mcur_img[0m
    mainloop.lua:543:31: accessing undefined variable [0m[1mbutton_height[0m
    mainloop.lua:544:9: accessing undefined variable [0m[1mmenu_drawq[0m
    mainloop.lua:544:20: accessing undefined variable [0m[1mcur_img[0m
    mainloop.lua:544:29: accessing undefined variable [0m[1mcur_img_left[0m
    mainloop.lua:544:43: accessing undefined variable [0m[1mrender_x[0m
    mainloop.lua:544:61: accessing undefined variable [0m[1mrender_y[0m
    mainloop.lua:545:121: line is too long (147 > 120)
    mainloop.lua:545:9: accessing undefined variable [0m[1mmenu_drawq[0m
    mainloop.lua:545:20: accessing undefined variable [0m[1mcur_img[0m
    mainloop.lua:545:29: accessing undefined variable [0m[1mcur_img_right[0m
    mainloop.lua:545:44: accessing undefined variable [0m[1mrender_x[0m
    mainloop.lua:545:53: accessing undefined variable [0m[1mbutton_width[0m
    mainloop.lua:545:100: accessing undefined variable [0m[1mrender_y[0m
    mainloop.lua:548:5: accessing undefined variable [0m[1mgprint[0m
    mainloop.lua:548:18: accessing undefined variable [0m[1mrender_x[0m
    mainloop.lua:548:30: accessing undefined variable [0m[1mrender_y[0m
    mainloop.lua:551:3: setting non-standard global variable [0m[1mmenu_clock[0m
    mainloop.lua:553:5: setting non-standard global variable [0m[1mmenu_clock[0m
    mainloop.lua:553:18: accessing undefined variable [0m[1mmenu_clock[0m
    mainloop.lua:554:8: accessing undefined variable [0m[1mcharacter_select_mode[0m
    mainloop.lua:555:27: accessing undefined variable [0m[1mthis_frame_messages[0m
    mainloop.lua:557:11: accessing undefined variable [0m[1mupdate_win_counts[0m
    mainloop.lua:564:15: setting non-standard global variable [0m[1mmy_state[0m
    mainloop.lua:571:11: setting non-standard global variable [0m[1mmatch_type[0m
    mainloop.lua:572:11: setting non-standard global variable [0m[1mmatch_type_message[0m
    mainloop.lua:574:11: setting non-standard global variable [0m[1mmatch_type[0m
    mainloop.lua:575:11: setting non-standard global variable [0m[1mmatch_type_message[0m
    mainloop.lua:577:13: setting non-standard global variable [0m[1mmatch_type_message[0m
    mainloop.lua:577:34: accessing undefined variable [0m[1mmatch_type_message[0m
    mainloop.lua:581:11: setting non-standard global variable [0m[1mmy_win_count[0m
    mainloop.lua:582:11: setting non-standard global variable [0m[1mop_win_count[0m
    mainloop.lua:583:11: accessing undefined variable [0m[1mwrite_char_sel_settings_to_file[0m
    mainloop.lua:586:31: accessing undefined variable [0m[1mreplay_of_match_so_far[0m
    mainloop.lua:587:27: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:589:27: accessing undefined variable [0m[1mP2[0m
    mainloop.lua:590:121: line is too long (122 > 120)
    mainloop.lua:590:11: setting non-standard global variable [0m[1mP1[0m
    mainloop.lua:590:16: accessing undefined variable [0m[1mStack[0m
    mainloop.lua:591:121: line is too long (128 > 120)
    mainloop.lua:591:11: setting non-standard global variable [0m[1mP2[0m
    mainloop.lua:591:16: accessing undefined variable [0m[1mStack[0m
    mainloop.lua:593:13: mutating non-standard global variable [0m[1mP1[0m
    mainloop.lua:594:13: mutating non-standard global variable [0m[1mP1[0m
    mainloop.lua:596:11: mutating non-standard global variable [0m[1mP2[0m
    mainloop.lua:597:11: mutating non-standard global variable [0m[1mP2[0m
    mainloop.lua:598:11: mutating non-standard global variable [0m[1mP1[0m
    mainloop.lua:598:31: accessing undefined variable [0m[1mP2[0m
    mainloop.lua:599:11: mutating non-standard global variable [0m[1mP2[0m
    mainloop.lua:599:31: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:600:11: mutating non-standard global variable [0m[1mP2[0m
    mainloop.lua:601:11: mutating non-standard global variable [0m[1mP2[0m
    mainloop.lua:602:11: mutating non-standard global variable [0m[1mreplay[0m
    mainloop.lua:603:32: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:603:50: accessing undefined variable [0m[1mP2[0m
    mainloop.lua:604:31: accessing undefined variable [0m[1mmy_name[0m
    mainloop.lua:604:48: accessing undefined variable [0m[1mop_name[0m
    mainloop.lua:605:31: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:605:52: accessing undefined variable [0m[1mP2[0m
    mainloop.lua:607:39: accessing undefined variable [0m[1mreplay_of_match_so_far[0m
    mainloop.lua:608:13: mutating non-standard global variable [0m[1mreplay[0m
    mainloop.lua:608:25: accessing undefined variable [0m[1mreplay_of_match_so_far[0m
    mainloop.lua:609:13: mutating non-standard global variable [0m[1mP1[0m
    mainloop.lua:609:31: accessing undefined variable [0m[1mreplay_of_match_so_far[0m
    mainloop.lua:610:13: mutating non-standard global variable [0m[1mP1[0m
    mainloop.lua:610:31: accessing undefined variable [0m[1mreplay_of_match_so_far[0m
    mainloop.lua:611:13: mutating non-standard global variable [0m[1mP1[0m
    mainloop.lua:611:32: accessing undefined variable [0m[1mreplay_of_match_so_far[0m
    mainloop.lua:612:13: mutating non-standard global variable [0m[1mP2[0m
    mainloop.lua:612:31: accessing undefined variable [0m[1mreplay_of_match_so_far[0m
    mainloop.lua:613:13: mutating non-standard global variable [0m[1mP2[0m
    mainloop.lua:613:31: accessing undefined variable [0m[1mreplay_of_match_so_far[0m
    mainloop.lua:614:13: mutating non-standard global variable [0m[1mP2[0m
    mainloop.lua:614:32: accessing undefined variable [0m[1mreplay_of_match_so_far[0m
    mainloop.lua:615:16: accessing undefined variable [0m[1mreplay[0m
    mainloop.lua:616:15: setting non-standard global variable [0m[1mmatch_type[0m
    mainloop.lua:617:15: setting non-standard global variable [0m[1mmatch_type_message[0m
    mainloop.lua:618:17: line contains trailing whitespace
    mainloop.lua:619:15: setting non-standard global variable [0m[1mmatch_type[0m
    mainloop.lua:621:13: setting non-standard global variable [0m[1mreplay_of_match_so_far[0m
    mainloop.lua:622:13: mutating non-standard global variable [0m[1mP1[0m
    mainloop.lua:623:13: mutating non-standard global variable [0m[1mP2[0m
    mainloop.lua:626:15: accessing undefined variable [0m[1mask_for_gpanels[0m
    mainloop.lua:627:15: accessing undefined variable [0m[1mask_for_panels[0m
    mainloop.lua:629:11: setting non-standard global variable [0m[1mto_print[0m
    mainloop.lua:629:56: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:629:90: accessing undefined variable [0m[1mP2[0m
    mainloop.lua:630:14: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:630:32: accessing undefined variable [0m[1mP2[0m
    mainloop.lua:631:13: setting non-standard global variable [0m[1mto_print[0m
    mainloop.lua:633:15: unused loop variable [0m[1mi[0m
    mainloop.lua:634:13: accessing undefined variable [0m[1mgprint[0m
    mainloop.lua:634:20: accessing undefined variable [0m[1mto_print[0m
    mainloop.lua:635:13: accessing undefined variable [0m[1mdo_messages[0m
    mainloop.lua:639:17: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:639:42: accessing undefined variable [0m[1mP2[0m
    mainloop.lua:640:16: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:640:42: accessing undefined variable [0m[1mP2[0m
    mainloop.lua:644:41: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:645:41: accessing undefined variable [0m[1mP2[0m
    mainloop.lua:646:42: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:647:42: accessing undefined variable [0m[1mP2[0m
    mainloop.lua:648:13: accessing undefined variable [0m[1mgprint[0m
    mainloop.lua:648:20: accessing undefined variable [0m[1mto_print[0m
    mainloop.lua:649:13: accessing undefined variable [0m[1mdo_messages[0m
    mainloop.lua:652:62: line contains trailing whitespace
    mainloop.lua:653:121: line is too long (167 > 120)
    mainloop.lua:655:78: accessing undefined variable [0m[1mreplay_of_match_so_far[0m
    mainloop.lua:656:61: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:657:61: accessing undefined variable [0m[1mP2[0m
    mainloop.lua:658:62: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:659:62: accessing undefined variable [0m[1mP2[0m
    mainloop.lua:663:11: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:664:11: accessing undefined variable [0m[1mP2[0m
    mainloop.lua:669:8: accessing undefined variable [0m[1mcurrent_server_supports_ranking[0m
    mainloop.lua:675:1: line contains only whitespace
    mainloop.lua:677:13: accessing undefined variable [0m[1mX[0m
    mainloop.lua:678:15: accessing undefined variable [0m[1mY[0m
    mainloop.lua:679:29: accessing undefined variable [0m[1mcharacter_display_names[0m
    mainloop.lua:684:8: accessing undefined variable [0m[1mcurrent_server_supports_ranking[0m
    mainloop.lua:685:10: accessing undefined variable [0m[1mglobal_current_room_ratings[0m
    mainloop.lua:685:38: accessing undefined variable [0m[1mmy_player_number[0m
    mainloop.lua:686:38: accessing undefined variable [0m[1mglobal_current_room_ratings[0m
    mainloop.lua:686:66: accessing undefined variable [0m[1mmy_player_number[0m
    mainloop.lua:688:37: accessing undefined variable [0m[1mglobal_current_room_ratings[0m
    mainloop.lua:688:65: accessing undefined variable [0m[1mmy_player_number[0m
    mainloop.lua:690:10: accessing undefined variable [0m[1mglobal_current_room_ratings[0m
    mainloop.lua:690:38: accessing undefined variable [0m[1mop_player_number[0m
    mainloop.lua:691:38: accessing undefined variable [0m[1mglobal_current_room_ratings[0m
    mainloop.lua:691:66: accessing undefined variable [0m[1mop_player_number[0m
    mainloop.lua:693:37: accessing undefined variable [0m[1mglobal_current_room_ratings[0m
    mainloop.lua:693:65: accessing undefined variable [0m[1mop_player_number[0m
    mainloop.lua:698:20: accessing undefined variable [0m[1mmy_name[0m
    mainloop.lua:699:8: accessing undefined variable [0m[1mcurrent_server_supports_ranking[0m
    mainloop.lua:700:61: accessing undefined variable [0m[1mglobal_current_room_ratings[0m
    mainloop.lua:700:89: accessing undefined variable [0m[1mmy_player_number[0m
    mainloop.lua:702:8: accessing undefined variable [0m[1mcharacter_select_mode[0m
    mainloop.lua:702:48: accessing undefined variable [0m[1mcharacter_select_mode[0m
    mainloop.lua:703:34: accessing undefined variable [0m[1mmy_win_count[0m
    mainloop.lua:705:8: accessing undefined variable [0m[1mcurrent_server_supports_ranking[0m
    mainloop.lua:705:43: accessing undefined variable [0m[1mmy_win_count[0m
    mainloop.lua:705:58: accessing undefined variable [0m[1mop_win_count[0m
    mainloop.lua:708:8: accessing undefined variable [0m[1mmy_win_count[0m
    mainloop.lua:708:23: accessing undefined variable [0m[1mop_win_count[0m
    mainloop.lua:709:41: accessing undefined variable [0m[1mround[0m
    mainloop.lua:709:47: accessing undefined variable [0m[1mmy_win_count[0m
    mainloop.lua:709:61: accessing undefined variable [0m[1mop_win_count[0m
    mainloop.lua:709:74: accessing undefined variable [0m[1mmy_win_count[0m
    mainloop.lua:711:8: accessing undefined variable [0m[1mcurrent_server_supports_ranking[0m
    mainloop.lua:713:11: accessing undefined variable [0m[1mmy_expected_win_ratio[0m
    mainloop.lua:715:121: line is too long (122 > 120)
    mainloop.lua:715:32: accessing undefined variable [0m[1mcharacter_display_names[0m
    mainloop.lua:715:56: accessing undefined variable [0m[1mmy_state[0m
    mainloop.lua:715:99: accessing undefined variable [0m[1mmy_state[0m
    mainloop.lua:717:21: accessing undefined variable [0m[1mop_name[0m
    mainloop.lua:720:22: accessing undefined variable [0m[1mop_name[0m
    mainloop.lua:721:10: accessing undefined variable [0m[1mcurrent_server_supports_ranking[0m
    mainloop.lua:722:63: accessing undefined variable [0m[1mglobal_current_room_ratings[0m
    mainloop.lua:722:91: accessing undefined variable [0m[1mop_player_number[0m
    mainloop.lua:724:34: accessing undefined variable [0m[1mop_win_count[0m
    mainloop.lua:724:46: line contains trailing whitespace
    mainloop.lua:725:10: accessing undefined variable [0m[1mcurrent_server_supports_ranking[0m
    mainloop.lua:725:45: accessing undefined variable [0m[1mmy_win_count[0m
    mainloop.lua:725:60: accessing undefined variable [0m[1mop_win_count[0m
    mainloop.lua:728:10: accessing undefined variable [0m[1mmy_win_count[0m
    mainloop.lua:728:25: accessing undefined variable [0m[1mop_win_count[0m
    mainloop.lua:729:43: accessing undefined variable [0m[1mround[0m
    mainloop.lua:729:49: accessing undefined variable [0m[1mop_win_count[0m
    mainloop.lua:729:63: accessing undefined variable [0m[1mop_win_count[0m
    mainloop.lua:729:76: accessing undefined variable [0m[1mmy_win_count[0m
    mainloop.lua:731:10: accessing undefined variable [0m[1mcurrent_server_supports_ranking[0m
    mainloop.lua:733:13: accessing undefined variable [0m[1mop_expected_win_ratio[0m
    mainloop.lua:735:121: line is too long (124 > 120)
    mainloop.lua:735:34: accessing undefined variable [0m[1mcharacter_display_names[0m
    mainloop.lua:738:5: accessing undefined variable [0m[1mgprint[0m
    mainloop.lua:739:8: accessing undefined variable [0m[1mcharacter_select_mode[0m
    mainloop.lua:740:14: accessing undefined variable [0m[1mmy_state[0m
    mainloop.lua:741:9: setting non-standard global variable [0m[1mmatch_type_message[0m
    mainloop.lua:743:7: accessing undefined variable [0m[1mgprint[0m
    mainloop.lua:743:14: accessing undefined variable [0m[1mmatch_type[0m
    mainloop.lua:744:7: accessing undefined variable [0m[1mgprint[0m
    mainloop.lua:744:14: accessing undefined variable [0m[1mmatch_type_message[0m
    mainloop.lua:754:13: mutating non-standard global variable [0m[1mconfig[0m
    mainloop.lua:754:28: accessing undefined variable [0m[1mbound[0m
    mainloop.lua:754:37: accessing undefined variable [0m[1mconfig[0m
    mainloop.lua:759:13: mutating non-standard global variable [0m[1mconfig[0m
    mainloop.lua:759:28: accessing undefined variable [0m[1mbound[0m
    mainloop.lua:759:37: accessing undefined variable [0m[1mconfig[0m
    mainloop.lua:766:16: accessing undefined variable [0m[1mcharacter_select_mode[0m
    mainloop.lua:772:13: mutating non-standard global variable [0m[1mconfig[0m
    mainloop.lua:772:32: accessing undefined variable [0m[1muniformly[0m
    mainloop.lua:772:42: accessing undefined variable [0m[1mcharacters[0m
    mainloop.lua:774:13: mutating non-standard global variable [0m[1mconfig[0m
    mainloop.lua:774:33: accessing undefined variable [0m[1mconfig[0m
    mainloop.lua:776:13: mutating non-standard global variable [0m[1mconfig[0m
    mainloop.lua:779:13: setting non-standard global variable [0m[1mcursor[0m
    mainloop.lua:779:22: accessing undefined variable [0m[1mshallowcpy[0m
    mainloop.lua:783:16: accessing undefined variable [0m[1mcharacter_select_mode[0m
    mainloop.lua:790:11: setting non-standard global variable [0m[1mcursor[0m
    mainloop.lua:790:20: accessing undefined variable [0m[1mshallowcpy[0m
    mainloop.lua:792:26: accessing undefined variable [0m[1mcursor[0m
    mainloop.lua:792:37: accessing undefined variable [0m[1mcursor[0m
    mainloop.lua:793:9: setting non-standard global variable [0m[1mmy_state[0m
    mainloop.lua:793:31: accessing undefined variable [0m[1mconfig[0m
    mainloop.lua:793:55: accessing undefined variable [0m[1mconfig[0m
    mainloop.lua:793:95: accessing undefined variable [0m[1mconfig[0m
    mainloop.lua:795:121: line is too long (125 > 120)
    mainloop.lua:795:12: accessing undefined variable [0m[1mcharacter_select_mode[0m
    mainloop.lua:795:57: accessing undefined variable [0m[1mcontent_equal[0m
    mainloop.lua:795:71: accessing undefined variable [0m[1mmy_state[0m
    mainloop.lua:796:11: accessing undefined variable [0m[1mjson_send[0m
    mainloop.lua:796:33: accessing undefined variable [0m[1mmy_state[0m
    mainloop.lua:798:22: accessing undefined variable [0m[1mmy_state[0m
    mainloop.lua:805:8: accessing undefined variable [0m[1mmy_state[0m
    mainloop.lua:805:27: accessing undefined variable [0m[1mcharacter_select_mode[0m
    mainloop.lua:806:7: setting non-standard global variable [0m[1mP1[0m
    mainloop.lua:806:12: accessing undefined variable [0m[1mStack[0m
    mainloop.lua:806:27: accessing undefined variable [0m[1mmy_state[0m
    mainloop.lua:806:43: accessing undefined variable [0m[1mmy_state[0m
    mainloop.lua:807:7: mutating non-standard global variable [0m[1mP1[0m
    mainloop.lua:807:27: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:808:7: accessing undefined variable [0m[1mmake_local_panels[0m
    mainloop.lua:808:25: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:809:7: accessing undefined variable [0m[1mmake_local_gpanels[0m
    mainloop.lua:809:26: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:810:7: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:813:8: accessing undefined variable [0m[1mcharacter_select_mode[0m
    mainloop.lua:813:49: line contains trailing whitespace
    mainloop.lua:814:7: accessing undefined variable [0m[1mdo_messages[0m
    mainloop.lua:820:9: variable [0m[1mactive_name[0m is never accessed
    mainloop.lua:825:13: accessing undefined variable [0m[1mK[0m
    mainloop.lua:826:3: setting non-standard global variable [0m[1mmy_player_number[0m
    mainloop.lua:827:3: setting non-standard global variable [0m[1mop_player_number[0m
    mainloop.lua:828:114: line contains trailing whitespace
    mainloop.lua:831:3: accessing undefined variable [0m[1mlove[0m
    mainloop.lua:832:3: setting non-standard global variable [0m[1mmatch_type[0m
    mainloop.lua:833:3: setting non-standard global variable [0m[1mmatch_type_message[0m
    mainloop.lua:835:3: accessing undefined variable [0m[1mread_user_id_file[0m
    mainloop.lua:836:10: accessing undefined variable [0m[1mmy_user_id[0m
    mainloop.lua:837:5: setting non-standard global variable [0m[1mmy_user_id[0m
    mainloop.lua:839:3: accessing undefined variable [0m[1mjson_send[0m
    mainloop.lua:839:42: accessing undefined variable [0m[1mmy_user_id[0m
    mainloop.lua:839:54: line contains trailing whitespace
    mainloop.lua:842:9: variable [0m[1mlogin_denied[0m is never accessed
    mainloop.lua:847:10: accessing undefined variable [0m[1mconnection_up_time[0m
    mainloop.lua:848:9: accessing undefined variable [0m[1mgprint[0m
    mainloop.lua:849:29: accessing undefined variable [0m[1mthis_frame_messages[0m
    mainloop.lua:851:15: setting non-standard global variable [0m[1mcurrent_server_supports_ranking[0m
    mainloop.lua:852:15: setting non-standard global variable [0m[1mlogged_in[0m
    mainloop.lua:854:17: setting non-standard global variable [0m[1mmy_user_id[0m
    mainloop.lua:856:17: accessing undefined variable [0m[1mwrite_user_id_file[0m
    mainloop.lua:857:63: accessing undefined variable [0m[1mmy_name[0m
    mainloop.lua:859:121: line is too long (156 > 120)
    mainloop.lua:862:58: accessing undefined variable [0m[1mmy_name[0m
    mainloop.lua:865:17: setting non-standard global variable [0m[1mcurrent_server_supports_ranking[0m
    mainloop.lua:868:121: line is too long (188 > 120)
    mainloop.lua:869:17: value assigned to variable [0m[1mlogin_status_message_duration[0m is unused
    mainloop.lua:870:121: line is too long (135 > 120)
    mainloop.lua:870:112: accessing undefined variable [0m[1mjson[0m
    mainloop.lua:873:12: accessing undefined variable [0m[1mconnection_up_time[0m
    mainloop.lua:873:44: accessing undefined variable [0m[1mcurrent_server_supports_ranking[0m
    mainloop.lua:874:121: line is too long (153 > 120)
    mainloop.lua:878:25: accessing undefined variable [0m[1mthis_frame_messages[0m
    mainloop.lua:880:121: line is too long (288 > 120)
    mainloop.lua:885:9: setting non-standard global variable [0m[1mglobal_initialize_room_msg[0m
    mainloop.lua:886:9: setting non-standard global variable [0m[1mcharacter_select_mode[0m
    mainloop.lua:906:9: setting non-standard global variable [0m[1mleaderboard_report[0m
    mainloop.lua:907:13: shadowing definition of variable [0m[1mk[0m on line 825
    mainloop.lua:907:27: accessing undefined variable [0m[1mleaderboard_report[0m
    mainloop.lua:912:9: setting non-standard global variable [0m[1mleaderboard_first_idx_to_show[0m
    mainloop.lua:913:9: setting non-standard global variable [0m[1mleaderboard_last_idx_to_show[0m
    mainloop.lua:913:49: accessing undefined variable [0m[1mleaderboard_first_idx_to_show[0m
    mainloop.lua:913:85: accessing undefined variable [0m[1mleaderboard_report[0m
    mainloop.lua:914:121: line is too long (143 > 120)
    mainloop.lua:914:30: accessing undefined variable [0m[1mbuild_viewable_leaderboard_string[0m
    mainloop.lua:914:64: accessing undefined variable [0m[1mleaderboard_report[0m
    mainloop.lua:914:84: accessing undefined variable [0m[1mleaderboard_first_idx_to_show[0m
    mainloop.lua:914:115: accessing undefined variable [0m[1mleaderboard_last_idx_to_show[0m
    mainloop.lua:921:15: accessing undefined variable [0m[1mconfig[0m
    mainloop.lua:925:121: line is too long (147 > 120)
    mainloop.lua:953:121: line is too long (128 > 120)
    mainloop.lua:955:119: trailing whitespace in a comment
    mainloop.lua:962:5: accessing undefined variable [0m[1mgprint[0m
    mainloop.lua:963:5: accessing undefined variable [0m[1mgprint[0m
    mainloop.lua:964:5: accessing undefined variable [0m[1mgprint[0m
    mainloop.lua:966:7: accessing undefined variable [0m[1mgprint[0m
    mainloop.lua:968:1: line contains only whitespace
    mainloop.lua:972:12: accessing undefined variable [0m[1mleaderboard_first_idx_to_show[0m
    mainloop.lua:973:11: setting non-standard global variable [0m[1mleaderboard_first_idx_to_show[0m
    mainloop.lua:973:43: accessing undefined variable [0m[1mleaderboard_first_idx_to_show[0m
    mainloop.lua:974:11: setting non-standard global variable [0m[1mleaderboard_last_idx_to_show[0m
    mainloop.lua:974:42: accessing undefined variable [0m[1mleaderboard_last_idx_to_show[0m
    mainloop.lua:974:74: line contains trailing whitespace
    mainloop.lua:975:121: line is too long (145 > 120)
    mainloop.lua:975:32: accessing undefined variable [0m[1mbuild_viewable_leaderboard_string[0m
    mainloop.lua:975:66: accessing undefined variable [0m[1mleaderboard_report[0m
    mainloop.lua:975:86: accessing undefined variable [0m[1mleaderboard_first_idx_to_show[0m
    mainloop.lua:975:117: accessing undefined variable [0m[1mleaderboard_last_idx_to_show[0m
    mainloop.lua:978:22: accessing undefined variable [0m[1mwrap[0m
    mainloop.lua:982:12: accessing undefined variable [0m[1mleaderboard_last_idx_to_show[0m
    mainloop.lua:982:44: accessing undefined variable [0m[1mleaderboard_report[0m
    mainloop.lua:983:11: setting non-standard global variable [0m[1mleaderboard_first_idx_to_show[0m
    mainloop.lua:983:43: accessing undefined variable [0m[1mleaderboard_first_idx_to_show[0m
    mainloop.lua:984:11: setting non-standard global variable [0m[1mleaderboard_last_idx_to_show[0m
    mainloop.lua:984:42: accessing undefined variable [0m[1mleaderboard_last_idx_to_show[0m
    mainloop.lua:985:121: line is too long (145 > 120)
    mainloop.lua:985:32: accessing undefined variable [0m[1mbuild_viewable_leaderboard_string[0m
    mainloop.lua:985:66: accessing undefined variable [0m[1mleaderboard_report[0m
    mainloop.lua:985:86: accessing undefined variable [0m[1mleaderboard_first_idx_to_show[0m
    mainloop.lua:985:117: accessing undefined variable [0m[1mleaderboard_last_idx_to_show[0m
    mainloop.lua:988:22: accessing undefined variable [0m[1mwrap[0m
    mainloop.lua:991:7: setting non-standard global variable [0m[1mspectator_list[0m
    mainloop.lua:992:7: setting non-standard global variable [0m[1mspectators_string[0m
    mainloop.lua:998:11: accessing undefined variable [0m[1mjson_send[0m
    mainloop.lua:1003:9: setting non-standard global variable [0m[1mmy_name[0m
    mainloop.lua:1003:19: accessing undefined variable [0m[1mconfig[0m
    mainloop.lua:1004:9: setting non-standard global variable [0m[1mop_name[0m
    mainloop.lua:1006:9: accessing undefined variable [0m[1mrequest_game[0m
    mainloop.lua:1008:9: setting non-standard global variable [0m[1mmy_name[0m
    mainloop.lua:1009:9: setting non-standard global variable [0m[1mop_name[0m
    mainloop.lua:1011:9: setting non-standard global variable [0m[1mroom_number_last_spectated[0m
    mainloop.lua:1012:9: accessing undefined variable [0m[1mrequest_spectate[0m
    mainloop.lua:1025:121: line is too long (129 > 120)
    mainloop.lua:1028:5: accessing undefined variable [0m[1mdo_messages[0m
    mainloop.lua:1032:10: setting non-standard global variable [0m[1mupdate_win_counts[0m
    mainloop.lua:1033:7: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:1033:14: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:1034:5: setting non-standard global variable [0m[1mmy_win_count[0m
    mainloop.lua:1035:5: setting non-standard global variable [0m[1mop_win_count[0m
    mainloop.lua:1036:10: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:1037:5: setting non-standard global variable [0m[1mmy_win_count[0m
    mainloop.lua:1038:5: setting non-standard global variable [0m[1mop_win_count[0m
    mainloop.lua:1042:10: setting non-standard global variable [0m[1mspectator_list_string[0m
    mainloop.lua:1056:10: setting non-standard global variable [0m[1mbuild_viewable_leaderboard_string[0m
    mainloop.lua:1057:3: setting non-standard global variable [0m[1mstr[0m
    mainloop.lua:1062:7: setting non-standard global variable [0m[1mstr[0m
    mainloop.lua:1062:13: accessing undefined variable [0m[1mstr[0m
    mainloop.lua:1064:7: setting non-standard global variable [0m[1mstr[0m
    mainloop.lua:1064:13: accessing undefined variable [0m[1mstr[0m
    mainloop.lua:1066:5: setting non-standard global variable [0m[1mstr[0m
    mainloop.lua:1066:11: accessing undefined variable [0m[1mstr[0m
    mainloop.lua:1068:7: setting non-standard global variable [0m[1mstr[0m
    mainloop.lua:1068:13: accessing undefined variable [0m[1mstr[0m
    mainloop.lua:1071:10: accessing undefined variable [0m[1mstr[0m
    mainloop.lua:1075:10: accessing undefined variable [0m[1mconfig[0m
    mainloop.lua:1077:10: setting non-standard global variable [0m[1mmy_name[0m
    mainloop.lua:1077:20: accessing undefined variable [0m[1mconfig[0m
    mainloop.lua:1079:3: setting non-standard global variable [0m[1mP1[0m
    mainloop.lua:1079:7: setting non-standard global variable [0m[1mP1_level[0m
    mainloop.lua:1079:17: setting non-standard global variable [0m[1mP2_level[0m
    mainloop.lua:1079:27: setting non-standard global variable [0m[1mgot_opponent[0m
    mainloop.lua:1079:40: right side of assignment has less values than left side expects
    mainloop.lua:1080:3: setting non-standard global variable [0m[1mP2[0m
    mainloop.lua:1081:3: accessing undefined variable [0m[1mgprint[0m
    mainloop.lua:1083:3: accessing undefined variable [0m[1mnetwork_init[0m
    mainloop.lua:1084:9: unused variable [0m[1mtimeout_counter[0m
    mainloop.lua:1085:13: accessing undefined variable [0m[1mconnection_is_ready[0m
    mainloop.lua:1086:5: accessing undefined variable [0m[1mgprint[0m
    mainloop.lua:1088:5: accessing undefined variable [0m[1mdo_messages[0m
    mainloop.lua:1090:3: setting non-standard global variable [0m[1mconnected_server_ip[0m
    mainloop.lua:1091:3: setting non-standard global variable [0m[1mlogged_in[0m
    mainloop.lua:1093:3: unreachable code
    mainloop.lua:1093:19: value assigned to variable [0m[1mto_print[0m is unused
    mainloop.lua:1093:47: accessing undefined variable [0m[1mP2[0m
    mainloop.lua:1094:13: accessing undefined variable [0m[1mK[0m
    mainloop.lua:1095:9: accessing undefined variable [0m[1mgot_opponent[0m
    mainloop.lua:1096:5: accessing undefined variable [0m[1mgprint[0m
    mainloop.lua:1098:5: accessing undefined variable [0m[1mdo_messages[0m
    mainloop.lua:1100:9: accessing undefined variable [0m[1mP1_level[0m
    mainloop.lua:1100:28: accessing undefined variable [0m[1mP2_level[0m
    mainloop.lua:1101:17: accessing undefined variable [0m[1mP1_level[0m
    mainloop.lua:1102:34: accessing undefined variable [0m[1mP2_level[0m
    mainloop.lua:1103:5: accessing undefined variable [0m[1mgprint[0m
    mainloop.lua:1105:5: accessing undefined variable [0m[1mdo_messages[0m
    mainloop.lua:1106:8: accessing undefined variable [0m[1mP1_level[0m
    mainloop.lua:1106:17: empty if branch
    mainloop.lua:1108:7: setting non-standard global variable [0m[1mP1_level[0m
    mainloop.lua:1109:7: accessing undefined variable [0m[1mnet_send[0m
    mainloop.lua:1111:18: accessing undefined variable [0m[1mbound[0m
    mainloop.lua:1113:18: accessing undefined variable [0m[1mbound[0m
    mainloop.lua:1116:3: setting non-standard global variable [0m[1mP1[0m
    mainloop.lua:1116:8: accessing undefined variable [0m[1mStack[0m
    mainloop.lua:1116:23: accessing undefined variable [0m[1mP1_level[0m
    mainloop.lua:1117:3: setting non-standard global variable [0m[1mP2[0m
    mainloop.lua:1117:8: accessing undefined variable [0m[1mStack[0m
    mainloop.lua:1117:23: accessing undefined variable [0m[1mP2_level[0m
    mainloop.lua:1119:5: mutating non-standard global variable [0m[1mP1[0m
    mainloop.lua:1119:23: accessing undefined variable [0m[1mfake_P1[0m
    mainloop.lua:1120:5: mutating non-standard global variable [0m[1mP1[0m
    mainloop.lua:1120:24: accessing undefined variable [0m[1mfake_P1[0m
    mainloop.lua:1122:3: mutating non-standard global variable [0m[1mP2[0m
    mainloop.lua:1123:3: mutating non-standard global variable [0m[1mP2[0m
    mainloop.lua:1124:3: mutating non-standard global variable [0m[1mP1[0m
    mainloop.lua:1124:23: accessing undefined variable [0m[1mP2[0m
    mainloop.lua:1125:3: mutating non-standard global variable [0m[1mP2[0m
    mainloop.lua:1125:23: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:1126:3: mutating non-standard global variable [0m[1mP2[0m
    mainloop.lua:1127:3: mutating non-standard global variable [0m[1mP2[0m
    mainloop.lua:1128:3: mutating non-standard global variable [0m[1mreplay[0m
    mainloop.lua:1129:24: accessing undefined variable [0m[1mP1_level[0m
    mainloop.lua:1129:42: accessing undefined variable [0m[1mP2_level[0m
    mainloop.lua:1130:37: accessing undefined variable [0m[1mmy_name[0m
    mainloop.lua:1130:54: accessing undefined variable [0m[1mop_name[0m
    mainloop.lua:1131:23: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:1131:45: accessing undefined variable [0m[1mP2[0m
    mainloop.lua:1132:3: accessing undefined variable [0m[1mask_for_gpanels[0m
    mainloop.lua:1133:3: accessing undefined variable [0m[1mask_for_panels[0m
    mainloop.lua:1135:62: accessing undefined variable [0m[1mP2_level[0m
    mainloop.lua:1137:57: accessing undefined variable [0m[1mP2_level[0m
    mainloop.lua:1139:7: unused loop variable [0m[1mi[0m
    mainloop.lua:1140:5: accessing undefined variable [0m[1mgprint[0m
    mainloop.lua:1141:5: accessing undefined variable [0m[1mdo_messages[0m
    mainloop.lua:1144:9: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:1144:34: accessing undefined variable [0m[1mP2[0m
    mainloop.lua:1145:8: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:1145:34: accessing undefined variable [0m[1mP2[0m
    mainloop.lua:1146:5: accessing undefined variable [0m[1mgprint[0m
    mainloop.lua:1147:5: accessing undefined variable [0m[1mdo_messages[0m
    mainloop.lua:1150:3: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:1151:3: accessing undefined variable [0m[1mP2[0m
    mainloop.lua:1157:9: unused variable [0m[1mk[0m
    mainloop.lua:1157:13: accessing undefined variable [0m[1mK[0m
    mainloop.lua:1159:3: setting non-standard global variable [0m[1mconsuming_timesteps[0m
    mainloop.lua:1161:17: accessing undefined variable [0m[1mmy_name[0m
    mainloop.lua:1167:25: accessing undefined variable [0m[1mthis_frame_messages[0m
    mainloop.lua:1169:9: accessing undefined variable [0m[1mwrite_char_sel_settings_to_file[0m
    mainloop.lua:1173:5: accessing undefined variable [0m[1mgprint[0m
    mainloop.lua:1173:12: accessing undefined variable [0m[1mmy_name[0m
    mainloop.lua:1174:5: accessing undefined variable [0m[1mgprint[0m
    mainloop.lua:1174:12: accessing undefined variable [0m[1mop_name[0m
    mainloop.lua:1175:5: accessing undefined variable [0m[1mgprint[0m
    mainloop.lua:1175:22: accessing undefined variable [0m[1mmy_win_count[0m
    mainloop.lua:1176:5: accessing undefined variable [0m[1mgprint[0m
    mainloop.lua:1176:22: accessing undefined variable [0m[1mop_win_count[0m
    mainloop.lua:1177:12: accessing undefined variable [0m[1mconfig[0m
    mainloop.lua:1178:7: accessing undefined variable [0m[1mgprint[0m
    mainloop.lua:1178:14: accessing undefined variable [0m[1mspectators_string[0m
    mainloop.lua:1180:8: accessing undefined variable [0m[1mmatch_type[0m
    mainloop.lua:1181:10: accessing undefined variable [0m[1mglobal_current_room_ratings[0m
    mainloop.lua:1181:38: accessing undefined variable [0m[1mmy_player_number[0m
    mainloop.lua:1181:55: line contains trailing whitespace
    mainloop.lua:1182:11: accessing undefined variable [0m[1mglobal_current_room_ratings[0m
    mainloop.lua:1182:39: accessing undefined variable [0m[1mmy_player_number[0m
    mainloop.lua:1183:9: accessing undefined variable [0m[1mgprint[0m
    mainloop.lua:1183:28: accessing undefined variable [0m[1mglobal_current_room_ratings[0m
    mainloop.lua:1183:56: accessing undefined variable [0m[1mmy_player_number[0m
    mainloop.lua:1185:10: accessing undefined variable [0m[1mglobal_current_room_ratings[0m
    mainloop.lua:1185:38: accessing undefined variable [0m[1mop_player_number[0m
    mainloop.lua:1185:55: line contains trailing whitespace
    mainloop.lua:1186:11: accessing undefined variable [0m[1mglobal_current_room_ratings[0m
    mainloop.lua:1186:39: accessing undefined variable [0m[1mop_player_number[0m
    mainloop.lua:1187:9: accessing undefined variable [0m[1mgprint[0m
    mainloop.lua:1187:28: accessing undefined variable [0m[1mglobal_current_room_ratings[0m
    mainloop.lua:1187:56: accessing undefined variable [0m[1mop_player_number[0m
    mainloop.lua:1190:13: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:1190:20: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:1190:45: accessing undefined variable [0m[1mP2[0m
    mainloop.lua:1190:52: accessing undefined variable [0m[1mP2[0m
    mainloop.lua:1191:7: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:1192:7: accessing undefined variable [0m[1mP2[0m
    mainloop.lua:1194:35: accessing undefined variable [0m[1mthis_frame_keys[0m
    mainloop.lua:1196:9: setting non-standard global variable [0m[1mmy_win_count[0m
    mainloop.lua:1197:9: setting non-standard global variable [0m[1mop_win_count[0m
    mainloop.lua:1198:9: accessing undefined variable [0m[1mjson_send[0m
    mainloop.lua:1201:7: accessing undefined variable [0m[1mdo_messages[0m
    mainloop.lua:1203:1: line contains only whitespace
    mainloop.lua:1204:11: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:1204:21: accessing undefined variable [0m[1mP2[0m
    mainloop.lua:1205:9: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:1205:16: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:1205:36: accessing undefined variable [0m[1mP2[0m
    mainloop.lua:1205:43: accessing undefined variable [0m[1mP2[0m
    mainloop.lua:1206:14: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:1208:11: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:1210:11: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:1210:25: line contains trailing whitespace
    mainloop.lua:1214:7: accessing undefined variable [0m[1mvariable_step[0m
    mainloop.lua:1215:16: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:1217:15: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:1219:13: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:1219:27: line contains trailing whitespace
    mainloop.lua:1224:12: accessing undefined variable [0m[1mP2[0m
    mainloop.lua:1225:7: accessing undefined variable [0m[1mP2[0m
    mainloop.lua:1228:8: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:1228:25: accessing undefined variable [0m[1mP2[0m
    mainloop.lua:1228:42: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:1228:54: accessing undefined variable [0m[1mP2[0m
    mainloop.lua:1231:12: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:1231:29: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:1231:41: accessing undefined variable [0m[1mP2[0m
    mainloop.lua:1232:18: accessing undefined variable [0m[1mop_name[0m
    mainloop.lua:1233:121: line is too long (185 > 120)
    mainloop.lua:1233:7: setting non-standard global variable [0m[1mop_win_count[0m
    mainloop.lua:1233:22: accessing undefined variable [0m[1mop_win_count[0m
    mainloop.lua:1234:23: accessing undefined variable [0m[1mP2[0m
    mainloop.lua:1235:12: accessing undefined variable [0m[1mP2[0m
    mainloop.lua:1235:29: accessing undefined variable [0m[1mP2[0m
    mainloop.lua:1235:41: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:1236:18: accessing undefined variable [0m[1mmy_name[0m
    mainloop.lua:1237:7: setting non-standard global variable [0m[1mmy_win_count[0m
    mainloop.lua:1237:22: accessing undefined variable [0m[1mmy_win_count[0m
    mainloop.lua:1238:23: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:1239:1: line contains only whitespace
    mainloop.lua:1242:7: accessing undefined variable [0m[1mundo_stonermode[0m
    mainloop.lua:1243:7: accessing undefined variable [0m[1mjson_send[0m
    mainloop.lua:1244:32: accessing undefined variable [0m[1mto_UTC[0m
    mainloop.lua:1246:121: line is too long (131 > 120)
    mainloop.lua:1246:41: accessing undefined variable [0m[1mVERSION[0m
    mainloop.lua:1247:38: accessing undefined variable [0m[1mmy_name[0m
    mainloop.lua:1247:47: accessing undefined variable [0m[1mop_name[0m
    mainloop.lua:1254:121: line is too long (215 > 120)
    mainloop.lua:1254:29: accessing undefined variable [0m[1mVERSION[0m
    mainloop.lua:1254:172: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:1254:208: accessing undefined variable [0m[1mP2[0m
    mainloop.lua:1255:10: accessing undefined variable [0m[1mmatch_type[0m
    mainloop.lua:1255:25: accessing undefined variable [0m[1mmatch_type[0m
    mainloop.lua:1256:35: accessing undefined variable [0m[1mmatch_type[0m
    mainloop.lua:1265:7: accessing undefined variable [0m[1mwrite_replay_file[0m
    mainloop.lua:1267:7: accessing undefined variable [0m[1mwrite_replay_file[0m
    mainloop.lua:1268:7: setting non-standard global variable [0m[1mcharacter_select_mode[0m
    mainloop.lua:1279:13: accessing undefined variable [0m[1mK[0m
    mainloop.lua:1281:9: unused variable [0m[1mP1_level[0m
    mainloop.lua:1281:19: unused variable [0m[1mP2_level[0m
    mainloop.lua:1283:5: setting non-standard global variable [0m[1mto_print[0m
    mainloop.lua:1285:5: accessing undefined variable [0m[1mgprint[0m
    mainloop.lua:1285:12: accessing undefined variable [0m[1mto_print[0m
    mainloop.lua:1299:22: accessing undefined variable [0m[1mbound[0m
    mainloop.lua:1303:22: accessing undefined variable [0m[1mbound[0m
    mainloop.lua:1308:3: setting non-standard global variable [0m[1mto_print[0m
    mainloop.lua:1309:3: setting non-standard global variable [0m[1mP1[0m
    mainloop.lua:1309:8: accessing undefined variable [0m[1mStack[0m
    mainloop.lua:1310:3: setting non-standard global variable [0m[1mP2[0m
    mainloop.lua:1310:8: accessing undefined variable [0m[1mStack[0m
    mainloop.lua:1311:3: mutating non-standard global variable [0m[1mP1[0m
    mainloop.lua:1311:23: accessing undefined variable [0m[1mP2[0m
    mainloop.lua:1312:3: mutating non-standard global variable [0m[1mP2[0m
    mainloop.lua:1312:23: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:1313:3: mutating non-standard global variable [0m[1mP2[0m
    mainloop.lua:1314:3: mutating non-standard global variable [0m[1mP2[0m
    mainloop.lua:1321:3: accessing undefined variable [0m[1mmake_local_panels[0m
    mainloop.lua:1321:21: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:1322:3: accessing undefined variable [0m[1mmake_local_gpanels[0m
    mainloop.lua:1322:22: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:1323:3: accessing undefined variable [0m[1mmake_local_panels[0m
    mainloop.lua:1323:21: accessing undefined variable [0m[1mP2[0m
    mainloop.lua:1324:3: accessing undefined variable [0m[1mmake_local_gpanels[0m
    mainloop.lua:1324:22: accessing undefined variable [0m[1mP2[0m
    mainloop.lua:1325:7: unused loop variable [0m[1mi[0m
    mainloop.lua:1326:5: accessing undefined variable [0m[1mgprint[0m
    mainloop.lua:1326:12: accessing undefined variable [0m[1mto_print[0m
    mainloop.lua:1329:3: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:1330:3: accessing undefined variable [0m[1mP2[0m
    mainloop.lua:1336:3: setting non-standard global variable [0m[1mconsuming_timesteps[0m
    mainloop.lua:1339:5: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:1340:5: accessing undefined variable [0m[1mP2[0m
    mainloop.lua:1342:5: accessing undefined variable [0m[1mvariable_step[0m
    mainloop.lua:1343:16: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:1343:37: accessing undefined variable [0m[1mP2[0m
    mainloop.lua:1344:11: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:1345:11: accessing undefined variable [0m[1mP2[0m
    mainloop.lua:1348:8: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:1348:25: accessing undefined variable [0m[1mP2[0m
    mainloop.lua:1348:42: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:1348:54: accessing undefined variable [0m[1mP2[0m
    mainloop.lua:1350:12: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:1350:29: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:1350:41: accessing undefined variable [0m[1mP2[0m
    mainloop.lua:1352:12: accessing undefined variable [0m[1mP2[0m
    mainloop.lua:1352:29: accessing undefined variable [0m[1mP2[0m
    mainloop.lua:1352:41: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:1362:3: setting non-standard global variable [0m[1mmy_name[0m
    mainloop.lua:1362:13: accessing undefined variable [0m[1mconfig[0m
    mainloop.lua:1363:3: setting non-standard global variable [0m[1mop_name[0m
    mainloop.lua:1364:3: setting non-standard global variable [0m[1mop_state[0m
    mainloop.lua:1365:3: setting non-standard global variable [0m[1mcharacter_select_mode[0m
    mainloop.lua:1371:3: setting non-standard global variable [0m[1mconsuming_timesteps[0m
    mainloop.lua:1374:5: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:1376:5: accessing undefined variable [0m[1mvariable_step[0m
    mainloop.lua:1377:16: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:1378:11: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:1379:13: line contains trailing whitespace
    mainloop.lua:1390:18: accessing undefined variable [0m[1mreplay[0m
    mainloop.lua:1391:3: setting non-standard global variable [0m[1mP1[0m
    mainloop.lua:1391:8: accessing undefined variable [0m[1mStack[0m
    mainloop.lua:1392:3: setting non-standard global variable [0m[1mP2[0m
    mainloop.lua:1392:8: accessing undefined variable [0m[1mStack[0m
    mainloop.lua:1393:3: mutating non-standard global variable [0m[1mP1[0m
    mainloop.lua:1394:3: mutating non-standard global variable [0m[1mP1[0m
    mainloop.lua:1394:23: accessing undefined variable [0m[1mP2[0m
    mainloop.lua:1395:3: mutating non-standard global variable [0m[1mP2[0m
    mainloop.lua:1395:23: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:1396:3: mutating non-standard global variable [0m[1mP2[0m
    mainloop.lua:1397:3: mutating non-standard global variable [0m[1mP2[0m
    mainloop.lua:1398:3: mutating non-standard global variable [0m[1mP1[0m
    mainloop.lua:1399:3: mutating non-standard global variable [0m[1mP1[0m
    mainloop.lua:1400:3: mutating non-standard global variable [0m[1mP1[0m
    mainloop.lua:1401:3: mutating non-standard global variable [0m[1mP2[0m
    mainloop.lua:1402:3: mutating non-standard global variable [0m[1mP2[0m
    mainloop.lua:1403:3: mutating non-standard global variable [0m[1mP2[0m
    mainloop.lua:1404:3: mutating non-standard global variable [0m[1mP1[0m
    mainloop.lua:1405:3: mutating non-standard global variable [0m[1mP2[0m
    mainloop.lua:1406:3: mutating non-standard global variable [0m[1mP1[0m
    mainloop.lua:1407:3: mutating non-standard global variable [0m[1mP2[0m
    mainloop.lua:1408:3: setting non-standard global variable [0m[1mmy_name[0m
    mainloop.lua:1409:3: setting non-standard global variable [0m[1mop_name[0m
    mainloop.lua:1410:6: accessing undefined variable [0m[1mcharacter_select_mode[0m
    mainloop.lua:1412:7: setting non-standard global variable [0m[1mmatch_type[0m
    mainloop.lua:1414:7: setting non-standard global variable [0m[1mmatch_type[0m
    mainloop.lua:1418:3: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:1419:3: accessing undefined variable [0m[1mP2[0m
    mainloop.lua:1423:17: accessing undefined variable [0m[1mmy_name[0m
    mainloop.lua:1427:5: setting non-standard global variable [0m[1mmouse_panel[0m
    mainloop.lua:1428:5: accessing undefined variable [0m[1mgprint[0m
    mainloop.lua:1428:12: accessing undefined variable [0m[1mmy_name[0m
    mainloop.lua:1429:5: accessing undefined variable [0m[1mgprint[0m
    mainloop.lua:1429:12: accessing undefined variable [0m[1mop_name[0m
    mainloop.lua:1430:5: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:1431:5: accessing undefined variable [0m[1mP2[0m
    mainloop.lua:1432:8: accessing undefined variable [0m[1mmouse_panel[0m
    mainloop.lua:1433:41: accessing undefined variable [0m[1mmouse_panel[0m
    mainloop.lua:1433:68: accessing undefined variable [0m[1mmouse_panel[0m
    mainloop.lua:1434:18: accessing undefined variable [0m[1mspairs[0m
    mainloop.lua:1434:25: accessing undefined variable [0m[1mmouse_panel[0m
    mainloop.lua:1437:7: accessing undefined variable [0m[1mgprint[0m
    mainloop.lua:1440:8: accessing undefined variable [0m[1mthis_frame_keys[0m
    mainloop.lua:1443:8: accessing undefined variable [0m[1mthis_frame_keys[0m
    mainloop.lua:1446:8: accessing undefined variable [0m[1mthis_frame_keys[0m
    mainloop.lua:1449:15: accessing undefined variable [0m[1mthis_frame_keys[0m
    mainloop.lua:1450:14: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:1451:9: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:1453:14: accessing undefined variable [0m[1mP2[0m
    mainloop.lua:1454:9: accessing undefined variable [0m[1mP2[0m
    mainloop.lua:1457:8: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:1457:25: accessing undefined variable [0m[1mP2[0m
    mainloop.lua:1457:42: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:1457:54: accessing undefined variable [0m[1mP2[0m
    mainloop.lua:1459:12: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:1459:29: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:1459:41: accessing undefined variable [0m[1mP2[0m
    mainloop.lua:1465:12: accessing undefined variable [0m[1mP2[0m
    mainloop.lua:1465:29: accessing undefined variable [0m[1mP2[0m
    mainloop.lua:1465:41: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:1479:18: accessing undefined variable [0m[1mreplay[0m
    mainloop.lua:1484:3: setting non-standard global variable [0m[1mP1[0m
    mainloop.lua:1484:8: accessing undefined variable [0m[1mStack[0m
    mainloop.lua:1485:3: mutating non-standard global variable [0m[1mP1[0m
    mainloop.lua:1486:3: mutating non-standard global variable [0m[1mP1[0m
    mainloop.lua:1487:3: mutating non-standard global variable [0m[1mP1[0m
    mainloop.lua:1488:3: mutating non-standard global variable [0m[1mP1[0m
    mainloop.lua:1489:3: mutating non-standard global variable [0m[1mP1[0m
    mainloop.lua:1490:3: mutating non-standard global variable [0m[1mP1[0m
    mainloop.lua:1493:5: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:1495:8: accessing undefined variable [0m[1mthis_frame_keys[0m
    mainloop.lua:1498:8: accessing undefined variable [0m[1mthis_frame_keys[0m
    mainloop.lua:1501:8: accessing undefined variable [0m[1mthis_frame_keys[0m
    mainloop.lua:1504:15: accessing undefined variable [0m[1mthis_frame_keys[0m
    mainloop.lua:1505:10: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:1507:72: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:1509:7: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:1515:18: accessing undefined variable [0m[1mreplay[0m
    mainloop.lua:1520:3: setting non-standard global variable [0m[1mP1[0m
    mainloop.lua:1520:8: accessing undefined variable [0m[1mStack[0m
    mainloop.lua:1521:3: mutating non-standard global variable [0m[1mP1[0m
    mainloop.lua:1522:3: mutating non-standard global variable [0m[1mP1[0m
    mainloop.lua:1523:3: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:1523:23: accessing undefined variable [0m[1munpack[0m
    mainloop.lua:1526:5: setting non-standard global variable [0m[1mmouse_panel[0m
    mainloop.lua:1527:5: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:1528:8: accessing undefined variable [0m[1mmouse_panel[0m
    mainloop.lua:1529:41: accessing undefined variable [0m[1mmouse_panel[0m
    mainloop.lua:1529:68: accessing undefined variable [0m[1mmouse_panel[0m
    mainloop.lua:1530:18: accessing undefined variable [0m[1mspairs[0m
    mainloop.lua:1530:25: accessing undefined variable [0m[1mmouse_panel[0m
    mainloop.lua:1533:7: accessing undefined variable [0m[1mgprint[0m
    mainloop.lua:1536:8: accessing undefined variable [0m[1mthis_frame_keys[0m
    mainloop.lua:1539:8: accessing undefined variable [0m[1mthis_frame_keys[0m
    mainloop.lua:1542:8: accessing undefined variable [0m[1mthis_frame_keys[0m
    mainloop.lua:1545:15: accessing undefined variable [0m[1mthis_frame_keys[0m
    mainloop.lua:1546:10: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:1547:11: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:1548:12: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:1550:16: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:1554:7: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:1562:5: setting non-standard global variable [0m[1mconsuming_timesteps[0m
    mainloop.lua:1563:5: mutating non-standard global variable [0m[1mreplay[0m
    mainloop.lua:1564:20: accessing undefined variable [0m[1mreplay[0m
    mainloop.lua:1565:5: setting non-standard global variable [0m[1mP1[0m
    mainloop.lua:1565:10: accessing undefined variable [0m[1mStack[0m
    mainloop.lua:1569:5: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:1569:25: accessing undefined variable [0m[1munpack[0m
    mainloop.lua:1573:7: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:1575:10: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:1576:11: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:1577:12: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:1579:11: accessing undefined variable [0m[1mwrite_replay_file[0m
    mainloop.lua:1585:16: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:1586:11: accessing undefined variable [0m[1mwrite_replay_file[0m
    mainloop.lua:1590:7: accessing undefined variable [0m[1mvariable_step[0m
    mainloop.lua:1590:31: line contains trailing whitespace
    mainloop.lua:1591:12: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:1591:39: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:1592:11: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:1592:37: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:1600:18: accessing undefined variable [0m[1mspairs[0m
    mainloop.lua:1600:25: accessing undefined variable [0m[1mpuzzle_sets[0m
    mainloop.lua:1606:15: accessing undefined variable [0m[1mK[0m
    mainloop.lua:1618:7: accessing undefined variable [0m[1mgprint[0m
    mainloop.lua:1619:7: accessing undefined variable [0m[1mgprint[0m
    mainloop.lua:1622:22: accessing undefined variable [0m[1mwrap[0m
    mainloop.lua:1624:22: accessing undefined variable [0m[1mwrap[0m
    mainloop.lua:1641:13: accessing undefined variable [0m[1mK[0m
    mainloop.lua:1645:14: accessing undefined variable [0m[1mkey_names[0m
    mainloop.lua:1646:45: accessing undefined variable [0m[1mkey_names[0m
    mainloop.lua:1662:5: accessing undefined variable [0m[1mgprint[0m
    mainloop.lua:1663:5: accessing undefined variable [0m[1mgprint[0m
    mainloop.lua:1664:5: accessing undefined variable [0m[1mgprint[0m
    mainloop.lua:1673:28: accessing undefined variable [0m[1mthis_frame_keys[0m
    mainloop.lua:1675:13: accessing undefined variable [0m[1mkey_names[0m
    mainloop.lua:1685:16: accessing undefined variable [0m[1mK[0m
    mainloop.lua:1686:20: accessing undefined variable [0m[1mwrap[0m
    mainloop.lua:1687:22: accessing undefined variable [0m[1mK[0m
    mainloop.lua:1688:20: accessing undefined variable [0m[1mwrap[0m
    mainloop.lua:1689:22: accessing undefined variable [0m[1mK[0m
    mainloop.lua:1690:23: accessing undefined variable [0m[1mwrap[0m
    mainloop.lua:1691:9: accessing undefined variable [0m[1mK[0m
    mainloop.lua:1692:23: accessing undefined variable [0m[1mK[0m
    mainloop.lua:1693:23: accessing undefined variable [0m[1mwrap[0m
    mainloop.lua:1694:9: accessing undefined variable [0m[1mK[0m
    mainloop.lua:1695:23: accessing undefined variable [0m[1mK[0m
    mainloop.lua:1696:25: accessing undefined variable [0m[1mkey_names[0m
    mainloop.lua:1698:9: accessing undefined variable [0m[1mwrite_key_file[0m
    mainloop.lua:1699:29: accessing undefined variable [0m[1mkey_names[0m
    mainloop.lua:1702:11: accessing undefined variable [0m[1mwrite_key_file[0m
    mainloop.lua:1707:24: accessing undefined variable [0m[1mK[0m
    mainloop.lua:1719:9: unused variable [0m[1mk[0m
    mainloop.lua:1719:13: accessing undefined variable [0m[1mK[0m
    mainloop.lua:1723:3: setting non-standard global variable [0m[1massets_dir_before_options_menu[0m
    mainloop.lua:1723:36: accessing undefined variable [0m[1mconfig[0m
    mainloop.lua:1723:57: accessing undefined variable [0m[1mdefault_assets_dir[0m
    mainloop.lua:1724:3: setting non-standard global variable [0m[1msounds_dir_before_options_menu[0m
    mainloop.lua:1724:36: accessing undefined variable [0m[1mconfig[0m
    mainloop.lua:1724:57: accessing undefined variable [0m[1mdefault_sounds_dir[0m
    mainloop.lua:1726:7: unused loop variable [0m[1mk[0m
    mainloop.lua:1726:7: shadowing upvalue [0m[1mk[0m on line 1719
    mainloop.lua:1729:31: accessing undefined variable [0m[1mlove[0m
    mainloop.lua:1731:7: unused loop variable [0m[1mk[0m
    mainloop.lua:1731:7: shadowing upvalue [0m[1mk[0m on line 1719
    mainloop.lua:1732:8: accessing undefined variable [0m[1mlove[0m
    mainloop.lua:1736:31: accessing undefined variable [0m[1mlove[0m
    mainloop.lua:1738:7: unused loop variable [0m[1mk[0m
    mainloop.lua:1738:7: shadowing upvalue [0m[1mk[0m on line 1719
    mainloop.lua:1739:8: accessing undefined variable [0m[1mlove[0m
    mainloop.lua:1744:7: unused loop variable [0m[1mk[0m
    mainloop.lua:1744:7: shadowing upvalue [0m[1mk[0m on line 1719
    mainloop.lua:1751:121: line is too long (134 > 120)
    mainloop.lua:1751:25: accessing undefined variable [0m[1mconfig[0m
    mainloop.lua:1751:73: accessing undefined variable [0m[1msounds[0m
    mainloop.lua:1752:22: accessing undefined variable [0m[1mconfig[0m
    mainloop.lua:1752:67: accessing undefined variable [0m[1msounds[0m
    mainloop.lua:1753:121: line is too long (132 > 120)
    mainloop.lua:1753:24: accessing undefined variable [0m[1mconfig[0m
    mainloop.lua:1753:71: accessing undefined variable [0m[1msounds[0m
    mainloop.lua:1754:22: accessing undefined variable [0m[1mdebug_mode_text[0m
    mainloop.lua:1754:38: accessing undefined variable [0m[1mconfig[0m
    mainloop.lua:1755:32: line contains trailing whitespace
    mainloop.lua:1756:39: accessing undefined variable [0m[1mconfig[0m
    mainloop.lua:1759:24: accessing undefined variable [0m[1mconfig[0m
    mainloop.lua:1759:45: accessing undefined variable [0m[1mdefault_assets_dir[0m
    mainloop.lua:1760:69: accessing undefined variable [0m[1mshow_custom_graphics_readme[0m
    mainloop.lua:1761:22: accessing undefined variable [0m[1mconfig[0m
    mainloop.lua:1761:43: accessing undefined variable [0m[1mdefault_sounds_dir[0m
    mainloop.lua:1762:67: accessing undefined variable [0m[1mshow_custom_sounds_readme[0m
    mainloop.lua:1775:52: line contains trailing whitespace
    mainloop.lua:1776:43: line contains trailing whitespace
    mainloop.lua:1781:42: line contains trailing whitespace
    mainloop.lua:1787:5: accessing undefined variable [0m[1mgprint[0m
    mainloop.lua:1788:5: accessing undefined variable [0m[1mgprint[0m
    mainloop.lua:1789:5: accessing undefined variable [0m[1mgprint[0m
    mainloop.lua:1797:7: setting non-standard global variable [0m[1madjust_backwards[0m
    mainloop.lua:1818:62: line contains trailing whitespace
    mainloop.lua:1830:16: accessing undefined variable [0m[1mK[0m
    mainloop.lua:1831:20: accessing undefined variable [0m[1mwrap[0m
    mainloop.lua:1832:22: accessing undefined variable [0m[1mK[0m
    mainloop.lua:1833:20: accessing undefined variable [0m[1mwrap[0m
    mainloop.lua:1834:22: accessing undefined variable [0m[1mK[0m
    mainloop.lua:1836:23: accessing undefined variable [0m[1mK[0m
    mainloop.lua:1838:23: accessing undefined variable [0m[1mK[0m
    mainloop.lua:1852:24: accessing undefined variable [0m[1mK[0m
    mainloop.lua:1865:11: mutating non-standard global variable [0m[1mconfig[0m
    mainloop.lua:1865:35: accessing undefined variable [0m[1mconfig[0m
    mainloop.lua:1866:34: accessing undefined variable [0m[1mdebug_mode_text[0m
    mainloop.lua:1866:50: accessing undefined variable [0m[1mconfig[0m
    mainloop.lua:1870:12: accessing undefined variable [0m[1mconfig[0m
    mainloop.lua:1871:11: mutating non-standard global variable [0m[1mconfig[0m
    mainloop.lua:1872:11: accessing undefined variable [0m[1mlove[0m
    mainloop.lua:1872:32: accessing undefined variable [0m[1mconfig[0m
    mainloop.lua:1874:12: accessing undefined variable [0m[1mconfig[0m
    mainloop.lua:1875:11: mutating non-standard global variable [0m[1mconfig[0m
    mainloop.lua:1876:33: accessing undefined variable [0m[1mconfig[0m
    mainloop.lua:1879:11: accessing undefined variable [0m[1mset_volume[0m
    mainloop.lua:1879:22: accessing undefined variable [0m[1msounds[0m
    mainloop.lua:1879:34: accessing undefined variable [0m[1mconfig[0m
    mainloop.lua:1881:12: accessing undefined variable [0m[1mconfig[0m
    mainloop.lua:1882:11: mutating non-standard global variable [0m[1mconfig[0m
    mainloop.lua:1883:33: accessing undefined variable [0m[1mconfig[0m
    mainloop.lua:1886:11: accessing undefined variable [0m[1mset_volume[0m
    mainloop.lua:1886:22: accessing undefined variable [0m[1msounds[0m
    mainloop.lua:1886:36: accessing undefined variable [0m[1mconfig[0m
    mainloop.lua:1886:60: line contains trailing whitespace
    mainloop.lua:1892:13: shadowing definition of variable [0m[1mk[0m on line 1719
    mainloop.lua:1899:12: accessing undefined variable [0m[1madjust_backwards[0m
    mainloop.lua:1900:55: accessing undefined variable [0m[1mwrap[0m
    mainloop.lua:1901:11: setting non-standard global variable [0m[1madjust_backwards[0m
    mainloop.lua:1903:55: accessing undefined variable [0m[1mwrap[0m
    mainloop.lua:1906:11: mutating non-standard global variable [0m[1mconfig[0m
    mainloop.lua:1908:11: mutating non-standard global variable [0m[1mconfig[0m
    mainloop.lua:1910:11: mutating non-standard global variable [0m[1mconfig[0m
    mainloop.lua:1918:16: accessing undefined variable [0m[1mlove[0m
    mainloop.lua:1920:121: line is too long (215 > 120)
    mainloop.lua:1920:11: accessing undefined variable [0m[1mgprint[0m
    mainloop.lua:1922:11: accessing undefined variable [0m[1mrecursive_copy[0m
    mainloop.lua:1922:37: accessing undefined variable [0m[1mdefault_assets_dir[0m
    mainloop.lua:1924:40: accessing undefined variable [0m[1mread_txt_file[0m
    mainloop.lua:1926:11: accessing undefined variable [0m[1mgprint[0m
    mainloop.lua:1926:51: line contains trailing whitespace
    mainloop.lua:1929:26: accessing undefined variable [0m[1mK[0m
    mainloop.lua:1929:46: accessing undefined variable [0m[1mK[0m
    mainloop.lua:1935:16: accessing undefined variable [0m[1mlove[0m
    mainloop.lua:1937:121: line is too long (215 > 120)
    mainloop.lua:1937:11: accessing undefined variable [0m[1mgprint[0m
    mainloop.lua:1939:11: accessing undefined variable [0m[1mrecursive_copy[0m
    mainloop.lua:1939:37: accessing undefined variable [0m[1mdefault_sounds_dir[0m
    mainloop.lua:1941:38: accessing undefined variable [0m[1mread_txt_file[0m
    mainloop.lua:1943:11: accessing undefined variable [0m[1mgprint[0m
    mainloop.lua:1943:48: line contains trailing whitespace
    mainloop.lua:1946:26: accessing undefined variable [0m[1mK[0m
    mainloop.lua:1946:46: accessing undefined variable [0m[1mK[0m
    mainloop.lua:1957:76: trailing whitespace in a comment
    mainloop.lua:1959:9: accessing undefined variable [0m[1mlove[0m
    mainloop.lua:1967:3: accessing undefined variable [0m[1mgprint[0m
    mainloop.lua:1969:3: accessing undefined variable [0m[1mwrite_conf_file[0m
    mainloop.lua:1970:6: accessing undefined variable [0m[1mconfig[0m
    mainloop.lua:1970:27: accessing undefined variable [0m[1massets_dir_before_options_menu[0m
    mainloop.lua:1971:5: accessing undefined variable [0m[1mgprint[0m
    mainloop.lua:1973:5: accessing undefined variable [0m[1mgraphics_init[0m
    mainloop.lua:1975:3: setting non-standard global variable [0m[1massets_dir_before_options_menu[0m
    mainloop.lua:1976:6: accessing undefined variable [0m[1mconfig[0m
    mainloop.lua:1976:27: accessing undefined variable [0m[1msounds_dir_before_options_menu[0m
    mainloop.lua:1977:5: accessing undefined variable [0m[1mgprint[0m
    mainloop.lua:1979:5: accessing undefined variable [0m[1msound_init[0m
    mainloop.lua:1981:3: setting non-standard global variable [0m[1msounds_dir_before_options_menu[0m
    mainloop.lua:1989:5: accessing undefined variable [0m[1mgprint[0m
    mainloop.lua:1991:8: accessing undefined variable [0m[1mthis_frame_keys[0m
    mainloop.lua:1994:8: accessing undefined variable [0m[1mthis_frame_keys[0m
    mainloop.lua:1994:37: accessing undefined variable [0m[1mthis_frame_keys[0m
    mainloop.lua:1995:7: mutating non-standard global variable [0m[1mconfig[0m
    mainloop.lua:1996:7: accessing undefined variable [0m[1mwrite_conf_file[0m
    mainloop.lua:1999:23: accessing undefined variable [0m[1mthis_frame_unicodes[0m
    mainloop.lua:2005:10: setting non-standard global variable [0m[1mfullscreen[0m
    mainloop.lua:2006:3: accessing undefined variable [0m[1mlove[0m
    mainloop.lua:2006:33: accessing undefined variable [0m[1mlove[0m
    mainloop.lua:2011:6: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:2011:13: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:2011:30: line contains trailing whitespace
    mainloop.lua:2012:5: accessing undefined variable [0m[1mstop_character_sounds[0m
    mainloop.lua:2012:27: accessing undefined variable [0m[1mP1[0m
    mainloop.lua:2014:6: accessing undefined variable [0m[1mP2[0m
    mainloop.lua:2014:13: accessing undefined variable [0m[1mP2[0m
    mainloop.lua:2014:30: line contains trailing whitespace
    mainloop.lua:2015:5: accessing undefined variable [0m[1mstop_character_sounds[0m
    mainloop.lua:2015:27: accessing undefined variable [0m[1mP2[0m
    mainloop.lua:2017:3: accessing undefined variable [0m[1mlove[0m
    mainloop.lua:2018:10: accessing undefined variable [0m[1mSFX_mute[0m
    mainloop.lua:2018:23: accessing undefined variable [0m[1mSFX_GameOver_Play[0m
    mainloop.lua:2019:5: accessing undefined variable [0m[1msounds[0m
    mainloop.lua:2021:3: setting non-standard global variable [0m[1mSFX_GameOver_Play[0m
    mainloop.lua:2027:13: accessing undefined variable [0m[1mK[0m
    mainloop.lua:2051:5: accessing undefined variable [0m[1mgprint[0m
    mainloop.lua:2057:8: accessing undefined variable [0m[1mTCP_sock[0m
    mainloop.lua:2057:17: empty if branch
    mainloop.lua:2063:10: setting non-standard global variable [0m[1mwrite_char_sel_settings_to_file[0m
    mainloop.lua:2064:35: accessing undefined variable [0m[1mmy_state[0m
    mainloop.lua:2065:5: accessing undefined variable [0m[1mgprint[0m
    mainloop.lua:2066:12: accessing undefined variable [0m[1mclosing[0m
    mainloop.lua:2069:5: mutating non-standard global variable [0m[1mconfig[0m
    mainloop.lua:2069:24: accessing undefined variable [0m[1mmy_state[0m
    mainloop.lua:2070:5: mutating non-standard global variable [0m[1mconfig[0m
    mainloop.lua:2070:20: accessing undefined variable [0m[1mmy_state[0m
    mainloop.lua:2071:5: mutating non-standard global variable [0m[1mconfig[0m
    mainloop.lua:2071:21: accessing undefined variable [0m[1mmy_state[0m
    mainloop.lua:2072:5: accessing undefined variable [0m[1mwrite_conf_file[0m
    mainloop.lua:2076:10: mutating non-standard global variable [0m[1mlove[0m
    mainloop.lua:2077:3: setting non-standard global variable [0m[1mclosing[0m
    mainloop.lua:2078:3: accessing undefined variable [0m[1mwrite_char_sel_settings_to_file[0m

Checking main.lua                                 [0m[31m[1m61 warnings[0m

    main.lua:1:1: setting non-standard global variable [0m[1msocket[0m
    main.lua:2:1: setting non-standard global variable [0m[1mjson[0m
    main.lua:20:16: accessing undefined variable [0m[1mlove[0m
    main.lua:20:40: accessing undefined variable [0m[1mdefault_width[0m
    main.lua:20:55: accessing undefined variable [0m[1mdefault_height[0m
    main.lua:26:10: mutating non-standard global variable [0m[1mlove[0m
    main.lua:28:7: unused loop variable [0m[1mi[0m
    main.lua:29:3: accessing undefined variable [0m[1mread_key_file[0m
    main.lua:30:3: setting non-standard global variable [0m[1mmainloop[0m
    main.lua:30:31: accessing undefined variable [0m[1mfmainloop[0m
    main.lua:33:10: mutating non-standard global variable [0m[1mlove[0m
    main.lua:34:6: accessing undefined variable [0m[1mlove[0m
    main.lua:34:38: accessing undefined variable [0m[1mlove[0m
    main.lua:36:24: accessing undefined variable [0m[1mmouse_pointer_timeout[0m
    main.lua:38:9: accessing undefined variable [0m[1mlove[0m
    main.lua:44:14: accessing undefined variable [0m[1mlove[0m
    main.lua:45:14: accessing undefined variable [0m[1mlove[0m
    main.lua:49:7: accessing undefined variable [0m[1mlove[0m
    main.lua:52:1: line contains only whitespace
    main.lua:53:1: line contains only whitespace
    main.lua:54:6: accessing undefined variable [0m[1mconsuming_timesteps[0m
    main.lua:55:5: setting non-standard global variable [0m[1mleftover_time[0m
    main.lua:55:21: accessing undefined variable [0m[1mleftover_time[0m
    main.lua:57:3: accessing undefined variable [0m[1mjoystick_ax[0m
    main.lua:58:10: accessing undefined variable [0m[1mconsuming_timesteps[0m
    main.lua:59:5: accessing undefined variable [0m[1mkey_counts[0m
    main.lua:61:3: accessing undefined variable [0m[1mgfx_q[0m
    main.lua:62:40: accessing undefined variable [0m[1mmainloop[0m
    main.lua:64:38: accessing undefined variable [0m[1mmainloop[0m
    main.lua:66:10: accessing undefined variable [0m[1mconsuming_timesteps[0m
    main.lua:67:5: setting non-standard global variable [0m[1mthis_frame_keys[0m
    main.lua:68:5: setting non-standard global variable [0m[1mthis_frame_unicodes[0m
    main.lua:70:3: setting non-standard global variable [0m[1mthis_frame_messages[0m
    main.lua:73:10: mutating non-standard global variable [0m[1mlove[0m
    main.lua:74:3: accessing undefined variable [0m[1mlove[0m
    main.lua:74:34: line contains trailing whitespace
    main.lua:75:3: accessing undefined variable [0m[1mlove[0m
    main.lua:76:3: accessing undefined variable [0m[1mlove[0m
    main.lua:77:9: accessing undefined variable [0m[1mgfx_q[0m
    main.lua:77:21: accessing undefined variable [0m[1mgfx_q[0m
    main.lua:78:5: accessing undefined variable [0m[1mgfx_q[0m
    main.lua:78:17: accessing undefined variable [0m[1munpack[0m
    main.lua:78:24: accessing undefined variable [0m[1mgfx_q[0m
    main.lua:80:3: accessing undefined variable [0m[1mlove[0m
    main.lua:80:32: accessing undefined variable [0m[1mlove[0m
    main.lua:82:3: accessing undefined variable [0m[1mlove[0m
    main.lua:83:3: accessing undefined variable [0m[1mlove[0m
    main.lua:84:3: setting non-standard global variable [0m[1mx[0m
    main.lua:84:6: setting non-standard global variable [0m[1my[0m
    main.lua:84:9: setting non-standard global variable [0m[1mw[0m
    main.lua:84:12: setting non-standard global variable [0m[1mh[0m
    main.lua:84:16: accessing undefined variable [0m[1mscale_letterbox[0m
    main.lua:84:32: accessing undefined variable [0m[1mlove[0m
    main.lua:84:58: accessing undefined variable [0m[1mlove[0m
    main.lua:85:3: accessing undefined variable [0m[1mlove[0m
    main.lua:85:30: accessing undefined variable [0m[1mx[0m
    main.lua:85:33: accessing undefined variable [0m[1my[0m
    main.lua:85:39: accessing undefined variable [0m[1mw[0m
    main.lua:85:43: accessing undefined variable [0m[1mdefault_width[0m
    main.lua:85:58: accessing undefined variable [0m[1mh[0m
    main.lua:85:62: accessing undefined variable [0m[1mdefault_height[0m

Checking network.lua                              [0m[31m[1m116 warnings[0m

    network.lua:4:7: unused variable [0m[1mwait[0m
    network.lua:9:10: setting non-standard global variable [0m[1mflush_socket[0m
    network.lua:10:9: unused variable [0m[1mjunk[0m
    network.lua:18:10: setting non-standard global variable [0m[1mclose_socket[0m
    network.lua:25:10: setting non-standard global variable [0m[1mget_message[0m
    network.lua:51:15: accessing undefined variable [0m[1mQueue[0m
    network.lua:52:10: setting non-standard global variable [0m[1mnet_send[0m
    network.lua:53:10: accessing undefined variable [0m[1mSTONER_MODE[0m
    network.lua:58:21: accessing undefined variable [0m[1munpack[0m
    network.lua:63:10: setting non-standard global variable [0m[1mjson_send[0m
    network.lua:64:16: accessing undefined variable [0m[1mjson[0m
    network.lua:67:3: accessing undefined variable [0m[1mnet_send[0m
    network.lua:70:10: setting non-standard global variable [0m[1mundo_stonermode[0m
    network.lua:72:19: accessing undefined variable [0m[1munpack[0m
    network.lua:79:17: setting non-standard global variable [0m[1mP2_level[0m
    network.lua:81:14: unused argument [0m[1ms[0m
    network.lua:82:121: line is too long (161 > 120)
    network.lua:82:14: unused argument [0m[1ms[0m
    network.lua:83:17: mutating non-standard global variable [0m[1mP1[0m
    network.lua:83:35: accessing undefined variable [0m[1mP1[0m
    network.lua:84:17: mutating non-standard global variable [0m[1mP2[0m
    network.lua:84:35: accessing undefined variable [0m[1mP2[0m
    network.lua:85:17: mutating non-standard global variable [0m[1mP1[0m
    network.lua:85:35: accessing undefined variable [0m[1mP1[0m
    network.lua:86:17: mutating non-standard global variable [0m[1mP2[0m
    network.lua:86:35: accessing undefined variable [0m[1mP2[0m
    network.lua:87:17: mutating non-standard global variable [0m[1mP1[0m
    network.lua:87:36: accessing undefined variable [0m[1mP1[0m
    network.lua:88:17: mutating non-standard global variable [0m[1mP2[0m
    network.lua:88:36: accessing undefined variable [0m[1mP2[0m
    network.lua:89:121: line is too long (135 > 120)
    network.lua:89:17: accessing undefined variable [0m[1mnet_send[0m
    network.lua:89:34: setting non-standard global variable [0m[1mconnection_up_time[0m
    network.lua:89:55: accessing undefined variable [0m[1mconnection_up_time[0m
    network.lua:91:29: accessing undefined variable [0m[1mjson[0m
    network.lua:92:5: mutating non-standard global variable [0m[1mthis_frame_messages[0m
    network.lua:92:26: accessing undefined variable [0m[1mthis_frame_messages[0m
    network.lua:98:7: setting non-standard global variable [0m[1mspectator_list[0m
    network.lua:99:7: setting non-standard global variable [0m[1mspectators_string[0m
    network.lua:99:27: accessing undefined variable [0m[1mspectator_list_string[0m
    network.lua:103:10: setting non-standard global variable [0m[1mnetwork_init[0m
    network.lua:104:14: accessing undefined variable [0m[1msocket[0m
    network.lua:111:3: accessing undefined variable [0m[1mnet_send[0m
    network.lua:111:17: accessing undefined variable [0m[1mVERSION[0m
    network.lua:112:10: accessing undefined variable [0m[1mconfig[0m
    network.lua:112:26: accessing undefined variable [0m[1mconfig[0m
    network.lua:112:43: accessing undefined variable [0m[1mconfig[0m
    network.lua:112:64: accessing undefined variable [0m[1mconfig[0m
    network.lua:113:121: line is too long (133 > 120)
    network.lua:113:3: accessing undefined variable [0m[1mjson_send[0m
    network.lua:113:19: accessing undefined variable [0m[1mconfig[0m
    network.lua:113:38: accessing undefined variable [0m[1mconfig[0m
    network.lua:113:62: accessing undefined variable [0m[1mconfig[0m
    network.lua:113:104: accessing undefined variable [0m[1mconfig[0m
    network.lua:116:10: setting non-standard global variable [0m[1mconnection_is_ready[0m
    network.lua:117:21: accessing undefined variable [0m[1mthis_frame_messages[0m
    network.lua:120:10: setting non-standard global variable [0m[1mdo_messages[0m
    network.lua:121:3: accessing undefined variable [0m[1mflush_socket[0m
    network.lua:123:23: accessing undefined variable [0m[1mget_message[0m
    network.lua:130:12: accessing undefined variable [0m[1mthis_frame_messages[0m
    network.lua:130:33: accessing undefined variable [0m[1mthis_frame_messages[0m
    network.lua:139:10: accessing undefined variable [0m[1mP1[0m
    network.lua:139:17: accessing undefined variable [0m[1mP1[0m
    network.lua:139:29: accessing undefined variable [0m[1mreplay[0m
    network.lua:139:36: accessing undefined variable [0m[1mP1[0m
    network.lua:140:9: mutating non-standard global variable [0m[1mreplay[0m
    network.lua:140:16: accessing undefined variable [0m[1mP1[0m
    network.lua:140:30: accessing undefined variable [0m[1mreplay[0m
    network.lua:140:37: accessing undefined variable [0m[1mP1[0m
    network.lua:148:10: setting non-standard global variable [0m[1mrequest_game[0m
    network.lua:149:3: accessing undefined variable [0m[1mjson_send[0m
    network.lua:149:37: accessing undefined variable [0m[1mconfig[0m
    network.lua:152:10: setting non-standard global variable [0m[1mrequest_spectate[0m
    network.lua:153:3: accessing undefined variable [0m[1mjson_send[0m
    network.lua:153:41: accessing undefined variable [0m[1mconfig[0m
    network.lua:156:10: setting non-standard global variable [0m[1mask_for_panels[0m
    network.lua:158:5: accessing undefined variable [0m[1mnet_send[0m
    network.lua:158:28: accessing undefined variable [0m[1mP1[0m
    network.lua:160:5: accessing undefined variable [0m[1mmake_local_panels[0m
    network.lua:160:23: accessing undefined variable [0m[1mP1[0m
    network.lua:164:10: setting non-standard global variable [0m[1mask_for_gpanels[0m
    network.lua:166:5: accessing undefined variable [0m[1mnet_send[0m
    network.lua:166:28: accessing undefined variable [0m[1mP1[0m
    network.lua:168:5: accessing undefined variable [0m[1mmake_local_gpanels[0m
    network.lua:168:24: accessing undefined variable [0m[1mP1[0m
    network.lua:172:10: setting non-standard global variable [0m[1mmake_local_panels[0m
    network.lua:173:9: unused variable [0m[1mncolors[0m
    network.lua:174:15: accessing undefined variable [0m[1mmake_panels[0m
    network.lua:176:18: accessing undefined variable [0m[1mreplay[0m
    network.lua:176:25: accessing undefined variable [0m[1mP1[0m
    network.lua:182:10: setting non-standard global variable [0m[1mmake_local_gpanels[0m
    network.lua:183:3: setting non-standard global variable [0m[1mret[0m
    network.lua:183:9: accessing undefined variable [0m[1mmake_gpanels[0m
    network.lua:184:46: accessing undefined variable [0m[1mret[0m
    network.lua:185:18: accessing undefined variable [0m[1mreplay[0m
    network.lua:185:25: accessing undefined variable [0m[1mP1[0m
    network.lua:187:42: accessing undefined variable [0m[1mret[0m
    network.lua:191:10: mutating non-standard global variable [0m[1mStack[0m
    network.lua:192:13: accessing undefined variable [0m[1mK[0m
    network.lua:193:19: accessing undefined variable [0m[1mbase64encode[0m
    network.lua:194:7: accessing undefined variable [0m[1mkeys[0m
    network.lua:194:25: accessing undefined variable [0m[1mkeys[0m
    network.lua:194:43: accessing undefined variable [0m[1mthis_frame_keys[0m
    network.lua:195:10: accessing undefined variable [0m[1mthis_frame_keys[0m
    network.lua:196:7: accessing undefined variable [0m[1mthis_frame_keys[0m
    network.lua:196:35: accessing undefined variable [0m[1mthis_frame_keys[0m
    network.lua:197:7: accessing undefined variable [0m[1mkeys[0m
    network.lua:197:21: accessing undefined variable [0m[1mthis_frame_keys[0m
    network.lua:198:7: accessing undefined variable [0m[1mkeys[0m
    network.lua:198:23: accessing undefined variable [0m[1mthis_frame_keys[0m
    network.lua:199:7: accessing undefined variable [0m[1mkeys[0m
    network.lua:199:23: accessing undefined variable [0m[1mthis_frame_keys[0m
    network.lua:200:7: accessing undefined variable [0m[1mkeys[0m
    network.lua:200:24: accessing undefined variable [0m[1mthis_frame_keys[0m
    network.lua:202:5: accessing undefined variable [0m[1mnet_send[0m
    network.lua:204:18: accessing undefined variable [0m[1mreplay[0m

Checking puzzles.lua                              [0m[31m[1m1 warning[0m

    puzzles.lua:1:1: setting non-standard global variable [0m[1mpuzzle_sets[0m

Checking queue.lua                                [0m[31m[1m7 warnings[0m

    queue.lua:1:1: setting non-standard global variable [0m[1mQueue[0m
    queue.lua:1:9: accessing undefined variable [0m[1mclass[0m
    queue.lua:6:10: mutating non-standard global variable [0m[1mQueue[0m
    queue.lua:12:10: mutating non-standard global variable [0m[1mQueue[0m
    queue.lua:28:10: mutating non-standard global variable [0m[1mQueue[0m
    queue.lua:32:10: mutating non-standard global variable [0m[1mQueue[0m
    queue.lua:36:10: mutating non-standard global variable [0m[1mQueue[0m

Checking save.lua                                 [0m[31m[1m59 warnings[0m

    save.lua:1:7: unused variable [0m[1msep[0m
    save.lua:3:10: setting non-standard global variable [0m[1mwrite_key_file[0m
    save.lua:4:16: accessing undefined variable [0m[1mlove[0m
    save.lua:6:14: accessing undefined variable [0m[1mjson[0m
    save.lua:6:26: accessing undefined variable [0m[1mK[0m
    save.lua:10:10: setting non-standard global variable [0m[1mread_key_file[0m
    save.lua:11:11: accessing undefined variable [0m[1mK[0m
    save.lua:12:16: accessing undefined variable [0m[1mlove[0m
    save.lua:15:21: accessing undefined variable [0m[1mjson[0m
    save.lua:29:10: setting non-standard global variable [0m[1mread_txt_file[0m
    save.lua:32:18: accessing undefined variable [0m[1mlove[0m
    save.lua:45:10: setting non-standard global variable [0m[1mwrite_conf_file[0m
    save.lua:46:16: accessing undefined variable [0m[1mlove[0m
    save.lua:48:14: accessing undefined variable [0m[1mjson[0m
    save.lua:48:26: accessing undefined variable [0m[1mconfig[0m
    save.lua:52:10: setting non-standard global variable [0m[1mread_conf_file[0m
    save.lua:53:16: accessing undefined variable [0m[1mlove[0m
    save.lua:56:20: accessing undefined variable [0m[1mjson[0m
    save.lua:57:5: mutating non-standard global variable [0m[1mconfig[0m
    save.lua:62:10: setting non-standard global variable [0m[1mread_replay_file[0m
    save.lua:63:16: accessing undefined variable [0m[1mlove[0m
    save.lua:66:3: setting non-standard global variable [0m[1mreplay[0m
    save.lua:66:12: accessing undefined variable [0m[1mjson[0m
    save.lua:67:11: accessing undefined variable [0m[1mreplay[0m
    save.lua:68:5: mutating non-standard global variable [0m[1mreplay[0m
    save.lua:68:32: accessing undefined variable [0m[1mreplay[0m
    save.lua:69:5: accessing undefined variable [0m[1mwrite_replay_file[0m
    save.lua:73:10: setting non-standard global variable [0m[1mwrite_replay_file[0m
    save.lua:74:16: accessing undefined variable [0m[1mlove[0m
    save.lua:76:14: accessing undefined variable [0m[1mjson[0m
    save.lua:76:26: accessing undefined variable [0m[1mreplay[0m
    save.lua:80:10: setting non-standard global variable [0m[1mwrite_replay_file[0m
    save.lua:81:3: accessing undefined variable [0m[1mlove[0m
    save.lua:82:16: accessing undefined variable [0m[1mlove[0m
    save.lua:84:14: accessing undefined variable [0m[1mjson[0m
    save.lua:84:26: accessing undefined variable [0m[1mreplay[0m
    save.lua:88:10: setting non-standard global variable [0m[1mwrite_user_id_file[0m
    save.lua:89:3: accessing undefined variable [0m[1mlove[0m
    save.lua:89:47: accessing undefined variable [0m[1mconnected_server_ip[0m
    save.lua:90:16: accessing undefined variable [0m[1mlove[0m
    save.lua:90:52: accessing undefined variable [0m[1mconnected_server_ip[0m
    save.lua:92:23: accessing undefined variable [0m[1mmy_user_id[0m
    save.lua:96:10: setting non-standard global variable [0m[1mread_user_id_file[0m
    save.lua:97:16: accessing undefined variable [0m[1mlove[0m
    save.lua:97:52: accessing undefined variable [0m[1mconnected_server_ip[0m
    save.lua:99:3: setting non-standard global variable [0m[1mmy_user_id[0m
    save.lua:103:10: setting non-standard global variable [0m[1mprint_list[0m
    save.lua:104:7: unused loop variable [0m[1mi[0m
    save.lua:109:10: setting non-standard global variable [0m[1mrecursive_copy[0m
    save.lua:110:15: accessing undefined variable [0m[1mlove[0m
    save.lua:113:7: unused loop variable [0m[1mi[0m
    save.lua:116:7: accessing undefined variable [0m[1mrecursive_copy[0m
    save.lua:117:1: line contains only whitespace
    save.lua:120:8: accessing undefined variable [0m[1mlove[0m
    save.lua:123:1: line contains only whitespace
    save.lua:129:1: line contains only whitespace
    save.lua:132:13: unused variable [0m[1msuccess[0m
    save.lua:134:1: line contains only whitespace
    save.lua:136:9: line contains trailing whitespace

Checking server_file_io.lua                       [0m[31m[1m34 warnings[0m

    server_file_io.lua:3:10: setting non-standard global variable [0m[1misFile[0m
    server_file_io.lua:5:12: accessing undefined variable [0m[1misDir[0m
    server_file_io.lua:13:10: setting non-standard global variable [0m[1misFileOrDir[0m
    server_file_io.lua:18:10: setting non-standard global variable [0m[1misDir[0m
    server_file_io.lua:26:10: setting non-standard global variable [0m[1mmkDir[0m
    server_file_io.lua:36:10: setting non-standard global variable [0m[1mwrite_players_file[0m
    server_file_io.lua:39:12: accessing undefined variable [0m[1mjson[0m
    server_file_io.lua:39:24: accessing undefined variable [0m[1mplayerbase[0m
    server_file_io.lua:43:10: setting non-standard global variable [0m[1mread_players_file[0m
    server_file_io.lua:46:3: mutating non-standard global variable [0m[1mplayerbase[0m
    server_file_io.lua:46:24: accessing undefined variable [0m[1mjson[0m
    server_file_io.lua:50:10: setting non-standard global variable [0m[1mwrite_deleted_players_file[0m
    server_file_io.lua:53:12: accessing undefined variable [0m[1mjson[0m
    server_file_io.lua:53:24: accessing undefined variable [0m[1mplayerbase[0m
    server_file_io.lua:57:10: setting non-standard global variable [0m[1mread_deleted_players_file[0m
    server_file_io.lua:60:3: mutating non-standard global variable [0m[1mplayerbase[0m
    server_file_io.lua:60:32: accessing undefined variable [0m[1mjson[0m
    server_file_io.lua:64:10: setting non-standard global variable [0m[1mwrite_leaderboard_file[0m
    server_file_io.lua:67:12: accessing undefined variable [0m[1mjson[0m
    server_file_io.lua:67:24: accessing undefined variable [0m[1mleaderboard[0m
    server_file_io.lua:71:10: setting non-standard global variable [0m[1mread_leaderboard_file[0m
    server_file_io.lua:74:3: mutating non-standard global variable [0m[1mleaderboard[0m
    server_file_io.lua:74:25: accessing undefined variable [0m[1mjson[0m
    server_file_io.lua:78:10: setting non-standard global variable [0m[1mwrite_replay_file[0m
    server_file_io.lua:80:3: accessing undefined variable [0m[1mmkDir[0m
    server_file_io.lua:84:12: accessing undefined variable [0m[1mjson[0m
    server_file_io.lua:89:10: setting non-standard global variable [0m[1mread_csprng_seed_file[0m
    server_file_io.lua:93:5: setting non-standard global variable [0m[1mcsprng_seed[0m
    server_file_io.lua:101:5: setting non-standard global variable [0m[1mcsprng_seed[0m
    server_file_io.lua:103:15: accessing undefined variable [0m[1mcsprng_seed[0m
    server_file_io.lua:104:30: accessing undefined variable [0m[1mcsprng_seed[0m
    server_file_io.lua:105:5: setting non-standard global variable [0m[1mcsprng_seed[0m
    server_file_io.lua:106:7: line contains trailing whitespace
    server_file_io.lua:108:5: setting non-standard global variable [0m[1mcsprng_seed[0m

Checking server_globals.lua                       [0m[31m[1m3 warnings[0m

    server_globals.lua:1:1: setting non-standard global variable [0m[1mpanel_color_number_to_upper[0m
    server_globals.lua:2:1: setting non-standard global variable [0m[1mpanel_color_number_to_lower[0m
    server_globals.lua:3:1: setting non-standard global variable [0m[1mpanel_color_to_number[0m

Checking server.lua                               [0m[31m[1m259 warnings[0m

    server.lua:3:1: setting non-standard global variable [0m[1mjson[0m
    server.lua:10:7: unused variable [0m[1mlfs[0m
    server.lua:20:7: unused variable [0m[1mTIMEOUT[0m
    server.lua:39:10: setting non-standard global variable [0m[1mlobby_state[0m
    server.lua:48:121: line is too long (136 > 120)
    server.lua:53:10: setting non-standard global variable [0m[1mpropose_game[0m
    server.lua:62:9: accessing undefined variable [0m[1mcreate_room[0m
    server.lua:73:10: setting non-standard global variable [0m[1mclear_proposals[0m
    server.lua:83:10: setting non-standard global variable [0m[1mcreate_room[0m
    server.lua:85:3: accessing undefined variable [0m[1mclear_proposals[0m
    server.lua:86:3: accessing undefined variable [0m[1mclear_proposals[0m
    server.lua:87:20: accessing undefined variable [0m[1mRoom[0m
    server.lua:104:1: line contains only whitespace
    server.lua:108:10: setting non-standard global variable [0m[1mstart_match[0m
    server.lua:118:1: line contains only whitespace
    server.lua:122:25: unused variable [0m[1mreasons[0m
    server.lua:126:8: accessing undefined variable [0m[1mleaderboard[0m
    server.lua:127:36: accessing undefined variable [0m[1mround[0m
    server.lua:127:42: accessing undefined variable [0m[1mleaderboard[0m
    server.lua:131:8: accessing undefined variable [0m[1mleaderboard[0m
    server.lua:132:38: accessing undefined variable [0m[1mround[0m
    server.lua:132:44: accessing undefined variable [0m[1mleaderboard[0m
    server.lua:148:7: unused loop variable [0m[1mk[0m
    server.lua:153:1: setting non-standard global variable [0m[1mRoom[0m
    server.lua:153:8: accessing undefined variable [0m[1mclass[0m
    server.lua:168:22: accessing undefined variable [0m[1mleaderboard[0m
    server.lua:168:57: accessing undefined variable [0m[1mleaderboard[0m
    server.lua:169:18: accessing undefined variable [0m[1mround[0m
    server.lua:169:24: accessing undefined variable [0m[1mleaderboard[0m
    server.lua:171:22: accessing undefined variable [0m[1mleaderboard[0m
    server.lua:171:57: accessing undefined variable [0m[1mleaderboard[0m
    server.lua:172:18: accessing undefined variable [0m[1mround[0m
    server.lua:172:24: accessing undefined variable [0m[1mleaderboard[0m
    server.lua:185:10: mutating non-standard global variable [0m[1mRoom[0m
    server.lua:205:121: line is too long (165 > 120)
    server.lua:206:121: line is too long (196 > 120)
    server.lua:212:10: mutating non-standard global variable [0m[1mRoom[0m
    server.lua:222:10: mutating non-standard global variable [0m[1mRoom[0m
    server.lua:226:10: mutating non-standard global variable [0m[1mRoom[0m
    server.lua:231:1: line contains only whitespace
    server.lua:232:121: line is too long (338 > 120)
    server.lua:232:3: setting non-standard global variable [0m[1mmsg[0m
    server.lua:232:229: accessing undefined variable [0m[1mreplay_of_match_so_far[0m
    server.lua:233:121: line is too long (125 > 120)
    server.lua:234:121: line is too long (127 > 120)
    server.lua:235:33: accessing undefined variable [0m[1mmsg[0m
    server.lua:236:3: setting non-standard global variable [0m[1mmsg[0m
    server.lua:237:37: accessing undefined variable [0m[1mjson[0m
    server.lua:237:49: accessing undefined variable [0m[1mmsg[0m
    server.lua:238:13: accessing undefined variable [0m[1mmsg[0m
    server.lua:242:10: mutating non-standard global variable [0m[1mRoom[0m
    server.lua:244:7: unused loop variable [0m[1mk[0m
    server.lua:250:10: mutating non-standard global variable [0m[1mRoom[0m
    server.lua:257:23: accessing undefined variable [0m[1mlobby_state[0m
    server.lua:260:3: setting non-standard global variable [0m[1mmsg[0m
    server.lua:261:37: accessing undefined variable [0m[1mjson[0m
    server.lua:261:49: accessing undefined variable [0m[1mmsg[0m
    server.lua:262:13: accessing undefined variable [0m[1mmsg[0m
    server.lua:265:10: mutating non-standard global variable [0m[1mRoom[0m
    server.lua:277:9: unused loop variable [0m[1mk[0m
    server.lua:286:17: accessing undefined variable [0m[1mlobby_state[0m
    server.lua:291:10: setting non-standard global variable [0m[1mroomNumberToRoom[0m
    server.lua:299:43: trailing whitespace in a comment
    server.lua:300:1: setting non-standard global variable [0m[1mPlayerbase[0m
    server.lua:300:14: accessing undefined variable [0m[1mclass[0m
    server.lua:308:10: mutating non-standard global variable [0m[1mPlayerbase[0m
    server.lua:310:3: accessing undefined variable [0m[1mwrite_players_file[0m
    server.lua:313:10: mutating non-standard global variable [0m[1mPlayerbase[0m
    server.lua:318:5: accessing undefined variable [0m[1mwrite_players_file[0m
    server.lua:319:5: accessing undefined variable [0m[1mwrite_deleted_players_file[0m
    server.lua:326:10: setting non-standard global variable [0m[1mgenerate_new_user_id[0m
    server.lua:327:3: setting non-standard global variable [0m[1mnew_user_id[0m
    server.lua:327:17: accessing undefined variable [0m[1mcs_random[0m
    server.lua:328:26: accessing undefined variable [0m[1mnew_user_id[0m
    server.lua:329:19: accessing undefined variable [0m[1mnew_user_id[0m
    server.lua:333:1: setting non-standard global variable [0m[1mLeaderboard[0m
    server.lua:333:15: accessing undefined variable [0m[1mclass[0m
    server.lua:338:10: mutating non-standard global variable [0m[1mLeaderboard[0m
    server.lua:347:3: accessing undefined variable [0m[1mwrite_leaderboard_file[0m
    server.lua:351:10: mutating non-standard global variable [0m[1mLeaderboard[0m
    server.lua:352:76: trailing whitespace in a comment
    server.lua:359:121: line is too long (126 > 120)
    server.lua:360:7: unused loop variable [0m[1mk[0m
    server.lua:360:9: unused loop variable [0m[1mv[0m
    server.lua:366:10: accessing undefined variable [0m[1mplayerbase[0m
    server.lua:372:121: line is too long (136 > 120)
    server.lua:372:59: accessing undefined variable [0m[1mplayerbase[0m
    server.lua:375:121: line is too long (150 > 120)
    server.lua:375:45: accessing undefined variable [0m[1mplayerbase[0m
    server.lua:382:7: unused loop variable [0m[1mk[0m
    server.lua:382:30: line contains trailing whitespace
    server.lua:383:16: accessing undefined variable [0m[1mround[0m
    server.lua:388:1: setting non-standard global variable [0m[1mConnection[0m
    server.lua:388:14: accessing undefined variable [0m[1mclass[0m
    server.lua:388:32: shadowing upvalue [0m[1msocket[0m on line 1
    server.lua:405:10: mutating non-standard global variable [0m[1mConnection[0m
    server.lua:406:121: line is too long (124 > 120)
    server.lua:406:3: setting non-standard global variable [0m[1mstate[0m
    server.lua:407:1: line contains only whitespace
    server.lua:408:10: accessing undefined variable [0m[1mstate[0m
    server.lua:409:121: line is too long (124 > 120)
    server.lua:412:10: mutating non-standard global variable [0m[1mConnection[0m
    server.lua:414:18: accessing undefined variable [0m[1mjson[0m
    server.lua:427:11: accessing undefined variable [0m[1munpack[0m
    server.lua:434:10: mutating non-standard global variable [0m[1mConnection[0m
    server.lua:441:6: accessing undefined variable [0m[1mis_banned[0m
    server.lua:442:5: accessing undefined variable [0m[1mdeny_login[0m
    server.lua:444:5: accessing undefined variable [0m[1mdeny_login[0m
    server.lua:447:5: accessing undefined variable [0m[1mdeny_login[0m
    server.lua:448:5: setting non-standard global variable [0m[1msuccess[0m
    server.lua:452:36: accessing undefined variable [0m[1mplayerbase[0m
    server.lua:453:27: accessing undefined variable [0m[1mgenerate_new_user_id[0m
    server.lua:455:5: accessing undefined variable [0m[1mplayerbase[0m
    server.lua:460:14: accessing undefined variable [0m[1mplayerbase[0m
    server.lua:461:5: accessing undefined variable [0m[1mdeny_login[0m
    server.lua:463:10: accessing undefined variable [0m[1mplayerbase[0m
    server.lua:464:26: accessing undefined variable [0m[1mplayerbase[0m
    server.lua:465:5: accessing undefined variable [0m[1mplayerbase[0m
    server.lua:469:10: accessing undefined variable [0m[1mplayerbase[0m
    server.lua:473:5: accessing undefined variable [0m[1mdeny_login[0m
    server.lua:479:10: setting non-standard global variable [0m[1mdeny_login[0m
    server.lua:480:11: unused variable [0m[1mnew_violation_count[0m
    server.lua:481:15: unused variable [0m[1mport[0m
    server.lua:482:8: accessing undefined variable [0m[1mis_banned[0m
    server.lua:482:22: empty if branch
    server.lua:484:12: accessing undefined variable [0m[1mban_list[0m
    server.lua:485:7: mutating non-standard global variable [0m[1mban_list[0m
    server.lua:485:38: accessing undefined variable [0m[1mban_list[0m
    server.lua:486:7: mutating non-standard global variable [0m[1mban_list[0m
    server.lua:486:46: accessing undefined variable [0m[1mban_list[0m
    server.lua:488:7: mutating non-standard global variable [0m[1mban_list[0m
    server.lua:490:7: mutating non-standard global variable [0m[1mban_list[0m
    server.lua:492:5: mutating non-standard global variable [0m[1mban_list[0m
    server.lua:493:5: mutating non-standard global variable [0m[1mban_list[0m
    server.lua:494:55: line contains trailing whitespace
    server.lua:495:121: line is too long (140 > 120)
    server.lua:495:46: accessing undefined variable [0m[1mban_list[0m
    server.lua:495:95: accessing undefined variable [0m[1mban_list[0m
    server.lua:496:39: accessing undefined variable [0m[1mban_list[0m
    server.lua:500:10: setting non-standard global variable [0m[1munban[0m
    server.lua:501:13: unused variable [0m[1mport[0m
    server.lua:502:6: accessing undefined variable [0m[1mban_list[0m
    server.lua:503:5: mutating non-standard global variable [0m[1mban_list[0m
    server.lua:507:10: setting non-standard global variable [0m[1mis_banned[0m
    server.lua:509:8: accessing undefined variable [0m[1mban_list[0m
    server.lua:509:25: accessing undefined variable [0m[1mban_list[0m
    server.lua:515:10: mutating non-standard global variable [0m[1mConnection[0m
    server.lua:519:15: accessing undefined variable [0m[1mlobby_state[0m
    server.lua:527:10: mutating non-standard global variable [0m[1mConnection[0m
    server.lua:540:10: mutating non-standard global variable [0m[1mConnection[0m
    server.lua:549:3: accessing undefined variable [0m[1mclear_proposals[0m
    server.lua:561:10: mutating non-standard global variable [0m[1mConnection[0m
    server.lua:569:10: mutating non-standard global variable [0m[1mConnection[0m
    server.lua:582:10: mutating non-standard global variable [0m[1mRoom[0m
    server.lua:584:7: unused loop variable [0m[1mk[0m
    server.lua:591:10: mutating non-standard global variable [0m[1mRoom[0m
    server.lua:601:10: mutating non-standard global variable [0m[1mRoom[0m
    server.lua:606:11: value assigned to variable [0m[1moutcome[0m is unused
    server.lua:608:121: line is too long (131 > 120)
    server.lua:610:121: line is too long (123 > 120)
    server.lua:619:32: accessing undefined variable [0m[1mto_UTC[0m
    server.lua:620:121: line is too long (143 > 120)
    server.lua:637:121: line is too long (245 > 120)
    server.lua:650:1: line contains only whitespace
    server.lua:651:7: accessing undefined variable [0m[1mwrite_replay_file[0m
    server.lua:668:11: accessing undefined variable [0m[1madjust_ratings[0m
    server.lua:683:10: mutating non-standard global variable [0m[1mRoom[0m
    server.lua:689:121: line is too long (167 > 120)
    server.lua:689:12: accessing undefined variable [0m[1mplayerbase[0m
    server.lua:689:106: accessing undefined variable [0m[1mplayerbase[0m
    server.lua:702:7: line contains trailing whitespace
    server.lua:703:25: line contains trailing whitespace
    server.lua:707:10: setting non-standard global variable [0m[1madjust_ratings[0m
    server.lua:708:121: line is too long (126 > 120)
    server.lua:710:11: value assigned to variable [0m[1mcontinue[0m is overwritten on line 712 before use
    server.lua:712:15: setting non-standard global variable [0m[1mreasons[0m
    server.lua:716:121: line is too long (143 > 120)
    server.lua:716:20: accessing undefined variable [0m[1mleaderboard[0m
    server.lua:716:79: accessing undefined variable [0m[1mleaderboard[0m
    server.lua:716:142: line contains trailing whitespace
    server.lua:717:15: accessing undefined variable [0m[1mleaderboard[0m
    server.lua:718:30: accessing undefined variable [0m[1mplayerbase[0m
    server.lua:744:121: line is too long (121 > 120)
    server.lua:746:121: line is too long (139 > 120)
    server.lua:747:16: accessing undefined variable [0m[1mleaderboard[0m
    server.lua:748:16: accessing undefined variable [0m[1mleaderboard[0m
    server.lua:755:1: line contains only whitespace
    server.lua:770:121: line is too long (132 > 120)
    server.lua:777:21: accessing undefined variable [0m[1mplayerbase[0m
    server.lua:778:36: accessing undefined variable [0m[1mleaderboard[0m
    server.lua:779:49: accessing undefined variable [0m[1mleaderboard[0m
    server.lua:780:15: accessing undefined variable [0m[1mleaderboard[0m
    server.lua:781:36: accessing undefined variable [0m[1mleaderboard[0m
    server.lua:785:49: accessing undefined variable [0m[1mround[0m
    server.lua:786:49: accessing undefined variable [0m[1mround[0m
    server.lua:789:13: setting non-standard global variable [0m[1mmsg[0m
    server.lua:790:23: accessing undefined variable [0m[1mmsg[0m
    server.lua:793:41: accessing undefined variable [0m[1mreasons[0m
    server.lua:798:10: mutating non-standard global variable [0m[1mConnection[0m
    server.lua:798:23: unused argument [0m[1mself[0m
    server.lua:798:29: unused argument [0m[1mmessage[0m
    server.lua:806:10: mutating non-standard global variable [0m[1mConnection[0m
    server.lua:809:15: accessing undefined variable [0m[1mmake_panels[0m
    server.lua:810:44: line contains trailing whitespace
    server.lua:828:10: mutating non-standard global variable [0m[1mConnection[0m
    server.lua:831:15: accessing undefined variable [0m[1mmake_gpanels[0m
    server.lua:845:10: mutating non-standard global variable [0m[1mConnection[0m
    server.lua:846:13: accessing undefined variable [0m[1mjson[0m
    server.lua:886:7: accessing undefined variable [0m[1mpropose_game[0m
    server.lua:889:35: accessing undefined variable [0m[1mleaderboard[0m
    server.lua:891:27: accessing undefined variable [0m[1mroomNumberToRoom[0m
    server.lua:906:1: line contains only whitespace
    server.lua:921:1: line contains only whitespace
    server.lua:928:10: line contains trailing whitespace
    server.lua:930:1: line contains only whitespace
    server.lua:935:121: line is too long (129 > 120)
    server.lua:937:11: accessing undefined variable [0m[1mstart_match[0m
    server.lua:939:11: accessing undefined variable [0m[1mstart_match[0m
    server.lua:950:121: line is too long (131 > 120)
    server.lua:960:11: unused loop variable [0m[1mk[0m
    server.lua:970:10: mutating non-standard global variable [0m[1mConnection[0m
    server.lua:976:9: unused variable [0m[1midx[0m
    server.lua:999:7: setting non-standard global variable [0m[1mtotal_len[0m
    server.lua:1000:14: accessing undefined variable [0m[1mtotal_len[0m
    server.lua:1005:23: accessing undefined variable [0m[1mtotal_len[0m
    server.lua:1009:7: setting non-standard global variable [0m[1mres[0m
    server.lua:1010:41: accessing undefined variable [0m[1mtotal_len[0m
    server.lua:1012:33: accessing undefined variable [0m[1mres[0m
    server.lua:1013:57: accessing undefined variable [0m[1mtotal_len[0m
    server.lua:1014:53: accessing undefined variable [0m[1munpack[0m
    server.lua:1014:60: accessing undefined variable [0m[1mres[0m
    server.lua:1016:23: accessing undefined variable [0m[1mtotal_len[0m
    server.lua:1022:10: mutating non-standard global variable [0m[1mConnection[0m
    server.lua:1023:9: unused variable [0m[1mjunk[0m
    server.lua:1032:10: setting non-standard global variable [0m[1mbroadcast_lobby[0m
    server.lua:1036:16: accessing undefined variable [0m[1mlobby_state[0m
    server.lua:1060:121: line is too long (127 > 120)
    server.lua:1065:1: setting non-standard global variable [0m[1mplayerbase[0m
    server.lua:1065:14: accessing undefined variable [0m[1mPlayerbase[0m
    server.lua:1066:1: accessing undefined variable [0m[1mread_players_file[0m
    server.lua:1067:1: accessing undefined variable [0m[1mread_deleted_players_file[0m
    server.lua:1068:1: setting non-standard global variable [0m[1mleaderboard[0m
    server.lua:1068:15: accessing undefined variable [0m[1mLeaderboard[0m
    server.lua:1069:1: accessing undefined variable [0m[1mread_leaderboard_file[0m
    server.lua:1072:23: accessing undefined variable [0m[1mjson[0m
    server.lua:1072:35: accessing undefined variable [0m[1mplayerbase[0m
    server.lua:1073:31: accessing undefined variable [0m[1mjson[0m
    server.lua:1073:43: accessing undefined variable [0m[1mleaderboard[0m
    server.lua:1074:1: accessing undefined variable [0m[1mread_csprng_seed_file[0m
    server.lua:1075:4: accessing undefined variable [0m[1mcsprng_seed[0m
    server.lua:1078:1: accessing undefined variable [0m[1minitialize_mt_generator[0m
    server.lua:1078:25: accessing undefined variable [0m[1mcsprng_seed[0m
    server.lua:1079:1: accessing undefined variable [0m[1mseed_from_mt[0m
    server.lua:1079:14: accessing undefined variable [0m[1mextract_mt[0m
    server.lua:1080:1: setting non-standard global variable [0m[1mban_list[0m
    server.lua:1088:121: line is too long (136 > 120)
    server.lua:1091:121: line is too long (134 > 120)
    server.lua:1104:5: accessing undefined variable [0m[1mConnection[0m
    server.lua:1128:3: accessing undefined variable [0m[1mbroadcast_lobby[0m

Checking sound.lua                                [0m[31m[1m154 warnings[0m

    sound.lua:2:1: setting non-standard global variable [0m[1msupported_sound_formats[0m
    sound.lua:3:10: setting non-standard global variable [0m[1mset_volume[0m
    sound.lua:4:6: accessing undefined variable [0m[1mconfig[0m
    sound.lua:7:7: accessing undefined variable [0m[1mset_volume[0m
    sound.lua:15:10: setting non-standard global variable [0m[1mfind_sound[0m
    sound.lua:17:7: unused loop variable [0m[1mk[0m
    sound.lua:18:20: accessing undefined variable [0m[1mcheck_supported_extensions[0m
    sound.lua:26:10: setting non-standard global variable [0m[1mfind_generic_SFX[0m
    sound.lua:27:37: accessing undefined variable [0m[1msounds_dir[0m
    sound.lua:28:37: accessing undefined variable [0m[1mdefault_sounds_dir[0m
    sound.lua:29:10: accessing undefined variable [0m[1mfind_sound[0m
    sound.lua:32:10: setting non-standard global variable [0m[1mfind_character_SFX[0m
    sound.lua:33:37: accessing undefined variable [0m[1msounds_dir[0m
    sound.lua:34:37: accessing undefined variable [0m[1mdefault_sounds_dir[0m
    sound.lua:35:9: unused variable [0m[1mcur_dir_contains_chain[0m
    sound.lua:36:7: unused loop variable [0m[1mk[0m
    sound.lua:41:27: accessing undefined variable [0m[1mcheck_supported_extensions[0m
    sound.lua:42:50: line contains trailing whitespace
    sound.lua:43:10: accessing undefined variable [0m[1mconfig[0m
    sound.lua:46:27: accessing undefined variable [0m[1mcheck_supported_extensions[0m
    sound.lua:47:50: line contains trailing whitespace
    sound.lua:48:10: accessing undefined variable [0m[1mconfig[0m
    sound.lua:51:10: accessing undefined variable [0m[1mconfig[0m
    sound.lua:55:10: accessing undefined variable [0m[1mconfig[0m
    sound.lua:58:1: line contains only whitespace
    sound.lua:59:33: accessing undefined variable [0m[1mcheck_supported_extensions[0m
    sound.lua:61:10: accessing undefined variable [0m[1mconfig[0m
    sound.lua:64:121: line is too long (128 > 120)
    sound.lua:64:10: accessing undefined variable [0m[1mconfig[0m
    sound.lua:67:10: accessing undefined variable [0m[1mconfig[0m
    sound.lua:77:121: line is too long (128 > 120)
    sound.lua:78:10: setting non-standard global variable [0m[1mfind_music[0m
    sound.lua:80:121: line is too long (141 > 120)
    sound.lua:80:49: accessing undefined variable [0m[1mcheck_supported_extensions[0m
    sound.lua:80:87: accessing undefined variable [0m[1msounds_dir[0m
    sound.lua:82:20: accessing undefined variable [0m[1mcheck_supported_extensions[0m
    sound.lua:82:58: accessing undefined variable [0m[1msounds_dir[0m
    sound.lua:84:10: accessing undefined variable [0m[1mconfig[0m
    sound.lua:86:10: accessing undefined variable [0m[1mconfig[0m
    sound.lua:90:8: accessing undefined variable [0m[1mstages[0m
    sound.lua:91:121: line is too long (142 > 120)
    sound.lua:91:7: setting non-standard global variable [0m[1msound_set_overrides_default_sound_set[0m
    sound.lua:91:47: accessing undefined variable [0m[1mcheck_supported_extensions[0m
    sound.lua:91:85: accessing undefined variable [0m[1msounds_dir[0m
    sound.lua:91:108: accessing undefined variable [0m[1mstages[0m
    sound.lua:92:10: accessing undefined variable [0m[1msound_set_overrides_default_sound_set[0m
    sound.lua:93:24: accessing undefined variable [0m[1mcheck_supported_extensions[0m
    sound.lua:93:62: accessing undefined variable [0m[1msounds_dir[0m
    sound.lua:93:85: accessing undefined variable [0m[1mstages[0m
    sound.lua:95:121: line is too long (123 > 120)
    sound.lua:95:14: accessing undefined variable [0m[1mconfig[0m
    sound.lua:96:1: line contains only whitespace
    sound.lua:98:121: line is too long (130 > 120)
    sound.lua:98:14: accessing undefined variable [0m[1mconfig[0m
    sound.lua:102:121: line is too long (127 > 120)
    sound.lua:102:24: accessing undefined variable [0m[1mcheck_supported_extensions[0m
    sound.lua:102:62: accessing undefined variable [0m[1mdefault_sounds_dir[0m
    sound.lua:102:93: accessing undefined variable [0m[1mstages[0m
    sound.lua:104:121: line is too long (122 > 120)
    sound.lua:104:14: accessing undefined variable [0m[1mconfig[0m
    sound.lua:106:121: line is too long (129 > 120)
    sound.lua:106:14: accessing undefined variable [0m[1mconfig[0m
    sound.lua:111:12: accessing uninitialized variable [0m[1mfound_source[0m
    sound.lua:113:3: unreachable code
    sound.lua:117:10: setting non-standard global variable [0m[1mcheck_supported_extensions[0m
    sound.lua:118:7: unused loop variable [0m[1mk[0m
    sound.lua:118:30: accessing undefined variable [0m[1msupported_sound_formats[0m
    sound.lua:119:8: accessing undefined variable [0m[1mlove[0m
    sound.lua:121:16: accessing undefined variable [0m[1mlove[0m
    sound.lua:123:16: accessing undefined variable [0m[1mlove[0m
    sound.lua:130:10: setting non-standard global variable [0m[1massert_requirements_met[0m
    sound.lua:133:7: unused loop variable [0m[1mk[0m
    sound.lua:134:12: accessing undefined variable [0m[1msounds[0m
    sound.lua:138:12: accessing undefined variable [0m[1msounds[0m
    sound.lua:141:7: unused loop variable [0m[1mi[0m
    sound.lua:141:24: accessing undefined variable [0m[1mcharacters[0m
    sound.lua:142:9: unused loop variable [0m[1mk[0m
    sound.lua:142:28: accessing undefined variable [0m[1mrequired_char_SFX[0m
    sound.lua:143:14: accessing undefined variable [0m[1msounds[0m
    sound.lua:145:9: unused loop variable [0m[1mk[0m
    sound.lua:145:33: accessing undefined variable [0m[1mrequired_char_music[0m
    sound.lua:146:14: accessing undefined variable [0m[1msounds[0m
    sound.lua:152:18: accessing undefined variable [0m[1msounds[0m
    sound.lua:157:10: setting non-standard global variable [0m[1mstop_character_sounds[0m
    sound.lua:158:3: setting non-standard global variable [0m[1mdanger_music_intro_started[0m
    sound.lua:159:3: setting non-standard global variable [0m[1mdanger_music_intro_finished[0m
    sound.lua:160:3: setting non-standard global variable [0m[1mdanger_music_intro_playing[0m
    sound.lua:161:3: setting non-standard global variable [0m[1mnormal_music_intro_exists[0m
    sound.lua:162:3: setting non-standard global variable [0m[1mnormal_music_intro_started[0m
    sound.lua:163:3: setting non-standard global variable [0m[1mnormal_music_intro_finished[0m
    sound.lua:164:7: unused loop variable [0m[1mk[0m
    sound.lua:164:26: accessing undefined variable [0m[1mallowed_char_SFX[0m
    sound.lua:165:8: accessing undefined variable [0m[1msounds[0m
    sound.lua:166:7: accessing undefined variable [0m[1msounds[0m
    sound.lua:169:7: unused loop variable [0m[1mk[0m
    sound.lua:169:31: accessing undefined variable [0m[1mallowed_char_music[0m
    sound.lua:170:8: accessing undefined variable [0m[1msounds[0m
    sound.lua:171:7: accessing undefined variable [0m[1msounds[0m
    sound.lua:176:10: setting non-standard global variable [0m[1msound_init[0m
    sound.lua:177:3: setting non-standard global variable [0m[1mdefault_sounds_dir[0m
    sound.lua:178:3: setting non-standard global variable [0m[1msounds_dir[0m
    sound.lua:178:16: accessing undefined variable [0m[1mconfig[0m
    sound.lua:178:37: accessing undefined variable [0m[1mdefault_sounds_dir[0m
    sound.lua:180:3: setting non-standard global variable [0m[1mSFX_Fanfare_Play[0m
    sound.lua:181:3: setting non-standard global variable [0m[1mSFX_GameOver_Play[0m
    sound.lua:182:3: setting non-standard global variable [0m[1mSFX_GarbageThud_Play[0m
    sound.lua:183:3: setting non-standard global variable [0m[1msounds[0m
    sound.lua:185:18: accessing undefined variable [0m[1mfind_generic_SFX[0m
    sound.lua:186:14: accessing undefined variable [0m[1mfind_generic_SFX[0m
    sound.lua:187:14: accessing undefined variable [0m[1mfind_generic_SFX[0m
    sound.lua:188:18: accessing undefined variable [0m[1mfind_generic_SFX[0m
    sound.lua:189:18: accessing undefined variable [0m[1mfind_generic_SFX[0m
    sound.lua:190:18: accessing undefined variable [0m[1mfind_generic_SFX[0m
    sound.lua:191:19: accessing undefined variable [0m[1mfind_generic_SFX[0m
    sound.lua:193:9: accessing undefined variable [0m[1mfind_generic_SFX[0m
    sound.lua:194:9: accessing undefined variable [0m[1mfind_generic_SFX[0m
    sound.lua:195:9: accessing undefined variable [0m[1mfind_generic_SFX[0m
    sound.lua:204:3: setting non-standard global variable [0m[1mrequired_char_SFX[0m
    sound.lua:205:121: line is too long (131 > 120)
    sound.lua:206:3: setting non-standard global variable [0m[1mallowed_char_SFX[0m
    sound.lua:207:3: setting non-standard global variable [0m[1mrequired_char_music[0m
    sound.lua:208:3: setting non-standard global variable [0m[1mallowed_char_music[0m
    sound.lua:209:7: unused loop variable [0m[1mi[0m
    sound.lua:209:24: accessing undefined variable [0m[1mcharacters[0m
    sound.lua:210:5: mutating non-standard global variable [0m[1msounds[0m
    sound.lua:211:9: unused loop variable [0m[1mk[0m
    sound.lua:211:28: accessing undefined variable [0m[1mallowed_char_SFX[0m
    sound.lua:212:7: mutating non-standard global variable [0m[1msounds[0m
    sound.lua:212:44: accessing undefined variable [0m[1mfind_character_SFX[0m
    sound.lua:213:14: accessing undefined variable [0m[1msounds[0m
    sound.lua:215:11: mutating non-standard global variable [0m[1msounds[0m
    sound.lua:215:48: accessing undefined variable [0m[1mfind_character_SFX[0m
    sound.lua:216:48: line contains trailing whitespace
    sound.lua:217:11: mutating non-standard global variable [0m[1msounds[0m
    sound.lua:217:48: accessing undefined variable [0m[1mfind_character_SFX[0m
    sound.lua:221:5: mutating non-standard global variable [0m[1msounds[0m
    sound.lua:222:9: unused loop variable [0m[1mk[0m
    sound.lua:222:33: accessing undefined variable [0m[1mallowed_char_music[0m
    sound.lua:223:7: mutating non-standard global variable [0m[1msounds[0m
    sound.lua:223:51: accessing undefined variable [0m[1mfind_music[0m
    sound.lua:227:5: mutating non-standard global variable [0m[1msounds[0m
    sound.lua:229:7: mutating non-standard global variable [0m[1msounds[0m
    sound.lua:229:45: accessing undefined variable [0m[1mfind_generic_SFX[0m
    sound.lua:232:3: accessing undefined variable [0m[1massert_requirements_met[0m
    sound.lua:233:1: line contains only whitespace
    sound.lua:234:3: accessing undefined variable [0m[1mlove[0m
    sound.lua:234:24: accessing undefined variable [0m[1mconfig[0m
    sound.lua:235:3: accessing undefined variable [0m[1mset_volume[0m
    sound.lua:235:14: accessing undefined variable [0m[1msounds[0m
    sound.lua:235:26: accessing undefined variable [0m[1mconfig[0m
    sound.lua:236:3: accessing undefined variable [0m[1mset_volume[0m
    sound.lua:236:14: accessing undefined variable [0m[1msounds[0m
    sound.lua:236:28: accessing undefined variable [0m[1mconfig[0m
    sound.lua:236:52: line contains trailing whitespace

Checking stridx.lua                               [0m[31m[1m2 warnings[0m

    stridx.lua:17:10: setting undefined field [0m[1msplit[0m of global [0m[1mstring[0m
    stridx.lua:18:9: variable [0m[1msep[0m was previously defined as an argument on line 17

Checking timezones.lua                            [0m[31m[1m9 warnings[0m

    timezones.lua:2:10: setting non-standard global variable [0m[1mget_timezone[0m
    timezones.lua:6:1: setting non-standard global variable [0m[1mtimezone[0m
    timezones.lua:6:12: accessing undefined variable [0m[1mget_timezone[0m
    timezones.lua:9:10: setting non-standard global variable [0m[1mget_tzoffset[0m
    timezones.lua:29:10: setting non-standard global variable [0m[1mget_timezone_offset[0m
    timezones.lua:35:1: setting non-standard global variable [0m[1mtzoffset[0m
    timezones.lua:35:12: accessing undefined variable [0m[1mget_timezone_offset[0m
    timezones.lua:37:10: setting non-standard global variable [0m[1mto_UTC[0m
    timezones.lua:38:29: accessing undefined variable [0m[1mtzoffset[0m

Checking util.lua                                 [0m[31m[1m28 warnings[0m

    util.lua:2:30: accessing undefined variable [0m[1munpack[0m
    util.lua:8:10: setting non-standard global variable [0m[1mbound[0m
    util.lua:15:10: setting non-standard global variable [0m[1mwrap[0m
    util.lua:20:10: setting non-standard global variable [0m[1mmap[0m
    util.lua:29:10: setting non-standard global variable [0m[1mmap_dict[0m
    util.lua:37:10: setting non-standard global variable [0m[1mmap_inplace[0m
    util.lua:44:10: setting non-standard global variable [0m[1mmap_dict_inplace[0m
    util.lua:52:10: setting non-standard global variable [0m[1mreduce[0m
    util.lua:68:10: setting non-standard global variable [0m[1mcar[0m
    util.lua:72:10: setting non-standard global variable [0m[1mcdr[0m
    util.lua:77:10: setting non-standard global variable [0m[1mprocat[0m
    util.lua:86:10: setting non-standard global variable [0m[1mspairs[0m
    util.lua:101:10: setting non-standard global variable [0m[1muniformly[0m
    util.lua:105:10: setting non-standard global variable [0m[1mcontent_equal[0m
    util.lua:109:7: unused loop variable [0m[1mi[0m
    util.lua:121:10: setting non-standard global variable [0m[1mdeep_content_equal[0m
    util.lua:125:7: unused loop variable [0m[1mi[0m
    util.lua:127:14: accessing undefined variable [0m[1mdeep_content_equal[0m
    util.lua:136:10: setting non-standard global variable [0m[1mshallowcpy[0m
    util.lua:165:10: setting non-standard global variable [0m[1mdeepcpy[0m
    util.lua:173:10: setting non-standard global variable [0m[1mround[0m
    util.lua:181:1: setting non-standard global variable [0m[1mbase64encode[0m
    util.lua:181:16: accessing undefined variable [0m[1mprocat[0m
    util.lua:182:1: setting non-standard global variable [0m[1mbase64decode[0m
    util.lua:185:3: mutating non-standard global variable [0m[1mbase64decode[0m
    util.lua:185:16: accessing undefined variable [0m[1mbase64encode[0m
    util.lua:188:5: mutating non-standard global variable [0m[1mbase64decode[0m
    util.lua:188:18: accessing undefined variable [0m[1mbase64encode[0m

Total: [0m[31m[1m2770[0m warnings / [0m[0m[1m0[0m errors in 25 files
