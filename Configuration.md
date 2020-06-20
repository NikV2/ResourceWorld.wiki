```yaml
# +----------------------------------------------------------------------------------------------+
# |                                                                                              |
# |                                         Resource World                                       |
# |                                                                                              |
# |                               Discord: https://discord.gg/m7j2Y9H                            |
# |                                                                                              |
# |                                           Author: Nik                                        |
# |                                                                                              |
# +----------------------------------------------------------------------------------------------+

settings:
  check_for_updates: true
  # When a Resource World Reset happens, The plugin will Automatically Teleport all players
  # To the Spawn point of the World below. (Use the World where your Server's Spawn is)
  main_spawn_world: world
  # If a player leaves the server inside a Resource World he'll be teleported back to spawn by default
  teleport_to_spawn_on_quit: true
world:
  settings:
  # World Settings.
    enabled: true
    # World Name must NOT be: world , world_nether , world_the_end
    world_name: resource_world
    generate_structures: true
    # Available World Types: NORMAL , FLAT , LARGE_BIOMES , AMPLIFIED.
    world_type: NORMAL
    # Available Environments: NORMAL , NETHER , THE_END.
    environment: NORMAL
    # Would you like the Resource World to use a Seed of your choice?
    custom_seed:
      enabled: false
      seed: -686298914
    # Would you like the Resource World to have a Custom World Border?
    world_border:
      enabled: true
      size: 4500
    # Choose whether or not you wan't PvP to be enabled inside the Resource World.
    allow_pvp: true
    always_day: false
    disable_suffocation_damage: true
    disable_drowning_damage: true
    disable_explosion_damage: false
    # Options: EASY , NORMAL , HARD , PEACEFUL.
    difficulty: NORMAL
    keep_inventory_on_death: false
    # Should the Resource World auto Generate chunks around the main Spawn Area? (Not Recommended)
    keep_spawn_loaded: false
    # Would you like to allow Rain , Snow , Thunderstorms inside the Resource World?
    weather_storms: true
    # Would you like the Resource World to Automatically Reset?
    automated_resets:
      enabled: false
      # The Interval between Resource World Resets. (In Hours)
      interval: 8
      # Do you wan't the plugin to store the remaining reset time once the server shuts down? and use the remaining time once it starts up again?
      store_time_on_shutdown: true
    disable_entity_spawning: false
    # Entity Spawning Settings, Higher values = More mobs.
    entities:
      max_animals: 45
      max_monsters: 35
      max_ambient_entities: 5
    # Would you like specific Blocks to regenerate after being broken by a player?
    block_regeneration:
      enabled: true
      prevent_placing: true
      # Delay is in Minutes
      regeneration_delay: 30
      blocks:
      - DIAMOND_ORE
      - GOLD_ORE
      - EMERALD_ORE
      - REDSTONE_ORE
      - COAL_ORE
      - IRON_ORE
      - LAPIS_ORE
    # Execute specific commands after the world generates
    commands_after_reset:
      enabled: false
      commands:
      # Titles and Subtitles by default
      - title @p title {"text":"The Resource World","color":"green"}
      - title @p subtitle {"text":"Has been Reset!","color":"green"}
nether_world:
  settings:
    enabled: false
    # Would you like to sync your portals with the Resource Worlds?
    # For example if a player goes into a Nether Portal he'll get to the
     # Nether Resource World instead of the default one
    portals:
      override: false
      # If you're running 1.8 - 1.13 You should put the world where you wan't your players to be teleported to After they enter a Nether Portal inside the Nether. (Ignore if you're running 1.14 +)
      # Makes Portal Location Behavior work simularly to the Vanilla one
      vanilla_portal_ratio: true
      # If you're running 1.8 - 1.13 You should put the world where you wan't your players to be teleported to After they enter a Nether Portal inside the Nether. (Ignore if you're running 1.14 +)
      portal_world: world
    world_name: resource_nether
    world_type: NORMAL
    environment: NETHER
    world_border:
      enabled: true
      size: 4500
    allow_pvp: true
    disable_suffocation_damage: true
    disable_explosion_damage: false
    difficulty: NORMAL
    keep_inventory_on_death: false
    keep_spawn_loaded: false
    automated_resets:
      enabled: false
      interval: 4
      store_time_on_shutdown: true
    disable_entity_spawning: false
    entities:
      max_monsters: 35
    block_regeneration:
      enabled: false
      prevent_placing: true
      regeneration_delay: 30
      blocks:
      - NETHER_QUARTZ_ORE
    commands_after_reset:
      enabled: false
      commands:
      - title @p title {"text":"The Resource Nether","color":"green"}
      - title @p subtitle {"text":"Has been Reset!","color":"green"}
end_world:
  settings:
    enabled: false
    portals:
      override: false
      portal_world: world
    world_name: resource_end
    world_type: NORMAL
    environment: THE_END
    world_border:
      enabled: true
      size: 4500
    allow_pvp: true
    disable_suffocation_damage: true
    disable_explosion_damage: false
    difficulty: NORMAL
    keep_inventory_on_death: false
    keep_spawn_loaded: false
    automated_resets:
      enabled: false
      interval: 6
      store_time_on_shutdown: true
    disable_entity_spawning: false
    entities:
      max_monsters: 35
    commands_after_reset:
      enabled: false
      commands:
      - title @p title {"text":"The Resource End","color":"green"}
      - title @p subtitle {"text":"Has been Reset!","color":"green"}
teleport:
  settings:
  # Teleport Settings
  # If you're running Paper, Leave this on for Asynchronous Teleportation
    async: true
  # When a player uses the Teleport command, The plugin automatically checks and ensures that the player
  # Is going to get Teleported to a Safe Location, I would suggest putting a Medium - High Cooldown interval.
  # (Interval is in Seconds, So by default: 1 Minute)
    cooldown: 60
    delay: 3
    # The maximum X, Z The player will be teleported, DO NOT Set this value higher than your World Border.
    max_teleport_range: 800
    # Teleport Effects
    # This effect will be given to the player right after teleporting, To ensure he's going to have a safe
    # Teleportation. Available Effects: https://hub.spigotmc.org/javadocs/spigot/org/bukkit/potion/PotionEffectType.html
    effects:
      effect: ABSORPTION
      duration: 7
      amplifier: 2
    # Would you like it to play a sound after a player Teleports to the
    # Resource World?
    sounds:
      enabled: false
      # You should pick a sound that exists on your server's version API
      # https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Sound.html
      sound: ENTITY_ENDERMAN_TELEPORT
      # I wouldn't suggest setting these values higher than the default ones
      volume: 1
      pitch: 1
disabled_commands:
  enabled: false
  # Commands listed below will be Disabled if they're executed inside the Resource World.
  commands:
  - /sethome
  - /claim
  - /setwarp
  - /tpahere
```