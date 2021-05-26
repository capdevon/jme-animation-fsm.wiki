Global event listeners can be defined for the state machine. These listeners will be invoked any time a state transition occurs and can be utilized for things such as logging or other.

We need to define a listener by extending StateMachineListener:

```
public class BossAI extends AbstractControl implements StateMachineListenerAdapter {

    @Override
    public void stateChanged(AnimatorState from, AnimatorState to) {
        System.out.printf("Transitioned from %s to %s%n", from, to);
    }

    @Override
    protected void controlUpdate(float tpf) {
        //do something...
    }

    @Override
    protected void controlRender(RenderManager rm, ViewPort vp) {
        //do something...
    }
}
```