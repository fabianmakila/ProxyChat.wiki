Configuration files are located in the root of the plugin data folder.

**Plugin data folders for platforms:**
- Bungeecord `/plugins/ProxyChat`
- Velocity `/plugins/proxychat`

Most configuration values can be reloaded using the `/proxychat reload` command without having to restart the proxy.
The only exception being the channels configuration.

## MiniMessage
ProxyChat supports the [MiniMessage](https://docs.advntr.dev/minimessage/format.html) format in all configurable messages.

If you haven't already, I recommend you to check out the [MiniMessageViewer](https://webui.advntr.dev/) which helps with the message editing *tremendously*.

## config.yml
The main configuration of the plugin.

## announcements.yml


## channels.yml
All channel related options.
Unfortunately due to technical limitations this configuration can't be reloaded.
That means if you've made changes to the `channels.yml` file while the proxy is running you have to restart the proxy for the changes to apply.