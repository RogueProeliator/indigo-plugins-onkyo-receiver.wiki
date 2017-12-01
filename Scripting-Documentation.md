# Plugin Access
The Onkyo Receiver Network Remote Plugin may be accessed via the Plugin ID of **com.duncanware.onkyoNetworkRemote**

# Restarting the Plugin
    pluginId = "com.duncanware.onkyoNetworkRemote"
    onkyoPlugin = indigo.server.getPlugin(pluginId)
    onkyoPlugin.restart()

# Scripting Actions
## Set Power Mode
    onkyoPlugin = indigo.server.getPlugin("com.duncanware.onkyoNetworkRemote")
    actionProps = {"powerCommand":"00"}  # 00 = Off, 01 = On
    onkyoPlugin.executeAction("setPowerStatus", deviceId=123456789, props=actionProps)
## Set Zone Power Mode
    onkyoPlugin = indigo.server.getPlugin("com.duncanware.onkyoNetworkRemote")
    actionProps = {"zone":"zone2", "powerCommand":"00"}  # 00 = Off, 01 = On
    onkyoPlugin.executeAction("setZonePowerStatus", deviceId=123456789, props=actionProps)
## Adjust Volume Level
    onkyoPlugin = indigo.server.getPlugin("com.duncanware.onkyoNetworkRemote")
    actionProps = {"zone":"main", "adjustmentType":"UP"}  # zone = main or zone2, adjustmentType = UP or DOWN
    onkyoPlugin.executeAction("adjustVolumeLevel", deviceId=123456789, props=actionProps)
## Set Volume Level
    onkyoPlugin = indigo.server.getPlugin("com.duncanware.onkyoNetworkRemote")
    actionProps = {"zone":"main", "volumeLevel":"10"}  # zone = main or zone2, volumeLevel = volume value
    onkyoPlugin.executeAction("setVolumeLevel", deviceId=123456789, props=actionProps)
## Set /Toggle Mute
    onkyoPlugin = indigo.server.getPlugin("com.duncanware.onkyoNetworkRemote")
    actionProps = {"zone":"main", "muteCommand":"10"}  # zone = main or zone2, muteCommand = TG = toggle or 00 = off or 01 = on
    onkyoPlugin.executeAction("setAudioMuting", deviceId=123456789, props=actionProps)
## Tune Radio
    onkyoPlugin = indigo.server.getPlugin("com.duncanware.onkyoNetworkRemote")
    actionProps = {"zone":"main", "station":"10250"}  # zone = main or zone2, station = 10250 for 102.5 FM or 1200 for AM
    onkyoPlugin.executeAction("tuneToStation", deviceId=123456789, props=actionProps)
## Other Actions
Other actions are scriptable, feel free to ask any questions in the [help forum](http://forums.indigodomo.com/viewforum.php?f=146)