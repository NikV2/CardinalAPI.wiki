```yaml
permissions:
  cardinal.admin:
    description: Gain full access to Cardinal
    default: op
    children:
      cardinal.commands.*: true
      cardinal.bypass.*: true
      cardinal.emojis: true
      cardinal.alerts: true
      cardinal.notify: true
  cardinal.commands.*:
    description: Gives you access to all of Cardinal's Commands
    default: op
    children:
      cardinal.commands.kick: true
      cardinal.commands.reload: true
      cardinal.commands.title: true
      cardinal.commands.actionbar: true
      cardinal.commands.clear: true
      cardinal.commands.alert: true
      cardinal.commands.ban: true
      cardinal.commands.mute: true
      cardinal.commands.report: true
      cardinal.commands.verbose: true
      cardinal.commands.vanish: true
      cardinal.commands.lockdown: true
      cardinal.commands.broadcast: true
      cardinal.commands.staff: true
  cardinal.lockdown:
    description: Gives you access to Join when the Server is in maintenance mode
    default: op
  cardinal.notify:
    description: Gives you access to receive plugin notifications
    default: op
  cardinal.alerts:
    description: Gives you access to receive alerts
    default: op
  cardinal.commands.report:
    description: Gives you access to Report Players
    default: op
  cardinal.commands.reports:
    description: Gives you access to see the Reported Players
    default: op
  cardinal.commands.clear:
    description: Gives you access to clear the chat
    default: op
  cardinal.commands.kick:
    description: Gives you access to Kick Players
    default: op
  cardinal.commands.staff:
    description: Gives you access to Use the Staff Chat
    default: op
  cardinal.commands.lockdown:
    description: Gives you access to Lockdown the Server
    default: op
  cardinal.commands.reload:
    description: Gives you access to Reload Cardinal
    default: op
  cardinal.commands.title:
    description: Gives you access to send Title messages
    default: op
  cardinal.commands.actionbar:
    description: Gives you access to send Actionbar messages
    default: op
  cardinal.commands.alert:
    description: Gives you access to alert the Staff Members
    default: op
  cardinal.commands.ban:
    description: Gives you access to Ban / Unban Players
    default: op
  cardinal.commands.mute:
    description: Gives you access to Mute / Unmute Players
    default: op
  cardinal.commands.verbose:
    description: Gives you access to get verbose information about checks
    default: op
  cardinal.commands.vanish:
    description: Gives you access to become invisible
    default: op
  cardinal.commands.broadcast:
    description: Gives you access to Broadcast messages
    default: op
  cardinal.bypass.*:
    description: Bypass all of Cardinal's Chat Checks
    default: op
    children:
      cardinal.bypass.advertise: true
      cardinal.bypass.unicode: true
      cardinal.bypass.commandspam: true
      cardinal.bypass.spam: true
      cardinal.bypass.swearing: true
      cardinal.bypass.anticheat: true
  cardinal.bypass.advertise:
    description: Bypass the Advertisement Check
    default: false
  cardinal.bypass.unicode:
    description: Bypass the Unicode Check
    default: false
  cardinal.bypass.commandspam:
    description: Bypass the Command Spam Check
    default: false
  cardinal.bypass.spam:
    description: Bypass the Chat Spam Check
    default: false
  cardinal.bypass.swearing:
    description: Bypass the Chat Swearing Check
    default: false
  cardinal.emojis:
    description: Gives access to use Emojis
    default: false
  cardinal.bypass.anticheat:
    description: Bypass Cardinal's Anti Cheat
    default: false
```