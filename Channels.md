Channels are loaded on startup and can NOT be hot reloaded. This is due to channels having to register commands, which can only be done when the plugin loads.

# Commands
Command: `/channel`

Aliases: `/ch`

Command | Description
--- | ---
`/channel list` | Lists channels that the player has permission.
`/channel mute` | Mutes a channel.
`/channel unmute` | Unmutes a channel.