# Battle Phase

A battle phase is a distinct segment of gameplay with its own rules.

## Your good ol' Battle Phase
So, think of a typical turn-based RPG:
1. Battle starts, you don't have immediate control of your characters
2. Either the opponent or you get the first turn
3. You start choosing your actions
4. You tell the game to execute that particular set of actions.
5. You watch the outcome of your decisions.

You can divide battle phases in any way you want, but they are separate and may or may not let the user interact, let time pass, or animations play.

## Different uses
Not counting the intro and outro phases for these systems, all of them seem to have a transition in and out of battle.
(Final Fantasy fanfare starts sounding in your head)

### Final Fantasy with ATB
There are no turns, battle is a flow state.
- **Waiting phase** - where enemies can attack you.
- **Planning phase** - one or more of your characters is ready to act; the interface pops up and you can select different commands through using the UI.
- **Action phase** - this could be merged with the waiting phase, but your character acts out your orders here.
And back to waiting. JRPG players love waiting for bars to fill.

### Dragon Quest
- **Planning phase** - you plan the actions for every and each of your characters at the start of a turn. You can take your time, nothing happens in the meantime.
- **Action phase** - every ally and opponent act in sequence, following a somewhat randomized order that involves their speed stat (faster characters tend to act first). You watch as the whole turn is executed.
And back to planning, until one of the two parties is defeated.