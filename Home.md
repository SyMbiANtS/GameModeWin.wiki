## Welcome to the GameMode for Win X wiki!

> ##  Big post about what is happening here [steam](http://steamcommunity.com/sharedfiles/filedetails/?id=476760198)
> ##  Часть на русском языке [Steam](http://steamcommunity.com/groups/symbiants#announcements/detail/823418975648280408)

Disabled Services
* windows update (+appStore updates)
* windows notifications (+ diagnostic tracking, telemetry, appcompatibility)
* windows defender (with local override you can switch off defender as usual and it will save off state)
* windows search (indexing, + .net.clr_optimization +cortana)
* superfetch
* runtime broker
* and some tcp/udp network parameters tweak

> ### you can change it all using gpedit.msc + services.msc or regedit
> #### I've just made the process handy

#### Why not just .reg file?  - .reg file cannot delete values and subtrees and you can choose options here