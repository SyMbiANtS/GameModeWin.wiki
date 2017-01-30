## Welcome to the GameMode for Win X wiki!

### written in c#, use [vs2015](https://www.visualstudio.com/downloads/) or [vsCode](https://www.microsoft.com/net/core#windows) or [find how](http://stackoverflow.com/questions/18286855/how-can-i-compile-and-run-c-sharp-program-without-using-visual-studio) to [build app](http://stackoverflow.com/questions/32070490/how-to-build-net-4-6-framework-app-without-visual-studio-installed) without it

> ##  Big post about what is happening here [steam](http://steamcommunity.com/sharedfiles/filedetails/?id=476760198)
> ##  Часть на русском языке [Steam](http://steamcommunity.com/groups/symbiants#announcements/detail/823418975648280408)

Disabled Services
* windows update (+appStore updates)
* windows notifications (+ diagnostic tracking, telemetry, appcompatibility)
* windows defender (with local override you can switch off defender as usual and it will save off state)
* windows search (indexing, + .net.clr_optimization +cortana)
* superfetch (prefetch and superfetch should be turned off sor SSD)
* runtime broker
* and some tcp/udp network parameters tweak

> ### you can change it all using gpedit.msc + services.msc or regedit
> #### I've just made the process handy

#### Why not just .reg file?  - .reg file cannot delete values and subtrees, you can choose options

> ## it is tested and published in [softpedia](http://www.softpedia.com/get/Tweak/System-Tweak/GameMode-Windows-10.shtml)
