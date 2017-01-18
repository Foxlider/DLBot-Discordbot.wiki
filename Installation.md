#[DL Bot Wiki](https://github.com/Foxlider/DLBot-Discordbot/wiki/)#

##Installation##

I recommand pyzo IDE with the bot.
You also need to install some stuff in order to have some voice or music.

###Install commands###

Basic Installation : 

    python -m pip install discord.py
    git clone [...]

Voice Installation : 

    python -m pip install websockets
    python -m pip install aiohttp
    python -m pip install PyNaCl
    python -m pip install discord.py[voice]
    git clone [...]

You will also need feedparser library for the GalNet RSS feed to work.
Just type `python -m pip install feedparser`

>Note : In version *v0.1.7a*, if *feedparser* is not installed, it will crash. This will be fixed.

