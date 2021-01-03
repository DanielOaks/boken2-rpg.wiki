# Scripting

Scripting is done in Lua, provided by [Fengari](https://fengari.io). We use Lua to create a more clear separation between the engine and the game itself, and because Lua's designed to be more beginner-friendly and human-readable than javascript.

For AI dialogue, we aim to use some techniques from [this talk at GDC](https://youtu.be/tAbBID3N64A). With these sort of games it's pretty common to mindlessly, quickly skip and rush through areas, and having a system like this in place might help make taking your time in those spaces feel more rewarding.

But for our dialogue sequences, we'll likely use branching 'pages' of dialogue with tags that allow printing, conditionals, and etc similar to how Liquid templating feels, because I like Liquid a bunch.

# Scripts

Scripts are Lua scripts that run on certain conditions.

These can be:

- On specific events (e.g. `'creatureKilled and creature is dragon' -> one more tally added to the 'kill dragons' quest`).
- When certain conditions are true (e.g. `'angelaInSight and playerWearing.coolHat' -> angelaSeenCoolHat = true; angelaSays"HeyCoolHat"`).

The 'dialogue' will likely be shorthanded, so that each 'trigger' can set off either a Lua script or just a piece of dialogue and some state change that gets assigned - see the above gdc talk for reference.

# Quests

Each quest will need:

- Preconditions for the quest being active (think the dialogue system/talk linked above).
- Set of standard data members (with defaults/etc), think the state of that particular quest, etc etc.
- Can view all the 'probably related scripting' e.g. all the AI dialogue/schedule/etc triggers that contain the name of this quest, from here.

# Characters

- Name.
- Schedule: Standard schedule, where they'll be at what time. Can add more specific schedules with sets of preconditions, e.g. `'season is summer' -> spend s'more time out in the flower fields`.
- Goals? idk lol, think about that oblivion talk where each character had goals to fulfill, maybe eat if hungry, etc etc, and try to automagically fulfill those goals. idk lol. probably too much work for not enough gain.
- Can view all 'probably related scripting', e.g. all the AI dialogue triggers that involve this character, from here.