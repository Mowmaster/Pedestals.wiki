![image](https://user-images.githubusercontent.com/10681506/232183253-4c641a2b-a5f5-49a0-9655-1054852ca878.png)

## Crafting
![image](https://user-images.githubusercontent.com/10681506/232183263-dfeb0461-18d9-4a96-b436-28c078a60c26.png)
- Need an [Upgrade Base](https://github.com/Mowmaster/Pedestals/wiki/Upgrade-Base119), and a sticky piston.

## Modes
- None

## [Interactions](https://github.com/Mowmaster/Pedestals/wiki/Interactions119)

- Right Click `Upgrade in Offhand` **on Pedestal Block** (Inserts Upgrade)

## [Setup](https://github.com/Mowmaster/Pedestals/wiki/Work-Cards119)

- Requires a [Work Card (Area)](https://github.com/Mowmaster/Pedestals/wiki/Card_WorkArea119) to be offhand inserted.

## Uses
**DOES NOT WORK FOR CROP/PLANT/SAPLING ITEMS**
- Iterates through each block position in the selected area
  - Work (Area) Automatically creates a list of ALL block positions from the selected area (box) and on a loop places all blocks (multiple at a time) from items in the pedestals inventory (if those items are blocks).

  - Will fill the selected box area with the given item blocks.

![image](https://user-images.githubusercontent.com/10681506/232182604-cb64a82e-9dad-4421-880e-9387db12d2c0.png)

  - If you select a 1 block high cube, it will attempt to fill from bedrock to world height with the given item blocks

![image](https://user-images.githubusercontent.com/10681506/232183161-91198d01-7c5d-4d7a-ac41-804f004cf60c.png)

## [Filter](https://github.com/Mowmaster/Pedestals/wiki/Filters119) Compatibility
- Works with 'Machine' Type filters, will only break blocks based on how the filter was setup.
  - Tag Filter (Machines)
  - Block Filter (Exact)
  - Block Filter (Fuzzy)

![image](https://user-images.githubusercontent.com/10681506/232180043-331b1ae6-f85c-48b0-8163-4f0051e7dfac.png)

(Not showing images for each filter as an example, refer back to the Block Placer Upgrade for those examples)

## [Modification Infusion]()
- Speed (How fast the machine places (multiple) blocks)

![image](https://user-images.githubusercontent.com/10681506/232183380-8c475644-3563-4d2d-9b4a-689e4aed698a.png)
![image](https://user-images.githubusercontent.com/10681506/232183388-b0b7919f-6c22-4c35-bb5c-a6ae6fec04ed.png)

- Block Manipulation (How many Blocks it Places at a time [default 4])

![image](https://user-images.githubusercontent.com/10681506/232183460-bf762a5c-aff4-4ede-97b0-74e2724641c6.png)
![image](https://user-images.githubusercontent.com/10681506/232183450-e0e1a439-97e8-4fa3-90c3-bb1ef104b160.png)

- Range (Work Area Selection Range, The blue box when you right click an upgrade tool on the pedestal with the upgrade)

![image](https://user-images.githubusercontent.com/10681506/232183528-9bfaafa9-8f0d-4527-b9ad-22ca3d670066.png)
![image](https://user-images.githubusercontent.com/10681506/232183549-89c44dd8-f36f-444d-b594-ca686bd7ad74.png)

- Area (How large the selection box can be [square radius with 8 being the default radius]) _Config Option for Pack devs_

![image](https://user-images.githubusercontent.com/10681506/232183664-3960d90b-cf0d-4ac6-807a-2998910955cd.png)
