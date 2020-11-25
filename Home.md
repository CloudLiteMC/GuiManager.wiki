### Welcome

Hello and welcome to the GuiManager docs! Here you will find ever single piece of information for configuration you can find!
In case you didn't know already GuiManager is a high performance, versatile and very customizable Menu plugin aimed to help better support needs for CloudliteMC (My server) but also many other servers! GuiManager's Gui config system runs on JSON, meaning that there is not more pesky YAML formatting errors (Unless your mess up JSON Syntax hehe but that's hard to do)!

### Why another menu plugin?

When I set out to create CloudliteMC in mid 2020 I wanted a truly custom experience for my players, and to achieve this I thought what better way to make a custom experience than to add in custom items, recipes and weapons! All of these items had custom textures using the CustomModelData and upon trying a few unnamed Menu plugin I soon realized that CMD was not functioning on some menus; and that some menu plugins did not even have this feature! Yes, some menus do actually claim to have this feature on they're wiki but when attempted they CMD failed, and asking for support was no help as most developers just brushed me aside! So out of pure anger and spite I made a whole ass gui plugin just to have the one feature i wanted, and though it would be nice to open source it for everyone to use!

### K didn't ask for a backstory, but How Do I Get Started?

There is a few things you need to know before installing GuiManager:

1. GuiManager relies on a external API for repeating methods, registering commands & events, however this is compiled into the plugin so that you don't have to have the API running as a plugin on your server! "K, why mention it then", Well when starting your server you might receive a warning similar to this: `[GuiManager] Loaded class net.cloudlite.api.commandapi.CloudliteCommand from {any word here} which is not a depend, softdepend or loadbefore of this plugin.`. However do not be alarmed! This is just because CloudliteAPI is not a running plugin on your server (And it never will be while, compiling the API with the plugin increases the jar file size by like 240Kb, but saves more resources for your server)!

2. ***PlaceholderAPI Must be installed on your server for this plugin to load*** This is because every single Gui string (Yes, every single last string you see inside of a Gui including the title) is parsed through PlaceholderAPI 

Now that you know that, here is a simple guide:

1. Put the plugin jar file into your `/plugins` folder
2. Restart your server
3. Ensure that `/plugins/GuiManager/guis` has been created and you are good to go!