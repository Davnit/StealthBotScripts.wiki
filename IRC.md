**Author**: Davnit / Pyro

**Description**: Allows StealthBot to connect to an IRC network alongside Battle.net.

**Commands**:
* /irc &lt;subcmd&gt; [args]
  * Executes actions within the context of IRC.
  * Available &lt;subcmd&gt;'s are:
    * connect [server] [port]: connects to the specified server and port. If omitted, the saved settings are used. Port defaults to 6667.
    * disconnect: disconnects from the IRC network
    * send &lt;channel&gt; &lt;message&gt;: sends &lt;message&gt; to &lt;channel &gt;
    * join &lt;channel&gt;: joins a new IRC channel
    * part &lt;channel&gt;: leaves an IRC channel
    * focus &lt;channel&gt;: sets the chat focus to the specified IRC channel (see /if command)
    * nick &lt;nickname&gt;: changes your IRC nickname to &lt;nickname&gt;
    * raw &lt;message&gt;: sends a raw message directly to the IRC server
    * get &lt;setting&gt;: returns the value of a setting
    * set &lt;setting&gt; &lt;value&gt;: sets the value of a setting
* /if &lt;message&gt;: sends a message to the focused IRC channel
  * Use the /irc focus &lt;channel&gt; command to set the focused channel

**Setup Example**:
* /irc set Nickname myname
* /irc set Server irc.freenode.net
* /irc set AutoConnect True
* /irc connect