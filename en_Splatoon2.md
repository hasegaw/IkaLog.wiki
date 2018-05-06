# Splatoon 2 Support

## What is done

Note: Under development - Now we focus JA version only

| category | scene | items | status | remarks |
|----------|-------|-------|--------|---------|
| Lobby | - | - | - |
| Game | go_sign |  |  | Read timer value rather than detecting "Go!" message? |
| Game | low_ink |  | done | Detect player's "low ink!" status |
| Game | dead | code  | done | | |
| Game | dead | cause of death ML | Need update |
| Game | finish |  | done | |
| Game | in_game |  | | |
| Game | kill |  | done | |
| Game | map |  | done | Detect map scene ("X" button in the battle) |
| Game | paint_tracker | code | done | |
| Game | paint_tracker | ML | partial | Need new feature extraction method |
| Game | inklings_tracker |  |  | Need new feature extraction method |
| Game | ranked_battle_events | Cram Blitz | done | Using old image matching method |
| Game | ranked_battle_events | Rainmaker | done | Using old image matching method |
| Game | ranked_battle_events | Splat Zones | done | Using old image matching method |
| Game | ranked_battle_events | Tower Control | Partical | Using old image matching method<br>No checkpoint detections yet. |
| Game | ranked_battle_events | Tower Control: Checkpoints | | Need samples |
| Game | special_weapon_activiation | code | done | |
| Game | special_weapon_activiation | ML | Need update | |
| Game | start: stage | code | done | |
| Game | start: stage | ML | partial | Need update |
| Game | start: rule | code | done | |
| Game | start: rule | ML | partial | Need update |
| Game | sub_weapon |  | WIP | |
| result | judge | Win/Lose detection | done |  |
| result | scoreboard | numbers classification | done | ML models needs to be updated |
| result | scoreboard | weapons classification | - | ML models needs to be generated |
| salmon_run | count | Read the egg count | done |  | ML models needs to be updated |
| salmon_run | game_over | | done | Detect failure of salmon run games |
| salmon_run | game_start | code | done | Detect start of salmon run games |
| salmon_run | game_start | ML | Need update |  |
| salmon_run | mr_grizz | code | done | Detect Mr. Grizz's directions, and trigger events |
| salmon_run | mr_grizz | ML | Need update |  |
| salmon_run | norma | code | done | Detect how many eggs needed in the wave. |
| salmon_run | norma | ML | Need update |  |
| salmon_run | player_status | code | Partial | Detect each players' status (dead or alive, weapon type) |
| salmon_run | player_status | ML | Need update |  |
| salmon_run | result | code | Partial | Detect scoreboard | 
| salmon_run | result | ML | Needs update |  |
| salmon_run | session | | done? | Manages salmon_run scenes (enable/disable scenes) |
| salmon_run | wave_finish | code | done | Detect finish of the wave |
| salmon_run | wave_finish | ML | done | |
| salmon_run | wave_start | code | done | Detect start of the wave |
| salmon_run | wave_start | ML | done | |
| salmon_run | weapon_specified | code | Partial | |
| salmon_run | weapon_specified | ML | Need update | |