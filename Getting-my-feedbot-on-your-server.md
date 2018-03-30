Naturally, I run my own instance of this bot. It's called "feedbot". Most of the feeds it's set up with are specific to Elite: Dangerous. If you run a Discord for an Elite: Dangerous group, you can talk to me about adding my feedbot to your server.

## Setup
These are all steps that should be done by the server owner.

1. Click this: https://discordapp.com/oauth2/authorize?&client_id=171456214650191876&scope=bot&permissions=153600
2. Figure out which room you want it to send messages to. Most opt for a "news" channel. Please just one or two rooms.
3. Give the bot permission to "Send Messages" to the room you want it in. I highly recommend also giving it "Embed Links" permissions. "TTS" and "Everyone" aren't normally used for this kind of setup, and you don't need to give it those.
4. If I'm not on your server with permissions to your "news" room:
    1. Go into your Discord client settings, under "Appearance", and turn on "Developer Mode".
    2. Right click your "news" room, select "Copy ID".
5. Submit an Issue ticket in this project with:
    1. The name of your discord server
    2. Contact info to reach you
    3. The id number for your room
    4. The feeds you want
6. Give me a week or so.

## Feeds available
* Discord status updates (find out when Discord is having problems) -- https://discord.statuspage.io/
* E:D Community site stuff:
   * galnet news -- https://community.elitedangerous.com/galnet-rss
   * news items from E:D community site -- https://community.elitedangerous.com/taxonomy/term/6/feed
   * fansites --  https://community.elitedangerous.com/taxonomy/term/12/feed
* Frontier Forums stuff:
   * FDev forums CG info -- https://forums.frontier.co.uk/external.php?type=RSS2&forumids=176
   * Elite Dangerous newsletters -- https://forums.frontier.co.uk/external.php?type=RSS2&forumids=73
   * Elite Dangerous patch note -- https://forums.frontier.co.uk/external.php?type=RSS2&forumids=74
   * Elite Dangerous dev updates -- https://forums.frontier.co.uk/external.php?type=RSS2&forumids=167
   * Elite Dangerous News and Updates (catches a few things missed in prior 3, but rarely ever causes a double post because ids are same in both feeds) --  https://forums.frontier.co.uk/external.php?type=RSS2&forumids=39
   * ED devtracker --  https://miggy.org/games/elite-dangerous/devtracker/ (I highly recommend this go into its own room)
* Reddit stuff:
   * /r/EliteCG -- https://www.reddit.com/r/EliteCG/new/
   * /r/EliteOne -- https://www.reddit.com/r/EliteOne/new/.rss
* Other awesome community stuff:
   * Hutton Orbital Podcast (posts link to mp3 weekly) -- http://feeds.feedburner.com/HuttonOrbital
   * Lave Radio podcast -- http://laveradio.com/feed/laveradio.xml
   * Fangs Comic -- http://fangs.ink/feed.xml
   * Elite: Dangerous Role Playing Game -- https://www.edrpg.co.uk/blog
   * Nice E:D blog -- http://www.elite-dangerous-blog.co.uk
* Tracking what's going on with code for various projects:
   * coriolis.io code releases -- https://github.com/cmmcleod/coriolis/releases.atom
   * EDMarketConnector releases -- https://github.com/Marginal/EDMarketConnector/releases.atom
   * EDMarketConnector commits -- https://github.com/Marginal/EDMarketConnector/commits/master.atom
   * EDDN Commits -- https://github.com/jamesremuscat/EDDN/commits/master.atom
   * edassets.org commits -- https://github.com/SpyTec/EDAssets/commits.atom
   * EDSM Commits -- http://git.edsm.net:9090/EDSM/FrontEnd/commits/master.atom

Feeds beyond that set are only available to friends and allies of myself, Dark Echo or GalCop. Or for groups that provide a service to everybody (such as Fuel Rats, elite developers, etc). If there's a feed you find that is likely of interest to many people, I may be willing to set that up.

I may also make some Pokemon Go feeds available. I'll need help identifying the best feeds for that.
