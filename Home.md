# Basic Installation 
To install the physBone API, simply add `physBoneAPI.lua` into your script. If you use autoScripts in avatar.json, add it there.

You can download `physBoneAPI.lua` [in the physBone discord post](https://discord.com/channels/1129805506354085959/1165861440578654219) or [here on GitHub](https://github.com/ChloeSpacedOut/figura-physbone-api/archive/refs/heads/main.zip)

# Creating a PhysBone
To make a physbone, simply rename a blockbench **group** to include either `physBone` or `physBoob` as a prefix at the beginning of your group's name. For example, `physBone1` or `physBoneHat`. This will convert this group into a physBone. With this done, it should work in-game right away! Make sure your physBone's pivot matches where you want your physBone to swing from!

![image](https://github.com/user-attachments/assets/fdc95586-45c9-4175-b96f-a4691e57240e)


It's also recommended you add a second group inside your physBone and put all your model parts in there. If you're working with meshes, this will be required or they will break (Figura bug). You will be unable to edit the pos / rot / scale of the physBone, and any immediate children of the physBone, but subsequent children will be fine.

# Default Presets
## physBone
Makes your physBone swing like a pendulum. This is the default physBone setting. Also supports `PhysBone`

<img src="https://github.com/user-attachments/assets/b8761cb2-55eb-432f-ab08-bb73f3dee7e3" width="400">

## physBoob
Makes your physBone springy, and move like breasts. Also supports `PhysBoob`

<img src="https://github.com/user-attachments/assets/5813e093-07ca-43dc-bc10-e1a222ef98ef" width="400">

# Debug Mode
You can enable debug mode in your avatar by pressing `shift` + `~`. This view mode will show you where physBones are on your avatar, where they're pointing, how long they are, etc. This is extremely useful for debugging, and you will need to know how to access it. 

<img src="https://github.com/user-attachments/assets/5a12f8a6-e3e3-4c39-a9a5-eb2be2c38daf" width="500">

# Fixing Incorrect Length and Rotation
You may notice your physBone in debug mode doesn't match your model parts. It may be too long, or it may point in the wrong direction / be detached from your model.

<img src="https://github.com/user-attachments/assets/1a8b0746-c121-4f9f-9574-554758e14a19" width="500">

To fix this, you can create a new group inside your physBone and include either `boneEnd` or `BoneEnd` as a prefix. For example, `boneEnd1` or `boneEndEar`. Move your group until it's positioned at the tip of your physBone model. You may need to use `ctrl` + `shift` for precise movement.

<img src="https://github.com/user-attachments/assets/6034bf85-91a8-47dd-a938-63950105e168" width="800">


Now if you enable debug mode, it should be aligned and the correct length!

<img src="https://github.com/user-attachments/assets/8d453064-0815-4145-a448-91c54850487b" width="500">

If you notice your model is now rotated incorrectly in its roll axis, this can be easily fixed. Rotate the Y axis (green) of your boneEnd group, and this will roll your model that many degrees. You can correct for incorrect roll with this.

<img src="https://github.com/user-attachments/assets/ba00d22b-ad6e-4bc2-a903-b54622b3f8aa" width="500">

# Applying a Spring Force
A spring force will make the physBone be attracted to the specified direction like a spring, and is how physBoob works. To create a spring force, make a new group inside your physBone with either `springForce` or `SpringForce` as a prefix. Move your group so that relative to your physBone pivot, it is in the direction your physbone will be pulled.

<img src="https://github.com/user-attachments/assets/6289b0b2-bec5-4563-9d13-68ac26798daf" width="800">

Now, rotate the Y axis of your springForce group to set the force you should pull your physBone with.

<img src="https://github.com/user-attachments/assets/52a6bc80-93a8-445a-9b3b-eafe88ffbf59" width="500">

It should now pull your physBone in that direction! You can visualise the spring force in debug mode with the blue line. You can only have one springForce group per physBone.

<img src="https://github.com/user-attachments/assets/d29fbf72-b2b9-4f48-8baf-e2bd22988d64" width="500">

# Creating a Collider
Colliders act as obstacles for your physBones. They will not (usually) pass through them, and will bounce off them. You can create a collider my making a new cube inside your avatar, and incliding either `collider` or `Collider` as a prefix. E.g. `collider1` or `colliderBody`. You **must** set a texture for this cube. It doesn't matter what texture, so its best just use a pre-existing one.

<img src="https://github.com/user-attachments/assets/76c527be-48f8-4c28-8c9c-b4ca4e189565" width="800">

You can hide the collider in blockbench if you wish. In game, any physBones should now collide with your collider. If you enable debug mode, your colliders will be visible.

<img src="https://github.com/user-attachments/assets/17399ca7-0dde-49a5-8e57-f82e3b9167e9" width="500">

You can also disable collider faces, which can increase efficiency. Set your cube's UV mode to per-face, if it isn't already.

<img src="https://github.com/user-attachments/assets/52b7e6cf-3b85-43a0-89e8-67cf55a7c000" width="400">

Then click on `face properties` on the top-right of the UV editor.

<img src="https://github.com/user-attachments/assets/87b44520-07ed-442f-89f8-d9c347deae0c" width="400">

Here, you can disable faces by unchecking them. This will disable collision with those faces.

<img src="https://github.com/user-attachments/assets/4382c7a5-fceb-4c83-84ec-c363d7df1a89" width="800">

More advanced colliders will require setting up [collider nodes](https://github.com/ChloeSpacedOut/figura-physbone-api/wiki/Scripting-In%E2%80%90Depth#collider-nodes)