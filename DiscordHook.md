**Author**: Davnit / Pyro

**Description**: Sends chat events from Battle.net to a Discord webhook.

**Commands**: None

**Settings**: _These go under [DiscordHook] in Scripts.ini_
* Hook: The full webhook URL to post events to.
* ShowJoins: Set to "True" to send join/leave messages to the webhook.
* Channel: If set, only events from the specified Battle.net channel will be sent.

**Setup Instructions**
* Download the script to your bot's scripts folder (Scripting menu -> Open Script Folder).
* On Discord, edit the channel you want messages sent to, go to 'Webhooks' and then 'Create Webhook'. Give it a name and copy the webhook URL. You'll either need to have permissions on Discord to do this or get the URL from someone who does.
* From the same script folder, open 'Scripts.ini' and add the following at the bottom of the file:
```
[DiscordHook]
Hook=<your webhook URL>
```
* If you want you can also include any of the other above settings here too.
* When you're done, save the file and reload your StealthBot scripts (Scripting menu -> Reload Scripts).
* You might get a warning about incorrect line endings. You can ignore this as the bot will fix it automatically.
* Messages should now be appearing in the channel where you setup the webhook.