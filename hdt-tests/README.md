# hdt-tests

Replays for Hearthstone Deck Tracker's tests (HDTTests), which clone this repository into `HDTTests/logdata`.
A test plays one through HDT and checks what it knows about the cards at a point in the game.

Each replay is an hsreplay XML document converted from a real Power.log with python-hsreplay, as HSReplay.net does.
Before it is committed:

- the player names are replaced with placeholders (`Player1#1001`, `Player2#1002`);
- `accountHi` and `accountLo` are replaced with fixed fake values (`accountLo` stays 0 where it is 0);
- the replay URL comment at the end of the file is removed.

| File | Game |
|---|---|
| `friendly_standard_mage_vs_mage.hsreplay.xml` | Friendly challenge, Standard, Mage against Mage. The local player is PLAYER_ID 1. |
