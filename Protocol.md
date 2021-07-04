This site attempts to document the link cable protocol of Gen 1.


## Initial connection

As soon as the player enters a Pokecenter the Game Boy will be put into link-cable client mode.

When you talk to the cable-club NPC and no data has been received on the link cable, the Game Boy will become the `initiator` and start sending `0x01` over the link cable.

The other Game Boy will then act as client mode, and reply with `0x02` as soon as the player talks to the cable-club NPC.

## Lobby

While waiting for the Game Boy to save the game the initiator will keep sending `0x60`. If the other Game Boy replies with `0x60` then the game goes into the lobby state where you can select between Trading/Battling.
