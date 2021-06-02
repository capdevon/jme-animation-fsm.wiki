A common task in game animation is to blend between two or more similar motions. Perhaps the best known example is the blending of walking and running animations according to the character’s speed. Another example is a character leaning to the left or right as it turns during a run.

It is important to distinguish between Transitions and Blend Trees. While both are used for creating smooth animation, they are used for different kinds of situations.

* **Transitions** are used for transitioning smoothly from one Animation State to another over a given amount of time. Transitions are specified as part of an Animation State Machine. A transition from one motion to a completely different motion is usually fine if the transition is quick.

* **Blend Trees** are used for allowing multiple animations to be blended smoothly by incorporating parts of them all to varying degrees. The amount that each of the motions contributes to the final effect is controlled using a blending parameter, which is just one of the numeric animation parameters associated with the Animator Controller. In order for the blended motion to make sense, the motions that are blended must be of similar nature and timing. Blend Trees are a special type of state in an Animation State Machine.

```java
// Define states for animations.
AnimatorControllerLayer layer0 = animator.getLayer(AnimComposer.DEFAULT_LAYER);
AnimatorStateMachine sm = layer0.getStateMachine();
AnimatorState idle = sm.addState("Idle", "RifleIdle");

// Create blend tree with the minimum and maximum threshold for the LinearBlendSpace class
BlendTree tree = new BlendTree(0, 1);

// Configure the name of the parameter that controls the mixing of animations.
tree.setBlendParameter("moveSpeed");

// set the animation speed to 1 if the moveSpeed parameter is less than 0.5
tree.addChild("RifleWalk", 0.5f).setTimeScale(1f);

// set the animation speed to 2 if the moveSpeed parameter is between 0.5f and 1
tree.addChild("RifleRun", 1f).setTimeScale(2f);

// Create the state from the blend tree
AnimatorState walk = sm.createBlendTree("Walk", tree);

// Define the transitions and conditions for each state
AnimatorStateTransition idleToWalk = idle.addTransition(walk);
idleToWalk.addCondition(AnimatorConditionMode.Greater, 0f, "moveSpeed");

AnimatorStateTransition walkToIdle = walk.addTransition(idle);
walkToIdle.addCondition(AnimatorConditionMode.Less, 0.05f, "moveSpeed");

// set the initial state.
sm.setDefaultState(idle);
```