## Listening to Absolute Defeat Events
Once your custom Defeat Scenarios have been registered, you can subscribe to specific `ModEvents` fired by Absolute Defeat and implement specific behaviors in response to such events.

A list of events that can be listened to:

| Event Name        | Description                                                                 | Payload Content                                                                 |
|-------------------|-----------------------------------------------------------------------------|---------------------------------------------------------------------------------|
| `DefeatScenarioStarted` | Fired when a combat ends and the the participating party is in a defeated state. | `combatGuid`: the combat GUID <br> `captors`: the victorious combatants <br> `victims`: the defeated combatants <br> `scenarioId`: The ID of the scenario |
`DefeatScenarioActionStarted`| Fired when an AD_ACTION_X status is applied to an object during a defeat scenario. | `scenarioId`: The ID of the scenario <br> `victim`: the status' intended victim <br> `captor`: the status' intended captor <br> `defeatContext`: The defeat context |
`DefeatScenarioActionCompleted`| Fired when an AD_ACTION_X status is removed from an object during a defeat scenario. | `scenarioId`: The ID of the scenario <br> `victim`: the status' intended victim <br> `captor`: the status' intended captor <br> `defeatContext`: The defeat context |
`DefeatScenarioRequestEnd`| Fired when a defeat scenario is requested to end, (via user command or timeout). | `scenarioId`: The ID of the scenario <br> `victim`: the status' intended victim <br> `captor`: the status' intended captor <br> `defeatContext`: The defeat context |
`DefeatScenarioCompleted`| Fired when a defeat scenario has completed. | `defeatContext`: The defeat context |

An example of this in practice might look like this:

```lua
local handlers = {
    ["MyScenario_UUID"] = MyScenario,
}

Ext.ModEvents.AbsoluteDefeat.DefeatScenarioStarted:Subscribe(function (e)
    if handlers[e.scenarioId] ~= nil then
        handlers[e.scenarioId].DefeatScenarioStarted(e)
    end
end)
]

function MyScenario.DefeatScenarioStarted(e)
    MyScenario.DoSomething(e.captors, e.victims)
end
```