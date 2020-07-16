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
criticals:

  # Should we enable this check?
  enabled: true
  a: true
  b: true

  # How many Violations should be added if a player fails this Check?
  vl_weight: 5

  # Would you like to cancel the Player's action if he fails this Check?
  cancel: true

  # If a Player exceeds this Value, Cardinal will notify the Staff Members
  min_vl: 25

  # If a Player exceeds this Value, Cardinal will punish the Player and Reset his Violations
  max_vl: 55

  # The command to be executed when a Player exceeds the Max Violation Value
  command: cardinal kick %player% Invalid Criticals
speed:

  # Should we enable this check?
  enabled: true
  a: true

  # How many Violations should be added if a player fails this Check?
  vl_weight: 2

  # Would you like to cancel the Player's action if he fails this Check?
  cancel: true

  # If a Player exceeds this Value, Cardinal will notify the Staff Members
  min_vl: 30

  # If a Player exceeds this Value, Cardinal will punish the Player and Reset his Violations
  max_vl: 70

  # The command to be executed when a Player exceeds the Max Violation Value
  command: cardinal kick %player% Movement Related Hacks
fly:

  # Should we enable this check?
  enabled: true
  a: true

  # How many Violations should be added if a player fails this Check?
  vl_weight: 2

  # Would you like to cancel the Player's action if he fails this Check?
  cancel: true

  # If a Player exceeds this Value, Cardinal will notify the Staff Members
  min_vl: 30

  # If a Player exceeds this Value, Cardinal will punish the Player and Reset his Violations
  max_vl: 70

  # The command to be executed when a Player exceeds the Max Violation Value
  command: cardinal kick %player% Fly Related Hacks
noswing:

  # Should we enable this check?
  enabled: true
  a: true

  # How many Violations should be added if a player fails this Check?
  vl_weight: 5

  # Would you like to cancel the Player's action if he fails this Check?
  cancel: true

  # If a Player exceeds this Value, Cardinal will notify the Staff Members
  min_vl: 15

  # If a Player exceeds this Value, Cardinal will punish the Player and Reset his Violations
  max_vl: 30

  # The command to be executed when a Player exceeds the Max Violation Value
  command: cardinal kick %player% NoSwing Hacks
nofall:

  # Should we enable this check?
  enabled: true
  a: true

  # How many Violations should be added if a player fails this Check?
  vl_weight: 5

  # Would you like to cancel the Player's action if he fails this Check?
  cancel: true

  # If a Player exceeds this Value, Cardinal will notify the Staff Members
  min_vl: 25

  # If a Player exceeds this Value, Cardinal will punish the Player and Reset his Violations
  max_vl: 55

  # The command to be executed when a Player exceeds the Max Violation Value
  command: cardinal kick %player% NoFall Hacks
fastregen:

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
  command: cardinal kick %player% FastRegen Hacks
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
aimbot:

  # Should we enable this check?
  enabled: true
  a: true
  b: true
  c: true

  # How many Violations should be added if a player fails this Check?
  vl_weight: 5

  # If a Player exceeds this Value, Cardinal will notify the Staff Members
  min_vl: 25

  # If a Player exceeds this Value, Cardinal will punish the Player and Reset his Violations
  max_vl: 50

  # The command to be executed when a Player exceeds the Max Violation Value
  command: cardinal kick %player% Aimbot Hacks
scaffold:

  # Should we enable this check?
  enabled: true
  a: true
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