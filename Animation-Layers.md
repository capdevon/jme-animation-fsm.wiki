Use Animation Layers for managing complex state machines for different body parts. An example of this is if you have a lower-body layer for walking-jumping, and an upper-body layer for throwing objects / shooting.

On each layer, you can specify the mask (the part of the animated model on which the animation would be applied).
```
SkinningControl skeleton = mySpatial.getControl(SkinningControl.class);

AnimMaskBuilder avatarMask = new AnimMaskBuilder(skeleton.getArmature());
avatarMask.addFromJoint("Armature_mixamorig:" + MixamoBodyBones.Spine);

// Define a layer that acts on an AnimationMask
AnimatorControllerLayer layer1 = animator.addLayer("Reloading", avatarMask);
```