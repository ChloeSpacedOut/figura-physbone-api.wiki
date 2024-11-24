# ModelPart
## newPhysBone()
`<modelPart>:newPhysBone(String presetID) → Returns PhysBone`

Creates a new physBone using the entered preset.
```lua
myPhysBone = models.model.group:newPhysBone("physBone")
```
## getPhysBone
`<modelPart>:getPhysBone() → Returns PhysBone`

Returns your physBone from your model part.
```lua
myPhysBone = models.model.group:getPhysBone()
```
# PhysBoneAPI
## setPreset()
`<physBoneAPI>:setPreset(String ID, Number gravity, Number airResistance, Number simSpeed, Vector2 equilibrium, Number springForce, Vector3 rotMod) → Returns nil`

Sets the default values of a preset. Can also create a new preset by entering a unique ID. By running this function pre-init, physBone can check for prefixes in your blockbench model and generate physBones using this preset. Your ID is used at a prefix. If a a preset value as `nil`, it will use the default `physBone` value.
```lua
physBone:setPreset("physZeroGrav",0,0)
```
## removePreset()
`<physBoneAPI>:removePreset(String ID) → Returns nil`

Removes a preset. By running this function pre-init, you can prevent physBone from checking for this preset.
```lua
physBone:removePreset("physZeroGrav")
```
## getPhysBone()
`<physBoneAPI>:getPhysBone(ModelPart) → Returns PhysBone`

Returns your physBone from your model part.
```lua
physBone:getPhysBone(models.model.group)
```
# PhysBone
## setMass()
`<PhysBone>:setMass(Number mass) → Returns PhysBone`

Sets the mass (weight) for this physBone. Mass cannot be 0 or bellow. For normal physBones, default is `1`.
```lua
physBone.myPhysBone:setMass(2)
```
## getMass()
`<PhysBone>:getMass() → Returns Number`

Returns the mass (weight) for this physBone.
```lua
local mass = physBone.myPhysBone:getMass()
```
## setGravity()
`<PhysBone>:setGravity(Number gravity) → Returns PhysBone`

Sets the strength of gravity for this physBone. For normal physBones, default is `-9.81`.
```lua
physBone.myPhysBone:setGravity(-1.62)
```
## getGravity()
`<PhysBone>:getGravity() → Returns Number`

Returns the strength of gravity for this physBone.
```lua
local gravity = physBone.myPhysBone:getGravity()
```
## setAirResistance()
`<PhysBone>:setAirResistance(Number airResistance) → Returns PhysBone`

Sets the strength of air resistance for this physBone. For normal physBones, default is `0.1`.
```lua
physBone.myPhysBone:setAirResistance(0.5)
```
## getAirResistance()
`<PhysBone>:getAirResistance() → Returns Number`

Returns the strength of air resistance for this physBone.
```lua
local airResistance = physBone.myPhysBone:getAirResistance()
```
## setSimSpeed()
`<PhysBone>:setSimSpeed(Number simSpreed) → Returns PhysBone`

Sets the simulation speed for this physBone. For normal physBones, default is `1`.
```lua
physBone.myPhysBone:setSimSpeed(2)
```
## getSimSpeed()
`<PhysBone>:getSimSpeed() → Returns Number`

Returns the simulation speed for this physBone.
```lua
local simSpeed = physBone.myPhysBone:getSimSpeed()
```
## setEquilibrium()
`<PhysBone>:setEquilibrium(Vector 2 equilibrium) → Returns PhysBone`

Sets the equilibrium state of the spring force for this physBone. For normal physBones, default is `vec(-90,0)`. The 2 values in the vector are rotations in degrees. The equilibrium is the state at which the spring force will always try and pull the pendulum towards.
```lua
physBone.myPhysBone:setEquilibrium(vec(45,0))
```
## getEquilibrium()
`<PhysBone>:getEquilibrium() → Returns Vector 2`

Returns the equilibrium state for this physBone.
```lua
local equilibrium = physBone.myPhysBone:getEquilibrium()
```
## setSpringForce()
`<PhysBone>:setSpringForce(Number springForce) → Returns PhysBone`

Sets the strength of the spring force for this physBone. For normal physBones, default is `0`.
```lua
physBone.myPhysBone:setSpringForce(50)
```
## getSpringForce()
`<PhysBone>:getSpringForce() → Returns Number`

Returns the strength of the spring force for this physBone.
```lua
local springForce = physBone.myPhysBone:getSpringForce()
```
## setRotMod()
`<PhysBone>:setRotMod(Vector 3 rotMod) → Returns PhysBone`

Sets the rotation modifyer for this physBone. This is useful for if your model parts don't match the physBone direction vector. For normal physBones, default is `vec(0,0,0)`.
```lua
physBone.myPhysBone:setRotMod(vec(0,0,-90))
```
## getRotMod()
`<PhysBone>:getRotMod() → Returns Vector 3`

Returns the strength of gravity for this physBone.
```lua
local rotMod = physBone.myPhysBone:getRotMod()
```
## setForce()
`<PhysBone>:setForce(Vector 3 force) → Returns PhysBone`

Sets the custom force for this physBone. This allows for more direct control of the physBones. The force is applied constantly. For normal physBones, default is `vec(0,0,0)`.
```lua
physBone.myPhysBone:setForce(vec(45,0,45))
```
## getForce()
`<PhysBone>:getForce() → Returns Vector 3`

Returns the custom force for this physBone.
```lua
local force = physBone.myPhysBone:getForce()
```
## setVecMod()
`<PhysBone>:setVecMod(Vector 3 vecMod) → Returns PhysBone`

Sets the vector modifyer for this physBone. This allows for scaling axies of the physBone vector, allowing restricted or exaggerated motion for specified axies. For normal physBones, default is `vec(1,1,1)`.
```lua
physBone.myPhysBone:setVecMod(vec(1,1,0))
```
## getVecMod()
`<PhysBone>:getVecMod() → Returns Vector 3`

Returns the vector modifyer for this physBone.
```lua
local force = physBone.myPhysBone:getForce()
```
## updateWithPreset()
`<PhysBone>:updateWithPreset(String presetID) → Returns PhysBone`

Updates this physBone to use the specified preset. If values in the preset are nil, they will not be updated in the physBone.
```lua
physBone.myPhysBone:updateWithPreset("myCustomPreset")
```
## remove()
`<PhysBone>:remove() → Returns nil`

Removes this physBone and resets its rotation.
```lua
physBone.myPhysBone:remove()
```