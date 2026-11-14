# Turn Markers

The markers are lines drawn **into** the chat log, never posted to it. Nothing is stored on anybody's messages, and turning the feature off leaves no trace behind.

## What gets marked

Under the **Turn Markers** setting, each kind of marker can be switched on or off by itself: **Combats**, **Rounds** and **Turns**. **Auto Collapse** folds a combat, round or turn away once it ends; with it off, everything stays open until you fold it yourself. All four are on by default and are chosen per person.

## Why they cannot be chat messages

The obvious approach I originally did in DSCT was to post "so and so starts their turn" and let it sit in the log like everything else. That didn't work.

The system posts a hero's start of turn resource gain from `Combatant._preUpdate`, and Foundry awaits that before it calls any `preUpdateCombatant` hook, let alone `combatTurnChange`. **The message therefore exists before the turn does.**

So the Director records a **boundary** instead: the id of the last message that existed at that moment. The marker is then drawn above whatever that id points at. Message order should be identical on every client.

## Where the line lands

Recording the last message id is not quite enough, because between two turns there is usually a small pile of messages that could belong to either side.

When it records a boundary, the Director walks back over any trailing messages spoken by the combatant who is **about to** act, and puts the line above them. The rule in one sentence:

> In the gap between two turns, a message belongs to whoever speaks it if that is the next combatant, and otherwise to the turn that just ended.

That is what puts a hero's resource gain below their start marker, while end of turn effects stay above the end marker. Both end up where a reader expects them.

The walk back stops at the moment the previous turn ended, so a triggered action taken during someone else's turn stays in that turn rather than being dragged forward.

The end marker only appears once the next turn begins, because that allows for things like Villain Actions to happen on the correct turn visually even if the player already pressed "End Turn".

## Folding

Every level folds: a turn, the round holding it, and the fight holding that. Folding one level never disturbs the level below it, so opening a round gives its turns back exactly as they were left.

Nothing folds while it is still happening. The active turn stays open, as does the current round, and so does the fight until combat ends.

A choice made by hand outranks the automatic folding from then on. Choices live in `localStorage` under `turnFolds`, capped so the map cannot grow without limit.

Foundry loads older messages whenever you scroll to the top of the chat, and opening a folded turn near the top can set that off too. With **Load Older Messages** on **With a Button**, the default, they only load when you click the **Load older messages** row at the top, so fewer messages stay loaded and the chat stays quick. **On Scroll** keeps Foundry's own behaviour. Everyone sets this for themselves.

**The fold map is cached in memory on first read.** Writing `localStorage` after that does nothing until a reload, which matters when scripting the module rather than clicking it.

## Right-click menu

The Director can right-click any marker for two options:

- **Delete Marker** removes the marker together with its other half, start and end, so the log never shows one without the other. The messages under it stay where they are.
- **Delete Contained Messages** deletes every chat message inside that turn, round or combat, along with its Resource Log and Effect Log lines. It asks first and says how many it will remove, because it cannot be undone.

An end marker only shows when its start is still there. Clearing chat in the middle of a fight no longer leaves a lone **Combat Ends** with no **Draw Steel!** above it.

Clear Chat Log removes every turn marker along with the messages. To remove the markers and log lines but keep the messages, use **Clear Records** on a chat tab's right-click menu. See [Chat Tabs](Chat-Tabs#clear-records).

## Empty sections

A round nobody spoke in would otherwise leave a heading with nothing under it. Empty rounds and encounters are dropped from the **record** once they close, at load and at combat end.

Doing this at draw time is the obvious fix and the wrong one: when a fight starts nothing has been said yet, so it hides the very headings that announce it. A section is judged empty by its boundary carrying the same anchor id as its closer, which means nothing landed between them. A section with no closer is still running and is left alone.

## Squad rosters

A turn shows the roster it had when it began. A squad that loses minions later still shows its full strength on the turn it took before those losses, because the faces are recorded **with the boundary** rather than asked of the group afterwards.

## Some annoying problems I ran into (For any other developers reading this)

**`pointer-events` is inherited, and something above the chat log sets it to `none`** so the empty chat column does not swallow clicks meant for the canvas. Messages take it back with `pointer-events: all`. Anything else put in the log has to do the same or it is invisible to the mouse: `elementFromPoint` over a marker returned `CANVAS`.

**Markers are `li.message`, never `chat-message`.** Scrolling into the top of the log makes Foundry pin the view to the first `li.message` it finds, in `#onScrollLog`. A marker above that point could be scrolled to and never seen: `scrollTop = 0` settled at 155 pixels. As an `li.message` the pin lands on the marker instead. `chat-message` is the class that draws a message, and every other `.message` lookup in that log also asks for a `data-message-id`, which a marker does not have.

The same pin caused a second problem later: scrolling down from the very top snapped straight back up, even with every message already loaded and nothing left to fetch. Battle Log now stops that scroll event from reaching Foundry when there is nothing left to load.

Two smaller ones from the same evening as the first. The list does not scroll, `div.chat-scroll` does, so reading `scrollTop` off the `ol` gives a constant zero and silently turns scroll restoring into nothing. And the log carries `theme-light` even when the interface is dark, so the marker ink follows an ancestor carrying `theme-dark` rather than the log's own class, or it comes out near black on a near black message.

## Limitation Notes

- Turns from before the module was installed have no boundary, so they are not marked.
- Only the Director records. Everyone sees the markers because the record is world scoped, but a game with no Director present records nothing.
- A boundary whose anchor message has scrolled out of the rendered batch is skipped until you scroll back up to it.
