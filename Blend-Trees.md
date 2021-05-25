A common task in game animation is to blend between two or more similar motions. Perhaps the best known example is the blending of walking and running animations according to the character’s speed. Another example is a character leaning to the left or right as it turns during a run.

```
// Define states for animations.
AnimatorControllerLayer layer0 = animator.getLayer(AnimComposer.DEFAULT_LAYER);
AnimatorStateMachine sm = layer0.getStateMachine();
AnimatorState idle = sm.addState("Idle", AnimDefs.RifleIdle);

// Create blend tree with the minimum and maximum threshold for the LinearBlendSpace class
BlendTree tree = new BlendTree(0, 1);

// Configure the name of the parameter that controls the mixing of animations.
tree.setBlendParameter("moveSpeed");

// set the animation speed to 1 if the moveSpeed parameter is less than 0.5
tree.addChild(AnimDefs.RifleWalk, 0.5f).setTimeScale(1f);

// set the animation speed to 2 if the moveSpeed parameter is between 0.5f and 1
tree.addChild(AnimDefs.RifleRun, 1f).setTimeScale(2f);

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