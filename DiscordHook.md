**Author**: Davnit / Pyro

**Description**: Sends chat events to a Discord webhook.

**Commands**: None

**Settings**: _These go under [DiscordHook] in Scripts.ini_
* Hook: The full webhook URL to post events to.
* ShowJoins: Set to "True" to send join/leave messages to the webhook.
* Channel: If set, only events from the specified channel will be sent.

**Setup Instructions**
* Download the script to your bot's scripts folder (Scripting menu -> Open Script Folder). For best results, right click on the 'Raw' button above the script and use 'Save link as'.
* On Discord, edit the channel you want messages sent to, go to 'Webhooks' and then 'Create Webhook'. Give it a name and copy the webhook URL.
* From the same script folder, open 'Scripts.ini' and add the following at the bottom of the file:
```
[DiscordHook]
Hook=<your webhook URL>
```
* If you want you can also include any of the other above settings here too.
* When you're done, save the file and reload your StealthBot scripts (Scripting menu -> Reload Scripts).