# Creating Custom Presets
Instead of using the default `physBone`, and `physBoob`, you can create or edit custom presets using [setPreset()](https://github.com/ChloeSpacedOut/figura-physbone-api/wiki/Documentation#setpreset). If you create your preset before entity_init, physBoneAPI will use your custom presets during automatic physBone generation, meaning you can use it as a prefix in Blockbench. You can also update an existing physBone with [updateWithPreset()](https://github.com/ChloeSpacedOut/figura-physbone-api/wiki/Documentation#updatewithpreset).

# Creating PhysBones with Scripting
Instead of using a prefix in blockbench, you can easily create a physBone with [newPhysBone()](https://github.com/ChloeSpacedOut/figura-physbone-api/wiki/Documentation#newphysbone). Include your chosen preset as the first parameter (`physBone`, `physBoob, or a preset you created). This function will return your physBone, which can be used as an alternate method of accessing your physBone. For example:
```lua
local myBone = models.model.Head.physHair:newPhysBone("physBone")
myBone:setRotMod(vec(-90,0,0))
    :setSpringForce(70)
    :setEquilibrium(vec(1,0,0))
```
You also have the option of using [newPhysBone()](https://github.com/ChloeSpacedOut/figura-physbone-api/wiki/Documentation#newphysbone-1)

# Aligning your PhysBones Manually
Instead of using [boneEnd](https://github.com/ChloeSpacedOut/figura-physbone-api/wiki#fixing-incorrect-length-and-rotation), you can also manually align your physBones with [setRotMod()](https://github.com/ChloeSpacedOut/figura-physbone-api/wiki/Documentation#setrotmod). This is simply a rotation that is applied to your model parts inside your physbone. Rotations are executed in reverse, meaning you can simply set your rotMod to the opposite of your model part's rotation without any issues. This may lead to unexpected behavior though. Conventionally objects are rotated by XYZ, not ZYX, and order of execution in Euler rotations affects the final rotation.

# Setting up Springs Manually
Instead of using [springForce](https://github.com/ChloeSpacedOut/figura-physbone-api/wiki#applying-a-spring-force) in Blockbench, you can set up springs easily in your script. First, set your spring force using the [setSpringForce()](https://github.com/ChloeSpacedOut/figura-physbone-api/wiki/Documentation#setspringforce) function. Then, with [setEquilibrium()](https://github.com/ChloeSpacedOut/figura-physbone-api/wiki/Documentation#setequilibrium), you can define a vector (relative to your physBone's parent) to pull your physBone in. An example of this might look like:
```lua
local physBone = require('physBoneAPI')
function events.entity_init()
    physBone.myPhysBone:setSpringForce(70)
        :setEquilibrium(vec(0,0,-1))
end

```

# Collider Nodes
Creating a collider is explained [here](https://github.com/ChloeSpacedOut/figura-physbone-api/wiki#creating-a-collider). You currently cannot create or remove a collider with scripting, but this is planned.

By default, physBones only interact with colliders at a singular point, at the tip of a physBone's default length. This is your physBone's collision node, and is visible as a light blue dot in debug mode.

You can manipulate nodes in the following ways:

## Node Radius
With [setNodeRadius()](https://github.com/ChloeSpacedOut/figura-physbone-api/wiki/Documentation#setnoderadius), you can make your node interact with colliders further away in a spherical radius. In debug mode, the radius is visible with a sphere mesh that expands based on the radius.

<img src="https://github.com/user-attachments/assets/e1dad192-afdb-4df5-9a29-a2da296f0a18" width="400">

## Node End point
With [setNodeEnd()](https://github.com/ChloeSpacedOut/figura-physbone-api/wiki/Documentation#setnodeend), you can change the point down the physBone your node will be placed

<img src="https://github.com/user-attachments/assets/5227d2cb-52bb-4ffb-8e97-2ca944d6ce1f" width="400">

## Node Density
With [setNodeDensity()](https://github.com/ChloeSpacedOut/figura-physbone-api/wiki/Documentation#setnodedensity), you can define how many nodes you want your physBone to have. It will distribute them evenly down the length of the physBone. Please note, nodes will **multiply** your instruction count based on how many collider faces you have, so keep them to a minimum. You can set nodeDensity to 0 to prevent all interaction with colliders from a physBone

<img src="https://github.com/user-attachments/assets/ea98b4e7-0d28-4003-9928-b17bf7171c61" width="400">

## Node Start Point
With [setNodeStart()](https://github.com/ChloeSpacedOut/figura-physbone-api/wiki/Documentation#setnodestart), you set where nodes will begin in their distrobution with nodeDensity. For example, if you have a nodeStart of 0, nodeEnd of 1, and nodeDensity of 2, your nodes will be at 0.5 and 1. If nodeStart was instead -1, it would be 0 and 1

<img src="https://github.com/user-attachments/assets/fbf547f6-a61b-43c6-a63d-1769f976cc81" width="400">


## Bounce
With [setBounce()](https://github.com/ChloeSpacedOut/figura-physbone-api/wiki/Documentation#setbounce), you set how much your physBones will bounce. 0 is no bounce, and 1 is retain all energy. How much energy is retained in collisions can be buggy at times currently, especially around corners, to don't expect this to be consistent always