# What is SPMod?
SPMod is a [Metamod's](https://github.com/theAsmodai/metamod-r) plugin which is intended to be used as plugin system for Half-Life 1 game and its derivatives. It uses [SourcePawn](https://github.com/alliedmodders/sourcepawn) as scripting language and allows to change completely the rules of a game or can ease the server administration by adding commands. SPMod's abilites can be extended by writing extensions, known as modules.

# Current state
#### Implemented
- Plugin system
- Forward system
- Native system
- Global object which gives access to other components of SPMod
- Logging system (partially)
  - Log messages to file (undone)
- Cvar system
  - Tracing cvars (undone)
- Formatting
- Creating natives by plugins
- Commands system
- Tasks system
- Cvar Manager
- Menu system
#### Not implemented 
- Translator system
- (Log)Event system
- File system
- String natives
- Querying for modules
- Modules for supported games
- Games' modules (cstrike / czero, dod, tfc)

# Supported games (in future)
None of those games are currently supported due to current state of SPMod.
- Half-Life
- Counter-Strike
- Counter-Strike: Condition Zero
- Day of Defeat
- Team Fortress Classic