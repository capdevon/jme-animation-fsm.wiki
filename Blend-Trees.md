A common task in game animation is to blend between two or more similar motions. Perhaps the best known example is the blending of walking and running animations according to the character’s speed. Another example is a character leaning to the left or right as it turns during a run.

It is important to distinguish between Transitions and Blend Trees. While both are used for creating smooth animation, they are used for different kinds of situations.

* **Transitions** are used for transitioning smoothly from one Animation State to another over a given amount of time. Transitions are specified as part of an Animation State Machine. A transition from one motion to a completely different motion is usually fine if the transition is quick.

* **Blend Trees** are used for allowing multiple animations to be blended smoothly by incorporating parts of them all to varying degrees. The amount that each of the motions contributes to the final effect is controlled using a blending parameter, which is just one of the numeric animation parameters associated with the Animator Controller. In order for the blended motion to make sense, the motions that are blended must be of similar nature and timing. Blend Trees are a special type of state in an Animation State Machine.

### 1D Blending
The blending between animations is handled using linear interpolation (ie, the amount of each animation is an average of the separate animations weighted by the blending parameter).
You can alter the "natural" speed of the animation clips using the `TimeScale`, so you could make the walk twice as fast by using a value of 2.0 as its speed.

```java
// Create the controller and the parameters
AnimatorController animator = new AnimatorController(animComposer);
animator.addParameter("moveSpeed", AnimatorControllerParameterType.Float);
player.addControl(animator);

// Define states for animations.
AnimatorStateMachine sm = animator.getLayer(0).getStateMachine();
AnimatorState idle = sm.addState("Idle", "RifleIdle");

// Create blend tree with the minimum and maximum threshold for the LinearBlendSpace class
BlendTree tree = new BlendTree(0, 1);
// Configure the name of the parameter that controls the mixing of animations.
tree.setBlendParameter("moveSpeed");
// set the animation speed to 1 if the moveSpeed ​​parameter is close to the 0 threshold value
tree.addChild("RifleWalk", 0f).setTimeScale(1f);
// set the animation speed to 2 if the moveSpeed ​​parameter is close to the 1 threshold value
tree.addChild("RifleRun", 1f).setTimeScale(2f);

// Create the state from the blend tree
AnimatorState walk = sm.createBlendTree("BlendTree-Walk", tree);

// Define the transitions and conditions for each state
AnimatorStateTransition idleToWalk = idle.addTransition(walk);
idleToWalk.addCondition(AnimatorConditionMode.Greater, 0f, "moveSpeed");

AnimatorStateTransition walkToIdle = walk.addTransition(idle);
walkToIdle.addCondition(AnimatorConditionMode.Less, 0.05f, "moveSpeed");

// set the initial state.
sm.setDefaultState(idle);
```

### 2D Blending
Used when your motions represent different directions, such as “walk forward”, “walk backward”, “walk left”, and “walk right”, or “aim up”, “aim down”, “aim left”, and “aim right”. Optionally a single motion at position (0, 0) can be included, such as “idle” or “aim straight”

After setting the Blend Type, the first thing you need is to select the two Animation Parameters that will control this Blend Tree. In this example, the parameters are *velocityX* (strafing) and *velocityZ* (forward speed).

The positions in 2D blending are like the thresholds in 1D blending, except that there are two values instead of one, corresponding to each of the two parameters. Their positions along the horizontal X axis correspond to the first parameter, and their positions along the vertical Y axis correspond to the second parameter. A walking forward animation might have a velocityX of 0 and a velocityZ of 1.5, so those values should be typed into the Pos X and Pos Y number fields for the motion.

```java
// Create the controller and the parameters
AnimatorController animator = new AnimatorController(animComposer);
animator.addParameter("velocityX", AnimatorControllerParameterType.Float);
animator.addParameter("velocityZ", AnimatorControllerParameterType.Float);
player.addControl(animator);

// Define states for animations.
AnimatorStateMachine sm = animator.getLayer(0).getStateMachine();

BlendTree tree = new BlendTree();
tree.setBlendType(BlendTreeType.SimpleDirectional2D);
// Configure the name of the parameter that controls the mixing of animations.
tree.setBlendParameter("velocityX");
tree.setBlendParameterY("velocityZ");
tree.addChild("IdleAiming", new Vector2f(0, 0));
tree.addChild("Move_FW", new Vector2f(0, 1));
tree.addChild("Move_BW", new Vector2f(0, -1));
tree.addChild("Move_L", new Vector2f(-1, 0));
tree.addChild("Move_R", new Vector2f(1, 0));
tree.addChild("Move_FWL", new Vector2f(-1, 1));
tree.addChild("Move_FWR", new Vector2f(1, 1));
tree.addChild("Move_BWL", new Vector2f(-1, -1));
tree.addChild("Move_BWR", new Vector2f(1, 1));
// Create the state from the blend tree
AnimatorState walk = sm.createBlendTree("BlendTree-Walk", tree);

// set the initial state.
sm.setDefaultState(walk);
```

The behavior is almost similar to that of Unity (The image is for illustrative purposes only. The graphic editor is not included in this API).
![blendtree2D](https://github.com/capdevon/jme-capdevon-examples/blob/main/uml/blendtree_example.png)