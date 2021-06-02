Use Animation Layers for managing complex state machines for different body parts. An example of this is if you have a lower-body layer for walking-jumping, and an upper-body layer for throwing objects / shooting.

On each layer, you can specify the mask (the part of the animated model on which the animation would be applied).
```java
SkinningControl skeleton = mySpatial.getControl(SkinningControl.class);

// Add a joint and all its sub armature joints to be influenced by this animation mask.
AnimMaskBuilder avatarMask = new AnimMaskBuilder(skeleton.getArmature());
avatarMask.addFromJoint("Spine");

// Define a layer that acts on an AnimationMask
AnimatorControllerLayer layer1 = animator.addLayer("Reloading", avatarMask);
```

![Armature](https://github.com/capdevon/jme-capdevon-examples/blob/main/uml/Armature.png)

Here is the list of bones of the skeleton of a model from the [Mixamo](https://www.mixamo.com) site:

```java
public interface MixamoBodyBones {

    public final String Head            = "Head";
    public final String HeadTop_End     = "HeadTop_End";
    public final String Hips            = "Hips";
    public final String LeftArm         = "LeftArm";
    public final String LeftEye         = "LeftEye";
    public final String LeftFoot        = "LeftFoot";
    public final String LeftForeArm     = "LeftForeArm";
    public final String LeftHand        = "LeftHand";
    public final String LeftLeg         = "LeftLeg";
    public final String LeftShoulder    = "LeftShoulder";
    public final String LeftUpLeg       = "LeftUpLeg";
    public final String Neck            = "Neck";
    public final String RightArm        = "RightArm";
    public final String RightEye        = "RightEye";
    public final String RightFoot       = "RightFoot";
    public final String RightForeArm    = "RightForeArm";
    public final String RightHand       = "RightHand";
    public final String RightLeg        = "RightLeg";
    public final String RightShoulder   = "RightShoulder";
    public final String RightUpLeg      = "RightUpLeg";
    public final String Spine           = "Spine";
    public final String Spine1          = "Spine1";
    public final String Spine2          = "Spine2";
}
```