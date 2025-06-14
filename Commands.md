# Commands.md – **Command reference**

> *Square brackets* = optional • <Angle brackets> = required  
> Aliases are shown in _(italics)_.

## Player commands

| Command | Aliases | Purpose | Permission |
|---------|---------|---------|------------|
| `/aach` | `/aach help` | Show plug-in help and clickable shortcuts | `aach.help` |
| `/aach book` | – | Give the player a written book listing their unlocked achievements | `aach.book` |
| `/aach stats` | – | Display the number of achievements unlocked / total available | `aach.stats` |
| `/aach list` | – | Open the main GUI showing every category and progress | `aach.list` |
| `/aach top [page]` | – | Show global rankings | `aach.top` |
| `/aach week [page]` | – | Show weekly rankings | `aach.week` |
| `/aach month [page]` | – | Show monthly rankings | `aach.month` |
| `/aach toggle (category)` | – | Enable/disable chat notifications for all or a specific category | `aach.toggle` |

## Staff / administrative commands

| Command | Purpose | Permission |
|---------|---------|------------|
| `/aach reload` | Reload all configuration files without restarting the server | `aach.admin.reload` |
| `/aach give <player> <achievement>` | Grant a specific achievement manually | `aach.admin.give` |
| `/aach take <player> <achievement>` | Remove a player's achievement | `aach.admin.take` |
| `/aach check <player> <achievement>` | Check whether a player has a given achievement | `aach.admin.check` |
| `/aach inspect <achievement>` | List every player who has received an achievement | `aach.admin.inspect` |
| `/aach generate` | Generate vanilla advancement files that mirror your achievements (1.12+ feature) | `aach.admin.generate` |
| `/aach migrate` | Migration/utility tasks between database back-ends (use with care) | `aach.admin.migrate` |

> *Tip:* Give senior staff the umbrella node `aach.admin.*` instead of each sub-node.
