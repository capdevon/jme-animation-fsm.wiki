Use Animation Layers for managing complex state machines for different body parts. An example of this is if you have a lower-body layer for walking-jumping, and an upper-body layer for throwing objects / shooting.

On each layer, you can specify the mask (the part of the animated model on which the animation would be applied).
```
SkinningControl skeleton = mySpatial.getControl(SkinningControl.class);

// Add a joint and all its sub armature joints to be influenced by this animation mask.
AnimMaskBuilder avatarMask = new AnimMaskBuilder(skeleton.getArmature());
avatarMask.addFromJoint("Spine");

// Define a layer that acts on an AnimationMask
AnimatorControllerLayer layer1 = animator.addLayer("Reloading", avatarMask);
```

![Armature](https://github.com/capdevon/jme-capdevon-examples/blob/main/uml/Armature.png)

Here is the list of bones of the skeleton of a model from the Mixamo site:

```
interface MixamoBodyBones {

    final String Head            = "Head";
    final String HeadTop_End     = "HeadTop_End";
    final String Hips            = "Hips";
    final String LeftArm         = "LeftArm";
    final String LeftEye         = "LeftEye";
    final String LeftFoot        = "LeftFoot";
    final String LeftForeArm     = "LeftForeArm";
    final String LeftHand        = "LeftHand";
    final String LeftLeg         = "LeftLeg";
    final String LeftShoulder    = "LeftShoulder";
    final String LeftUpLeg       = "LeftUpLeg";
    final String Neck            = "Neck";
    final String RightArm        = "RightArm";
    final String RightEye        = "RightEye";
    final String RightFoot       = "RightFoot";
    final String RightForeArm    = "RightForeArm";
    final String RightHand       = "RightHand";
    final String RightLeg        = "RightLeg";
    final String RightShoulder   = "RightShoulder";
    final String RightUpLeg      = "RightUpLeg";
    final String Spine           = "Spine";
    final String Spine1          = "Spine1";
    final String Spine2          = "Spine2";
}
```