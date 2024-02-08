# Available commands for sgbot (prefix with !):

* `0lunch`: How long until next Friday lunch? 
* `8ball`: The Magic 8 Ball
* `bofh`: Display witty fortunes for sysadmins
* `calc <formula>`: Simple, in-line calculator, evaluates <formula> and returns the answer
* `cool`: silly response to this statement
* `dns`: It's always DNS
* `doh`: play Homer sound
* `donut <name>`: tell <name> to go and take a flying fuck at a rolling donut (FOAAS)
* `everything`: fuck everything (FOAAS)
* `everyone`: everyone can go and fuck off (FOAAS)
* `flip`: flip a coin
* `friday`: Is it Friday yet?
* `google`: google that shit
* `gtfo`: time to go
* `help`: Display this help
* `holy`: holy fuck (FOAAS)
* `idm`: When is it IDM time?
* `kahn`: play Khan sound
* `linus`: witty fuck off that only Linus Torvalds could say (FOAAS)
* `lunch`: how long until next K-SLUG lunch?
* `no`: fuck no (FOAAS)
* `off <name>`: tell <name> to fuck off (FOAAS)
* `plam`: because sometimes facepalm isn't enough
* `rfo [<name>]`: random FOAAS selection (FOAAS)
* `rimshot`: print url for rimshot sound
* `roll [d4|d6|d8|d10|d12|d20]`: roll the selected die, `d6` is default if not provided
* `roy`: every tech support call ever
* `rum`: say something piratey
* `spell <word>`: Simple spellchecker, looks up <word> and suggests replacements if needed
* `tada`: print url for tada sound
* `tequila`: drinks are on me
* `this`: fuck this (FOAAS)
* `that`: fuck that (FOAAS)
* `train <name>`: all aboard the fail train
* `trombone`: print url for sad trombone sound
* `up <name>`: <name> really fucked up (FOAAS)
* `USA`: wouldn't it be great?
* `vodka`: just like from the old country
* `weather [<location>]`: Display weather report for <location> or MHK if not indicated
* `whiskey`: for those really difficult days
* `woot [img] [buy]`: Display today's Woot.com special, optionally include image and/or "buy now" URL
* `yeah <name>`: fuck yeah! (FOAAS)
* `you <name>`: tell <name>, fuck you (FOAAS)

## Special set of commands just for RT (requires the bot to have rt-cli and a local configuration for RT)
* `rtdel|rtdelete <ticket>`: delete the specified ticket
* `rtres|rtresolve <ticket>`: resolve the specified ticket
* `rttake <ticket>`: take the specified unowned ticket for yourself (as specified in local RT config)
* `rtgive <ticket> <user>`: assign the specified ticket to the specified user
* `rtuntake <ticket>`: revert ownership of the specified ticket to nobody
* `rtsteal <ticket>`: steal the specified already-owned ticket for yourself (as specified in local RT config)
* `rtcomment <ticket> <comment>`: add a comment to the specified ticket
* `rtreq <ticket> <requestor email>`: assign the specified email as the requestor for the specified ticket
* `rtcc <ticket> <cc email>`: add the specified email as a CC for the specified ticket
* `rtadmincc <ticket> <admincc email>`: add the specified email as an AdminCC for the specified ticket
