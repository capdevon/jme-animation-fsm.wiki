Animation transitions allow the state machine to switch or blend from one animation state to another. Transitions define not only how long the blend between states should take, but also under what conditions they should activate. You can set up a transition to occur only when certain conditions are true. To set up these conditions, specify values of parameters in the **Animator Controller**.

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

Use the following properties to adjust the transition and how it blends between the current and next state.

```
    //The time at which the destination state will start.
    protected float offset = 0;

    //The duration of the transition.
    protected float duration = 0.25f;

    //Determines whether the duration of the transition is reported in a fixed duration in seconds or as a normalized time.
    protected boolean hasFixedDuration = true;

    //If AnimatorStateTransition.hasExitTime is true, exitTime represents the exact time at which the transition can take effect.
    protected float exitTime = 0.75f;

    //When active the transition will have an exit time condition.
    protected boolean hasExitTime = false;

    //Mutes the transition. The transition will never occur.
    protected boolean mute = false;

    //The destination state of the transition.
    protected AnimatorState destinationState;

    //AnimatorCondition conditions that need to be met for a transition to happen.
    protected List<AnimatorCondition> conditions = new ArrayList<>();
```