Use Animation Layers for managing complex state machines for different body parts. An example of this is if you have a lower-body layer for walking-jumping, and an upper-body layer for throwing objects / shooting.

On each layer, you can specify the mask (the part of the animated model on which the animation would be applied).
```java
AnimComposer animComposer = mySpatial.getControl(AnimComposer.class);
SkinningControl skeleton = mySpatial.getControl(SkinningControl.class);

AnimatorController animator = new AnimatorController(animComposer);
animator.addParameter("isRunning", AnimatorControllerParameterType.Bool);
animator.addParameter("isReloading", AnimatorControllerParameterType.Trigger);
player.addControl(animator);

// Define states for layer 0
//------------------------------------------------------------------------
AnimatorStateMachine sm = animator.getLayer(0).getStateMachine();
AnimatorState idle = sm.addState("Idle", AnimDefs.RifleAimingIdle);
AnimatorState walk = sm.addState("Walk", AnimDefs.WalkWithRifle);

AnimatorStateTransition idleToWalk = idle.addTransition(walk);
idleToWalk.addCondition(AnimatorConditionMode.If, 0f, "isRunning");

AnimatorStateTransition walkToIdle = walk.addTransition(idle);
walkToIdle.addCondition(AnimatorConditionMode.IfNot, 0f, "isRunning");

// set the initial state for state machine of layer0
sm.setDefaultState(idle);

// Define states for layer 1
//------------------------------------------------------------------------
// Add a joint and all its sub armature joints to be influenced by this animation mask.
AnimMaskBuilder avatarMask = new AnimMaskBuilder(skeleton.getArmature());
avatarMask.addFromJoint("Spine");

AnimatorControllerLayer layer1 = animator.addLayer("Reloading", avatarMask);
AnimatorStateMachine sm1 = layer1.getStateMachine();
AnimatorState empty = sm1.addState("Empty");
AnimatorState reload = sm1.addState("Reload", AnimDefs.Reloading);

AnimatorStateTransition emptyToReload = empty.addTransition(reload);
emptyToReload.addCondition(AnimatorConditionMode.If, 0f, "isReloading");

// execute 95% of the reloading animation before returning to idle state
AnimatorStateTransition reloadToEmpty = reload.addTransition(empty, 0.95f);

// set the initial state for state machine of layer1
sm1.setDefaultState(empty);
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