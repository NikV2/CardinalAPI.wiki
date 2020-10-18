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

  # Forcefield Module (NPC)
  forcefield:

    # Should we enable this module?
    enabled: true

    # Should we run this on a different Thread? (Highly Recommended)
    async: true

    # The distance between the NPC and the Player
    distance: -2.5

    # The height between the NPC and the Player
    height: 1.55

    # For how long should the NPC be spawned in ticks? (20 Ticks = 1 Second)
    living_ticks: 140

    # The ticks between teleporting the NPC behind the player (Low ticks = Faster teleporting but less Forcefield Detections)
    teleport_ticks: 1

  # Machine Learning Module
  # Cardinal provides a trained model by default, Feel free to train the model yourself!
  # Please note that this Module is quite heavy and requires a decent server hardware
  machine_learning:

    # Should we enable this module?
    enabled: true

    # The duration needed to gather data, The longer the duration the more accurate it is but slower detection
    duration: 7

    # The minimum amount of data we need to collect in order to check
    min_data: 20

  # Should we enable this module?
  angle: true

  # Should we enable this module?
  direction: true

  # KillAura Accuracy Check
  accuracy:

    # Should we enable this module?
    enabled: true

    # The minimum accuracy a player needs to reach to fail this check
    accuracy_min: 0.1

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
    max_angle: 0.95

  # KillAura Consistency Module
  consistency:

    # Should we enable this module?
    enabled: true

    # How many samples does this check need to collect?
    samples: 100

    # How many hits does this check need to collect in order to compare the hits missed with the successful ones?
    max_hits: 75

  # Should we enable this module?
  wallhit: true

  # KillAura KeepSprint Module
  keepsprint:

    # Should we enable this module?
    enabled: true

    # The acceleration a player needs to go below in order to fail this check
    acceleration: 0.012

  # How many Violations should be added if a player fails this Check?
  vl_weight: 4

  # Commands List
  # <vl>: <command> - If the <vl> reaches this amount, Cardinal will execute the <command>
  # Note: The last command on this list will always reset the player's violations
  commands:
    '12': cardinal alert &6%player% &ffailed &6KillAura &fcheck &6#1
    '20': cardinal alert &6%player% &ffailed &6KillAura &fcheck &6#2
    '28': cardinal kick %player% KillAura

# Velocity Check
velocity:

  # Should we enable this check?
  enabled: true

  # How many Violations should be added if a player fails this Check?
  vl_weight: 4

  # Commands List
  # <vl>: <command> - If the <vl> reaches this amount, Cardinal will execute the <command>
  # Note: The last command on this list will always reset the player's violations
  commands:
    '8': cardinal alert &6%player% &ffailed &6Velocity &fcheck &6#1
    '16': cardinal alert &6%player% &ffailed &6Velocity &fcheck &6#2
    '22': cardinal kick %player% Abnormal Velocity

# AutoClicker Check
autoclicker:

  # AutoClicker A Module
  a:

    # Should we enable this module?
    enabled: true

    # The average deviation a player needs to go below in order to fail this check
    average: 5.5

  # AutoClicker B Module
  b:

    # Should we enable this module?
    enabled: true

    # How many Clicks per Second a player needs to go above in order to fail this check?
    max_cps: 24

  # How many Violations should be added if a player fails this Check?
  vl_weight: 2

  # Commands List
  # <vl>: <command> - If the <vl> reaches this amount, Cardinal will execute the <command>
  # Note: The last command on this list will always reset the player's violations
  commands:
    '8': cardinal alert &6%player% &ffailed &6AutoClicker &fcheck &6#1
    '16': cardinal alert &6%player% &ffailed &6AutoClicker &fcheck &6#2
    '22': cardinal kick %player% AutoClicker

# Criticals Check
criticals:

  # Should we enable this module?
  a: true

  # Should we enable this module?
  b: true

  # How many Violations should be added if a player fails this Check?
  vl_weight: 5

  # Commands List
  # <vl>: <command> - If the <vl> reaches this amount, Cardinal will execute the <command>
  # Note: The last command on this list will always reset the player's violations
  commands:
    '15': cardinal alert &6%player% &ffailed &6Criticals &fcheck &6#1
    '25': cardinal alert &6%player% &ffailed &6Criticals &fcheck &6#2
    '35': cardinal kick %player% Invalid Criticals

# Speed Check
speed:

  # Should we enable this module?
  a: true

  # Should we Setback players if they fail this check?
  setback: true

  # How many Violations should be added if a player fails this Check?
  vl_weight: 2

  # Commands List
  # <vl>: <command> - If the <vl> reaches this amount, Cardinal will execute the <command>
  # Note: The last command on this list will always reset the player's violations
  commands:
    '14': cardinal alert &6%player% &ffailed &6Speed &fcheck &6#1
    '26': cardinal alert &6%player% &ffailed &6Speed &fcheck &6#2
    '34': cardinal kick %player% Movement Related Hacks

# Fly Check
fly:

  # Should we enable this module?
  a: true

  # Should we enable this module?
  b: true

  # Should we Setback players if they fail this check?
  setback: true

  # How many Violations should be added if a player fails this Check?
  vl_weight: 2

  # Commands List
  # <vl>: <command> - If the <vl> reaches this amount, Cardinal will execute the <command>
  # Note: The last command on this list will always reset the player's violations
  commands:
    '14': cardinal alert &6%player% &ffailed &6Fly &fcheck &6#1
    '26': cardinal alert &6%player% &ffailed &6Fly &fcheck &6#2
    '34': cardinal kick %player% Fly Related Hacks

# BadPackets Check
badpackets:

  # Should we enable this module?
  a: true

  # Should we enable this module?
  b: true

  # Should we enable this module?
  c: true

  # Would you like to cancel the Player's action if he fails this Check?
  cancel: true

  # How many Violations should be added if a player fails this Check?
  vl_weight: 5

  # Commands List
  # <vl>: <command> - If the <vl> reaches this amount, Cardinal will execute the <command>
  # Note: The last command on this list will always reset the player's violations
  commands:
    '15': cardinal alert &6%player% &ffailed &6BadPackets &fcheck &6#1
    '30': cardinal alert &6%player% &ffailed &6BadPackets &fcheck &6#2
    '40': cardinal kick %player% BadPackets

# Reach Check
reach:

  # Should we enable this check?
  enabled: true

  # Maximum reach distance (Survival only)
  max_reach: 3.5

  # Would you like to cancel the Player's action if he fails this Check?
  cancel: true

  # How many Violations should be added if a player fails this Check?
  vl_weight: 5

  # Commands List
  # <vl>: <command> - If the <vl> reaches this amount, Cardinal will execute the <command>
  # Note: The last command on this list will always reset the player's violations
  commands:
    '15': cardinal alert &6%player% &ffailed &6Reach &fcheck &6#1
    '25': cardinal alert &6%player% &ffailed &6Reach &fcheck &6#2
    '35': cardinal kick %player% Reach

# Player ESP Check
playeresp:

  # Should we enable this check?
  enabled: false

  # How often should we hide other players around the player that he's unable to see? (In ticks)
  interval: 100

# FastRegen Check
fastregen:

  # Should we enable this check?
  enabled: false

  # Would you like to cancel the Player's action if he fails this Check?
  cancel: true

  # How many Violations should be added if a player fails this Check?
  vl_weight: 2

  # Commands List
  # <vl>: <command> - If the <vl> reaches this amount, Cardinal will execute the <command>
  # Note: The last command on this list will always reset the player's violations
  commands:
    '8': cardinal alert &6%player% &ffailed &6FastRegen &fcheck &6#1
    '12': cardinal alert &6%player% &ffailed &6FastRegen &fcheck &6#2
    '16': cardinal kick %player% FastRegen

# FastBow Check
fastbow:

  # Should we enable this check?
  enabled: true

  # Would you like to cancel the Player's action if he fails this Check?
  cancel: true

  # How many Violations should be added if a player fails this Check?
  vl_weight: 2

  # Commands List
  # <vl>: <command> - If the <vl> reaches this amount, Cardinal will execute the <command>
  # Note: The last command on this list will always reset the player's violations
  commands:
    '8': cardinal alert &6%player% &ffailed &6FastBow &fcheck &6#1
    '12': cardinal alert &6%player% &ffailed &6FastBow &fcheck &6#2
    '16': cardinal kick %player% FastBow

# FastEat Check
fasteat:

  # Should we enable this check?
  enabled: true

  # Would you like to cancel the Player's action if he fails this Check?
  cancel: true

  # How many Violations should be added if a player fails this Check?
  vl_weight: 2

  # Commands List
  # <vl>: <command> - If the <vl> reaches this amount, Cardinal will execute the <command>
  # Note: The last command on this list will always reset the player's violations
  commands:
    '8': cardinal alert &6%player% &ffailed &6FastEat &fcheck &6#1
    '12': cardinal alert &6%player% &ffailed &6FastEat &fcheck &6#2
    '16': cardinal kick %player% FastEat

# Aimbot Check
aimbot:

  # Should we enable this module?
  a: true

  # Should we enable this module?
  b: true

  # How many Violations should be added if a player fails this Check?
  vl_weight: 5

  # Commands List
  # <vl>: <command> - If the <vl> reaches this amount, Cardinal will execute the <command>
  # Note: The last command on this list will always reset the player's violations
  commands:
    '20': cardinal alert &6%player% &ffailed &6Aimbot &fcheck &6#1
    '30': cardinal alert &6%player% &ffailed &6Aimbot &fcheck &6#2
    '45': cardinal kick %player% Aimbot

# Scaffold Check
scaffold:

  # Should we enable this module?
  a: true

  # Would you like to cancel the Player's action if he fails this Check?
  cancel: true

  # How many Violations should be added if a player fails this Check?
  vl_weight: 5

  # Commands List
  # <vl>: <command> - If the <vl> reaches this amount, Cardinal will execute the <command>
  # Note: The last command on this list will always reset the player's violations
  commands:
    '20': cardinal alert &6%player% &ffailed &6Scaffold &fcheck &6#1
    '30': cardinal alert &6%player% &ffailed &6Scaffold &fcheck &6#2
    '45': cardinal kick %player% Scaffold
```