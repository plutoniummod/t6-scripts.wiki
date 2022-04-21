There are many different variables that can be altered from a custom script because they are global(level) variables.
This page will go over them so allowing you to get an idea of what you can easily tweak by setting a value.

## Zombie Vars

Zombie vars are initialized and set by ```maps/mp/zombies/_zm_utility::set_zombie_var( var, value, is_float, column, is_team_based )``` and are stored in an array called level.zombie_vars. The ```is_team_based``` argument indicates whether the zombie var is also an array where each team gets a different value. Zombie vars are also used to store powerup values. Zombie vars are useful for storing and accessing data controlling certain aspects of the game.

A list of all zombie vars and their default values is below.

```
Team Vars:
level.zombie_vars[ "allies" ][ "zombie_insta_kill" ] = 0; //Stores whether insta kill powerup effect is currently active for the allies team.
level.zombie_vars[ "allies" ][ "zombie_point_scalar" ] = 1; //Stores the current points multiplier for the allies team.
level.zombie_vars[ "allies" ][ "zombie_powerup_insta_kill_on" ] = 0; //Stores whether insta kill is active for the allies team for hud purposes.
level.zombie_vars[ "allies" ][ "zombie_powerup_insta_kill_time" ] = 30; //Stores the current duration of an insta kill powerup for the allies team. Manually setting this won't change the effective duration.
level.zombie_vars[ "allies" ][ "zombie_powerup_point_doubler_on" ] = 0; //Stores whether double points is active for the allies team for hud purposes.
level.zombie_vars[ "allies" ][ "zombie_powerup_point_doubler_time" ] = 30; //Stores the current duration of a double points powerup for the allies team. Manually setting this won't change the effective duration.
level.zombie_vars[ "axis" ][ "zombie_insta_kill" ] = 0; //Stores whether insta kill powerup effect is currently active for the axis team.
level.zombie_vars[ "axis" ][ "zombie_point_scalar" ] = 1; //Stores the current points multiplier for the axis team.
level.zombie_vars[ "axis" ][ "zombie_powerup_insta_kill_on" ] = 0; //Stores whether insta kill is active for the axis team for hud purposes.
level.zombie_vars[ "axis" ][ "zombie_powerup_insta_kill_time" ] = 30; //Stores the current duration of an insta kill powerup for the axis team. Manually setting this won't change the effective duration.
level.zombie_vars[ "axis" ][ "zombie_powerup_point_doubler_on" ] = 0; //Stores whether double points is active for the axis team for hud purposes.
level.zombie_vars[ "axis" ][ "zombie_powerup_point_doubler_time" ] = 30; //Stores the current duration of a double points powerup for the axis team. Manually setting this won't change the effective duration.

Normal Vars:
level.zombie_vars[ "below_world_check" ] = -1000; //If an actor goes below this value in the z coordinate that zombie will be respawned.
level.zombie_vars[ "dog_fire_trail_percent" ] = 50;
level.zombie_vars[ "game_start_delay" ] = 0;
level.zombie_vars[ "penalty_died" ] = 0.0;
level.zombie_vars[ "penalty_downed" ] = 0.05;
level.zombie_vars[ "penalty_no_revive" ] = 0.1;
level.zombie_vars[ "spectators_respawn" ] = 1;
level.zombie_vars[ "starting_lives" ] = 0;
level.zombie_vars[ "zombie_ai_per_player" ] = 6;
level.zombie_vars[ "zombie_between_round_time" ] = 10;
level.zombie_vars[ "zombie_drop_item" ] = 0;
level.zombie_vars[ "zombie_flame_dmg_point_delay" ] = 500;
level.zombie_vars[ "zombie_health_increase" ] = 100;
level.zombie_vars[ "zombie_health_increase_multiplier" ] = 0.1;
level.zombie_vars[ "zombie_health_start" ] = 150;
level.zombie_vars[ "zombie_intermission_time" ] = 15;
level.zombie_vars[ "zombie_max_ai" ] = 24;
level.zombie_vars[ "zombie_move_speed_multiplier" ] = 8;
level.zombie_vars[ "zombie_move_speed_multiplier_easy" ] = 2;
level.zombie_vars[ "zombie_new_runner_interval" ] = 10;
level.zombie_vars[ "zombie_perk_cost" ] = 2000;
level.zombie_vars[ "zombie_perk_juggernaut_health" ] = 250;
level.zombie_vars[ "zombie_perk_juggernaut_health_upgrade" ] = 190;
level.zombie_vars[ "zombie_powerup_bonfire_sale_on" ] = 0;
level.zombie_vars[ "zombie_powerup_bonfire_sale_time" ] = 30;
level.zombie_vars[ "zombie_powerup_drop_increment" ] = 2000;
level.zombie_vars[ "zombie_powerup_drop_max_per_round" ] = 4;
level.zombie_vars[ "zombie_powerup_fire_sale_on" ] = 0;
level.zombie_vars[ "zombie_powerup_fire_sale_time" ] = 30;
level.zombie_vars[ "zombie_score_bonus_burn" ] = 10;
level.zombie_vars[ "zombie_score_bonus_head" ] = 50;
level.zombie_vars[ "zombie_score_bonus_melee" ] = 80;
level.zombie_vars[ "zombie_score_bonus_neck" ] = 20;
level.zombie_vars[ "zombie_score_bonus_torso" ] = 10;
level.zombie_vars[ "zombie_score_damage_light" ] = -1000;
level.zombie_vars[ "zombie_score_damage_normal" ] = -1000;
level.zombie_vars[ "zombie_score_kill_1p_team" ] = -1000;
level.zombie_vars[ "zombie_score_kill_1player" ] = -1000;
level.zombie_vars[ "zombie_score_kill_2p_team" ] = -1000;
level.zombie_vars[ "zombie_score_kill_2player" ] = -1000;
level.zombie_vars[ "zombie_score_kill_3p_team" ] = -1000;
level.zombie_vars[ "zombie_score_kill_3player" ] = -1000;
level.zombie_vars[ "zombie_score_kill_4p_team" ] = -1000;
level.zombie_vars[ "zombie_score_kill_4player" ] = -1000;
level.zombie_vars[ "zombie_spawn_delay" ] = -1000;
level.zombie_vars[ "zombie_timer_offset" ] = -1000;
level.zombie_vars[ "zombie_timer_offset_interval" ] = -1000;
level.zombie_vars[ "zombie_use_failsafe" ] = -1000;
level.zombie_vars[ "zombify_player" ] = -1000;
```