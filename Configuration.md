```yaml
# +----------------------------------------------------------------------------------------------+
# |                                                                                              |
# |                                          Resource World                                      |
# |                                                                                              |
# |                               Discord: https://discord.gg/m7j2Y9H                            |
# |                                                                                              |
# |                                           Author: Nik                                        |
# |                                                                                              |
# +----------------------------------------------------------------------------------------------+
# General plugin settings
settings:

  # Should we check for updates on startup?
  check_for_updates: true

  # The world that the player will Teleport to once a Reset Happens
  main_spawn_world: world

  # If a player quits inside a resource world, Should we teleport him to spawn?
  teleport_to_spawn_on_quit: true

  # The /resource spawn command cooldown (Interval in seconds)
  spawn_cooldown: 30

  # Discord integration settings
  discord:

    # Would you Resource World to sync with your Discord Server by using a Webhook?
    enabled: false

    # Insert the channel webhook URL below
    url: ''

    # Would you like the plugin to Send a Discord Message once a Reset to the Overworld has been made?
    world_reset: true

    # Would you like the plugin to Send a Discord Message once a Reset to the Nether has been made?
    nether_reset: true

    # Would you like the plugin to Send a Discord Message once a Reset to the End has been made?
    end_reset: true

# Overworld Settings
world:

  # Should we enable this?
  enabled: true

  # What should the Resource World be named?
  world_name: resource_world

  # Should this world have structures? (Villages e.t.c)
  generate_structures: true

  # Available World Types: NORMAL , FLAT , LARGE_BIOMES , AMPLIFIED
  world_type: NORMAL

  # Available Environments: NORMAL , NETHER , THE_END
  environment: NORMAL

  # Seed Properties
  custom_seed:

    # Should we use a custom seed?
    enabled: false

    # The seed to use
    seed: -686298914

  # World Border Properties
  world_border:

    # Should we enable this?
    enabled: true

    # The border size (Note that if you set the World Border for example to 2000, It will be 1000 in one side and 1000 in the opposite one)
    size: 4500

  # Should PvP be enabled?
  allow_pvp: true

  # Should it always be day in the Resource World?
  always_day: false

  # Should we disable suffocation damage?
  disable_suffocation_damage: true

  # Should we disable drowning damage?
  disable_drowning_damage: false

  # Should we disable explosion damage?
  disable_explosion_damage: false

  # Options: EASY , NORMAL , HARD , PEACEFUL
  difficulty: NORMAL

  # Should players keep their Inventory items if they die inside the Resource World?
  keep_inventory_on_death: false

  # Should the Resource World auto Generate chunks around the main Spawn Area? (Not Recommended)
  keep_spawn_loaded: false

  # Would you like to allow Rain , Snow , Thunderstorms inside the Resource World?
  weather_storms: false

  # World Reset Properties
  automated_resets:

    # Would you like the Resource World to Automatically Reset?
    enabled: false

    # The Interval between Resource World Resets. (In Hours)
    interval: 8

    # Do you wan't the plugin to store the remaining reset time once the server shuts down? and use the remaining time once it starts up again?
    store_time_on_shutdown: true

  # Should we disable Entity Spawning?
  disable_entity_spawning: false

  # Entity Spawning Properties, Higher values = More mobs.
  entities:
    max_animals: 45
    max_monsters: 35
    max_ambient_entities: 5

  # Execute specific commands after the world generates
  commands_after_reset:

    # Should we enable this?
    enabled: false

    # Commands listed below will be executed upon reset
    commands:
    - title @p title {\"text\":\"The Resource World\",\"color\":\"green\"}
    - title @p subtitle {\"text\":\"Has been Reset!\",\"color\":\"green\"}

  # Disabled Commands Settings
  disabled_commands:

    # Should we enable this?
    enabled: false

    # Commands listed below will be Disabled if they're executed inside this World
    commands:
    - /sethome
    - /claim
    - /setwarp
    - /tpahere

# Nether Settings
nether:

  # Should we enable this?
  enabled: false

  # What should the Resource World be named?
  world_name: resource_nether

  # Portal Properties
  portals:

    # Would you like to sync your portals with the Resource Worlds? For example if a player goes into a Nether Portal he'll get to the Nether Resource World instead of the default one
    override: false

    # Makes Portal Location Behavior work simularly to the Vanilla one
    vanilla_portal_ratio: true

    # The world where you wan't your players to be teleported to After they enter a Nether Portal inside the Nether.
    portal_world: world

    # If false, When a player enters a nether portal from any world, He is going to be teleported to the Resource Nether. If true, He will only be able to get to the Resource Nether if he enters a portal from the Resource World
    only_resource: true

  # Available World Types: NORMAL , FLAT , LARGE_BIOMES , AMPLIFIED
  world_type: NORMAL

  # Available Environments: NORMAL , NETHER , THE_END
  environment: NETHER

  # World Border Properties
  world_border:

    # Should we enable this?
    enabled: true

    # The border size (Note that if you set the World Border for example to 2000, It will be 1000 in one side and 1000 in the opposite one)
    size: 4500

  # Should PvP be enabled?
  allow_pvp: true

  # Should we disable suffocation damage?
  disable_suffocation_damage: true

  # Should we disable explosion damage?
  disable_explosion_damage: false

  # Options: EASY , NORMAL , HARD , PEACEFUL
  difficulty: NORMAL

  # Should players keep their Inventory items if they die inside the Resource World?
  keep_inventory_on_death: false

  # Should the Resource World auto Generate chunks around the main Spawn Area? (Not Recommended)
  keep_spawn_loaded: false

  # World Reset Properties
  automated_resets:

    # Would you like the Resource World to Automatically Reset?
    enabled: false

    # The Interval between Resource World Resets. (In Hours)
    interval: 4

    # Do you wan't the plugin to store the remaining reset time once the server shuts down? and use the remaining time once it starts up again?
    store_time_on_shutdown: true

  # Should we disable Entity Spawning?
  disable_entity_spawning: false

  # Entity Spawning Properties, Higher values = More mobs.
  entities:
    max_monsters: 35

  # Execute specific commands after the world generates
  commands_after_reset:

    # Should we enable this?
    enabled: false

    # Commands listed below will be executed upon reset
    commands:
    - title @p title {\"text\":\"The Resource Nether\",\"color\":\"green\"}
    - title @p subtitle {\"text\":\"Has been Reset!\",\"color\":\"green\"}

  # Disabled Commands Settings
  disabled_commands:

    # Should we enable this?
    enabled: false

    # Commands listed below will be Disabled if they're executed inside this World
    commands:
    - /sethome
    - /claim
    - /setwarp
    - /tpahere

# End Settings
end:

  # Should we enable this?
  enabled: false

  # What should the Resource World be named?
  world_name: resource_end

  # Portal Properties
  portals:

    # Would you like to sync your portals with the Resource Worlds? For example if a player goes into a Nether Portal he'll get to the Nether Resource World instead of the default one
    override: false

    # The world where you wan't your players to be teleported to After they enter a End Portal inside the End.
    portal_world: world

    # If false, When a player enters a end portal from any world, He is going to be teleported to the Resource End. If true, He will only be able to get to the Resource End if he enters a portal from the Resource World
    only_resource: true

  # Available World Types: NORMAL , FLAT , LARGE_BIOMES , AMPLIFIED
  world_type: NORMAL

  # Available Environments: NORMAL , NETHER , THE_END
  environment: THE_END

  # World Border Properties
  world_border:

    # Should we enable this?
    enabled: true

    # The border size (Note that if you set the World Border for example to 2000, It will be 1000 in one side and 1000 in the opposite one)
    size: 4500

  # Should PvP be enabled?
  allow_pvp: true

  # Should we disable suffocation damage?
  disable_suffocation_damage: true

  # Should we disable explosion damage?
  disable_explosion_damage: false

  # Options: EASY , NORMAL , HARD , PEACEFUL
  difficulty: NORMAL

  # Should players keep their Inventory items if they die inside the Resource World?
  keep_inventory_on_death: false

  # Should the Resource World auto Generate chunks around the main Spawn Area? (Not Recommended)
  keep_spawn_loaded: false

  # World Reset Properties
  automated_resets:

    # Would you like the Resource World to Automatically Reset?
    enabled: false

    # The Interval between Resource World Resets. (In Hours)
    interval: 6

    # Do you wan't the plugin to store the remaining reset time once the server shuts down? and use the remaining time once it starts up again?
    store_time_on_shutdown: true

  # Should we disable Entity Spawning?
  disable_entity_spawning: false

  # Entity Spawning Properties, Higher values = More mobs.
  entities:
    max_monsters: 35

  # Execute specific commands after the world generates
  commands_after_reset:

    # Should we enable this?
    enabled: false

    # Commands listed below will be executed upon reset
    commands:
    - title @p title {\"text\":\"The Resource End\",\"color\":\"green\"}
    - title @p subtitle {\"text\":\"Has been Reset!\",\"color\":\"green\"}

  # Disabled Commands Settings
  disabled_commands:

    # Should we enable this?
    enabled: false

    # Commands listed below will be Disabled if they're executed inside this World
    commands:
    - /sethome
    - /claim
    - /setwarp
    - /tpahere

# Teleport Settings
teleport_settings:

  # The price needed for a player to Teleport to a Resource World (Requires Vault)
  price: 100

  # If you're running Paper, Leave this enabled for Asynchronous Teleportation
  async: true

  # Interval is in Seconds, So by default: 1 Minute
  cooldown: 60

  # The delay between Teleportations
  delay: 3

  # The maximum X, Z The player will be teleported in the Resource World
  # DO NOT Set this value higher than your World Border
  world_max_teleport_range: 800

  # The maximum X, Z The player will be teleported in the Resource Nether
  # DO NOT Set this value higher than your World Border
  nether_max_teleport_range: 800

  # The maximum X, Z The player will be teleported in the Resource End
  # DO NOT Set this value higher than your World Border
  end_max_teleport_range: 800

  # Effect Properties
  effects:

    # Available Effects: https://hub.spigotmc.org/javadocs/spigot/org/bukkit/potion/PotionEffectType.html
    effect: ABSORPTION

    # The duration of the Effect
    duration: 7

    # The amplifier of the Effect
    amplifier: 2

  # Sound Properties
  sounds:

    # Would you like it to play a sound after a player Teleports to the Resource Worlds?
    enabled: false

    # You should pick a sound that exists on your server's version API
    # https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Sound.html
    sound: ENTITY_ENDERMAN_TELEPORT
```