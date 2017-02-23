| Command | Description |
| :------ | :---------- |
| [home](#home-command) | Teleport to your home |
| [set](#set-command) | Set your location to your home |
| [list](#list-command) | Display the list of your homes |
| [delete](#delete-command) | Delete your home |
| [help](#help-command) | Display the list of commands or the command usage |

# Command Usages

## home command

| Command | Description |
| :------ | :---------- |
| `/home` | Teleport to your set default home |
| `/home -n <home_name>` | Teleport to your set named home |
| `/home -p <player_name>` | Teleport to player's set default home |
| `/home -p <player_name> -n <home_name>` | Teleport to player's set named home |

![](https://github.com/MasahiroSaito/Homes/blob/release/assets/home.gif)

### Example

- /home : Teleport to your default home
- /home -n myhome : Teleport to your home named myhome
- /home -p Nepian : Teleport to Nepian's default home
- /home -p Nepian -n myhome : Teleport to Nepian's home named myhome
- /home -n myhome -p Nepian

## set command

| Command | Description |
| :------ | :---------- |
| `/home set` | Set your location to your default home |
| `/home set <home_name>` | Set your location to your named home |

## list command

| Command | Description |
| :------ | :---------- |
| `/home list` | Display the list of your homes |
| `/home list <player_name>` | Display the list of player's homes |

## delete command

| Command | Description |
| :------ | :---------- |
| `/home delete` | Delete your default home |
| `/home delete <home_name>` | Delete your named home |

## help command

| Command | Description |
| :------ | :---------- |
| `/home help` | Display the list of Homes commands |
| `/home help <command_name>` | Display the usage of Homes command |