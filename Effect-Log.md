# Effect Log

The Effect Log puts a line in chat when a condition or effect starts on a creature, and another when it ends, so you can see what was on whom, who put it there, and why it went away.

<div align="center">
  <table>
    <tr>
      <td><img src="https://raw.githubusercontent.com/TheGenieOfTheCode/draw-steel-battle-log/main/images/effect-log-dark.png" alt="The Effect Log in the dark theme. A goblin is Slowed by a hero's ability, and at the end of its turn the goblin saves and the Slowed line ends with saved." width="300"></td>
      <td><img src="https://raw.githubusercontent.com/TheGenieOfTheCode/draw-steel-battle-log/main/images/effect-log-light.png" alt="The same lines in the light theme" width="300"></td>
    </tr>
  </table>
</div>

## What gets logged

- Conditions and effects placed on a creature. Passive effects that come from a creature's own items are not logged.
- Winded, on heroes and on monsters that aren't minions.
- Dying, on heroes only.

Dead is never logged, since [Draw Steel: Death Tracker](https://github.com/TheGenieOfTheCode/draw-steel-death-tracker) announces deaths, and minions never get Winded lines.

Only during combat, unless the Director turns on **Log Outside of Combat**, the same setting the Resource Log uses.

## Reading a line

A plus starts an effect and a minus ends it. From left to right: the creature's portrait and name, the effect's icon and name, and on an end line, why it ended.

A start line shows a small token of whoever applied the effect, when that is known. Hovering it shows the ability and who used it, for example "Judgment, from Khorisa".

The same effect from the same source landing on several minions of the same type at once is one line, read in the plural: "Darts". Anything else gets a line of its own. Every portrait is shown, overlapping. Hovering the effect lists every name.

## Why it ended

- **saved**: the creature made its saving throw.
- **end of turn**, **start of turn**, **end of round**, **end of combat**, **respite**: its duration ran out.
- **removed**: somebody deleted it.
- **cleansed**: an ability cleansed it, through [Draw Steel: Combat Tools](https://github.com/TheGenieOfTheCode/draw-steel-combat-tools).
- **turned off**: it was disabled. Turning it back on starts a new line marked **turned back on**.

## Mistakes don't stay in the log

An effect added and removed again within two seconds leaves no lines at all, so a misclick and its correction disappear.

Re-applying something that was just removed reads as one start line, not an end and a new start.

## Who sees what

Effects on the heroes are shown to everyone.

On monsters, players see conditions, and effects that came from an ability. Anything else on a monster, like a custom effect the Director made, is shown to the Director only.

Lines about a hidden creature start hidden from the players, as in the Resource Log, and hovering a line gives the Director the same two buttons: hide it from the players, or delete it.

The heart beside Export Chat Log hides both logs for you, and only for you.

## How it works

It is stored and drawn the same way as the [Resource Log](Resource-Log): the Director records each line into a world setting, capped at the last 600, and every client draws them into its own chat log, mixed in with Resource Log lines in the order they happened.

Who applied an effect comes from wherever the system or a module left it: the ability the effect came from for the system's Apply Effect buttons, the source the system writes on a condition imposed on a target, and Combat Tools' own records for its effects.

## For module developers

Effects a module uses for its own bookkeeping would clutter the log. Set this flag on them and Battle Log skips them:

```js
flags: { "draw-steel-ctlib": { noLog: true } }
```

`flags["draw-steel-battle-log"].noLog` works too, but CTLib's scope is the safe choice, since Foundry only accepts flags for packages that are active.

To give an end line a reason, pass it when deleting:

```js
effect.delete({ ctlib: { endReason: "cleansed" } });
```

## Some annoying problems I ran into

- **A successful save doesn't delete the effect.** The system marks it expired and keeps it until the fight ends, and the saving throw's chat message arrives just after. So an end line waits a few seconds for that message, turns into "saved" if one comes, and moves below it so it reads in order. The message is meant to say which effect it was for, but that link is lost when the roll is posted, so Battle Log matches it by the creature who rolled, and only against effects that end on a save.
- **Expired effects are deleted at the end of combat with no explanation.** Those deletes would read as a second end for something that already ended, so an effect that already expired is never logged again when it's deleted.
- **Re-applying a condition is a delete followed by a create.** Without catching that, re-applying Slowed read as "Slowed removed" then "Slowed" straight after.
