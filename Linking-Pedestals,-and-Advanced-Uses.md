#  (1.16 ONLY) - Check Sidebar for 1.19 Entries

### YouTube Videos over the topics found here: 
- [A Guide To Pedestals - EP3: Linking](https://www.youtube.com/watch?v=J0Cdae1BW1U&list=PLGf2GqfaSfvenNQMkkfqjaOV13FU_hhNY&index=3&t=2s)
- [A Guide To Pedestals - EP4: Redstone Controls](https://www.youtube.com/watch?v=0_EFpmiO00Q&list=PLGf2GqfaSfvenNQMkkfqjaOV13FU_hhNY&index=4)
- [A Guide To Pedestals - EP5: Pedestal Augments](https://www.youtube.com/watch?v=RBopcOe2sao&list=PLGf2GqfaSfvenNQMkkfqjaOV13FU_hhNY&index=5)

### Pedestal Linking
- Shift + R-Click with the [[Linking Tool]] on the pedestal that will be RECEIVING items.
    - The [[Linking Tool]] will now glow, the tooltip will also show you the cords for the selected block.
    - With the wand in hand, an area of particles will appear, showing you within what area around the receiver you can connect to.
- Shift + R-Click with the [[Linking Tool]] (That has a a stored location to link to) on a pedestal that will be SENDING items.
    - You should get a chat message that tells you if it was successful or not.
- Sender Pedestals can send to a MAX of 8 Receiver Pedestals.
- Receiver Pedestals can receive from ANY number of Sender Pedestals.

### Redstone Control
A pedestal powered by redstone:
- Cannot be sent Items, Exp, Energy, or Fluids.
- Will prevent its Upgrade from functioning.
- Will prevent being teleported to (if connected to a Teleporter upgraded pedestal)
- Pedestals Emit Redstone when a comparator has been set to read its inventory. 
- (Like any other inventory)
You can create some custom routing situations with pedestals just using the redstone control.

### Pedestal Augments
These Upgrades only effect the rate at which a pedestal SENDS items, so there is no need to upgrade both a sender and receiver unless the receiver sends its items to a chained receiver.
- Pedestal Speed Augment
    - Crafted with the [[Linking Tool]] and a diamond.
    - 5 Upgrades can be used on a pedestal as a time.
    - The Speed Upgrade decreases the delay when sending items from 20ticks(default), 10t, 5t, 3t, 2t, 1t.
- Pedestal Transfer Capacity Augment
    - Crafted with the [[Linking Tool]] and an emerald.
    - 5 Upgrades can be used on a pedestal as a time.
    - The Capacity Upgrade Increases the amount of items sent per interval, from 4items(default), 8i, 16i, 32i, 48i, 64i.

- What this means, is that if fully upgraded a pedestal can send items at a rate of 64 items per tick.
    - A Warning, Speeding up too many pedestals in a small area can cause some lag (FPS and Server Depending on what is setup).

![Crazy Wheat Farm](https://media.giphy.com/media/LS3SFS9m1llByzLWI8/giphy.gif)