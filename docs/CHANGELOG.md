# 1.16.0 - 2026-12-22
## Added
- Sister Novitiate Category
    - Mace of the Righteousness fire bong (options for light and heavy) [*]
- Melee Impact
    - Rotten Armor for blunt, sword, and knife
    - Rotten Armor is `disgustingly_resilient`

# 1.15.0 - 2026-12-05
## Added
- UI Category
    - Elite killed [*]
    - Specialist killed [*]
## Changed
- Moved sounds to UI category
    - Psyker Kill Indicators
    - Misc UI sounds

# 1.14.0 - 2026-12-04
## Added
- Psyker Staff Charging
    - Voidblast/Trauma [*]
    - Inferno [*]
    - Electrokinetic (Shared with other Psyker electric effects) [*]
    - Voidstrike [*]
- Force Greatsword Ready
    - Half Charge [*]
    - Full Charge [*]
    - Loop [*]
- Psyker Kill Indicators
    - Psyker Death [*]
    - Force 2D [*]

# 1.13.0 - 2026-10-20
## Added
- Explosions category
    - Frag [*]
    - Frag Ogryn [*]
    - Barrel (and overload) [*]
    - Flame barrel [*]
    - Explosive reverb [*]
    - Explosive reverb (small) [*]
    - Explosive reverb (huge) [*]
## Developer
- Removed manual version logging
    - DMF does this natively now
    - The only purpose was to make sure users had this mod updated, and if the DMF logging is not in the log, I think it's safe to assume they just need to update everything
    - Makes it less tedious to maintain multiple version numbers
    
# 1.12.0 - 2026-09-13
## Added
- Muted Sounds
    - Miscellaneous - Crit Indicator [*]

# 1.11.0 - 2026-09-01
## Added
- Warnings enabled options
    - These will validate your mod settings on startup and after closing the Mod Options menu
    - Some settings have unintuitive interactions for technical reasons
    - These settings will alert you when that happens
    - Each known case will have its own checkbox
- Warning for Integrated Refraction Shield Settings
- Muted Sounds
    - Miscellaneous - UI Click [*]
## Fixed
- Refractor Shield play not muting
- Refractor Shield infinite loop bug
    - Directly because of the first
    - "Play" consists of two parts: the intial *vwoooop* and then the *kkkrzzzt* all the way through
    - The active buzzing plays until the "stop" event occurs
    - By muting the stop event but allowing the start to play, the "active" part never ends until restart or you unmute Stop and let it stop

# 1.10.0 - 2026-08-30
## Added
- Skitarii
    - Integrated Refraction Emitter (Start) [*]
    - Integrated Refraction Emitter (Stop) [*]

# 1.9.0 - 2026-08-30
## Added
- Hound subgroup
    - Arbites dog footstep [*]
    - Arbites dog scuff [*]
    - Arbites dog attack [*]
    - Arbites dog bark [*]
    - Arbites dog bite [*]
    - Enemy hound breaths [*]
    - Enemy hound barks [*]
    - Enemy hound footstep [*]
    - Enemy hound wave stinger [*]
    - Enemy hound group [*]
- Bolter shot flyby [*]
- Plasma shot flyby [*]
- Everything [*]

# 1.8.0 - 2026-08-29
- Added new sounds
    - Skitarii ability discharge bzzt - Not on by default
    - Skitarii Voltaic Emitter buzzing after using 2+ charges (Start and stop) - Not on by default

# 1.7.0 - 2026-08-26
- Added new sounds
    - Purgatus Staff left click (start and stop) - Not on by default
    - Purgatus Staff right click - Not on by default
    - Psyker "Smite" (Force Sword Blocking)
    - Servo Skull lasbeam (chargeup and firing) - Not on by default
- Fixed missing localization for empower item

# 1.6.0 - 2026-08-25
- Added new sounds
    - Force Staff Primary - the actual shooting sound and the light buzz of the projectile
    - Warp peril warnings
- Restructured Mod Options
    - Options are categorized by theme
    - Group labels are toggleble to hide sub-options (requires DMF 26.08.x+)
    - Updated some options to localize from the game as a stopgap for translation
- Refactored [array access](https://dmf-docs.darkti.de/#/Fatshark-%E2%80%90-Lua-Optimizing-Guide?id=prefer-numeric-for-loops-over-ipairs-to-iterate-over-arrays)
- Added info.json metadata support

# 1.5.0 - 2026-07-25
- Added mute for Psyker staffs explosion (Voidblast + Voidstrike) `play_explosion_force_med*`
- Refactored table creation to be [more efficient](https://dmf-docs.darkti.de/#/Fatshark-%E2%80%90-Lua-Optimizing-Guide?id=specify-the-shape-of-tables-at-creation)

# 1.4.0 - 2026-07-08
- Added support for Simple Audio (SA)
- Added
    - Shock Maul hit `play_powermaul_1h_hit` (not disabled by default)
    - Melee Hits, blunt heavy `*melee_hits_blunt_heavy` (not disabled by default)
- Option tooltips include tags


# v1.3.0
2026-06-06

- Added Arbites Shock Maul swing effects
    - These use the `play_psyker_chain_lightning_hit` sounds for the direct shock effect
    - Empty swings use `play_shockmaul_1h_p2_swing`, with a heavy variant
- Added support for blunt Bulwark Shield hit (`melee_hits_blunt_shield`)
- Updated `melee_hits_armor_blunt` to account for the event without `play_` at the start

# v1.2.0
2026-03-20

- Added player coughing from gas
    - such as `play_veteran_female_a__vce_coughing_ends`
    - Applies for beginning/ending coughs for all player voices
- Prevented some options from being disabled by default
    - axe light/heavy generic hit
    - unarmored generic/lasgun hit
- Refactored code to keep Mod Options in order (this drove me crazy and genuinely made me not want to use my own mod lmaooo)

# v1.1.0
2026-03-18

- Added more sounds
    - Axe melee impacts
        - `play_melee_hits_axe_res`
        - `play_melee_hits_axe_light`
        - `play_melee_hits_axe_heavy`
    - Lasbeam Cracks
        - `play_weapon_lasgun_crack_beam_nearby`
        - `play_weapon_lasgun_crack_beam_imperial_guards`
        - `play_weapon_lasgun_crack_beam_nearby_husk`
    - Ranged Hits
        - Armored: `play_bullet_hits_gen_armored` and `play_bullet_hits_laser_armored`, plus the ones that end in things such as `_reduced` and `_death` 
        - Unarmoed: ditto but unarmored
    - Penance Reward claiming
- Added localization for these sound types
- Reorganized code to be visually separated

# v1.0.3
2025-12-16

- Fixed missing localizations from incorrect key names

# v1.0.2
2025-12-16

Nexus Release

- AML support

# v1.0.1
2025-12-15

- Added missing localizations
- Renamed some keys from internal usage because I remembered I could just do that AND THERE'S NOBODY WHO CAN STOP ME AHAHAHAHA

# v1.0.0
2025-12-14

- Initial upload
- Using the Audio Plugin, silences certain impact sounds
    - Force Staff Primary Fire
    - Reduced damage vs Flak/Carapace
    - Completely negated damage (Carapace, Bulwark Shields, idk what else does this)