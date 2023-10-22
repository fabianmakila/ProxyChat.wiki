## Private Messages

### Message
**Description:** Send a message to a player.  
**Syntax:** `/message <player> <message>`  
**Aliases:** `/msg`, `/pm`  
**Permission:** `proxychat.command.message`

### Reply
**Description:** Reply to the last player that messaged you.  
**Syntax:** `/reply <message>`  
**Aliases:** `/r`  
**Permission:** `proxychat.command.reply`

Bypass permission: `proxychat.command.message.bypass`

## Message Settings  
**Description:** Change various message settings.  
**Syntax:** `/messagesettings <privacy|spy>`  
**Aliases:** `/msgs`

### Privacy
**Description:** Change who can message you.  
**Syntax:** `/messagesettings privacy <everyone|friends|nobody>`  
**Permission:** `proxychat.command.privacysettings.privacy`

### Spy
**Description:** Toggle whether you see other players private messages.  
**Syntax:** `/messagesettings spy [on|off]`  
**Permission:** `proxychat.command.privacysettings.spy`

## Blocking Players

### Block
**Description:** Block a online player from sending messages to you.  
**Syntax:** `/block <player>`  
**Aliases:** `/ignore`  
**Permission:** `proxychat.command.block`

### Unblock
**Description:** Unblock a online player.  
**Syntax:** `/unblock <player>`  
**Aliases:** `/unignore`  
**Permission:** `proxychat.command.unblock`

### Blocklist
**Description:** Lists all the players you have blocked.  
**Syntax:** `/blocklist`  
**Aliases:** `/ignorelist`  
**Permission:** `proxychat.command.block`

## Channels
**Syntax:** `/channel <list|mute|unmute>`  
**Aliases:** `/ch`

### List
**Description:** Lists all chat channels that the player has permission.  
**Syntax:** `/channel list`  
**Permission:** `proxychat.command.channel.list`

### Mute
**Description:** Mutes a channel.  
**Syntax:** `/channel mute <channel>`  
**Permission:** `proxychat.command.channel.mute`

### Unmute
**Description:** Unmutes a channel.  
**Syntax:** `/channel unmute <channel>`  
**Permission:** `proxychat.command.channel.unmute`

## Everything else
Command | Aliases | Usage | Description | Permission
--- | --- | --- | --- | ---
`/announcements` | - | `/broadcast [true\|false]` | Toggle announcements on/off. | `proxychat.command.announcements`
`/broadcast` | `/bc` | `/broadcast <message>` | Sends a proxy wide broadcast message. | `proxychat.command.broadcast`
`/proxychat` | - | `/proxychat <about\|reload>` | Manage and view info about the plugin. | `proxychat.command.proxychat`


