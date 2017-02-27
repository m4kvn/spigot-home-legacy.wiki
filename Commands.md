| Command | Description |
| :------ | :---------- |
| [home](#home-command) | Teleport to your home |
| [home set](#set-command) | Set your location to your home |
| [home list](#list-command) | Display the list of your homes |
| [home delete](#delete-command) | Delete your home |
| [home help](#help-command) | Display the list of commands or the command usage |
| [home private](#private-command) | Set your home private or public |
| [home invite](#invite-command) | Invite the other player to your home |

# Command Usages

## home command

| Command | Description |
| :------ | :---------- |
| `/home` | Teleport to your set default home |
| `/home <home_name>` | Teleport to your set named home |
| `/home -p <player_name>` | Teleport to player's set default home |
| `/home <home_name> -p <player_name>` | Teleport to player's set named home |

### Example

- /home : Teleport to your default home
- /home myhome : Teleport to your home named myhome
- /home -p Nepian : Teleport to Nepian's default home
- /home myhome -p Nepian : Teleport to Nepian's home named myhome

![](https://github.com/MasahiroSaito/Homes/blob/master/assets/home.gif)

## set command

| Command | Description |
| :------ | :---------- |
| `/home set` | Set your location to your default home |
| `/home set <home_name>` | Set your location to your named home |

### Example

- /home set
- /home set myhome

## list command

| Command | Description |
| :------ | :---------- |
| `/home list` | Display the list of your homes |
| `/home list <player_name>` | Display the list of player's homes |

### Example

- /home list
- /home list Nepian

## delete command

| Command | Description |
| :------ | :---------- |
| `/home delete` | Delete your default home |
| `/home delete <home_name>` | Delete your named home |

### Example

- /home delete
- /home delete myhome

## help command

| Command | Description |
| :------ | :---------- |
| `/home help` | Display the list of Homes commands |
| `/home help <command_name>` | Display the usage of Homes command |

### Example

- /home help
- /home help invite
- /home help private

## private command

When you set your home with [set command](#set-command), your home is public. So other players can teleport to your home. However, by using this command, you can make your home private. Then, other players can not check your home with [list command](#list-command) and can not teleport.

| Command | Description |
| :------ | :---------- |
| `/home private (on/off)` | Set your default home private or public |
| `/home private (on/off) <home_name>` | Set your named home private or public |

### Example

- /home private on
- /home private off
- /home private on myhome
- /home private off myhome

## invite command

You can invite other players to your home. The invited player can use the command to accept the invitation. Also, the invitation will be automatically rejected after 30 seconds.

| Command | Description |
| :------ | :---------- |
| `/home invite` | Accept an invitation |
| `/home invite <player_name>` | Invite to your default home |
| `/home invite <player_name> <home_name>` | Invite to your named home |

### Example

- /home invite
- /home invite Nepian
- /home invite Nepian myhome