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
level.zombie_vars[ "below_world_check" ] = -1000;
level.zombie_vars[ "below_world_check" ] = -1000;
level.zombie_vars[ "below_world_check" ] = -1000;
level.zombie_vars[ "below_world_check" ] = -1000;
level.zombie_vars[ "below_world_check" ] = -1000;
level.zombie_vars[ "below_world_check" ] = -1000;
level.zombie_vars[ "below_world_check" ] = -1000;
level.zombie_vars[ "below_world_check" ] = -1000;
level.zombie_vars[ "below_world_check" ] = -1000;
level.zombie_vars[ "below_world_check" ] = -1000;
level.zombie_vars[ "below_world_check" ] = -1000;
level.zombie_vars[ "below_world_check" ] = -1000;
level.zombie_vars[ "below_world_check" ] = -1000;
level.zombie_vars[ "below_world_check" ] = -1000;
level.zombie_vars[ "below_world_check" ] = -1000;
level.zombie_vars[ "below_world_check" ] = -1000;
level.zombie_vars[ "below_world_check" ] = -1000;
level.zombie_vars[ "below_world_check" ] = -1000;
level.zombie_vars[ "below_world_check" ] = -1000;
level.zombie_vars[ "below_world_check" ] = -1000;
level.zombie_vars[ "below_world_check" ] = -1000;
level.zombie_vars[ "below_world_check" ] = -1000;
level.zombie_vars[ "below_world_check" ] = -1000;
level.zombie_vars[ "below_world_check" ] = -1000;
level.zombie_vars[ "below_world_check" ] = -1000;
level.zombie_vars[ "below_world_check" ] = -1000;
level.zombie_vars[ "below_world_check" ] = -1000;
level.zombie_vars[ "below_world_check" ] = -1000;
level.zombie_vars[ "below_world_check" ] = -1000;
```