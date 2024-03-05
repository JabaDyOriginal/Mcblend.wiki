# World
## Fix World
### What is fix world and what does it do ?
Fix World - is a feature that fixes world

Fix World button does:

1. Set Alpha hashed in alpha settings of material, for water and glass it sets alpha blend
2. Set the right interpolation for the textures
3. Connect alpha of the textures to Principled BSDF
4. For blocks that should emit light it connects texture to the Principled BSDF's emission

Optional:

* Backface Culling (Bool) - This will add to some of the materials backface culling, both on cycles and eevee
# Sky
## Create Sky
### What is create sky and what does it do ?
Optional:

* Create Clouds (Bool) - This will add clouds above the scene

### What can you do with clouds?
1. Layer count - creates additional clouds at different heights.
> You can control their location.
2. Density factor
> This setting controls the amount of clouds
3. Offset clouds
4. Subdivisions - the number of clouds decreases, but their size increases
> Subdivision can be from 1 to 6
5. You can change the seed of random clouds generator
6. Choice between how they will look, flat _(2D)_ or 3D

# Materials
## Upgraded Materials
### What is upgraded materials and what does it do ?
Upgraded Materials - is a feature that replace one material with another (By default it replaces world's materials, for example stone, with my materials)

Upgrade materials button replaces materials with another materials (These pairs of materials are in Data.py)

### How to make custom upgraded materials ?
1. First of all you need to make your material in Mcblend > Materials > materials.blend
2. Then go to Data.py and in Materials_Array write the name of original material that will be replaced, then the name of the material of the block/item, after that we write the name of the material that will be replaced with. This is what it looks like:

}

    "Lantern": {

        "Original Material": "lantern",

        "Upgraded Material": "{your material}",

3. Now you need to exclude blocks that have similar names, otherwise the upgrade material will work on them too. For example:

}

    "Lantern": {

        "Original Material": "lantern",

        "Upgraded Material": "{your material}",

        "Exclude": "soul_lantern, redstone_lamp, sea_lantern"

* Keep in mind that "Material that will be replaced" is a keyword to find material, so it can cause some miss replacement
