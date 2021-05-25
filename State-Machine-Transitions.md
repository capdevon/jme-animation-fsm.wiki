State Machine Transitions exist to help you simplify large or complex State Machines. They allow you to have a higher level of abstraction over the state machine logic.

```
        // Create the controller and the parameters
        AnimatorController animator = new AnimatorController(animComposer);
        animator.addParameter("isRunning", AnimatorControllerParameterType.Bool);
        animator.addParameter("isReloading", AnimatorControllerParameterType.Trigger);
        player.addControl(animator);
        
        // Define states for animations.
        AnimatorControllerLayer layer0 = animator.getLayer(AnimComposer.DEFAULT_LAYER);
        AnimatorStateMachine sm = layer0.getStateMachine();
        AnimatorState idle = sm.addState("Idle", AnimDefs.RifleIdle);
        AnimatorState walk = sm.addState("Run", AnimDefs.RifleRun);
        AnimatorState reload = sm.addState("Reload", AnimDefs.Reloading);
        
        AnimatorStateTransition idleToWalk = idle.addTransition(walk);
        idleToWalk.addCondition(AnimatorConditionMode.If, 0f, "isRunning");
        
        AnimatorStateTransition walkToIdle = walk.addTransition(idle);
        walkToIdle.addCondition(AnimatorConditionMode.IfNot, 0f, "isRunning");
        
        AnimatorStateTransition idleToReload = idle.addTransition(reload);
        idleToReload.addCondition(AnimatorConditionMode.If, 0f, "isReloading");
        
        // execute 95% of the reloading animation before returning to idle state
        AnimatorStateTransition reloadToIdle = reload.addTransition(idle, 0.95f);
        
        // set the initial state.
        sm.setDefaultState(idle);
```