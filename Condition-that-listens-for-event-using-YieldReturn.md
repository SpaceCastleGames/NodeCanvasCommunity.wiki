
Uses `YieldReturn(true);` to check condition on next tick.

```C#
namespace _Project.Scripts.NodeCanvas.Tasks.Conditions
{
    public class GameEventTriggered : ConditionTask
    {
        [RequiredField]
        public BBParameter<SimpleGameEvent> gameEvent;

        protected override void OnEnable()
        {
            gameEvent.value.onTrigger += OnGameEvent;
        }

        protected override void OnDisable()
        {
            gameEvent.value.onTrigger -= OnGameEvent;
        }

        protected override bool OnCheck()
        {
            return false;
        }

        void OnGameEvent()
        {
            YieldReturn(true);
        }

        protected override string info => $"{base.info} \"{gameEvent}\"";
    }
}
```

```C#
namespace DefaultNamespace
{
    [CreateAssetMenu(menuName = "Kawaii/Events/Simple Event")]
    public class SimpleGameEvent : ScriptableObject
    {
        [SerializeField]
        string uiEventName;

        [SerializeField]
        [TextArea]
        string _devNotes;

        public event System.Action onTrigger;

        public void Raise()
        {
            onTrigger?.Invoke();

            if (!string.IsNullOrEmpty(uiEventName))
            {
                GameEventMessage.SendEvent(uiEventName);
            }
        }
    }
}
```