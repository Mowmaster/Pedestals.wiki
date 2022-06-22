![image](https://user-images.githubusercontent.com/10681506/144771900-8e0bbbff-4c0a-4da3-be8c-4501b1e8a0d4.png)

## Crafting
- Need an [Upgrade Base](https://github.com/Mowmaster/Pedestals/wiki/Upgrade-Base119) and a hopper. Can also be crafted back from the [Export](https://github.com/Mowmaster/Pedestals/wiki/Export119) Upgrade.

![import_crafting](https://user-images.githubusercontent.com/10681506/175167047-4fec72a0-f7a2-4fd1-8238-3f730911a41d.png)
![import2_crafting](https://user-images.githubusercontent.com/10681506/175167054-cb5529dd-bed2-4143-aef3-c943c7f74c4e.png)


## Modes
- Since [Pedestals](https://github.com/Mowmaster/Pedestals/wiki/Pedestals119) can simultaneously Transfer Items, Fluids, Energy, and Experience, the Upgrade Can Switch Modes to accommodate Importing any of the 4 you need.

![image](https://user-images.githubusercontent.com/10681506/144773684-75b8efce-af38-4058-9f95-7992c74561e6.png)

### There are 15 Modes in total, each has a Color that corresponds to the Type of material being transferred.
- Items (Yellow Color)
- Fluids (Blue)
- Energy (Red)
- Experience (Green)
- Items / Fluid
- Items / Energy
- Items / Experience
- Items / Fluid / Energy
- Items / Fluid / Experience
- Items / Energy / Experience
- Items / Fluid / Energy / Experience
- Fluid / Energy
- Fluid / Experience
- Energy / Experience
- Fluid / Energy / Experience

## [Interactions](https://github.com/Mowmaster/Pedestals/wiki/Interactions119)

- Crouch Right Click `Upgrade in Offhand` **in Air** (Cycles the Upgrades 'Mode')
- Right Click `Upgrade in Offhand` **on Pedestal Block** (Inserts Upgrade)

## Uses
- Imports items/fluids/energy/xp from the 'Below' Inventory into the Pedestal.

![image](https://user-images.githubusercontent.com/10681506/144772163-ad9f7919-3854-48ed-b767-0417c51fd149.png)

- In the Image, the Barrel is Considered `BELOW` for all 6 [[Pedestals]] placed on it.
    - The Barrel is just an example inventory, any other blocks (or minecarts/boats) you can hopper items out of could be used in its place.

## [On Collide](https://github.com/Mowmaster/Pedestals/wiki/No-Collide119) Features
- When the Player Collides with the Pedestal, The Upgrade will try to suck items/fluid from buckets/or xp from the players inventory, while respecting the 'Mode' and Filter in the pedestal.