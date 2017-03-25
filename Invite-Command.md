
You can invite other players to your home. The invited player can use the command to accept the invitation. Also, the invitation will be automatically rejected after 30 seconds.

## Specification

- You can invite other players to your home
- You can accept the invitation
- The invitation will be automatically rejected after 30 seconds
- You receive the message when other player accept your invitation
- You receive the message when you receive the invitation from other players

## Usage

| Command | Description |
| :------ | :---------- |
| `/home invite` | Accept the invitation |
| `/home invite <player_name>` | Invite to your default home |
| `/home invite <player_name> <home_name>` | Invite to your named home |

## Example

- `/home invite` : Accept the invitation you received
- `/home invite Nepian` : Invite _Nepian_ to your default home
- `/home invite Nepian myhome` : Invite _Nepian_ to your home named _myhome_

## Invite Player Command

| Keys | Values |
| :--- | :----- |
| Permissions | `homes.command` `homes.command.invite` |
| Configs | `Allow invitation` |

## Invite Player Name Command

| Keys | Values |
| :--- | :----- |
| Permissions | `homes.command` `homes.command.invite.name` |
| Configs | `Allow invitation` `Allow using named home` `Allow using player home` |