# Using Fixed Update without changing the FSM agent to fixed only


Subscribe to the action: ` MonoManager.current.onFixedUpdate `

Example:
```c#

public class CustomAction : ActionTask
{
	protected override void OnExecute()
	{
		MonoManager.current.onFixedUpdate += FixedUpdate;
	}

	protected override void OnUpdate()
	{
		//Do update stuff
	}

	protected override void OnStop()
	{
		MonoManager.current.onFixedUpdate -= FixedUpdate;
	}

	protected virtual void FixedUpdate()
	{
		//Do fixed update stuff
	}
}
```
