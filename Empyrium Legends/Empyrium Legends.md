## Goal

The goal is to score enough points to win: 6 points or more is needed. Eliminating an enemy Champion on the board makes your team gain 2 points. Also, players can score 1 point by moving onto cells of a Scoring Zone.
## Board

Huge rectangular hexgrid board.
## Teams

Can be played in 2v2 up to 5v5
## Champions

Each player plays a unique champion using 1 Champion Card, 3 Spell Cards, 1 Illustration Card to insert on 1 Pawn.
All players starts with 3 face-down Spell Cards (face-down means locked). On any level, the player can play their Champion card effects. On level 2, the player unlocks a Spell Card among face-down cards, then same on level 3 and level 4. Unlocked Spell Cards can be played.
All players start at level 1. All players level up at the start of rounds except the first one. Max level 5.
## Cards

There are 3 different cards types, including:
- The **Illustration** card that is not mechanic but is only used to be inserted on the Player Pawn.
- The **Champion** card that represents the champion being played, with 4 statistics and base abilities.
- The **Spell** card that is reserved for a Champion, has to be unlocked to be played and they have cooldowns (in turns).

## Market

Extensible: can sell new champion decks.

## Game Turns

Each player rolls a dice 6. The player with the higher result starts their turn; if there is a tie between 2 or more players (like 3 players who rolled 6), restart the rolls with only those players to fight the starting turn.

Different actions types for a player are:
- **Attack:** Active player's Champion pawn deals damage equal to **{STRENGTH}** to an enemy champion within **{RANGE}**
- **Move:** Active player moves their Champion pawn up to **{MOVEMENT}** cells on the board.
- **Cast:** Active player plays the effects of 1 ready Spell Card. Then puts Cooldown Tokens on it equal to the specified Cooldown number (on that card), it's not ready anymore.
- **Signature**: Active players plays the effects of their Champion Card.

Each player removes one "**Cooldown Token**" from each of their Spell Card when it's their turn. If there are no Cooldown Tokens on a Spell Card, it means that card is ready.

The active player can but is not obligated, to **Cast** all their ready Spell cards in any order, mixed with **Signature**. They can also **Attack** or **Move** once before or after **Cast**/**Signature** and in any order.

Once a Champion goes down to 0 Vitality or less, the player puts it outside the board and cannot play until the next round. Dealing damage to a Champion reduces its Vitality by that amount. At the beginning of a round, each player puts their Champion pawn in the "base zone" of their team (with reset Vitality).
