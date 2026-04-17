# Admin CMDS

`/admin` - pulls up the admin menu (used for moderation/fun stuff)

`!map <mapname?>` - switches to map of choice. If no map name specified, pulls up (incomplete) menu of maps to switch to (use `!nominate` for full list)

`!sm_gravity <player|"@all"> <float > 0.0>` - sets players gravity (use this instead of the admin menu)

`!sm_cvar <convar> <value>` - sets a convar to the specified value

# ConVars

## Bots

### Vanilla
`fof_sv_bot_slotpct <0.0 < float < 1.0>` - controls the number of bots spawned in

`fof_bot_forceweapon <weapon>` - forces bots to use a particular weapon

### BotShuffler
https://github.com/fofscarfy/FoF-BotShuffler

Plugin for managing custom bots on future rounds

`botshuffler_forceteam <-1|0|2|3|4|5|6>` *(default `0`)* - controls teams of bots in future rounds:
- -1: Balanced
- 0: Bot Prefereince
- 2: Vigilantes
- 3: Desperados
- 4: Bandidos
- 5: Rangers
- 6: Zombies *NOTE if you use zombies you will need to get rid of them with `fof_sv_bot_slotpct`*

`botshuffler_bosschance <0.0 < float < 1.0>` *(default 0.05)* - controls the odds of each bot being a "BOSS" variant

## Gameplay

### Vanilla
`fof_sv_force_weapons <0/1>` - forces players to spawn with specific weapons/loadouts while on.

`fof_sv_force_weapons_list <weapons>` *(`""` for no weapons)* - specifies which weapons to force in comma separated list (ex. `"weapon_volcanic,weapon_machete"`)

### Damage Edit
*(No Link)*

Scales and adds damage to base damage

`sm_damageedit_enabled <0|1>` - enables the plugin

`sm_damageedit_mult <float>` - scales the base damage by the specified amount

`sm_damageedit_add <float>` - adds the specified value to the damage (after scaling)

### Prop Drops
https://github.com/fofscarfy/FoF-PropDrops

https://github.com/fofscarfy/FoF-MoneyDrops

Lets props drop weapons when broken

`propdrops_enabled <0|1>` - enables the plugin

`propdrops_preset <balanced|moneyBags|moneyBalanced|chaos|extraChaos>` - adjusts the loot table used by propdrops

### Train Speed
*(No Link)*

Changes the train speed

`fof_rebellion_trainModEnabled <0|1>` - enables the plugin

`fof_rebellion_trainSpeed <float>` - adjusts speed of the train

`fof_rebellion_trainBank <float>` - adjusts train banking around turns

## Movement

### FoF Walk
https://github.com/fofscarfy/FoF-Walking

Enables a janky way to reimplement walking (can be overloaded for sprinting) by holding the walk key.

`fofwalk_enabled <0|1>` - enables the plugin

`fofwalk_movespeed <float>` - sets your max speed when you hold shift (set really high for sprinting, like `9999999999999.9`)

### Horse Jump
https://github.com/fofscarfy/FoF-HorseJump

Enables the ability to jump on horses

`horsejump_enabled <0|1>` - enables jumping on horses

`horsejump_jumpheight <float>` *(default `350.0`)* - adjusts how high the jumps height

### All Slide Jumpmaster
https://github.com/fofscarfy/FoF-All-Slide-Jumpmaster

Turns on slide and jumpmaster for all player

`sm_asj_enabled <0|1>` - enables the plugin

## Weapons

### Jetpack Gun
https://github.com/fofscarfy/FoF-JetpackGun

Boosts players if they shoot the specified gun downward

`jetpackgun_enabled <0|1>` - enables the plugin

`jetpackgun_weapon <gun>` *(default `weapon_hammerless`)* - sets which gun applies the boost

`jetpackgun_force <float>` *(default `250.0`)* - sets vertical force applied to player

`jetpackgun_viewAngle <angle>` *(default `70.0`)* - sets the minimum angle to get a boost

### Drunk Gun
*(Unpublished)*

Makes enemy players drunk when you shoot them

`drunkgun_enabled <0|1>` - enables the plugin

`drunkgun_weapon <gun>` *(default `weapon_remington_army`)* - sets which gun applies drunkness

`drunkgun_drunktime <float>` *(default `5.0`)* - sets how long players are drunk for

`drunkgun_damagemult <float>` *(default `0.9`)* - damage scale for weapon that applies drunkness

### Rebound Gun
*(Unpublished)*

Draws players towards you when you shoot them

`reboundgun_enabled <0|1>` - enables the plugin

`reboundgun_weapon <gun>` *(default `weapon_carbine`)* - sets which gun draws players in

`reboundgun_damage <float>` *(default `50.0`)* - sets flat damage for the weapon

### Grapple Gun
*(Unpublished)*

Launches the shooter towards the target

`grapplegun_enabled <0|1>` - enables the plugin

`grapplegun_weapon <gun>` *(default `weapon_deringer`)* - sets which weapon launches the player towards the target

`grapplegun_damage <float>` *(default `50.0`)* - sets flat damage for the weapon

### Fus Ro Dah
https://github.com/fofscarfy/FoF-FusRoDah

Enables Fus Ro Dah when players hit the walk bind

`frd_enabled <0|1>` - enables the plugin

`frd_cooldown <float>` *(default `10.0`)* - sets how long you need to wait between shouts

### Super Kick
https://github.com/CrimsonTautology/sm-super-kick

Kicks people really far

`sm_super_kick <0|1>` - enables the plugin

### CoD Crossbow
https://github.com/fofscarfy/FoF-CoD-Crossbow

Makes arrows behave like the crossbow from Call of Duty

`codcrossbow_enabled <0|1>` - enables the plugin

`codcrossbow_weapon <arrow|arrow_black|x_arrow>` *(default `arrow_black`)* - sets which type of bow/arrow has the crossbow behavior


# Appendix

### Weapons
- weapon_knife
- weapon_hammerless
- weapon_deringer
- weapon_whiskey
- weapon_axe
- weapon_bow
- weapon_volcanic
- weapon_coltnavy
- weapon_dynamite
- weapon_remington_army
- weapon_maresleg
- weapon_carbine
- weapon_sawedoff_shotgun
- weapon_schofield
- weapon_henryrifle
- weapon_dynamite_black
- weapon_coachgun
- weapon_peacemaker
- weapon_bow_black
- weapon_spencer
- weapon_machete
- weapon_dynamite_belt
- weapon_walker
- weapon_sharps
- weapon_shotgun
- weapon_ghostgun
- weapon_xbow