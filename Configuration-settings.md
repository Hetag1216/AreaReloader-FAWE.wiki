###   Debug:

    Enabled: false

**Enables/disables the debugging option.
Every action executed by the plugin will be analyzed and printed to the debug.txt file located at /AreaReloader-FAWE/debug.txt**
***
###   Updater:

    Enabled: true
**Enables/disables the updater.
The updater will notice you by printing a message in console whenever a new version of the plugin has been released.**

***
###   Metrics:

    Enabled: true
**Enables/disables the metrics function.
This allows the developer to monitor the plugin's distribution, I invite you to keep it enabled!**

***
###   Announcer:

    Enabled: true

**Enables/disables the announcer.
This is a simple announcer to invite server owners to contribute and support the project.**

***
###   AreaLoading:

    GlobalInterval: 500
**The global interval between runs every area will respect by default, this manages the interval speed of the loading process (ex. 1 section every 500ms)**

    FastMode: true
**Whether or not the loading should happen using the fast mode function, this can increase the block placing speed but may affect your server performance.**

    Percentage: 15
**How often the status of the area loading should be displayed (ex. every 15%)**

***
###   AutoReload:

    Checker: true
**Whether or not the auto reload (AreaScheduler) function should be enabled or not, if you wish not to use this function you can disable to reduce the plugin's impact on your server's performance.**

    Notify:
      Admins: true
      Console: true
**Whether or not admins and/or console should be notified when an area automatically reloads.**

***
### Config:

  Version: 1.1

**Up to date configuration's version, this allows to monitor and notify when a config version mismatch is found, if you receive such a warning it's highly recommended to reset your configurations.**
