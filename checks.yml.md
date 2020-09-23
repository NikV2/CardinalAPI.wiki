```yaml
# +----------------------------------------------------------------------------------------------+
# |                                                                                              |
# |                                            Cardinal                                          |
# |                                                                                              |
# |                               Discord: https://discord.gg/m7j2Y9H                            |
# |                                                                                              |
# |                                           Author: Nik                                        |
# |                                                                                              |
# +----------------------------------------------------------------------------------------------+
# KillAura Check
killaura:

  # Should we enable this check?
  enabled: true

  # NPC Module
  # This will not add Violations, It will only make some KillAuras useless
  # While also making Cardinal's KillAura Modules more Efficient!
  npc:

    # Should we enable this module?
    enabled: true

    # Should we run this on a different Thread? (Highly Recommended)
    async: true

    # For how long should the NPC be spawned in ticks? (20 Ticks = 1 Second)
    ticks: 140

  # Should we enable this module?
  angle: true

  # Should we enable this module?
  post: true

  # Should we enable this module?
  direction: true

  # KillAura Accuracy Check
  accuracy:

    # Should we enable this module?
    enabled: true

    # The minimum accuracy a player needs to reach to fail this check
    accuracy_min: 0.1

  # KillAura Yaw Module
  yaw:

    # Should we enable this module?
    enabled: true

    # Max yaw calculation
    max_yaw: 280

  # KillAura Pattern Module
  pattern:

    # Should we enable this module?
    enabled: true

    # How many samples does this check need to collect?
    data_samples: 6

    # The max result a player needs to fail this check
    max_result: 0.65

  # KillAura Invalid Angle Module
  invalid_angle:

    # Should we enable this module?
    enabled: true

    # The max angle a player needs to reach to fail this check
    max_angle: 0.9

  # KillAura Consistency Module
  consistency:

    # Should we enable this module?
    enabled: true

    # How many samples does this check need to collect?
    samples: 80

    # How many hits does this check need to collect in order to compare the hits missed with the successful ones?
    max_hits: 50

  # Should we enable this module?
  wallhit: true

  # KillAura Snap Module
  snap:

    # Should we enable this module?
    enabled: true

    # The max yaw a player needs to reach to fail this check
    max_yaw: 36

    # The max pitch a player needs to reach to fail this check
    max_pitch: 36

  # How many Violations should be added if a player fails this Check?
  vl_weight: 4

  # Would you like to cancel the Player's action if he fails this Check?
  cancel: false

  # If a Player exceeds this Value, Cardinal will notify the Staff Members
  min_vl: 18

  # If a Player exceeds this Value, Cardinal will punish the Player and Reset his Violations
  max_vl: 34

  # The command to be executed when a Player exceeds the Max Violation Value
  command: cardinal kick %player% KillAura

# Velocity Check
velocity:

  # Should we enable this check?
  enabled: true

  # How many Violations should be added if a player fails this Check?
  vl_weight: 4

  # If a Player exceeds this Value, Cardinal will notify the Staff Members
  min_vl: 12

  # If a Player exceeds this Value, Cardinal will punish the Player and Reset his Violations
  max_vl: 24

  # The command to be executed when a Player exceeds the Max Violation Value
  command: cardinal kick %player% Abnormal Velocity

# AutoClicker Check
autoclicker:

  # Should we enable this check?
  enabled: true

  # AutoClicker A Module
  a:

    # Should we enable this module?
    enabled: true

    # The average deviation a player needs to go below in order to fail this check
    average: 3.5

  # AutoClicker B Module
  b:

    # Should we enable this module?
    enabled: true

    # How many Clicks per Second a player needs to go above in order to fail this check?
    max_cps: 24

  # How many Violations should be added if a player fails this Check?
  vl_weight: 4

  # If a Player exceeds this Value, Cardinal will notify the Staff Members
  min_vl: 8

  # If a Player exceeds this Value, Cardinal will punish the Player and Reset his Violations
  max_vl: 14

  # The command to be executed when a Player exceeds the Max Violation Value
  command: cardinal kick %player% AutoClicker

# AutoFish Check
autofish:

  # Should we enable this check?
  enabled: false

  # Should we enable this module?
  macro: true

  # Should we enable this module?
  farm: false

  # How many Violations should be added if a player fails this Check?
  vl_weight: 5

  # Would you like to cancel the Player's action if he fails this Check?
  cancel: true

  # If a Player exceeds this Value, Cardinal will notify the Staff Members
  min_vl: 5

  # If a Player exceeds this Value, Cardinal will punish the Player and Reset his Violations
  max_vl: 15

  # The command to be executed when a Player exceeds the Max Violation Value
  command: cardinal kick %player% AutoFish

# Criticals Check
criticals:

  # Should we enable this check?
  enabled: true

  # Should we enable this module?
  a: true

  # Should we enable this module?
  b: true

  # How many Violations should be added if a player fails this Check?
  vl_weight: 5

  # Would you like to cancel the Player's action if he fails this Check?
  cancel: true

  # If a Player exceeds this Value, Cardinal will notify the Staff Members
  min_vl: 15

  # If a Player exceeds this Value, Cardinal will punish the Player and Reset his Violations
  max_vl: 25

  # The command to be executed when a Player exceeds the Max Violation Value
  command: cardinal kick %player% Invalid Criticals

# Speed Check
speed:

  # Should we enable this check?
  enabled: true

  # Should we enable this module?
  a: true

  # How many Violations should be added if a player fails this Check?
  vl_weight: 2

  # How many times does the Player have to fail this check in order to set him back?
  setback_fail_times: 4

  # If a Player exceeds this Value, Cardinal will notify the Staff Members
  min_vl: 20

  # If a Player exceeds this Value, Cardinal will punish the Player and Reset his Violations
  max_vl: 50

  # The command to be executed when a Player exceeds the Max Violation Value
  command: cardinal kick %player% Movement Related Hacks

# Fly Check
fly:

  # Should we enable this check?
  enabled: true

  # Should we enable this module?
  a: true

  # Should we enable this module?
  b: true

  # How many Violations should be added if a player fails this Check?
  vl_weight: 2

  # How many times does the Player have to fail this check in order to set him back?
  setback_fail_times: 4

  # If a Player exceeds this Value, Cardinal will notify the Staff Members
  min_vl: 20

  # If a Player exceeds this Value, Cardinal will punish the Player and Reset his Violations
  max_vl: 50

  # The command to be executed when a Player exceeds the Max Violation Value
  command: cardinal kick %player% Fly Related Hacks

# BadPackets Check
badpackets:

  # Should we enable this check?
  enabled: true

  # Should we enable this module?
  a: true

  # Should we enable this module?
  b: true

  # Should we enable this module?
  c: true

  # Should we enable this module?
  d: true

  # How many Violations should be added if a player fails this Check?
  vl_weight: 5

  # Would you like to cancel the Player's action if he fails this Check?
  cancel: true

  # If a Player exceeds this Value, Cardinal will notify the Staff Members
  min_vl: 25

  # If a Player exceeds this Value, Cardinal will punish the Player and Reset his Violations
  max_vl: 45

  # The command to be executed when a Player exceeds the Max Violation Value
  command: cardinal kick %player% BadPackets

# Freecam Check
freecam:

  # Should we enable this check?
  enabled: false

  # How often should the Checking task run? (In ticks)
  interval: 80

  # How many Violations should be added if a player fails this Check?
  vl_weight: 5

  # If a Player exceeds this Value, Cardinal will notify the Staff Members
  min_vl: 15

  # If a Player exceeds this Value, Cardinal will punish the Player and Reset his Violations
  max_vl: 25

  # The command to be executed when a Player exceeds the Max Violation Value
  command: cardinal kick %player% Freecam

# Reach Check
reach:

  # Should we enable this check?
  enabled: true

  # Maximum reach distance (Survival only)
  max_reach: 3.5

  # How many Violations should be added if a player fails this Check?
  vl_weight: 5

  # Would you like to cancel the Player's action if he fails this Check?
  cancel: true

  # If a Player exceeds this Value, Cardinal will notify the Staff Members
  min_vl: 15

  # If a Player exceeds this Value, Cardinal will punish the Player and Reset his Violations
  max_vl: 25

  # The command to be executed when a Player exceeds the Max Violation Value
  command: cardinal kick %player% Reach Hacks

# Player ESP Check
playeresp:

  # Should we enable this check?
  enabled: false

  # How often should we hide other players around the player that he's unable to see?
  interval: 100

# NoFall Check
nofall:

  # Should we enable this check?
  enabled: true

  # Should we enable this module?
  a: true

  # How many Violations should be added if a player fails this Check?
  vl_weight: 5

  # How many times does the Player have to fail this check in order to set him back?
  setback_fail_times: 4

  # If a Player exceeds this Value, Cardinal will notify the Staff Members
  min_vl: 25

  # If a Player exceeds this Value, Cardinal will punish the Player and Reset his Violations
  max_vl: 55

  # The command to be executed when a Player exceeds the Max Violation Value
  command: cardinal kick %player% NoFall Hacks

# FastRegen Check
fastregen:

  # Should we enable this check?
  enabled: false

  # How many Violations should be added if a player fails this Check?
  vl_weight: 2

  # Would you like to cancel the Player's action if he fails this Check?
  cancel: true

  # If a Player exceeds this Value, Cardinal will notify the Staff Members
  min_vl: 10

  # If a Player exceeds this Value, Cardinal will punish the Player and Reset his Violations
  max_vl: 25

  # The command to be executed when a Player exceeds the Max Violation Value
  command: cardinal kick %player% FastRegen Hacks

# FastBow Check
fastbow:

  # Should we enable this check?
  enabled: true

  # How many Violations should be added if a player fails this Check?
  vl_weight: 2

  # Would you like to cancel the Player's action if he fails this Check?
  cancel: true

  # If a Player exceeds this Value, Cardinal will notify the Staff Members
  min_vl: 10

  # If a Player exceeds this Value, Cardinal will punish the Player and Reset his Violations
  max_vl: 25

  # The command to be executed when a Player exceeds the Max Violation Value
  command: cardinal kick %player% FastBow Hacks

# FastEat Check
fasteat:

  # Should we enable this check?
  enabled: true

  # How many Violations should be added if a player fails this Check?
  vl_weight: 2

  # Would you like to cancel the Player's action if he fails this Check?
  cancel: true

  # If a Player exceeds this Value, Cardinal will notify the Staff Members
  min_vl: 10

  # If a Player exceeds this Value, Cardinal will punish the Player and Reset his Violations
  max_vl: 25

  # The command to be executed when a Player exceeds the Max Violation Value
  command: cardinal kick %player% FastEat Hacks

# Aimbot Check
aimbot:

  # Should we enable this check?
  enabled: false

  # Should we enable this module?
  a: true

  # Should we enable this module?
  b: true

  # How many Violations should be added if a player fails this Check?
  vl_weight: 5

  # If a Player exceeds this Value, Cardinal will notify the Staff Members
  min_vl: 25

  # If a Player exceeds this Value, Cardinal will punish the Player and Reset his Violations
  max_vl: 50

  # The command to be executed when a Player exceeds the Max Violation Value
  command: cardinal kick %player% Aimbot Hacks

# Scaffold Check
scaffold:

  # Should we enable this check?
  enabled: true

  # Should we enable this module?
  a: true

  # Should we enable this module?
  b: true

  # How many Violations should be added if a player fails this Check?
  vl_weight: 5

  # Would you like to cancel the Player's action if he fails this Check?
  cancel: true

  # If a Player exceeds this Value, Cardinal will notify the Staff Members
  min_vl: 30

  # If a Player exceeds this Value, Cardinal will punish the Player and Reset his Violations
  max_vl: 65

  # The command to be executed when a Player exceeds the Max Violation Value
  command: cardinal kick %player% Scaffold Hacks
```