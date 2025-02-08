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
`<physBoneAPI>:setPreset(String presetID, Number mass, Number length, Number gravity, Number airResistance, Number simSpeed, Vector3 equilibrium, Number springForce, Vector3 force, Vector3 rotMod, Vector3 vecMod, Number rollMod, Number nodeStart, Number nodeEnd, Number nodeDenisty, Number nodeRadius, Number bounce) → Returns nil`

Sets the default values of a preset. Can also create a new preset by entering a unique ID. By running this function pre-init, physBone can check for prefixes in your Blockbench model and generate physBones using this preset. Your ID is used as a prefix. If a a preset value as `nil`, it will use the default `physBone` value.
```lua
physBone:setPreset("physZeroGrav",0,0)
```
## removePreset()
`<physBoneAPI>:removePreset(String presetID) → Returns nil`

Removes a preset. By running this function pre-init, you can prevent physBone from checking for this preset.
```lua
physBone:removePreset("physZeroGrav")
```
## newPhysBone()
`<physBoneAPI>:newPhysBone(ModelPart, String presetID) → Returns PhysBone`

Creates a new physBone using the entered preset.
```lua
physBone:getPhysBone(models.model.group)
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
## setLength()
`<PhysBone>:setLength(Number length) → Returns PhysBone`

Sets the length of this physBone in Blockbench units. For normal physBones, default is `16`.
```lua
physBone.myPhysBone:setLength(5)
```
## getLength()
`<PhysBone>:getLength() → Returns Number`

Returns the length of this physBone.
```lua
local length = physBone.myPhysBone:getLength()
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
## setEquilibrium()
`<PhysBone>:setEquilibrium(Vector3 equilibrium) → Returns PhysBone`

Sets the equilibrium vector of the spring force for this physBone. For normal physBones, default is `vec(0,-1,0)`. This is a normalized direction vector. The equilibrium is the state at which the spring force will always try and pull the pendulum towards.
```lua
physBone.myPhysBone:setEquilibrium(vec(1,0,0))
```
## getEquilibrium()
`<PhysBone>:getEquilibrium() → Returns Vector3`

Returns the equilibrium vector for this physBone.
```lua
local equilibrium = physBone.myPhysBone:getEquilibrium()
```
## setForce()
`<PhysBone>:setForce(Vector3 force) → Returns PhysBone`

Sets the custom force for this physBone. This allows for more direct control of the physBones. The force is applied constantly. For normal physBones, default is `vec(0,0,0)`.
```lua
physBone.myPhysBone:setForce(vec(45,0,45))
```
## getForce()
`<PhysBone>:getForce() → Returns Vector3`

Returns the custom force for this physBone.
```lua
local force = physBone.myPhysBone:getForce()
```
## setRotMod()
`<PhysBone>:setRotMod(Vector3 rotMod) → Returns PhysBone`

Sets the rotation modifier for this physBone. This is useful for if your model parts don't match the physBone direction vector. Rotation modifier is applied in order ZYX instead of XYZ which may cause unexpected behavior. For normal physBones, default is `vec(0,0,0)`.
```lua
physBone.myPhysBone:setRotMod(vec(0,0,-90))
```
## getRotMod()
`<PhysBone>:getRotMod() → Returns Vector3`

Returns the rotation modifier for this physBone.
```lua
local rotMod = physBone.myPhysBone:getRotMod()
```
## setVecMod()
`<PhysBone>:setVecMod(Vector3 vecMod) → Returns PhysBone`

Sets the vector modifier for this physBone. This allows for scaling axis of the physBone vector, allowing restricted or exaggerated motion for specified axis. For normal physBones, default is `vec(1,1,1)`.
```lua
physBone.myPhysBone:setVecMod(vec(1,1,0))
```
## getVecMod()
`<PhysBone>:getVecMod() → Returns Vector3`

Returns the vector modifier for this physBone.
```lua
local force = physBone.myPhysBone:getForce()
```
## setRollMod()
`<PhysBone>:setRollMod(Number rollMod) → Returns PhysBone`

Sets the roll modifyer for this physBone. This rotates the physBone model along the Y axis in degrees. For normal physBones, default is `0`.
```lua
physBone.myPhysBone:setRollMod(70)
```
## getRollMod()
`<PhysBone>:getRollMod() → Returns Number`

Returns the roll modifier for this physBone.
```lua
local rollMod = physBone.myPhysBone:getRollMod()
```
## setNodeStart()
`<PhysBone>:setNodeStart(Number nodeStart) → Returns PhysBone`

Sets the starting position in Blockbench units for node generation for this physBone. For normal physBones, default is `0`.
```lua
physBone.myPhysBone:setNodeStart(4)
```
## getNodeStart()
`<PhysBone>:getNodeStart() → Returns Number`

Returns the node starting position for this physBone.
```lua
local nodeStart = physBone.myPhysBone:getNodeStart()
```
## setNodeEnd()
`<PhysBone>:setNodeEnd(Number nodeEnd) → Returns PhysBone`

Sets the ending position in Blockbench units for node generation for this physBone. For normal physBones, default is `16`.
```lua
physBone.myPhysBone:setNodeEnd(8)
```
## getNodeEnd()
`<PhysBone>:getNodeEnd() → Returns Number`

Returns the node ending position for this physBone.
```lua
local nodeEnd= physBone.myPhysBone:getNodeEnd()
```
## setNodeDensity()
`<PhysBone>:setNodeDensity(Number nodeDensity) → Returns PhysBone`

Sets the number of nodes for this physBone. For normal physBones, default is `1`.
```lua
physBone.myPhysBone:setNodeDensity(4)
```
## getNodeDensity()
`<PhysBone>:getNodeDensity() → Returns Number`

Returns the node density for this physBone.
```lua
local nodeDensity = physBone.myPhysBone:getNodeDensity()
```
## setNodeRadius()
`<PhysBone>:setNodeRadius(Number nodeRadius) → Returns PhysBone`

Sets the collision radius for nodes for this physBone. For normal physBones, default is `0`.
```lua
physBone.myPhysBone:setNodeRadius(2)
```
## getNodeRadius()
`<PhysBone>:getNodeRadius() → Returns Number`

Returns the node radius for this physBone.
```lua
local nodeRadius = physBone.myPhysBone:getNodeRadius()
```
## setBounce()
`<PhysBone>:setBounce(Number bounce) → Returns PhysBone`

Sets the bounce factor (coefficient of restitution) for this physBone. This is a value between 0 and 1. For normal physBones, default is `0.75`.
```lua
physBone.myPhysBone:setBounce(0.4)
```
## getBounce()
`<PhysBone>:getBounce() → Returns Number`

Returns the bounce factor for this physBone.
```lua
local nodeStart = physBone.myPhysBone:getNodeStart()
```
## blacklistCollider()
`<PhysBone>:blacklistCollider(String colliderID) → Returns PhysBone`

Adds a collider to the collider blacklist for this physBone.
```lua
physBone.myPhysBone:blacklistCollider("myCollider")
```
## unBlacklistCollider()
`<PhysBone>:unBlacklistCollider (String colliderID) → Returns PhysBone`

Removes a collider from the collider blacklist for this physBone.
```lua
physBone.myPhysBone:unBlacklistCollider("myCollider")
```
## getColliderBlacklist()
`<PhysBone>:getColliderBlacklist() → Returns Table colliderBlacklist`

Returns the collider blacklist for this physBone.
```lua
local blacklist = physBone.myPhysBone:getColliderBlacklist()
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