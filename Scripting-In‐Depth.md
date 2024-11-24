# Creating PhysBones with Scripting
Instead of using a prefix in blockbench, you can easily create a physBone with the `newPhysBone()` function from the ModelPart API. Include your chosen preset as the first parameter. This function will return your physBone, which can be used as an alternate method of accessing your physBone. For example:
```lua
local myBone = models.model.Head.physHair:newPhysBone("physBone")
myBone:setRotMod(vec(-90,0,0))
    :setSpringForce(70)
    :setEquilibrium(vec(1,0,0))
```

# Aligning your PhysBones Manually
Instead of using `boneEnd`, you can also manually align your physBones with the `setRotMod()` function. This is simply a rotation that is applied to your model parts inside your physbone. Rotations are executed in reverse, meaning you can simply set your rotMod to the opposite of your model part's rotation without any issues. This may lead to unexpected behavior though, as conventionally objects are rotated by XYZ, not ZYX.

# Setting up Springs Manually
Instead of using `springForce` in blockbench, you can set up springs easily in your script. First, set your spring force using the `setSpringForce()` function. Then, with `setEquilibrium()`, you can define a vector (relative to your physBone) to pull your physbone in. An example of this might look like:
```lua
local physBone = require('physBoneAPI')
function events.entity_init()
    physBone.myPhysBone:setSpringForce(70)
    physBone.myPhysBone:setEquilibrium(vec(0,0,-1))
end

```

# Colliders
Creating a collider is explained HERE

By default, physbones only interact with colliders at a singular point, at the tip of a physBone's default length. This is your physBone's collision node, and is visible as a light blue dot in debug mode. You can manipulate in the following ways

- Set the node radius
With `setNodeRadius()`, you can make your node interact with colliders futher away in a spherical radius. In debug mode, the radius is visible with a sphere mesh that expands based on the radius.

- Set the nodeEnd point
With `setNodeEnd()`, you can change the point down the physBone your node will be placed

- Set the node density
With `setNodeDensity()`, you can define how many nodes you want your physBone to have. It will distrobute them evenly down the length of the physBone. Please note, nodes will **multiply** your instruction count based on how many collider faces you have, so keep them to a minimum. You can set nodeDensity to 0 to prevent all interaction with colliders from a physBone

- set nodeStart point
With `setNodeStart()`, you set where nodes will begin in their distrobution with nodeDensity. For example, if you have a nodeStart of 0, nodeEnd of 1, and nodeDensity of 2, your nodes will be at 0.5 and 1. If nodeStart was instead -1, it would be 0 and 1.

- set bounce
With `setBounce()`, you set how much your physBones will bounce. 0 to 1. Idk.
 
# Custom Presets
You can create or edit custom presets using the `setPreset()` function in the PhysBoneAPI. If you run these before entity_init, physBone will use your custom presets during automatic physBone generation. You can also update an existing physBone with the `updateWithPreset()` function in PhysBone.