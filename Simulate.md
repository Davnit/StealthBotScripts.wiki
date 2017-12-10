**Author**: Davnit / Pyro

**Description**: Simulates Battle.net events.

**WARNING: This is an advanced script and using it could cause problems with your bot.**

**Commands**:
* /sim &lt;event&gt; [args]
  * Simulates &lt;event&gt;
  * Recognized events:
    * leave &lt;username&gt;: Simulates a user leaving the channel.
      * Example: /sim leave %me
      * Wildcards are accepted to simulate multiple users leaving.
    * load &lt;size&gt; &lt;base_name&gt; [flags] [ping] [stats]: Simulates a massload of &lt;size&gt; accounts, with numbered names based on &lt;base_name&gt;. Optional flags, ping, and stats can be specified for the joining users.
      * Examples: 
        * /sim load 40 bawts
        * /sim load 40 notblizzard 1
    * rejoin &lt;username&gt;: Simulates the specified user leaving the channel and rejoining.
      * Example: /sim leave %me
      * Wildcards are accepted to simulate multiple users rejoining.
    * ban &lt;target&gt; &lt;operator&gt; [reason]: Simulates &lt;target&gt; being banned by user &lt;operator&gt; for [reason].
      * Reason is optional.
      * Examples:
        * /sim ban bob steve
        * /sim ban bob steve get out of my house
    * kick &lt;target&gt; %lt;operator&gt; [reason]: Same as ban except a kick.
    * info &lt;message&gt;: Simulates a server info message.
      * Example: /sim info hello
    * error &lt;message&gt;: Same as info except its an error.
    * icontest &lt;type&gt;: Simulates users joining the channel with different icons.
      * Available types:
        * flags: Users join with flag-based icons (blizzard, operator, squelched, etc)
        * products: Users join with the base icons for each of the products.
        * diablo: Users join with each of the icons for Diablo 1.
        * starcraft: Users join with each of the icons for StarCraft.
        * warcraft2: Users join with each of the icons for WarCraft 2.
        * diablo2: Users join with each of the icons for Diablo 2.
        * warcraft3: Users join with each of the icons for WarCraft 3.
    * Also accepted are any of the standard Battle.net chat events. 
      * When using these options the arguments are: [username] [flags] [ping] [message]
      * user: A user is present in the channel 
      * join: A user joins the channel
      * whisper: A whisper is received from a user
      * talk: A user talks in the channel
      * broadcast: A server broadcast is received
      * channel: A channel is joined.
      * flags: A flag update is received for a user.
      * chanfull: A channel is full.
      * channoexist: A channel doesn't exist.
      * chanrestrict: A channel is restricted.
      * emote: A user uses an /emote in the channel.
    * When specifying flags for any of the events, they can be either numeric or named. When named, they can be combined using pipes (|).
      * Example: /sim join bob op|squelch
      * Recognized named flags: blizzard, op, speaker, admin, udp, squelch, guest, reserved, beep, pglplay, pgloff, kbkplay, wcgoff, kbksingle, kbkbegin, kbkwhite, gfoff, gfplay, pglplay2

**Notes**: To "reset" the simulation to reality can usually be achieved by rejoining the channel. If that does not work, reconnecting the bot should fix any issues.