# Preparing

> [!NOTE]
> This guide relies on [Unity Hub](https://unity.com/unity-hub) for its templates. It will simplify the process if you manage from here.

Firstly, ensure you have [Unity 2022.3.9f1](https://unity.com/releases/editor/whats-new/2022.3.9) installed (or some other 2022.3.XX install, but preferably 2022.3.9f1). 

With Unity 2022.3.9f1 installed, go ahead and open Unity Hub.

![image](https://github.com/200Tigersbloxed/LethalAvatars/assets/45884377/8c58504f-2f2f-45d2-accb-1a5ba043421e)

From the Projects menu, click "New project," ensure that the correct Unity Version is selected at the top, and that you are focused on the "All projects" tab. With the correct tab visible, scroll down until you find "3D (HDRP)" and select that template. If you need to, download the template.

![image](https://github.com/200Tigersbloxed/LethalAvatars/assets/45884377/452b908a-8e6c-45d1-b5b8-fd23098be2d5)

> [!IMPORTANT]
> Lethal Company uses the HDRP (**H**igh **D**efinition **R**ender **P**ipeline) for their game. Using BIRP (**B**uilt-**I**n **R**ender **P**ipeline) (or any other SRP) will not render your shaders correctly. This also means that you will need to upgrade your shaders from BIRP to HDRP, so...
> ### MAKE A BACKUP!
> For more information on how to upgrade your materials, please [see this article](https://docs.unity3d.com/Packages/com.unity.render-pipelines.high-definition@14.0/manual/Upgrading-To-HDRP.html).

After creating the project, go ahead and import the [`LethalAvatars.SDK.unitypackage`](https://github.com/200Tigersbloxed/LethalAvatars/releases/latest/download/LethalCompany.SDK.unitypackage) into your project (drag and drop, double-click, or `Assets > Import Package > Custom Package...`) and wait. It may take **up to 5 minutes** to import the assemblies, depending on how fast your computer can operate with Unity running (so, your miles may vary). After importing, you should upgrade any materials, then you can create an avatar.

# Creating an Avatar

Firstly, import your avatar into the scene and scale it accordingly. Your avatar's scale will not be changed in-game, so be sure to size it appropriately!

## Applying Animations

If you have an Animator on your avatar, you probably want it to move in-game. As of writing this article (17 January 2024), LethalAvatars does **NOT** use the LethalCompany Animator Controller, as its Animations lock an Avatar to a 'bike-pose,' so they were re-created. If you would like a template, set your Animator's Controller to `Assets/LethalAvatars.SDK/Animation/DefaultController`. You may also want to disable Root Motion on your Animator, as it may cause offset problems.

## Setting up the Avatar Componenet

Once you have completed that, add a `LethalAvatars.SDK.Avatar` component to the root object of your avatar.

![image](https://github.com/200Tigersbloxed/LethalAvatars/assets/45884377/89e60c01-093a-4466-b63d-daa93cdfb10c)

With the Avatar component created, fill out all the required components listed

![image](https://github.com/200Tigersbloxed/LethalAvatars/assets/45884377/7f6c752a-7aec-4770-b954-a27c0a2aafeb)

> [!WARNING]
> There are restrictions for Transform references
> 1. The `Viewpoint` Transform **MUST** be a child of the Head bone
> 2. The `Small Item Grab` Transform *should* be a descendant of either wrist/hand
> 3. The `Big Item Grab` Transform *should* be a descendant of either wrist/hand
>     + It could also be the Chest

Filling out the information on your Avatar is not required, but recommended, since it's an easy way to distinguish your Avatar from other installed ones.

If you need more Animators than just the Default Controller, you can drop down the `Avatar Controllers` section and add Animator Controllers as you please. All of these AnimatorControllers will have the same [parameters](https://github.com/200Tigersbloxed/LethalAvatars/wiki/Parameters).

![image](https://github.com/200Tigersbloxed/LethalAvatars/assets/45884377/00431130-17eb-4a02-914a-6c467b205355)

## Building an Avatar

Finally, when your Avatar is complete, it is time to build!

Select `LethalAvatars > Build`

![image](https://github.com/200Tigersbloxed/LethalAvatars/assets/45884377/d0a43d10-87df-4a6c-aaf2-99eda5eb6ee0)

By default, the Output File Location should be at your Lethal Company's Avatars folder, but if it is not set, or you would like to change it, simply click "Select Directory," and set the new directory.

Select the avatar you want to build and you will be greeted with the following screen.

![image](https://github.com/200Tigersbloxed/LethalAvatars/assets/45884377/7ea4bc39-791e-49ec-af76-3e6468b03c8c)

Lastly, click "Build!" and your avatar will build!