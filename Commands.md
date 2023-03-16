# Commands

This section will explain about which type of commands exists, and what each commands does. In PackPack's command, they can be restricted by roles or can have cooldown as well.

***

## Type of Commands

There are 4 types of commands in this bot.

### Normal Commands

These commands can be used without any restriction. You can call it whenever, and any channels that are allowed to call the commands.

### Constraint Commands

Constraint Commands are restricted by roles. If you don't have required role to call this command, bot will deny to perform the called command, and notice you that you have to have specific role to use it.

### Timed Constraint Commands

Timed Constraint Commands require you not only specific role, but also to wait for cooldown to end. For example, once you use it, you have to wait for some amount of time to re-use it again. This is mainly because bot went through some heavy process such as generating images or gifs, so bot has potential problem that bot goes under very stressful situation if many users call this command at the same time. Also there's danger of spamming, so you are forced to wait for a bit to use this type of commands. 

These commands' timer gets applied only to you. For instance, even though you used this command, this doesn't mean that any other users have to wait for cooldown to end like you.

### Globally Timed Constraint Commands

Similarly like Timed Constraint Command, it has cooldown, but this cooldown is global. If one random user used this command, then all the other users have to wait for cooldown to end. Not many commands have this type.

***

## List of Commands

